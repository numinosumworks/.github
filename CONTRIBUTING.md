# Contributing

Thanks for taking an interest in a Numinosum Works project.

- **Bugs and ideas:** open an issue in the repository it concerns. Say what you expected, what happened, and how to reproduce it.
- **Fixing a bug:** first add a test that fails because of the bug, then fix it. Mention the issue in the pull request, so it closes by itself.
- **Pull requests:** keep them small and focused on one change. For anything larger, open an issue first so we can agree on the approach.
- **Questions:** write to [hello@numinosum.works](mailto:hello@numinosum.works).

## Commits and branches

Commit messages follow [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/): a type, a colon and what the change does, such as `fix: refuse a tag with a space`.

| Type | Use it for |
|---|---|
| `feat` | Something new for the user |
| `fix` | A bug that is solved |
| `docs` | Only documents |
| `test` | Only tests |
| `perf` | The same result, faster or smaller |
| `refactor` | Other code, same behaviour |
| `chore` | Settings, dependencies and other upkeep |

- A change that breaks something for users gets a `!`, such as `feat!: rename the keep command`, and explains in the message what to do.
- Branches use the same types: `fix/tag-with-a-space`.

## Versions

Products follow [Semantic Versioning](https://semver.org/). Each release has a tag such as `v0.2.1` and a section in the project's `CHANGELOG.md`, written for the people and agents who use it.

| Change | Before 1.0 | From 1.0 |
|---|---|---|
| Breaks something for users | `0.2.1` to `0.3.0` | `1.2.1` to `2.0.0` |
| Something new | `0.2.1` to `0.3.0` | `1.2.1` to `1.3.0` |
| Only fixes | `0.2.1` to `0.2.2` | `1.2.1` to `1.2.2` |

These count as breaking: removing or changing a command, an option, the JSON output, an error code or a permission level, and a data folder that the previous version cannot read any more. New JSON fields and new error codes are not breaking.

## Formatting

`.editorconfig` holds the basics, and most editors follow it by themselves. Blood code follows [Blood's style guide](https://github.com/anomalyco/blood/blob/dev/docs/style.md) and `blood lint`, because there is no formatter for it yet.
