# Launch My Games

**Play your Windows Steam library natively on Apple silicon — no Rosetta 2, no CrossOver.**

[Website](https://launchmygames.app) · [3-Mac Benchmarks](https://launchmygames.app/benchmarks/) · [LGPL Corresponding Source](https://github.com/LaunchMyGames/oss-sources) · [Report a Game / Issue](https://github.com/LaunchMyGames/feedback/issues)

---

### How the Stack Works

```text
Windows Steam Game (x86 / x86_64)
  └── FEX-Emu (MIT) + Wine 11.11 ARM64EC (LGPL-2.1)
        ├── Direct3D 9 / 10 / 11 / 12 ──► DXMT (LGPL-2.1) ──► Metal 4 / MetalFX
        ├── Vulkan                     ──► MoltenVK (Apache-2.0) ──► Metal
        └── OpenGL / Audio / Video     ──► WineD3D / CoreAudio / GStreamer + LGPL FFmpeg
```

- **100% Native ARM64 on Apple silicon** — zero Rosetta 2, zero Wine x86_64 emulation.
- **Measured in the open** — every published benchmark includes rendered FPS, Frame Generation FPS, 1% lows, frametime percentiles, GPU/system wattage, and matched CrossOver 26.3 comparisons across Apple M1, M3 Max, and M6.
- **Built on open source, compliant by design** — all LGPL-licensed components (Wine, DXMT, GStreamer, LGPL FFmpeg, GnuTLS, FreeType, Wine Mono, and their dependency closures) are kept strictly decoupled behind clean dynamic library boundaries so anyone can audit, rebuild, and swap them in.

---

### Public Repositories

| Repository | Purpose |
|---|---|
| [`LaunchMyGames/oss-sources`](https://github.com/LaunchMyGames/oss-sources) | Complete LGPL-2.1 corresponding source code, ordered Wine & DXMT patch series (`434` patches), pinned lock manifests, SHA-256 `MANIFEST.json`, LGPL §4(d) rebuild/relink instructions, and full upstream + dependency tarballs on GitHub Releases. Community patches & upstreaming PRs welcome. |
| [`LaunchMyGames/feedback`](https://github.com/LaunchMyGames/feedback) | Public issue tracker for game compatibility reports, performance regressions, and game benchmark requests. |

---

### Open-Source Standing on Shoulders

Launch My Games exists thanks to the maintainers and contributors of **Wine**, **DXMT**, **FEX-Emu**, **MoltenVK**, **GStreamer**, **FFmpeg**, **Wine Mono**, **SDL2**, **FreeType**, **libpng**, **GnuTLS**, **dxil-spirv**, **Zstandard**, and **LLVM / llvm-mingw**.

Questions, security reports, or LGPL source enquiries: **support@launchmygames.app**
