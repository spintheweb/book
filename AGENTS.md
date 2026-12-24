# Book repository instructions

This LaTeX repository is the project's technical and educational book,
including framework language specifications and the runtime architecture.
Use [README.md](README.md) for chapter ownership and build requirements.

- Keep technical descriptions aligned with the book's WBOL, WBPL, and WBLL
  chapters and their references. The `schemas` repository owns the published
  `wbol.xsd`; Webspinner documentation and code describe implemented runtime
  behavior. Clearly distinguish specified, implemented, and planned behavior.
- Preserve the existing
  [Copilot instructions](.github/copilot-instructions.md) and LaTeX
  conventions. Do not copy application implementation or replace the schema
  with a second maintained definition.
- Build with `./build.sh` from Bash when LaTeX content changes; the README
  lists the required TeX tools. Report build failures rather than claiming a
  successful document build.

For cross-repository principles and decision approval, explicitly consult the
central [AGENTS.md](https://github.com/spintheweb/project/blob/main/AGENTS.md)
and its linked decision workflow; those instructions are not automatically
inherited by this repository. Do not implement architectural changes without
an accepted central ADR, or commit/push without separate requester approval.
