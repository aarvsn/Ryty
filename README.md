# Ryty

Automatic porting of PlayStation 5 and PlayStation 4 executables to native Linux, Windows,
and macOS binaries (plus experimental iOS targets).

Ryty includes a [relinker](core/relinker) that converts the executable to the
target system's native format and implementations of
[system PRX libraries](core/libs/prx) suitable for dynamic linking. No
emulation, no separate runtime process: guest code runs as host code.

Ryty is a fork of [AnyPS5](https://github.com/boykopovar/AnyPS5) - see
[authors](AUTHORS.md) and [acknowledgments](#acknowledgments). 

## Status

The progress block below is the only progress display. It is plain text
inside the README, refreshed every day by the [README progress
workflow](.github/workflows/readme-progress.yml).

<!-- PROGRESS:START (this block is regenerated daily by .github/workflows/readme-progress.yml with tools/update_readme_progress.py; do not edit by hand) -->
### Live progress - updated 2027-01-02

```text
Libraries     ██████████████░░░░░░░░░░░░░░░░  18308/39615 (46.21%)
RDNA2 forms   ██████████████████████████████  1460/1460 (100.00%)
gfx1013 forms █████████████████████████████░  1484/1560 (95.13%)
```

| Library | Implemented | Declared | Progress |
| --- | ---: | ---: | --- |
| [`libSceNKWebKit`](core/libs/prx/libSceNKWebKit) | 4066 | 11252 | `████░░░░░░ 36.14%` |
| [`libSceIcu`](core/libs/prx/libSceIcu) | 329 | 2766 | `█░░░░░░░░░ 11.89%` |
| [`libSceNpCppWebApi`](core/libs/prx/libSceNpCppWebApi) | 1519 | 1849 | `████████░░ 82.15%` |
| [`libc`](core/libs/prx/libc) | 1809 | 1813 | `██████████ 99.78%` |
| [`libSceLibcInternal`](core/libs/prx/libSceLibcInternal) | 689 | 1126 | `██████░░░░ 61.19%` |
| [`libkernel`](core/libs/prx/libkernel) | 751 | 794 | `█████████░ 94.58%` |
| [`libkernel_sys`](core/libs/prx/libkernel_sys) | 181 | 777 | `██░░░░░░░░ 23.29%` |
| [`libSceJsc`](core/libs/prx/libSceJsc) | 119 | 737 | `██░░░░░░░░ 16.15%` |
| [`libSceUserService`](core/libs/prx/libSceUserService) | 44 | 695 | `█░░░░░░░░░ 6.33%` |
| [`libSceLibreSsl3`](core/libs/prx/libSceLibreSsl3) | 550 | 667 | `████████░░ 82.46%` |
| [`libSceSystemService`](core/libs/prx/libSceSystemService) | 144 | 617 | `██░░░░░░░░ 23.34%` |
| [`libSceNpManager`](core/libs/prx/libSceNpManager) | 229 | 551 | `████░░░░░░ 41.56%` |
| [`libSceNpCommon`](core/libs/prx/libSceNpCommon) | 385 | 489 | `████████░░ 78.73%` |
| [`libwebrtc`](core/libs/prx/libwebrtc) | 289 | 412 | `███████░░░ 70.15%` |
| [`libSceLibreSsl`](core/libs/prx/libSceLibreSsl) | 275 | 402 | `███████░░░ 68.41%` |
<!-- PROGRESS:END -->

<sub>* System libraries: percentage of the functions known to the project so far (declared in [core/libs/prx](core/libs/prx)), not of every PS5 system function. The total grows as more functions are declared.</sub>

Unsupported or unexpected states throw a C++ exception, usually `std::runtime_error`. An exception that nothing catches prints its `what()` to stderr and ends the process.

The [shader recompiler](core/shader/recompiler/Recompiler.cpp) successfully produces SPIR-V (validated via [Spirv-Tools](3rdparty/SPIRV-Tools) when built with `ANYPS5_ENABLE_SPIRV_TOOLS`).

## Build

The relinker CLI uses only the C++20 standard library.

```sh
git submodule update --init --recursive   # the runtime libraries need the 3rdparty submodules
cmake --preset linux-release          # or windows-release in an MSYS2 UCRT64 shell, macos-release on macOS
cmake --build build/linux-release --parallel
ctest --test-dir build/linux-release --output-on-failure
```

Without the submodules the build degrades to the relinker CLI and its tests.
Full dependency and toolchain notes, including the Windows MinGW requirement
for the runtime libraries, are in
[docs/user/BUILDING.md](docs/user/BUILDING.md).

On Intel hosts, pass `--to-intel` to the relinker to lower supported
AMD-only instructions in the executable and bundled `sce_module`/`sce_modules`
PRX files. The ported image is then re-scanned and the port fails if any
AMD-only instruction survived, and the CLI warns when it runs on an Intel host
without `--to-intel`. Unsupported instructions or stub jumps outside the
x86-64 relative branch range produce an error.

```sh
ryty --to-intel --verbose in.elf out.elf   # lower AMD-only instructions and confirm none remain
ryty --version                             # print the release
ryty --batch ./games --windows             # port every ELF in ./games into ./games/ported
ryty --config port.ini in.bin out          # read options from an INI file
ryty --dry-run --verify in.bin out.elf     # analyze without writing, then verify
```

Apple targets:

```sh
ryty --macos --universal --bundle in.bin game          # double-clickable Apple Silicon-ready .app
ryty --macos --macos-dyld in.bin game                  # dyld-style Mach-O: rebase/bind/export-trie, bundled modules become Mach-O libraries
ryty --macos --macos-min 12.0 --entitlements dev.plist in.bin game
ryty --target ios --bundle --ipa --provision dev.mobileprovision in.bin game
ryty --target ios-sim --bundle in.bin game             # runs in Xcode's iOS Simulator
```

The porting scheme: every target resolves to an explicit plan - output
format, architecture, loader entry, signature, layout and library path - which
the CLI prints (`Porting scheme: ...`), the GUI and web studio preview live,
and every JSON report records under `"scheme"`:

```sh
ryty --interp /lib/ld-musl-x86_64.so.1 --rpath "" --verify in.bin out.elf
                                     # musl loader, no DT_RUNPATH, NX stack
ryty --target macos --min-os 12.0 in.bin game
                                     # one deployment target for every Apple target
```

## GUI

`ryty-gui` wraps the CLI: pick input/output (or drag & drop them onto the
window), choose the target system, set the porting options, watch the colored
log, export the log, and optionally emit the JSON
report. A live scheme line previews the resolved porting plan (format,
architecture, loader entry, signature, layout) for the current options, and
the Apple deployment target (`--min-os`) and Linux ELF interpreter
(`--interp`) have dedicated fields. The dark/light theme, window layout and
every option persist across
sessions. Batch mode ports every ELF in a folder from the same window. It
launches the `ryty` binary from its own directory. Downloads from CI ship
the GUI with every Qt6 file it needs.

## Continuous integration

[CI](.github/workflows/CI.yml) builds and tests the full tree - CLI, system
libraries, shader recompiler and GUI - on Linux and Windows, packages the
GUI with its runtime, and attaches the platform zips to GitHub releases for
`v*` tags. macOS support is doubled: the Intel leg builds the full runtime,
Metal bridge and the self-contained `ryty-gui.app`
(`Ryty-<ver>-macos-x86_64.zip`, which Apple Silicon Macs run through
Rosetta 2), while the Apple Silicon leg builds and tests the native arm64
CLI (`Ryty-<ver>-macos-arm64.zip`). The [Release
workflow](.github/workflows/release.yml) attaches the patched PRX library
packages, relinker binaries, headers and documentation to the same
releases. The [README progress
workflow](.github/workflows/readme-progress.yml) refreshes the text progress
block above every day. Details: [docs/dev/CI.md](docs/dev/CI.md).

## Documentation

* [Documentation index](docs/README.md)
* [Building](docs/user/BUILDING.md), [usage](docs/user/USAGE.md) and [macOS notes](docs/user/MACOS.md)
* [Progress tracking](docs/dev/PROGRESS.md) - how the README text bars are generated and refreshed
* [Porting pipeline](docs/dev/PORTING_PIPELINE.md) and
  [instruction lowering](docs/dev/INSTRUCTION_LOWERING.md)
* [Conventions](docs/dev/CONVENTIONS.md) and
  [technical debt](docs/dev/TechnicalDebt.md)
* [Contributing](CONTRIBUTING.md), [security policy](SECURITY.md),
  [code of conduct](CODE_OF_CONDUCT.md), [changelog](CHANGELOG.md)

## Compatibility

Per-game status and test reports live in the GitHub discussions, one thread
per title. See the [game compatibility list](docs/user/COMPATIBILITY.md) for
tested games and known issues.

## Input mapping

SDL-mapped game controllers are supported, including analog sticks and
triggers. Keyboard and mouse controls can be configured with a
`ryty-input.ini` file. See [input mapping](docs/user/INPUT_MAPPING.md) for
the supported devices and configuration format.

## Disclaimer

This project is intended for interoperability, research, preservation, and
compatibility purposes. It does not include, distribute, or require
copyrighted software, firmware, cryptographic keys, or proprietary libraries.
Users are responsible for ensuring that any binaries used with this project are
obtained and used in accordance with applicable laws and their respective
license terms.

Ryty is an independent project and is not affiliated with, authorized or
endorsed by Sony Interactive Entertainment. "PlayStation", "PlayStation 4"
and "PlayStation 5" are trademarks of Sony Interactive Entertainment Inc.

## License

This project is licensed under the GNU General Public License version 2 only.

## Acknowledgments

Ryty builds on AnyPS5 by Andrii Semkiv (boykopovar) and its contributors:
the relinker architecture, the PRX system library implementations, the shader
recompiler and the test infrastructure originate from that project.
