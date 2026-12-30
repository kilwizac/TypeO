# TypeO compatibility

TypeO exchanges saved data. A file with a recognized header may have no saved model, an outdated configuration, missing components or unsupported surface definitions. The [validation protocol](VALIDATION.md) explains the numbers below. They describe specific public files, not a guarantee for every model from a given release.

## Containers and documents

| Reader | Scope | Boundaries |
|---|---|---|
| Classic MS-CFB v3/v4 | 512/4,096-byte sectors, DIFAT/FAT/MiniFAT/MiniStream, property sets and GUID-framed `__ZLB` | Legacy display layouts vary; a separate `__Zip` wrapper is not established by this evidence. |
| Modern chunks | Per-file rotated UTF-8 names, selective raw DEFLATE, CRC and size checks | A warning on a stream unrelated to the requested geometry is not proof of geometry loss. |
| Hybrid and ZIP/OPC | Embedded modern streams; single-disk, 32-bit stored/deflated ZIP entries, including data descriptors with a central directory | Rejects conflicting records, ambiguous normalized paths, encrypted and split archives. No ZIP64 or general 3DEXPERIENCE document support. |

External part samples reported SOLIDWORKS years **2012, 2014, 2015, 2016, 2018, 2020, 2023, 2024 and 2025**. In particular, recognizing a 2026 build number does not establish support for every 2026 record. The corpus contains 924 parts marked 2018, so these are **not** independent trials across all releases.

| Command or field | What it means |
|---|---|
| `inspect` / `convert --to json` | Summary and custom properties, materials, streams and counts, cached configuration details, sheet metadata, tables, model images and diagnostics where present. Not a full model dump. |
| `configuration_details` | Slot, exact name, active flag, saved XT count, optional last-modified stamp, rebuild flag and saved mass properties in SI units. Missing is distinct from zero. |
| `meta.model_stamp`, `meta.display_stamp` | Optional document and display revision markers. These are distinct from the per-configuration and assembly component stamps. |
| `thumb` | Saved active-configuration or document preview, exact named drawing sheet, or zero-based model image. A different configuration's preview is not a fallback. Validated sheet and model PNGs are copied, not rerendered. No vector extraction or semantic annotation translation. |
| `bom` | Grouped JSON or CSV by saved identity and configuration, or an ungrouped JSON `tree` with component IDs, flags and placements. Assemblies require a readable saved root, even for grouped output. The grouped inventory skips envelope branches and respects each occurrence's own exclusion flag; it does not evaluate BOM templates, child display settings or the drawing's authored BOM. |
| `table` | Literal CSV from an authored rectangular table. Irregular cells and runs stay in inspection JSON. |
| `streams --dump`, `extract-xt --all-dir` | Decoded streams or full transmit payloads. New or empty output directory required. Use a separate path outside it for `extract-xt -o`. Generated transmit names keep their index and extension, shortening long configuration labels at a UTF-8 boundary. No delta replay. |
| `extract-xt --bodies-dir` | Current binary body transmits for a directly saved imported part configuration, with `bodies.json` as a completion manifest. Requires an explicit no-update flag, a verified empty partition and a named `LocalBodies` directory. No native or hybrid part, assembly, unframed fallback, linked replacement, history, delta replay or geometry rewrite. Use separately from `-o` and `--all-dir`. |

## Assembly and configuration policy

- **Selection:** STEP, raw part extraction, regenerated part meshes and assembly BOMs accept explicit saved configuration names. A missing, ambiguous or uncached explicit selection is not silently replaced by the active one. When the assembly tree, header and information property do not select a configuration, a unique matching `Features` declaration can select the active bodies, display and preview.
- **Parts:** use saved `LocalBodies` state to exclude inactive imports from the model. Hidden, overlapping and coincident current bodies stay. Raw extraction includes history. Reject damaged recognized directories; only unframed imports fall back to a vertex-overlap heuristic. A special path recognizes a uniquely bound, saved linked import in a verified empty partition.
- **Assemblies:** use the saved tree and parent-relative placements. Hidden and BOM-excluded components still belong to STEP; suppressed ones do not. Display scenes exclude hidden and suppressed branches. Flexible assemblies are saved poses only. Repeated components share product definitions unless configuration or occurrence-specific edits differ.
- **Envelopes:** `bom --format tree` marks the reference itself, not every descendant. The grouped BOM skips the entire branch even when `exclude_from_bom` is false. STEP retains the geometry but cannot convey TypeO's envelope flag. `assembly.envelope_geometry` warns about the resulting mass and quantity risk. Neither `--require-solids` nor `--match-revisions` excludes envelopes.
- **Resolution:** read allowed local files, explicit mappings, package-level embedded imports and supported virtual components. A nested virtual owner must uniquely name the root or immediate parent on that occurrence's path. Same-named siblings can have distinct payloads, but two different saved paths cannot both claim a single embedded stream. A root and ancestor with the same owner name block automatic resolution. Unresolved paths, ambiguous matches, unsupported placements and unverified body replacements block STEP.
- **Freshness:** a saved part needing a rebuild or a differing stamp can produce a warning on ordinary STEP. `--match-revisions` requires known equal stamps on referenced part configurations. A rebuild flag for the selected assembly in either the component tree or `Features` blocks STEP and `--fill-missing`. Matching stamps are not proof of identity or rebuild equivalence. `sw.saved_revision_disagreement` flags differing document and display stamps when decoding the active part's saved bodies. The discrepancy is a reason to check dimensions, not evidence that either representation is correct.
- **Equation-driven return bends:** `check` and STEP `convert` report a verified single-configuration hollow U-bend in the part's `bend` field. `sw.bend_equation_pending` leaves the saved geometry intact. `--resolve-bends` requires at least one verified match, rejects a recognized but unverified candidate even in an assembly, and implies matching revisions for assembly references. A verified but already current bend is a no-op. `step.bend_adjusted` records an actual change. Unknown equation families remain saved geometry; absence of a warning does not certify a rebuild.
- **Sheets:** default STEP keeps surface bodies. `--prefer-solids` removes sheet bodies only from mixed parts and reports their count separately; this changes the deliverable. `--require-solids` rejects any remaining non-solid bodies. Neither option reconstructs solids from open surfaces. Receiving applications can sew surfaces into solids, lose faces or introduce faults, even on their own STEP exports.
- **Sheet checks:** `parts[].sheet_edges` counts one-use (`boundary`), opposite double-use (`paired`) and other (`conflicting`) edges separately per retained shell. `shells_with_boundary` counts shells with free edges. `shortest_chord_mm` measures the shortest nonzero distance between distinct edge endpoints before user scaling, **not** arc length or minimum wall thickness. `sheet_boundary_edges` includes instance multiplicity. `step.sheet_boundaries` and `step.sheet_incidence` are warnings, not healing. The source warning `parasolid.crossing_sheet_trim` can remain even when the affected sheet is omitted; it detects only a subset of planar two-edge crossings.
- **Tolerance:** `--max-source-tolerance MM` rejects a selected source whose decoded edge or vertex tolerance exceeds a positive threshold in millimeters, including vertex-only pole markers and topology from sheets before optional omission. `step.loose_topology` warns when a scaled peak exceeds the emitted STEP context uncertainty. Neither measurement guarantees downstream precision.
- **Singular surfaces:** supported spindle-torus caps and periodic rolling-ball tangencies use saved pole and limit evidence. Ambiguous markers can prevent export. Unmarked carriers can extend beyond their trimmed domain. Verify critical surface trims in the receiving kernel.
- **Preflight:** `check --json` exercises selection, decoding and default AP242 encoding in memory. It checks neither destination access nor downstream topology, meshing, application-specific tolerances or authoring fidelity.

## Parasolid XT and B-Rep coverage

Supported below means the implementation handles the described forms, not every possible trim or combination. Partial means explicit restrictions apply.

TypeO decodes **BIG-ENDIAN Parasolid Neutral Binary (`PS\0\0`)** streams using a clean-room `SCH_13006` baseline plus embedded schema delta edit scripts (`0xFF`, `C`/`D`/`I`/`A`/`Z`) and full inline definitions for post-V13 node types.

| Category | Entities | Status | Notes |
|---|---|---|---|
| **Topology** | `BODY` (12), `REGION` (19), `SHELL` (13), `FACE` (14), `LOOP` (15), `EDGE` (16), `HALFEDGE`/`FIN` (17), `VERTEX` (18) | **Supported** | Solid bodies (incl. voids via `BREP_WITH_VOIDS`), sheet bodies, face/surface and fin/edge sense, meters → mm. Planar outer loops use projected box area, including directed conic extrema and bounded spline trims. Unverified spline intervals retain conservative bounds. |
| **Analytic Surfaces** | `PLANE` (50), `CYLINDER` (51), `CONE` (52), `SPHERE` (53), `TORUS` (54) | **Supported** | Exact ISO 10303-42 parameterization; orthonormal `AXIS2_PLACEMENT_3D`. |
| **Analytic Curves & Points** | `POINT` (29), `LINE` (30), `CIRCLE` (31), `ELLIPSE` (32), `TRIMMED_CURVE` (133), `TRANSFORM` (100) | **Supported** | Shared `TRIMMED_CURVE` sense preserved accurately. |
| **NURBS (Rational & Non-Rational)** | `B_SURFACE` (124/126), `B_CURVE` (134/136), `BSPLINE_VERTICES` (45), `KNOT_MULT` (127), `KNOT_SET` (128) | **Supported** | Divides homogeneous 4D rational control points `[xw, yw, zw, w]` by `w` before STEP emission and clamps periodic/unclamped Parasolid B-splines via exact Boehm knot insertion so end multiplicities equal `degree + 1` and periodic seams close (`poles[0] == poles[-1]`). |
| **Tolerant Edges & P-Curves** | `SP_CURVE` (137) | **Partial** | Evaluates 2D UV `SP_CURVE` on analytic, NURBS, swept, revolved, and offset host surfaces when `edge.curve == 0` (chord-length-parameterized `B_SPLINE_CURVE`, aimed at 0.0005 mm, with tolerance-consistent endpoint snapping to edge vertices and full `TRIMMED_CURVE`/`SP_CURVE`/`B_CURVE` sense handling), preserves `CoEdge.pcurve`, and propagates edge tolerances into STEP uncertainty, up to 0.005 mm. STEP export stops with an error if the host surface cannot be evaluated. |
| **Swept & Revolved Surfaces** | `SWEPT_SURF` (67), `SPUN_SURF` (68) | **Supported** | Exported exactly as STEP `SURFACE_OF_LINEAR_EXTRUSION` and `SURFACE_OF_REVOLUTION`. A circle spun around an axis through its center is exported as `SPHERICAL_SURFACE`. |
| **Offset Surfaces** | `OFFSET_SURF` (60) | **Supported** | Exported as exact STEP `OFFSET_SURFACE` (with distance sign negation on `'-'` basis sense; zero offsets simplify directly to their basis surface). Tolerant-edge `SP_CURVE` evaluation also supports offset host surfaces. |
| **Rolling-Ball & Cliff-Edge Blends** | `BLENDED_EDGE` (56, `'R'` & `'E'`), `BLEND_BOUND` (59) | **Partial** *(constant-radius)* | Constant-radius rolling-ball (`'R'`) and cliff-edge (`'E'`) fillets (`\|range[0]\| == \|range[1]\| > 0`, `thumb_weight == [1, 1]`) — including recursive blend-on-blend supports, zero-radius `'E'` cliff helpers, and `OFFSET_SURF` / `SWEPT_SURF` supports — are fitted using canal-surface projection to rational `(u_deg<=3, v_deg=2)` `B_SPLINE_SURFACE`s with outward natural normals. `BLEND_BOUND` contact curves refine directly onto the mating support surface without grazing-angle singularity. Unsupported variants (variable-radius `'V'`, unequal ranges, non-unit conic `thumb_weight`, or degenerate blends) remain `ProceduralApprox` (`fallback: .None`) so STEP export stops cleanly with an error instead of dropping faces. |
| **Intersections & Foreign Procedural Entities** | `INTERSECTION` (38) + `CHART` (40) + `LIMIT` (41), `PE_SURF` (120), `PE_CURVE` (130) | **Partial (Diagnostic)** | Decoded safely without crashing; `INTERSECTION` curves are trimmed per edge to `[start_vertex, end_vertex]` (incorporating only `LIMIT.hvec[0]` to avoid tangency-tip U-turns, honoring `sense` and closed/looping charts), refined onto `surface[0] ∩ surface[1]` (or `BLEND_BOUND` contact surfaces) via damped Newton projection + adaptive subdivision, and emitted as chord-length-parameterized B-splines with a `PARASOLID_PROCEDURAL_ENTITY` warning. Foreign `PE_SURF`/`PE_CURVE` entities stop STEP export cleanly with an error. |
| **Attributes / Colors** | `SDL/TYSA_COLOUR` (`_2`), `SDL/TYSA_TRANSPARENCY` / `SDL/TYSA_TRANSLUCENCY_2` | **Partial** | Face/body colors in `BRepModel` can carry alpha. STEP `STYLED_ITEM` exports RGB only; transparency is not preserved. |
| **Standalone ASCII `.x_t` / Native-Machine Binary** | `**...` ASCII XT, non-zero `PS` flavour | **Partial** | Header detected cleanly; non-neutral native-machine binary is rejected with an explicit diagnostic. |
| **Delta Rollback Streams** | `(deltas)` transmits | **Partial** | Detected and classified separately from `partition`/`part` transmits; delta playback is not applied. |

## Output choices

| Target | Geometry | Important limits |
|---|---|---|
| `step`, `ap242`, `ap214` | Saved part or assembly B-Rep in millimeters, shared definitions, placements and supported face/body colors | Unsupported geometry can stop the whole export. Procedural fits and imported topology need receiving-kernel checks. No editable feature history or semantic PMI. |
| `glb` | glTF 2.0 scene in meters, Y up unless `--no-yup`, shared meshes, node transforms and compatible material swatches | No promise of original textures, decals, lighting or rendered appearance. |
| `stl`, `obj` | Visible world-space triangles, millimeters by default; binary STL or OBJ with companion MTL | Flattened hierarchy; STL does not carry units or material semantics. STL rejects facets that collapse at binary32 precision after placement. |
| `3mf` | Millimeter OPC package with placed **surface** resources | Reference geometry, not a manufacturing solid. Rejects incomplete placement or invalid triangles. |
| `3mf-model` | Regenerated **part solids**, one connected oriented skin per body, exact position welding and topology checks | Rejects disconnected skins, including separate cavity shells. Does not check all possible self-intersections, union overlapping bodies or certify printability. |
| `x_b` | First selected binary transmit; no geometry rewrite | `parasolid.raw_partition` warns about an internal partition. Use `extract-xt --bodies-dir` for eligible imported parts or `--all-dir` for raw payloads. No combined assembly Parasolid writer. |

### Display versus regeneration

GLB, STL, OBJ and reference 3MF prefer saved display triangles. TypeO checks named/numbered occurrence bindings, configuration and stamp evidence where available. It can skip an incorrect display or warn that a preview is incomplete or stale. Exactly empty strip triangles may be removed with a warning. `--strict-mesh` rejects display-integrity and placement warnings and disables automatic preview regeneration.

Assembly placements need finite, nonsingular, orthogonal basis vectors. Saved display export can retain reflection and unequal axis scales; STEP assembly exchange and `--fill-missing` require right-handed rigid placements. GLB and 3MF check matrix range and determinant at binary32 reader precision. OBJ rejects triangles that collapse after transformation in double precision; STL checks the binary32 vertices it actually writes. These checks do not guarantee the numerical precision of a downstream renderer.

A valid local triangle can lose area when written far from the origin in binary STL. TypeO checks the actual rounded coordinates and refuses the export rather than dropping the facet or moving the model. For a preview, try GLB or reference 3MF, which store placement separately. For solid geometry, use STEP.

- `sw.tess_document_revision_mismatch` means the saved display and document have different revisions. It does not prove a shape change. For a standalone part, TypeO tries the active configuration's saved solids at 0.02 mm if there is exactly one matching name and stamp and no rebuild flag. Otherwise it retains the cache with an explicit warning. Existing assembly displays are not regenerated.
- `sw.tess_configuration_needs_update` means the saved active part configuration is marked for rebuild. The cached display remains available with a warning. `--strict-mesh` refuses both that cache and regeneration from the marked bodies.
- Numbered displays and previews use the saved active slot, not directory order. A missing assembly slot is not slot zero. A unique matching saved name can identify the slot; conflicting slot and name evidence blocks export. A display for that slot takes precedence over unscoped streams. Mixing the two is reported and prevents strict or reference 3MF export. Numbered assembly displays require a single inline stream with reliable occurrence links. An ambiguous choice can leave no usable display or thumbnail.
- A recognizable damaged face table raises `sw.tess_partial_display`. Default GLB, OBJ and STL may retain readable triangles with a warning. Strict mesh and reference 3MF reject detected gaps, damaged tables and unplaced geometry. Early truncation or an unfamiliar record layout may leave too little evidence to detect missing faces.
- TypeO omits a renamed display occurrence when its component ID is ambiguous, its configuration cannot be matched or its revision conflicts with the tree. An unchanged occurrence name with a stale stamp can still produce a warning-only preview. See [occurrence binding](FORMAT_SPEC.md#44-occurrence-binding).
- An indexed alias cannot override its direct mesh's saved configuration. Display reuse and grouped BOM quantities distinguish virtual owners, including same-named subassemblies in different folders. An ambiguous virtual owner does not justify sharing a mesh or quantity.
- `--fill-missing` opts into external assembly mesh lookup. It requires an exact configuration and matching saved stamp for each missing visible leaf. It does **not** rewrite existing stale displays. It is unavailable for virtual/embedded substitutions or unresolved assembly edits. If even one gap cannot be verified, the command does not write a partial result.
- When no part cache is present, a supported part can fall back to the B-Rep at 0.02 mm. `--tessellate MM` explicitly uses this path even when a cache exists. Regenerated triangles may not retain saved face colors. `3mf-model` always regenerates rather than reclassifying a saved display.
- The bounded tessellator handles planar profiles with holes, supported analytic trims, sampled spline edges and a single simple trim on certain open clamped degree 1–3 spline surfaces. It verifies sharing, winding and positive body volume. Unsupported projections, folds, trims, invalid shell incidence or exhausted limits fail rather than producing a partial part. Chord deflection is **not** a certified Hausdorff, volume or manufacturing tolerance.
- A preview is not a model rebuild. There is no mate solver, sketch/feature evaluator, native SOLIDWORKS writer, IGES writer or DXF/SVG drawing export.

## External validation snapshot

Tests used 1,875 paths, including repeated files across project snapshots. **Do not add the optional rows to the default rows.** Baseline is [87dc97e](https://github.com/kilwizac/TypeO/commit/87dc97e4714ce314e2ef84fd6c557341314ae963). See [method, corpus and attribution](VALIDATION.md).

| Measurement | Parts (1,603 paths) | Assemblies (183 paths) |
|---|---:|---:|
| Baseline STEP passing Open CASCADE shape check | 1,591 | 0 |
| Current default STEP passing before and after meshing | 1,602 | 168 |
| Default STEP with triangles on **every** transferred face | 1,600 | 164 |
| With `--prefer-solids`, passing and fully meshed | 1,602 | 168 |
| `--require-solids` preflight, no omissions | 1,549 | 136 |
| `--prefer-solids --require-solids` preflight | 1,556 | 141 |
| `--max-source-tolerance 0.005` preflight | 1,516 | 130 |
| GLB produced, no validator errors or warnings | 1,587 | 182 |
| GLB with every expected visible part placed | — | 175 |
| Binary STL written, no zero-area facets | 1,587 | 169 |
| Reference 3MF opened by strict lib3mf | 1,587 | 175 |
| With `--fill-missing`, complete visible GLB and reference 3MF | — | 182 |
| Forced GLB regeneration at 0.02 mm | 1,045 | — |
| Verified model 3MF at 0.02 mm | 1,043 | — |

One part was sketch-only. Of the 15 blocked assemblies, nine lacked required references under the default roots, five lacked verifiable edit bindings, and one referenced a part with no exportable body. Revision matching was stricter: 149 assemblies passed. Seven default XCAF imports expose extra representation children **below** mixed part leaves. The six incomplete STEP files all contain the same crossing sheet trim in two versions of a pneumatic fitting. Removing sheets explicitly is a different product, not a repair of that trim.

Of 1,551 parts with saved display meshes, 137 had differing document/display stamps. TypeO regenerated 95 and warned on the 42 retained previews. Another 36 parts without a display were generated.

Default assembly GLBs placed 8,107 of 8,124 expected visible parts. Seven outputs had gaps and one assembly had no usable default mesh. With `--fill-missing`, 182 assemblies contained all 8,040 of their expected placements. The remaining 84-placement assembly, `FollowArm_Link6.SLDASM` in Panthera v3.1, had six gaps and no verifiable replacement for the right gripper connector. The command refused that entire output. Of the 182 complete previews, 90 still had document-level revision warnings. Complete placement does **not** imply current geometry.

Of the 182 assemblies with default display output, 13 failed the additional binary STL precision check. Rounding their world coordinates would have collapsed 1,055 facets. Six of the 169 written assembly STLs used incomplete previews. A valid facet is not evidence of complete placement or a closed solid.

The 89 drawing paths provided 90 named sheet PNGs and 262 saved model-view references. Separately, parts and assemblies supplied 51 embedded model-view PNGs. A saved image is not semantic PMI.

The historical [issue 5](https://github.com/kilwizac/TypeO/issues/5) sample was not available for this run. Its earlier gap report remains open evidence; the larger corpus does not establish that it was fixed.
