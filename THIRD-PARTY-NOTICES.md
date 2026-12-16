<!-- SPDX-FileCopyrightText: 2026 Hira Barton -->
<!-- SPDX-License-Identifier: MPL-2.0 -->

# Third-Party Notices

This repository is a Synarch-maintained fork of the LibreOffice Kit wrapper. The authoritative attribution and license notices for incorporated portions are preserved in:

- [LICENSE](LICENSE) — Mozilla Public License 2.0 (MPL-2.0) for the covered repository code
- [NOTICE](NOTICE) — required notices for incorporated MIT-licensed portions and derived font data
- [packages/frame-forwarding/LICENSE](packages/frame-forwarding/LICENSE) — MIT license for frame-forwarding SDK sources
- [packages/entry/NOTICE](packages/entry/NOTICE) — notice distributed with the entry package
- `licenses/` inside each distributed engine package — LibreOffice engine and third-party license materials

## Component inventory

| Component | Role | License / notice |
|---|---|---|
| LibreOffice Core / LibreOfficeKit | Office engine | MPL-2.0 and engine third-party notices |
| Macro LibreOfficeKit fork | Engine build patches and prebuilds | MPL-2.0; see engine package notices |
| Incorporated MIT-licensed portions | Frame-forwarding and integration code | MIT; see NOTICE and packages/frame-forwarding/LICENSE |
| Native font-name data | Derived from LibreOffice Core `fontdefs.cxx` | MPL-2.0 plus Apache-2.0 notice for incorporated work; see NOTICE |
| frame-forwarding SDK | Presentation transport SDK | MIT; see packages/frame-forwarding/LICENSE |
| Windows Node delay-load helper | Windows loading support | Separate notice in `packages/frame-forwarding/src/win-delay-load.LICENSE` |
| npm runtime dependencies | fflate, fontkit, saxes, koffi, and transitive dependencies | Their respective package licenses; preserve generated notices in release artifacts |

Do not remove or replace upstream copyright, license, or NOTICE files when redistributing packages or engine binaries.
