# bmw-entrynav1--entrynav-reverse-engineering
Non-destructive reverse-engineering of the first-gen BMW EntryNav (HU_ENTRYNAV, Magneti Marelli / NVIDIA Tegra 3) — goal: Android Auto navigation on the OEM Head-Up Display.

# BMW EntryNav1 → Android Auto navigation on the OEM Head-Up Display: full teardown, hardware map, measured dead-ends, and the routes still open

**The goal.** Get **Android Auto turn-by-turn navigation onto the OEM Head-Up Display** of a
first-gen EntryNav F31 — the same manoeuvre arrow + street name + distance that the *factory*
navigation already puts on the HUD, but fed by **Google Maps / Waze** over Android Auto.

**The route I'm pursuing.** Bring **Android Auto onto the head unit itself** — make the HU the
Android Auto receiver (the way the open-source *EntryNav2-Android-Auto* project does), then let a
small HU-resident bridge forward the AA navigation to the HUD over **MOST** (FBlock `0x82`, the
same channel the factory nav already uses — see §6). Wired AA on the HU's own screen is the
realistic first milestone; turn-by-turn on the HUD is the end goal.

**The one blocker.** Both steps need the same thing first: **running my own code on the head
unit.** Everything below is the groundwork for exactly that — the hardware map, what is provably a
dead-end, and the routes that remain. I have **not** achieved code execution yet; I'm posting to
pool knowledge with others stuck on first-gen EntryNav.

> **About this write-up:** the most complete public probing of a first-gen BMW EntryNav
> ("EntryNav1") head unit I can find anywhere, all obtained **non-destructively, on my own
> F31 330d (10/2015, EU-spec)**, over the OEM ENET/OBD link plus a bench teardown with a
> multimeter and an 8-channel logic analyzer. VIN, serial numbers and personal data are stripped
> on purpose; BMW part/firmware numbers are kept because those are what let you match your own unit.

---

## TL;DR

- EntryNav1 is **modular**: a removable **NVIDIA VCM card-edge module** (the Tegra 3 + its own
  Micron NAND, under a dimpled heatspreader) plugged into a **vehicle-side baseboard** (which
  carries the MOST gateway, video serializer, eMMC, GPS, radio, etc.).
- **Network route to a shell is dead** (measured, not assumed): full TCP scan → 0 open ports,
  DROP firewall, ICMP dropped.
- **Diagnostic "enable Linux debug" route is closed**: SecurityAccess (`27`) is not even offered
  in extended session; it sits behind a programming session + seed/key we cannot generate.
- **There is no async UART console on any reachable baseboard test point.** I measured and
  logic-analyzed every header: everything is either a power rail or a **synchronous bus**. I did
  find two real buses (see data) — including a ~307 kHz binary control link that bursts every
  ~8 s, very likely **Tegra ↔ SPC5668 (the MOST gateway)**.
- The Tegra's own USB0 (for RCM) and its console almost certainly only exist on the **card-edge,
  hidden under the VCM** — no public pinout exists for the NVIDIA `900-60852` board or the
  Yamaichi `AK 22 15366 FF` socket.
- **The remaining viable routes:** (1) **Tegra RCM / Fusée Gelée (CVE-2018-6242)** via the
  card-edge — confirmed *applicable* to Tegra 3, not yet attempted; (2) find a bug in the
  **USB/update media parser** (solder-free, but needs the firmware); (3) the pragmatic fallback —
  an **EntryNav2 retrofit** (known-good SSH + AA).

**What I'm asking the community for is at the bottom.**

---

## 1. Unit identification (so you can match your unit)

| Field | Value |
|---|---|
| BMW ZB part number (Sachnummer) | **9399436**, index 01 |
| Type | **NAV ECE 01DF 14**, product line **"EN1"** |
| Supplier | **Magneti Marelli**, MM p/n **503551172133**, built 10/2015 (Slovakia) |
| HWEL | **000019FA** v004.002.001 |
| BTLD (bootloader) | **00001ABA** v110.003.005 |
| CAFD | **00000DED** v003.015.007 |
| IBAD | **0000246A** · FLSL 0000246E · NAVD 00001DDF |
| I-Step / SW | **F020-15-07-501** |
| SoC | **NVIDIA Tegra 3** (SW string `TEGRA_R19064A` → L4T R19 era; the HU's own NIC uses NVIDIA OUI `00:04:4b`) |

---

## 2. Teardown — the unit is modular (this is the key architectural finding)

### NVIDIA VCM (removable card-edge module = the "computer")
- **NVIDIA part `900-60852-4223-300 S`** (Made in China), its own **Micron NAND** (29F-series),
  all under a **dimpled heatspreader** I chose not to remove.
- This carries the **Tegra 3** and is the brains. The Tegra's USB0 / FORCE_RECOV / UART almost
  certainly leave the module **only through the card-edge fingers**.
- Socket on the baseboard: **Yamaichi `AK 22 15366 FF`** high-pin-count edge connector
  (MXM-like). **No public pinout** for either the NVIDIA board or this socket.

### Baseboard (vehicle-side carrier)
| Chip | Marking | Function |
|---|---|---|
| Power MCU **with MOST** | NXP/Freescale **SPC5668GVMG** | the HU's **MOST / HUD gateway** — the bridge to KOMBI/HUD |
| Video serializer | inova **APiX2 INAP375T** | CID (8.8") over a single APIX/HSD coax (bordeaux Fakra) |
| Glue logic | Altera **EPM570F100A5N** (MAX II CPLD) | sits next to the SPC5668 |
| Clock synth | TI **CDCE937PW** | programmable clocks |
| eMMC | Toshiba **THGBM4G6D1KBAIR** (~4 GB, datecode 1539) | baseboard data store |
| SPI NOR | Winbond **W25Q32** (4 MB, SOIC-8) | likely BCT/bootloader for the Tegra boot device |
| CVBS decoder | **ADV7180** | composite reverse-camera path inside the HU |
| Radio IC | NXP **TEF7000HN** | tuner |
| Audio DSP | NXP **SAF7741HV**-class (die markings `ZSD15381` / `58R154.1`) | audio |
| GPS | **u-blox** | navigation GNSS |
| Ethernet magnetics | Pulse **HM11PNL** | confirms the ENET PHY path we diagnose over |
| LDOs | 2× Infineon **TLF4277** | power |

So the HUD data path is **Tegra → SPC5668 → MOST → KOMBI → HUD**. That matters: whatever drives
the HUD has to run on the Tegra and talk to the SPC5668 — which is exactly the ~307 kHz burst
link I measured (§4).

---

## 3. Measured dead-ends (so nobody re-walks them)

**Network shell — DEAD.** The HU's NVIDIA-OUI interface does DHCP on the ENET segment but runs a
full DROP firewall. A complete 1–65535 TCP connect-scan returns **zero open ports**, no RST, ICMP
dropped → no sshd/telnet/adb/http. (I leased it an IP via Windows ICS, then scanned.) This matches
the refused SSH/telnet others have reported. There is no network shell to find.

**What *does* work (but is not code-exec):** read-only diagnostics over ENET — **HSFZ over TCP
6801** to the FEM gateway (UDS). Fine for IDs/coding/DTCs, but it's gateway-routed UDS; no
shell, no filesystem. (DoIP 50160/50161 is *not* served here; that's why stock ISTA-EDIABAS
couldn't connect while my own HSFZ scripts could.)

**Diagnostic "enable Linux debug facilities" — CLOSED.** The job names from the NBT thread
(`_STATUS_` / `_STEUERN_LINUX_DEBUG_FACILITIES_ACTIVATION`) exist, but on HU `0x63`:
- `10 03` → extended session OK, `22 F186` → active session `03` confirmed.
- `27 01/03/05` → **all `7F 27 7F`** (serviceNotSupportedInActiveSession).
- → SecurityAccess doesn't exist in extended session; it lives behind a **programming session
  (`10 02`)** + seed/key. F-series security is signature-based (BMW private key); E-Sys gives no
  reusable key, and even with it a programming session only authorizes **BMW-signed** operations,
  not your own code. Not a code-exec path.

**Media-USB — not an RCM path.** The only user-facing USB is a single **host-mode media port**
(armrest). The HU reads sticks from it; it is not OTG/device and firmware updates over it are
signed + host-mode. No solder-free USB0 there.

**Andream aftermarket CarPlay/AA box — cannot touch the HUD.** It taps the **HU→screen video
link** and has its **own** USB cable; the HU does not see it as a USB device, and it is **not on
MOST**. So it gives CarPlay/AA on the centre screen but can never feed the HUD. (It's also
Linux+Qt with no DRM, for anyone wondering about streaming apps on it.) **Its full internals — specs, firmware and RE findings — are in Appendix A below.**

---

## 4. The novel data: full powered header map + logic-analyzer byte analysis

All headers measured **powered, contact on, DC, ground reference = a confirmed GND pin
(Header B, top row, position 20)**. Then each candidate line was recorded in PulseView (8-ch
24 MHz FX2 clone, fx2lafw) and the raw `.sr` decoded **byte-for-byte** (transition counts +
run-length histograms), not read off a screenshot.

> Connection trick without M/M jumpers: a paperclip in the female end of each analyzer lead,
> into the through-hole. (Keep clips from touching — 2.54 mm pitch.)

### Header C (2×12) — the signal header

| Pos | top (V) | bottom (V) | Verdict (from analyzer) |
|---|---|---|---|
| 1 | 3.3 | 0 | top = **rail** (one power-up step, then flat) |
| 2 | 3.3 | 0 | top = **rail** |
| 3 | 0 | 3 | bottom = **rail** |
| 4 | 3.3 | 0 | top = **synchronous-bus CLOCK**, 307 kHz ⭐ |
| 5 | 3.3 | 3.3 | top = rail; **bottom = synchronous-bus DATA** ⭐ |
| 6 | 1.1 | 1.1 | **synchronous-bus DATA** (fast, MHz) |
| 7 | 1.7 | 1.6 | **synchronous-bus CLOCK** (fast, MHz) |
| 8 | 1.2 | 1.2 | bus (same group as 6/7) |
| 9 | 1.7 | 1.6 | bus (same group) |
| 10–12 | 0 | 0 | ground / idle-low |

### Header B (2×20) — power/ground header
Everything 0 V **except**:
- **top pos 5 = 5.2 V** (a supply)
- **bottom pos 20 = 8.2 V** ⚠️ *this is the 8 V that killed my USB-UART adapter — see §5*

→ **No console on Header B.** Header B top pos 20 = my safe ground.

### Header A (1×5 ring header)
All 5 pins tied = GND bus (it's the **fan connector**). No console.

### The two buses, decoded

**Fast bus (positions 6–9), ~MHz, continuous:**
- pos7 bottom = **38.2 M transitions / 50 s**, run-lengths 75%@1 µs + 25%@2 µs = one dominant
  pattern = **clock**.
- pos6 bottom = **11.4 M transitions**, run-lengths spread 1–12 µs = **data**.
- → clock+data = a **synchronous bus (SPI/eMMC/I²S)**, not UART. An async-UART decoder *did*
  produce fake "ASCII" here — that was async framing forced onto synchronous data. Written off.

**Slow burst link (pos4 top = clock, pos5 bottom = data), the interesting one:**
- At 1 MHz: pos5 = 1389 transitions/50 s (variable 1–13 µs + long idle gaps, idle-high);
  pos4 = 6427 transitions (1–2 µs runs + idle gaps). **Both burst at the same instants**
  (~5, 8, 14, 16, 22, 23 s after power-on) — roughly **every 8 s**.
- Re-recorded at **4 MHz** to resolve it: **pos4 = a clean 307.7 kHz clock** (median period
  exactly 13 samples = 3.25 µs); **pos5 = data synchronously clocked by it** (64% of data edges
  land within 2 samples of a clock edge; the rest cluster exactly one clock period later — phased,
  not the random spread you'd see from async UART). An SPI decode (clk=pos4, data=pos5) =
  **binary, no ASCII**.
- → **synchronous serial bus, ~307 kHz, binary, bursting every ~8 s.** Given the chip layout this
  is almost certainly a **control/status link between the Tegra and the SPC5668 MOST gateway** —
  i.e. HUD-relevant for later, but **not a shell**.

**Bottom line of the console hunt:** every reachable baseboard test point is a **rail or a
synchronous bus**. **There is no async UART login on the baseboard.** The Tegra console (and
USB0) must be on the **card-edge, under the VCM**.

---

## 5. Cautionary tale (please don't repeat it)

I hot-probed a USB-UART adapter (set to **1.8 V**) onto Header B bottom pos 20 **without measuring
it first**. That pin is **8.2 V**. Instant Windows chime, the FTDI dropped off USB and never
enumerated again (VBUS LED only). **New hard rule: measure every pin's DC voltage with a
multimeter *before* you touch it with any adapter/analyzer, and never hot-plug a powered,
unmeasured line.** A separate note: an open MOST fiber connector will keep the ring awake (TX LED
flickering) — reseat it or pull HU power to let it sleep; no damage, fully reversible.

---

## 6. The routes that are still open

**(1) Tegra RCM / Fusée Gelée — CVE-2018-6242.** Every Tegra before T186 (so Tegra 2/3/4) has the
unpatchable BootROM RCM bug: unauthenticated code-exec from the USB stack, bypassing secure boot
and SBK fuses. Confirmed applicable to **T30 (Tegra 3)** (Toradex module list; `tofurky/
tegra30_debrick` as the toolchain: generic T30 payload + `nvflash` + a patched miniloader that
overrides the security-mode check **in RAM**, no fuse write). The blocker is purely physical:
**reach Tegra USB0**, which is on the card-edge. Expected RCM enumeration PID `0955:70xx/73xx`.
*Not yet attempted* — I've chosen not to pull the VCM heatspreader or cut into the card-edge yet.

**(2) USB / update media-parser bug (solder-free).** The industry pattern (CVE-2018-9322 on
NBT; KeenLab Black Hat USA 2019 showed the NBT nav-map-update *config* is unsigned and overflows a
1024-byte stack buffer → root; Mazda/Subaru/Nissan parser bugs) says the update/media parser is
the real root vector — and it **bypasses code-signing rather than breaking it**. Caveat: that's
all NBT (Intel/Harman), patched mid-2018; **there is no public EntryNav1 USB exploit** and
EntryNav1 is Marelli/Tegra. This means finding our *own* bug in the EntryNav1 update/media parser —
which needs the firmware (§7).

**(3) EntryNav2 retrofit (pragmatic fallback).** A later EntryNav2 unit has a known-good ~€30 SSH
method and proven wired AA on F30 330d LCI, and is fully DIY-codeable via E-Sys (CP/FSC). It
doesn't crack EntryNav1, but it reaches the actual goal.

### The HUD end-point (why code-exec is worth it)
The HUD is driven by **data over MOST**, not video: HU → KOMBI → HUD. The endpoint is MOST FBlock
**`0x82` (HUD_Terminal)** — a **drawing surface**, not a fixed turn-icon set (polygons for the
arrow, UTF-16BE text for street/distance). The clean route is a **HU-resident bridge** that takes
the Android Auto nav stream and emits `0x82` commands through the Tegra's existing `vmostd` /
`libvmostclient.so.1` — which is exactly what the open-source **EntryNav2-Android-Auto** project
implements. That's why getting code onto the Tegra is the whole game.

---

## 7. Firmware manifest (for matching + for anyone who has a dump)

The HU's flash-set, from the bootloader's `sweseq` (BTLD `00001ABA`) and confirmed against the
unit's F101 readout:

```
BTLD 00001ABA · IBAD 0000246A · SWFL:
2250 2251 225D 225E 225F 22C4 245B 245C 245D 245E 245F
2460 2461 2462 2465 2466 2467 2468 2469 246D 268D
```

~21 SWFL containers (the largest is presumably the rootfs/OS = the update/media parser we'd want
to reverse). In full psdzdata these live under `psdzdata\swe\swfl\<ID>_<ver>\`. **Open question:
is the BMW SWFL signed/encrypted?** If so, the readable firmware may exist nowhere online and only
a NAND dump would give plaintext.

---

## 8. What I'm asking for

1. **Card-edge / VCM pinout.** Does anyone have the pinout of the NVIDIA **`900-60852`** VCM
   board or the Yamaichi **`AK 22 15366 FF`** socket — specifically **Tegra USB0 D+/D−, the
   console UART, and FORCE_RECOV**? (The Tesla Model S reportedly used 2× Tegra-3 VCMs — a
   possible service-doc source I haven't chased.)
2. **A dump / decryption status.** Has **anyone ever dumped or decrypted an EntryNav1
   (Marelli/Tegra) NAND or BMW SWFL**? Is the `2250`-family SWFL signed/encrypted in plaintext or
   not?
3. **RCM confirmation.** Has anyone put an EntryNav1 VCM into RCM and read the USB PID, or found a
   **solder-free** USB0 path?
4. **HUD field layout.** Can anyone confirm the MOST FBlock **`0x82` HUD_Terminal** field
   layout/handle numbering on an **F3x / 6WB** cluster? (The repo data is from F52-6WA + F20/F30
   and is unverified on 6WB.)

Happy to share the **read-only HSFZ/UDS method** (direct TCP 6801, no ISTA), the full SVK/firmware
details, the raw `.sr` logic-analyzer captures, and the teardown photos if useful. Everything here
was done on my own car, non-destructively.

---

## Appendix A — the Andream aftermarket CarPlay/AA box (specs, firmware, and what's inside)

Many EntryNav owners add an aftermarket CarPlay/Android Auto box instead of touching the HU. Mine
is an **Andream "MMI" box** (vendor cust. build `EW_B2`, firmware v1.6.13 / v1.6.18). It has been running in my car daily for a few years and does wired/wireless CarPlay/AA on the centre screen flawlessly; the point here is what it is *inside*, and why it still can't reach the HUD. I reversed
its firmware too, and I'm including it because it's a common device and — unlike the signed HU —
it is **wide open**. **The one hard limit: it is *not* on MOST**, so it can put CarPlay/AA on the
centre screen but can **never** drive the HUD. That limit is exactly why the HU route in the main
post is necessary.

**How it integrates.** It sits in-line between HU and screen, tapping **LVDS video + the
iDrive-controller signal + power**; the MOST fibre stays in the OEM HU. The reversing camera is
composite/CVBS on a yellow RCA into the box (switched on the reverse-gear trigger). Media plays as
the car's own Bluetooth/A2DP source, so steering-wheel skip and track titles on the cluster still
work.

**Hardware:**
- SoC: **MStar / SigmaStar SPHE8388** (codename "Gemini").
- WiFi: **Realtek RTL8811** USB (wireless CarPlay/AA).
- A **separate MCU** handles the vehicle/CAN side (the 8388 talks to it over serial); that MCU's
  firmware is *not* in the update images, so read-vs-write on the car bus can't be judged from them.
- Serial debug UARTs present: `/dev/ttyS0` and `/dev/ttydiag`.

**Software stack — NOT Android:**
- Embedded **Linux (BusyBox 1.24) + Qt 5.3.2 + DirectFB**, MStar "8388CarSDK", Linaro arm-2014.05
  toolchain. No Dalvik/ART, no APK support, no Play services, no browser engine. (It borrows a few
  Android pieces — binder, servicemanager, logcat, an init.rc — but it is not Android.)
- "Apps" are **Qt activities compiled as `.so`**: CarPlay (`spcarplay`/`spiap2`), Android Auto
  (`androidauto_service`), AirPlay, CarLife, **Autolink** (Android screen-mirroring over USB/AOA),
  iOS-mirror, BT phone, reversing camera, AUX-in, USB media, YouTube.
- Firmware format: `ISPBOOOT.BIN` (magic `XBUT`, SigmaStar xboot/ISP loader) + `GEMINI_PACK.BIN`
  (magic `GEMINI`, app/data pack), flashed from a **FAT32 USB stick**. Inside: a U-Boot uImage
  kernel + **SquashFS 4.0 (LZO)** layers — rootfs (`/`) 4.2 MB, `spsdk` (`/usr/local`) 51.5 MB,
  `spapp` (`/application`) 17.7 MB. **7-Zip reads the SquashFS directly** (`7z x`).

**What the firmware RE turned up:**
- **Root is free.** `/etc/passwd` = `root::0:0:...:/bin/ash` (no password), `/etc/shadow` empty,
  and `/etc/inittab` = `ttyS0::respawn:-/bin/sh` — a **respawning root shell on the UART with no
  login prompt**. A 3.3 V adapter on `ttyS0` = instant root. BusyBox also ships
  telnetd/ftpd/httpd, so from a root shell you can self-enable network access.
- **Firmware is unsigned** — integrity is only **MD5 per partition (+ a couple of CRC32s)**, no
  signature. Because 7-Zip reads the SquashFS and root has no password, you can **extract → modify
  → repack → reflash** from the same USB stick (same-size partition swap + recompute the
  MD5s/CRCs). Brick risk is low (a bad checksum is *refused*, not flashed; stock images reflash).
  Caveat: every flash does a full NAND erase = factory reset (BT pairings lost).
- **The USB port is host-only** (it reads sticks); the box never enumerates as a USB device, so
  adb-over-USB is a dead end (an `adbd` exists in the SDK layer but doesn't come up).
- **Turn-by-turn data is already inside the box.** The AA/CP service decodes `NavigationNextTurn`
  / `isNavigation`. It's gated off by default (`NavigationStatus=false` in
  `androidauto_config.xml`) but can be enabled. So the *extraction* half of a HUD-nav bridge is
  effectively solved here — the missing half is **putting it on MOST**, which this box physically
  cannot do. (Even with code on the HU, the box is the wrong side of the MOST divide.)
- **Streaming / media reality:** no Widevine/any DRM + no Android runtime → **Netflix/Prime/HBO
  are impossible** on the box, and also via phone-mirroring (Android's `FLAG_SECURE` blanks the
  capture). Built-in YouTube is a broken ~2021 `ytdl-core` port (throttled). Android mirroring is
  **Autolink** (phone app `com.link.autolink`) over USB/AOA; a `sendForceLandscape()` exists in
  the SDK but the UI never calls it (orientation just follows the phone).
- **Config surface:** a hidden Factory/Expert menu (PIN typically `8888` / `88888888`) exposes
  ~200 `Setup*` items (screen, reverse cam / parking lines, projection, iDrive & wheel keys, car
  adaptation, audio/mic DSP); a `runtime_cfg` partition is plaintext `key=value`. The boot logo is
  replaceable through a built-in **User Update → Logo image Update** (writes only the `logo` mtd —
  no full flash, no factory reset).

**Takeaway for the HUD goal:** the box is a fully-rootable little Linux target and perfect for
CarPlay/AA on the centre screen — but a **dead-end for the HUD** because it isn't on MOST. That it
already decodes the turn-by-turn data only underlines where the real wall is for everyone: the
**MOST → cluster transport** — i.e. the head-unit route in the main post.
