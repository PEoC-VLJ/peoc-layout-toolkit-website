# PEoC Extractor — Academic website

[![Academic Website](https://img.shields.io/badge/Website-peoc--vlj.github.io-0f172a?style=flat-square)](https://peoc-vlj.github.io/peoc-layout-toolkit-website/)
[![Source Repository](https://img.shields.io/badge/Source-PEoC--VLJ%2Fpeoc--layout--toolkit-1e3a5f?style=flat-square)](https://github.com/PEoC-VLJ/peoc-layout-toolkit)
[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue?style=flat-square)](LICENSE)

## Project links

- [Academic website](https://peoc-vlj.github.io/peoc-layout-toolkit-website/)
  — public documentation, user manual, workflow guides and scientific results.
- [Software source repository](https://github.com/PEoC-VLJ/peoc-layout-toolkit)
  — public open-source KLayout plug-in, numerical validation suites and [`v0.5.0rc7.post1`](https://github.com/PEoC-VLJ/peoc-layout-toolkit/releases/tag/v0.5.0rc7.post1) release packages.

An academic prototype developed in the context of KU Leuven’s *Power Electronics on Chip* course. The site explains distributed resistance extraction, current-density analysis and constrained Metal3/multilayer co-design in KLayout, including scientific limitations and an exploratory measured-device comparison against IHP SG13G2 `S542_1` silicon data.

Open `website/index.html` locally. For GitHub Pages, configure the supplied workflow (`.github/workflows/pages.yml`) to deploy `website/`. This repository contains the static documentation website; the software source code and release archives live in [`PEoC-VLJ/peoc-layout-toolkit`](https://github.com/PEoC-VLJ/peoc-layout-toolkit).

Ten static pages: Home, Background, Manual, Examples, Design Discussion, Validation & Results, Demonstration, Development Workflow, References, and Installation (plus a discussion worksheet). Equations are precompiled with real pdfLaTeX (Computer Modern) into SVG; original LaTeX strings are in `website/assets/equation-provenance.json`. No external runtime dependencies.

The software is an academic pre-release candidate (`v0.5.0rc7.post1`), not silicon-validated or a production sign-off tool. AI-assisted software engineering and scientific review under student direction are disclosed. See References for attribution and provenance.

## License

Project-authored documentation and website code in this repository are licensed under the [Apache License, Version 2.0](LICENSE) (Copyright 2026 J. Duron). Third-party references, foundry specifications and cited publications retain their respective owners' terms as documented on the References page.
