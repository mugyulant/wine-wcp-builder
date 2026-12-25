# wine-wcp-builder

Automated GitHub Actions pipeline that builds [GameNative/proton-wine](https://github.com/GameNative/proton-wine)
as **x86_64 and arm64ec** WCP (Winlator Content Package) files with the
SoftDenchi fixes patch. x86_64 is for Box64 containers / Winlator;
the arm64ec Proton package is for GameNative on ARM64 Android devices.

The build follows the maintained [GameNative/proton-wine build workflow](https://github.com/GameNative/proton-wine/blob/proton_11.0-3/.github/workflows/build-proton.yml):
it uses that repository's `build-scripts`, Android/Bionic patches, userspace ntsync
and fsync support, then adds the SoftDenchi fixes patch before compiling.

## Outputs

| File | Profile type | Compression | Target |
|------|--------------|-------------|--------|
| `proton-<version>-x86_64.wcp` | `Proton` | zstd tar | GameNative |
| `proton-wine-<version>-x86_64.wcp.xz` | `Wine` | xz tar | Winlator CMOD / Ludashi |
| `proton-<version>.1-arm64ec.wcp` | `Proton` | zstd tar | GameNative on ARM64 |

The arm64ec package uses the custom subversion `.1` (for example
`11.0-3.1-arm64ec`) and `versionCode` 3, so it installs beside the stock
`proton-11.0-3-arm64ec` runtime instead of replacing it. After importing,
select the `Proton 11.0-3.1` entry for the game's container.

All archives contain:

```
profile.json        ← package metadata (type, version, wine paths)
bin/                ← Wine ELF executables (wine, wineserver, wineboot, etc.)
lib/wine/           ← Unix .so drivers and Windows PE DLLs
share/wine/         ← NLS files, fonts, build-commit
prefixPack.txz      ← Pre-built Wine prefix
```

## Build source

- **Repository:** [GameNative/proton-wine](https://github.com/GameNative/proton-wine)
- **Default branch:** `proton_11.0-3` (package version `11.0-3`)
- **Architectures:** x86_64 (Box64 / Winlator, plus GameNative x86_64) and
  arm64ec (GameNative on ARM64)

Build source defaults come from the repository. Manual runs can override the
branch with the `wine_branch` input.

## Toolchain

| Tool | Version | Purpose |
|------|---------|---------|
| Android NDK | r27d (`27.3.13750724`) | Unix/ELF cross-compilation for Android |
| bylaws/llvm-mingw | `20250920` | PE DLL cross-compilation |
| Termux sysroot | `build-20260218` | Android libraries (fontconfig, freetype, Vulkan, etc.) |
| ntsync-android | `v0.2.0` | Userspace ntsync (built with Rust) |

The x86_64 build does not run the arm64ec-only FFmpeg / sysvshm steps.
The arm64ec job follows the upstream `build-step-arm64ec.sh` sequence and
also caches FFmpeg (`ffmpeg-7.1.1-aarch64`).

## Automated builds

The workflow runs daily at 06:00 UTC. It auto-detects the default branch of
`GameNative/proton-wine`, resolves its commit, and builds unless a release for
the same date and commit already exists.

Manual trigger: **Actions > Build Wine WCP > Run workflow**

Both architecture jobs run in parallel. The release job waits for both to
succeed and publishes their WCP files in one release.
The release tag format is `proton-<version>-build-<YYYYMMDD>-<source sha>`.

## Directory structure

```
.github/workflows/
  build-wine.yml      ← main CI workflow (x86_64 + arm64ec)
scripts/
  setup-deps.sh       ← Ubuntu 24.04 build dependencies
  pack-wcp.sh         ← legacy packaging helper (not used by the workflow)
```

The Wine source, Android patches and build scripts are checked out from
`GameNative/proton-wine` at build time. The SoftDenchi fixes patch is fetched
from `fitudao3788/wine-patches` (`wine-11.0` branch).

## Credits

- [Wine Project](https://www.winehq.org/) – Windows compatibility layer
- [GameNative/proton-wine](https://github.com/GameNative/proton-wine) – Proton Wine with Android/Bionic support
- [GameNative](https://github.com/utkarshdalal/GameNative) – Windows games on Android
- [bylaws/llvm-mingw](https://github.com/bylaws/llvm-mingw) – LLVM-MinGW with ARM64EC support
- [Arihany/WinlatorWCPHub](https://github.com/Arihany/WinlatorWCPHub) – WCP format reference
