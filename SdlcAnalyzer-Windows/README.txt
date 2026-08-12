NEMA/ATC SDLC Analyzer plugin for Saleae Logic 2 — Windows x64 build
-
Source: https://github.com/wxinix/SdlcAnalyzer
Built:  2026-08-11, Visual Studio 2022 / CMake, x64 Release,
        against Saleae's official AnalyzerSDK

INSTALL (Logic 2 on Windows):
1. Put sdlc_analyzer.dll in a folder of your choice, e.g. C:\SaleaeAnalyzers\

2. Open Logic 2 -> Settings -> "Custom Low Level Analyzers" -> set the search directory to that folder.

3. Restart Logic 2.

4. Add an analyzer: it appears as "NEMA/ATC SDLC".

SUGGESTED SETTINGS FOR TS2 BUS CAPTURE:
- Bit rate: 153600 bps (TS2)  /  614400 (ATC)
- Clock mode: Bit Synchronous (External Clock): capture the clock line on a second channel and select it
- CRC: CRC-16-CCITT, Address: Basic, Control: Modulo 8
- Polarity inversion available if probing the RS-485 '+' wire single-ended

The .dll file works on windows only and Logic 2.

Upstream source: https://github.com/wxinix/SdlcAnalyzer (MIT License, (c) 2026 Wuping Xin).
This repo redistributes an unmodified compiled build of that MIT-licensed source.
