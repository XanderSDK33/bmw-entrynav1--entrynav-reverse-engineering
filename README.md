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
dead-end, and the routes that remain.

> ### ⚡ STATUS UPDATE — 2026-12-30: a working SSH path now exists
> When most of this document was written there was **no code execution** on EntryNav1. That is
> no longer true. A **flash-based SSH unlock** (credit **@BimmerSLO**) patches
> `debug_mode_manager` inside the stock `swfl_00002465` image and reflashes it over the normal
> UDS programming session, using L3/L4 keys derived locally from PSdZData — and the root
> password is now public (credit **@moreply**). We have verified every offline prerequisite on
> our own unit and that our "110"-labelled F31 is binary-identical to the `130_026_001` target;
> the flash itself is the one step we have not yet executed.
>
> **Read the whole document as the road that led here.** Where the sections below say "no code
> execution yet" or "the one blocker", that was true at the time of writing and is preserved as
> the measured record. The current status, the six routes with their open/closed verdicts, and
> the exact files involved are in **[Final update — 2026-12-30](#final-update--2026-12-30-ssh-path-verified-on-car-hybrid-read-working)** at the bottom.

I'm posting to pool knowledge with others stuck on first-gen EntryNav.

> **About this write-up:** the most complete public probing of a first-gen BMW EntryNav
> ("EntryNav1") head unit I can find anywhere, all obtained **non-destructively, on my own
> F31 330d (10/2015, EU-spec)**, over the OEM ENET/OBD link plus a bench teardown with a
> multimeter and an 8-channel logic analyzer. VIN, serial numbers and personal data are stripped
> on purpose; BMW part/firmware numbers are kept because those are what let you match your own unit.

---

## TL;DR

- EntryNav1 is **modular**: a removable **NVIDIA VCM card-edge module** (the Tegra (likely T20, see §1) + its own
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
- **The remaining viable routes (updated 2026-12-30):** (1) ✅ **the flash route** — patch
  `debug_mode_manager` inside the stock SWFL and reflash over the normal UDS programming session
  (credit @BimmerSLO); this is now the chosen path and every offline prerequisite is verified on
  our unit (see the Final update at the bottom); (2) a bug in the **USB/update media parser**
  (solder-free, surface confirmed on-car but gated behind signature/filesystem-write — see Route
  3); (3) the pragmatic fallback — an **EntryNav2 retrofit** (known-good SSH + AA). Note:
  **Fusée Gelée (CVE-2018-6242) does NOT work on the Tegra 2 (T20)** in this unit — ruled out.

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
| SoC | **NVIDIA Tegra 2 (T20), most likely — but unresolved.** UART-boot zImage strings (`tegra20_*`, `board_p852`) point to T20; however the `900-60852` VCM is also linked to Tegra-3 Tesla MCU1 modules and `TEGRA_R19064A` is ambiguous, so **T20-vs-T30 is not settled until an on-car RCM-PID read** (T20=`0955:7820`, T30=`0955:70xx`). NIC uses NVIDIA OUI `00:04:4b`. |
| Built | 18 Oct 2015, Slovakia; Class-1 laser unit |
| Display | "CID High" 8.8", driven over a single APIX / HSD coax (bordeaux Fakra) |
| Diagnostic address | HU answers UDS on **`0x63`**, gateway-routed over ENET (see §3) |


> **Firmware branch note.** The same `00001ABA` bootloader shows up on at least two branches across EntryNav1 units: **110.x** (this F31, nav) and **130.x** (e.g. F30 nav `130.020`, F30 non-nav `130.008`, F48 X1 `130.026`). Same `000019FA`/`000019F8` HWEL family. RE findings may not carry 1:1 across the 110/130 split — worth tracking when matching.

---

## 2. Teardown — the unit is modular (this is the key architectural finding)

### NVIDIA VCM (removable card-edge module = the "computer")
- **NVIDIA part `900-60852-4223-300 S`** (Made in China), its own **Micron NAND** (29F-series),
  all under a **dimpled heatspreader** I chose not to remove. Its own serial sticker is visible in
  the photo below. (The same `900-60852` VCM reportedly appears, in pairs, in the Tesla Model S of
  that era — a possible pinout source, see §8.)
- This carries the **Tegra** (likely T20, see §1) and is the brains. The Tegra's USB0 / FORCE_RECOV / UART almost
  certainly leave the module **only through the card-edge fingers**.
- Socket on the baseboard: **Yamaichi `AK 22 15366 FF`** high-pin-count edge connector
  (MXM-like). **No public pinout** for either the NVIDIA board or this socket.

![The removable **NVIDIA VCM** card-edge module — Tegra (likely T20) + its own Micron NAND under the dimpled heatspreader (left in place). This is the "computer"; its USB0 / UART / FORCE_RECOV almost certainly exit only through the card-edge fingers, which is why there is no async console on the baseboard (§4).](vcm.jpg)

### Baseboard (vehicle-side carrier)

![**Baseboard**, component side — the vehicle-side carrier that stays in the car. Carries the MOST/HUD gateway, the APiX2 video serializer, the CPLD, eMMC, radio and GPS. (Circled marks are my own teardown notes.)](baseboard-top.jpg)

![**Baseboard**, reverse side.](baseboard-bottom.jpg)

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

**Network shell over the gateway/ENET path — DEAD.** The HU's NVIDIA-OUI interface does DHCP on the ENET segment but runs a
full DROP firewall. A complete 1–65535 TCP connect-scan returns **zero open ports**, no RST, ICMP
dropped → no sshd/telnet/adb/http. (I leased it an IP via Windows ICS, then scanned.) This matches
the refused SSH/telnet others have reported. Note this is **field mode over the gateway**; a direct USB-Ethernet dongle in field-hybrid/debug is a separate, untested surface (see route 4).

**What *does* work (but is not code-exec):** read-only diagnostics over ENET — **HSFZ over TCP
6801** to the FEM gateway (UDS). Fine for IDs/coding/DTCs, but it's gateway-routed UDS; no
shell, no filesystem. (DoIP 50160/50161 is *not* served here; that's why stock ISTA-EDIABAS
couldn't connect while my own HSFZ scripts could.)

**Diagnostic "enable Linux debug facilities" — CLOSED.** The job names from the NBT thread
(`_STATUS_` / `_STEUERN_LINUX_DEBUG_FACILITIES_ACTIVATION`) exist, but on HU `0x63` (probed over
direct HSFZ, no ISTA):
- `10 03` → `50 03 00 32 01 F4` = extended session OK (P2 = 50 ms, P2\* = 5 s).
- `22 F186` → `03 81` = active session **0x03** (extended) confirmed.
- `27 01 / 03 / 05` → **all `7F 27 7F`** (serviceNotSupportedInActiveSession) — SecurityAccess is
  not even offered in this session.
- the activation is a RoutineControl that needs a **2-byte** routine ID; a naïve `31 03 28` returns
  `7F 31 13` (request-out-of-range / wrong length), so the exact routine ID + control level aren't
  publicly pinned down either.
- → SecurityAccess lives behind a **programming session (`10 02`)** + seed/key. F-series security
  is signature-based (BMW private key); E-Sys gives no reusable key, and even with it a programming
  session only authorizes **BMW-signed** operations, not your own code. Not a code-exec path.


**Root password — our 110.x hash still unknown.** Even with sshd open, root needs a password. The community has since **solved** the Reddit-posted **130.x** DES hash `/ibCivcU3uiaE` — but that is the 130-branch credential, it did **not** open SSH, and our **110.x** unit keeps its own hash in live NAND, still unrecovered. So the credential, if reachable at all, comes *out of* the firmware/NAND, not from brute force.

**Media-USB — not an RCM path.** The only user-facing USB is a single **host-mode media port**
(armrest). The HU reads sticks from it; it is not OTG/device and firmware updates over it are
signed + host-mode. No solder-free USB0 there.

**Serial-console capture attempted — only noise.** I physically connected a 3.3 V USB-serial adapter to the most console-like baseboard point and watched for a boot log: only noise / a floating line, no login banner. Consistent with the logic-analyzer byte-analysis (§4 — that point is a rail/bus, not an async UART) and the Marelli spec (§8 — the Tegra console is on the card-edge, not the baseboard).
**Baseboard connectors that look promising but aren't.** Two early leads died on closer inspection.
A silver connector near the VCM slot that read like a **USB-C service port** in the first photos is
a reflection off the shield edge — there is no such port. And the empty **Hirose / HRS connector**
under the fixed sub-card is the **CD-player connector** (data/power/audio to the CD mechanism — a
separate sub-board, ST **STA1050** + Amtek **AM5810**), not a Tegra console or USB0. Combined with
the media-USB being host-only, **there is no solder-free USB0 anywhere on the baseboard.**

**Andream aftermarket CarPlay/AA box — cannot touch the HUD.** It taps the **HU→screen video
link** and has its **own** USB cable; the HU does not see it as a USB device, and it is **not on
MOST**. So it gives CarPlay/AA on the centre screen but can never feed the HUD. (It's also
Linux+Qt with no DRM, for anyone wondering about streaming apps on it.) **Its full internals — specs, firmware and RE findings — are in Appendix A below.**

---

## 4. The novel data: full powered header map + logic-analyzer byte analysis

All headers measured **powered, contact on, DC**, with the ground reference on a confirmed GND pin
(**B20b** — Header B, top row, column 20). Then each candidate line was recorded in PulseView (8-ch
24 MHz FX2 clone, fx2lafw) and the raw `.sr` decoded **byte-for-byte** (transition counts +
run-length histograms), not read off a screenshot.

> Connection trick without M/M jumpers: a paperclip in the female end of each analyzer lead,
> into the through-hole. (Keep clips from touching — 2.54 mm pitch.)

![The two baseboard signal/power connectors with **my handwritten pin-numbering** (frame from the 4K teardown video): **C** = the 2×12 signal header, **B** = the 2×20 power/ground header. The large QFP at top-left is the NXP **SAF7741HV**-class audio DSP. The per-pin tables below are keyed to exactly this numbering.](headers-numbered.jpg)

![Zoom on the handwritten numbering along the connector edge — the **C** (2×12) and **B** (2×20) rows, with my working marks on the pins I probed.](headers-numbered-crop.jpg)

**My numbering convention (used throughout §4–§5).** Every test point is written **letter + column +
row**: the connector **letter** (**C** = the 2×12 signal header, **B** = the 2×20 power/ground
header), the **column** number marked along the connector in the photos above, and the **row** —
**b** = top (Dutch *boven*) / **o** = bottom (*onder*). So **B20b** = Header B, column 20, top = my
confirmed **ground reference**; **B20o** = same column, bottom = the **8.2 V** pin that killed my
adapter (§5); **C4b + C5o** = the 307 kHz clock + data pair; **C6o + C7o** = the fast-MHz data +
clock pair in the scope shots below. In the per-pin tables, *top*/*bottom* are those two rows and
"pos N" = column N.

**How each pin was screened (and one red herring).** First an **unpowered diode-map** (multimeter
diode mode) to drop the GND pins and shortlist anything reading as a signal junction; then a
**powered DC** reading; then the logic analyzer for a verdict. One trap worth flagging: **C4b and
C5o both read an identical ~1.54 V unpowered** — which looks exactly like a matched differential /
UART pair, and briefly had me convinced. Under power + analyzer they are the **307 kHz clock + data
of a synchronous bus** (below), not a UART. The diode-map shortlist is a starting point, never a
verdict.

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
- **B5b (top, column 5) = 5.2 V** — a supply rail
- **B20o (bottom, column 20) = 8.2 V** ⚠️ *this is the 8 V that killed my USB-UART adapter — see §5*

→ **No console on Header B.** **B20b (top, column 20) = 0 V = my confirmed ground reference** for
every capture.

### Header A (1×5 ring header)
All 5 pins tied = GND bus (it's the **fan connector**). No console.

> Two analyzer gotchas that cost me real time: **(1)** the probe labels are off-by-one — physical
> **CHn = PulseView D(n-1)** (a lead clipped to "CH5" shows up as D4), so label your captures by the
> PulseView channel, not the clip. **(2)** At **1 MHz** sampling the smallest pulse (~1 µs) sits on
> the sample floor: a genuinely fast bus reads as mush, and a "0-transition" pin can simply be a
> lead that **wasn't making contact** — not a rail. Re-recording at **4 MHz** fixed both, and is
> the only reason the 307 kHz bus below could be resolved at all.

### The two buses, decoded

**Fast bus (positions 6–9), ~MHz, continuous:**
- **pos7 bottom (C7o)** = **38.2 M transitions / 50 s**, run-lengths 75%@1 µs + 25%@2 µs = one
  dominant pattern = **clock**.
- **pos6 bottom (C6o)** = **11.4 M transitions**, run-lengths spread 1–12 µs = **data**.
- → clock+data = a **synchronous bus (SPI/eMMC/I²S)**, not UART. An async-UART decoder *did*
  produce fake "ASCII" here — that was async framing forced onto synchronous data. Written off.

![PulseView capture, **C7o** (Header C, column 7, bottom): the fast ~MHz line — **38.2 M transitions in 50 s**, run-lengths 75 %@1 µs + 25 %@2 µs (one dominant period) = the synchronous-bus **clock**.](scope-c7o.png)

![**C6o** (Header C, column 6, bottom): the **data** line on the same bus — **11.4 M transitions**, run-lengths spread 1–12 µs. Clock + data on adjacent pins = a synchronous bus (SPI / eMMC / I²S), not a UART.](scope-c6o.png)

**Slow burst link (pos4 top = C4b = clock, pos5 bottom = C5o = data), the interesting one:**
- At 1 MHz: **C5o** = 1389 transitions/50 s (variable 1–13 µs + long idle gaps, idle-high);
  **C4b** = 6427 transitions (1–2 µs runs + idle gaps). **Both burst at the same instants**
  (~5, 8, 14, 16, 22, 23 s after power-on) — roughly **every 8 s**.
- Re-recorded at **4 MHz** to resolve it: **C4b = a clean 307.7 kHz clock** (median period
  exactly 13 samples = 3.25 µs); **C5o = data synchronously clocked by it** (64% of data edges
  land within 2 samples of a clock edge; the rest cluster exactly one clock period later — phased,
  not the random spread you'd see from async UART). An SPI decode (clk=**C4b**, data=**C5o**) =
  **binary, no ASCII**.
- → **synchronous serial bus, ~307 kHz, binary, bursting every ~8 s.** Given the chip layout this
  is almost certainly a **control/status link between the Tegra and the SPC5668 MOST gateway** —
  i.e. HUD-relevant for later, but **not a shell**.

**Bottom line of the console hunt:** every reachable baseboard test point is a **rail or a
synchronous bus**. **There is no async UART login on the baseboard.** The Tegra console (and
USB0) must be on the **card-edge, under the VCM**.

---

## 5. Cautionary tale (please don't repeat it)

I hot-probed a USB-UART adapter (set to **1.8 V**) onto **B20o** (Header B, bottom, column 20)
**without measuring it first**. That pin is **8.2 V** (I only measured it *after*). Instant Windows chime, the FTDI
dropped off USB and never enumerated again — VBUS LED only, and its COM port went to a ghost device
(`Present=False`). 8 V into a 1.8 V-logic input is simply fatal. **New hard rule: measure every
pin's DC voltage with a multimeter *before* you touch it with any adapter or analyzer, and never
hot-plug a powered, unmeasured line.** (I pivoted the whole console hunt to the logic analyzer after
this — which is why §4 is analyzer data, not UART screenshots.)

A second, harmless incident worth knowing: after that probe the car's **MOST ring would not sleep**
(the optical TX LED kept flickering), even with the ignition off. Cause: an **open MOST fibre
connector** left the ring awake. Fix: **pull the HU's quadlock power** to let the ring sleep (LED
off), then reseat the fibre on reassembly — confirmed fully reversible, no damage, DTCs intact.

---

## 6. The routes that are still open

**(1) Tegra RCM / Fusée Gelée — CVE-2018-6242.** Every Tegra before T186 (so Tegra 2/3/4) has the
unpatchable BootROM RCM bug: unauthenticated code-exec from the USB stack, bypassing secure boot
and SBK fuses. This applies to any pre-T186 Tegra; **which toolchain/PID depends on the exact chip, and T20-vs-T30 is still unresolved** (the zImage says T20 → `0955:7820`; the `900-60852`/Tesla link and the earlier draft said T30 → `0955:70xx`), so **read the RCM PID on-car before committing to either**. For the T30 case: Toradex module list; `tofurky/
tegra30_debrick` as the toolchain: generic T30 payload + `nvflash` + a patched miniloader that
overrides the security-mode check **in RAM**, no fuse write). The blocker is purely physical:
**reach Tegra USB0**, which is on the card-edge. Expected RCM PID `0955:7820` (T20) or `0955:70xx/73xx` (T30) — the read that settles it.
*Not yet attempted* — I've chosen not to pull the VCM heatspreader or cut into the card-edge yet.

Practical notes for anyone trying it:
- **Trigger can be software.** From a boot/shell prompt you set the PMC recovery bit + reset
  (`0x2 → 0x7000E450`, then `0x10 → 0x7000E400`; PMC base 0x7000E400 is common to T20/T30, exact values to verify on-chip), so no physical
  FORCE_RECOV strap is strictly needed *if* you already have a prompt. Otherwise it's a pad/pin to
  GND at power-on — location unknown without the card-edge pinout.
- **Enumeration PID** in RCM/APX is `0955:7820` for **T20**, or `0955:70xx / 71xx / 73xx` for T30 (Ouya 7030 / Surface RT 7130 / Nexus 7
  7330 — SKU-dependent), on **Tegra USB0**.
- **Host matters.** The proven toolchain wants **Linux + a USB3 (XHCI) port**; the Windows path
  (TegraRcmSmash + Zadig/libusbK on the "APX" device) is Switch/X1-oriented and **unproven on T30**.
- The device supplies its **own BCT** via `--getbct`, so a foreign BCT/bootloader (N7, Ouya) is not
  needed; the payload is Tegra-generation-specific (T20 vs T30 — match to the confirmed chip). A strict read-only envelope is payload → `--getbct` →
  `--read` per partition → **STOP** (never `--download` / `--sync`).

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

**(4) USB-Ethernet dongle → direct HU network surface (firmware-derived, untested).**
`etc/udev/rules.d/96-ethDLink.rules` matches a **D-Link DUB-E100 (`2001:3c05`)** or **ASIX
AX88772B (`0b95:772b`)** USB-Ethernet adapter, names it `usbDLink0`, and `startNET.sh` gives the
HU a static **192.168.0.2/24** — a line that does **not** traverse the gateway (which is why
OBD-side scans read dead). Disassembly of `debug_mode_manager` shows the dongle only enumerates
while `asix.ko` stays loaded: `do_field_mode()` loads it **iff** the CAFD `TRACE`/HUTR byte
`0x30040B` == `0x01` (field-hybrid); `do_debug_mode()` (reached via F028) loads it unconditionally
and also starts sshd. Two variants:
- **TRACE=01 (normal `10 41` coding, no F028):** on `usbDLink0`, `fw-field-hyb-mode-v4` opens
  `3490/tcp` (GENIVI `dlt-daemon` log stream), `3804/tcp+udp`, `3806/tcp` — **no SSH**. Plus three
  interface-agnostic chains: `speech-input` **48925** (HARMAN BeComm/DSI, runs as root, imports
  `system` + `CHBJobExecutor` — reachability of `system()` unproven, indirect dispatch),
  `navigation-input` and `conn-static-input`.
- **F028 / debug mode:** adds `22` (SSH) on `usbDLink0` via `debug-input-debug`.

All static/firmware-derived; **nobody has yet coded TRACE=01, plugged a matching dongle and
scanned 192.168.0.2** to see what actually *listens* (firewall-allow ≠ bound-to-interface — it may
be `lo`-only). That one read-only test decides whether this is a usable non-F028 surface.

**Cheap non-code side-step.** The baseboard **Winbond W25Q32** SPI-NOR is a plain SOIC-8 and reads
out with a clip + a cheap programmer (no code-exec, no risk) — handy for understanding the
SPC5668 / MOST boot side even though it can't root the Tegra by itself.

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

For scale, the two dump targets are small: the baseboard eMMC is a ~4 GB Toshiba part and the VCM
carries a single Micron NAND — so a full read-only RCM/`dd` dump fits comfortably on a modest SD
card, which is what makes the **"full dump before any write"** rule cheap to honour. (My local
psdzdata is only the *Lite* set — `cafd` present, `swfl`/`btld` empty — so it can code but not
flash; the real blobs need a full psdzdata, which I'm sourcing separately, not from mirrors.)

---

## 8. What the source documents establish (Marelli HU spec + KeenLab 2018)

Beyond the bench measurements above, two documents pin down *why* the unit behaves as it does.

### A. Magneti Marelli's EntryNav HU interface spec

*(Derived facts only — I won't repost the proprietary document.)*

- **Three-board architecture, by design.** The HU splits into a **Logic Core Board (DB, "daughter board")** = main CPU + memories = the removable NVIDIA VCM; a **Main Board (MB, "mother board")** = the vehicle-side baseboard; and a **Power Board (PB)** = audio amp + power + heatsink. The spec says the Logic Core is meant to be *replaceable* "to upgrade the logic core according to market performance requirements" — i.e. the swappable card-edge VCM is deliberate, not incidental.
- **The harness "Debug UART" is the MCU's, not the Tegra's.** It is wired to the **secondary microcontroller (MPC5668) via a Maxim MAX3221E RS232 transceiver**, for log & trace, and is **optional** (§4.6.4). The **Tegra's** interfaces — 3× UART, 1× JTAG, 3× USB, 2× I2C, 2× SDIO, I2S/TDM — all cross the **DB↔MB card-edge**. So a connector/harness UART gives the MCU's RS232 log, never a Tegra Linux shell. Documentary match to the "no async console on any baseboard point" result above.
- **No Wi-Fi.** A 2015 revision records "Wi-Fi deleted" — EntryNav1 ships **without a Wi-Fi radio** → no native *wireless* CarPlay/Android Auto; wireless projection needs external hardware. (Matches the r/hardwarehacking "no Wi-Fi antenna" note.)
- **USB is host-only.** Up to **3× USB 2.0** host ports (USB1 standard; USB2/USB3 optional, USB3 = "Combox-green"), all host-side (5 V / 750 mA). No peripheral/gadget role in the design — corroborating @mahmoodali-01's kernel-config finding that the device-side USB path is disabled.
- **Apple MFi plumbing exists — as an option.** The spec provides for an **Apple Authentication chip over I2C** (`HU_HWAPPLEAUTH`). The MFi hooks are designed in; physical population is per-variant. (Corroborates @mahmoodali-01's `libBMWiAP` / `va_API_APPLE_AUTH_CHIP_ON_OFF`.)
- **MOST is the HUD road.** 25 Mbit/s MOST, full MOST-master + MOST/CAN gateway (UGW); the **SPC5668 drives the MOST INIC**; optional FOT optical transceiver. The factory HUD path (Tegra → SPC5668 → MOST → cluster/HUD, FBlock `0x82`) is baked into the hardware — which is why code-exec on the Tegra is the whole game.

### B. KeenLab, "Experimental Security Assessment of BMW Cars" (2018)

Public paper: https://keenlab.tencent.com/en/whitepapers/Experimental_Security_Assessment_of_BMW_Cars_by_KeenLab.pdf

Worth stating precisely, because it's easy to over-read:

- KeenLab demonstrated a **remote root shell on HU_NBT** (the Intel head unit, "hu-intel") by **bypassing the firmware code-sign mechanism** in the Central-Gateway↔NBT diagnose protocol (CVE-2018-9322 and related).
- **HU_ENTRYNAV was in their test fleet** — an **X1 (F49)**, unit **MV-130.006.007 / TV-130.006.007** (APPL Oct 2015) — and is named as a peer head unit, **but the paper shows no EntryNav-specific root PoC.** Every demonstrated root shell is on NBT / hu-intel.
- So **"KeenLab rooted first-gen EntryNav" overstates it** — the proven technique targets the NBT (Intel/QNX) side, not the Marelli/Tegra/Linux EntryNav1, which stays publicly unbroken.
- **Why it still matters:** the one BMW-HU root that *has* been achieved came through the **firmware-update / code-signing** surface. That's exactly the EntryNav1 update/media-parser route — and why reading the EntryNav1 firmware offline (full PSdZData SWFL containers) is the lead worth pursuing.

---

## 9. What I'm asking for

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

---

## Community cross-check (2026-12-28)

An independent investigation of 130.026.001 / 130.016.001 / 010.006.019 reference images and a
130.008.003 field unit compared this write-up and the issue threads. Public-safe notes:

- [findings/130.026.001-crosscheck-2026-12-28.md](findings/130.026.001-crosscheck-2026-12-28.md)
- [findings/CAFD-TRACE-HUTR-2026-12-28.md](findings/CAFD-TRACE-HUTR-2026-12-28.md)

Short version: the teardown and the raw F028 observations hold. Our 130.x evidence points to a
Tegra 2-class **T20** rather than Tegra 3, so the T30 RCM route needs a chip or RCM PID check on
this 110.x car; F028 is gated by session 0x60 + SA level 0x15; CAFD 00000DED names HUTR **TRACE**,
which selects hybrid/DLT, not debug/SSH; the root hash is solved; SWFL XMLs are signed but not
encrypted. These findings come from 130.x references and do not override measurements on the
110.x F31; corrections and counter-evidence are welcome.

## Progress update — late December 2026 (detailed)

This extends the 130.x firmware analysis from the cross-check above. **Same honesty caveat:** these are static-analysis findings from the 130.x reference images (our 110.x branch isn't in current psdzdata), observed in disassembly and **not yet demonstrated on the car**. Still **no code execution** on EntryNav1 — but several walls are lower than they looked, and there are concrete things to test. Container provenance: `225E` = LZMA-TAR (carries the integrity DB), `2466` = LZMA-UBI (the Linux rootfs with the binaries below); both unpack offline, consistent with "SWFL signed but not encrypted" above.

### 1. FIS (Marelli file-integrity) is a detector, not an enforcer
The rootfs carries a `FisIntegrityDatabase` (`00_integrity/A-*.xmlf`, namespace `magnetimarelli.com/2011/01/fis`): a per-file hash + mode/uid/gid list. It **does not gate boot or execution** on a mismatch — the worst observed consequence is a diagnostic trouble code. It covers `/etc/*`, most of `/sbin/*` (including `kisurecovery`), systemd units and libraries — but **not** `/system/bin/*` (so the `kisuswagnt` update binary itself is unmonitored) and **not** `/opt/system/etc/*` (so the KISU config below is unmonitored).

### 2. The firewall is mode-based; a coding flag selects "hybrid"
`debug_mode_manager` selects one of three rule-sets (`field` = production, `field-hyb` = hybrid, `debug`), from `/var/opt/firewall/switch` plus the CAFD HUTR **TRACE** parameter. These control files live under `/opt/system/etc/fw/`, which (per §1) FIS doesn't monitor.
- **TRACE** = CAFD `00000DED`, datagroup `0x3004` (SYSTEM_EINSTELLUNGEN), byte `0x0B`, mask `0xFF`; enum `nicht_aktiv=00` / `ext_tracing=01` / `int_tracing=02`. Our NCD reads `00`.
- Setting it to `01` (E-Sys FDL, L3 — reversible) selects **hybrid**: the firewall opens the **DLT log stream (3490)** and **UDS diag (3804/3806)** on `eth0` and on the USB-Ethernet interface `usbDLink0`, plus a speech data port (§3). **Port 22 (SSH) stays closed.** A full root/SSH debug mode exists but needs the `switch` file set to `debug`, which coding alone does not do.
- `usbDLink0` comes up at a fixed **192.168.0.2** only for the two dongles whitelisted in `96-ethDLink.rules` (ASIX `0b95:772b` or D-Link DUB-E100 `2001:3c05`) — the AX88772B/DUB-E100 lead from §6, now confirmed from the udev rule. Host side is `192.168.0.1/24`.

So coding gives **no shell**, but it does give a **read path into the HU internals** (live DLT logs + diag over the dongle) that wasn't reachable before — the basis for verifying everything below on-car.

### 3. A root-owned service is reachable in hybrid
In hybrid the firewall also opens the data interface of the **voice/speech service**, which runs **as root** (`User=root`, caps `CAP_DAC_OVERRIDE` + `CAP_SYS_PTRACE`) and carries a TCP receive thread. Transport is Harman **DSI via `servicebroker`** (TCP 3746), with a firewall-opened data port (48925). It's an **identified candidate code-exec surface** — the only in-binary command-exec sink is a single `system()` (a `cp -f` backup routine), and whether any network-reachable DSI method feeds it attacker-controlled strings is **unproven**. A lead to probe on-car, **not a working exploit**; the method-export table isn't statically recoverable without the DSI interface definitions.

### 4. Update parser (KISU) — extraction vs. verification ordering
`kisuswagnt` is the signature/hash gate. Two extraction paths:
- **Normal install path:** the package is hash- and signature-verified **before** extraction to `/aufs/kisu/install_area`; then pre/post-install scripts run via `/bin/sh`. The plain "feed it an unsigned update" idea is **closed** here.
- **Second (control-command) path:** extracts to `/tmp/kisu/control_command_chk/` with **no signature-verify call visible** in that chain, and the extractor configures libarchive without the secure flags (`archive_write_disk_set_options(0xE7)` — missing `SECURE_NODOTDOT`/`SECURE_NOABSOLUTEPATHS`/`SECURE_SYMLINKS`); the output path is `prefix + "/" + raw-tar-entry-name` with no `..` filtering. Same **path-traversal class** as the NBT `apnnavc` bug cited in §6. **Observed in disassembly, not exercised** — a concrete thing to test, not a claim.
- The KISU config also documents its own bypass: `kisuconf.ini` `[SIGNVERIFYOPTION]` is `1` (full SHA256) on our image; BMW's own comment says mode `2` (SHA1) **bypasses SWUP signature verification**. It's read once at startup (not per-update) and isn't FIS-monitored, but it lives on a read-only FS — flipping it needs an FS-write (a foothold or a NAND rewrite), not a standalone key.

### 5. Android Auto cannot be switched on by coding (settled)
`ceconn` reads its connectivity coding bits via `libcodingdataproxy`; the "A4A" family (datagroup `0x3003`) is **MirrorLink-class** (AOAP + a terminal UI), with **no Google-Android-Auto stack or markers** anywhere in the connectivity firmware. So no coding flag turns the HU into an AA receiver — the **HU-resident bridge (your own code on the HU) stays the only route** to the goal.

### Net
Firmware is readable, FIS doesn't enforce, hybrid is coding-reachable and gives a read path plus a root service to probe, and the update parser has a second extraction path worth testing. **The code-exec question is still open** — nothing here is demonstrated on the car yet. Immediate on-car steps: confirm hybrid comes up over the dongle (3490/3804/3806 open, 22 closed), read the DLT stream, and observe which KISU path a benign update medium actually takes. Corrections, counter-evidence, and anyone able to test on a car or with a **110.x dump** — very welcome.

**Dig in. ⛏️**

---

## Final update — 2026-12-30: SSH path verified, on-car hybrid read working

This section replaces the "still no code execution" status above. In the last 48 hours the
picture changed: a working SSH path exists (credit @BimmerSLO), the root password is public
(credit @moreply), and we confirmed on our own car how a "110" iDrive label maps onto the
`130_026_001` binary. Below is **what we got working, exactly where, and where each piece of
data came from** — so anyone can reproduce or challenge it.

### Where our data comes from (provenance)

Every claim in this section is tagged with one of these sources. We separate *measured on the
car* from *offline static analysis* deliberately — they carry different weight.

| Tag | Source | What it can and cannot tell us |
|---|---|---|
| **[CAR]** | Live F31 330d LCI xDrive, 10/2015, HU_ENTRYNAV, over ENET/HSFZ | Ground truth for this unit. Reversible reads only. |
| **[DLT]** | DLT log stream (TCP 3490) read live over ENET after CAFD TRACE flip to hybrid | Runtime behaviour: what the HU actually does at boot and on USB insert. |
| **[EVFS]** | Our offline `ev_fs` extract of the live HU firmware (binary `130_026_001`) | Exact binaries + shadow hash of *our* unit. Static only. |
| **[PSdZData]** | Our PSdZData 4.63.22 tree on local disk | Stock flashable blobs + security/key material, hash-checkable. |
| **[COMMUNITY]** | This issue thread + BimmerSLO repo | Third-party; cross-checked against our own data where possible. |

### What we got working, and where

| Result | Where it ran | Source | Status |
|---|---|---|---|
| Read HU internals live over Ethernet | On the car, laptop ↔ FEM ↔ HU | [CAR][DLT] | **Working** |
| DLT log stream captured (260 s, 22,919 pkts) | On the car | [DLT] | **Working** |
| "110" iDrive label == `130_026_001` binary | Offline hash compare | [EVFS][PSdZData] | **Proven** |
| Root password verified against our hash | Offline, our shadow file | [EVFS][COMMUNITY] | **Proven** |
| Stock flashable SWFL located + hash-matched | Local disk | [PSdZData] | **Proven** |
| L3+L4 key material present for key derivation | Local disk | [PSdZData] | **Proven** |
| SSH root shell on the HU | — | — | **Not yet done** (flash pending) |

### How the live read path was set up (so it is reproducible) [CAR]

This is the part that was not obvious and cost us the most time, so it is worth writing down:

1. **CAFD TRACE flip.** CAFD `00000DED`, group 3004 byte `0x30040B` (HUTR/TRACE), set
   field→hybrid (`00`→`01`) via E-Sys FDL coding, L3. Reversible. This opens TCP 3490 (DLT)
   on the HU after a reboot.
2. **A DHCP mini-server on the laptop is mandatory.** The HU will not ACK link-local traffic
   until it gets a DHCP OFFER on its own MAC. We run a one-lease, MAC-whitelisted DHCP server
   on the laptop; the HU then takes `169.254.99.50` and port 3490 answers. Without the DHCP
   step, ping "works" intermittently but 3490 stays dead — that cost us an afternoon.
3. **Read-only.** No shell, no secrets in the stream. The access self-closes on the next full
   ignition cycle once the coding is reverted (or after any flash).

Example line pulled live from our HU (first hybrid-DLT session 2026-12-29 evening; USB-insert
test repeated 2026-12-30) [DLT]:
```
7512 2026/12/30 16:08:50.281699 636.2213 34 ENAT TRKS TRKS 0 log info verbose 1
   Adding:'http://www.semanticdesktop.org/ontologies/2007/01/19/nie#description'
```
(Marelli's Tracker component importing NIE semantic-desktop ontologies — ordinary Linux
userland, confirms the HU is a stock WindRiver-Linux stack, nothing BMW-specific here.)

### The six routes we evaluated, and why each is open or closed

#### Route 1 — CAFD TRACE flip → DLT over ENET  **[OPEN · works · non-persistent]**  [CAR][DLT]
See the setup above. This is our live read path. It gives no shell but a genuine window into
HU runtime behaviour, which is what let us close Route 3 with evidence instead of a guess.

#### Route 2 — UDS routine `31 01 F028`  **[OPEN but equivalent to Route 1]**  [CAR]
Over HSFZ via FEM gateway `169.254.53.92:6801` → HU addr `0x63`. Measured on the car:
sessions `03 extendedDiag` and `60 debug` return `7F 31 7E` (subFunction not supported in
active session); session `02 programming` is refused offline (`7F 10 22`, needs SA L5 which
our stock keyset lacks). When ISTA itself triggers F028 inside a programming session it works
and opens 3490 — i.e. it reaches the *same* hybrid end-state as Route 1, not a separate
exploit. Documented so nobody re-walks it expecting a shell.

#### Route 3 — USB software-update parser  **[naive path CLOSED · surface still OPEN but gated]**  [DLT]
Hypothesis: a SWIP file placed on a USB stick makes the KISU update agent parse and install it.
**Tested on the car across two live sessions with the DLT stream running.** What the DLT
actually shows:
- The stick mounts cleanly — `ceconn` mounts `/dev/sda1` (vfat) at `/media/<UUID>`; three
  components then path-traverse it: `ceconn`, the Nepomuk media indexer (TRKM), and USBC.
- **But KISU's SWIP scan path is the internal `/aufs/kisu/swip` on `mmcblk0p5`.**
  `print_partitions` in the DLT confirms KISU never maps the USB mount into its own namespace,
  so a SWIP on the USB root is never picked up. The "drop a SWIP on the stick → KISU installs
  it" idea is **refuted with on-car evidence**, not assumed.
- Separately, a hand-built test SWIP was rejected in ~10 ms on an XSD **namespace mismatch**
  (our XML used `magnetimarelli.com/...`; the real schema is `bmw.com/2008/spc.data.swip`), so
  even on the right path it needs the correct schema **and** a valid RSA signature
  (`SIGNVERIFYOPTION=1` → SHA256+RSA — we have no signing key).

The update parser is still a genuine attack surface — old `libxml2` (2.4–2.6 version strings), a
`libarchive` TAR extractor, a vendor-documented `SIGNVERIFYOPTION=2` SHA1-bypass, and a
`/tmp/kisu/control_command_chk` "faking senderid" auto-install path — but **every one of those
needs either a pre-existing filesystem write or an unproven libxml2 bug**. None is a way in by
itself today. This is exactly why Route 6 (the vendor flash path) wins: it needs no parser bug.

#### Route 4 — D-Bus policy escalation  **[CLOSED for remote]**  [EVFS]
Static analysis of all 22 D-Bus policy files on `130_026_001`: `kisu.conf` and
`com.magnetimarelli.mount1.conf` both grant `send_destination` to `context="default"` with no
interface/member filter — wide open on paper. But `dbus-daemon` listens only on the unix
socket `/run/dbus/system_bus_socket` with EXTERNAL (uid-based) auth: no TCP, no inet listener.
So D-Bus is a privilege playground *once you already have local code-exec*, and no help before
that. Useful later, not a way in.

#### Route 5 — `ceconn` AOAP/iAP2 USB fuzzing  **[STAND-DOWN]**  [EVFS]
`ceconn` runs `User=root` with `CAP_SYS_ADMIN+DAC_OVERRIDE+CHOWN`, ELF built with no stack
canary / no PIE / no FORTIFY, `scanf` present, parsing six AOAP SetString fields. A plausible
root primitive on paper — but a fuzzing crash most likely bricks the USB subsystem partition
on a HU with no external recovery port. Given Route 6 exists and is reversible, **we are
standing down on Route 5** and keeping the notes for later.

#### Route 6 — Flash a patched `debug_mode_manager` (BimmerSLO)  **[OPEN · ready to run]**  [PSdZData][EVFS]
The chosen path. All three BimmerSLO target binaries have hash-matching source blobs in our
PSdZData. For our build:
```
[PSdZData]  /d/psdzdata_full_4_63_22/psdzdata/swe/swfl/swfl_00002465.bin.130_026_001
            size   = 30,223,722 bytes
            sha256 = 6ed24c4891b730de4e983c248d303c4372e6995e2afb43524f2f000cae233eb7

[EVFS]      live HU  debug_mode_manager-3.9.0
            sha256 = 85d94a165fa624a454a3de3e322c904ba3724e4cfba3a977825c4035ba609fc4
                     ( == BimmerSLO's documented original_debug_manager_sha256 for 130_026_001 )
```
L3+L4 are derived locally by SSH Exploiter from our PSdZData `security/*` + E-Sys
`resource.jar` — **no external key**. Our remaining steps: `--self-test` offline, then
`--compat-report` against the live HU, then the patch+flash with a tested stock-SWFL recovery
path and stable power.

### How any other "110" owner gets the needed files

The files are BMW copyright, so they are **not** in this repo — but each is sourced
legitimately from material an owner already has or can install:

| File | Where to get it | Verify |
|---|---|---|
| `swfl_00002465.bin.130_026_001` (30,223,722 B) | PSdZData 4.63.22 (ISPI-Next / ISTA install) | sha256 `6ed24c48…ae233eb7` |
| `security/sec_auth_l3.xml`, `sec_auth_l4.xml`, `sec_keyreference.xml`, `sec_security.lic` | Same PSdZData `security/` folder | present + non-empty |
| `resource.jar` (holds the `bmw_logo.png` passphrase) | E-Sys 3.x / ISTA 4.x: `…\PSdZ\binx64\psdz\resource.jar` | zip opens, logo PNG inside |
| `swe/btld/btld_00001aba.bin.130_026_001` | Same PSdZData | presence only |

Any PSdZData from ~2020 onward with a full `swe/swfl/` tree works; some older archives
(e.g. 4.15.23) ship an **empty** `swfl/` and will not do. If you see
`swfl_00002465.bin.<version>` files, you have what you need. SSH Exploiter then derives
L3+L4 itself; the only secret you add is the public root password.

### Password credit
The DES-crypt root hash `/ibCivcU3uiaE` is identical across 110-labelled, 130.016.001 and
130.026.001 shadow files (empirically verified by @lerngaertenforchheim, and against **our own
[EVFS] extract**). The plaintext was publicly shared by **@moreply** in issue #1 on
2026-12-29. On the flash route, `ssh_exploiter.py` checks the password against the stock EVFS
hash before flashing, so no live RCE is needed to use it.

## Post-SSH goals on this unit (open)

Once SSH is up, in order:

1. **Android Auto over USB (Google protocol, not MirrorLink/A4A).** Rootfs ships
   `libAndroid_plugin.so` and `APPLE=YES` for CarPlay but **no** `ANDROID=YES` — the existing
   "A4A" is pre-AOAP MirrorLink. Plan: reuse @mathisverleye02-arch's iAP2 USB-transport stack
   (MINI-EntryNav1-CarPlay, GPL-3), splice in AOAP → H2BT → H2 once `ceconn` config is
   writable; fallback is an openauto-style AA head on the ARMv7 side into the Marelli Qt
   compositor.
2. **Turn-by-turn on the OEM HUD.** HUD is MOST150 FBlock `0x82` (drawing surface); EntryNav2's
   open-source repo documents the primitive set. RE the HU-side writer (`most_fblock_82_*`),
   then inject maneuver/distance primitives from AA nav-metadata or Waze.
3. **Speed-camera / flitspalen on the HUD.** Parasitic on goal 2: a userland daemon pushes
   warning glyphs to MOST `0x82` from a public DB (SCDB / Waze alerts) using the HU's own GPS.

Currently at step 0 (get root). Post-SSH coordination is centralised on `BimmerSLO/entrynav1`
(roadmap issue opened there); this repo stays the measured-truth record for 110-labelled units.
