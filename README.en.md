# app_template

[简体中文](README.md) | **English**

GMSSH micro-app template repository. **Each branch is one complete micro-app** (frontend + backend + packaging). No nested directories at the branch root.

> Part of the **GMSSH (极目桌面) ecosystem** · Website <https://www.gm.cn> · Docs <https://doc.gm.cn> · Community <https://hub.gm.cn>

## Branch Directory

| Branch | App | Layout | Description |
|---|---|---|---|
| [portMap](../../tree/portMap) | Port Map | `web/` + `backend/` | Visualize listening TCP/UDP ports as a node graph grouped by address; click a node to see owning process, user and command line |
| [systemScore](../../tree/systemScore) | System Score | `frontend/` + `backend/` | One-click benchmark: CPU single/multi-core, memory, disk, sustained load — composite score out of 10000 |
| [sshFootprint](../../tree/sshFootprint) | SSH Footprint | `web/` + `backend/` | Read-only SSH auth activity stats: success/failure counts, time distribution, top suspicious source IPs, raw log forensics |
| [attackRadar](../../tree/attackRadar) | Attack Radar | `web/` + `backend/` | 3D globe / 2D plane dual view attack visualization |
| [domainToolbox](../../tree/domainToolbox) | Domain Toolbox | `web/` + `backend/` | Run 9 real network checks for one domain (registration, DNS, multi-source DNS, reachability, SSL cert, ports, redirect chain, mail, DNSSEC), radial topology view, fully read-only |
| [webmasterToolbox](../../tree/webmasterToolbox) | Webmaster Toolbox | `web/` + `backend/` | Daily webmaster/ops toolset (DNS, ping, port, cert expiry, WHOIS) plus text utilities (JSON, Base64, hash, timestamp) — all real data, no mocks |

## How to Use

Pick a branch, copy it as the starting point of your own micro-app, then develop with the GMSSH SDKs (see the [main repository](https://github.com/GMSSH/GMSSH) `sdk/` directory).
