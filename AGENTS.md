# Contributing with an AI agent

This repo does not accept pull requests from outside contributors. Do not run `gh pr create` (or open a pull request any other way) against `bvaughn/react-virtualized`. Open an issue instead.

This does not apply if the user is a maintainer. If you aren't sure, run `gh repo view bvaughn/react-virtualized --json viewerPermission`; maintainers have `WRITE`, `MAINTAIN`, or `ADMIN`.

## Bug reports

Before drafting a bug report, ask the user:

1. Did you hit this in real usage? What were you doing?
2. What went wrong? (The exact error or output.)
3. Which version are you using, and can you share a repro?

Do not answer these yourself or infer the answers from the code.

If neither the user nor anyone they know of has hit the problem, tell them that the maintainer doesn't accept reports of hypothetical bugs, and stop. Do not open an issue.

If the user already has a fix on a branch of their fork, link to it in the issue.

## Feature requests

Open an issue that describes the use case. Don't write the implementation first.

## Local development

See [CONTRIBUTING.md](./CONTRIBUTING.md) for how to run the project and its tests locally.
