# BBB Modbus Industrial IoT Gateway

BeagleBone Black gateway built on a hardened Yocto image that reads Modbus data over UART and publishes secure MQTT telemetry over Ethernet or Wi-Fi.

## Portfolio Purpose

This repository is an Embedded Systems project scaffold for the Rheslar portfolio. It is designed to become a hardware-backed project with build output, validation logs, and reviewable implementation evidence.

## Stack

- BeagleBone Black
- Yocto
- Modbus
- UART
- MQTT/TLS
- Industrial IoT

## Quick Start

```bash
cmake -S . -B build
cmake --build build
./build/bbb_modbus_industrial_iot_gateway
python -m unittest discover -s tests
```

## Implementation Slices

- Native starter executable that exposes the project identity, stack, and validation target.
- Architecture document with control boundaries, data flow, safety assumptions, and evidence plan.
- Unit smoke test that keeps source, docs, and CI files present as the repo grows.
- GitHub Actions workflow for configure, build, executable smoke run, and repository validation.

## Evidence Target

Factory-style serial telemetry ingestion, secure cloud publishing, and BBB-specific hardened image deployment.

## Remote

Intended public repository: https://github.com/rheslar1/bbb-modbus-industrial-iot-gateway
