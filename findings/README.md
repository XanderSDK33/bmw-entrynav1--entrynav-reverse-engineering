# EntryNav1 findings and cross-checks

Public-safe notes from an independent investigation of first-generation BMW
EntryNav1 (`HU_ENTRYNAV`, Magneti Marelli / NVIDIA Tegra, ARMv7 Linux).
Scope: reference images 130.026.001, 130.016.001, 010.006.019 and a
130.008.003 field unit, compared with the main README and issues #1/#2 of this
repository on 2026-12-28.

## Documents

- [130.026.001-crosscheck-2026-12-28.md](130.026.001-crosscheck-2026-12-28.md) -
  what matches the main README, what is wrong or stale, branch/unit map, F028,
  SWFL signing, Apple/HasAppleAuth, network modes and open questions.
- [CAFD-TRACE-HUTR-2026-12-28.md](CAFD-TRACE-HUTR-2026-12-28.md) - follow-up to
  the CAFD discussion in issue #1 comments 13-14: CAFD `00000DED` names the
  HUTR byte `TRACE` (group 3004, `0x0B`); values, NCD check and why it selects
  hybrid/DLT, not debug/SSH.

## Headline

- The teardown, header/no-UART measurements, F028 status/response table and
  KeenLab reading in the main README are consistent with our evidence.
- The main README's Tegra 3 / T30 RCM identification is contradicted by
  production T20 evidence in 130.026.001, 130.016.001 and 010.006.019.
- F028 activation is gated by session `0x60` + SecurityAccess level `0x15`
  (RSA-1024/e=3 selector 5; L5 key missing), not by a generic Programming or
  Coding session. Normal NCD coding uses `10 41` + level `0x01` and is a
  separate path.
- `get_coding_flags()` reads the CAFD function `TRACE`, which is our HUTR byte.
  It selects hybrid field mode (DLT 3490), not debug/SSH. Debug mode needs
  `/var/opt/firewall/switch` or `debug_mode_manager start`.
- The root DES hash is solved; the credential does not open SSH 22.
- SWE XML blocks are signed (RSA-1024/MD5), not encrypted; the SWFL containers
  are readable, though the exact 130.008.003 containers are still missing.
- `HasAppleAuth` is a variant property (true for real EntryNAV/EntryMED
  variants); `API_APPLE_AUTH_CHIP_ON_OFF` is a coding item. Physical Apple
  chip population is still unmeasured.

## Evidence and limits

- Static analysis of the reference images, offline NCD/CAFD checks and public
  factory documentation only. No 26-car write was made for these notes.
- Xander's 110.x F31 was not physically inspected. Its SoC, NCD, CAFD version
  and `debug_mode_manager` build still need their own check before applying
  the 130.x findings to it.
- No credentials, VINs, private keys, exploit chains or vehicle-specific
  secrets are included. The root password plaintext is intentionally omitted.
- Corrections and counter-evidence are welcome; please include the firmware
  branch, BTLD/CAFD version and whether the observation was static or on-car.
