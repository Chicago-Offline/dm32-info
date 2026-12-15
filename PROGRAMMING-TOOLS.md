# DM-32UV Programming Tools

Comparison of programming/CPS options for the Baofeng DM-32UV.

- **OEM CPS** — Baofeng's official Windows CPS ([download area](https://www.baofengradio.com/pages/download))
- **NeonPlug** — web-based CPS, [neonplug.app](https://neonplug.app) · [repo](https://github.com/infamy/NeonPlug)
- **qdmr** — open-source GUI DMR programmer, [dm3mat.de/software/qdmr](https://dm3mat.de/software/qdmr/) · [repo](https://github.com/hmatuschek/qdmr)
- **DM-32UV Web CPS Studio** — web-based CPS for factory-firmware DM-32UV, [dm32-program.pages.dev](https://dm32-program.pages.dev/) · [repo](https://github.com/K-Rebel/dm32uv-web-cps)

| Feature | OEM CPS | NeonPlug | qdmr | DM-32UV Web CPS Studio |
|---------|---------|----------|------|------------------------|
| Platform | Windows | Browser (Web Serial) | Linux / macOS / Windows | Browser (Web Serial) |
| Install required | Yes | No (runs in browser; offline single-file available) | Yes | No (runs in browser; offline single-file available) |
| Connection | USB | USB (Web Serial); BLE where the radio supports it | USB | USB (Web Serial) |
| Read codeplug | ✅ | ✅ | ✅ (on supported radios) | ✅ |
| Write codeplug | ✅ | ✅ | ✅ (on supported radios) | ✅ |
| Firmware flashing | ✅ | ❌ | ❌ | ❌ |
| Codeplug file format | Proprietary | `.neonplug` (zipped JSON) + CHIRP CSV | qdmr text config / YAML | JSON + CHIRP CSV |
| CHIRP CSV import/export | ? | ✅ | ? | ✅ |
| Repeater DB / location import | ? | ✅ (smart import) | ? | ✅ |
| Bulk table editing | ? | ✅ | ✅ | ✅ |
| Open source | ❌ | ✅ | ✅ | ✅ |

> `?` = not yet confirmed for the DM-32UV specifically. NeonPlug feature set per its [README](https://github.com/infamy/NeonPlug). Confirm qdmr's DM-32UV device support against its [supported-devices list](https://dm3mat.de/software/qdmr/) before relying on it — DMR CPS device support varies by model.

## Codeplug tools for RadioFoundry firmware (added 2026-12-14)

🔴 **These are not alternatives to the four above.** Everything in the table targets a
radio running *factory* firmware. The tools below speak RadioFoundry's own codeplug format
and require [RadioFoundry firmware](FIRMWARE.md#radiofoundry--mit-multi-radio-firmware-and-the-best-hardware-documentation-we-have)
already flashed. Pointing one at a stock radio does nothing useful.

| Tool | Platform | Notes |
|---|---|---|
| **RadioFoundry Codeplug Editor** | Browser (WebSerial, Chromium) | First-party, at [radiofoundry.org](https://radiofoundry.org) alongside the web installer. Nothing installed; files never leave the machine. |
| [`Yandi9/radiofoundry-offline`](https://github.com/Yandi9/radiofoundry-offline) | Browser, offline | Auto-rebuilt offline mirror of the radiofoundry.org installer + editor. The field-kit option when there is no internet. |
| [`insideTheFlux/radiofoundry-cps`](https://github.com/insideTheFlux/radiofoundry-cps) | Windows `.exe` / Linux, native | Native Rust editor, DM-32UV first — no browser required. |
| [`ea7klk/RadioFoundry-cp-builder`](https://github.com/ea7klk/RadioFoundry-cp-builder) | Script | Builds a codeplug from location: standard analog packs, BrandMeister DMR + analog repeaters. |

Format reference lives upstream in `docs/spec/`: `codeplug-native.md`, `codeplug-port.md`,
`codeplug-settings.md`, `qdmr-yaml.md`, `zone-share.md`.

### 🔴 `radio_type` 6 reads as "MD-UV380" — a trap for third-party CPS

**First-party, verified on our own bench hardware 2026-12-01.** If you write a tool against
RadioFoundry's CPS protocol, do **not** gate on the reported radio type.

`cps_openfw.c` emits `radio_type = 6` whenever a board installs no `radio_type` callback,
and the firmware's `RADIO_TYPES` table renders 6 as **`MD-UV380`**. The DM-32UV is such a
board, so a healthy DM-32UV running RadioFoundry *correctly* reports itself as an
MD-UV380. RadioFoundry's own `tools/dm32_migrate.py` asserts `radio_type == 6` for the
DM-32 — i.e. 6 is the expected value, not a fault.

Treat it as a fallback sentinel, not a declared identity. An identity gate built on it
rejects every correct write.

Also: `info` is the liveness handshake and **it can need retries** — on our bench the radio
answered on the third attempt after two empty replies. One empty reply is not a dead radio.

Bench result, `eam_dm32_02` (ridged ROW unit): write-verify **passed** — 279 channels /
30 zones / 23 contacts / 5 group lists, decoded read-back identical to the codeplug sent.
