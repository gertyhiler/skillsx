# Changelog

## [0.2.2]

- Added contributor guidance, structured GitHub issue and pull request
  templates, and a private channel for reporting vulnerabilities.
- Documented the release and changelog procedures.

## [0.2.1]

- Published the CLI and library as `@gertyhiler/skillsx` on npm. Run the CLI
  with `npx @gertyhiler/skillsx` or `bunx @gertyhiler/skillsx`. Global
  installation adds the `skillsx` command.

## [0.2.0]

- Added required skill dependencies declared in `agents/skillsx.json`.
  Install resolves transitive Git dependencies and reuses compatible pins.
- Verify checks dependency pins, and restore reconstructs recorded revisions.
  Remove refuses to delete a skill required by another.

[0.2.2]: https://github.com/gertyhiler/skillsx/compare/v0.2.1...v0.2.2
[0.2.1]: https://github.com/gertyhiler/skillsx/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/gertyhiler/skillsx/releases/tag/v0.2.0
