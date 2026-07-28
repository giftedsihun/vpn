# TLS TUN Tunnel VPN - Implementation Plan

## 1. Goal

Build a personal experimental VPN that encrypts IP packets between a Windows client and a Linux relay server.

```text
Windows client -> Wintun virtual adapter -> TLS 1.3 tunnel -> Linux VPS -> Internet
```

The client sends packets emitted by the Wintun adapter through an authenticated TLS 1.3 connection. The server forwards them to the Internet and returns response packets through the same encrypted tunnel.

## 2. Scope and Security Boundary

- Target: a single-user experimental VPN, not a production anonymity service.
- Client platform: Windows 10/11.
- Server platform: Ubuntu 24.04 LTS VPS with a public IPv4 address.
- Tunnel transport: TCP protected by TLS 1.3 with mutual TLS (mTLS).
- Virtual network adapter: Wintun on Windows and a TUN device on Linux.
- Traffic scope: IPv4 first; IPv6 is explicitly blocked or handled before it is enabled.
- Cryptography: use Go's maintained TLS implementation only. Do not create custom encryption, packet ciphers, or key-exchange protocols.
- DNS: route DNS through the tunnel and prevent fallback to the normal network.

TLS protects traffic between the Windows client and the VPS. HTTPS still protects web traffic between the browser and a website. The VPS can observe destination metadata and any traffic that is not itself end-to-end encrypted, so it must be treated as trusted infrastructure.

## 3. Architecture

### Windows client

1. Creates and configures a Wintun adapter.
2. Assigns the tunnel IP address and installs routes through the adapter.
3. Opens a TLS 1.3 connection to the configured VPS.
4. Validates the server certificate and supplies a client certificate.
5. Reads raw IPv4 packets from Wintun, frames each packet with a length prefix, and writes it to TLS.
6. Reads framed response packets from TLS and injects them into Wintun.
7. Reconnects safely on connection loss and applies a kill switch so traffic does not silently fall back to the ordinary network.

### Linux relay server

1. Creates a TUN device and assigns the server-side tunnel address.
2. Listens for TLS 1.3 connections and requires a certificate signed by the private VPN CA.
3. Assigns one configured tunnel address to each authenticated client.
4. Reads frames from a client and writes their IP packets to TUN.
5. Reads response packets from TUN and returns them to the owning client connection.
6. Enables IPv4 forwarding and NATs outbound traffic through the VPS public interface.
7. Uses firewall rules that allow only the VPN listener and established forwarding traffic.

## 4. Packet Framing

TLS is a byte stream, so each IP packet requires an explicit frame.

```text
0                   1                   2                   3
+-------------------+-------------------+-------------------+-------------------+
|                         packet length (uint32, big endian)                  |
+-------------------+-------------------+-------------------+-------------------+
|                           raw IPv4 packet bytes ...                          |
+-------------------------------------------------------------------------------+
```

- Reject zero-length packets and frames larger than the configured MTU ceiling.
- Start with an MTU such as 1280 to avoid TCP-over-TCP fragmentation problems; measure and tune later.
- Do not parse or alter payloads beyond validation needed for routing and packet ownership.

## 5. Repository Layout

```text
cmd/
  client/                 Windows CLI client
  server/                 Linux relay server
internal/
  config/                 configuration loading and validation
  protocol/               frame encoding and packet validation
  tunnel/                 TLS connection lifecycle and packet pumps
  wintun/                 Windows Wintun integration
  routing/                Windows routes, DNS, and kill switch controls
deploy/
  systemd/                server service unit
  nftables/               NAT and forwarding rules
  scripts/                VPS setup helpers
docs/
  certificate-setup.md
  threat-model.md
  testing.md
```

## 6. Phased Implementation

### Phase 0 - Environment and threat model

- Provision an Ubuntu 24.04 VPS and record its public IP/domain.
- Define the private tunnel subnet, for example `10.77.0.0/24`.
- Document trusted parties, expected attackers, privacy limits, and excluded use cases.
- Create a private certificate authority and separate server/client certificates. Keep CA private key offline where possible.

### Phase 1 - TLS transport proof of concept

- Implement a Go TLS 1.3 server that requires client certificates.
- Implement a Windows Go client that validates the server certificate.
- Exchange a health message and a length-prefixed test frame.
- Test rejection of missing, revoked, expired, and wrong-hostname certificates.

### Phase 2 - TUN packet transport

- Add Linux TUN device management and Windows Wintun integration.
- Transfer raw IPv4 packets bidirectionally through the framed TLS connection.
- Set a conservative MTU and enforce packet-size limits.
- Verify ping and a direct connection to the VPS tunnel address.

### Phase 3 - Internet relay

- Enable Linux `net.ipv4.ip_forward=1`.
- Add `nftables` forwarding and masquerade rules for the tunnel subnet.
- Configure Windows default route and tunneled DNS resolver.
- Verify external IP, DNS resolution, HTTPS browsing, and large downloads.

### Phase 4 - Leak prevention and reliability

- Add Windows kill-switch firewall rules before installing the default route.
- Block or safely route IPv6; never leave it as an unnoticed bypass.
- Prevent DNS fallback and test for DNS leaks.
- Add bounded reconnect backoff, clear connection state, structured logs, and graceful shutdown.

### Phase 5 - Operations

- Run the server via a restricted systemd service.
- Restrict configuration/key file permissions.
- Add client certificate rotation and revocation workflow.
- Add traffic counters without logging payloads or full destination histories by default.
- Package the Windows client and provide an installation/removal guide.

## 7. Server Network Setup Outline

The implementation will provide reviewed scripts, but the intended server controls are:

- Enable IPv4 forwarding with a persistent `sysctl` setting.
- Create a TUN interface such as `tun0` on `10.77.0.1/24`.
- Permit TLS listener traffic only on the selected port.
- Permit forwarding from `tun0` to the VPS external interface and established return traffic.
- Masquerade traffic from `10.77.0.0/24` leaving the external interface.
- Default-deny unneeded inbound services.

Firewall changes must be tested with an existing SSH session preserved to prevent losing VPS access.

## 8. Required Tests

- Valid client connects; invalid or absent client certificate is rejected.
- Server hostname validation fails for an unexpected certificate.
- Tunnel client receives its expected IP and routes IPv4 traffic through the VPS.
- Public IP check reports the VPS address while connected.
- DNS leak test shows only the selected tunneled resolver.
- HTTPS works end-to-end; a plain HTTP test demonstrates why HTTPS remains necessary.
- Disconnecting the tunnel blocks protected traffic rather than using the normal network.
- IPv6 cannot bypass the tunnel.
- Malformed, oversized, and truncated packet frames do not crash either process.
- Client reconnects without duplicating routes or leaving stale firewall rules.

## 9. Non-Goals for Initial Version

- Custom cryptographic algorithms or custom key exchange.
- Multi-user account management or commercial VPN service features.
- Anonymous browsing claims, traffic obfuscation, or censorship-bypass claims.
- UDP/QUIC support before TCP transport, routing, DNS, and leak prevention are validated.
- Mobile clients and browser extensions.

## 10. Operational Warnings

- This is an implementation experiment. Prefer WireGuard for real protection until this project has been independently reviewed.
- Never commit private keys, client certificates, VPS passwords, tokens, or real IP addresses intended to stay private.
- Use a domain name and properly validated server certificate; do not disable TLS verification.
- Follow the laws, network policies, and VPS provider terms that apply to the deployment environment.

## 11. First Deliverable

The first code milestone is a Windows client and Ubuntu server that mutually authenticate over TLS 1.3 and exchange bounded, length-prefixed test frames. TUN creation and Internet forwarding begin only after that transport/authentication milestone is tested.
