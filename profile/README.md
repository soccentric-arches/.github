# Arches

Open-source embedded Linux platform for **NVIDIA Jetson Orin**, from [SOCCENTRIC](https://github.com/Soccentric).

Arches-OS builds the device image from meta-arches. On the device, Arches-Client uses Arches-HAL to check the hardware and reports to Arches-Server, which Arches-Dashboard displays. Arches-Configuration and Arches-Instrumentation manage the device, and Arches-HQ manages a fleet.

Start with [Arches-OS](https://github.com/soccentric-arches/Arches-OS), which builds and flashes the image. Its README lists the known gaps.

Project site: https://soccentric-arches.github.io/

## Repositories

| Repository | Purpose |
|---|---|
| [Arches-OS](https://github.com/soccentric-arches/Arches-OS) | Builds the Linux image, SDKs and update packages (Yocto, kas) |
| [meta-arches](https://github.com/soccentric-arches/meta-arches) | Yocto layer with the image recipes and board configuration |
| [Arches-HAL](https://github.com/soccentric-arches/Arches-HAL) | Hardware abstraction library and gRPC definitions (C++) |
| [Arches-Client](https://github.com/soccentric-arches/Arches-Client) | On-device client that runs hardware checks (C++) |
| [Arches-Server](https://github.com/soccentric-arches/Arches-Server) | Collects and manages test data (C++, PostgreSQL) |
| [Arches-Dashboard](https://github.com/soccentric-arches/Arches-Dashboard) | Web console for the server |
| [Arches-PySDK](https://github.com/soccentric-arches/Arches-PySDK) | Python SDK for the client |
| [Arches-Configuration](https://github.com/soccentric-arches/Arches-Configuration) | WebConfig, the on-device configuration service |
| [Arches-Instrumentation](https://github.com/soccentric-arches/Arches-Instrumentation) | On-device management and observability services |
| [Arches-HQ](https://github.com/soccentric-arches/Arches-HQ) | Fleet management |
| [Arches-Hardware-Reference-Design](https://github.com/soccentric-arches/Arches-Hardware-Reference-Design) | Reference board and enclosure |

## Licensing

Free under AGPL-3.0 for personal use, education, research and prototyping. For closed-source products, contact info@soccentric.com for a production license.

Contributions are welcome: see the [contributing guide](https://github.com/soccentric-arches/.github/blob/master/CONTRIBUTING.md). Report security problems as described in the [security policy](https://github.com/soccentric-arches/.github/blob/master/SECURITY.md), not in a public issue.
