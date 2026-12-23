# Contributing to Skelf Labs projects

Thanks for your interest. This guide applies to every public repository in the [skelf-labs](https://github.com/skelf-labs) organization that does not have its own CONTRIBUTING.md. If a repository has its own, that one takes precedence.

You don't need to write code to help. A bug report with a minimal reproduction, a kernel that fools gpuemu, a result that disagrees with ours, a docs fix or a new entry in one of our awesome lists all count.

Want your contributions to count for your career? Read [Standing out as a contributor](STANDING-OUT.md).

## Pick an issue

Labels tell you how ready an issue is for outside help:

| label | meaning |
|---|---|
| `good first issue` | Small and self-contained. A good way to learn a codebase. |
| `help wanted` | The maintainers would welcome a contribution. Usually a bit bigger. |
| `documentation` | Docs, examples and guides. Often no code needed. |
| `integration` | Connects a project to a tool people already use (KernelBench, BackendBench, pytest, TRL, lm-evaluation-harness, Inspect AI). |

Quick links: [good first issues](https://github.com/search?q=org%3Askelf-labs+label%3A%22good+first+issue%22+is%3Aissue+is%3Aopen&type=issues) · [help wanted](https://github.com/search?q=org:skelf-labs+is:issue+is:open+label:%22help+wanted%22&type=issues) · [integration issues](https://github.com/search?q=org:skelf-labs+is:issue+is:open+label:integration&type=issues). The [org profile](https://github.com/skelf-labs) groups them into tracks (GPU kernel correctness, RL environments, no code).

We don't use size labels. As a rough guide, a good first issue is a few hours of work, `help wanted` about a day, and anything bigger is worth discussing first.

Before you start:

1. **Comment on the issue to claim it**, so nobody duplicates the work. If you go quiet for a couple of weeks, someone else may pick it up.
2. Take one issue at a time. Good first issues are kept for newcomers; once you've had a few merged, move on to `help wanted` or `integration` work.
3. If the issue is unclear, or you want a different approach, ask in the issue first. For larger changes, start a thread in [Discussions](https://github.com/orgs/skelf-labs/discussions) (Ideas).

## Make the change

1. Fork the repository and create a branch from `main`, for example `fix/123-short-description`.
2. Read the repository's README and `AGENTS.md` (if it has one) for the build, test and lint commands.
3. Keep the change focused on one issue, and add or update tests for any behaviour change.
4. Run the same checks CI runs (see `.github/workflows/`) before you push.
5. Don't change published numbers, receipts or `CLAIMS.md` rows without a reproducible run to back them.

## Open a pull request

- Link the issue (`Fixes #123`) and say what you changed, why, and how you tested it.
- Small PRs are reviewed faster than large ones.
- Pull requests written with a coding agent are welcome. You are responsible for the change: read it, run it, and be ready to answer review questions. Mention that an agent helped.

## Credit

- Every merged pull request puts you on the contributor wall on the [org profile](https://github.com/skelf-labs).
- Once you have a merged contribution, add yourself to **[Skelf Labs talent](https://github.com/skelf-labs/talent)**. Your page links your merged pull requests as proof of work. See [JOINING.md](https://github.com/skelf-labs/talent/blob/main/JOINING.md).
- Each project has a contributor team with triage access on public repositories. Invitations are considered once someone has at least four merged pull requests in this organization; they're not automatic.

## Security issues

Please don't open a public issue for a vulnerability. Follow the `SECURITY.md` in the affected repository.
