<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img alt="Horizon Security" src="assets/banner-light.svg" width="100%">
  </picture>
</p>

<p align="center">
  An IP address attacks one of your servers. Block it on all of them.
</p>

<p align="center">
  <a href="https://github.com/Fat2Nash/horizon-releases/releases"><img alt="Release" src="https://img.shields.io/github/v/release/Fat2Nash/horizon-releases?include_prereleases&filter=v*&style=flat-square&label=release&color=0f766e"></a>
  <a href="#requirements"><img alt="Platforms" src="https://img.shields.io/badge/linux-amd64%20%7C%20arm64-0f766e?style=flat-square"></a>
  <a href="#verifying-a-release"><img alt="Signed" src="https://img.shields.io/badge/releases-signed-16a34a?style=flat-square"></a>
  <a href="./LICENSE"><img alt="License" src="https://img.shields.io/badge/license-MIT-64748b?style=flat-square"></a>
</p>

<p align="center">
  <a href="https://fat2nash.github.io/horizon-security/en/docs">Documentation</a> ·
  <a href="https://fat2nash.github.io/horizon-security/en/docs/quickstart">Quickstart</a> ·
  <a href="https://fat2nash.github.io/horizon-security/en/docs/reference/api">API reference</a> ·
  <a href="https://github.com/Fat2Nash/horizon-releases/issues">Issues</a>
</p>

---

Horizon brings the attacks, the blocked addresses and the firewall of all your Linux servers into a single console that
you host yourself. It drives the tools you already have (**fail2ban**, **ipset**, **iptables** or **nftables**,
**nginx**, Apache) and replaces none of them. It is made for anyone running one or more servers exposed to the
Internet, alone or in a small team.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/console-threats-dark.png">
    <img alt="The Threats page of the console: the addresses attacking the servers, with their attempts, their risk score and whether they are blocked" src="assets/console-threats-light.png" width="100%">
  </picture>
  <br>
  <sub>The real console, filled with test data.</sub>
</p>

## Current version: 0.1.0-beta.6

Public beta, published on December 30, 2026. [What changes](https://fat2nash.github.io/horizon-security/en/docs/changelog#010-beta6-december-30-2026)

- **Faster fleet bans**: servers that are online apply a ban made for the whole fleet within seconds, instead of about
  a minute, and a temporary fleet ban now leaves the firewall when it ends.
- **Reputation lists that stay in place**: servers keep their lists while the master restarts.
- **Passkeys that work**: the browser used to refuse signing in with a passkey, alone or as a second factor.

> [!IMPORTANT]
> This version fixes security flaws. Install it from any earlier beta, on the master first, then on the agents. The
> [changelog](https://fat2nash.github.io/horizon-security/en/docs/changelog#010-beta6-december-30-2026) lists what to check
> afterwards, in your accounts, in nginx and in your jails.

Horizon is young: until version 1.0, the interface and the API may change from one beta to the next. If you want to look
before you trust it, start in
[observation mode](https://fat2nash.github.io/horizon-security/en/docs/guides/observation): Horizon analyses and decides,
but applies nothing on the servers.

## What you no longer do server by server

| You want to | With Horizon |
| --- | --- |
| Block an address everywhere | A single ban, for one server, a group, servers chosen by labels or the whole fleet. You see on which servers it is really applied. |
| Know why it is blocked | Its page gives the reason, the duration, where the decision came from and its history on every server. |
| Block without being there | Automatic rules that read like a sentence, with longer bans for repeat offenders. Try them on past events before turning them on. |
| Change a firewall rule | Horizon refuses a rule that would cut your SSH access, and rolls back if you do not confirm. |
| Protect your own addresses | A single allowlist, followed by the rules, Horizon's own blocks, fail2ban and, once you declare it in nginx, its rate limits. Horizon does not ban an address on it, unless you override the check yourself. |

Also included: IP reputation lists and a risk score, alerts (email, Slack, Discord, Teams, Telegram, ntfy, Gotify,
webhooks), master backups (local, SFTP, S3, Borg, restic and more), settings shared by a group or the whole fleet,
on-demand search in the servers' logs, security updates for the tools it drives, and an audit log.

The console runs on a [REST API](https://fat2nash.github.io/horizon-security/en/docs/reference/api) described by an
[OpenAPI](https://fat2nash.github.io/horizon-security/openapi.json) file. Your scripts can use it with API keys limited to
the permissions and servers you choose.

## Installation

Install the master on a Debian or Ubuntu server:

```bash
curl -fsSL https://github.com/Fat2Nash/horizon-releases/releases/latest/download/install.sh | sudo sh
```

The script checks the system, downloads the release and verifies its signature and checksum before writing anything.
It then sets up PostgreSQL and the systemd service, and prints a one-time link to the web wizard that finishes the
setup: administrator account, web access and the first protected server.

Then add your servers from **Infrastructure › Servers › Add a server**. The command shown there installs the agent
from your own master, with its binary and certificate authority pinned.

<details>
<summary>Other ways to install</summary>

<br>

| Use case | Command |
| --- | --- |
| A specific beta | `curl -fsSL https://github.com/Fat2Nash/horizon-releases/releases/download/v<version>/install.sh \| sudo sh -s -- --version <version>` |
| Unattended (Ansible, cloud-init) | `… \| sudo sh -s -- --non-interactive --admin-password-file /root/horizon-admin.pass` |
| Offline server | download the archive and its `.minisig`, then `sudo sh install.sh --from-archive horizon_<version>_linux_amd64.tar.zst` |
| Move an existing install | `sudo sh install.sh --import horizon.hzb` (from `horizon export`) |

See [Install the master](https://fat2nash.github.io/horizon-security/en/docs/quickstart/master) and
[Unattended install](https://fat2nash.github.io/horizon-security/en/docs/quickstart/unattended).

</details>

## How it works

```mermaid
flowchart LR
    U([Browser or script]) -->|HTTPS| W
    subgraph M[Master]
        direction TB
        W[Web console + REST API]
        D[(PostgreSQL)]
        W --- D
    end
    A1 & A2 & A3 -->|gRPC over mTLS| M
    subgraph S1[Web server]
        A1[Agent] --> T1[fail2ban · nftables · nginx]
    end
    subgraph S2[Mail server]
        A2[Agent] --> T2[fail2ban · iptables]
    end
    subgraph S3[Any server]
        A3[Agent] --> T3[fail2ban · ipset]
    end
```

The **master** is a single binary with the web console built in. Each server runs a lightweight **agent** with its own
certificate: it reports what the machine sees and applies what the master decides, with the tools already in place.
Agents call the master, never the other way round, so the servers you protect have no port to open.

Log files stay on the servers. The master keeps the security events taken from them (address, time, account tried,
request with its secrets masked) and searches the rest on demand.

## Requirements

| | |
| --- | --- |
| Master | Debian 12 or 13, Ubuntu 22.04 or 24.04 (amd64 or arm64) with systemd |
| Protected servers | Linux with systemd (amd64 or arm64): Debian, Ubuntu, RHEL, Rocky, openSUSE… |
| Privileges | root or sudo |
| Database | PostgreSQL, installed by the script, or an existing database |
| Network | an HTTPS reverse proxy in front of the web console; ports 8443 and 50051 of the master (by default) reachable from your servers |

## Verifying a release

Every artifact is signed with [minisign](https://jedisct1.github.io/minisign/) (Ed25519). `install.sh` verifies
signatures on its own; to check a download by hand:

```bash
minisign -Vm horizon_<version>_linux_amd64.tar.zst -P <public key>
minisign -Vm SHA256SUMS -P <public key> && sha256sum -c SHA256SUMS --ignore-missing
```

Release public key (stable and beta):

```text
RWQoNgViztHg4F3FhwpkzghDM4rLIesHbdaXExmrmIV8fYsq1dfrXo8q
```

An archive whose signature does not match this key is not a Horizon release. Do not install it.

<details>
<summary>Release contents</summary>

<br>

| File | Purpose |
| --- | --- |
| `install.sh` | master installer, with the release key embedded |
| `horizon_<version>_linux_{amd64,arm64}.tar.zst` + `.minisig` | master (web interface included) and agent binaries |
| `channel-{stable,beta}.json` + `.minisig` | channel manifest read by the installer and by automatic updates |
| `SHA256SUMS` + `.minisig` | checksums of every file |
| `*.sbom.json` | software bill of materials |

The rolling **`beta`** release always holds the `install.sh` and `channel-beta.json` of the latest beta: it is the
fixed address the installer and `horizon update` read for the beta channel.

</details>

## Updating

The master watches its release channel through a signed manifest. Updates run from **Administration › System** or with
`sudo horizon update apply`: a backup is taken first, health is checked afterwards, and Horizon goes back to the previous
version by itself if the new one is not healthy. Agents are updated from the master in waves.

A beta follows the beta channel, which also includes stable releases. Masters installed with 0.1.0-beta.1 or
0.1.0-beta.2 follow the stable channel: switch them to beta once (**Administration › System › Updates**, or
`sudo horizon update apply --channel beta`), or run the install command again.

## Documentation

The full documentation is available in [English](https://fat2nash.github.io/horizon-security/en/docs) and
[French](https://fat2nash.github.io/horizon-security/fr/docs): installation, guides, CLI and configuration reference,
REST API and security model.

## Support

- **Bugs and questions**: [open an issue](https://github.com/Fat2Nash/horizon-releases/issues) and include the output
  of `sudo horizon doctor`, which contains no secrets.
- **Security vulnerabilities**: report them privately through **Security › Report a vulnerability** in this
  repository, never in a public issue. See the
  [disclosure policy](https://fat2nash.github.io/horizon-security/en/docs/security/disclosure).

## License

[MIT](./LICENSE) © Fat2Nash
