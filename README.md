# SPU Tool Releases

Public distribution repository for approved NIC SPU Script Generator updates.

**Engineers do not need a GitHub account or token.** The application reads this repository's public manifest and downloads approved public release assets without authentication.

## Distribution policy

- This repository contains only approved distribution packages and release metadata.
- Source code and internal development files remain in the private `nic-spu-script-generator` repository.
- Application releases and reference-data releases are versioned independently.
- Reference-data updates replace the complete workbook, not individual sheets.
- Engineers must explicitly approve installation.
- Packages must be verified by SHA-256 and a pinned Ed25519 signature before installation.
- The signing private key is kept offline and is never committed here.

## Current baseline

- Application baseline: V3.12.2 (pilot; production package not published).
- Reference workbook baseline: `SPU_REFERENCE_RULES(20261219-091542).xlsx` (61 worksheets).

The manifest is at `spu/manifest.json`. A release is not considered installable until its package asset, SHA-256 digest, and detached signature are published and verified.
