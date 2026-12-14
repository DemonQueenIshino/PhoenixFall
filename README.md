# PhoenixFall

**Planned standalone, cross-vendor GPU compute video encoder.**

> **Status:** Brand-new project (initial commit). No code has been written yet—this README outlines the intended scope.

## Overview

**PhoenixFall:** open-source project aiming to run full-featured software video encoding directly on general-purpose GPU compute cores for GPU/Codec combinations that do not have native hardware support.

## Planned Goals

- **Universal GPU Support:** Target **all Vulkan-capable GPUs** via `Vulkan`, with a planned optional `CUDA` path on supported NVIDIA hardware, using stock libraries that come bundled with your GPU drivers.
- **Full Specification Coverage:** Follow current standards from the start (beginning with **`SMPTE RDD 36:2022`** for ProRes across all six profiles, native 10/12-bit color, lossless 8/16-bit alpha, progressive/interlaced modes, and modern HDR color metadata).
- **Standalone & Embeddable:** Provide both a self-contained library (`libphoenixfall`) for integration into creative tools, renderers, and plugins, and a standalone `phoenixfall` CLI (and maybe even a GUI).
- **Modular Foundation:** design the process pipelines so future support for more codecs can be added without requiring major backend changes.

## Planned Roadmap

### Initial Target
- **`PhoenixFall-ProRes` (`SMPTE RDD 36:2022` / `RDD 44:2022`):** End-to-end GPU accelerated encoding across all profiles (`422 Proxy` through `4444 XQ`) with `.mov` and `.mxf` containers.

### Future Additions
- **`PhoenixFall-AV1`:** GPU acceleration to bring faster high-quality `AV1` encoding (including `4:2:2` and `4:4:4` profiles) to systems without dedicated hardware AV1 support (pre RTX40 Nvidia, pre RDNA3 AMD, pre ARC a series Intel).
- **Additional Codecs:** Potential expansion to other production or distribution formats over time.

## License & Notices

- **License:** Licensed under the [`BSD-3-Clause`](./LICENSE) license.
- **Trademarks:** PhoenixFall will be an independent implementation of published specifications (`SMPTE RDD 36:2022`, `SMPTE RDD 44:2022`, and others). *Apple* and *ProRes* are registered trademarks of Apple Inc. PhoenixFall is not affiliated with or endorsed by Apple Inc. or any GPU vendor.