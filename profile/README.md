# Arches

Open-source embedded Linux platform for **NVIDIA Jetson**, from [SOCCENTRIC](https://github.com/Soccentric). It covers the whole path from board to fleet: Yocto image, hardware abstraction layer, on-device services, test server, dashboard, Python SDK and cloud management.

**Project site:** https://soccentric-arches.github.io/ · **Target:** NVIDIA Jetson (reference carrier: Orin NX / Nano with an STM32F767 co-processor)

## Start here

| If you want to | Go to |
|---|---|
| Build and flash an image | [Arches-OS: getting started](https://github.com/soccentric-arches/Arches-OS/blob/master/docs/getting-started.md) |
| Use or extend the hardware APIs | [Arches-HAL: getting started](https://github.com/soccentric-arches/Arches-HAL/blob/master/docs/getting-started.md) |
| Collect and view test results | [Arches-Server: getting started](https://github.com/soccentric-arches/Arches-Server/blob/master/docs/getting-started.md) |
| Script a board from Python | [Arches-PySDK: getting started](https://github.com/soccentric-arches/Arches-PySDK/blob/master/docs/getting-started.md) |
| Look at the board design | [Arches-Hardware-Reference-Design](https://github.com/soccentric-arches/Arches-Hardware-Reference-Design) |

## How it fits together

```mermaid
flowchart LR
  PySDK["Arches-PySDK"] -->|gRPC| Client["Arches-Client"]
  Client["Arches-Client"] -->|gRPC results| Server["Arches-Server"]
  Client["Arches-Client"] -->|built on| HAL["Arches-HAL"]
  Client["Arches-Client"] -->|Unix socket| Instrumentation["Arches-Instrumentation"]
  HAL["Arches-HAL"] -->|Unix socket| Instrumentation["Arches-Instrumentation"]
```

Only connections confirmed in the code are drawn. Server and PySDK generate their gRPC code from the HAL `protos/`, and `Arches-OS` builds the image through `meta-arches`.

## Repositories

### Image build

| Repository | What it does |
|---|---|
| [Arches-OS](https://github.com/soccentric-arches/Arches-OS) | Yocto/kas build that produces the Linux image, SDK and SWUpdate (OTA) packages |
| [meta-arches](https://github.com/soccentric-arches/meta-arches) | Yocto layer with the Arches recipes and images. It builds HAL, Client, Instrumentation, and packages Configuration |

### On the device

| Repository | What it does |
|---|---|
| [Arches-HAL](https://github.com/soccentric-arches/Arches-HAL) | C++ hardware abstraction and validation library; holds the Protobuf/gRPC contracts (`protos/`) |
| [Arches-Client](https://github.com/soccentric-arches/Arches-Client) | C++ daemon on the board: runs hardware tests through the HAL, streams results to the server and serves `HalService` |
| [Arches-Configuration](https://github.com/soccentric-arches/Arches-Configuration) | WebConfig: on-device configuration daemon (`webconfigd`) with a web UI |
| [Arches-Instrumentation](https://github.com/soccentric-arches/Arches-Instrumentation) | On-device management and observability: the `istate` hub and its spoke daemons |

### Server, tools and fleet

| Repository | What it does |
|---|---|
| [Arches-Server](https://github.com/soccentric-arches/Arches-Server) | C++ backend that collects results from devices and stores them in SQLite |
| [Arches-Dashboard](https://github.com/soccentric-arches/Arches-Dashboard) | Next.js operator console for runs, results, logs and reports |
| [Arches-PySDK](https://github.com/soccentric-arches/Arches-PySDK) | Typed Python client (`arches-sdk`) for running hardware tests from your own machine |
| [Arches-HQ](https://github.com/soccentric-arches/Arches-HQ) | Fleet management: API, agent gateway and web app |

### Hardware

| Repository | What it is |
|---|---|
| [Arches-Hardware-Reference-Design](https://github.com/soccentric-arches/Arches-Hardware-Reference-Design) | Jetson Orin NX/Nano and STM32F767 robotics carrier board and enclosure, revision A (KiCad, FreeCAD) |

### Website

| Repository | What it is |
|---|---|
| [soccentric-arches.github.io](https://github.com/soccentric-arches/soccentric-arches.github.io) | Source of the project site |

## Current status

- Arches-Dashboard expects a REST API that Arches-Server does not yet provide (it currently serves gRPC only).
- Arches-HQ and Arches-Instrumentation use different HQ protocols and are not yet connected.

## Contributing and support

- **Bugs and ideas:** open an issue in the repository concerned, before starting significant work.
- **Pull requests:** fork, branch from `master`, keep each one to a single change, and say how you tested it. See the [contributing guide](https://github.com/soccentric-arches/.github/blob/master/CONTRIBUTING.md). SOCCENTRIC may ask you to sign a contributor license agreement before merging.
- **Security problems:** do not open a public issue. Follow the [security policy](https://github.com/soccentric-arches/.github/blob/master/SECURITY.md).
- **Contact:** hello@soccentric.com

## License

Free under AGPL-3.0 for personal use, education, research and prototyping; for closed-source products, contact info@soccentric.com for a production license. Software is dual licensed: [AGPL-3.0-only](https://github.com/soccentric-arches/.github/blob/master/LICENSE), or a [proprietary license](https://github.com/soccentric-arches/.github/blob/master/LICENSE-PROPRIETARY.md) for use on other terms, such as keeping your source closed. The hardware design repositories state their own license. Third-party code keeps its own license.
