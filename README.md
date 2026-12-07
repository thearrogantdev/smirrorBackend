# sMirror Backend

Pre-built **C++20** smart-mirror daemon releases and OTA update artifacts for **sMirror** (Raspberry Pi 4 / Pi 5 / Linux `aarch64`).

> **Source Code & Development:** All source code, issues, and merge requests live on **GitLab**: [`gitlab.com/tad-group/smirror`](https://gitlab.com/tad-group/smirror).
> This GitHub repository distributes **official pre-built release binaries** and OTA update manifests.

---

## Quick Start & Documentation

For installation instructions (`install.sh` / `update.sh`), sample configurations, and the full project overview, see [**`thearrogantdev/sMirror`**](https://github.com/thearrogantdev/sMirror).

---

## Downloads (End Users)

Pre-compiled release archives and `update-back-*.json` manifests are published in the [**Releases**](https://github.com/thearrogantdev/smirrorBackend/releases) tab.

* **Backend Releases:** [smirrorBackend Releases](https://github.com/thearrogantdev/smirrorBackend/releases)
* **Mirror Display UI Releases:** [smirrorFrontend Releases](https://github.com/thearrogantdev/smirrorFrontend/releases)
* **Companion / Web App Releases:** [smirrorApp Releases](https://github.com/thearrogantdev/smirrorApp/releases)

---

## System Architecture

sMirror is built as a modular **C++20** edge daemon paired with a **Flutter** embedded display UI and a **Flutter** web/companion configurator, communicating over WebSockets with zero-copy **FlatBuffers** schemas.

```text
smirrorApp (Flutter Web / Companion) ──┐
                                       ├── FlatBuffers over WebSocket ──▶ sMirror (C++20 Edge Daemon)
smirrorFrontend (Flutter Pi Display) ──┘                                       │
                                                                               ▼
                                                                   Managed Cloud Gateway (SaaS)
```

### Modular Source Repositories (GitLab — `AGPL-3.0`)

| Repository | Responsibility |
|---|---|
| [`smirror`](https://gitlab.com/tad-group/smirror) | Main C++20 daemon, FlatBuffers WS services, OTA updater, system controller, cloud client |
| [`servicecore`](https://gitlab.com/tad-group/servicecore) | Service-locator / DI factory code-generation framework, config parser, logging |
| [`cmakebase`](https://gitlab.com/tad-group/cmakebase) | Shared CMake presets, compiler flags, and CPM external dependency definitions |
| [`baseservices`](https://gitlab.com/tad-group/baseservices) | Concurrent / synchronized execution pipelines and ImGui desktop simulation |
| [`hardwareservices`](https://gitlab.com/tad-group/hardwareservices) | Hardware bus abstractions (`GPIO`, `I2C`, `UART`, `LED`, `OpenCV` camera, Linux resources) |
| [`recognitionservices`](https://gitlab.com/tad-group/recognitionservices) | Face recognition, `Waveshare` fingerprint, `LD2410` mmWave presence, `PAJ7620` gestures |
| [`secretservice`](https://gitlab.com/tad-group/secretservice) | MbedTLS encryption, software TPM key sealing, and optional BYO OAuth secret provider |
| [`storageservices`](https://gitlab.com/tad-group/storageservices) | Local ObjectBox persistence for users, encrypted tokens, and binary assets |
| [`smirrorFrontend`](https://gitlab.com/tad-group/smirrorFrontend) | Embedded Flutter smart-mirror display UI (`flutter-pi`) |
| [`smirrorapp`](https://gitlab.com/tad-group/smirrorapp) | Browser-served companion & configuration app |
| [`smirrorWire`](https://gitlab.com/tad-group/smirrorWire) | Shared FlatBuffers schemas, generated Dart code, and widget IDs |

---

## License

Licensed under **GNU Affero General Public License v3.0 (`AGPL-3.0`)** with the Section 7 ObjectBox linking exception (`COPYING.ADDITIONAL`). See the source repository on [GitLab](https://gitlab.com/tad-group/smirror) for full license and CLA details.
