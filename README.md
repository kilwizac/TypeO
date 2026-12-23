<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/brand/typeo-banner-dark.svg">
    <img alt="TypeO, the universal donor for CAD" src="docs/brand/typeo-banner-light.svg" width="100%">
  </picture>
</h1>

<p align="center">
  <strong>Open native SOLIDWORKS® files without SOLIDWORKS.</strong><br>
  Inspect them, pull out their data, and convert them to open formats from the command line.
</p>

<p align="center">
  <a href="https://github.com/kilwizac/TypeO/actions/workflows/ci.yml"><img alt="CI status" src="https://github.com/kilwizac/TypeO/actions/workflows/ci.yml/badge.svg?branch=main"></a>
  <a href="#license"><img alt="License: MIT or Apache-2.0" src="https://img.shields.io/badge/license-MIT%20or%20Apache--2.0-DC1430"></a>
  <a href="https://blood-lang.org/"><img alt="Written in Blood" src="https://img.shields.io/badge/written%20in-Blood-0B0B0C"></a>
</p>

<p align="center">
  <a href="#quickstart">Quickstart</a> ·
  <a href="#commands">Commands</a> ·
  <a href="#formats">Formats</a> ·
  <a href="#limitations">Limitations</a> ·
  <a href="#documentation">Docs</a>
</p>

```console
$ typeo convert bracket.SLDPRT --to step -o bracket.step
```

- **No SOLIDWORKS needed.** No installation, no Windows, no COM, no vendor DLLs.
- **Old and new files.** Reads parts, assemblies and drawings from SOLIDWORKS 2000 through 2026.
- **Exact geometry.** STEP export carries the real surfaces and curves, not a mesh approximation.
- **Safe on untrusted files.** The parsers can't touch your filesystem or network, and the compiler enforces it.
- **No silent gaps.** If part of the exact geometry can't be converted, STEP export stops with an error instead of leaving it out.

## Quickstart

There are no prebuilt binaries yet, so you build TypeO from source. You need the [Blood](https://blood-lang.org/) toolchain (v0.0.19 or later) and Clang 16 or later.

```bash
git clone https://github.com/kilwizac/TypeO.git
cd TypeO
blood build typeo.main -o typeo
```

Then point it at a file:

```console
$ ./typeo inspect cable_bracket.SLDPRT
File:           cable_bracket.SLDPRT
Container:      Modern SOLIDWORKS (2015+)
Document Kind:  Part (.SLDPRT)
SOLIDWORKS:     2024 (build 17000)
Active Config:  Default
Configurations: Default
Streams:        42
Thumbnail:      yes (PNG, 65186 bytes)
Materials:      1
  - SOLIDWORKS Materials|Copper (density=8900.0 kg/m^3)
...
Meshes:         10 mesh(es), 462 vertices, 332 triangles
Parasolid XT:   1 blob(s)
  - Contents/Config-0-Partition
Diagnostics:    2 (0 warning(s), 0 error(s))
```

<sub>Real output, shortened. Sample part from [solidworks-cryostat-sample-stage](https://github.com/paulggin/solidworks-cryostat-sample-stage) (MIT).</sub>

## Commands

| I want to… | Run |
|---|---|
| See what's in a file | `typeo inspect part.SLDPRT` |
| Convert to STEP, GLB, STL or OBJ | `typeo convert part.SLDPRT --to step -o part.step` |
| Export a bill of materials | `typeo bom assembly.SLDASM --format csv -o bom.csv` |
| Save the preview thumbnail | `typeo thumb part.SLDPRT -o preview.png` |
| Extract the raw Parasolid data | `typeo extract-xt part.SLDPRT -o part.x_b` |
| List the streams inside a file | `typeo streams part.SLDPRT` |

Add `--json` to `inspect` or `streams` for machine-readable output. Run `typeo <command> --help` for every option.

<details>
<summary><strong>More examples and conversion options</strong></summary>

```bash
# Set the product name in a STEP file
typeo convert part.SLDPRT --to ap242 -o part.step --product-name "Bracket"

# STEP AP214, for tools that don't read AP242
typeo convert part.SLDPRT --to ap214 -o part_ap214.step

# OBJ also writes part.mtl next to it
typeo convert part.SLDPRT --to obj -o part.obj

# Full metadata as JSON
typeo convert part.SLDPRT --to json -o part_meta.json

# Dump every decoded stream to a folder
typeo streams part.SLDPRT --dump ./streams

# Extract every Parasolid blob, not just the first
typeo extract-xt part.SLDPRT --all-dir ./xt_blobs
```

| `convert` option | What it does |
|---|---|
| `--to <format>` | `step`, `ap242`, `ap214`, `glb`, `stl`, `obj`, `x_b` or `json` |
| `-o, --out <path>` | Output file |
| `--product-name <name>` | Product name written to STEP |
| `--scale <factor>` | Overrides the unit scale. By default GLB is in meters; STL and OBJ are in millimeters |
| `--no-yup` | Keeps Z up in GLB instead of converting to glTF's Y up |

</details>

## Formats

**Reads:** `.SLDPRT`, `.SLDASM` and `.SLDDRW`

| Writes | `--to` | Best for |
|---|---|---|
| STEP AP242 | `step` or `ap242` | Opening parts in other CAD tools |
| STEP AP214 | `ap214` | Older CAD tools |
| GLB (glTF 2.0) | `glb` | Web viewers and rendering |
| Binary STL | `stl` | 3D printing |
| OBJ + MTL | `obj` | 3D modeling tools |
| Parasolid | `x_b` | Tools that read Parasolid directly |

STEP and Parasolid come from the exact geometry stored in the file. GLB, STL and OBJ use the display mesh SOLIDWORKS saved with it.

## Limitations

TypeO reads what SOLIDWORKS saved. It doesn't rebuild the model.

- **Feature history** (sketches, mates, constraints) isn't evaluated.
- **Files with no saved geometry** can't be converted. Some parts hold only sketches, or were saved without a solid body or display mesh.
- **Variable-radius and non-circular fillets** (such as conic/rho blends or foreign `PE_SURF` surfaces) can't be written to STEP yet, so the export stops with an error ([#4](https://github.com/kilwizac/TypeO/issues/4)). Constant-radius rolling-ball (`'R'`) and cliff-edge (`'E'`) fillets — including recursive blends and `OFFSET_SURF` supports — are fitted to rational NURBS surfaces and exported to STEP. For unsupported procedural faces, you can still extract the Parasolid data with `--to x_b`.
- **Some unobtained threaded and conical faces** from earlier corpus runs have not yet been directly re-tested ([#5](https://github.com/kilwizac/TypeO/issues/5)); the publicly obtained Issue #5 repro parts now export cleanly and pass Open CASCADE's shape check.
- **GLB, STL and OBJ** use the display mesh saved in the file, which can be out of date. STEP uses the exact geometry.
- **Configurations:** STEP export writes the active one. Others only have geometry if SOLIDWORKS saved it.
- **Assemblies** export to GLB, STL and OBJ, plus the bill of materials. For STEP or Parasolid, convert each part file.
- **Drawings** give you metadata, sheet info and previews, but not DXF or SVG yet.

In an earlier test on 105 public parts, 90 exported to STEP and 86 passed Open CASCADE's shape check (13 had no saved geometry, 2 stopped on rolling-ball fillets, and 4 failed the shape check). Both rolling-ball/cliff-edge fillet parts from [#4](https://github.com/kilwizac/TypeO/issues/4) and both publicly obtained repro parts from [#5](https://github.com/kilwizac/TypeO/issues/5) now export to STEP and pass Open CASCADE's shape check; the remaining four unobtained parts from [#5](https://github.com/kilwizac/TypeO/issues/5) have not yet been directly re-tested.

The [compatibility matrix](docs/COMPATIBILITY.md) has the full picture by version, file type and geometry type.

## Documentation

- [Compatibility](docs/COMPATIBILITY.md): what's supported, partial and planned
- [Architecture](docs/ARCHITECTURE.md): how the packages fit together
- [Format specification](docs/FORMAT_SPEC.md): the file formats, byte by byte
- [Security](SECURITY.md): how to report a vulnerability

## Contributing

Contributions are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) first, because TypeO follows a strict clean-room policy. Before opening a pull request, run:

```bash
blood test
blood check && blood lint
```

## License

Dual-licensed under [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE), at your option. Unless you explicitly state otherwise, any contribution intentionally submitted for inclusion in TypeO by you, as defined in the Apache-2.0 license, shall be dual licensed as above, without any additional terms or conditions.

## Trademarks

TypeO is an independent, clean-room implementation built from open specifications, public documentation and permissively licensed research. It contains no vendor SDKs, proprietary schema files or third-party CAD binaries.

<sub>SOLIDWORKS® is a registered trademark of Dassault Systèmes SolidWorks Corporation. Parasolid® is a registered trademark of Siemens Industry Software Inc. TypeO is not affiliated with, endorsed by, or sponsored by Dassault Systèmes or Siemens.</sub>
