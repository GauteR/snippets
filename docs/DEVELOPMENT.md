# Development notes

Back to the [README](../README.md).

## Project layout

```
snippets/                 # Addon folder (copy this to Interface/AddOns)
  snippets.toc
  Config.lua              # Feature flags and limits
  Locale/enUS.lua         # UI strings (Snippets:T("KEY"))
  SnippetDB.lua           # Template registry, filters, {IF:...} expansion, name/body limits
  Data/SHARED.lua         # Racial {IF:...} fragments + High off-GCD burst helpers
  Data/GENERAL.lua        # Shared templates registered for every class
  Data/<CLASS>.lua        # Per-class Forever essentials
  Core.lua                # Slash command, macro create, Maintain re-sync, events
  UI/Window.lua           # Snippets window
  UI/Options.lua          # Options -> AddOns -> Snippets

.pkgmeta                  # BigWigs packager ignore / package-as
.release/release.sh       # Pinned BigWigs packager
scripts/publish-local.*   # Copy addon into local Forever AddOns
scripts/release.*         # Tests + package + tag / GitHub Release
scripts/release_meta.lua  # Tag/zip naming helpers (tested)
scripts/changelog_meta.lua, scripts/update_changelog.lua  # CHANGELOG generation (tested)
tests/test_*.lua          # Pure Lua tests (no WoW client)
.luarc.json               # LuaLS WoW globals
```

## Forever notes

- `## Interface: 16001` is the Forever client. Do not apply Classic Era `115xx` tooling.
- Class filtering uses class file tokens from `UnitClass`, not specs.
- Race conditionals use `UnitRace` file tokens (`Human`, `Orc`, `Scourge`, ...).
- Macro creation and Maintain re-sync are blocked in combat; a pending re-sync runs on `PLAYER_REGEN_ENABLED`.
- Maintain re-syncs on `PLAYER_LOGIN` and `SPELLS_CHANGED` (throttled to 0.5 s).

## Editor (LuaLS)

[`.luarc.json`](../.luarc.json) whitelists WoW client globals (`CreateFrame`, `DEFAULT_CHAT_FRAME`, `CreateMacro`, ...) so the language server does not report false "undefined global" warnings. Reload the language server after cloning if warnings linger.

Existence checks on methods must use `.` (e.g. `Snippets.IsMaintainEnabled`), not `:`. A bare `Snippets:IsMaintainEnabled and ...` is a parse error (`function arguments expected near 'and'`) because `:` always starts a method call.

## Test coverage

`tests/test_snippet_db.lua` covers class filtering, PvE/PvP category filtering, unique macro names (including the 16-character limit), body limits, multiline bodies and `{IF:...}` race expansion. `test_release_meta.lua` and `test_changelog_meta.lua` cover the release helpers.

## QA checklist

- [ ] Addon loads on Forever (`Interface` 16001).
- [ ] `/snippets` opens the window when `ENABLED = true`.
- [ ] List matches the current character class.
- [ ] PvE filter shows `general` + `pve`; PvP filter shows `general` + `pvp`.
- [ ] Preview expands `{IF:...}` for the current race and drops unmatched branches.
- [ ] Preview shows single-line and multiline bodies.
- [ ] Hovering a list row with a `note` shows a description tooltip; empty notes show no tooltip.
- [ ] **Create Macro** creates a usable character macro and opens the Blizzard macro UI (character tab when configured).
- [ ] Snippets window has no bottom Close button; X / Escape still close it.
- [ ] Creating the same snippet twice gets a unique name suffix.
- [ ] In combat, creation fails with a clear status message.
- [ ] `ENABLED = false` disables slash/UI after `/reload`.
- [ ] Options -> AddOns -> Snippets shows name, version, help text, and Open Snippets.
