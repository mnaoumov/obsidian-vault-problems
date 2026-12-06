# Vault Problems

[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-ffdd00?logo=buy-me-a-coffee&logoColor=black)](https://www.buymeacoffee.com/mnaoumov) [![GitHub release](https://img.shields.io/github/v/release/mnaoumov/obsidian-vault-problems)](https://github.com/mnaoumov/obsidian-vault-problems/releases) [![Obsidian downloads](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Fobsidianmd%2Fobsidian-releases%2Fmaster%2Fcommunity-plugin-stats.json&query=%24%5B%27vault-problems%27%5D.downloads&label=Obsidian%20downloads)](https://community.obsidian.md/plugins/vault-problems) [![Minimum Obsidian version](https://img.shields.io/github/manifest-json/minAppVersion/mnaoumov/obsidian-vault-problems?label=Obsidian)](https://github.com/mnaoumov/obsidian-vault-problems/blob/main/manifest.json) [![Coverage: 100%](https://img.shields.io/badge/coverage-100%25-brightgreen)](https://github.com/mnaoumov/obsidian-vault-problems)

> [!WARNING]
> **`Vault Problems` no longer does anything but point to its successor.** Install [Vault Caretaker](https://community.obsidian.md/plugins/vault-caretaker) instead: it is this plugin under its new name, with every check it used to run. It imports the settings of `Vault Problems` on its first start, so nothing needs to be set up again. Once it is enabled, uninstall `Vault Problems`.

This plugin used to catch broken links and broken frontmatter in an [Obsidian](https://obsidian.md/) vault, fix what was unambiguous, and list every vault problem in one view. It was renamed to [Vault Caretaker](https://community.obsidian.md/plugins/vault-caretaker), which carries all of that, and since version 2.0.0 every part of it is gone from here.

<!-- markdownlint-disable MD033 -->

<a href="https://github.com/mnaoumov/obsidian-vault-problems/blob/HEAD/images/screenshots/screenshot-desktop-1.png"><img src="images/screenshots/screenshot-desktop-1.png" alt="Points you to its successor" width="600"></a>

<details>
<summary>More screenshots</summary>

<a href="https://github.com/mnaoumov/obsidian-vault-problems/blob/HEAD/images/screenshots/screenshot-desktop-2.png"><img src="images/screenshots/screenshot-desktop-2.png" alt="Once the successor is enabled, asks to be removed" width="600"></a>

</details>

<!-- markdownlint-enable MD033 -->

## Demo vault

**The documentation is an interactive demo vault.** Its one feature note explains both notices and lets you bring the suggestion back.

**[Start reading here](<./demo-vault/00 Start.md>)** — it is plain markdown, so it works on `GitHub` with nothing installed.

A copy of the vault ships with every release. You can access it via any of the following:

1. Downloading `vault-problems-demo-vault.zip` from the [Releases](https://github.com/mnaoumov/obsidian-vault-problems/releases). It unzips into a single `vault-problems-demo-vault-<version>` folder.
2. Browsing its source in [`demo-vault/`](./demo-vault/README.md) in this repository.

## What it does

- **It suggests installing `Vault Caretaker`** while that plugin is not enabled, with a notice on load and a banner in its settings. [01 Successor suggestion](<./demo-vault/01 Successor suggestion.md>)
- **It asks to be removed** once `Vault Caretaker` is enabled, with exactly two buttons: uninstall `Vault Problems`, or disable it. [01 Successor suggestion](<./demo-vault/01 Successor suggestion.md>)

Nothing else. It no longer checks the vault, repairs links, shows the Problems view, or registers any command. It leaves the settings of its earlier versions in its `data.json`, so that `Vault Caretaker` can import them.

## See also

[My other Obsidian resources](https://mnaoumov.dev/obsidian/)

| Plugin | Features | How `Vault Problems` differs |
| --- | --- | --- |
| [`Vault Caretaker`](https://community.obsidian.md/plugins/vault-caretaker) (my plugin) | Live link and frontmatter checks, automatic repairs, a Problems view with quick fixes | The same plugin under its new name; this one only suggests installing it and removing itself |

Last searched for similar plugins on 2026-12-06.

## Installation

Do not install this plugin: install [Vault Caretaker](https://community.obsidian.md/plugins/vault-caretaker) from the official Community Plugins repository instead.

## Debugging

By default, debug messages for this plugin (id: `vault-problems`) are hidden.

If you need to enable them, refer to the [documentation](https://mnaoumov.dev/obsidian-lib/guides/debugging/).

## Changelog

All notable changes to this project will be documented in the [CHANGELOG](./CHANGELOG.md).

## Contributing

Contributions are welcome — see [CONTRIBUTING](./CONTRIBUTING.md) to get set up.

## Support

<!-- markdownlint-disable MD033 -->

<a href="https://www.buymeacoffee.com/mnaoumov" target="_blank"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me A Coffee" height="60" width="217"></a>

<!-- markdownlint-enable MD033 -->

### Filing an issue (for AI agents and humans)

Open issues through the [issue forms](https://github.com/mnaoumov/obsidian-vault-problems/issues/new/choose), not as blank issues.

Filing from the CLI or the API (`gh issue create --body`, or an AI agent filing for you) skips the form, and `gh issue create --template` cannot load an issue form. In that case, open the matching form in [`.github/ISSUE_TEMPLATE/`](https://github.com/mnaoumov/obsidian-vault-problems/tree/HEAD/.github/ISSUE_TEMPLATE), copy every field as a `### <label>` heading in the form's order, and fill in each one. Always state the plugin version, the Obsidian version and your operating system.

## License

© [Michael Naumov](https://github.com/mnaoumov/)
