# RealSense D555 Early Access Firmware

Release notes and errata for **RealSense D555 Early Access firmware**.

> **Downloads are on the RealSense website:**
> [Early Access Firmware Release D500](https://dev.realsenseai.com/docs/firmware-early-access-release-d500/)
>
> This repository holds the release notes and known issues only. It does not host firmware binaries.

## What's here

| Path | Contents |
| --- | --- |
| [`ERRATA.md`](ERRATA.md) | Known issues and limitations, updated for each release |
| [`releases/`](releases/) | Release notes, one file per firmware version |
| [Releases tab](../../releases) | One GitHub Release per firmware version, with a link to its download package |

To get notified about new firmware, click **Watch → Custom → Releases** at the top of this page.

## Download package contents

Each package downloaded from the website is a zip with:

- `rvp-flash-dfu-release-signed-<version>.img`: the signed firmware image
- `RELEASE_NOTES.md`: the release notes for this version (same as `releases/<version>.md`)
- the RealSense firmware license / legal notice

## Updating the camera firmware

<!-- TODO: link to the official D555 firmware update guide -->
See the RealSense documentation for how to update D555 firmware with `rs-fw-update` or the RealSense Viewer.

## Early Access disclaimer

Early Access firmware is pre-release software, provided for evaluation. It may contain known issues (see [`ERRATA.md`](ERRATA.md)) and is not intended for production deployments.

## Reporting issues

Report problems with Early Access firmware on the [librealsense issue tracker](https://github.com/realsenseai/librealsense/issues). Include the firmware version, the SDK version, the connection type (USB / Ethernet-DDS) and the host OS.
