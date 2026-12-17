# Where these binaries come from

| File | What it is | Source | License |
|---|---|---|---|
| `SdlcAnalyzer-Windows/sdlc_analyzer.dll` (same file as `artifact/bin/Release/sdlc_analyzer.dll`) | The SDLC analyzer plugin, Windows x64 Release | https://github.com/wxinix/SdlcAnalyzer | MIT, (c) 2026 Wuping Xin. Full text in `SdlcAnalyzer-Windows/LICENSE-SdlcAnalyzer.txt` |
| `artifact/_deps/analyzersdk-src/lib_x86_64/Analyzer.dll`, `lib_arm64/Analyzer.dll` | Saleae's AnalyzerSDK runtime library, pulled in by the build | https://github.com/saleae/AnalyzerSDK (`master`, not pinned) | The SDK repository declares no license. These are Saleae's files, not built here. Logic 2 ships its own copy; do not install these. |

Build: GitHub Actions, `windows-latest`, Visual Studio 2022 / CMake, x64 Release, on 2026-08-11 (the DLL's PE timestamp is 2026-08-12 02:42 UTC).

Upstream commit: the workflow at the time cloned the upstream default branch without recording the commit. The upstream `main` has been at `32c34e124d6615a67d3faf510327b101ee9aef32` (2026-03-21) since before the build, so that is almost certainly the source, but the build did not record it.

The binaries are not code-signed and the build is not reproducible, so the SHA-256 values in `SHA256SUMS` only show that you have the same bytes this repository published. Anyone who needs more than that should build from the upstream source.

This repository makes no changes to the upstream source.
