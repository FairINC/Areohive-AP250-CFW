# Aerohive AP250 — OpenWrt Development

![Status](https://img.shields.io/badge/status-experimental-orange)
![Device](https://img.shields.io/badge/device-AP250-blue)
![OpenWrt](https://img.shields.io/badge/OpenWrt-development-blue)
![Firmware](https://img.shields.io/badge/HiveOS-10.6r1a-green)

## Overview

This project investigates the feasibility of porting OpenWrt to the Aerohive AP250 enterprise wireless access point.

The primary objective is to extend the useful lifespan of enterprise networking hardware by providing an open-source, locally managed, subscription-free firmware alternative.

The long-term goal is to support centralized management through platforms such as OpenWISP, allowing individuals, businesses, schools, nonprofits, and community networks to repurpose existing enterprise wireless infrastructure.

## Project Status

**Experimental — active research and development.**

There is currently no working OpenWrt firmware image produced by this project.

Do not attempt to install firmware intended for other Aerohive devices on the AP250.

## Hardware Information

| Component | Specification |
|---|---|
| Manufacturer | Aerohive Networks |
| Model | AP250 |
| Hardware revision tested | 01 |
| Manufacturing date of test unit | 2017-08-24 |
| Memory | Approximately 512 MiB |
| Processor | Pending verification |
| Architecture | Pending verification |
| NAND flash | Pending verification |
| Wireless chipset | Pending verification |
| Ethernet interfaces | 2 |
| Power | PoE |
| Serial console | Available |
| Bootloader version | 0.0.4.71 |
| TPM version | 1.2.66.4 |
| Current firmware | HiveOS 10.6r1a |
| Backup firmware | HiveOS 10.6r1 |

## Development Progress

### Phase 1 — Initial Research

- [x] Obtain AP250 hardware
- [x] Factory reset test device
- [x] Establish administrative SSH access
- [x] Disable CAPWAP cloud communication
- [x] Enable local web management
- [x] Identify installed firmware versions
- [x] Identify bootloader version
- [x] Investigate HiveOS CLI capabilities
- [x] Investigate TFTP network boot parameters
- [x] Establish development environment
- [x] Clone OpenWrt source code
- [x] Configure and locally test TFTP server
- [x] Identify potential OpenWrt reference devices

### Phase 2 — Hardware and Firmware Analysis

- [ ] Establish physical serial console communication
- [ ] Capture complete boot logs
- [ ] Access U-Boot
- [ ] Identify exact processor
- [ ] Identify wireless chipsets
- [ ] Identify Ethernet controller
- [ ] Identify NAND flash geometry
- [ ] Document memory layout
- [ ] Document flash partition layout
- [ ] Extract original kernel
- [ ] Extract original initramfs
- [ ] Back up hardware-specific configuration
- [ ] Back up radio calibration data
- [ ] Establish reliable recovery procedure

### Phase 3 — OpenWrt Development

- [ ] Confirm appropriate OpenWrt target
- [ ] Create AP250 device tree
- [ ] Create AP250 device definition
- [ ] Compile experimental kernel
- [ ] Compile experimental initramfs
- [ ] Boot OpenWrt from RAM
- [ ] Establish Ethernet connectivity
- [ ] Establish wireless connectivity
- [ ] Implement persistent storage
- [ ] Implement firmware installation procedure
- [ ] Implement firmware recovery procedure

### Phase 4 — Validation and Deployment

- [ ] Validate both wireless radios
- [ ] Validate Ethernet interfaces
- [ ] Validate VLAN support
- [ ] Validate PoE operation
- [ ] Validate LED functionality
- [ ] Validate reset button
- [ ] Conduct stability testing
- [ ] Integrate OpenWISP
- [ ] Test centralized firmware deployment
- [ ] Prepare upstream OpenWrt contribution

## Potential OpenWrt Targets

The Broadcom bcm53xx target is currently being investigated as a potential development platform. This remains unconfirmed until the AP250 processor is positively identified.

Existing OpenWrt devices being investigated as potential reference implementations include:

- Cisco Meraki MR26
- Cisco Meraki MR32
- Luxul XAP-1610
- Netgear R7000

These devices are reference candidates only. Their firmware images are not considered compatible with the AP250.

## Development Environment

Development is being conducted using Ubuntu Linux.

Tools include:

- Git
- GCC
- Clang
- Binwalk
- U-Boot Tools
- Device Tree Compiler
- SquashFS Tools
- MTD Utilities
- Picocom
- Minicom
- TFTP Server
- OpenWrt Build System

## Related Research

This project builds upon existing community research into Aerohive hardware and firmware.

- Aerohacking: https://github.com/hall757/aerohacking
- Aerohive Firmware Research: https://github.com/hall757/aerohive_firmware_downloader
- Aerohive AP230 Research: https://github.com/Heisath/aerohive-ap230
- OpenWrt: https://github.com/openwrt/openwrt
- OpenWISP: https://github.com/openwisp

Credit belongs to the original researchers and contributors whose work has made further investigation possible.

## Project Principles

- Preserve original hardware functionality where possible.
- Establish recovery procedures before modifying persistent storage.
- Prefer reversible, RAM-based experiments.
- Document successful and unsuccessful experiments.
- Clearly distinguish verified findings from assumptions.
- Avoid distributing proprietary firmware or device-specific credentials.
- Contribute reusable findings to the open-source community.

## Disclaimer

This is an independent research project and is not affiliated with Aerohive Networks, Extreme Networks, or the OpenWrt project.

Firmware modification may permanently damage hardware, invalidate warranties, or result in wireless regulatory violations.

All experiments should be performed on hardware that the researcher owns or is authorized to modify.

## Contributing

Contributions, hardware documentation, boot logs, driver research, device tree development, and reproducible test results are welcome.

Please identify the hardware revision and firmware version when submitting findings.