# Google Pixel 9 MY LTE Optimization

A KernelSU / Magisk module for enabling enhanced LTE Carrier Aggregation on Google Pixel 9 Series devices using the `lte_400907661` UE capability configuration.

This module is mainly intended for Malaysia telco usage and aims to unlock:

* LTE DL CA up to **6xCA**
* LTE UL CA up to **3xCA**
* Modified LTE UE capability combo for `lte_400907661`

## What This Module Does

This module replaces the LTE UE capability configuration file:

```text
/system/vendor/firmware/uecapconfig/lte_400907661.binarypb
```

The modified configuration adds LTE CA combinations that may allow supported Malaysian networks to use higher downlink and uplink carrier aggregation combinations, depending on actual network support, tower configuration, signal condition, and device modem behaviour.

## Supported Device

This module is intended for:

* Google Pixel 9 Series
* Devices using the `lte_400907661` LTE UE capability configuration
* Rooted devices with KernelSU or Magisk

> This module is not guaranteed to work on every Pixel 9 variant, firmware version, carrier, or region.

## Current Tested / Observed Status

At the current moment, **CelcomDigi does not seem to have 6xCA available yet**.

Observed working behaviour:

* **5xCA DL** works normally
* **2xCA UL** works normally
* **3xCA UL** is not yet activated on RAN
* 6xCA support is added in the UE capability combo, but actual activation depends on whether the network supports and schedules it

Modified combo reference and screenshots:

[UECaps modified combo reference](https://uecapability.smartphonecombo.it/view/multi/?id=badffe54-99be-4d3b-97a3-3e88873d724c)

The below speedtest performed with Singtel hi! Prepaid and roam on CelcomDigi (502 16)
<p align="center">
<img width="49%" alt="Screenshot_20260610-155416" src="https://github.com/user-attachments/assets/3d0a701f-6d57-49be-8e94-028a5b15cae1" />
<img width="49%" alt="Screenshot_20260610-160357" src="https://github.com/user-attachments/assets/1a5463eb-59d9-4d7d-9427-5a7d9b3415f7" />
</p>


## Latest Release

Download the latest module from the GitHub Releases page:

[Download latest release](https://github.com/samleong123/p9-5400-my-lte/releases/latest)

Latest release highlights:

* Merged APAC combo
* Added 6xCA combo:

```text
1A + 3A + 3A + 7A + 7A + 8A
```

With MIMO configuration:

```text
4 + 4 + 4 + 2 + 2 + 2
```

Supported UL CA combinations:

```text
1A + 3A
1A + 7A
```

## Required Pre-Module

Before installing this module, install `p9uecapnull_mod` first.

The purpose of `p9uecapnull_mod` is to remove PLMN-specific UE capability assignment and allow the device to fall back to the platform default configuration.

Install order:

1. Install `p9uecapnull_mod`
2. Reboot if required
3. Install this module
4. Reboot again

`p9uecapnull_mod` is available in this repository:

[p9uecapnull_mod.zip](https://github.com/samleong123/p9-5400-my-lte/blob/main/p9uecapnull_mod.zip)

## Installation Guide

### Magisk

1. Download the latest module ZIP from [Releases](https://github.com/samleong123/p9-5400-my-lte/releases/latest).
2. Open Magisk.
3. Go to **Modules**.
4. Tap **Install from storage**.
5. Select the downloaded module ZIP.
6. Reboot your device.

### KernelSU

1. Download the latest module ZIP from [Releases](https://github.com/samleong123/p9-5400-my-lte/releases/latest).
2. Open KernelSU.
3. Go to **Modules**.
4. Install the module ZIP.
5. Reboot your device.

### KernelSU v3 and Above

For **KernelSU v3 and above**, you must install **Hybrid Mount** first.

Recommended setup:

1. Install **Hybrid Mount**.
2. Choose **OverlayFS** mode, preferably.
3. Install `p9uecapnull_mod`.
4. Reboot if required.
5. Install this module.
6. Reboot your device.

## Verifying Carrier Aggregation

You may verify LTE CA behaviour using tools such as:

* Network Signal Guru
* UE capability parser / UECaps viewer

Actual CA activation depends on:

* Carrier support
* Tower configuration
* Band availability
* Signal quality
* Network load
* Device modem behaviour
* Current firmware and radio configuration

## Important Notes

* Root is required.
* This module modifies modem-related UE capability configuration.
* 6xCA being present in the UE capability does not guarantee that the network will activate 6xCA.
* Carrier aggregation is controlled by both the phone and the network.
* Use at your own risk.
* Make sure you know how to remove Magisk / KernelSU modules from recovery or safe mode in case of boot issues.

## Uninstallation

To uninstall:

1. Open Magisk or KernelSU.
2. Disable or remove this module.
3. Reboot your device.

If you also want to restore PLMN-specific assignment behaviour, remove `p9uecapnull_mod` as well.

## Credits

* Module by Sam
* APAC combo merged from `jason_akw`
* UECaps viewer reference: [uecaps.hennes.xyz](https://uecaps.hennes.xyz/)

## Disclaimer

This project is provided for testing, research, and personal device optimization purposes only.

The author is not responsible for any device issues, network issues, modem instability, loss of service, bootloops, or other problems caused by installing this module. Install only if you understand the risks of modifying rooted Android system/vendor behaviour.

