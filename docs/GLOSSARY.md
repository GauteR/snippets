# Glossary — Snippets

Terms specific to the Snippets addon. Scope: **World of Warcraft: Forever** (`Interface: 16001`), not Classic Era or Retail. Generic Forever and packaging terms are in the collection-level glossary (`wow-addons/docs/GLOSSARY.md`).

Related: [`README.md`](../README.md), [`MACROS.md`](MACROS.md), [`forever-offgcd-research.md`](forever-offgcd-research.md).

---

## Data model

| Term | Meaning |
| --- | --- |
| **Snippet** | One registered macro entry: `id`, `name`, `icon`, `body`, `note`, `category`. Normalised by `Snippets.DB:Register`. |
| **Template** | The raw `body` of a snippet as written in a `Data/*.lua` file: may contain `{IF:...}` blocks and omits `#showtooltip`. Contrast with the expanded body. |
| **Expanded body** | A template after `{IF:...}` expansion, High off-GCD filtering and `#showtooltip` insertion (`Snippets:ExpandBodyForPlayer`). |
| **Registry** | `Snippets.DB.byClass`: a table of snippet lists keyed by class file token. |
| **Register** | `Snippets.DB:Register(classFile, snippet)`. Ignores calls without a string class token or a string `id`. |
| **`id`** | Unique snippet key within a class (for example `warrior_charge_intercept`). Used by Maintain to find the template again. |
| **`name`** | Macro name shown in the list and passed to `CreateMacro`. Falls back to `id`. |
| **`icon`** | Icon token stored on the snippet; defaults to `INV_Misc_QuestionMark`. The created macro always uses the `?` icon (see Create flow). |
| **`note`** | Author note shown as a tooltip when hovering a list row. Empty notes show no tooltip. |
| **Class file** | Token returned by `UnitClass` (for example `WARRIOR`); the key snippets are registered under and filtered by. No spec filtering. |
| **Race file** | Token returned by `UnitRace` (for example `Scourge` for Undead). Uppercased before matching `{IF:...}` branches. |
| **`GetForClass`** | Returns a shallow copy of a class's snippet list. |
| **`GetById`** | Looks up one snippet by class file and `id`. |

---

## Data files

| Term | Meaning |
| --- | --- |
| **`Data/<CLASS>.lua`** | Per-class template file: `WARRIOR`, `PALADIN`, `HUNTER`, `ROGUE`, `PRIEST`, `SHAMAN`, `MAGE`, `WARLOCK`, `DRUID`. Loaded after `SHARED.lua` and `GENERAL.lua`. |
| **`Data/GENERAL.lua`** | Registers shared templates (for example `general_trinket_racial`) onto every class via a local `registerAll`. |
| **`Data/SHARED.lua`** | `Snippets.Shared`: reusable fragments and helpers (`TRINKETS`, `RACIAL_BURST_IF`, `RACIAL_DEFENSIVE_IF`, `join`, `withBurstPrefix`, `withRacialBurst`). Must load before the other Data files. |
| **Load order** | TOC order: `Config`, `Locale/enUS`, `SnippetDB`, `Data/SHARED`, `Data/GENERAL`, class files, `Core`, `UI/Window`, `UI/Options`. |
| **`S.join`** | Joins non-empty fragments with newlines, trimming leading and trailing newlines from each part. |

---

## Categories and filters

| Term | Meaning |
| --- | --- |
| **Category** | Snippet field: `general` (default), `pve` or `pvp`. Unknown or empty values normalise to `general`. |
| **`general`** | Visible under both the PvE and PvP filters. |
| **Filter mode** | Active list filter, `"pve"` or `"pvp"`. Starts at `Config.DEFAULT_FILTER`. Invalid values fall back to `pve`. |
| **`MatchesFilter`** | `general` matches any filter; `pve` and `pvp` match only themselves. |
| **PvE / PvP buttons** | Filter buttons at the top of the window. The inactive one is dimmed. |

---

## Template syntax and expansion

| Term | Meaning |
| --- | --- |
| **`{IF:...}`** | Race conditional block: `{IF:DWARF=/cast Stoneform\|ORC=/cast Blood Fury}`. Branches are separated by `\|`, each as `RACE=text`. The branch matching the character's race file is substituted. |
| **No-match behaviour** | If no branch matches, the whole block expands to an empty string and the resulting blank lines are removed. |
| **`\n` in a branch** | A literal backslash-n inside a branch value becomes a line break on expansion. |
| **Race expansion** | `Snippets.DB:ExpandConditionals(body, raceFile)`. Applied in preview and at create time. |
| **`RACIAL_BURST_IF`** | Shared `{IF:...}` with Blood Fury (Orc), Berserking (Troll), Eureka! (Gnome) and Elune's Light (Night Elf). |
| **`RACIAL_DEFENSIVE_IF`** | Shared pair of `{IF:...}` blocks with utility racials (Stoneform, Escape Artist, Will of the Forsaken, Shadowmeld, Will to Survive, War Stomp, Shatter Curse, Walk on Air, plus Perception, Read Ley Line, Skysight). Two blocks so races with two actives expand both. The `HIGHORDER` and `WINDSHAPER` tokens are Unverified. |
| **Burst prefix** | `S.withBurstPrefix(body)`: trinkets, then `RACIAL_BURST_IF`, then the body. Used by damage openers and heal sequences. |
| **Racial burst** | `S.withRacialBurst(body)`: `RACIAL_BURST_IF` then the body, without trinkets. |
| **Shared fragment** | Any reusable string or helper in `Snippets.Shared`. |
| **`#showtooltip` insertion** | `EnsureShowTooltip` strips existing `#showtooltip` lines and prepends one. Data bodies omit it. |
| **Bare `#showtooltip`** | Used when the macro is a `/castsequence`, or the first `/cast` or `/use` line has `;` or `[mod:`, so no wrong primary icon is chosen. |
| **Primary spell** | The first `/cast` or `/use` spell that is not a High off-GCD prefix. It is named in `#showtooltip <spell>`. Bare numbers (trinket slots) are skipped. |
| **Castsequence template** | A snippet whose body uses `/castsequence` with a `reset=` condition. Listed in the Cast sequences table of `MACROS.md`. |

---

## Off-GCD classification

| Term | Meaning |
| --- | --- |
| **Off-GCD** | An action that does not start the global cooldown, so it can share a press with a normal cast. Rule: one press = one GCD. |
| **High** | Confidence level: documented for Forever macros or shown with `GCD: 0 seconds` on Wowhead Forever. Only High prefixes are stacked in templates. |
| **Unverified** | Plausible or Classic-legacy guess; must be checked on Forever. Never treated as a free prefix. Examples named in `MACROS.md`: Divine Favor, Cold Blood, Arcane Power. |
| **High off-GCD cast** | A spell in the `TOOLTIP_SKIP_CASTS` set: Blood Fury, Berserking, Eureka!, Elune's Light, Bloodrage, Presence of Mind, Inner Focus, Nature's Swiftness, Fel Domination. Checked by `IsHighOffGcdCast`. |
| **Elune's Light exception** | Included in the High set and in `RACIAL_BURST_IF`, but the research doc lists its GCD as Unverified. |
| **Free cooldown first** | Macro pattern: place the off-GCD action on the first line and the GCD spell last. |
| **`FilterUnknownOffGcdCasts`** | Drops `/cast` lines of High off-GCD spells the player does not know. With no `isKnown` function, nothing is dropped. |
| **`PlayerKnowsSpell`** | Core helper using `GetSpellInfo`, `IsSpellKnown` and `IsPlayerSpell`. Returns true when those APIs are absent (unit tests). |
| **Trinket lines** | `/use 13` and `/use 14`. Rated High and never filtered by the known-spell gate. |

---

## Create flow

| Term | Meaning |
| --- | --- |
| **Preview pane** | Editable box showing the expanded body of the selected snippet. |
| **Canonical preview** | The expanded text stored when a row is selected. Maintain stays available only while the preview equals it. |
| **Preview to create** | Select a snippet, preview (race expansion applied), optionally edit, then **Create Macro**. Without Maintain the preview text is the source; with Maintain the raw template is the source. Either goes through the expand, filter and `#showtooltip` pipeline. |
| **Create Macro** | Button calling `Snippets:CreateMacroFromSnippet`: runs `CreateMacro` and opens the Blizzard macro frame (character tab when `PER_CHARACTER`). |
| **`?` icon** | `INV_Misc_QuestionMark` is used at creation so the action bar follows `#showtooltip`. |
| **Unique name** | `MakeUniqueMacroName` truncates to 16 characters and adds a numeric suffix starting at 2 (`Charge`, `Charge 2`). |
| **Combat guard** | Creation fails in combat (`InCombatLockdown`) with the status message `ERR_IN_COMBAT`. |
| **Status line** | Text beside the Create button for results and errors. |

---

## Maintain mode

| Term | Meaning |
| --- | --- |
| **Maintain** | Checkbox. Opts the created macro into automatic re-sync from its raw template. The body is overwritten on purpose via `EditMacro`. |
| **Maintained entry** | Record in `SnippetsDB.maintained[macroName]`: `snippetId`, `classFile`, `perCharacter`. |
| **`SnippetsDB`** | Per-character SavedVariables table (`## SavedVariablesPerCharacter`). Holds only the Maintain opt-in list, not templates. Forever may not load it after a cold start. |
| **Re-sync triggers** | `PLAYER_LOGIN`, `SPELLS_CHANGED` (throttled to 0.5 s) and `PLAYER_REGEN_ENABLED` when a pass was deferred. |
| **`_maintainPending`** | Flag set when a maintain pass is deferred by combat or throttling. |
| **Stale entry** | A maintained entry whose macro name no longer exists. It is removed during maintain. |
| **Maintain availability** | Checkbox is disabled when `MAINTAIN_ENABLED` is false or the preview was edited. |

---

## Macro limits

| Term | Meaning |
| --- | --- |
| **Body limit** | 255 characters (`MAX_BODY_LENGTH`), newlines and the inserted `#showtooltip` line included. `ClampBody` truncates; create and maintain reject longer bodies. |
| **Name limit** | 16 characters (`MAX_NAME_LENGTH`). |
| **Account macros** | Slots 1 to `MAX_ACCOUNT_MACROS` (falls back to 120 in the code). Used when `PER_CHARACTER` is false. |
| **Character macros** | Slots from 121 upward. Used when `PER_CHARACTER` is true. |
| **Slots full** | `CreateMacro` returned no id (`ERR_SLOTS_FULL`). |

---

## Config feature flags

| Term | Meaning |
| --- | --- |
| **`ENABLED`** | Master flag. `false` disables slash command and UI after `/reload`. |
| **`MAINTAIN_ENABLED`** | Flag for the Maintain checkbox and template re-sync. |
| **`PER_CHARACTER`** | `true` = character macros; `false` = general account macros. |
| **`DEFAULT_FILTER`** | Initial filter, `"pve"` or `"pvp"`. |
| **`VERSION`** | Fallback version shown in Options when the TOC placeholder is not yet replaced. |
| **`SLASH_COMMAND`** | Slash command string read at login. |

---

## Slash commands and UI

| Term | Meaning |
| --- | --- |
| **`/snippets`** | Toggles the Snippets window. When `ENABLED` is false it prints a disabled message. |
| **Snippets window** | `SnippetsFrame`, built on `BasicFrameTemplateWithInset`. Closes with X or Escape (`UISpecialFrames`); no bottom Close button. |
| **Class / Race label** | Header showing the current class and race file tokens. |
| **List row** | Scrollable row per snippet; click selects, hover shows the `note` tooltip. |
| **Options panel** | Settings canvas category under Options, AddOns, Snippets. Shows version, help text and an **Open Snippets** button. |
| **`Snippets:T(key, ...)`** | Locale lookup. Strings live in `Locale/enUS.lua`; spell names in Data stay as Forever English names. |

---

## Tests

| Term | Meaning |
| --- | --- |
| **Pure Lua tests** | Run outside the client with `lua tests/test_snippet_db.lua`. They `dofile` `Config.lua`, `SnippetDB.lua` and the Data files, never the UI. |
| **Assertion helpers** | `assert_eq` and `assert_true` print `PASS:` or `FAIL:` lines and count failures. |
| **Covered areas** | Class and category filtering, unique names and the 16-character limit, 255-character clamp, multiline bodies, `{IF:...}` expansion, `EnsureShowTooltip`, `FilterUnknownOffGcdCasts` and curing templates from Data files. |
| **Release tests** | `tests/test_release_meta.lua` and `tests/test_changelog_meta.lua` cover the tag/zip naming and changelog helpers in `scripts/`. |
