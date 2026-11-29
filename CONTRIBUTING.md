# Contributing

Issues and pull requests are welcome. Use the [bug or task form](https://github.com/gertyhiler/skillsx/issues/new/choose).
For bugs, include the expected and observed behavior, the exact command,
SkillsX and Node.js versions, and the operating system. Reproduce the issue in
a disposable project with synthetic skill files. Report vulnerabilities
through the [security policy](SECURITY.md).

Use Node.js 22 or newer and Git. From a checkout, run:

```sh
npm ci --ignore-scripts
npm run check
npm pack --dry-run
```

Read the [registry and lifecycle contract](docs/contract.md) before changing
behavior. Discuss significant changes to the CLI or registry contract in an
issue first. Use disposable directories and local Git fixtures for tests.
Avoid reading private project data or changing a real agent installation.

Keep pull requests focused and state how you verified the change. Record
user-facing changes using the [changelog runbook](docs/runbooks/changelog.md).
Write code, documentation, and commit messages in English.
