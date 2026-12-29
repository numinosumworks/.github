<p align="center">
  <img src="profile/banner.png" alt="Numinosum Works: software with a shadow" width="100%">
</p>

# .github

The organization-wide files for [Numinosum Works](https://github.com/numinosumworks). Nothing here is a product: this repository holds what GitHub shows on the organization page and the defaults every other repository inherits.

## What is in here

| Path | What it does |
|---|---|
| [`profile/README.md`](profile/README.md) | The text shown on the organization's front page |
| [`profile/banner.png`](profile/banner.png) | The banner at the top of that page |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | How to contribute, for every repository without its own guide |
| [`SECURITY.md`](SECURITY.md) | How to report a security problem, for every repository without its own policy |
| [`blood/rules.md`](blood/rules.md) | The rules for projects written in Blood. Other projects may follow different rules |
| [`blood/compatibility.md`](blood/compatibility.md) | How the projects written in Blood fit together: places, ports, groups, commands and clusters |
| [`adr/`](adr/README.md) | Decisions that apply to every repository, with instructions and a template |
| [`renovate-config.json`](renovate-config.json) | The shared Renovate settings |
| [`.github/`](.github) | Templates for issues and pull requests, for every repository without its own |

## What every repository has

| File | All repositories | Blood projects |
|---|---|---|
| `.gitattributes`, `.editorconfig`, `.gitignore` | Yes | Yes |
| `renovate.json`, linking to the shared settings | Only with dependencies | Yes |
| `docs/adr/` | When there are decisions to record | Yes |
| `CHANGELOG.md` | | From the first release |
| `CONTRIBUTING.md`, `SECURITY.md`, issue and pull request templates | Shared from here, so no copy is needed | Shared from here |
| `RULES.md`, `AGENTS.md`, `LICENSE` | | Yes |

## Changing the organization page

Edit `profile/README.md` and open a pull request. The organization page updates as soon as it is merged.

To replace the banner, export a new one from the [branding](https://github.com/numinosumworks/branding) repository and overwrite `profile/banner.png`, keeping the same file name.

## Changing the Blood rules

All projects written in Blood share `blood/rules.md` and `blood/compatibility.md`, so a change there applies to all of them at once. Only the owner can approve one. A project's own exceptions go in the `RULES.md` of that project.

## Related

- [branding](https://github.com/numinosumworks/branding): logo, colours and type
- [website](https://github.com/numinosumworks/website): the numinosum.works site

Questions: [hello@numinosum.works](mailto:hello@numinosum.works)
