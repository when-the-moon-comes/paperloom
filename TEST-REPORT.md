# Paperloom DSH validation

Date: 2026-12-16

- Installed project-local DSH `0.3.0-rc.3` and Node `24.22.3`; system Node was not modified.
- DSH `--version` and `--profile headless --help`: passed.
- Initialized an isolated Paperloom headless profile and verified one live request against the configured DeepSeek Flash route: passed (exit 0). DSH discovered the official DeepSeek model catalog.
- End-to-end PDF extraction through DSH: passed against the supplied sample (12 pages, 193 blocks, 12 actual PNG figure crops, 3 logical tables, 15 LaTeX equations, and 33 references).
- Artifact validation: passed; all 12 relative image assets exist, each block has source-page provenance, and no placeholder figures were accepted.
- The Agent flagged eight concrete verification notes, including cross-column float splits, table fidelity, line-wrapped URLs, and omitted figure-internal labels. These remain visible in the quality panel.

The result is AI-structured and visually checked against every rendered page, but the review notes remain part of the document so users can inspect the cited edge cases.
