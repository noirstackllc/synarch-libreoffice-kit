# @synarch-ai/libreoffice-kit

**A font-aware Office document engine for Node.js.**

`@synarch-ai/libreoffice-kit` is the Synarch Office engine layer developed by **Noir Stack LLC**. It packages a reduced, application-oriented LibreOffice runtime with Node.js APIs for document conversion, rendering, spreadsheet recalculation, and native Office document editing.

The package is designed for applications that need reliable document processing without distributing or managing a full desktop LibreOffice installation.

It supports native platform engines and an optional portable WebAssembly engine, with configurable font discovery, font substitution, resource limits, and runtime selection.

## Project Links

| Resource | Link |
|---|---|
| Website | [Noir Stack](https://noirstack.com/) |
| GitHub | [synarch-libreoffice-kit](https://github.com/noirstackllc/synarch-libreoffice-kit) |
| GitLab | [synarch-libreoffice-kit](https://git.noirstack.com/noirstackllc/synarch-libreoffice-kit) |
| npm | [@synarch-ai/libreoffice-kit](https://www.npmjs.com/package/@synarch-ai/libreoffice-kit) |
| Releases | [GitHub Releases](https://github.com/noirstackllc/synarch-libreoffice-kit/releases) |
| Issues | [GitHub Issues](https://github.com/noirstackllc/synarch-libreoffice-kit/issues) |
| Upgrade Guide | [Upgrading to alpha6](https://github.com/noirstackllc/synarch-libreoffice-kit/blob/master/docs/upgrading-alpha6.md) |

---

## Overview

Version `0.2.5` provides a Node.js integration layer for Office document processing, combining:

- DOCX, XLSX, and PPTX conversion to PDF.
- Direct PNG rendering of Office documents and PDFs.
- Persistent native editing of Word, Excel, and PowerPoint documents.
- Spreadsheet recalculation.
- Configurable font discovery and substitution.
- Native LibreOffice engines for supported operating systems.
- An optional portable WebAssembly engine.
- CLI-based conversion, rendering, and recalculation.
- Shared font metadata caches across converter instances.

The API can be integrated into Node.js services, desktop applications, document-processing pipelines, and offline application environments.

Applications remain responsible for authorization, document storage, user interfaces, and preview presentation.

### Design Priorities

The project prioritizes three areas:

1. **Document fidelity:** Preserve readable text, document layout, drawing, and pagination as consistently as the available fonts and rendering engines permit.
2. **Font control:** Make font discovery, font availability, and substitution explicit and configurable.
3. **Application-oriented distribution:** Retain the document-processing capabilities applications need while removing unrelated desktop functionality and resources.

Reducing engine size is part of the distribution strategy, not the primary objective. The goal is to retain the document import, layout, drawing, and export machinery required for application-level document processing.

## Quick Start

**Requirements**

- Node.js `22.19.0` or newer.
- A supported native platform, or a manually installed WASM engine.
- Linux native engines require glibc `2.28` or newer.

Install the Node.js package:

```bash
npm install @synarch-ai/libreoffice-kit@0.2.5
```

The installation selects at most one matching native engine for the host platform. The portable WASM engine is not installed automatically.

For unsupported native targets, install the matching WASM engine explicitly:

```bash
npm install @synarch-ai/libreoffice-kit-wasm@0.2.4
```

Use the WASM version specified by the adapter's `ENGINE_VERSIONS.wasm` compatibility constant.

### Command-Line Interface

The package provides the `synoffice` command. `dsoffice` remains available as a compatibility alias.

Render an Office document:

```bash
npm exec -- synoffice render \
  --input report.docx \
  --output-dir report-pages \
  --pages 1
```

Convert a document to PDF:

```bash
npm exec -- synoffice convert \
  --input report.docx \
  --output report.pdf
```

Recalculate a spreadsheet:

```bash
npm exec -- synoffice recalculate \
  --input budget.xlsx \
  --output recalculated.xlsx
```

### Node.js API

```javascript
import { createConverter } from '@synarch-ai/libreoffice-kit';

const converter = await createConverter({
  timeoutMs: 120_000,

  // Omit to discover fonts in conventional
  // system and user directories.
  // fontDirectories: ['/absolute/path/to/fonts'],
});

try {
  const result = await converter.render({
    inputPath: '/private/work/document.docx',
    outputPath: '/private/work/document.pdf',
  });

  console.log({
    backend: result.backend,
    missingFonts: result.missingFonts,
    pageCount: result.pageCount,
  });
} finally {
  await converter.dispose();
}
```

Supply absolute paths in caller-owned private directories. The output file must not already exist.

The PDF is written to `outputPath`. The result reports the selected backend, missing font declarations, and page count.

Each render uses a fresh native process or Node.js worker with a private profile. Operations on a single converter are serialized. Cancellation and disposal wait for engine termination and cleanup.

For cancellation, error handling, and resource limits, see the [Node API documentation](https://github.com/noirstackllc/synarch-libreoffice-kit/blob/master/packages/entry/README.md).

---

## Native Document Editing

The `@synarch-ai/libreoffice-kit/editor` entry point provides persistent native editing for DOCX, XLSX, and PPTX documents.

Applications can:

- Open documents from application-supplied bytes.
- Explicitly enable editing.
- Render document tiles.
- Support Impress presentation playback.
- Save snapshots in the original document format.
- Close document processes and clean up associated private files.

The application supplies its own interface and controls document ownership and editing permissions.

See the [Native Editor API](https://github.com/noirstackllc/synarch-libreoffice-kit/blob/master/packages/entry/README.md#native-editor) for lifecycle management, pixel formats, and optional shared-surface transport.

### Comment Handling

Native Word, Excel, and PowerPoint views hide comment bodies, anchors, tags, cell indicators, and hover popups in both read-only and editing modes.

Original-format snapshots retain comment text, authors, and reply links. The editor does not provide a comment-viewing interface.

### Rendering Backends

On macOS and Windows, the native editor supports configurable rendering backends through `renderBackend`.

| Backend | Behavior |
|---|---|
| `auto` | Selects the default native GPU backend when available and falls back to CPU rendering when the GPU context cannot start or the driver is denylisted. |
| `ganesh` | Requires LibreOffice's Skia Ganesh GPU backend. Fails explicitly when unavailable. |
| `graphite` | Enables the experimental Dawn/WebGPU recording path. |
| `raster` | Forces CPU rendering for diagnostics and compatibility. |

The selected backend is reported to the application. Backend failures do not silently select another backend.

Graphite recording failures and WebGPU device errors stop GPU output and report the first failure.

Windows Ganesh shared output requires Vulkan external-memory and Win32 keyed-mutex support. On the tested Adreno X2-45 driver `32.0.163.2`, these capabilities are unavailable. Explicit `ganesh` selection therefore fails with an availability error, while `auto` resolves to `raster`.

Graphite uses Dawn/WebGPU and was qualified separately on that device.

The `0.2.5` Node API retains the published `0.2.4` engine packages:

- macOS and Windows ARM64/x64: native preview engines.
- Linux glibc: conversion and rendering with raster output only.
- WASM: portable document-processing engine.

Linux native engines do not provide native preview. Calling `openDocument()` on those engines rejects.

Switching rendering backends requires opening a new document process. Shared-image receivers remain responsible for releasing frames after display completion.

---

## Font Management

Font handling is a central part of the package's document-processing architecture.

The API provides explicit control over font discovery, font selection, substitutions, and resource limits.

### Font Discovery

The engine can discover fonts in conventional system and user directories or use explicitly configured directories:

```javascript
const converter = await createConverter({
  fontDirectories: [
    '/absolute/path/to/fonts',
  ],
});
```

When `fontDirectories` is supplied, the specified roots replace the default discovery list.

`fontkit` reads font metadata and glyph coverage. Selected font files are passed to the engine as original font bytes.

### Font Selection and Substitution

The package prioritizes exact installed font families when available, including handwriting and decorative fonts.

Default `fontFallbacks` include common Latin and Simplified Chinese families, including:

- Carlito as a metric-compatible alternative for missing Calibri.
- Caladea as a metric-compatible alternative for missing Cambria.

Applications can supply their own fallback groups, replacing the defaults.

Mixed text and symbol content retains a text family as the primary substitute. Symbol-only requests can prefer symbol fonts.

WASM font requests also preserve weight and italic information to improve matching against installed font faces. A font catalog can provide additional fonts for missing glyphs.

These settings select available fonts; they do not install fonts on the host.

See the [default fallback groups](https://github.com/noirstackllc/synarch-libreoffice-kit/blob/master/packages/entry/src/options.ts).

### Font Availability and Resource Limits

The API exposes:

- `missingFonts`
- `maxFontFiles`
- `maxFontFileBytes`
- `maxLoadedFontBytes`

`missingFonts` reports unavailable font families declared in readable OOXML document XML.

Binary Office formats return an empty list because LibreOffice performs font matching internally.

Font discovery and validation occur for each operation. Unchanged font-file metadata can be reused through an in-memory cache and a bounded user-local disk cache.

See [Font Metadata Cache](https://github.com/noirstackllc/synarch-libreoffice-kit/blob/master/packages/entry/README.md#font-metadata-cache).

### Font Deployment Considerations

No font collection is bundled or downloaded by the package.

Deployments must supply fonts appropriate to their documents and redistribution rights. Minimal containers may require additional font installation or explicitly configured font directories.

The WASM engine uses imported fonts only and rejects conversion with `unavailable` when no usable fonts are available.

Native macOS and Windows engines can also use operating-system-managed fonts.

Font configuration improves control over family selection, but does not guarantee identical rendering to Microsoft Office or identical output across engines.

Font metrics can change line breaks and pagination. Additionally, `missingFonts` is not a complete missing-glyph report.

Meaningful engine comparisons require identical document bytes, font files, and export options.

---

## Engine Architecture and Distribution

The package separates the Node.js adapter from its platform-specific execution engines.

Native engines are declared as optional dependencies. The portable WASM engine is distributed separately and installed only when explicitly requested.

### Available Engines

| Package | Platform | Capabilities |
|---|---|---|
| `@synarch-ai/libreoffice-kit-darwin-arm64` | macOS ARM64 | Native conversion, rendering, and preview. |
| `@synarch-ai/libreoffice-kit-darwin-x64` | macOS x64 | Native conversion, rendering, and preview. |
| `@synarch-ai/libreoffice-kit-linux-arm64-glibc` | Linux ARM64 | Preliminary native conversion and rendering. |
| `@synarch-ai/libreoffice-kit-linux-x64-glibc` | Linux x64 | Native conversion and rendering. |
| `@synarch-ai/libreoffice-kit-win32-arm64` | Windows ARM64 | Native conversion, rendering, and preview. |
| `@synarch-ai/libreoffice-kit-win32-x64` | Windows x64 | Native conversion, rendering, and preview. |
| `@synarch-ai/libreoffice-kit-wasm` | Portable Node.js WASM | Portable conversion and rendering. |

Linux native engines require glibc `2.28` or newer and zlib. The Linux x64 build uses manylinux_2_28 and a statically linked C++ runtime.

Windows engines require the corresponding Microsoft Visual C++ v14 Redistributable.

Linux ARM64 support remains preliminary. Earlier builds compiled successfully but crashed on ordinary documents. The engine must be rebuilt with the UNO instruction-cache fix and qualified for conversion and rendering on ARM64 before release.

### Runtime Engine Selection

A normal installation downloads at most one native engine: the package matching the host platform.

When no compatible native engine is available, the adapter can use the manually installed WASM engine.

Examples include:

- musl-based Linux.
- Linux ARM32.
- FreeBSD.
- Windows ia32.
- Hosts without a matching native package.
- Linux systems with glibc below the native minimum.

Without a compatible native engine or manually installed WASM engine, conversion rejects with `unavailable`.

A corrupt installed native engine also rejects with `unavailable`. Conversion failures do not trigger an automatic switch to another engine.

Native preview availability is exposed through:

```javascript
discoverRuntime().nativePreview
```

Preview-capable native engines are available on supported macOS and Windows platforms. Linux native engines provide conversion and rendering only.

The WASM package does not declare npm operating-system, CPU, or libc restrictions. This allows installation on a wider range of hosts, but installation eligibility does not certify every runtime environment.

### Engine Package Resolution

The adapter locates engine packages through Node.js module resolution from its own installation.

Applications that store engine files elsewhere, including Electron applications that unpack dependencies from ASAR archives, can provide `resolveEnginePackage(name)`.

The resolver is supported by:

- `createConverter`
- `createConverterFactory`
- `openDocument`
- `discoverRuntime`

It must return the absolute path to the requested engine package's `package.json`.

If the native package is absent, the resolver throws an error with code `MODULE_NOT_FOUND`.

The adapter does not implement Electron or ASAR-specific behavior.

See the [Engine Package Resolver](https://github.com/noirstackllc/synarch-libreoffice-kit/blob/master/packages/entry/README.md#engine-package-resolver) and [Electron Packaging Example](https://github.com/noirstackllc/synarch-libreoffice-kit/blob/master/docs/packaging.md#engine-package-resolver-for-electron-applications).

### Packaging and Installation

The Node.js API and platform engines maintain independently pinned compatible versions.

Installation uses prepared engine packages. Neither installation hooks nor document conversion compile LibreOffice, download additional engines, or discover an existing system LibreOffice installation.

Distribution uses two package formats:

- **npm:** Standard `.tgz` packages for Node.js installation.
- **GitHub Releases:** Verified XZ transfer archives intended for application builders preparing and bundling engine packages.

Release packaging performs separate size and hash verification for the compressed archive and the exact installation tar.

See [Packaging](https://github.com/noirstackllc/synarch-libreoffice-kit/blob/master/docs/packaging.md) and [Release Procedures](https://github.com/noirstackllc/synarch-libreoffice-kit/blob/master/docs/building.md).

---

## Reduced Runtime and Build Design

The engine builds retain the document-processing components required for application-level conversion and editing while excluding unrelated desktop functionality.

Size optimization occurs across several independent layers.

| Layer | Optimization | Purpose |
|---|---|---|
| Native build | Disable Java/Python, scripting, extensions, Base database connectivity, PDF import, help, dictionaries, galleries, templates, icon themes, remote control, updates, and unused network integrations. | Remove desktop and service functionality outside the intended document-processing path. |
| Native linkage | Statically link Core, restrict exports, and discard unreachable code while retaining required system libraries and Windows CRT dependencies. | Reduce code retained through shared-library export boundaries. |
| Native payload | Remove verified duplicate libraries, SDK tools, launchers, desktop integrations, disabled libraries, scripts, and nonessential resources. | Reduce installed resources and application distribution size. |
| WASM build | Build Writer, Calc, and Impress for headless Node.js workers, with Java/Python, bundled fonts, OpenCL/OpenGL, and Skia disabled. | Retain document-processing capabilities without desktop rendering dependencies. |
| WASM payload | Prune unused icon archives, notebookbars, menus, toolbars, sample documents, splash images, and shell resources. | Reduce resources loaded into the WASM filesystem. |
| Font payload | Exclude bundled font collections and load deployment-supplied font files at runtime. | Allow applications to manage font requirements and redistribution rights. |
| Release transfer | Distribute verified XZ archives for engine downloads. | Reduce transfer size independently of installed payload size. |

The WASM resource-pruning process preserves retained bytes and metadata, regenerates offsets, and leaves the compiled module unchanged.

The Windows build statically links OpenSSL and disables NSS/GPGME. Additional pruning removes unused installers, shell extensions, ActiveX/SharePoint integrations, .NET CLI bindings, desktop launchers, and other unrelated resources.

### Retained Document Capabilities

The following components remain because they support document processing:

- Writer, Calc, and Impress.
- Binary Office and OOXML import filters.
- PDF export.
- PDFium for embedded PDF/EMF graphics.
- Shared document layout and drawing libraries.
- Charts.
- ICU and language resources.
- Required runtime configuration and UI resources.

Binary Office support includes OLE compound documents from Office 97–2003:

- `.doc`
- `.xls`
- `.ppt`

RTF and HTML files renamed with these extensions are not accepted. `.wps` is also unsupported.

The native `en-US` build language selects UI resources; it does not restrict document content to English.

The removed XSLT filters include Word 2003 XML, SpreadsheetML, UOF, DocBook, and XHTML. Binary Office and OOXML conversion filters remain.

The result is a reduced application-oriented document engine, not a minimal PDF library. Its retained document-processing dependencies remain substantial by design.

### Build Recipes and Provenance

The authoritative implementation resides in the repository:

- [Native configuration](https://github.com/noirstackllc/synarch-libreoffice-kit/blob/master/engine/native/configure.mjs)
- [Native payload pruning](https://github.com/noirstackllc/synarch-libreoffice-kit/blob/master/scripts/slim-native.mjs)
- [WASM configuration](https://github.com/noirstackllc/synarch-libreoffice-kit/blob/master/engine/wasm-source/autogen.input)
- [WASM resource pruning](https://github.com/noirstackllc/synarch-libreoffice-kit/blob/master/engine/wasm-source/slim.mjs)

Matching source recipes, patches, hashes, and license notices accompany each engine package.

---

## Recorded Size and Fidelity Measurements

The following measurements are historical local candidate comparisons between the preceding `0.1.2` gzip packages and independently versioned `0.0.1` XZ packages.

They combine payload reductions and compression changes. Download-size reductions should not be interpreted as code-removal percentages or as current npm download sizes.

MB represents 1,000,000 bytes. Unpacked size sums regular files and excludes filesystem allocation and dependency packages.

| Engine | Previous Download | Candidate Download | Download Reduction | Previous Unpacked | Candidate Unpacked |
|---|---:|---:|---:|---:|---:|
| macOS ARM64 | 98.85 MB | 60.49 MB | 38.81% | 301.04 MB | 269.43 MB |
| Node WASM | 56.47 MB | 35.85 MB | 36.51% | 210.24 MB | 190.64 MB |

### Document Fidelity Qualification

The recorded local macOS ARM64 qualification installed the same candidate offline with both native and WASM engine selection.

Six synthetic DOCX/XLSX/PPTX documents per engine covered:

- Chinese and English text.
- Tables.
- Spreadsheet formulas.
- Images.

The fixtures retained identical extracted text, page counts, and 96-DPI rendered pixels compared with the preceding packages.

These results apply to the tested fixtures and host. They do not establish universal document fidelity or qualification across every supported platform.

Additional runtime suites cover:

- External-link suppression.
- Font substitutions.
- Resource limits.
- Cancellation.

Release qualification requires installed-engine evidence.

See the [Build and Qualification Guide](https://github.com/noirstackllc/synarch-libreoffice-kit/blob/master/docs/building.md).

---

## Build and Qualification

See [Building and Qualifying Engines](https://github.com/noirstackllc/synarch-libreoffice-kit/blob/master/docs/building.md) for:

- Platform prerequisites.
- Toolchain requirements.
- Caller-selected paths.
- Explicit build parallelism.
- Engine preparation.
- Installed-package qualification.

Builds must use the source and toolchain versions pinned in the checkout being built.

The repository provides GitHub Actions workflows for native engine builds and release-candidate assembly:

- `.github/workflows/libreoffice-kit-build-native.yml`
- `.github/workflows/libreoffice-kit-candidate.yml`

The native build workflow compiles the declared engines on hosted runners. The candidate workflow assembles the qualification candidate from those artifacts.

## Development

The repository maintains separate native and WASM build recipes against the LibreOffice revision pinned by the `engine/core` submodule.

The submodule relationship is managed through:

- `.gitmodules`, which owns the upstream URL.
- The Git submodule gitlink, which owns the pinned commit.

Checkout scripts preserve the original submodule state and create disposable, patchable source trees under ignored `.build/` directories.

The repository owns component selection, build configuration, resource pruning, and packaging.

### Repository Checks

Run the standard repository checks without building LibreOffice:

```bash
pnpm verify:metadata
pnpm test
pnpm test:packaging
```

Real engine tests additionally require:

```bash
pnpm run build:adapter
```

They also require prepared engine payloads and `LIBREOFFICE_RUNTIME_ENTRY` pointing to the absolute path of:

```text
packages/entry/lib/index.js
```

Build platforms sequentially with explicit parallelism appropriate to the available CPU and memory resources.

Use:

```bash
pnpm gha:matrix
```

to inspect the platform build matrix.

Build output remains in ignored directories.

### Benchmarks

The [Benchmark Documentation](https://github.com/noirstackllc/synarch-libreoffice-kit/blob/master/benchmarks/README.md) describes performance measurements using the public disk API in separate native and WASM installations.

Measurements distinguish initial font indexing from subsequent converter reuse.

For meaningful comparisons, use identical:

- Source revisions.
- Document fixtures.
- Font directories.
- PDF export options.

Frontend transport and painting are measured separately from engine processing.

---

## Licensing and Attribution

Copyright © 2026 Hira Barton.

Synarch fork modifications are licensed to **Noir Stack LLC** under the [Mozilla Public License 2.0 (MPL-2.0)](https://github.com/noirstackllc/synarch-libreoffice-kit/blob/master/LICENSE).

Third-party attributions and license notices are preserved in:

- [NOTICE](https://github.com/noirstackllc/synarch-libreoffice-kit/blob/master/NOTICE)
- [THIRD-PARTY-NOTICES.md](https://github.com/noirstackllc/synarch-libreoffice-kit/blob/master/THIRD-PARTY-NOTICES.md)

The upstream LibreOffice components and other third-party dependencies remain subject to their respective licenses.
