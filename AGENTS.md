# UU Accelerator Decky plugin contributor instructions

Read the [ArmadaOS Freedom contribution guide](https://github.com/ArmadaOS-Freedom/armadaos-freedom/blob/main/CONTRIBUTING.md). Report concrete problems in this repository’s Issues. Use [ArmadaOS Freedom Discussions](https://github.com/ArmadaOS-Freedom/armadaos-freedom/discussions) for general questions and early ideas.

## Before handoff

Inspect the complete diff, new files and public material before handing work to a human. Fix issues introduced by the change, recheck the diff and rerun affected checks.

1. **Repository hygiene.** Keep the diff focused. Exclude local configuration, build output, temporary logs and unused files.
2. **Documentation hygiene.** Update the existing guide that owns the behavior. Remove stale directions and put verification evidence in the PR.
3. **Defensive programming.** Keep checks tied to real failures and preserve diagnostics. Before adding or tightening a security restriction, explain the risk, proposal and affected workflows. Get explicit maintainer approval.
4. **Change scope.** Reuse existing implementations. Keep speculative abstractions, options, dependencies and unrelated refactors out of the diff.
5. **Commit hygiene.** Credit the real authors. Preserve licenses, source notices and upstream patch trailers. Omit tool branding and AI credits from newly written content. Answer AI-use fields separately.
6. **Comments.** Explain non-obvious constraints. Remove comments that repeat the code or describe obsolete behavior.
7. **Redaction.** Remove credentials, device identifiers, personal data and private paths from public text and attachments. Retain the details needed to reproduce the issue.
8. **Directory layout.** Follow this repository’s structure and naming. Explain the need for a new top-level directory and get maintainer approval first. After moves, update references to old paths in code, builds, packaging and docs.

## Repository layout

- Keep the Decky frontend in `src/` and backend modules in `py_modules/uu_accelerator/`. Keep the Decky entry point `main.py`, `supervisor.py` and `kernel_abi.py` at the repository root for loading and packaging. Use `tests/` and `tools/` for verification.
- Keep compatibility components and their notices in `compat/`. Preserve the documented boundary for the separately distributed official core.

## Verification

- Use [the development guide](README.en.md#development) for frontend type checking, builds and release package checks.
- Run the affected Python tests from `tests/` for backend changes. Separate static package checks from service behavior verified on an actual host.
