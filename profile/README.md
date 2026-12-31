<p align="center">
  <img src="https://raw.githubusercontent.com/saturn-vpn/.github/main/assets/banners/org.svg" alt="Saturn VPN" width="100%" />
</p>

<p align="center">
  <a href="https://saturn-vpn.github.io/"><img src="https://img.shields.io/badge/docs-saturn--vpn.github.io-8B5CF6" alt="Website & Docs" /></a>
  <a href="https://github.com/saturn-vpn/saturn/releases/latest"><img src="https://img.shields.io/badge/protocol-v1.0.1-5B8DEF" alt="Protocol v1.0.1" /></a>
  <a href="https://github.com/saturn-vpn/saturn-panel/releases/latest"><img src="https://img.shields.io/badge/panel-26.12.29-6C9CFF" alt="Panel 26.12.29" /></a>
  <a href="https://saturn-vpn.github.io/clients/"><img src="https://img.shields.io/badge/clients-v2.0.1-512BD4" alt="Clients v2.0.1" /></a>
  <a href="https://github.com/saturn-vpn/.github/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT%20%2F%20Apache--2.0-10D99B" alt="License" /></a>
</p>

<p align="center">
  <a href="https://saturn-vpn.github.io/">Website</a> ·
  <a href="https://saturn-vpn.github.io/guide/getting-started">Getting Started</a> ·
  <a href="https://saturn-vpn.github.io/protocol/">Protocol</a> ·
  <a href="https://saturn-vpn.github.io/panel/">Panel</a> ·
  <a href="https://saturn-vpn.github.io/clients/">Clients</a> ·
  <a href="https://github.com/saturn-vpn/.github/blob/main/CONTRIBUTING.md">Contributing</a> ·
  <a href="https://github.com/saturn-vpn/.github/blob/main/SECURITY.md">Security</a>
</p>

# Saturn VPN

**One command. One link. One connect button.** Independent, high-speed, censorship-resistant VPN protocol (`SATURN v1.0.1` in Rust), one-command self-hosted control panels (`saturn-panel` in Python & Go), and native clients for Windows, macOS, Android, and iOS backed by a shared `.NET 10` core.

## Visual preview

<table>
  <tr>
    <td align="center" width="25%"><img src="https://raw.githubusercontent.com/saturn-vpn/saturn-vpn.github.io/main/docs/public/images/screenshot-dark.png" alt="Saturn VPN client dark theme" /><br/><sub><strong>Dark theme</strong></sub></td>
    <td align="center" width="25%"><img src="https://raw.githubusercontent.com/saturn-vpn/saturn-vpn.github.io/main/docs/public/images/screenshot-connected.png" alt="Saturn VPN client connected over QUIC" /><br/><sub><strong>Connected (QUIC)</strong></sub></td>
    <td align="center" width="25%"><img src="https://raw.githubusercontent.com/saturn-vpn/saturn-vpn.github.io/main/docs/public/images/screenshot-light.png" alt="Saturn VPN client light theme" /><br/><sub><strong>Light theme</strong></sub></td>
    <td align="center" width="25%"><img src="https://raw.githubusercontent.com/saturn-vpn/saturn-vpn.github.io/main/docs/public/images/panel-invite.png" alt="Saturn one-click HTTPS invite page" /><br/><sub><strong>HTTPS invite page</strong></sub></td>
  </tr>
</table>

<p align="center">
  <img src="https://raw.githubusercontent.com/saturn-vpn/saturn-vpn.github.io/main/docs/public/images/panel-dashboard.png" alt="Saturn self-hosted control panel dashboard" width="88%" />
</p>

## Architecture

```mermaid
flowchart LR
  Clients["Clients (Windows · macOS · Android · iOS)"] -->|"HTTPS share link / subscription"| Panel["saturn-panel (Python or Go)"]
  Clients -->|"QUIC/H3 + TCP/TLS H2 fallback"| Server["saturn-server v1.0.1 (Rust)"]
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

| Component | Repository | Version | License | Stack | Docs & Releases |
| --- | --- | --- | --- | --- | --- |
| **SATURN Protocol** | [saturn](https://github.com/saturn-vpn/saturn) | `v1.0.1` | MIT | Rust (`saturn-core`, `saturn-node`, `saturn-ffi`) | [Docs](https://saturn-vpn.github.io/protocol/) · [Releases](https://github.com/saturn-vpn/saturn/releases/latest) |
| **Control Panel** | [saturn-panel](https://github.com/saturn-vpn/saturn-panel) | `26.12.29` | Apache-2.0 | Python + Go (`saturn-server-panel`) | [Docs](https://saturn-vpn.github.io/panel/) · [Releases](https://github.com/saturn-vpn/saturn-panel/releases/latest) |
| **Shared Client Core** | [saturn-client-shared](https://github.com/saturn-vpn/saturn-client-shared) | `v2.0.1` | MIT | Portable `.NET 10` (`net10.0`) | [Docs](https://saturn-vpn.github.io/clients/shared-core) · [Releases](https://github.com/saturn-vpn/saturn-client-shared/releases/latest) |
| **Windows Client** | [saturn-client-windows](https://github.com/saturn-vpn/saturn-client-windows) | `v2.0.1` | MIT | `.NET 10`, WPF, Wintun, DPAPI | [Docs](https://saturn-vpn.github.io/clients/windows) · [Releases](https://github.com/saturn-vpn/saturn-client-windows/releases/latest) |
| **macOS Client** | [saturn-client-macos](https://github.com/saturn-vpn/saturn-client-macos) | `v2.0.1` | MIT | `.NET 10`, Avalonia 11, Keychain | [Docs](https://saturn-vpn.github.io/clients/macos) · [Releases](https://github.com/saturn-vpn/saturn-client-macos/releases/latest) |
| **Android Client** | [saturn-client-android](https://github.com/saturn-vpn/saturn-client-android) | `v2.0.1` | MIT | `.NET 10` Android, `VpnService`, JNI | [Docs](https://saturn-vpn.github.io/clients/android) · [Releases](https://github.com/saturn-vpn/saturn-client-android/releases/latest) |
| **iOS Client** | [saturn-client-ios](https://github.com/saturn-vpn/saturn-client-ios) | `v2.0.1` | MIT | `.NET 10` iOS, `NEPacketTunnelProvider` | [Docs](https://saturn-vpn.github.io/clients/ios) · [Releases](https://github.com/saturn-vpn/saturn-client-ios/releases/latest) |
| **Documentation** | [saturn-vpn.github.io](https://github.com/saturn-vpn/saturn-vpn.github.io) | — | MIT | VitePress | [Live Site](https://saturn-vpn.github.io/) |

## Security & community

Report vulnerabilities privately via GitHub Security Advisories on the affected repository. Do not post share links, tokens, or private keys in public issues. See [SECURITY.md](https://github.com/saturn-vpn/.github/blob/main/SECURITY.md), [CONTRIBUTING.md](https://github.com/saturn-vpn/.github/blob/main/CONTRIBUTING.md), [SUPPORT.md](https://github.com/saturn-vpn/.github/blob/main/SUPPORT.md), and [CODE_OF_CONDUCT.md](https://github.com/saturn-vpn/.github/blob/main/CODE_OF_CONDUCT.md).
