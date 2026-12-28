# Saturn VPN

Independent, high-speed, censorship-resistant VPN protocol and cross-platform ecosystem built in Rust and .NET 10.

```mermaid
flowchart LR
  Clients["Clients (Windows · macOS · Android · iOS)"] -->|"HTTPS share link / subscription"| Panel["saturn-panel (Python or Go)"]
  Clients -->|"QUIC/H3 + TCP/TLS H2 fallback"| Server["saturn-server v1.0.0 (Rust)"]
  Panel -->|"server.toml + devices.toml + /s/&lt;token&gt;"| Server
  Server -->|"Active-probe defense"| Decoy["HTTP/1.1 · H2 · H3 Decoy"]
  Server -->|"Egress / upstream SOCKS5"| Internet["Internet"]
```

## Quick start — 3 steps

### 1. Owner: install with one command

Point a domain at your Debian/Ubuntu server, open **TCP 80/443** and **TCP + UDP 8443**, then run:

```bash
curl -fsSL -o /tmp/saturn-bootstrap.sh https://github.com/saturn-vpn/saturn-panel/releases/latest/download/bootstrap.sh
sudo bash /tmp/saturn-bootstrap.sh --domain panel.example.com
```

The installer sets up the panel with managed HTTPS, creates the first Saturn node and an `owner` client, and prints the panel URL, administrator login, and an invite link `https://panel.example.com/s/<token>`. Without a domain the panel runs over HTTP and issues a direct `saturn://v1` link; stable share links require HTTPS.

### 2. User: open the link and connect

Install Saturn from the release page for your platform, open the share link on that device, tap **Open in Saturn** (or paste the link into the app), then tap **Connect**. The profile refreshes automatically; if the link is disabled or revoked, the app blocks connection.

### 3. Owner: manage access

In **Clients**, rotate a password to keep the same share URL, disable a client to return `403`, or revoke/delete it to invalidate the old link (`404`). Treat every share link as a password.

**Full guide:** [Getting Started](https://saturn-vpn.github.io/guide/getting-started) · [Panel Installation](https://saturn-vpn.github.io/panel/installation) · [Client Guides](https://saturn-vpn.github.io/clients/) · [Protocol](https://saturn-vpn.github.io/protocol/)

## Repositories

- **[saturn](https://github.com/saturn-vpn/saturn)** — Rust v1.0.0 protocol core (`saturn-core`), QUIC/H3 + TCP/TLS H2 node (`saturn-node`), user-space TUN stack, admin API, and C-ABI/JNI crate (`saturn-ffi`).
- **[saturn-panel](https://github.com/saturn-vpn/saturn-panel)** — Python control panel and independent compact Go server panel (`saturn-server-panel`) with one-command install, stable `/s/<token>` share links, routing, and API.
- **[saturn-client-shared](https://github.com/saturn-vpn/saturn-client-shared)** — Portable .NET 10 core (v2.0.0), Ed25519, `saturn://v1` codec, subscription client, routing, and shared ViewModels.
- **Platform clients (v2.0.0):** [saturn-client-windows](https://github.com/saturn-vpn/saturn-client-windows) (WPF), [saturn-client-macos](https://github.com/saturn-vpn/saturn-client-macos) (Avalonia), [saturn-client-android](https://github.com/saturn-vpn/saturn-client-android) (`VpnService` + JNI), [saturn-client-ios](https://github.com/saturn-vpn/saturn-client-ios) (`NEPacketTunnelProvider` + `SaturnCore.xcframework`).
- **[saturn-vpn.github.io](https://github.com/saturn-vpn/saturn-vpn.github.io)** — Documentation source for [saturn-vpn.github.io](https://saturn-vpn.github.io/).

## Security

Report vulnerabilities privately via GitHub Security Advisories on the affected repository. Do not post share links, tokens, or private keys in public issues. See [SECURITY.md](https://github.com/saturn-vpn/.github/blob/main/SECURITY.md).
