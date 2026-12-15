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
