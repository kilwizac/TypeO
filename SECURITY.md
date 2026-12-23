# Security Policy

## Supported Versions

TypeO is currently in pre-1.0 active development on the `main` branch. Security fixes are applied to `main`.

## Defense-in-Depth Architecture

Because TypeO parses untrusted binary CAD files (MS-CFB / OLE2, Modern SOLIDWORKS compressed chunks, XML streams, tessellation buffers, and Parasolid XT binary transmit streams), all library crates enforce strict structural boundaries:

- **Zero host capabilities (`caps: []`) and zero FFI** across `pkg/typeo_core`, `pkg/typeo_container`, `pkg/typeo_sw`, `pkg/typeo_parasolid`, and `pkg/typeo_export`.
- **Bounded decompression**: explicit `max_out` limits on all raw DEFLATE and zlib inflation calls to prevent zip-bombs.
- **Cycle & DoS guards**: visited-set cycle detection on FAT/MiniFAT/DIFAT/RB-tree/assembly/Parasolid pointer chains, bounded XML nesting/element counts, and `std.SecureMap` (SipHash-1-3) for maps keyed by untrusted file input.
- **Path traversal sanitization**: `typeo streams --dump` strips `..`, drive prefixes, and control bytes before writing extracted streams to disk.

## Reporting a Vulnerability

If you discover a security vulnerability (such as a parser panic/trap on crafted input, unbounded memory allocation / zip-bomb bypass, infinite loop, or path traversal in CLI dump/export), **please do not open a public GitHub issue**.

Instead, report it privately via GitHub Security Advisories:

- **Private Advisory**: <https://github.com/kilwizac/TypeO/security/advisories/new>

Please include:
1. A clear description of the vulnerability and affected crate/subcommand.
2. Minimal reproduction steps or a synthetic test case (please **do not** attach proprietary or NDA-protected CAD models).
3. Your Blood toolchain version (`blood --version`) and OS/architecture.

We aim to acknowledge reports within 72 hours and coordinate a fix and disclosure timeline with you.
