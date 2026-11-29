![BLACKARCH OPS | SimpleX Secure Communications](<BlackArch Ops_ Tor Communications Network.png>)

<h1 align="center">BlackArch OPS | SimpleX</h1>
<p align="center"><strong>BLACKARCH OPS | Research &amp; Investigation</strong></p>

<p align="center">
  <a href="https://blackarch.org/"><img alt="BlackArch" src="https://img.shields.io/badge/BlackArch-101015?style=for-the-badge&amp;logo=archlinux&amp;logoColor=E82127"></a>
  <a href="https://archlinux.org/"><img alt="Arch Linux" src="https://img.shields.io/badge/Arch_Linux-101015?style=for-the-badge&amp;logo=archlinux&amp;logoColor=E82127"></a>
  <img alt="SimpleX" src="https://img.shields.io/badge/SimpleX-101015?style=for-the-badge&amp;logoColor=E82127&amp;logo=simplex">
  <img alt="Privacy" src="https://img.shields.io/badge/Privacy-101015?style=for-the-badge&amp;logoColor=E82127&amp;logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgd2lkdGg9IjI0IiBoZWlnaHQ9IjI0IiBmaWxsPSJub25lIiBzdHJva2U9IiNFODIxMjciIHN0cm9rZS13aWR0aD0iMiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIj48cGF0aCBkPSJNMTIgMmw5IDR2NmMwIDUtNCA4LTkgMTAtNS0yLTktNS05LTEwVjZ6TTggMTJsMyAzIDUtNiIvPjwvc3ZnPg%3D%3D">
  <img alt="Secure Communications" src="https://img.shields.io/badge/Secure_Communications-101015?style=for-the-badge&amp;logoColor=E82127&amp;logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgd2lkdGg9IjI0IiBoZWlnaHQ9IjI0IiBmaWxsPSJub25lIiBzdHJva2U9IiNFODIxMjciIHN0cm9rZS13aWR0aD0iMiIgc3Ryb2tlLWxpbmVjYXA9InJvdW5kIiBzdHJva2UtbGluZWpvaW49InJvdW5kIj48cmVjdCB4PSI1IiB5PSIxMCIgd2lkdGg9IjE0IiBoZWlnaHQ9IjExIiByeD0iMiIvPjxwYXRoIGQ9Ik04IDEwVjZhNCA0IDAgMCAxIDggMHY0TTEyIDE0djMiLz48L3N2Zz4%3D">
</p>

[Español](README.es.md) · [GitHub profile](https://github.com/Sylviomanuel-netizen)

Independent installation and privacy guide for SimpleX Chat on BlackArch and Arch Linux.

> **PRIVACY FIRST:** Protect endpoints, verify downloads and preserve recovery options. Encryption and Tor are complementary controls, not guarantees of anonymity.

## Project at a glance

| **FIELD** | **DETAILS** |
|:---|:---|
| Research focus | Secure communications and metadata minimization |
| Platform | BlackArch / Arch Linux, x86-64 focus |
| Interfaces | Terminal client and desktop AppImage |
| Network | Direct connection or optional Tor SOCKS proxy |
| Local protection | Encrypted databases, passphrase management and disk encryption |
| Status | Documentation release; commands reviewed against upstream documentation, not freshly executed in this publication |

## 01 / Security architecture

| **LAYER** | **FUNCTION** | **BOUNDARY** |
|:---|:---|:---|
| End-to-end encryption | Protects message content between clients | Does not protect a compromised endpoint |
| Connection identities | No network-wide user identifier required | Contacts and shared invitations can still reveal identity |
| SMP messaging relays | Transport messages between clients | Relay operators may observe some network metadata |
| XFTP file relays | Transfer encrypted attachments | Files can contain identifying metadata |
| Optional Tor proxy | Reduces exposure of client IP to messaging relays | Not a system-wide VPN; calls may bypass proxy |
| Local database | Protects stored conversation data | Passphrase storage and device security matter |

## 02 / Installation prerequisites

| **CHECK** | **COMMAND / ACTION** |
|:---|:---|
| Architecture | `uname -m` |
| Existing client | `command -v simplex-chat` |
| Existing FUSE compatibility | `pacman -Q fuse2` |
| Download provenance | Choose a stable release from official links below |
| Recovery | Preserve existing application binaries and data before replacing anything |

### Terminal client (CLI)

Download the Linux CLI binary appropriate to your architecture from [official stable releases](https://github.com/simplex-chat/simplex-chat/releases). Upstream Linux binaries target particular distributions; compatibility with a rolling-release Arch host must be checked. Verify the release using upstream verification materials when available. A locally computed SHA-256 alone is not proof of authenticity.

In the download directory, rename the verified binary to `simplex-cli-download`, then install it only if the destination is unused:

```bash
mkdir -p "$HOME/.local/bin"
if [ ! -e "$HOME/.local/bin/simplex-chat" ]; then
  install -m 0755 ./simplex-cli-download "$HOME/.local/bin/simplex-chat"
else
  printf 'Existing client preserved; review update procedure.\n'
fi
"$HOME/.local/bin/simplex-chat" -h
```

Ensure `~/.local/bin` is in your PATH, or use the full path. Start the client with `simplex-chat` for a direct connection, or use the optional proxy workflow below if required by your privacy plan.

### Desktop AppImage

Select the Linux AppImage from [official downloads](https://simplex.chat/downloads/). After verification, use its actual filename (the example assumes it was renamed to `SimpleX.AppImage`):

```bash
chmod u+x ./SimpleX.AppImage
./SimpleX.AppImage
```

If an older AppImage requires FUSE 2 compatibility, consult the [Arch fuse2 package](https://archlinux.org/packages/extra/x86_64/fuse2/) and install through the normal supported Arch package-update workflow if needed. Do not disable sandboxing or weaken system controls to make an application launch.

## 03 / Private networking

Tor is optional. If you already use a VPN, firewall or managed network, assess the combined routing and trust model before changing it. Never disable established protections just to connect.

| **CONTROL** | **CONFIGURATION** |
|:---|:---|
| Tor provider | Install the distribution's `tor` package if needed, following [ArchWiki](https://wiki.archlinux.org/title/Tor) |
| Service | On a standard systemd Arch setup, inspect `systemctl status tor.service`; start the service only if authorized |
| Listener | Confirm the local SOCKS endpoint with `ss -ltn '( sport = :9050 )'` |
| Proxy verification | Optional check: `curl --proxy socks5h://127.0.0.1:9050 --fail https://check.torproject.org/api/ip` |
| CLI | `simplex-chat -x` uses the documented default Tor proxy; confirm flags with local help |
| Desktop | Network & servers: enable SOCKS proxy, select the verified local address and port |
| Onion hosts | Prefer available onion relay addresses according to the selected Tor configuration |
| Voice/video | Do not assume calls use SOCKS; avoid calls if the proxy boundary is required |

The Tor check verifies the path of that curl request only. Test SimpleX relay connectivity separately using the app's network settings and a consenting test contact. A successful message is not proof of leak-free routing; if Tor is mandatory, stop using the client when proxy verification fails rather than silently reverting to direct connections.

## 04 / Privacy and endpoint hardening

| **AREA** | **RECOMMENDATION** |
|:---|:---|
| Profile | Use a minimal display name and review profile sharing; incognito profiles are optional |
| Contact verification | Share invitations through a trusted channel and compare contact security codes where supported |
| Database | Set a strong unique passphrase; consider disabling saved passphrase on desktop |
| Screen protection | Lock the workstation and limit sensitive notification previews |
| Storage | Keep the home directory on encrypted storage; restrict backup access |
| Files | Verify unexpected attachments and review metadata before sharing |
| Network | Review private routing and IP-protection options; defaults may vary by version |
| Updates | Use supported releases, retain recovery copies and review migration notes |

## 05 / Backup and recovery

| **PHASE** | **ACTION** |
|:---|:---|
| Prepare | Record client version and store the database passphrase securely; loss can prevent recovery |
| Desktop export | Open Chat data > Database passphrase & export; export to protected storage |
| Resume | Restart chat from the application after export if it remains paused |
| CLI backup | Stop the client and preserve the entire selected data directory, including both chat and agent databases |
| Protect | Encrypt backups separately and restrict access; exports may include attachments and settings |
| Restore | Preserve current data first; importing replaces the destination database |
| Validate | Confirm recovery with a disposable test profile rather than activating a duplicate live identity |

Do not run independent copies of the same active database on two devices. Restoring an old database may disrupt established conversations. Use the supported migration or device-linking workflow where appropriate.

## 06 / Troubleshooting and verification

| **SYMPTOM** | **CHECK / RESPONSE** |
|:---|:---|
| CLI command not found | Check `command -v simplex-chat` and PATH |
| Binary will not run | Verify architecture, upstream compatibility and trusted download |
| AppImage fails | Inspect launch output and FUSE requirements; do not bypass security controls |
| Proxy connection fails | Confirm Tor service, loopback SOCKS listener and app network settings |
| Contact cannot connect | Verify invitation validity with the contact and check relay availability |
| Database error | Stop, preserve current data and consult upstream recovery guidance |
| Update regression | Preserve binaries and database backups; never assume an older binary can open a migrated database |

| **ACCEPTANCE CHECK** | **EXPECTED EVIDENCE** |
|:---|:---|
| CLI | Local help opens and version is recorded |
| Desktop | Verified AppImage launches under the normal user |
| Messaging | Consenting test contact exchanges messages |
| Proxy (optional) | Local SOCKS endpoint and application connectivity checked |
| Recovery | Export or backup verified without duplicating a live identity |

## References and independence

[SimpleX upstream](https://github.com/simplex-chat/simplex-chat) · [Official downloads](https://simplex.chat/downloads/) · [CLI reference](https://simplex.chat/docs/cli.html) · [Privacy and security](https://simplex.chat/docs/guide/privacy-security.html) · [Network settings](https://simplex.chat/docs/guide/app-settings.html) · [Data management](https://simplex.chat/docs/guide/managing-data.html) · [ArchWiki Tor](https://wiki.archlinux.org/title/Tor)

This repository is independent of SimpleX Chat, BlackArch, Arch Linux and Tor Project. It distributes documentation, not modified clients or production security guarantees. See [Security](SECURITY.md) and [Changelog](CHANGELOG.md).

**BLACKARCH OPS | Protect. Verify. Preserve.**

[BLACKARCH OPS profile](https://github.com/Sylviomanuel-netizen) · [BlackArch installation](https://github.com/Sylviomanuel-netizen/BlackArch-Installation-Guide) · [LUKS encryption](https://github.com/Sylviomanuel-netizen/BlackArch-LUKS-Encryption) · [Whonix](https://github.com/Sylviomanuel-netizen/Whonix-Installation-Guide) · [VM hardening](https://github.com/Sylviomanuel-netizen/BlackArch-VM-Hardening-Guide) · [Versión en español](README.es.md)
