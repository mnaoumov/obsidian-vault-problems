# AGENTS.md

This file provides guidance to AI coding agents working with code in this repository.

## Filing an issue (for AI agents and humans)

Open issues through the [issue forms](https://github.com/mnaoumov/obsidian-vault-problems/issues/new/choose), not as blank issues.

Filing from the CLI or the API (`gh issue create --body`, or an AI agent filing for you) skips the form, and `gh issue create --template` cannot load an issue form. In that case, open the matching form in [`.github/ISSUE_TEMPLATE/`](https://github.com/mnaoumov/obsidian-vault-problems/tree/HEAD/.github/ISSUE_TEMPLATE), copy every field as a `### <label>` heading in the form's order, and fill in each one. Always state the plugin version, the Obsidian version and your operating system.

## Invariant: the plugin has one job, pointing to its successor

Since 2.0.0 `Vault Problems` does nothing but point to `Vault Caretaker` (`vault-caretaker`, repo `mnaoumov/obsidian-vault-caretaker`). That plugin is this one under its new name and carries every check this plugin used to run. The owner retired this plugin the same way as `Backlink Cache`. So:

- While `Vault Caretaker` is not enabled, `PluginSuggestionComponent` from `@mnaoumov/obsidian-lib` suggests installing it, on load and in the settings tab.
- Once it is enabled, `SuccessorEnabledComponent` shows the notice `<code>Vault Caretaker</code> is enabled and replaces <code>Vault Problems</code>, which no longer does anything. Uninstall it.`, with exactly one button: `Uninstall` (the call to action, `app.plugins.uninstallPlugin`). There is no `Disable`, because the successor already does everything, so keeping this plugin installed but disabled keeps nothing a user needs. There is deliberately no decline, so the notice stays until the button is used: no timeout, no hiding on click and no close button (`shouldHideOnClick: false`, `shouldShowCloseButton: false`); uninstalling unloads the plugin, which hides it. The names go through `appendCodeBlock`, because a bare `<code>` inside a notice only changes the font and does not read as code. The button's spacing is in `src/styles/main.scss`.
- The only setting is `isVaultCaretakerSuggestionDeclined`, which the suggestion needs. The plugin registers no command of its own and patches nothing.

Do not bring any of the old checks back here: they belong in `Vault Caretaker`.

## Invariant: `data.json` keeps the settings of the earlier versions

`Vault Caretaker` imports `.obsidian/plugins/vault-problems/data.json` on its first start, when it has no `data.json` of its own (`src/legacy-data-import.ts` in its repo). The settings component writes back only the keys it knows, so its first save would drop every setting of 1.x. `SettingsKeepingDataHandler` merges each save into the keys the file already held, so the old settings stay until the user moves over. Never save through a bare `PluginDataHandler`, and never tell users to delete `data.json`.

`successor-notice.desktop.integration.test.ts` pins both notices in a real Obsidian, using a stub successor written into the temporary vault. Obsidian counts a plugin as enabled only once it is in the saved `enabledPlugins` set, so the stub is enabled with `enablePluginAndSave`, not `enablePlugin`.

The README pictures are those two notices, rewritten by `npm run capture:screenshots`. Run it again, and upload the frames to the community listing, when either notice changes.

## Invariant: the GitHub repo is never archived

The plugin is retired in favour of `Vault Caretaker`, but the `GitHub` repo is NOT archived. Archiving makes the community directory archive the plugin, and its mirror bot then drops it from `obsidian-releases`' `community-plugins.json`. Obsidian checks for updates against that list only, so installed copies would stop receiving updates, this one included. `Backlink Cache` learned this on 2026-10-18.
