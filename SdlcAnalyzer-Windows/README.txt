NEMA/ATC SDLC Analyzer plugin for Saleae Logic 2 — Windows x64 build
-
Source: https://github.com/wxinix/SdlcAnalyzer
Built:  2026-08-11, Visual Studio 2022 / CMake, x64 Release,
        against Saleae's official AnalyzerSDK

VERIFY BEFORE INSTALLING:
The DLL is not code-signed, so Windows cannot tell you who built it. Check
its SHA-256 against the value below (also in SHA256SUMS at the repo root)
and do not install it if they differ. In PowerShell:

    (Get-FileHash .\sdlc_analyzer.dll -Algorithm SHA256).Hash

Expected:
    7F5B15BC73CA7D7F1B999C9CCE011A0B5BD93E77C1D22AF5543BD5CE91D59553

Get the file only from this repository's own GitHub page. A checksum from the
same place as the file catches a corrupted or swapped copy from somewhere
else, but not a change to this repository itself; if you need that, build it
yourself from the upstream source below.

INSTALL (Logic 2 on Windows):
1. Put sdlc_analyzer.dll in a folder only your account can write to, e.g.
   %LOCALAPPDATA%\SaleaeAnalyzers\
   (Avoid a new folder at the root of C:\. By default other local users can
   write to it, and could swap the DLL that Logic 2 loads.)
   No administrator rights are needed.

2. Open Logic 2 -> Settings -> "Custom Low Level Analyzers" -> set the search directory to that folder.

3. Restart Logic 2.

4. Add an analyzer: it appears as "NEMA/ATC SDLC".

Only install sdlc_analyzer.dll. Do not copy any Analyzer.dll from this repo's
artifact/ folder: Logic 2 ships its own.

SUGGESTED SETTINGS FOR TS2 BUS CAPTURE:
- Bit rate: 153600 bps (TS2)  /  614400 (ATC)
- Clock mode: Bit Synchronous (External Clock): capture the clock line on a second channel and select it
- CRC: CRC-16-CCITT, Address: Basic, Control: Modulo 8
- Polarity inversion available if probing the RS-485 '+' wire single-ended

The .dll file works on windows only and Logic 2.

Upstream source: https://github.com/wxinix/SdlcAnalyzer (MIT License, (c) 2026 Wuping Xin).
This repo redistributes an unmodified compiled build of that MIT-licensed source.
