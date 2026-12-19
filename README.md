# ATBM6031 Wi-Fi driver for Tanix TX1 / ARES Lite

> **Experimental release candidate:** [v0.1.0-rc.1](https://github.com/unknown3228/atbm6031-tanix-tx1/releases/tag/v0.1.0-rc.1)
>
> ATBM6031 SDIO Wi-Fi driver integration for Tanix TX1 / ARES Lite, Linux 7.2.3 (aarch64).

## Project status

A working driver candidate was tested on the target device in November 2026.

The tested candidate is identified as `ares-lite-sdio-noconfirm-litefw-wdevfix-registerfix`.

Driver module:
- `atbm603x_wifi_sdio.ko`
- dependency: `libarc4.ko`
- expected kernel: `7.2.3 SMP preempt mod_unload aarch64`
- SDIO device: vendor `007A`, device `6011`

### Confirmed on-device observations

The November 18–19, 2026 test logs recorded:
- module insertion succeeded;
- embedded Lite SDIO firmware initialized;
- `wlan0` was registered, reported carrier present, and reached UP state;
- authentication and association succeeded;
- RX and TX traffic counters increased;
- the previously reproduced cfg80211/wiphy/RTNL deadlock was not observed after the registerfix changes.

The candidate has **not** yet passed a complete stability qualification.

### Known open issues

- Wi-Fi availability after cold reboot / early SDIO initialization is not fully resolved.
- Long-duration stability, DHCP/IP persistence, repeated cold boots, P2P, suspend/resume, and recovery tests remain incomplete.
- A warning `wsm_write_mib fail !!! mibId=4132` was observed.
- A later test candidate using external `fw.bin` timed out during WSM startup (`-110`); the working Lite path used embedded Lite SDIO firmware. Do not treat that failed candidate as the working build.
- Network manager / supplicant / DHCP service interactions have not been isolated as the cause of IP instability.

## Important technical changes in the registerfix candidate

The working candidate included these compatibility / locking changes:
- use `cfg80211_register_netdevice()` for interface registration;
- use `cfg80211_unregister_wdev()` for interface teardown;
- replace direct netdev address copies with `eth_hw_addr_set()`;
- hold `wiphy_lock()` while creating initial interfaces under RTNL, then release it before RTNL unlock.

These changes addressed the reproduced registration deadlock and netdev address warning in the tested path.

## Build and target environment

- Target: Tanix TX1 / ARES Lite
- Architecture: aarch64
- Kernel: 7.2.3
- Driver: ATBM6031 SDIO
- Module: `atbm603x_wifi_sdio.ko`
- Firmware mode for the working candidate: embedded Lite SDIO firmware
- Build options recorded: `LOAD_FW=y NOTXCONFIRM=y`

## Test policy

Target-device tests are performed using autonomous scripts from USB/SD media, with logs written to the same removable media or to explicitly selected persistent internal storage for later collection. Do not require SSH or manual remote shell sessions for target testing.

Source analysis, patching, and cross-compilation are performed on the Linux build PC. Keep candidate module versions separate; do not overwrite earlier candidates.

## Release package

Download `atbm6031-tanix-tx1-v0.1.0-rc.1.tar.gz` from the [release page](https://github.com/unknown3228/atbm6031-tanix-tx1/releases/tag/v0.1.0-rc.1). It contains the tested driver and libarc4 modules, checksums, corresponding source, build notes and license notices. GitHub's automatically generated source archives contain the repository documentation. The driver source is in the attached package.

Archive SHA-256: `c391839c185fe95861f76d1d91135f9f6bc9df8829e0661cfa336787b71faaaf`

## Source and licensing

The driver is based on [OpenIPC/atbm_60xx](https://github.com/OpenIPC/atbm_60xx) at `70d6dec035e6cbe701ec552b0e17d36b0d879c69`. The package preserves individual source notices and includes the upstream MIT and GPL version 2 license texts. The embedded firmware bytes match the upstream Lite SDIO header at that revision. Independent vendor confirmation of firmware redistribution terms is unavailable.

The release is experimental. Early SDIO discovery after reboot remains unreliable, and long-duration stability and suspend/resume remain unqualified.

## Historical project record

The development history spans multiple ChatGPT conversations titled **“Установка модуля WiFi”** and numbered continuations. A consolidated, source-linked engineering chronology is still being assembled. This README records only the verified project facts currently available; it is not a substitute for the complete chat archive or raw target logs.

## Language

This page is in English.
