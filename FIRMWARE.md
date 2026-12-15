# DM-32UV Firmware

Version tracking and flashing notes for the Baofeng DM-32UV.

**Five firmware lineages now exist for this radio.** Keep them straight — they are not
builds of each other:

| Lineage | What it is | Latest seen | Our state |
|---|---|---|---|
| **Stock** (`DM32.*`) | Baofeng factory firmware | classic radios: **049**; newer FD6818B radios: **`DM32.NRFB.01.050`** — the archive now carries `New-Hardware-version-DM32_NRFB_050_20260529.bin` | Both our radios on **048**; standing rec is stay there |
| **OpenDM32** | OpenGD77 port, uC/OS-III, binary-only, forum-distributed | 2026-09-27 HotFix | Flashed end-to-end from macOS ✅ |
| **OpenDMR** | From-scratch FreeRTOS firmware, full source — adds **P25 / NXDN / M17 / YSF / D-STAR / AM / SSB** | **v0.12.8** (2026-12-14) — YSF landed v0.10.0, D-STAR v0.11.0 | Documented, **not flashed** — read the section before acting |
| **RadioFoundry** | MIT, from-scratch multi-radio firmware — DM-32UV is one of **eight** supported radios off one codebase — and the best measured hardware documentation that exists for this radio | no tagged releases; tracked from `main` (`59fa5a15`, 2026-12-15) | Documented, **not flashed**; we already use its `docs/spec/` as reference |
| **WaveX** | GPL-3.0 from-scratch "phone-style" firmware + web installer — DMR, P25 **with trunking**, NXDN, YSF with WIRES-X, M17, D-STAR, APRS, satellites, SSTV both ways, FLEX/POCSAG | **v1.6** (2026-12-14); repo created 2026-12-07 | Documented, **not flashed** — see [the WaveX section](#wavex--fifth-lineage-phone-style-apps-and-a-browser-installer-new-dec-2026) |

**Binaries are not committed here.** They're ~870 KB each and the community
archive already hosts them with better provenance. This file records *which*
image belongs on *which* hardware, plus the SHA256 so you can verify what you
downloaded. Pull from [M7OCM/DM-32UV](https://github.com/M7OCM/DM-32UV).

## Firmware families and the soft-brick hazard

The single most important thing on this page: **there is more than one kind of
DM-32UV, and flashing the wrong firmware soft-bricks it.** Radios report the
same internal model string `DP570UV` regardless, so the model string is *not*
enough to tell them apart.

> **Correction (2026-08-10).** An earlier revision of this page asserted "three
> hardware lines" as settled fact. That was wrong on two counts and is retracted.
> See [Hardware families: what is actually established](#hardware-families-what-is-actually-established).

### Firmware families (established — version strings verified locally)

These are **firmware** groupings, taken from the archive's branch layout and
confirmed by extracting version strings from the binaries.

| Firmware prefix | Files | Archive branch | Notes |
|-----------------|-------|----------------|-------|
| `DM32.01.*` | `DM32.01.01.{032,037,039,040,046,047,049}`, `DM32.01.02.046`, `DM32.01.L01.048` | [`DM-32UV-Firmware-(most-common)`](https://github.com/M7OCM/DM-32UV/tree/DM-32UV-Firmware-(most-common)) | Most common type, sold via AliExpress/Banggood etc. |
| `DM32.NRF.*` | `DM32_NRF_049_20251017.bin` → `DM32.NRF.01.049`<br>`DM32_Fanti_049_20251106.bin` → `DM32.NRF.02.049` | **same branch as above** | Sourced from Taiwan for the FT-399DMR / DM-32 via [rowa.com.tw](https://www.rowa.com.tw/store/index.php?route=product/product&path=134&product_id=1731). |
| `DM32.00.*` | `DM32.00.01.{034,037,046}HRVocoder.bin` | [`HR-Vocoder-DM-32UV-Firmware`](https://github.com/M7OCM/DM-32UV/tree/HR-Vocoder-DM-32UV-Firmware) | Separate branch. Archive reports early builds used `01.01`, and some used a `UV32.*` prefix instead of `DM32.*`. |

⚠️ **`DM32.NRF.*` lives in the same branch as `DM32.01.*`**, and the archive
describes those files only by where they were *sourced*, not by distinct
hardware. Do not read the NRF/Fanti row as a separate hardware line — that was
the specific error in the earlier revision of this page.

### Hardware families: what is actually established

**Two groupings are supported by the archive's own structure**, in that `00.*`
and `01.*` are maintained on separate branches with mutual soft-brick warnings:

- `DM32.01.*` — "ROW" / most common
- `DM32.00.*` — "HR Vocoder" / "Taiwan version"

**What is NOT established:**

- **The count.** The archive's own text says **two** distinct versions, not
  three. Three *firmware prefixes* is not three *hardware revisions* — distinct
  binaries are equally consistent with regional SKUs or vendor rebrands.
- **The HR-C6000 vocoder attribution.** 🔶 The claim that the `00.*` variant uses
  the HR-C6000 chipset, was developed with a Taiwanese partner, and is
  restricted by DVSI vocoder IP comes from a block in the archive's HR-Vocoder
  README explicitly headed *"Additional (unverified) information gleaned from
  ChatGPT"* and closing with *"make of that what you will!??"*. **Treat as
  unverified LLM output, not as a hardware fact.** The plausible-sounding
  reduced-distribution rationale is part of that same unverified block.
  Board-level RE on ROW units identifies the main chip as the **`HR_C7000`**
  (CK803S C-SKY core) — see [COMMUNITY.md](COMMUNITY.md) — which is first-party
  evidence for ROW but leaves the C6000-on-HR-Vocoder claim untested.
- **Clean separation by board rev.** The archive groups `DM32_UV_V1.2 2024-08-05`
  as "HR Vocoder **and early non-HRV**" — the same board rev spans both, which
  argues against a tidy split.

### Telling them apart without opening the radio

- **Side buttons** (first-party archive observation, with ASCII art in the
  HR-Vocoder README). The Asia-only / HR Vocoder version has **smooth** SK1/SK2;
  the ROW model has raised tactile horizontal ridges. **This is the best
  non-disassembly tell we have**, with a provenance caveat: the smooth ↔
  HR-Vocoder half is a **single-source claim** — the archive maintainer's own
  prose (above the README's "unverified ChatGPT" block, so not LLM output, but
  uncorroborated anywhere else as of 2026-09-12). The ridged ↔ ROW half is
  hardware-verified on two radios (both ridged, both running `DM32.01.*`).
  Treat "ridged ⇒ safe to flash `01.*`" as solid; treat smooth buttons as
  "assume HR Vocoder, do not flash `01.*`" — which fails safe either way.
- **Installed firmware string.** `DM32.01.*` → most common. `DM32.00.*` /
  `UV32.*` → HR Vocoder branch. `DM32.NRF.*` → Taiwan-sourced, but see the
  warning above before inferring hardware from it.
- **Board revs seen** (list not complete, per archive): `DM32_UV_V1.2 2024-08-05`
  (HR Vocoder and early non-HRV) · `DM32_UV_V1.4 2024-12-20` (common PCB only).
  Boards from 2025 onward may differ.
- The build-date string inside the binaries is `2022-06-27` across every image
  and is **useless** for identification.

### FD6818B: a new RF section, a different axis from the button families

**New 2026-11-25. This is not a fourth "hardware family" and it does not reopen the
2026-08-10 correction.** Everything above this subsection is about the **baseband /
vocoder** lineage, told apart by SK1/SK2 buttons and the `01.*` vs `00.*` firmware split.
What follows is about the **RF front end** — an independent axis. A radio can be ROW on
the button axis and still be "new" on the RF axis. Do not collapse the two.

Radios have appeared running stock firmware **`DM32.NRFB.01.050`** whose RF section needs
a different FD6818 register set-up. Note the version string still carries the `01` ROW
marker — which is exactly why this has to be tracked on its own axis. The newer part is
reported as an **FD6818B**; RadioFoundry, which is the only project with measurements on
one, carefully calls it "the newer section" and does not claim to have read a different
part number off a chip.

**Symptom on firmware that does not know about it: the receiver is dead and transmit is
far off frequency.** The classic set-up never gets the newer part's synthesizer to lock.

| Report | Measured |
|---|---|
| RadioFoundry `hardware-dm32.md` §8.10 | set 146.520 MHz → carrier out at **220.100 MHz**; no receive anywhere; stock builds 046–049 leave the receiver dead |
| [`va3bpf/OpenDMR#174`](https://github.com/va3bpf/OpenDMR/issues/174) | set 430.000 MHz → carrier at **439.45 MHz, drifting** |

**What it is not.** [`va3bpf/OpenDMR#162`](https://github.com/va3bpf/OpenDMR/issues/162)
rules out the usual suspect: flashing, UI, CPS and languages all came up fine, and the
factory calibration page at `0x000B1000` was verified **byte-identical after the flash — 0
of 4096 bytes changed**. This is not lost calibration.

⚠ **You cannot identify it from the radio's menus, from the chip ID, or from the flash
chips.**

- 固件信息 → 芯片 reports `HR-C7000`. That is the *baseband*, identical on both.
- Per OpenDMR's `fd6818b-test1` notes, **both RF sections read back `0x4819`** — the ID
  register does not separate them. (RadioFoundry does see register `0x3D` differ: `0x2AAB`
  classic vs `0` on a user's newer radio — but that is one radio, and neither project
  detects on it.)
- Flash JEDEC is not a tell either: RadioFoundry finds a Puya `852018` data flash on
  **both** sections, and one newer radio with a Boya `684018`. (OpenDMR #162's unit:
  progmem `c84014`, 25Q08 1 MB; data `852018`, 25Q128 16 MB.)

**The only working discriminator is behavioural: load set-up A, see whether the
synthesizer locks, and if not load set-up B.** RadioFoundry's `rf_detect` tunes 145 MHz in
RX and waits up to 20 ms for FD6818 register `0x0C` bit 9 to read set three times in a row
1 ms apart; no lock ⇒ try set-up B the same way. Because set-up B locks on *both* sections,
A is tried first, and when B locks A is retried once with 60 ms so a slow classic lock is
not mistaken for a newer part.

#### FD6818B: who supports it, and how well

| Project | State (2026-12-14) |
|---|---|
| **Stock** | Broken on the newer section before `050`. `DM32.NRFB.01.050` is the factory build these radios ship with — and it is now in the archive as [`New-Hardware-version-DM32_NRFB_050_20260529.bin`](https://github.com/M7OCM/DM-32UV/tree/DM-32UV-Firmware-(most-common)) on the most-common branch. |
| **[RadioFoundry](#radiofoundry--mit-multi-radio-firmware-and-the-best-hardware-documentation-we-have)** | Detects at start-up and carries both set-ups. Confirmed by **two users with the newer section**: FM receive and transmit (carrier ~0.5 ppm high on an SDR), a clean 6 s DMR capture (107 bursts, every LC/RS/CRC good, no bit errors), and a DMR private call both ways through a local repeater. Still open on the newer section: CTCSS/DCS, battery save, and **air band AM — set-up B does not have it yet**. |
| **OpenDMR** | `v0.9.2` claims "first support for the newer radios with the FD6818B RF chip"; the follow-on prerelease [`fd6818b-test1`](https://github.com/va3bpf/OpenDMR/releases/tag/fd6818b-test1) adds the lock probe and a **Menu → Firmware info → RF ID** page (registers `0x00`/`0x3D` at boot, plus the set-up found: `A`, `B` or `-`). Its set-up B is **taken from RadioFoundry** (`docs/spec/hardware-dm32.md` §8.10, `drivers/rf/fd6818/fd6818_setup_b.c`, MIT). 🔴 At the 2026-11-25 snapshot this was verified only not to regress two **classic** radios. **Update 2026-12-14:** #162 and #174 are both **closed**, FD6818B support is in mainline releases, and v0.12.8's notes still carry "AM and FM transmit fixes for the newer FD6818B RF chip" — i.e. supported, actively being fixed. |
| **WaveX** | v1.2 (2026-12-10) ran on 01.050 radios but with VOX and DMR-RX issues; **v1.3 (2026-12-11) fixed DMR on the newer radios** ("RF section B" in its Radio check) by feeding receive audio to the DMR chip the way stock 01.050 does, and listening only to the channel's colour code there ([#11](https://github.com/uv32-wavex/wavex-dm32/issues/11), [#31](https://github.com/uv32-wavex/wavex-dm32/issues/31)). |

✅ **Our two radios are not affected.** Both are `DM32.01.048`, both ridged ⇒ ROW ⇒ classic
section / set-up A. Nothing here changes
[stay on 048](#does-this-change-the-stay-on-048-recommendation).

**Practical rule:** if you acquire a DM-32UV shipping with `DM32.NRFB.*`, assume the newer
RF section. Do not flash stock `046`–`049` onto it — you will get a deaf radio — and do
not expect any open firmware older than RadioFoundry's `rf_detect` / OpenDMR 0.9.2 /
WaveX 1.3 to put the carrier where you asked for it.

### The soft-brick warning stands on its own

This is **first-party archive text on both firmware branches**, independent of
any of the hardware-taxonomy uncertainty above:

> If installed on the wrong hardware (ie the HR Vocoder version) it will soft
> brick the radio, solution is to remove battery, turn device on while pressing
> SK1 and PTT (reattach battery) and reflash the correct version.

So: **the correction above does not soften the flashing risk.** Verify SK1/SK2
before writing any image.

## Version history (ROW / `DM32.01.*`)

| Version | Record function | CSV contacts | Notes |
|---------|-----------------|--------------|-------|
| `DM32.01.01.032` | — | — | Earliest in the archive. |
| `DM32.01.01.037` | — | — | |
| `DM32.01.01.039` | — | — | |
| `DM32.01.01.040` | — | — | |
| `DM32.01.01.046` | — | — | Subject of the 2025 static-disassembly claim that the constant-IV code path was gone. Never verified on air. |
| `DM32.01.01.047` | — | — | Appearing on newly-sold radios as of late 2025. |
| `DM32.01.L01.048` | ✗ removed | **150,000** | Baofeng "test" firmware. Traded the record function for extra CSV contact memory. |
| `DM32.01.01.049` | ✓ restored | 50,000 | Latest in the M7OCM archive. Also appearing on newly-sold radios. |

🔶 A newer build, `DM32_049_20250905.bin` (2025-09-05), circulates on
infotex58.ru and is not on Baofeng's site — see [COMMUNITY.md](COMMUNITY.md).
Version string and diff against the archive's `049` unchecked here.

`049` also reportedly adds an analog frequency-copy mode. Community reports of
low DMR audio on the newest firmware even at max digital mic gain — unconfirmed.

**The 048 → 049 tradeoff is a real regression if you carry a big contact list:**
150K → 50K. Check your CSV size before upgrading.

### Taiwan / `DM32.NRF.*`

| File | Internal version |
|------|------------------|
| `DM32_NRF_049_20251017.bin` | `DM32.NRF.01.049` |
| `DM32_Fanti_049_20251106.bin` | `DM32.NRF.02.049` |

These two differ from each other across ~734 KB — separate firmware lines, not
rebuilds of one image.

### HR Vocoder / `DM32.00.*`

Archive holds `034`, `037`, `046` only. **There is no 049 for this hardware.**
Firmware for this variant isn't widely distributed — the HR-C6000 vocoder IP is
DVSI's, and redistributing firmware containing it is legally fraught, so most
communities avoid hosting it.

## AES-256 constant-IV bug

DMRA AES-256 is AES in OFB mode with a 32-bit IV sent in the PI Header (the `MI`
field). If `MI` never changes, the same keystream is reused on every transmission
under a given key, the construction degrades to a Vigenère-equivalent stream
cipher, and roughly 30 captured transmissions are enough to recover the keystream
using silence frames as known plaintext.

**Status by firmware:**

| Firmware | Constant-IV status |
|----------|--------------------|
| 2023–2024 builds (DR-1802U, DM-32UV) | **Vulnerable** — constant `MI`, reproduced across multiple radios. |
| `DM32.01.01.046` | Static disassembly suggested the code path was gone. **Never verified on air.** |
| `DM32.NRF.01.049` | **Verified fixed on air** — see below. |
| `DM32.01.01.049` (ROW) | **Unverified.** Presumed fixed; not tested. |

### The 049 verification

[RadioReference thread](https://forums.radioreference.com/threads/dm-32uv-aes-256-constant-iv-bug-verified-fixed-in-firmware-049-on-air-test-36-captures.500405/)
— 36 PI Header captures, two runs ~3h apart, `DM32.NRF.01.049`, dsd-fme +
RTL-SDR, AES-256 with an all-zeros test key on 446.500 MHz.

Result: all 36 `MI` values unique, uniformly distributed across the 32-bit space,
zero overlap between runs. OFB chaining is the canonical 32-bit
shift-and-append, and the last word of the final PI continuation equals the next
call's seed. Radio signals **ALG ID 0x25** (DMRA-standard AES-256), not
Baofeng's proprietary PC5-256 "Advanced Privacy". Verdict: the classical
keystream-reuse attack does not work against this firmware.

**Scope — what it does not establish:** end-to-end cipher correctness (varying
`MI` is necessary, not sufficient), that the 32→128-bit IV expansion follows
DMRA spec, or cross-vendor voice interop. The author could not get intelligible
audio out of dsd-fme/mbelib in *any* configuration — including clear voice with
encryption disabled — despite zero reported AMBE structural errors. Open
question, and it wants a reference HT (AnyTone D878UVII, BTECH DMR-6X2 Pro, TYT
MD-UV390) with a matching AES key to close.

**⚠️ The verified image is the Taiwan one.** The on-air test ran on
`DM32.NRF.01.049`. If your radio is ROW hardware your upgrade path is
`DM32.01.01.049`, a *different firmware line* (~790 KB of differing bytes vs the
NRF build). Reasonable to assume the fix landed in both — but that's inference,
and precisely the kind the original post was careful to avoid making.

Baofeng has never publicly acknowledged the bug or claimed a fix in any release
notes. Identifying exactly when it landed would mean bisecting forward from 032.

## SHA256

Verify anything you download. Captured 2026-08-07 from the
`DM-32UV-Firmware-(most-common)` branch.

```
03107b6f600e7fa95105af8324cff349c0f17fe30db249c14d11e79baa8da97a  DM32.01.01.049.bin
fda860febfcf1a234eed7fa73272112891074aac83746e4f8dfe224a2a700f8f  DM32.01.L01.048.bin
a8a5fc80e7116e8e8c9926f9c5e6d56a72689d70e09db3f0fec57b3a01ec4a31  DM32_Fanti_049_20251106.bin
aff6b4dc09dcce45847173defba26e94157cc628af86826e21e5af227bdc52dd  DM32_NRF_049_20251017.bin
```

Sizes: `01.01.049` 869,688 B · `01.L01.048` 860,416 B ·
`NRF_049` 873,964 B · `Fanti_049` 874,028 B.

## OpenDMR — third firmware lineage, P25 / NXDN / M17 (NEW, Nov 2026)

**Snapshot 2026-11-25 (v0.9.2), refreshed 2026-12-14 — latest release is now v0.12.8
(2026-12-14 16:57 UTC); see [Since the v0.9.2 snapshot](#since-the-v092-snapshot-0100--0128-updated-2026-12-14). This project did not exist at our 2026-09-02 firmware survey.** It ships roughly one release per day — five in the
three days since our previous snapshot — so treat every version number below as a dated
observation, not a standing fact. Re-check before quoting.

[`va3bpf/OpenDMR`](https://github.com/va3bpf/OpenDMR) — "Open-source replacement firmware
for the Baofeng DM-32 / DM-32UV DMR radio." Repo created **2026-11-08**, 19 releases in
the first two and a half weeks. Default branch `develop`; releases tagged `v<ver>` off `main`.
License is "Other": source is open, free for non-commercial use, commercial use needs the
author's permission.

This is **not** a new OpenDM32 build. It is a separate, from-scratch firmware **rewritten
on FreeRTOS** (OpenDM32 is an OpenGD77 port on uC/OS-III), carrying forward features from
RA4FHE's work, with a new UI at the panel's native 240×320. It contains **no stock
firmware code** — the vocoders are clean-room.

### Why this matters: it is no longer a DMR-only radio

The DM-32UV shipped as DMR + FM. OpenDMR has added, in two weeks:

| Mode | Debut | State as of v0.9.2 |
|---|---|---|
| **P25 Phase 1** voice | v0.3.0 (2026-11-13) | Simplex group calls, **clear only** — no encryption, private calls, trunking or Phase 2. Own IMBE vocoder + air interface ([`va3bpf/p25-core`](https://github.com/va3bpf/p25-core)). Verified DM-32↔DM-32, and an MMDVM hotspot (Pi-Star, MMDVM_HS_Dual_Hat) decodes our P25 at **BER 0.4 %**. PTT-to-speaker ≈ 224–232 ms. |
| **NXDN48** | v0.5.0 (2026-11-17) | Simplex group **and** individual calls, clear only — no NXDN96, trunking or encryption. Caller shows as a bare ID. Clean-room from the public **NXDN TS 1-A**. v0.8.0 cut BER at -110 dBm from 0.67 % → **0.06 %**. |
| **M17** voice | v0.7.0 (2026-11-20) | 4FSK, 12.5 kHz, simplex, CAN 0–15. Own Codec 2 3200 encoder/decoder checked against libcodec2. Audio is acknowledged duller than AMBE+2 — Codec 2's own limitation, not a bug. Packet mode carries text from v0.9.0. |
| **Text messaging** | v0.9.0 (2026-11-24) | DMR **and** M17. Main menu → Messages: inbox and outbox 32 each, plus 32 quick texts. DMR wire formats Motorola TMS (default), Hytera, DMR-AnyTone; ≤ 140 characters. Tested DM-32 ↔ DM-32 and through an MMDVM_HS hotspot. |
| **DMR duplex / repeater** | v0.9.0 (2026-11-24) | Repeater and duplex-hotspot operation now done in software, voice plus APRS data, timed within 0.1 ms. |
| **AM / USB / LSB** | v0.2.0 (2026-11-10) | **Receive only** — PTT is refused. RSSI squelch; SSB tunes in 100 Hz steps to the suppressed carrier. |
| DMR | — | Own **AMBE+2-compatible** vocoder ([`va3bpf/dmr-vocoder`](https://github.com/va3bpf/dmr-vocoder)), no DVSI code. |

`SK1 + *` cycles FM → AM → USB → LSB → DMR → P25 → NXDN → M17.

Also present: channels and VFO, scan, dual watch, contacts, last heard, FM broadcast
radio, GPS, APRS beacons (incl. satellite digipeater APRS), amateur satellite passes,
**DMR hotspot (MMDVM)**, VOX, themes, user-defined keys.

**As of v0.8.0 P25 is demodulated in software** from the discriminator recording, as NXDN,
M17 and DMR already were. The HR_C7000 physical-layer receive path is retired to reference
in `docs/p25.md` §1 — it dropped 112 symbols after each sync lock and needed periodic
resets. Weak-signal behaviour is checked to **-116 dBm on DMR, P25, NXDN and M17** (v0.8.1).

### Why the C7000 can do this at all

`docs/p25.md` is the best public write-up we have of the modem. The HR_C7000 has a
**physical-layer mode** (`WORK_MODE` 0x100 = 0x02) where it does bare 4FSK demodulation
and sync detection and hands up decided bits without parsing DMR frames. P25's C4FM is
also 4800 sym/s four-level FSK with the same dibit mapping (01=+3, 00=+1, 10=−1, 11=−3),
so swapping the sync words (`RECV_MS_SYNC_H/L` / `RECV_BS_SYNC_H/L` → `0x805575F5` /
`0x00FF77FF`) makes it a generic C4FM receiver.

⚠ **Modem registers are 32-bit access only. Byte-writing them corrupts the register file
and hangs the chip.**

Sourcing for that section: HR_C7000 user manual v2.7 (not redistributed), plus facts —
not code — taken from [`tylerwatt12/Open25-DM32`](https://github.com/tylerwatt12/Open25-DM32),
deliberately avoiding its GPL source. Everything else is their own measurement.
See also our [SPECS.md](SPECS.md): HR_C7000 = CK803S CPU + DMR modem + audio codec.

### What changed since our v0.8.2 snapshot

Five releases in three days. Read this before flashing any of them — **one of them is a
version you must skip.**

| Version | Date (UTC) | What it does |
|---|---|---|
| `v0.8.3` | 2026-11-24 02:09 | Factory **calibration is copied into OpenDMR's own flash area at boot** (Options → Calibration shows the factory address, plus **Copy** and **Default**). Fixes DMR and P25 transmitting an undecodable carrier when the cal table had been lost (#143/#142). GPS position over DMR direct with TA Tx = APRS fixed (#138). FM broadcast radio now yields to channel calls (#140/#135). **Channel key changes are temporary only** — no longer written to the codeplug; use channel details, SK2 + menu (#144/#141). Image 106 KB smaller (#132). CPS unchanged at 0.12.0. |
| `v0.9.0` | 2026-11-24 19:51 | **Text messages on DMR and M17** (#156) and **DMR through a repeater or duplex hotspot in software** (#153/#154) — see the mode table. Fixes: DMR RX beeps, absent since 0.7.0 (#150/#147); `#` on a P25/NXDN/M17 channel opened DTMF instead of talkgroup entry. CPS **0.13.0**. 🔴 **Do not run this version — see below.** |
| `v0.9.1` | 2026-11-25 14:06 | 🔴 Fixes the **APRS-over-DMR restart loop** introduced in 0.9.0 (#159). Also fixes Silent prompt mode still beeping (#160). |
| **`v0.9.2`** | **2026-11-25 19:32** | **Current.** New dual watch; quick menus gain OK/Cancel; **keypad lock moved to SK1**; messages can be deleted from the list; and "first support for the newer radios with the FD6818B RF chip" — see [the FD6818B section](#fd6818b-a-new-rf-section-a-different-axis-from-the-button-families). |

🔴 **Skip v0.9.0 entirely.** With APRS over DMR enabled it **restart-loops**: beacon →
restart → auto-beacon on boot → restart. Reported by BG8AM, fixed in 0.9.1 (#159). If you
are somehow stuck on 0.9.0, set APRS mode to Off or send via AFSK until you can update.

### Since the v0.9.2 snapshot: 0.10.0 → 0.12.8 (updated 2026-12-14)

The one-release-a-day cadence held. Headlines only — details in each
[release](https://github.com/va3bpf/OpenDMR/releases):

| Version | Date (UTC) | What it adds |
|---|---|---|
| `v0.10.0` | 2026-11-27 | **Yaesu System Fusion (YSF)** voice; keypad lock on SK1 + #; a channel's own DMR ID transmitted; faster DTMF. CPS 0.13.0. |
| `v0.11.0` | 2026-12-04 | **D-STAR** voice, received and sent; Monitor keys. CPS 0.14.0. |
| `v0.12.0` | 2026-12-05 | **True-colour card UI**; smoother Chinese; dual-watch, scan-on-boot, P25, YSF and cable fixes. CPS 0.14.1. |
| `v0.12.1`–`v0.12.8` | 2026-12-07 → 2026-12-14 | Fix stream, roughly one a day. `v0.12.8` (current, 2026-12-14): long talk-group details no longer cut off, quieter APRS/satellite audio, **AM and FM transmit fixes for the newer FD6818B RF chip**, editing/lockout/**P25 trunking** fixes. CPS 0.14.4. |

So since our snapshot the mode list grew to **DMR / FM / P25 / NXDN / M17 / YSF / D-STAR**
(plus AM/USB/LSB receive), P25 gained trunking, and FD6818B support moved from "prerelease,
untested on real hardware" to mainline (issues #162/#174 both closed). The mode table and
hashes above are still the **v0.9.2** picture — re-check the latest release before quoting
any of it as current.

### Getting it / updating

⚠️ Asset names and SHA256s below are the **v0.9.2** set (our dated snapshot). Current
releases follow the same pattern with their own `SHA256SUMS.txt`.

Release assets (v0.9.2): `OpenDMR-0.9.2.zip` (2,289,091 B) — firmware `opendmr.bin`,
their own CPS `opendmr-cps.html` **0.13.0**, tools, install guide and user manual (EN/ZH);
plus `opendmr-cps.html` standalone (171,889 B), `OpenDMR-0.9.2-timezone-data.zip`
(32,981 B) and `SHA256SUMS.txt`.

```
dc2f9adc7720f8039a057901e5f9e4370985c4c1b808aececc8941a7b4bc0b40  OpenDMR-0.9.2.zip
f40e7e0af81bc8002fa032228e37d60aed516241d8ad30004eab16d192f89ffe  opendmr-cps.html
331b379377524d45bd3f8400dee15c55c08af93e70fde6bcf183cfa3415603d5  OpenDMR-0.9.2-timezone-data.zip
```

**First install:** follow `docs/installation.en.md` — and back up **both** SPI flash chips
first. The same irreplaceable-calibration warning as everywhere else in this file applies:
see [Back up before flashing](#back-up-before-flashing--two-chips-one-irreplaceable).

**Update (already on OpenDMR):** radio on, cable in —
`py tools\debug\fw_update.py opendmr.bin --port COM6`. Settings, codeplug and languages
are preserved. `--baud auto` is supported from v0.8.2.

**Codeplug:** their own browser CPS (Chrome/Edge, nothing to install) handles settings and
P25 / AM / SSB / NXDN / M17 channels and GB2312 Chinese names. The OpenGD77 CPS still
works and is still the way to write the DMR ID database.

### 🔴 Not verified by us

**We have not flashed OpenDMR on either of our radios.** Everything above is read from the
project's own releases and docs. Our first-hand macOS result below is for **OpenDM32**, a
different firmware.

The tooling is Python, which is promising, but the documented invocations are
Windows-flavoured (`py`, `COM6`). **macOS is unproven for OpenDMR** — do not assume our
[macOS flashing path](#tooling--pure-python-so-macoslinux-work) transfers until someone
runs it. Building from source additionally needs the **Xuantie-800 GCC 13.3.0
(`csky-elfabiv2`)** toolchain from C-Sky Development Suite 5.2.21, which is behind a
registration wall at `xrvm.cn`; drop the CDS MinGW tree at `toolchain/`, then
`cd src && make` → `src/build/opendmr.bin` (and `opendmr_BFUV32.bin` with the stock
upgrade-mode header). Clone with `--recursive`: `vocoder/`, `p25/` and `nxdn/` are submodules.

### Known traps worth carrying

- **Updating from ≤ 0.7.0 reverts the UI to English** and shows `??` for Chinese names
  until you write languages once via CPS → Languages → Choose folder (~2 min with the
  Chinese font). The font format changed in 0.8.0 and languages left the zip in 0.8.1 —
  they now live in [`va3bpf/opendmr-languages`](https://github.com/va3bpf/opendmr-languages).
- **The keypad lock moved to SK1 in v0.9.2.** If you have muscle memory from an earlier
  OpenDMR build, it is somewhere else now.
- **Channel key changes stopped being persistent in v0.8.3.** Changing the key on a channel
  is a temporary override; to change it for real, edit the channel (details → SK2 + menu).
- **AFC is now off in every mode** (v0.8.1). The receive chip was hunting at 15–30 Hz
  against slightly off-frequency stations and producing a low "du du du" on FM.
  ⚠ Their own open question: **DMR through a repeater has not been retested with AFC off.**
- A cable write cut short could leave the radio deaf to the cable until a power cycle
  (`sector 0x2a0000: timeout`) — fixed in v0.8.2.
- Still untested on air by the project: hotspot CW ID, talkaround, distance sort,
  satellite APRS through an actual satellite.

### Does this change the "stay on 048" recommendation?

**No.** That recommendation is about *stock* firmware, and the stock archive has not moved
(see below). OpenDMR is a separate decision: it replaces the stock firmware wholesale, and
we have not flashed or evaluated it. Nothing here is a recommendation to flash.

## WaveX — fifth lineage: phone-style apps and a browser installer (NEW, Dec 2026)

**Snapshot 2026-12-14, latest release v1.6 (2026-12-14 14:14 UTC).** Same caveat as
OpenDMR: it ships roughly a release a day, so every version number here is a dated
observation.

[`uv32-wavex/wavex-dm32`](https://github.com/uv32-wavex/wavex-dm32) — "Custom firmware
for the Baofeng DM-32." Repo created **2026-12-07**, already at v1.6 one week later.
**GPL-3.0** — the only DM-32 replacement firmware under a standard open licence
(OpenDMR is non-commercial, OpenDM32 binary-only). Website, docs, installer and web
tools at [wavexradio.com/dm32](https://wavexradio.com/dm32/). Each release ships the
firmware `.bin` with SHA256, a single-file offline HTML installer, and a source tarball
stated to rebuild the `.bin` byte-for-byte.

### What it is

A from-scratch "new operating system" UI: phone-style home-screen apps rather than a
classic radio menu tree. Modes and features as of v1.6:

- **DMR** — incl. interop with stock/AnyTone/TYT radios (private call requests, radio
  checks, call alerts, Motorola TMS texts — v1.5), roaming, texts, private calls from a
  Call app, 326k-ID database
- **P25 with trunking**, **NXDN**, **YSF with WIRES-X** (per-channel DG-ID in v1.6),
  **M17**, **D-STAR** (1,455 reflectors; XLX via Pi-Star DMRGateway)
- **APRS** (group watch, messaging, ISS digipeater), satellites with pass prediction and
  Doppler, **SSTV receive *and* transmit**, **FLEX + POCSAG** pagers, NOAA SAME weather
  alerts, spectrum scope, CB/VOR/aviation receive, CAT via rigctld — and Pac-Man
- **4,000 channels in 128 zones** stored on the radio, editable on the radio (v1.1)

### How it relates to the other lineages

**It is a separate project, not a GitHub fork of anything.** Its credits name the P25
IMBE vocoder by Pavel Yazev (GPL), **RadioFoundry's MBE 2400 front end, Golay code and
web-flasher/universal loader (MIT)**, Codec 2 (LGPL), PicoSSTV, multimon-ng's FLEX
decoder, and XE1POC's `DM32-nxdn-p25` + MMDVMHost as frame references — but **not
OpenDMR or OpenDM32**, despite the near-identical mode list. OpenDMR remains active in
parallel (both projects released on 2026-12-14). Contributors visible in its PRs:
EA7JRS, remko janse, David Arroyo, and others.

### Install path (why it's interesting even unflashed)

The installer runs **in the browser** (Chrome/Edge, Web Serial; ported from
RadioFoundry's web flasher) and **never writes the radio's update mode**, so Baofeng's
own installer can always restore stock, even after a failed install. The
[backup page](https://wavexradio.com/dm32/backup) saves calibration + channels from
stock firmware before the first flash. Newer **FD6818B / 01.050 radios are supported
from v1.3** — see [the FD6818B table](#fd6818b-who-supports-it-and-how-well).

Web tooling on the site: **WaveX CPS**, **Channel Manager** (1.2.3 beta), a zone/CSV
editor with CHIRP import, a browser emulator ("try it"), and a repeater-by-ZIP lookup.

### 🔴 Not verified by us

**We have not flashed WaveX on either radio, and nothing above is first-hand.** It is
read from the repo, releases and website on 2026-12-14. The project is one week old —
treat stability claims accordingly. The same two-chip backup rule applies before any
flash: [Back up before flashing](#back-up-before-flashing--two-chips-one-irreplaceable).

## RadioFoundry — MIT multi-radio firmware, and the best hardware documentation we have

**New to this file 2026-11-25.** [`RadioFoundry/RadioFoundry`](https://github.com/RadioFoundry/RadioFoundry)
— MIT, created **2026-10-24**, **361★**, `main` at `59fa5a15` (2026-12-15).
Website and web installer at [radiofoundry.org](https://radiofoundry.org).

> ⬆ **Refreshed 2026-12-14.** This section first landed at 186★/`900427cb`. The project is
> moving fast — stars nearly doubled in three weeks and `docs/spec/` has grown to ~90 files.
> Re-check before quoting any number here.

This is the fourth lineage and it is not a DM-32UV project. It is **one codebase, one
shared core, a thin board layer per radio**, and the DM-32UV is one of **eight** families
already marked supported and run on air:

> DM-32UV · DM-1701 / RT84 · DM-1801 Pro / DM-1801 · DB25-D PRO / CDR-300UV · MD-380 /
> MD-390 / RT3 · MD-UV380 / MD-UV390 / **RT3S** · MD-9600 / RT90 · RT10

with Anytone (868/878/D578, DMR-6X2, DJ-MD5), GD-77 / RD-5R, GD-88 and DM-36 in progress.
Modes: DMR Tier II **and III (trunking)**, P25, NXDN, FM. Features that matter here: dual
watch, APRS, text and location, hotspot plus IP networking over USB, single-frequency
repeat and split duplex, and a browser-based installer *and* codeplug editor (Chromium,
WebSerial — nothing installed, files never leave the machine).

DM-32UV status in their own words: *"FM and DMR voice both ways, CTCSS/DCS, APRS both
ways, GPS data, the hotspot and each split duplex half work on air. Open: FM deviation at
12.5 kHz and an outdoor GPS fix."*

### Why it is in this file even though we have not flashed it

Because `docs/spec/` is the reference work for this radio and nothing else comes close.
It is **measured**, not inferred — SDR bench captures, PLL and PA key-up timing, register
traces, flash JEDEC IDs, SHA-256 profiles of the stock program-flash code window. Files
worth knowing by name:

| File | What it holds |
|---|---|
| `docs/spec/hardware-dm32.md` | The DM-32UV board: HR_C7000 SoC, FD6818 RF with its full register set-up, ST7789-class panel, ATGM336H GPS, receiver sleep, calibration layout — and §8.10, [the two RF sections](#fd6818b-a-new-rf-section-a-different-axis-from-the-button-families) |
| `docs/spec/codec-dm32.md` | The vocoder blob in program flash, with SHA-256 profiles per stock firmware build |
| `docs/spec/modem-hrc7000.md` | HR_C7000 modem registers, including the `RF_MODE` bit 15 RX IQ invert that differs between RF sections |
| `docs/spec/pa-keyup.md`, `air-interface.md` | PA key-up timing and on-air framing, measured |
| `docs/spec/cps-protocol.md` | The programming protocol over the cable |
| `docs/spec/radios.md` | Cross-radio chip table — the fastest way to see which of our other radios share silicon |
| `docs/spec/dm32-migration.md` | Stock → RadioFoundry migration path for this radio specifically |
| `docs/spec/dm32-stock-cps.md` · `dm32-stock-codeplug.md` | The **factory** CPS protocol and codeplug layout, reverse-engineered and written down — useful even if you never flash RadioFoundry |
| `docs/spec/rf-fd6818.md` | The FD6818 part itself, split out from the board doc |
| `docs/spec/gotchas.md` | Hardware and firmware traps the authors hit — read before debugging anything |
| `docs/spec/open-firmware-cps.md` | The CPS protocol open firmware exposes (see [the `radio_type` 6 trap](PROGRAMMING-TOOLS.md#-radio_type-6-reads-as-md-uv380--a-trap-for-third-party-cps)) |
| `docs/spec/debuglink.md` | USB debug link — drives `tools/rfoundry_debug.py` (`diag`, `view`: 38 sections of live radio state) |

That work is already load-bearing for us indirectly: **OpenDMR's FD6818 set-up B was taken
from RadioFoundry** (`drivers/rf/fd6818/fd6818_setup_b.c`, MIT), and RadioFoundry is the
only project with on-air confirmation on the newer RF section.

### 🔴 Not verified by us

Same standing as OpenDMR: **nothing here has been flashed on our hardware.** We have not
run the web installer, not exercised its backup/restore path, and not checked whether its
backup captures both flash chips the way our
[two-chip backup rule](#back-up-before-flashing--two-chips-one-irreplaceable) requires.
All of the above is read from the repo and its docs, dated 2026-11-25.

It does **not** change [stay on 048](#does-this-change-the-stay-on-048-recommendation)
either. Treat it for now as documentation we cite and a lineage we track.

### Downstream forks — RadioFoundry-derived DM-32UV firmware

**New 2026-12-14.** RadioFoundry being one codebase across eight radios means the DM-32UV
now has a *fork* tier under it. These are not separate lineages — they are RadioFoundry
with changes — but several target this radio directly and carry features upstream lacks.
Counts verified live 2026-12-14.

| Fork | What it adds for the DM-32UV | ★ | Last push |
|---|---|---|---|
| [`w2wfp/radioworks`](https://github.com/w2wfp/radioworks) | **The largest downstream fork.** "RadioWorks": DMR, P25, NXDN and FM for the DM-32UV, with its own programming software | 28 | 2026-12-14 |
| [`thediex/HK6B-RadioFoundry-DM32UV`](https://github.com/thediex/HK6B-RadioFoundry-DM32UV) | HK6B V03E DM-32UV variant — source and docs only | 5 | 2026-12-14 |
| [`lycanananas/RadioFoundryC4FM`](https://github.com/lycanananas/RadioFoundryC4FM) | C4FM / System Fusion | 8 | 2026-11-16 |
| [`IrishPiratePenguin/Independent-Radio-Architecture`](https://github.com/IrishPiratePenguin/Independent-Radio-Architecture) | P25 Phase I/II, NXDN, DMR trunking **and AES256** on the DM-32UV | 1 | 2026-11-22 |
| [`gjdothard/DM32Plus`](https://github.com/gjdothard/DM32Plus) | Firmware **and** codeplug editor, an explicit RadioFoundry offshoot | 1 | 2026-11-22 |
| [`MabeCr/RadioFoundry-sat-firmware`](https://github.com/MabeCr/RadioFoundry-sat-firmware) | Satellite work; sibling repo carries DM-32 extensions | 2 | 2026-12-11 |

Also seen but not re-verified on this pass: `thediex/HK6B-RadioFoundry-P117-Contribution`
(Motorola Basic Privacy, offered upstream), `tallboyzt/RadioFoundry-chinese` (zh localization),
`MabeCr/RadioFoundry-dm32-extensions`, and `wc8mi/crucible` (explicitly unaffiliated).

🔴 **Same standing as the parent: we have flashed none of these.** A fork with one star
and one push in three weeks is not a maintained firmware. The
[two-chip backup rule](#back-up-before-flashing--two-chips-one-irreplaceable) applies with
more force here, not less — and AES256 claims in particular deserve the scrutiny our own
[049 constant-IV history](#aes-256-constant-iv-bug) taught us to apply.

### RadioFoundryGateway — the IP side, and why it matters here

[`RadioFoundry/RadioFoundryGateway`](https://github.com/RadioFoundry/RadioFoundryGateway)
— 44★, last push 2026-12-12. Not firmware for the radio; it is the **DMR Tier II/III
repeater, hotspot and IP gateway** that a RadioFoundry radio talks to. Runs on ESP32-S3,
Linux, Raspberry Pi and macOS, ships a `.deb`, and serves a web UI on port **8080**.

It speaks BrandMeister and HBlink4, does site linking, and — the part worth knowing —
exposes **MQTT**. RF front ends it supports: a RadioFoundry radio, MMDVM, an
OpenGD77 hotspot, RTL-SDR (16-channel RX) and PlutoSDR (15 RX / 8 TX).

Why this is in a DM-32UV repo: the DM-32UV running RadioFoundry does **hotspot and IP
networking over USB**, so the gateway is how packet data actually leaves the radio. Our own
[`Chicago-Offline/dmr-cot`](https://github.com/Chicago-Offline/dmr-cot) rides exactly that path —
Cursor-on-Target over DMR packet data through the gateway, no ATAK plugin required.
Relevant upstream specs: `usb-network.md`, `tcp-services.md`, `ppp.md`, `mmdvm-protocol.md`, `mdns.md`.

The org's third repo, [`RadioFoundry/SoapyLR20xx`](https://github.com/RadioFoundry/SoapyLR20xx)
(3★), is a SoapySDR driver for the Semtech LR2021 — unrelated to this radio, listed so the
org roster is complete.

> **Finding discovery:** there is still **no `radiofoundry` GitHub topic**. The upstream repo
> does now carry topics (`dm32`, `dmr`, `baofeng`, `p25`, `nxdn`, `trunking`, …), so
> `topic:dm32` finds the parent — but forks and third-party tools are reachable only by
> description search. Expect to miss some.

## Stock archive: no new release (checked 2026-11-23)

[M7OCM/DM-32UV](https://github.com/M7OCM/DM-32UV) last saw a push 2026-09-28 (the Mods
branch GPS NMEA zero-pad fix). Branch tips:

| Branch | Last commit |
|---|---|
| `DM-32UV-Firmware-(most-common)` | **2026-07-20** |
| `HR-Vocoder-DM-32UV-Firmware` | 2025-11-04 |
| `Mods` | 2026-09-28 |
| `CPS` | 2026-06-13 |
| `main` | 2025-12-18 |

**049 is still the ceiling on every line; there is no 050.** The file list on the
most-common branch is unchanged from the [version history](#version-history-row--dm3201) above.

## OpenGD77 / OpenDM32 — released, and flashable from macOS

**Status change (2026-09-17): this is no longer "watch the thread".** Builds are
published, and we have flashed one end-to-end. See [COMMUNITY.md](COMMUNITY.md) for the
project background; this section is the firmware and flashing record.

First-hand result: a `DM32.NRF.01.049` ROW unit (SK1/SK2 ridged) flashed to
`OpenGD77_DM32_20260711_addid_2018.bin` and booted into OpenGD77. Whole job done on
**macOS 26.6 / Apple Silicon** — no Windows, no VM.

### Builds

Attachments on [infotex58.ru topic 1168](http://infotex58.ru/forum/index.php?topic=1168.0).
That host is slow; allow a 90 s timeout before concluding it is down. Attachments
download **without a forum login** — a plain `curl` with a browser `User-Agent` and a
`Referer` on the thread URL is enough:

```bash
curl -L -A "$UA" -e 'http://infotex58.ru/forum/index.php?topic=1168.150' \
  -o out.zip "http://infotex58.ru/forum/index.php?action=dlattach;topic=1168.0;attach=4616"
```

| Posted | `attach=` | Served as | `.bin` SHA256 |
|---|---|---|---|
| 2026-07-04 | — | `OpenGD77_DM32_20260704.zip` | `9a07f7d8…dcc3` |
| 2026-07-11 | 4602 | `OpenGD77_DM32_20260711_addid_2018.zip` | `2f541955…c5ba` |
| 2026-09-26 | 4614 | `OpenDM32_20260801_DCS_BS_Act.zip` | `6197c140…c556` |
| **2026-09-27** | **4616** | `OpenDM32.zip` — **HotFix** | `742653d5…5f05` |

```
9a07f7d878e5bd0dd3f7a97b280cb455657e9474f77b54a0e7b2e48d4976dcc3  OpenGD77_DM32_20260704.bin
2f5419552a9e365351f8b857dd528e07032ec96a4bb5b73ab1f6d764942fc5ba  OpenGD77_DM32_20260711_addid_2018.bin
6197c140d523f237a172aad51ccb1b9c7e21168087be5f3934b97e8d7498c556  OpenDM32_20260801_DCS_BS_Act.bin
742653d5731cab98fba7f37c60bea24f5762fe63791add1a9d1142a316fb5f05  OpenDM32.bin
```

Containing zips: `156d7884ea17a9efecb91a3046e6f06b1a1c44b65f1458cf977693f6e246a70e`
(4614, 286,269 B) · `f50e48cf4b63ed86112550a16067af1fdaf96c6525df6ec6cd9159f9ec28ff7e`
(4616, 286,258 B).

**Every build is exactly 830,842 B**, and every one reports `OpenGD77_HS v0.1.18` in
`strings` — that is the hotspot-module string, identical across all four, so it does
**not** identify a build. ⚠️ **These images carry no version string and no build date**,
unlike stock firmware which stamps `DM32.01.L01.048` and friends. The forum attachment
ID, the zip mtime and the SHA256 are the *only* provenance you get, so keep the
`attach=` ID in your local filename — 4616's inner file is named just `OpenDM32.bin`.

The project renamed itself mid-stream: `OpenGD77_DM32_*` (July) → `OpenDM32*` (August
onward). Same port, same thread, same author.

The `addid` build adds DMR ID support. The English install PDF is a separate
attachment (zip sha256 `1679de3c5f2872c8308825fd675a8734b6e166db214133141617fea00298f6d1`).

⚠️ Author's own assessment: the firmware *"contains a number of bugs and incomplete
implementation of all functionality, but OpenGD77 is enough to demonstrate how it
works."* Treat as demo-grade. Keep a stock image for the exact build you replaced.

### Bug status — tester reports through 2026-09-29

Two independent on-air testers are now reporting against these builds in the forum
thread, which gives the port real regression signal for the first time.

| Symptom | Status |
|---|---|
| DCS/DPL not transmitted (RX fine, CTCSS fine) | ✅ **Fixed** by the 2026-09-27 HotFix |
| Scan will not stop on an active channel | 🔴 **Open** |
| Analog APRS | 🔴 **Not supported** |
| Occasional hard freeze, battery pull to recover | ❓ Unaccounted for |

- ✅ **DCS/DPL TX — fixed.** Reported 2026-08-26: receive decoded DPL correctly and
  CTCSS transmitted fine, but the radio sent no DPL at all, making DPL-coded repeaters
  unusable. The author shipped a targeted test build (attach 4614, *"Check DCS TX and
  DMR BS Activation"*) and then the HotFix (attach 4616). **Both testers independently
  confirm DPL transmit and receive now work.**
- 🔴 **Scan is broken.** The radio steps through a scan list but will not hold on an
  active channel — analog or DMR, it pauses for a fraction of a second and moves on.
  Changing scan delay, dwell time and scan mode makes no difference. Parked on a single
  channel, receive is fine. Reported against the HotFix and still present after the
  re-upload. The second tester had not configured scanning, so it is uncorroborated —
  but also uncontested. **Unresolved as of 2026-09-29.**
- 🔴 **No analog APRS.** Asked directly, the author confirmed it is not working.
- ❓ **Hard freeze requiring a battery pull.** Reported alongside the original DPL bug,
  no follow-up, not mentioned in the HotFix notes. Assume still present.
- One report of a crash on squelch tail was **retracted by the reporter** — the fault
  was in a different radio (Tidradio H8), not the DM-32. Do not propagate it.
- Counterpoint: one tester is running a HotFix radio day-to-day and calls it *"working
  great"*, so the port is usable for single-channel and manual operation.

**Standing recommendation unchanged: daily-drive stock `DM32.01.L01.048`.** OpenDM32
earns a lab session on a radio with a Q128 dump already in hand — not a fleet rollout.
Scan-won't-stop is disqualifying for scanner use, APRS is absent, and the freeze bug is
unaccounted for.

**Container gotcha:** these images are wrapped in the **Baofeng container** — first nine
bytes are `4246555633322d5632` (`BFUV32-V2`), identical to stock. Loaders therefore
report them as "official Baofeng firmware" and seek to `0x100`. That is correct; do not
strip the header.

### Tooling — pure Python, so macOS/Linux work

[`rogerclarkmelbourne/DM32`](https://github.com/rogerclarkmelbourne/DM32) (Roger Clark
VK3KYY, the OpenGD77 lead) publishes the C7000 reverse engineering as plain Python 3 +
pyserial — imports are only `serial, time, os, sys`, with **no Windows-only step** for
backups or firmware loading. `python/` holds `C7000_read_progmem.py`,
`C7000_read_Q128.py`, `C7000_write_Q128.py` and `DM32_firmware_loader.py`; `CPS_HACKED/`
holds an OEM CPS with the Adjust-Mode password stripped (press Return at the prompt).

Codeplug writing does **not** need Windows either — see below.

### Codeplug programming from macOS / Linux: the web CPS

**[grid.radio/opengd77](https://grid.radio/opengd77)** lists **DM32 / UV008 (Baofeng
DM-32)** as a first-class target and drives it over **Web Serial**, so there is no
driver, no Wine and no VM. It handles both **codeplug programming and firmware
flashing**, and documents the same update-mode entry we use: *"Hold PTT + SK1 together
while turning on (green LED = update mode)"*.

Its own notes call out that the DM-32 / UV008 needs no driver on any platform — unlike
the MK22/STM32 radios (GD-77, DM-1801, RD-5R, MD-UV380, MD-9600, DM-1701), which use
WebUSB and need Zadig on Windows. The DM-32 path is a plain USB serial port.

**Requires Chrome, Edge or Brave.** Firefox and Safari do not implement Web Serial.

It imports **CSV** for channels, zones, contacts/TGs and TG lists, which means
[`OpenGD77_SSRFLite_Generator`](https://github.com/emuehlstein/OpenGD77_SSRFLite_Generator)
feeds it directly and the whole chain stays off Windows:

```
SSRF-Lite YAML → OpenGD77_SSRFLite_Generator → CSV → grid.radio/opengd77 → radio
```

It also imports CHIRP CSV and RadioReference exports, and can pull a region of the
RadioID database server-side.

> Third-party hosted tool. We have verified its stated DM-32 support and feature set,
> not its source. Treat codeplug contents accordingly, and keep the OEM CPS
> `E2026.07.13.01` as the reference implementation.

**For radios still on stock firmware**, `qdmr` has native DM-32UV support
(`lib/dm32uv.cc`, `dm32uv_codeplug.cc`, `dm32uv_callsigndb.cc`) and runs on macOS and
Linux — see [PROGRAMMING-TOOLS.md](PROGRAMMING-TOOLS.md). That driver speaks the **stock**
codeplug format, so it does **not** apply to a radio converted to OpenGD77.

### Two upstream scripts abort on healthy radios

Both send their opening handshake exactly once and `assert` on the reply. On macOS +
CH340 the **first write is reliably swallowed** while the radio's UART wakes, so they
die on a radio that is working perfectly. Patch both to retry; retrying costs nothing
because neither has written to the radio at that point.

| Script | Line that fails | Handshake | Good reply |
|---|---|---|---|
| `DM32_read_Q128.py` | first `assert` | `PSEARCH` | `06 44 50 35 37 30 55 56` (`\x06DP570UV`) |
| `DM32_firmware_loader.py` | first `assert` | `0x52` | `0x06` |

Keep everything from the erase command onward byte-identical. **Never** add retries
around the erase or the block-write loop.

`C7000_read_progmem.py` has the same brittleness mid-transfer: one dropped byte fails
`assert data[:2] == b'\x02\x05'` and kills a run that is 6 % done. Wrapping each
256-byte block in up to 8 retries with an input-buffer resync fixed it — on a good run
the retry counter stays at **0**, so a flaky read means the cable was disturbed, not
that the line is noisy.

### Back up before flashing — two chips, one irreplaceable

| Dump | Script | Size | Radio state |
|---|---|---|---|
| GD25Q128 main flash | `DM32_read_Q128.py` | 16,777,216 B | **on**, stock firmware, cable attached |
| C7000 program memory | `C7000_read_progmem.py` | 1,048,576 B | **off** at start, then power on normally |

The **Q128 dump holds per-radio RX/TX calibration and the ALPU key — no vendor image can
restore it.** Take it first. It runs over the stock CPS protocol and needs no boot-time
handshake; budget ~25 min at 115200. Sanity check: exact size, and mostly `0xFF`
(88 % erased on our unit) with a few hundred populated 4 KB blocks, including around
`0xa7000` — which is where upstream's own commented-out `start_addr` points.

The progmem dump is the firmware region, so a byte-exact vendor image is an acceptable
substitute if a unit will not cooperate. It needs the C7000 init burst `02 24 00 03`,
which is emitted **only at power-on with the cable already attached**. Despite the
README's "30 seconds", the wait loop is unbounded, so there is no race.

### 🔴 Cable order: green LED first, cable second

The single biggest time-waster. **Many units will not boot normally with the programming
plug seated** — the screen stays dark and the radio looks dead while it is in fact
talking. Judge by script output, never by the screen.

For the flash specifically:

1. Detach the cable **at the radio end only** — leave USB in the host so the bridge does
   not re-enumerate.
2. Hold **PTT + SK1** while powering on, until the **green LED** lights.
3. **Now** plug the cable into the radio.

With the cable seated before update mode, the bootloader never answers — ten consecutive
`no response` on the init byte, indistinguishable from a wrong button combo.

**Every replug re-enumerates the USB bridge under a new device node**
(`/dev/cu.usbserial-2120` → `-2110`). Anything bound to the old node dies with
`OSError: [Errno 6] Device not configured`, which also reads exactly like a dead radio.
Re-check the node after any cable event.

CH340 (`idProduct` `29987` / `0x7523`), FTDI and CP2102 are all supported;
`ERROR: communication` means swap the cable.

### A good flash run

```
bootloader ACK on attempt 1
Official Baofeng firmware detected.
Send Erase command. Waiting to for up to 15 seconds for this to finish
Erase complete
Sending firmware data
1% … 99%
Data send complete
Send Reboot command
```

~5 min for an 830 KB image, 812 × 1 KB blocks with CRC16-XMODEM; the last third runs
slower than the first. Background it and poll rather than setting a kill-timeout.

Verify first boot with the cable **detached at the radio end** and a normal power-on.
OpenGD77 announces itself with a **`Settings Updated`** screen on the first boot after a
version change — stock firmware never shows it, so that message alone confirms the port
is running. Expect channels to be empty or garbage afterwards: the 16 MB flash still
holds a Baofeng-layout codeplug until CPS writes an OpenGD77 one.

### Reverting

Flash the stock image for the exact build you replaced, the same way. Verify the image
first with `strings -a IMAGE.bin | grep -Eo 'DM32[._][A-Za-z0-9._]*' | sort -u` and match
it against the [SHA256](#sha256) table above. The bootloader lives in a separate region
and survives a failed or interrupted firmware write.

### Source availability

**OpenDM32 (this port): no public source.** A GitHub repo search for `OpenDM32` returns
**zero** repositories (re-checked 2026-11-23); a code search matches only prose in
`M7OCM/DM-32UV`. The porter's tree is unpublished, and binary-only is the deliberate
current state (see below). For the DM-32 specifically: flash a released `.bin` or nothing.

⚠ **Do not conclude from that search that no open DM-32 firmware source exists.**
Since 2026-11-08 [`va3bpf/OpenDMR`](https://github.com/va3bpf/OpenDMR) publishes full
source — a *different* firmware, not an OpenDM32 build. See
[OpenDMR](#opendmr--third-firmware-lineage-p25--nxdn--m17-new-nov-2026).

🔴 **OpenGD77 (the parent project): full source IS published — corrected 2026-09-30.**
Earlier revisions of this file claimed there was no public OpenGD77 source. **That was
wrong.** The reason is worth recording, because checking GitHub alone will reproduce the
error every time.

Roger Clark (VK3KYY) **deliberately abandoned the GitHub repo.** In his forum thread *"On
Profiteering and Free Software"* he states he will *"not be updating the repo with even
the Release versions of source code, to prevent these vendors compiling"* and selling
radios built on his work. Consequently:

- `rogerclarkmelbourne/OpenGD77` → 404, and that account hosts no OpenGD77 repo.
- [`open-ham/OpenGD77`](https://github.com/open-ham/OpenGD77), frozen at 2022-12-08, is a
  **deliberate blackout, not a dead project.**
- Complete source instead ships **inside every release bundle.**

```
https://www.opengd77.com/downloads/releases/<PLATFORM>/<RELEASE>/sources_and_tools/
```

Platforms: `MK22`, `MDUV380_DM1701`, `MD9600`, `MD380`, `MD2017`, plus `Build_tools`
and `Voice_Prompts`. Latest release is **R20260131**. MK22 history: R20210529 →
R20210711 → R20220228 → R20230304 → R20231231 → R20240908 → R20260131. Mirror:
`opengd77.eu`.

⚠️ Those directory indexes require raw `curl` — readability-based extractors return
nothing, which is exactly how `opengd77.com/downloads/` got mischaracterised here as
"an empty static husk."

| Release zip | Platform | Source files |
|---|---|---|
| `OPENGD77_MK22_20260131.zip` | NXP MK22 + HR-C6000 (GD-77, DM-1801, RD-5R) | 136 `.c` / 155 `.h` |
| `OpenGD77_MDUV380_DM1701_20260130.zip` | STM32F405 + HR-C6000 (MD-UV380, RT3S, DM-1701) | 140 `.c` / 190 `.h` |
| `OpenGD77_20260131_python_tools.zip` | host-side tools | — |

⚠️ **Build constraint** (release `Readme.md`, VK3KYY 2026-02-02): *"Only build the
sources using NXP MCUXpresso IDE version **v24.12 or older**. Newer versions cause
problems with Tx audio, and currently its not known why."*

⚠️ **Not GPL, and GitHub's "GPL-2.0" label on the `open-ham` mirror is wrong.** The
actual `license.txt` is BSD-3-style with an added **clause 4: "Use of this source code
or binary releases for commercial purposes is strictly forbidden."** Non-commercial only.

⚠️ **None of this is DM-32 source.** MK22 is HR-C6000, MDUV380 is STM32F405 + HR-C6000,
and the **DM-32 is HR-C7000**. Treat OpenGD77 as the parent codebase on cousin silicon:
UI, menus, scan and codeplug logic share lineage; the radio and baseband layers do not.
It is the right place to learn how a feature is *supposed* to behave — not a build base
for this radio.

Useful against the open scan regression: the scan state machine lives in
`user_interface/uiChannelMode.c`, `uiVFOMode.c`, `uiUtilities.c` and `uiGlobals.c`,
with radio-side handling in `hardware/HR-C6000.c`. `scan_dwell_time` ("Scan dwell") is a
real upstream setting present in every language header — so DM-32 reports of dwell and
delay having no effect are exercising a genuine upstream feature, not an imaginary one.

Also live: [`dondch/OpenGD77-AES256`](https://github.com/dondch/OpenGD77-AES256), an
active fork (commits through Sep 2026) built on official R20260131, targeting the MDUV380
10W Plus. Carries scan-relevant work — `ENABLE_FAST_SCAN`, RSSI-filter sharpening while
scanning and sweeping, VFO-sweep noise-floor averaging — plus a DMR-Association AES-256
OFB implementation. ⚠️ Per its own README, AES-256 voice is **illegal on amateur bands in
most countries**, and its license is non-commercial. Read it; do not transmit it.

⚠️ Correction history: an earlier revision also said "no repo exists under that account."
Wrong as well — the `rogerclarkmelbourne` account is live with ~11 repos, including
**[`rogerclarkmelbourne/DM32`](https://github.com/rogerclarkmelbourne/DM32)** ("Baofeng
DM32 related things", created 2026-01-24, last pushed 2026-06-25).

### DM-32 tooling source: `rogerclarkmelbourne/DM32`

Real, readable source — just **tooling, not firmware**. 83 files, and a recursive tree
scan finds **zero** `.c` / `.h` / `.cpp` / `.s` / `.asm` / `.ld` / `.mk` files.
No license file is declared on the repo.

- `python/` — the useful part. `C7000_read_Q128.py`, `C7000_write_Q128.py`,
  `C7000_read_progmem.py`, `C7000_write_progmem.py`, `dm32_read_Q128.py`, and
  `DM32_firmware_loader.py` (which can detect and handle official firmware files).
  This is the C7000 flash/progmem read-write layer and the loader — worth reading before
  writing any of our own DM-32 tooling.
- `CPS_HACKED/DM32_CPS_HACKED.zip` — 4.3 MB patched CPS.
- `M7OCM/branches/` — a flattened copy of the `M7OCM/DM-32UV` archive, reorganised from
  branches into directories (commit 2026-06-25). Carries stock images including
  `DM32.01.L01.048.bin` (our recommended build), the `DM-32UV-Mods` band-opened
  images, the `HR-Vocoder-DM-32UV-Firmware` branch, CPS v1.22–v1.60, and
  `open_uv008.zip` (the Q128 flash-dump tool).

⚠️ That archive also contains `CPS/default-adjust-mode.test`. **Do not load it** — adjust
mode holds per-radio RF calibration; someone else's values will de-calibrate your radio.

**Reconfirmed 2026-09-30.** Binary-only is the deliberate current state, not an
oversight: the porter's stated position is that a GitHub repo comes *"once the code base
is more stable and a github can be set up."* Builds are now posted **only** to
infotex58 — the official OpenGD77 forum is archived and closed to new posts.

⚠️ **OpenDM32 is not Roger Clark's project.** Asked directly, VK3KYY said he has nothing
to do with it and pointed the questioner back to infotex58. He supplied the DM32-capable
CPS and publishes the C7000 reverse engineering (above); the firmware port itself is
other hands. Do not file OpenDM32 bugs against his repos.

## Recovery and reset

**Soft-brick recovery** (wrong-hardware flash): remove battery, hold **SK1 +
PTT**, reattach battery and power on, then reflash the correct image. Survivable.

**Factory reset:** upload a CPS file with *allow reset* selected, then power on
holding **SK1 + SK2** to reach the reset menu.

**Flash dump:** the archive's `OpenUV008_Flash_v2.zip` / `open_uv008.zip` reads
firmware off the radio (also works on the Zastone UV008 — same platform, hence
the name). Edit the `.ini` for your paths first, select **GD25Q16** for
read/write SPI flash, pick the COM port, **turn the radio off**, then read.

## CPS

Community archive: [`CPS` branch](https://github.com/M7OCM/DM-32UV/tree/CPS).
Pair the newest CPS with the newest firmware.

| CPS | Size | SHA256 |
|-----|------|--------|
| `BAOFENG_DM-32UV_CPS_v1.60_20260608.exe` | 11.7 MB | `78f9dbce2815057188fd8de6c99b842ba2359745ddd976adef5053293472fd1c` |
| `CPS DMR Radio Setup v1.50.exe` | 4.5 MB | `1f2f8735777c501fc77c1bdd8e915124fff09fca2831e2771be77429c4055441` |

Archive also carries v1.22 through v1.45. The 4.5 MB → 11.7 MB jump between 1.50
and 1.60 is a rebuild, not a patch — worth keeping 1.50 as a fallback, since the
archive's own warning is that the CPS is *"extremely buggy, even the latest, and
the various firmware revisions are too, some features do not work."*

**All OEM CPS builds are Windows PE32.** No macOS path — you need Windows or a VM
with USB passthrough, and passthrough is historically flaky for radio
programming. See [PROGRAMMING-TOOLS.md](PROGRAMMING-TOOLS.md) for NeonPlug and
qdmr as cross-platform alternatives.

### CPS passwords

From the archive's CPS README:

- **Embedded Information** — `374612`
- **Engineering / Adjust Mode** — `66660501`

⚠️ **Adjust Mode is RF calibration.** Chinese-only UI, no English option. Save a
copy of every screen (or export to file) *before* changing anything. The archive
ships a `default-adjust-mode.test` file marked use-at-own-risk — calibration is
per-radio, so loading someone else's values is a worse outcome than a soft brick.

## qdmr DM-32UV patches

The RadioReference author reports qdmr **v0.15.0** needs three local patches to
write DM-32UV codeplugs correctly:

1. `DM32UV` missing from the USB autodetect dispatch
2. RTS asserted at port open breaks the programming protocol
3. `cli/verify` has no DM-32UV case

He intends to submit these upstream and will share them on request. This matches
independently-observed qdmr 0.15.1 DM32 write-path failures. The RTS-at-port-open
issue is the same class of problem seen with CP2102-based interfaces on macOS,
where opening the port asserts RTS.

## Sources

- [M7OCM/DM-32UV](https://github.com/M7OCM/DM-32UV) — CPS, firmware, flash dump tool, mods
- [RadioReference: 049 AES-256 constant-IV verification](https://forums.radioreference.com/threads/dm-32uv-aes-256-constant-iv-bug-verified-fixed-in-firmware-049-on-air-test-36-captures.500405/)
- [Baofeng official download area](https://www.baofengradio.com/pages/download)
- [OpenDM32 forum thread](http://infotex58.ru/forum/index.php?topic=1168.0) (Russian) — open-firmware port, see [README](README.md)
- [va3bpf/OpenDMR](https://github.com/va3bpf/OpenDMR) — FreeRTOS replacement firmware: DMR, P25, NXDN, M17, AM/SSB RX
  - [`p25-core`](https://github.com/va3bpf/p25-core) (IMBE + P25 air interface) · [`dmr-vocoder`](https://github.com/va3bpf/dmr-vocoder) (AMBE+2-compatible) · [`opendmr-cps`](https://github.com/va3bpf/opendmr-cps) · [`opendmr-languages`](https://github.com/va3bpf/opendmr-languages)
  - `docs/p25.md` — HR_C7000 physical-layer mode, register map, block reordering
  - [`fd6818b-test1`](https://github.com/va3bpf/OpenDMR/releases/tag/fd6818b-test1) prerelease · issues [#162](https://github.com/va3bpf/OpenDMR/issues/162), [#174](https://github.com/va3bpf/OpenDMR/issues/174) — the FD6818B reports
- [RadioFoundry/RadioFoundry](https://github.com/RadioFoundry/RadioFoundry) — MIT multi-radio firmware; [radiofoundry.org](https://radiofoundry.org) web installer and codeplug editor
  - `docs/spec/hardware-dm32.md` (§8.10 = the two RF sections) · `codec-dm32.md` · `modem-hrc7000.md` · `pa-keyup.md` · `air-interface.md` · `cps-protocol.md` · `radios.md`
  - `drivers/rf/fd6818/fd6818_setup_b.c` — the set-up B OpenDMR adopted
- [tylerwatt12/Open25-DM32](https://github.com/tylerwatt12/Open25-DM32) — earlier P25-on-DM32 work (GPL; OpenDMR cites its documentation only)
- Thanks to RA4FHE for the research behind OpenDM32.
