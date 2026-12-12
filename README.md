# Banlumo GZ1621V2 integration resources

The [Banlumo GZ1621V2](https://www.banlumo.com/#product-gz1621v2) is a five-finger dexterous hand with 16 active degrees of freedom and 21 joints. This repository provides Python and ROS 2 integration resources.

[English brochure](https://www.banlumo.com/assets/gz1621v2-brochure-en.pdf) · [中文彩页](https://www.banlumo.com/assets/gz1621v2-brochure-zh.pdf)

For OEM or ODM projects, contact Banlumo to discuss the minimum initial order quantity and custom development requirements.

**Status: development preview. No hardware validation or production release.**

## Start with your configuration

Contact **Banlumo — hello@banlumo.com** with your hand model, hardware revision, firmware, host OS, ROS distribution and intended task. Website: https://www.banlumo.com/

GZ1621V2 is the current commercial product designation. This source retains RH16 package names. Match the exact hardware revision and firmware to the source before use; the commercial model name does not establish compatibility.

## What is included

- Python controller, CAN and kinematics sources.
- ROS messages, services, launch/config files and URDF descriptions.
- English integration checklist and a proposed mixed-item sorting evaluation.
- An offline source validator that does not connect to hardware.

Precompiled libraries, C++ sources, mesh archives and motion-running shell scripts are not included in this edition. URDF visual mesh references may require separately supplied assets. This is not a complete, tested plug-and-play SDK.

## Review and build

Run the offline checks first:

```bash
python3 tools/validate_source.py
```

The upstream guide references ROS 2 Humble. ROS, Linux dependencies and a supported CAN adapter must be provisioned separately. After reviewing dependencies in each package.xml, in a suitable ROS 2 environment:

```bash
cd ros2_ws
colcon build --symlink-install
```

Building does not establish compatibility. Do not launch controller or motion-test nodes until the configuration-specific wiring, supply, mounting, operating limits and stop procedure have been verified. See [integration checklist](docs/INTEGRATION.md).

## Contact and feedback

For selection, software questions and service coordination, contact Banlumo first. Include reproducible steps and sanitized logs; do not submit credentials, identity documents or confidential customer data in issues.

## Attribution and license

This is a Banlumo-maintained derivative integration edition, not original hardware or firmware. Upstream copyright and MIT permissions remain in [LICENSE](LICENSE). Provenance and the pinned source version are recorded in [UPSTREAM.json](UPSTREAM.json). Banlumo changes are recorded in [CHANGELOG.md](CHANGELOG.md). Third-party dependencies retain their own licenses.

## Other Banlumo source families

- [RH15 C++ / ROS 2 source](https://github.com/StevenAgYin/banlumo-rh15-sdk)
- [RH6 C++ / ROS 2 source](https://github.com/StevenAgYin/banlumo-rh6-sdk)

These are separate hardware/software families, not interchangeable SDKs. Check each repository’s license, missing runtime prerequisites and configuration notes.
