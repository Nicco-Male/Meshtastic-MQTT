# Meshtastic MQTT Directory

[![Daily MQTT checks](https://github.com/Nicco-Male/Meshtastic-MQTT/actions/workflows/check.yml/badge.svg)](https://github.com/Nicco-Male/Meshtastic-MQTT/actions/workflows/check.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

**An open, community-maintained directory of public Meshtastic MQTT brokers, with automated daily connectivity checks.**

Find community-operated MQTT brokers around the world, check their current status, and contribute corrections or new endpoints. The directory is independent of the Meshtastic project and does not operate any of the listed brokers.

**[Live dashboard](https://nicco-male.github.io/Meshtastic-MQTT/)** · **[Broker registry](catalog/brokers.json)** · **[Latest checks (JSON)](data/status.json)** · **[90-day history (JSON)](data/history.json)** · **[Contribute](CONTRIBUTING.md)**

## Public Meshtastic world map

Meshtastic MQTT network activity is also available on **[WorldMap](https://worldmap.niccomale.it/map)**, a public network map. This broker directory monitors MQTT connectivity independently of the map.

## What is monitored?

The `Check community MQTT brokers` GitHub Actions workflow runs daily at **05:17 UTC** (subject to GitHub scheduling delays) and can also be started manually. It directly connects to registered public broker endpoints using only **operator-published community credentials**, or anonymous access when explicitly available.

- **Read-only MQTT:** CONNECT and SUBSCRIBE only. No PUBLISH, message forwarding, local MQTT bridges, or access to private servers.
- **Safe credentials:** Only shared accounts publicly authorized by the operator may be listed. Never submit personal accounts, access tokens, LAN addresses, or private broker credentials.
- **Minimal data:** Save connection and subscription outcomes, counts of observed messages, and timestamps; **never collect or publish message payloads**.
- **Meaningful health states:** A broker that accepts connections and subscriptions but has no messages during the observation window is **ONLINE / IDLE**, not offline.
- **Limited claims:** A non-retained message on an MQTT topic containing `/2/e/` suggests Meshtastic traffic; payloads are not decoded or authenticated.

## Latest broker checks

The table below is generated automatically from the registry and latest daily observations. **UNTESTED** means GitHub Actions has not completed a check yet. An error observed from a GitHub-hosted runner does not mean the broker is unavailable everywhere.

<!-- STATUS_TABLE_START -->
| Country | Broker | Topic | Status | Last 30 checks |
|---|---|---|---|---|
| AM | `mqtt.msh.am:1883` | `msh/#` | **ONLINE / IDLE** | 100% |
| AU | `mqtt.peeringsa.net:1883` | `msh/ANZ/SA/#` | **SUBSCRIBE DENIED** | 0% |
| BG | `bgmesh.swat-bg.org:1883` | `msh/#` | **SUBSCRIBE DENIED** | 0% |
| BG | `meshqtt.motaba.net:1883` | `msh/Bulgaria/#` | **LIVE · MESH** | 100% |
| CL | `mqtt.meshchile.cl:1883` | `msh/CL/#` | **LIVE · MESH** | 77% |
| CN | `mqtt.mess.host:1883` | `msh/CN/#` | **DNS ERROR** | 0% |
| CO | `mqtt.meshcolombia.co:1883` | `msh/CO/#` | **LIVE · MESH** | 100% |
| CZ | `mqtt.aperturelab.cz:1883` | `msh/CZ/#` | **ONLINE / IDLE** | 100% |
| DE | `nrw.iot-root.de:1883` | `msh/#` | **ONLINE / IDLE** | 100% |
| DE | `mqtt.mesh-sh.de:1883` | `msh/EU_868/DE/S-H/#` | **LIVE · MESH** | 100% |
| ES | `mqtt.mesh.comunidadeozulo.org:1883` | `msh/EU_868/#` | **LIVE · MESH** | 100% |
| ES | `mqtt.meshtastic.es:1883` | `msh/EU_868/#` | **ACCESS DENIED** | 0% |
| GB | `mqtt.cumbriacq.com:1883` | `msh/EU_868/#` | **TCP TIMEOUT** | 0% |
| HR | `mqtt.cromesh.eu:1883` | `msh/EU_868/9A/#` | **LIVE · MESH** | 100% |
| IT | `mqtt.loraitalia.it:1883` | `msh/EU_868/IT/#` | **SUBSCRIBE DENIED** | 0% |
| NL | `mqtt.meshnet.nl:1883` | `msh/EU_868/NL/#` | **DNS ERROR** | 0% |
| NL | `mqtt.meshtnet.nl:1883` | `msh/EU_868/NL/#` | **DNS ERROR** | 0% |
| PL | `loranet.pl:1883` | `msh/PL/#` | **LIVE · MESH** | 100% |
| PT | `mqtt.meshtastic.pt:1883` | `msh/#` | **ACCESS DENIED** | 0% |
| PT | `iot.meshtastic.pt:1883` | `msh/#` | **TCP TIMEOUT** | 0% |
| RO | `mqtt.meshmap.ro:1883` | `msh/EU_868/#` | **ONLINE / IDLE** | 100% |
| SE | `mqtt.meshat.se:1883` | `msh/#` | **ONLINE / IDLE** | 100% |
| SI | `mqtt.meshnet.si:1883` | `msh/EU_868/SI/#` | **ONLINE / IDLE** | 100% |
| US | `mqtt.csramsh.net:1883` | `msh/US/GA/csramsh/#` | **ONLINE / IDLE** | 97% |
| US | `mqtt.ctmesh.org:1883` | `msh/US/CT/#` | **ONLINE / IDLE** | 100% |
| US | `mqtt.chimesh.org:1883` | `msh/US/IL/Chi/#` | **LIVE · MESH** | 97% |
| US | `mqtt.meshstl.org:1883` | `msh/US/MeshSTL/#` | **LIVE / OTHER** | 100% |
| US | `mqtt.neomesh.org:1883` | `msh/#` | **ONLINE / IDLE** | 100% |
| US | `mqtt.nyme.sh:1883` | `msh/US/NY/#` | **ONLINE / IDLE** | 100% |
| US | `mqtt.nashme.sh:1883` | `msh/#` | **ONLINE / IDLE** | 100% |
| US | `mqtt.northernmichmesh.org:8883` | `msh/US/MI/NMI/#` | **ONLINE / IDLE** | 100% |
| US | `mqtt.rrmesh.net:1883` | `msh/#` | **ONLINE / IDLE** | 23% |
| US | `mqtt.scmesh.us:1883` | `msh/US/SC/#` | **ONLINE / IDLE** | 100% |
| US | `mqtt.socalmesh.org:1883` | `msh/US/CA/socalmesh/#` | **LIVE · MESH** | 100% |
<!-- STATUS_TABLE_END -->

## Why do some brokers deny access?

An access-denied status means that this public test account was refused authentication or SUBSCRIBE permission. It **does not** mean the MQTT broker is offline. Broker operators may intentionally restrict subscriptions or change public credentials. This directory respects those restrictions and never bypasses access controls. The check is from GitHub Actions, so network-based limits may produce different results elsewhere.

## MQTT root topics vs. probe subscriptions

A Meshtastic device's **MQTT root topic** defines where it publishes data. It is **not automatically a permission to subscribe** to the whole namespace. This directory independently attempts a read-only MQTT subscription and shows that specific filter as **Probe subscription**.

- **Spain:** Documented root `msh/EU_868`; the published username and password match the directory, but authentication is rejected from GitHub Actions.
- **Portugal:** Documented root `msh`; the published username and password match the directory, but authentication is rejected from GitHub Actions.
- **LoRaItalia:** Documented roots are `msh/EU_868/{nodeID}` and `msh/EU_433/{nodeID}`, with the node ID **without an exclamation mark**. The old `msh/EU_868/IT/#` directory subscription is **not** the operator's documented root; it is retained only as the previously attempted probe filter.
- **BG Mesh:** Documented as uplink-only with downlink disabled. A rejected read-only subscription is expected.
- **SA:MUG / Peering SA:** The published `uplink` account and root `msh/ANZ/SA` are from a **legacy guide**. Reader permissions remain unconfirmed.

The Meshtastic **encryption** option controls mesh payload handling and is not the MQTT **TLS** setting. All five of these guides specify no MQTT TLS in the configurations shown (where stated). Neither changing the topic nor turning off TLS fixes a `CONNACK 135` authentication refusal.

## Documented limitations of selected public accounts

The directory reports **actual MQTT results**, even when restrictions are intentional. Public credentials used for uploading node telemetry do not necessarily grant full broker read access. The notes below link to operator documentation, not to unverified workarounds.

| Broker | Public-account limitation |
|---|---|
| [Meshtastic Spain](https://meshtastic.es/docs/mapas/) | Official node credentials are still documented, but GitHub Actions receives CONNACK 135; subscriber access is not confirmed. |
| [Meshtastic Portugal](https://meshtastic.pt/getstarted) | Published credentials receive CONNACK 135 from GitHub Actions. The [operator documents automated IPv4 restrictions](https://meshtastic.pt/unblock); the cause of this specific refusal remains unconfirmed. |
| [LoRaItalia](https://www.loraitalia.it/d0b9f8a5-7046-4dfd-bab5-61c6fac55dc8/) | The operator documents per-node MQTT root topics; the directory's former subscription filter is refused; the documented root is per node. |
| [BG Mesh Bulgaria](https://meshmap.motaba.net/) | The operator explicitly documents an uplink-only broker with downlink disabled; SUBSCRIBE denial is expected. |
| [SA Mesh Australia](https://wiki.samesh.au/meshtastic/mqtt-gateways) | Historical credentials are for an `uplink` account; read access is unconfirmed and the tested SUBSCRIBE is refused. |

For connectivity-monitoring purposes these endpoints stay listed. The daily checker does not bypass ACLs, try leaked credentials, or publish MQTT data.

## Status definitions

| Status | Meaning |
|---|---|
| **LIVE / MESH TOPIC** | A non-retained PUBLISH was observed on a `msh/.../2/e/...`-style topic. |
| **LIVE / OTHER** | A non-retained PUBLISH was observed on another topic, such as a status or map topic. |
| **ONLINE / IDLE** | MQTT CONNACK and SUBACK succeeded, but no new messages appeared during the listening window. |
| **ACCESS DENIED** | The broker rejected authentication or a subscription. |
| **CONNECTION ERROR** | DNS, TCP, TLS, protocol or timeout error. This is a single probe result, not an uptime guarantee. |
| **UNTESTED** | The broker has not yet been checked by GitHub Actions. |

The 30-check indicator in the dashboard is the percentage of recent tests with successful connection and subscription, **not an independently audited SLA**.

## Add or update a broker

Open a pull request modifying [`catalog/brokers.json`](catalog/brokers.json), and include a public source documenting the broker and its access policy. Prefer a restricted read-only topic to a broad `#` subscription. See the [contribution guidelines](CONTRIBUTING.md).

To validate locally, no private broker is required:

```bash
python -m pip install -r requirements.txt
python -m unittest discover -s tests -v
python scripts/check_brokers.py --only colombia --wait 15
python scripts/render.py
```

The sample probe contacts a public broker on the Internet. To validate the registry without making network requests, run only the unit tests.

## Run the directory on GitHub

1. Use **Actions → Check community MQTT brokers → Run workflow** for an initial check.
2. Under **Settings → Pages → Build and deployment**, select **Deploy from a branch**, then choose `main` and `/docs`.
3. The workflow commits refreshed `README.md`, `data/status.json`, `data/history.json` and `docs/index.html` to the default branch, using GitHub's built-in `GITHUB_TOKEN` and `contents: write` permission.

No user-operated MQTT server or third-party tokens are required. If commits are rejected, check branch protection and repository Actions settings.

## Limitations and operator policy

- The monitor measures accessibility **from GitHub-hosted runners**, not RF coverage or worldwide connectivity. Operators may intentionally block public-cloud IP ranges.
- Tests run daily and listen only briefly. Lack of observed traffic does **not** mean a broker is inactive.
- GitHub may delay scheduled runs; scheduled workflows in inactive public repositories may be disabled after 60 days without repository activity. See [GitHub Actions scheduling documentation](https://docs.github.com/en/actions/reference/events-that-trigger-workflows#schedule).
- **Broker operators:** If your endpoint is incorrectly listed or you would like it removed, open an issue or a pull request. We respect operator-defined access limitations.

## License and attribution

[MIT License](LICENSE). Software and directory data are provided as-is. Meshtastic is a separate project and its trademarks belong to their respective owners. This directory is not officially affiliated with Meshtastic.
