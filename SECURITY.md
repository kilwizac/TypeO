# Security Policy

## Supported Versions

TypeO is currently in pre-1.0 active development on the `main` branch. Security fixes are applied to `main`.

## Defense-in-Depth Architecture

Because TypeO parses untrusted binary CAD files (MS-CFB / OLE2, Modern SOLIDWORKS compressed chunks, XML streams, tessellation buffers, and Parasolid XT binary transmit streams), all library crates enforce strict structural boundaries:

- **Zero host capabilities (`caps: []`) and zero FFI** across `pkg/typeo_core`, `pkg/typeo_container`, `pkg/typeo_sw`, `pkg/typeo_parasolid`, and `pkg/typeo_export`.
- **Bounded decompression**: explicit `max_out` limits on all raw DEFLATE and zlib inflation calls to prevent zip-bombs.
- **Cycle & DoS guards**: visited-set cycle detection on FAT/MiniFAT/DIFAT/RB-tree/assembly/Parasolid pointer chains, bounded XML nesting/element counts, and `std.SecureMap` (SipHash-1-3) for maps keyed by untrusted file input.
- **Output guards**: regular exports stage private files in the destination directory before replacement. The CLI rejects source aliases (including hard links), linked final destinations, special files and collisions between the two OBJ targets. It stages both OBJ and MTL before publishing either; two separate renames are not an atomic transaction.

## Working with untrusted files

- Run as an unprivileged user with a private working directory, a read-only input set and a separate output directory. Apply process memory, CPU and disk limits when accepting uploads. A parser budget is **not** a cap on all allocations or on STEP text size.
- `check` and STEP assembly export can read components beside the assembly. Start with `--no-local` and add only trusted `--search-dir` roots or explicit `--map-part NAME.SLDPRT=PATH` files. Assembly display export reads external components only with `--fill-missing`. Embedded files are still untrusted. Never give a job access to unrelated customers' part libraries.
- A saved path can influence **which files beneath a search root** TypeO reads. Path checks reject traversal and symlink entries in automatic lookup, but an explicitly supplied `--search-dir` root or parent path is trusted and can itself be a link. Do not allow other processes to rename directories or swap links during a run. Matching revision stamps do not authenticate a file.
- `streams --dump` and `extract-xt --all-dir` require a new or empty directory. A trusted parent may be a symbolic link (for example, macOS `/tmp`); the output directory itself must not be a link. Keep the parent path stable during extraction. Entries are preflighted for unsafe names, collisions and path limits. Publication requires filesystem support for hard links, with no overwrite. A combined `extract-xt -o` destination must be separate from the extraction directory. TypeO stages this file and replaces it only after publishing the directory entries. A late I/O failure can leave some previously published entries; do not reuse partial output as a successful dump.
- Paths, file metadata, embedded views, table text, logs and BOMs can disclose design and author information. Treat them as sensitive. CSV quoting preserves the **literal** text, including possible formulas. Import as text in spreadsheet applications; do not enable links, expressions or macros from untrusted data.

## Selected resource limits

| Stage | Default ceiling |
|---|---|
| Container expansion | 256 MiB per stream, 1 GiB per archive |
| Part transmit extraction | 128 MiB cumulative expansion |
| Assembly resolution | 64 roots; 4,096 directory listings; 1 million directory entries and 1 million lookup steps |
| Assembly STEP | 4,096 part definitions; 1 GiB component byte budget; 512 MiB child transmit budget; 5 million topology records |
| Directory extraction | 65,536 entries, 64 path segments, 4,096 bytes per relative path |
| Saved images and tables | 32 MiB per validated PNG, bounded scanline expansion; 16 MiB table XML |
| GLB, OBJ and STL scene traversal | 256 levels, 100,000 node visits, 1 million mesh instances |
| 3MF | 128 MiB model XML, 2 million triangles, 100,000 objects |

## Reporting a Vulnerability

If you discover a security vulnerability (such as a parser panic/trap on crafted input, unbounded memory allocation / zip-bomb bypass, infinite loop, or path traversal in CLI dump/export), **please do not open a public GitHub issue**.

Instead, report it privately via GitHub Security Advisories:

- **Private Advisory**: <https://github.com/kilwizac/TypeO/security/advisories/new>

Please include:
1. A clear description of the vulnerability and affected crate/subcommand.
2. Minimal reproduction steps or a synthetic test case (please **do not** attach proprietary or NDA-protected CAD models).
3. Your Blood toolchain version (`blood --version`) and OS/architecture.

We aim to acknowledge reports within 72 hours and coordinate a fix and disclosure timeline with you.
