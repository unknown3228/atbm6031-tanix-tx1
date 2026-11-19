# ATBM6031 Wi-Fi driver for Tanix TX1 / ARES Lite

> **Status: private development repository — not a public release.**
>
> This repository is being prepared to document and maintain the ATBM6031 SDIO Wi-Fi driver work for Tanix TX1 / ARES Lite running Linux 7.2.3 (aarch64).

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

## Repository contents and release gate

This repository is being staged. The complete corresponding modified driver source, exact upstream revision, and provenance / redistribution terms for the embedded Lite firmware still need to be verified.

**No top-level license is declared yet.** The module's `MODULE_LICENSE("GPL")` metadata alone does not establish the license of every source file or the embedded firmware. Do not add a guessed license or publish binaries / firmware until provenance and redistribution permissions are confirmed.

Before a public release:
1. add the complete corresponding source for the exact tested binary;
2. identify the upstream repository and exact commit / source provenance;
3. verify the license of the driver source and embedded firmware separately;
4. remove device-specific identifiers and private raw logs;
5. document reproducible build steps and test evidence.

## Current release classification

- GitHub visibility: **Private**
- Release tag: none
- Public release: **not authorized / not ready**
- Working candidate: tested, but not fully qualified for long-term stability

## Historical project record

The development history spans multiple ChatGPT conversations titled **“Установка модуля WiFi”** and numbered continuations. A consolidated, source-linked engineering chronology is still being assembled. This README records only the verified project facts currently available; it is not a substitute for the complete chat archive or raw target logs.

## Language

The main project documentation is being prepared in English and Russian. See `README-RU.md` when added.
