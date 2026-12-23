## Summary

<!-- Briefly describe what this PR changes and why. -->

## Related Issues

<!-- e.g. Fixes #123 -->

## Type of Change

- [ ] Bug fix
- [ ] Format / schema / entity coverage (`pkg/typeo_container`, `pkg/typeo_sw`, `pkg/typeo_parasolid`)
- [ ] Exporter enhancement (`pkg/typeo_export`)
- [ ] CLI / UX (`app`)
- [ ] Documentation / specification (`docs/`, `README.md`)

## Verification

<!-- Paste the output or summary of running the Blood verification suite. -->
- [ ] `BLOOD_NO_VERDICT_CACHE=1 blood test` passes 100%
- [ ] `blood check && blood lint` report 0 errors and 0 lint findings
- [ ] `blood build typeo.main` succeeds
- [ ] Added synthetic pure-Blood unit/regression tests covering the change

## Clean-Room & Capability Checklist (Required)

- [ ] **100% clean-room original work**: No code copied or ported from GPL/LGPL/AGPL/non-commercial/proprietary repos.
- [ ] **No proprietary assets**: No Siemens Parasolid `.sch` files, SOLIDWORKS SDK headers/DLLs, or copyrighted `.SLDPRT`/`.SLDASM`/`.SLDDRW` files included.
- [ ] **Capability boundaries preserved**: All `pkg/*` packages keep `caps: []` and zero FFI.
- [ ] **No hardcoded machine paths**: No `/Users/...`, `/home/...`, or `C:\Users\...` paths in code, tests, or docs.
- [ ] **Docs updated**: Updated `docs/FORMAT_SPEC.md` and/or `docs/COMPATIBILITY.md` if binary format or entity coverage changed.
- [ ] **Licensing**: I confirm my contribution is submitted under TypeO's dual `MIT OR Apache-2.0` license.
