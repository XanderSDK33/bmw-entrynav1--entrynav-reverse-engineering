# CAFD 00000DED: TRACE is HUTR, not a debug/SSH switch

Date: 2026-12-28
Follow-up to issue #1 comments 13-14 (the CAFD / `debug_mode_manager` /
coding-flag discussion).

## Question

Can the coding flag for `debug_mode_manager` be found by decoding the CAFD
`00000DED` from PSdZData and flipping a debug-mode value? Xander's comment 13
proposed reading a coding flag from the HU's CAFD at boot; comment 14
corrected the CAFD to `00000DED` and found only `DEBUG_HCI_TRACE_EIN_AUS`.

## Short answer

The flag is in CAFD `00000DED`, in group `3004` (`SYSTEM_EINSTELLUNGEN`)
byte `0x0B`, and it is the CAFD function **`TRACE`**:

| Value | CAFD label | Meaning in `debug_mode_manager` 3.9.0 / 3.5.0 |
| --- | --- | --- |
| `00` | `nicht_aktiv` | plain field mode |
| `01` | `ext_tracing` | hybrid field mode: ASIX/Edimax + DLT 3490/3804/3806, sshd off |
| `02` | `int_tracing` | plain field mode (not debug, not hybrid) |

This byte is the one our investigation calls HUTR. Flipping it to `01` does
**not** enable debug mode or SSH. Debug mode is selected by
`/var/opt/firewall/switch` or `debug_mode_manager start`. CAFD `00000DED` has
no debug/SSH/Linux/firewall coding function; the only `DEBUG_` function is
`DEBUG_HCI_TRACE_EIN_AUS` (group 3003, byte 2, bit `0x80`: BT HCI tracing).

The CAFD is indeed the right place to look for the flag's **name and allowed
values**, and PSdZData contains the CAFD definitions. Current PSdZData ships
FDL names trimmed to dots; an untrimmed BMW name table restores `TRACE`, which
is why the flag is easy to miss in a plain E-SYS tree.

## CAFD definition evidence

Source: `shamair28/OpenCAFDMap` (MIT), untrimmed BMW name table for CAFD
`00000DED`, file `definitions/untrimmed/00000DED.tsv.gz` (commit
`00661bd77844a789da4b8b6f68fd9fbb83bd8db5`, SHA-256
`471aa582880a8def9a6a2cd32ce16e69bb683798ba83139d8ecd0c31dbfda281`).

The bundle contains three group-3004 layouts; all three agree:

```text
G 3004 ... SYSTEM_EINSTELLUNGEN
F 3004 <layout> 11 11 11111111b TRACE
V 3004 <layout> 11 11 11111111b 00 nicht_aktiv
V 3004 <layout> 11 11 11111111b 01 ext_tracing
V 3004 <layout> 11 11 11111111b 02 int_tracing
```

Group 3004 is 150 bytes (byte 16 onward is `UNBELEGT`). Our runtime file is
`/coding/System_Adjustment` (150 bytes, DID `0x3004`, NCD base `0x300400`),
matching the CAFD layout.

Other names in `00000DED` that can look relevant but are not:

- `DEBUG_HCI_TRACE_EIN_AUS` - group 3003, byte 2, bit `0x80`; BT HCI trace.
- `REMOTE_HMI` - group 3000, byte 107; remote HMI, not a shell.
- `EXTERNE_MOST_DIAG` / `EXTERNER_MOST` - group 3004, byte 10; MOST diagnostics.
- `L4_L6_KOMMUNIKATIONSSCHALTER` - group 3004, byte 2; communication switch.

There is no HUTR, debug-mode, SSH, Linux, firewall or ASIX function in the
00000DED name table.

## NCD and reference coding values

Public NBT coding sample from `DAviS0d/BMW-NBT-Emulator` (commit
`6a7efd89a4a05039751bef3be9e7bba4a3cc3bef`, SHA-256
`6c4aa26128d47a6886dbf49c4648b21eb82adccae149791d76ace8fc3c6d3989`;
CAFD `00000DED` 3.12.25, generic VIN, included there with the owner's consent):

- S0 header: CAFD `00000DED`, version `3.12.25`.
- Full 150-byte group `0x3004` at `0x300400..0x300495`.
- `0x30040B = 0x00` -> `TRACE = nicht_aktiv`.

Our EntryNav reference coding files (extracted from 130.026.001, 130.016.001
and 010.006.019):

| Reference file | Byte `0x0B` | TRACE label |
| --- | --- | --- |
| 130.026.001 active `/coding/System_Adjustment` | `0x01` | ext_tracing |
| 130.026.001 `coding/default/System_Adjustment` | `0x01` | ext_tracing |
| 130.026.001 `coding/MMFactory/System_Adjustment` | `0x01` | ext_tracing |
| 130.016.001 active | `0x01` | ext_tracing |
| 010.006.019 active | `0x01` | ext_tracing |

So the EntryNav reference images are already coded `ext_tracing` (HUTR=1
hybrid baseline), while the public NBT sample is `nicht_aktiv`. The 26 car's
own NCD has not been read; the 130.008.003 field unit's original value is not
known, but it was written to HUTR=01 during a field run.

## Binary behavior

Reference: 130.026.001 `debug_mode_manager-3.9.0`; 010.006.019
`debug_mode_manager-3.5.0` (same call shape, symbols available).

`get_coding_flags()`:

1. Calls the coding-data getter with group `4`, offset `0x0B`, mask `0xFF`.
2. Returns true **only when the value is 1** (ARM `cmp r6,#1`, `moveq`;
   otherwise 0).
3. `do_field_mode()` calls `check_and_set_sshd(false)` and passes the flag to
   the ASIX and Edimax module checks and the firewall-rule selection. 1 ->
   hybrid field profile; 0 -> plain field.

`automatic` first calls `check_debug_mode()`, which reads the 2-byte value in
`/var/opt/firewall/switch` (field `0x021D` or invalid; debug `617*k + 541`,
k >= 1). Debug mode calls `check_and_set_sshd(true)` and the debug firewall;
it does not call `get_coding_flags()`. `debug_mode_manager start` writes that
switch value and enables sshd/ASIX/debug rules.

Consequences:

- `TRACE=01` -> hybrid field (ASIX/Edimax + DLT 3490/3804/3806), SSH stays
  closed.
- `TRACE=00` -> plain field; no DLT, no SSH.
- `TRACE=02` (`int_tracing`) -> `get_coding_flags()` returns 0; plain field in
  the reference binaries. It is not a debug mode.
- Debug/SSH needs `/var/opt/firewall/switch` (root) or
  `debug_mode_manager start` (setuid root/gid 2002/udsdiag), which over ENET
  leads back to the gated F028 routine or to root.

Limits: the 110.x binary and NCD were not inspected. Our CAFD name evidence
covers three group-3004 layouts; the exact 130.026.001 CAFD
`003_015_041` file was not read on this host. The NBT NCD sample is not an
EntryNav or 26-car dump; it is a layout check.

## How to check a car (read-only)

1. E-SYS: connect with the correct F-series target, Expert Mode > Coding >
   HU_ENTRYNAV > Read Coding Data. Save the original NCD; record the CAFD
   version.
2. Inspect byte `0x30040B` in group `3004` (the installer NCD helper or any
   S-record parser can do this). The CAFD label is `TRACE`.
3. Read the value:
   - `0x01` (`ext_tracing`): hybrid baseline; no coding write needed for
     DLT. An adapter must still be recognized by the HU.
   - `0x00` (`nicht_aktiv`): plain field. Only a controlled write of this one
     byte to `0x01`, with readback and a verified NCD backup, is justified for
     hybrid/DLT. Expect DLT 3490, not SSH.
   - `0x02` (`int_tracing`): do not assume hybrid or debug. The reference
     binary maps it to field. Stop and report; changing it is a separate
     decision.
4. Do not edit other bytes and do not look for a separate debug/SSH flag.
   `DEBUG_HCI_TRACE_EIN_AUS` is unrelated BT tracing.

A functional debug/SSH test is not part of this read-only check and is not a
zero-foothold route.

## Sources

- CAFD names: https://github.com/shamair28/OpenCAFDMap (MIT; untrimmed
  `00000DED`; hashes above).
- NCD sample: https://github.com/DAviS0d/BMW-NBT-Emulator (CAFD 3.12.25,
  generic VIN).
- Issue #1 comments 13-15:
  https://github.com/XanderSDK33/bmw-entrynav1--entrynav-reverse-engineering/issues/1
- Independent 130.026.001 / 130.016.001 / 010.006.019 static analysis and the
  130.008.003 field run summarized in
  [130.026.001-crosscheck-2026-12-28.md](130.026.001-crosscheck-2026-12-28.md).
