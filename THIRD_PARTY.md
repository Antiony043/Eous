# Third-Party Notices & Licenses

Original Eous and Corona code is licensed under [AGPL-3.0-only](LICENSE) (`Copyright (C) 2026 Antiony043`). Target client: `CNBetaWin3.5.1` (`0.2.4`, Zig `0.17.1`, Windows x64).

- **Client hooks & defaults**: Adapted from [remielle/thaumiel](https://git.xeondev.com/remielle/thaumiel) (`43175d5d`, `f61aab00`) and cross-checked with [RiduTimes/glider](https://git.xeondev.com/RiduTimes/glider) (formerly `CovenantOfDayat/storyteller` / `cecilia/harp` / `CovenantOfDayat/thaumiel`, `ec3cc9af`, `7830b403`, `c13f689`). License retained in [Remielle-patch-AGPL-3.0.txt](licenses/Remielle-patch-AGPL-3.0.txt).
- **Local implementation**: Launcher, Windows CNG SHA-256 checks, on-demand UAC elevation, post-loader-lock DLL init, `W^X` trampoline, and target hashes/offsets in [src/cnbeta350.zig](src/cnbeta350.zig).
- **Toolchain**: Zig (MIT) and mingw-w64. Optional `<game_dir>/eous/` overrides fall back to built-in defaults in [src/defaults.zig](src/defaults.zig).
