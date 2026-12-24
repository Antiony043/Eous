# Eous

[简体中文](README.md) | English

![version](https://img.shields.io/badge/version-0.2.6-blue)
![license](https://img.shields.io/badge/license-AGPL--3.0--only-green)

Client companion patch (`Eous.exe` + `Corona.dll`) for Windows x64 targeting client version `CNBetaWin3.5.3` (`-Dclient_version=cnbeta351` is also supported for `CNBetaWin3.5.1`; close-up / low-angle camera character dithering disabled by default). Client hooks and offsets build on open-source research by **ReversedRooms** (see [THIRD_PARTY.md](THIRD_PARTY.md) for upstream repositories and pinned commits), built to work with [Pyrois](https://github.com/Antiony043/Pyrois) and [Phaethon](https://github.com/Antiony043/Phaethon).

## Download & Setup

Download `Eous-0.2.6-win-x64.zip` from the **[Releases page](https://github.com/Antiony043/Eous/releases)** (already bundled with the Pyrois desktop archive).

1. Extract `Eous.exe` and `Corona.dll` from the release archive.
2. Copy both files into your `CNBetaWin3.5.3` game folder beside `ZenlessZoneZeroBeta.exe` (in the Pyrois desktop app, you can click **Install patch to game folder** instead).
3. Start your local server ([Pyrois](https://github.com/Antiony043/Pyrois) or [Phaethon](https://github.com/Antiony043/Phaethon)) first.
4. Run `Eous.exe` to launch the game (allow UAC elevation if prompted; run `Eous.exe --check` first if you want to verify client file hashes).

## Building from Source

Requires Zig `0.17.1` (`.zigversion`): [Windows x86_64](https://ziglang.org/download/0.17.1/zig-x86_64-windows-0.17.1.zip) · [All builds](https://ziglang.org/download/).

```powershell
zig version
zig build -Doptimize=ReleaseFast
zig build test
```

Compiled binaries appear in `zig-out/bin/`. Tests run against local stubs without launching the game.

## Optional Overrides (`eous/`)

Default connection settings (`http://127.0.0.1:20100`) are compiled into [src/defaults.zig](src/defaults.zig). Create `<game_dir>/eous/` only if you need custom RSA public keys or auxiliary parameters (endpoints in `server_pc.json` remain strictly locked to `http://127.0.0.1:20100`):

```text
GameDirectory/
  ZenlessZoneZeroBeta.exe
  GameAssembly.dll
  Eous.exe
  Corona.dll
  eous/                  # Optional overrides
    server_pc.json
    sdk_public_key.xml
    server_public_key.xml
    crypto-string.txt
```

## Acknowledgements & Community

> **Note:** Eous is independently maintained. The author is **not** a member of or affiliated with ReversedRooms.

Connection hooks and offsets reference **ReversedRooms** and **Xeon** (upstream repositories and pinned commits are maintained in [THIRD_PARTY.md](THIRD_PARTY.md)). ReversedRooms channels (please report Eous issues in this repository):

- [ReversedRooms Discord](https://discord.xeondev.com) · [Telegram](https://t.me/reversedrooms)

## License

Licensed under [AGPL-3.0-only](LICENSE) and provided as-is without warranty. Third-party attributions are in [THIRD_PARTY.md](THIRD_PARTY.md) and [Remielle-patch-AGPL-3.0.txt](licenses/Remielle-patch-AGPL-3.0.txt).
