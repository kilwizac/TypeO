# Exchange validation

The [compatibility snapshot](COMPATIBILITY.md#external-validation-snapshot) is a corpus measurement, not a certification. The CLI and its tests need no commercial SDK or modeling kernel. The checks below use **separate** readers outside this repository. Keep CAD inputs, validator dependencies, reports with source paths and generated files outside the checkout.

## Start with the native tests

```sh
BLOOD_NO_VERDICT_CACHE=1 blood test
blood check && blood lint
blood build typeo.main --release -o typeo
./typeo --version
```

The local measurement used Linux x86-64, Blood 0.0.22 and Clang 18. For arithmetic and native memory checks, `blood test --release --guard`, `blood test --asan` and `blood test --ubsan` use separate builds. The sanitizer runs need the compiler-rt libraries matching Clang.

## Try one assembly

Use a private, writable output directory. Keep the input tree read-only. These examples use the NIST MTC CRADA assembly and its supplied parts in the same directory; replace the input with a complete package of your own.

```sh
src="SolidWorks/nist_mtc_crada_assembly_rev-D.SLDASM"
typeo inspect "$src" --json > inspection.json
typeo bom "$src" --format tree -o occurrences.json
typeo bom "$src" --format csv -o computed.csv
typeo table "$src" --index 0 -o authored.csv
typeo check "$src" --json > preflight.json &&
  typeo convert "$src" --to step -o model.step
typeo convert "$src" --to glb --no-yup -o preview.glb
typeo convert "$src" --to 3mf -o reference.3mf
```

Check for **one** root, **eight** referenced part definitions and **36** placed parts. The authored BOM quantities in saved row order are `1, 4, 1, 4, 1, 1, 14, 10`. Do not assume the computed BOM and an authored table have the same fields, sorting or grouping. The baseline GLB had only two mesh-bearing nodes for this input. A structurally valid glTF file alone is not evidence of a complete assembly.

For a moved-reference example, the cryostat project documents three filename substitutions. From its `cad` directory:

```sh
typeo check ChipStage.SLDASM \
  --map-part CPW_Stage.SLDPRT=sample_stage.SLDPRT \
  --map-part Coax_Bracket.SLDPRT=cable_bracket.SLDPRT \
  --map-part Coax_BracketBottom.SLDPRT=cable_bracket.SLDPRT --json
```

Expect four part instances and four revision mismatches. The fourth component, `CPW_Chip.SLDPRT`, resolves beside the assembly without a rename. Pass the same mappings to `convert` to produce STEP. Without mappings this input counts as **blocked** in the default results. `--match-revisions` blocks it even with mappings. A substitution is a decision by the caller, not proof that the file contents are identical.

For a preview example, inspect `2024_robot/CHC.SLDPRT` from the ARIG snapshot below. The active `Vis CHC M3x10` has stamp 330 but the display has stamp 300. With `--no-yup`, the old mesh spans roughly −170 to +36 mm in Y. Default GLB regeneration should give −10 to +3 mm, matching the saved solid. `--strict-mesh` should reject the mismatched cache; explicit `--tessellate 0.02` should reproduce the regenerated mesh.

For a renamed occurrence, use Panthera `1_sw2024/v3.1/FollowArm_Link1.SLDASM`. The two indexed records saved under earlier names have stamps 1417 and 936; the tree requests 1450 and 1063. Expect 15 of 17 visible placements by default and all 17 with `--fill-missing`. Compare the two added meshes with the matching standalone parts. In `FollowArm_Link6.SLDASM`, the right connector's assembly display, standalone display and requested model have stamps 112, 114 and 116 respectively. The saved solids have an unsupported toroidal trim. Expect `--fill-missing` to fail without replacing an existing output.

For a storage precision check, use `FollowArm_Link2.SLDASM` in the same directory. Its placed mesh includes triangles that collapse at binary STL precision even though the local geometry is valid. Expect STL to fail without replacing the destination, with or without `--fill-missing`. For successful binary STL files, verify the byte count (`84 + 50 × facets`), read the three stored binary32 vertices per facet and recompute their oriented unit normal in double precision. Reject zero area, nonfinite values and normals differing by more than `1e-6`.

### Check a mixed revision package

The separate [NIST box dataset](https://doi.org/10.18434/T4/1503154) contains a useful control under `CAD/`. The Rev-A and Rev-B directories contain **byte-identical assemblies**, but Rev-B lacks the referenced Rev-A box. From `CAD/`, try:

```sh
src=NIST-MTC-CRADA-Models_Rev-B/nist_mtc_crada_assembly.SLDASM
typeo check "$src" --json
typeo check "$src" --no-local --search-dir NIST-MTC-CRADA-Models_Rev-A \
  --match-revisions --json
```

The first check should block on the missing reference. The second should reproduce Rev-A: 36 placed parts, **40** solid occurrences. Its plate has five solids, also present in the supplied plate STEP. Explicitly mapping to the Rev-B box instead triggers a stamp mismatch (461 versus 542). Rev-C's assembly has two revision mismatches. Rev-D has 36 placed parts and 36 solids. These extra scenarios are controls, not additional paths in the coverage table.

## Reproduce the measurements

1. **Inventory.** Record relative path, byte length and SHA-256 for each input. Keep assembly trees intact. Count native paths, excluding temporary `~$` lock files, not existing neutral exports. Run the baseline and new executable against the same unchanged tree in separate output directories. Never count an old file after a failed command.
2. **Default STEP.** For each part and assembly run `check --json` and `convert --to step` with no maps, search directories or overrides. Record exit, diagnostics, STEP size and hash. Repeat with `--prefer-solids` separately. For repeated runs, reuse a readback only when **both** native and freshly written STEP hashes match. Compare the solid count, not just the body count. A STEP definition can be used many times; representation counts are not instance counts.
3. **Kernel readback.** With Open CASCADE 7.9.3.1 (Python `cadquery-ocp` 7.9.3.1.1), use `STEPControl_Reader`, transfer all roots, reject null shapes and run `BRepCheck_Analyzer` before and after `BRepMesh_IncrementalMesh(shape, 0.05, false, 0.25, false)`. Distances are in millimeters, angles in radians. Check status flags and inspect **every face** for a nonempty triangulation. Reader healing, seam splitting and representation grouping can change face/shell counts. Neither a zero exit nor a shape-valid solid guarantees usable triangulation or source fidelity.
4. **Hierarchy.** Use `STEPCAFControl_Reader` and XCAF labels. Independently traverse `swConfiguration` → `swModelRef` → `swReference` in the saved component XML. Compare the selected root, names, order, shared definitions, parents, placements and occurrence-specific variants, skipping suppressed branches. Transpose saved row-vector matrices and convert translations to millimeters; compare components to `1e-6` absolute. Track extra geometry children below mixed leaves separately. Check the entire occurrence BOM, including suppressed rows, against the XML in meters.
5. **Reference geometry.** Compare single solids to matching published STEP references using adaptive `BRepGProp` integration at `1e-10` and `BRepBndLib.AddOptimal` without triangulation or shape tolerance inflation. Measure volume and area relative to the reference, and maximum coordinate difference in bounds and centroid. Do not include PMI graphics or unrelated sheet geometry in a solid's bounds. Different reference editions are not independent parts.
6. **Meshes.** Export `--to glb --no-yup` twice. Check hashes, accessor lengths, index bounds, finite vertices, unit normals, node paths and composed visible placements against the native XML. Run Khronos `gltf-validator` 2.0.0-dev.3.10. Repeat with `--fill-missing` on assemblies. For regenerated parts (`--tessellate 0.02`), weld exact float32 positions for incidence analysis, require opposite edge pairs, positive oriented volume, nonzero areas and agreement with every corner normal. Compare each output to its STEP solids; this measures agreement between two conversions, not with an independent original design.
7. **3MF.** Check ZIP CRCs, content types, relationships and model XML against [OPC](https://ecma-international.org/publications-and-standards/standards/ecma-376/) and [3MF Core](https://github.com/3MFConsortium/spec_core/tree/1.4.0). Load in strict lib3mf 2.5.0 and compare placed triangles to GLB, allowing exactly the GLB binary32 storage conversion from meters. For `3mf-model`, independently check each mesh with Manifold3D 4.0.0: status, vertex/triangle counts, signed volume, connectedness and Euler characteristic. Do not treat a `surface` object as a `model`.
8. **Saved records.** Compare extracted XT bytes with an independent CFB/DEFLATE/zlib read, excluding deltas. Check saved mass fields and rebuild flags by slot. Decode each named PNG with a separate image decoder and compare bytes to the saved entry. Read authored table cells from XML and parse the exported CSV with a CSV reader, including quoted multiline cells.
9. **Precision policy.** Compare `step_uncertainty_mm` with the STEP `UNCERTAINTY_MEASURE_WITH_UNIT` value and `max_source_tolerance_mm` with the maximum across the source rows. Repeat with `--max-source-tolerance 0.005`. A passing job must have a decoded peak at or below this limit. Check imported tolerances separately: reader healing can create new tolerances.
10. **Negative controls.** Repeat with unresolved, renamed, conflicting, stale and missing configuration references; check strict modes. Try malformed chunks and attachment mappings, an input alias as destination, nonempty extraction directories and a failing OBJ companion target. Expect a nonzero result and no replacement of protected files. Do not intentionally damage original inputs.

## Independent SOLIDWORKS readback

The additional receiver check used SOLIDWORKS Professional 2025 SP5.0 (revision 33.5.0), with 3D Interconnect enabled. This was a subset of the corpus, not the basis of the Open CASCADE totals. No SOLIDWORKS installation or automation library is required by TypeO.

1. Work on copies in an isolated session. Open native documents silently and read-only. Record the actual active configuration, warnings and rebuild status. For assemblies resolve lightweight components before comparing; count suppressed and unloaded references separately. A flexible pose present in XML but unavailable through `ShowConfiguration2` is not a verified standalone configuration.
2. Before and after `ForceRebuild3(false)`, collect solid and sheet bodies separately, including hidden bodies. For each body record face count and `IBody2.Check3` faults. Use `IModelDocExtension.GetMassProperties2` at high accuracy with status checked and hidden bodies included. Convert volume and area from SI to mm³ and mm². Do not compare density-dependent mass. Keep failed rebuilds separate: a rebuild can change geometry or move a component.
3. Match one active part occurrence per placement. Transpose the rotation in `IComponent2.Transform2`, apply the scale and convert translations to mm. Compare against the saved tree and the reimport. Check body geometry too: matching transforms alone cannot distinguish two different parts in the same place.
4. Close without saving, load the newly written STEP with `LoadFile4`, repeat the measurements and check for **new** faults. Use native STEP `SaveAs3` followed by reimport as a receiver control, not a geometric reference. Sewing can turn sheets into apparent solids or lose faces. For mixed assemblies, compare like-for-like bodies; a cached document volume can include contributions from surface components.
5. For independent controls, save analytic native parts including oblique cuts, thin walls, multiple bodies and sheets. Compare both AP242 and AP214. Separately retain, hide, overlap, coincide, suppress or delete an imported body. Check body counts even when every individual solid passes the kernel validity test.
6. If document volume and summed body volume disagree, check `IComponent2.IsEnvelope` and compare the same subsets using `IMassProperty2.SelectedItems`. Check the selected count, include hidden bodies and require a successful recomputation. Envelopes are a reference convention, not zero-volume geometry. Compare suspect dimensions against the original partition and saved bounds. A reader may reject an extracted partition as a standalone Parasolid file.

### Measured receiver results

The default AP242 comparison at [5eb7983](https://github.com/kilwizac/TypeO/commit/5eb798368a421a0f71c6ace5b20e5da6e7ab322f) covered 675 public part paths and 38 assemblies (704 distinct input hashes). It predates the sheet writer changes and opt-in bend correction below. It combined targeted cases, NIST, and 480 parts selected by path hash after removing duplicate content and priority cases. These are not independent random designs. Thirteen native documents failed their forced rebuild; the figures below use the opened state. The additional configuration, control and alternate-policy trials are not part of the 713 pairs.

| Native input | Paths | Observed after STEP reimport |
|---|---:|---|
| Solid-only parts | 639 | All retained the solid count. Of 631 without native body faults, none acquired one. Nine face counts changed. |
| Sheet-only parts | 31 | 30 had sheet faults, 23 changed face counts and three acquired solids. |
| Mixed parts | 5 | Two changed face counts. |
| Assemblies | 38 | All 956 active part transforms matched within 0.000001 mm per translation entry and 0.000000001 per rotation entry. Two changed solid counts. |

For the 639 solid-only parts, the 95th percentile absolute volume difference was 7.19 ppm or less. **Two were off by 9.46%.** The other 637 were within 66.38 ppm. Neither the percentile nor a clean body check is a dimensional guarantee.

- **ARIG 2021 tubes 1 and 4:** both native documents opened and rebuilt with a maximum Y of 255.841 mm. Their saved partition geometry and default TypeO STEP put it at 241.891 mm. SOLIDWORKS' own STEP returned 255.841 mm. The saved model and display stamps differed. Matching the assembly's part stamp did not detect this.
- **NIST MTC Rev D:** 36 solid occurrences and 1,831 faces on each side, no reported body faults, 0.412 ppm volume difference. This does not test materials or semantic PMI.
- **Panthera v3.1 Link6:** all 85 active part placements were retained. Eight nested screws were envelopes even though their separate BOM exclusion flag was off. Grouped quantity for the same screw configuration is two, not ten. The native selection of eight contributed zero volume; the same STEP selection contributed 885.69 mm³. The other 77 occurrences agreed within 0.14 ppm.
- **ARIG 2022 full robot:** all 329 active part placements matched the opened assembly. The native rebuild failed. Both STEP policies reimported with zero solid faults but 91 sheet faults. The board alone went from 314 sheets to 123 solids and 61 sheets, even on a SOLIDWORKS-to-STEP-to-SOLIDWORKS control. This implicates receiver behavior; it does not establish equivalent surface geometry.

Separately, eight named part configurations and ten selectable assembly configurations retained their solid counts without new faults. Four requested flexible poses were not selectable and are not counted. Six imported-body controls retained the intended current bodies. Sixteen generated native controls passed both AP242 and AP214 body and face counts without reported faults.

### Planar bounds, periodic curves and saved displays

A separate comparison to [8791a67](https://github.com/kilwizac/TypeO/commit/8791a678f75d5fbfeefe02fdd141ae580a8b64f0) used the same 1,875-path inventory below. The 1,770 ready default STEP files retained their solid counts and passed the Open CASCADE checks before and after meshing. The same six paths still lacked complete triangulation. Bytes changed on 47 part and 39 assembly paths. On those 86 paths, AP214 and AP242 readback agreed on solid, shell, face and triangle counts and the number of unmeshed faces. Both grouped and occurrence BOM reports were byte-identical on all 183 assemblies.

For each multi-loop planar part face, compare its STEP `FACE_OUTER_BOUND` to `ShapeAnalysis::OuterWire` after transfer. Match by transfer identity, not wire order. Of 14,867 faces, 14,837 matched directly; check the other 30 by vertex distances or transferred edges, including a circular edge split in two. All agreed after mapping. **26 outer-loop declarations changed across 17 part paths.** For example, the unused spline tails inside ARIG `20181010-0239.SLDPRT` used to put the inner gear profile outside the rim's projected box. These results test boundary selection, not general trim validity.

On 18 targeted public parts (15 with changed STEP bytes), SOLIDWORKS 2025 SP5.0 opened each native copy and both AP242 versions, then rebuilt them without reported body-check faults. Solid and sheet counts and their face totals matched before and after rebuild. The maximum absolute relative volume difference between new STEP and native was under 6 ppm on the 17 solid-bearing controls. The sheet-only control had no comparable STEP volume. These 54 opens are separate from the 713-pair study above.

Two small trims on ARIG `Batterie_Slot.SLDPRT` now retain distinct endpoints. Both forced GLB and model 3MF at 0.02 mm produced a closed, oriented 2,060-triangle mesh where regeneration previously failed. On `Igus_ChainePorteCable_ExtremiteB_modif2019.SLDPRT`, the saved active rebuild flag now rejects `--strict-mesh` for a cached display just as it did for forced regeneration. The ordinary preview remains byte-identical with a warning. That flag records saved state, not proof of a dimensional difference after a rebuild.

### Sheet transfer checks

The 31 sheet-only paths above contained 5,653 sheets and 51,049 faces. The original AP242 output had the same number of surface models and `ADVANCED_FACE` records. SOLIDWORKS returned 48,818 faces and 163 solids on reimport. All seven sheet-only controls exported by SOLIDWORKS itself also returned with faults. This does not identify which import operation caused each change.

Check each STEP shell against its own face list, not just the total. Walk oriented edge uses, verify adjacent endpoints and compare incidence counts with `parts[].sheet_edges`. In OCCT bind each transferred face back to the original STEP face and account for splits via its shell. Preserve unbound fragments in area and bounds calculations. A reader split one cylindrical face, giving 7,250 faces for a 7,249-face part. Changing the cylinder reference direction restored the exact count, with all faces meshed and less than 0.000000001 mm² change in the affected shell's area. This is an OCCT result, not a new SOLIDWORKS trial.

After the sheet changes, both AP242 and AP214 transferred all 51,049 faces with a direct match to their STEP records, over 31 paths (23 distinct outputs per schema). There were 105,448 free edges, 90,904 paired edges and no conflicting uses. Shell bounds were unchanged from the earlier OCCT readback. Neither matching edges nor matching bounds rules out self-intersections or changes in a different reader.

The two part paths and four assemblies with missing triangulations contain the same fitting. Its original sheet already failed the native self-intersection check. Independently evaluating the saved quadratic trims on their plane located ten interior crossings; the emitted splines also crossed ten times. The crossing warning identified all six paths and no other default path with retained non-solid bodies. `--prefer-solids` removes that sheet from the mixed part; it does not repair it.

### Current imported bodies

Independently inflate each directory record, read its state and compare the original bytes with the files named in `bodies.json`. Require exact lengths, hashes, face counts and indices, and no extra files. In the 1,786 part and assembly paths, `extract-xt --bodies-dir` accepted 124 parts and refused the rest. The 9,052 output bodies matched byte for byte. The sets excluded 54 inactive records and 124 empty partitions. Across the 73 accepted parts also measured in SOLIDWORKS, body and face totals matched the **original** documents, including all 31 sheet-only paths. Counts alone are not downstream import tests. The earlier fitting control imported one bare solid transmit in SOLIDWORKS with 62 faces and no body faults; that result does not cover the separate sheet.

### Opt-in bend check

Run `check` and `convert` with and without `--resolve-bends`. Compare both AP242 and AP214 in the independent kernel. Test the paired parts with the same sketch pattern, not just the stale ones: a cached wrapper alone would incorrectly lengthen tube 2. Verify that both port planes, their circular boundaries and the assembly placements are unchanged.

On the four ARIG 2021 tubes the saved equation evaluated to 139.675, 85.725, 105.725 and 139.675 mm. Only tubes 1 and 4 changed, by +13.95 mm. For each of those two, just 12 STEP point records moved. Tubes 2 and 3 stayed byte-identical to their corresponding default exports. In OCCT 7.9.3.1, all eight adjusted-policy outputs were valid before and after meshing. Their volumes differed from the earlier SOLIDWORKS rebuilt-source measurements by less than 0.000003 mm³; bounds agreed within 0.000001 mm. This compares OCCT readback to native reference measurements, **not** a SOLIDWORKS import of the new files. The original 713-pair study above measures saved geometry, not this policy.

## External corpus and attribution

No sample CAD files are distributed here. Counts are paths, including repeated geometry across project snapshots: 1,396 distinct part hashes out of 1,603 part paths. All 183 assembly hashes and 89 drawing hashes were distinct.

| Source | Parts | Assemblies | Drawings |
|---|---:|---:|---:|
| [Cryostat stage](https://github.com/paulggin/solidworks-cryostat-sample-stage/tree/77751f2461a130f7f5d9ed4111da787ecb9cc4f2), MIT, © 2026 Paul Gin | 3 | 1 | 2 |
| [Panthera-HT](https://github.com/HighTorque-Robotics/Panthera-HT_Model/tree/0d81e76ccad34c7587c810b9410076606d1ece12), `1_sw2024`, MIT, © 2026 HighTorque Robotics | 159 | 20 | 34 |
| [CAD projects](https://github.com/ARIG-Robotique/cad-projects/tree/1d21ceadbe350cbb573afa2392fb4dc6f6773155), selected top-level files, MIT, © 2020–2024 Association ARIG Robotique | 1,414 | 161 | 53 |
| [NIST MBE PMI validation and testing](https://www.nist.gov/ctl/smart-connected-systems-division/smart-connected-manufacturing-systems-group/mbe-pmi-0), [NIST data terms](https://www.nist.gov/open/license) | 27 | 1 | 0 |

ARIG directories: `2019_all`, `2020_all`, `2020_vision_balise`, `2021_caisse`, `2021_nerell`, `2021_odin`, `2021_vision_centrale`, `2022_caisse`, `2022_robots`, `2022_table`, `2022_vitrine`, `2024_pami`, `2024_robot`, `2024_vision`. Use actual LFS content, not pointer text. Third-party library subdirectories were not recursively collected. A missing reference means unavailable **in this test layout**, not necessarily absent upstream.

NIST source packages: [2012 CTC](https://www.nist.gov/document/nist-ctc-pmi-cad-models), [2015 FTC](https://www.nist.gov/document/nist-ftc-pmi-cad-models), [2018 MBD](https://www.nist.gov/document/nist-ftc-ctc-pmi-cad-models), [MTC assembly](https://www.nist.gov/document/nist-cad-models-mtc-assembly) and [reference STEP](https://www.nist.gov/document/nist-pmi-step-files). The tests are independent; NIST does not endorse TypeO. Use of PMI test cases does not imply semantic PMI support.
