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
$ typeo check gearbox.SLDASM --json
$ typeo convert gearbox.SLDASM --to step -o gearbox.step
```

- **Local, native exchange.** No Windows, COM, vendor DLLs, network service or CAD kernel needed. The library packages have no host capabilities.
- **Parts and assemblies to STEP.** Keep nested products, repeated instances, placements and supported colors. TypeO reads the saved boundary representation (B-Rep), not the preview mesh.
- **Know what was saved.** Inspect configurations, cached mass properties, rebuild flags, materials, sheet views and authored tables. Trace each assembly part to its source and revision before writing.
- **Choose the geometry.** Export a lightweight display scene, regenerate supported solid meshes, or extract the original Parasolid payloads.

TypeO reads classic OLE2 and modern chunk files. Support depends on the records and geometry in each file, not just its release year. See [tested coverage](docs/COMPATIBILITY.md).

## Quickstart

There are no prebuilt binaries yet, so you build TypeO from source. You need the [Blood](https://blood-lang.org/) toolchain (v0.0.22 or later) and Clang 16 or later.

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
Document stamp: 126
Display stamp:  126
Configurations: Default
Modified stamp: 126
Streams:        42
Thumbnail:      yes (PNG, 65186 bytes)
Materials:      1
  - SOLIDWORKS Materials|Copper (active) (density=8900.0 kg/m^3)
...
Meshes:         10 mesh(es), 462 vertices, 332 triangles
Parasolid XT:   1 blob(s)
  - [Default] Contents/Config-0-Partition
Diagnostics:    2 (0 warning(s), 0 error(s))
```

<sub>Real output, shortened. Sample part from [solidworks-cryostat-sample-stage](https://github.com/paulggin/solidworks-cryostat-sample-stage) (MIT).</sub>

## Commands

| I want to… | Run |
|---|---|
| Inspect saved data and diagnostics | `typeo inspect part.SLDPRT --json` |
| Test STEP conversion without writing | `typeo check assembly.SLDASM --json` |
| Export a named saved configuration | `typeo convert part.SLDPRT --configuration Short --to step -o short.step` |
| Export a grouped bill of materials | `typeo bom assembly.SLDASM --format csv -o bom.csv` |
| Get each occurrence and its local and world placement | `typeo bom assembly.SLDASM --format tree -o tree.json` |
| Export a table as authored, not a computed BOM | `typeo table assembly.SLDASM --index 0 -o table.csv` |
| Save a document preview | `typeo thumb part.SLDPRT -o preview.png` |
| Select a drawing sheet by its exact name | `typeo thumb drawing.SLDDRW --sheet "Sheet1" -o sheet.png` |
| Extract an embedded model-based view | `typeo thumb part.SLDPRT --model-view 0 -o view.png` |
| Extract every saved full Parasolid transmit | `typeo extract-xt part.SLDPRT --all-dir ./xt` |
| Copy current bodies from an eligible imported part | `typeo extract-xt part.SLDPRT --bodies-dir ./bodies` |
| List internal streams | `typeo streams part.SLDPRT --json` |

Use `inspect --json` to find names and zero-based image/table indices. `bom` also takes `--configuration`; its default format is grouped JSON. Tree matrices are row-major with translations in meters. CSV preserves literal source text: import untrusted values as text, not spreadsheet formulas.

### Moving an assembly

`check` runs the STEP encoder in memory. Its JSON includes `ready`, `step_bytes`, instance and body counts, a `parts` array with resolved sources and stamps, and `diagnostics.entries`. A blocked check exits nonzero. A ready result means **TypeO could encode the saved state**; it is not a downstream kernel check or a rebuild.

```bash
typeo check assembly.SLDASM --no-local --search-dir ./parts \
  --map-part "Old Pin.SLDPRT=./renamed/Pin.SLDPRT" --match-revisions --json
typeo convert assembly.SLDASM --no-local --search-dir ./parts \
  --map-part "Old Pin.SLDPRT=./renamed/Pin.SLDPRT" --match-revisions --to step -o out.step
```

Use the same selection and reference options on both commands. By default TypeO searches beside the assembly. It compares saved path suffixes, longest first, under the allowed roots, not arbitrary absolute paths from the file. Use `--no-local` to disable the implicit root. Tied matches, unsupported edits, unresolvable visible **or hidden** parts and missing required placements block STEP. Suppressed components are skipped. `--match-revisions` requires known matching part stamps. [Reference policy and limits](SECURITY.md)

If two saved paths resolve to one file, restore their subdirectories. For `assembly.ambiguous_virtual_owner`, give the owning assemblies distinct names and resave the references. `--map-part` substitutes **every** reference with that filename; don't use it to distinguish two different parts.

STEP includes sheets by default. `--prefer-solids` **omits sheet bodies in mixed parts** while retaining sheet-only parts and all solid shells, including voids. `check --json` shows the decoded counts and a separate `omitted_sheets` count. Add `--require-solids` to fail if any non-solid geometry would still be exported. Use `--require-solids` alone if no omissions are acceptable.

On import, SOLIDWORKS can sew separate sheets into solids or drop faces. `check --json` reports `sheet_boundary_edges` including repeated occurrences and `parts[].sheet_edges` for retained sheets. A free edge can be intentional. Zero free edges does not prove a solid. `parasolid.crossing_sheet_trim` means two decoded trims cross and the face may not mesh. TypeO does not silently reshape it. For surface-heavy models, [compare the imported bodies and faces with the original](docs/VALIDATION.md#independent-solidworks-readback) before using the result.

For imported parts with an empty native partition and a complete saved body directory, `extract-xt --bodies-dir DIR` bypasses STEP. It copies **one unmodified binary Parasolid transmit per current body** and writes `bodies.json` last. Use a new or empty directory and check the manifest before using any files. This does not combine the bodies, rebuild features or guarantee that another application can open them. `--all-dir` also includes history. `--to x_b` and `extract-xt -o` copy only the first record, which can be an internal modelling partition rather than a standalone part.

Reference envelopes are not purchased parts. The grouped BOM skips them and their children. `bom --format tree` keeps the full hierarchy and marks `envelope` on the reference itself. STEP keeps the geometry, **not** the envelope status. If `assembly.envelope_geometry` appears, do not use the imported assembly for quantities or mass properties without checking those references.

`sw.saved_revision_disagreement` means the active part's display and document stamps differ. TypeO uses saved bodies, not a rebuild. Even if `--match-revisions` passes, reopen a copy in SOLIDWORKS and check critical dimensions before relying on that geometry.

`sw.bend_equation_pending` means a supported return-bend equation disagrees with the saved tube. The default export keeps the saved length. To review the proposed change and then opt in:

```sh
typeo check tube.SLDPRT --resolve-bends --json
typeo convert tube.SLDPRT --resolve-bends --to step -o tube-adjusted.step
```

This only adjusts a [verified hollow U-bend](docs/FORMAT_SPEC.md#37-equation-driven-return-bends) with two fixed ports. It is not a general equation solver. Verify the ports and the new length in the receiving CAD tool. On assemblies the option also requires matching part revisions. It never updates the source, extracted Parasolid, saved previews or mesh exports.

For a tolerance-sensitive job, compare `max_source_tolerance_mm` with `step_uncertainty_mm`. The first is the largest decoded edge or vertex tolerance before scaling. The second is the value actually written to the STEP context, **not** a bound on conversion error. On `check` and STEP `convert`, `--max-source-tolerance 0.005` rejects sources above 0.005 mm rather than tightening or healing them.

<details>
<summary><strong>More examples and conversion options</strong></summary>

```bash
# Set the product name in a STEP file
typeo convert part.SLDPRT --to ap242 -o part.step --product-name "Bracket"

# STEP AP214, for tools that don't read AP242
typeo convert part.SLDPRT --to ap214 -o part_ap214.step

# GLB uses the saved display when present. Do not read local parts implicitly.
typeo convert assembly.SLDASM --to glb -o saved.glb

# Explicitly fill missing visible components from verified local parts
typeo convert assembly.SLDASM --fill-missing --to glb -o filled.glb

# Bypass the display cache; requested chord deflection is in millimeters
typeo convert part.SLDPRT --tessellate 0.02 --to stl -o part.stl
typeo convert part.SLDPRT --to 3mf-model -o part.3mf

# OBJ writes part.mtl next to it
typeo convert part.SLDPRT --to obj -o part.obj

# Full metadata as JSON
typeo convert part.SLDPRT --to json -o part_meta.json

# Raw directory outputs need a new or empty folder
typeo streams part.SLDPRT --dump ./streams
typeo extract-xt part.SLDPRT --configuration Short --all-dir ./short_xt
```

| `convert` option | What it does |
|---|---|
| `-o, --out <path>` | Output file |
| `--product-name <name>` | Product name written to STEP |
| `--scale <factor>` | STEP: multiplier on millimeter geometry and placements (default 1). Mesh: replaces the meters-to-output factor (GLB 1; STL/OBJ/3MF 1000) |
| `--no-yup` | Keeps Z up in GLB instead of converting to glTF's Y up |
| `--strict-mesh` | Rejects warnings about display data, placement and freshness; disables automatic part preview replacement |
| `--tessellate <mm>` | Regenerates supported part solids; allows exact `--configuration` selection on mesh targets |
| `--fill-missing` | Opts into disk resolution for missing visible assembly meshes, not arbitrary configuration changes |

</details>

## Formats

**Reads:** `.SLDPRT`, `.SLDASM` and `.SLDDRW`

| Writes | `--to` | Best for |
|---|---|---|
| STEP AP242 | `step` or `ap242` | Opening parts and assemblies in other CAD tools |
| STEP AP214 | `ap214` | Older CAD tools |
| GLB (glTF 2.0) | `glb` | Web viewers and rendering |
| Binary STL | `stl` | Flattened, unitless triangles. Rejects facets that collapse at binary32 precision after placement; try GLB or reference 3MF instead. |
| OBJ + MTL | `obj` | 3D modeling tools |
| 3MF reference surfaces | `3mf` | Placed meshes for visualization or reference, **not** model solids |
| 3MF model | `3mf-model` | Regenerated part solids with closed, oriented mesh checks |
| Binary Parasolid | `x_b` | First selected binary transmit; use `extract-xt --all-dir` for all payloads |
| Inspection JSON | `json` | Metadata and diagnostics, not a geometry file |

GLB, STL, OBJ and reference 3MF normally use the saved display. If a part has no usable cache, TypeO can try its saved solids at 0.02 mm. When a part's display revision differs from the document revision, TypeO warns and tries to regenerate from a verified active configuration. If it cannot, it warns that it kept the suspect preview. Assembly revision warnings do not trigger automatic replacement. Use `--strict-mesh` to reject these caches instead.

`3mf-model` always regenerates (default 0.02 mm). It rejects unsupported faces, unresolved trims and disconnected skins rather than substituting display geometry. Check clearances, intersections and printability in your target tool.

## Limitations

- TypeO reads **saved state**. Apart from the narrow `--resolve-bends` STEP option, it does not evaluate feature equations. It does not solve mates, rebuild the model, recalculate mass, translate semantic PMI, or produce vector drawings. A configuration name alone does not imply cached geometry.
- STEP preserves supported analytic and spline surfaces. Some procedural curves and constant-radius blends are fitted. Unsupported variable-radius, conic and foreign surfaces can stop export ([issue 4](https://github.com/kilwizac/TypeO/issues/4)). A reported gap in `spitzer_basiert.SLDPRT` remains unverified here ([issue 5](https://github.com/kilwizac/TypeO/issues/5)).
- Saved previews can be incomplete or stale even when a viewer opens them. A matching stamp is evidence, not proof of identity. Inspect warnings, check the [compatibility matrix](docs/COMPATIBILITY.md), and validate critical transfers in the receiving CAD tool.

## Documentation

- [Compatibility](docs/COMPATIBILITY.md): what's supported, partial and planned
- [Validation](docs/VALIDATION.md): how to reproduce the exchange checks on your own files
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
