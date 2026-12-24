# TypeO Compatibility & Support Matrix

This document provides an honest, up-to-date account of what TypeO currently supports, what operates in best-effort / diagnostic mode, and what is intentionally out of scope for a pure-Blood, kernel-free CAD exchange tool.

**Legend**:
- **Supported** — Implemented, unit-tested, and verified end-to-end.
- **Partial** — Core structure works; specific edge cases emit structured `DiagnosticLog` warnings.
- **Planned** — Designed in [`docs/FORMAT_SPEC.md`](docs/FORMAT_SPEC.md), not yet fully implemented.
- **Out of Scope** — Requires a proprietary feature-history solver or commercial kernel.

---

## 1. SOLIDWORKS File Container Eras

| Era / Format | SOLIDWORKS Versions | Internal Build | Status | Notes |
|---|---|---|---|---|
| **Classic MS-CFB v3 (512B sectors)** | SW 2000 – SW 2014 | `1500` – `7000` | **Supported** | Full DIFAT/FAT/MiniFAT/MiniStream, 32-bit size masking, RB-tree traversal + cycle guards, `[MS-OLEPS]` property sets. |
| **Classic MS-CFB v4 (4096B sectors)** | SW 2008 – SW 2014+ | `3800+` | **Supported** | Full 4096B sector & 64-bit stream size support. |
| **Hybrid OLE2 + Modern Chunks** | Transition / mixed files | `8000+` | **Supported** | Automatically detects embedded `14 00 06 00 08 00` chunk streams inside OLE2 wrappers and promotes to `HybridOle2Modern`. |
| **Modern Chunk Container** | **SW 2015 – SW 2026+** | `8000` – `19000+` | **Supported** | Auto-detects 6-byte chunk marker within first 64B, decodes per-file ROL stream names (`buf[7] & 7`), selectively skips unneeded streams with zero-inflate fast paths, inflates raw DEFLATE with 1 GiB cumulative archive cap, verifies IEEE CRC-32 + exact length, and flags duplicate streams. |
| **ZIP / OPC Container** | 3DExperience / OPC variants | — | **Partial** | Stored & raw-DEFLATE ZIP entry extraction implemented in `typeo_container`; full 3DExperience schema mapping is evolving. |

---

## 2. Document Types & Extracted Data

| Capability | `.SLDPRT` (Part) | `.SLDASM` (Assembly) | `.SLDDRW` (Drawing) | Notes |
|---|---|---|---|---|
| Container & stream listing / dump | **Supported** | **Supported** | **Supported** | Path-sanitized dump prevents `..` traversal. |
| Version & build code detection | **Supported** | **Supported** | **Supported** | Reads `_MO_VERSION_<N>`, `Header2`, `ISolidWorksInformation`, and `[MS-OLEPS]`. |
| Summary & custom properties | **Supported** | **Supported** | **Supported** | Merges modern `docProps/{core,custom,Config-N-Properties,Cutlist-Properties}.xml` + classic `[MS-OLEPS]`. |
| Preview thumbnail (`PreviewPNG` / `Preview`) | **Supported** | **Supported** | **Supported** | Scans for PNG magic (`89 50 4E 47 0D 0A 1A 0A`) to skip leading wrapper bytes; supports `Images/Sheet_<idx>` on drawings. |
| Configurations & `MATERIALTREE` | **Supported** | **Supported** | **Partial** | Discovers `Config-<N>`, reads names and the active configuration from `CMgrHdr2`, `KeyWords` `SourceIndex`, material density/colors. Inactive configs only contain geometry if saved cached by SOLIDWORKS. |
| Assembly tree, transforms & BOM | N/A | **Supported** | **Partial** | Parses `swXmlContents/COMPINSTANCETREE` (incl. abbreviated suppressed entries & 16-double `swTransform`), `ExternalReferences`, and Windows→POSIX path resolution. |
| Cached display meshes | **Supported** | **Supported** | **Partial** | Parses both class-marked `uoTempFaceTessData_c` (`Contents/DisplayLists*`) and headerless SW 2023–2024+ `FaceTessellations/*` streams, plus classic `DisplayLists__ZLB` zlib fallback. |
| Embedded Parasolid XT extraction | **Supported** | **Partial** | N/A | Extracts GUID-wrapped multi-chunk zlib blobs from `Config-N-Partition` with automatic `FeatureBodies/LocalBodies` fallback (imported parts). STEP export uses the active configuration only, and leaves out an imported body when an edited version of it is also saved. Assemblies reference external part files for child B-Rep solids. |
| 2D drawing sheet vectors → DXF / SVG | N/A | N/A | **Planned** | Sheet names, views, model refs, and sheet preview thumbnails are extracted today; 2D Detailing Mode vector export is planned for Phase 4. |
| Parametric feature history rebuild | **Out of Scope** | **Out of Scope** | **Out of Scope** | TypeO extracts saved cached B-Rep/mesh states; it does not evaluate sketches, constraints, or mates. |

---

## 3. Parasolid XT & B-Rep Entity Coverage (`typeo_parasolid`)

TypeO decodes **BIG-ENDIAN Parasolid Neutral Binary (`PS\0\0`)** streams using a clean-room `SCH_13006` baseline plus embedded schema delta edit scripts (`0xFF`, `C`/`D`/`I`/`A`/`Z`) and full inline definitions for post-V13 node types.

| Category | Entities | Status | Notes |
|---|---|---|---|
| **Topology** | `BODY` (12), `REGION` (19), `SHELL` (13), `FACE` (14), `LOOP` (15), `EDGE` (16), `HALFEDGE`/`FIN` (17), `VERTEX` (18) | **Supported** | Solid bodies (incl. voids via `BREP_WITH_VOIDS`), sheet bodies, multi-loop planar faces (outer loop selected by max 2D projected AABB area), face/surface & fin/edge orientation sense rules, meters → mm scaling. |
| **Analytic Surfaces** | `PLANE` (50), `CYLINDER` (51), `CONE` (52), `SPHERE` (53), `TORUS` (54) | **Supported** | Exact ISO 10303-42 parameterization; orthonormal `AXIS2_PLACEMENT_3D`. |
| **Analytic Curves & Points** | `POINT` (29), `LINE` (30), `CIRCLE` (31), `ELLIPSE` (32), `TRIMMED_CURVE` (133), `TRANSFORM` (100) | **Supported** | Shared `TRIMMED_CURVE` sense preserved accurately. |
| **NURBS (Rational & Non-Rational)** | `B_SURFACE` (124/126), `B_CURVE` (134/136), `BSPLINE_VERTICES` (45), `KNOT_MULT` (127), `KNOT_SET` (128) | **Supported** | Divides homogeneous 4D rational control points `[xw, yw, zw, w]` by `w` before STEP emission and clamps periodic/unclamped Parasolid B-splines via exact Boehm knot insertion so end multiplicities equal `degree + 1` and periodic seams close (`poles[0] == poles[-1]`). |
| **Tolerant Edges & P-Curves** | `SP_CURVE` (137) | **Partial** | Evaluates 2D UV `SP_CURVE` on analytic, NURBS, swept, revolved, and offset host surfaces when `edge.curve == 0` (chord-length-parameterized `B_SPLINE_CURVE`, aimed at 0.0005 mm, with tolerance-consistent endpoint snapping to edge vertices and full `TRIMMED_CURVE`/`SP_CURVE`/`B_CURVE` sense handling), preserves `CoEdge.pcurve`, and propagates edge tolerances into STEP uncertainty. STEP export stops with an error if the host surface cannot be evaluated. |
| **Swept & Revolved Surfaces** | `SWEPT_SURF` (67), `SPUN_SURF` (68) | **Supported** | Exported exactly as STEP `SURFACE_OF_LINEAR_EXTRUSION` and `SURFACE_OF_REVOLUTION`. |
| **Offset Surfaces** | `OFFSET_SURF` (60) | **Supported** | Exported as exact STEP `OFFSET_SURFACE` (with distance sign negation on `'-'` basis sense; zero offsets simplify directly to their basis surface). Tolerant-edge `SP_CURVE` evaluation also supports offset host surfaces. |
| **Rolling-Ball & Cliff-Edge Blends** | `BLENDED_EDGE` (56, `'R'` & `'E'`), `BLEND_BOUND` (59) | **Supported** *(constant-radius)* | Constant-radius rolling-ball (`'R'`) and cliff-edge (`'E'`) fillets (`\|range[0]\| == \|range[1]\| > 0`, `thumb_weight == [1, 1]`) — including recursive blend-on-blend supports, zero-radius `'E'` cliff helpers, and `OFFSET_SURF` / `SWEPT_SURF` supports — are fitted via exact canal-surface projection to rational `(u_deg<=3, v_deg=2)` `B_SPLINE_SURFACE`s with outward natural normals. `BLEND_BOUND` contact curves refine directly onto the mating support surface without grazing-angle singularity. Unsupported variants (variable-radius `'V'`, unequal ranges, non-unit conic `thumb_weight`, or degenerate blends) remain `ProceduralApprox` (`fallback: .None`) so STEP export stops cleanly with an error instead of dropping faces. |
| **Intersections & Foreign Procedural Entities** | `INTERSECTION` (38) + `CHART` (40) + `LIMIT` (41), `PE_SURF` (120), `PE_CURVE` (130) | **Partial (Diagnostic)** | Decoded safely without crashing; `INTERSECTION` curves are trimmed per edge to `[start_vertex, end_vertex]` (incorporating only `LIMIT.hvec[0]` to avoid tangency-tip U-turns, honoring `sense` and closed/looping charts), refined onto `surface[0] ∩ surface[1]` (or `BLEND_BOUND` contact surfaces) via damped Newton projection + adaptive subdivision, and emitted as chord-length-parameterized B-splines with a `PARASOLID_PROCEDURAL_ENTITY` warning. Foreign `PE_SURF`/`PE_CURVE` entities stop STEP export cleanly with an error. |
| **Attributes / Colors** | `SDL/TYSA_COLOUR` (`_2`), `SDL/TYSA_TRANSPARENCY` / `SDL/TYSA_TRANSLUCENCY_2` | **Supported** | Propagated (both v1 and SW 2024 `_2` attribute names) to face/body colors in `BRepModel` and STEP `STYLED_ITEM`. |
| **Standalone ASCII `.x_t` / Native-Machine Binary** | `**...` ASCII XT, non-zero `PS` flavour | **Partial** | Header detected cleanly; non-neutral native-machine binary is rejected with an explicit diagnostic. |
| **Delta Rollback Streams** | `(deltas)` transmits | **Partial** | Detected and classified separately from `partition`/`part` transmits; delta playback is not applied. |

---

## 4. Export Targets (`typeo_export`)

| Target Format | CLI `--to` | Input IR | Status | Details & Caveats |
|---|---|---|---|---|
| **ISO 10303-21 STEP AP242** | `step`, `ap242` | `BRepModel` | **Supported** | Deterministic `#1..#N`, mm units, exact analytics & clamped rational/non-rational NURBS (alphabetical complex entities), `MANIFOLD_SOLID_BREP` / `BREP_WITH_VOIDS` / `SHELL_BASED_SURFACE_MODEL`, RGB `STYLED_ITEM` colors, `NEXT_ASSEMBLY_USAGE_OCCURRENCE` assembly placement. Periodic seamless surfaces without explicit seam edges may require healing in strict downstream kernels. Both publicly obtained Issue #5 repro parts (`c-5212044-01-o-3d.SLDPRT` and `5GTH9XX.SLDPRT`) now pass Open CASCADE `BRepCheck_Analyzer`; the four unobtained parts cited in [#5](https://github.com/kilwizac/TypeO/issues/5) have not yet been directly re-tested. |
| **ISO 10303-21 STEP AP214** | `ap214` | `BRepModel` | **Supported** | `AUTOMOTIVE_DESIGN` schema with the same B-Rep, color, and assembly entity support. |
| **glTF 2.0 Binary (`.glb`)** | `glb` | `SceneIR` | **Supported** | Spec-compliant 12B header, 4-byte-aligned JSON (`0x20` padded) + BIN (`0x00` padded), required `POSITION` min/max, unit `NORMAL`s, `pbrMetallicRoughness` materials, same-material `FaceSpan` coalescing and node-exclusive multi-mesh batching while preserving shared mesh instancing, column-major matrix transpose, optional `--no-yup`. |
| **Binary STL (`.stl`)** | `stl` | `SceneIR` | **Supported** | 80B header never starting with `"solid "`, flattened world transforms, negative-determinant reflection winding correction, computed unit facet normals, mm default scale. |
| **Wavefront OBJ + MTL** | `obj` | `SceneIR` | **Supported** | Automatically writes companion `.mtl`, globally cumulative 1-based vertex/normal indices across objects, sanitized tokens, reflection winding correction. |
| **Raw Parasolid Binary (`.x_b`)** | `x_b` | Extracted blob | **Supported** | Direct passthrough of inflated Parasolid transmit stream (`Config-N-Partition` or `LocalBodies`). |
| **BOM JSON & RFC 4180 CSV** | `bom` subcommand | `BomReport` | **Supported** | Pretty JSON and strict RFC 4180 CRLF CSV with proper quote escaping. |
| **IGES / DXF / SVG** | — | — | **Planned** | Deferred to post-v0.1 milestones. |

---

## 5. Known Practical Limitations

1. **Uncached Inactive Configurations**: SOLIDWORKS only guarantees saved Parasolid partitions and display tessellations for the last-saved active configuration unless the author explicitly rebuilt all configurations or enabled Display Data Marks.
2. **External Assembly Resolution**: `.SLDASM` files reference child `.SLDPRT`/`.SLDASM` files by Windows path rather than inlining full child B-Rep solids. Full assembly B-Rep export requires child part files to be reachable relative to the assembly or via search directories; single-file `.SLDASM` inspection still extracts the complete BOM, transforms, properties, and any cached `FaceTessellations`.
3. **Virtual / In-Context Components & Pack-and-Go Renames**: Virtual components embedded inside assemblies and deeply procedural surface-surface intersections/variable-radius blends remain active areas of ongoing improvement.
4. **No B-Rep Kernel Healing**: Because TypeO is 100% pure Blood with zero C++ dependencies, it exports exact topology/geometry directly rather than running heavy geometric healing or B-Rep re-tessellation. If any surface in a part cannot be converted, STEP export stops with an error and writes no file.
5. **Files Without Saved Geometry**: Some parts hold neither a Parasolid body nor a display mesh, for example sketch-only parts. There is nothing to convert until they are rebuilt and saved in SOLIDWORKS.
6. **Outdated Display Meshes**: GLB, STL and OBJ use the display mesh as SOLIDWORKS saved it. It can differ from the exact geometry in the same file, and TypeO does not check for this. STEP is not affected.

---

## 6. Real-File Test Results

Baseline STEP export was originally run on 105 public SOLIDWORKS parts and validated in Open CASCADE 7.8.1 (the parts are not stored in this repository):

| Baseline Result | Parts | Current Status |
|---|---:|---|
| Exported and passed Open CASCADE's shape check | 86 | Passing (zero regressions across 12/12 local permissive regression parts) |
| Stopped with an error: rolling-ball & cliff-edge fillets ([#4](https://github.com/kilwizac/TypeO/issues/4)) | 2 | **Fixed** — both parts (`double_rotation_link.SLDPRT` 82/82 faces and `i101-Set_to_MX_link.SLDPRT` 142/142 faces) now export to STEP and pass Open CASCADE 7.9.3 `BRepCheck_Analyzer` as valid closed solids |
| Exported, but failed the shape check ([#5](https://github.com/kilwizac/TypeO/issues/5)) | 4 | **Partially verified** — both publicly obtained repro parts (`c-5212044-01-o-3d.SLDPRT` 288/288 faces and `5GTH9XX.SLDPRT` 501/501 faces) now pass Open CASCADE 7.9.3 `BRepCheck_Analyzer`; the four unobtained parts cited in [#5](https://github.com/kilwizac/TypeO/issues/5) have not yet been directly re-tested |
| Stopped with an error: no geometry saved in the file | 13 | Expected (sketch-only or unsaved cached bodies) |

Of the 90 originally exported parts, 62 also had a display mesh to compare with; volume, surface area, and overall size agreed for 54 of them (within 2%, 2%, and 0.1 mm).
