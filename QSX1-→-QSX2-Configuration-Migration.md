# QSX1 → QSX2 Configuration Migration

QSX2 does not automatically import the QSX1 `tcmatch.ini`. The configuration model has changed between the two versions: some settings map directly, others have been renamed or redesigned, and some no longer have a direct equivalent.

To migrate a configuration, identify the settings that differ from the QSX1 defaults and migrate those individually. Many default values already correspond to the QSX2 defaults.

This page explains where to find the corresponding settings in QSX2.

**Note:** The example below contains only QSX1 default values. No custom configuration needs to be migrated in this particular case.

## QSX1 default configuration

```ini
[general]
simple_search_activate_char=
regex_search_activate_char=?
leven_search_activate_char=<
srch_activate_char=*
preset_activate_char=>
simple_search_match_beginning_activate_char=^
and_separator_char=" "
or_separator_char=|
wdx_separator_char=/
negate_char=!
case_sensitive=0
allow_empty_result=1
filter_files_and_folders=3
match_beginning=0
use_pinyin=0
use_korean=0

[wdx]
debug_output=1
wdx_cache=1000

[gui]
override_search=1
invert_result=0
one_line_gui=1
show_presets=0
```

## Configuration mapping

| QSX1 Location | QSX2 Location | Notes |
|---|---|---|
| `[general]` → `simple_search_activate_char` | Settings → Search mode characters → Character for standard search (`=`) | **Changed:** QSX1 had no activation character by default; QSX2 uses `=`. Since Standard Search is the default mode, this character is normally optional. |
| `[general]` → `regex_search_activate_char` | Settings → Search mode characters → Character for regex search (`?`) | **Same:** `?` is the default. |
| `[general]` → `leven_search_activate_char` | Settings → Search mode characters → Character for fuzzy search (`<`) | **Same:** `<` is the default. |
| `[general]` → `srch_activate_char` | Settings → Search mode characters → Character for sequence search (`*`) | **Same:** `*` is the default. |
| `[general]` → `preset_activate_char` | — | **No direct equivalent:** QSX2 uses [Text Replacements / Templates](https://github.com/SamuelPlentz/QSX2#templates) instead of the QSX1 preset mechanism. |
| `[general]` → `simple_search_match_beginning_activate_char` | Settings → Search control characters → Character to force match at start of text (`^`) | **Same:** `^` is the default. It is now a modifier that can be applied to individual conditions. |
| `[general]` → `and_separator_char` | Settings → Search control characters → Character for AND operator (space) | **Same:** Space is the default. |
| `[general]` → `or_separator_char` | Settings → Search control characters → Character for global OR operator | **Same:** Pipe is the default. |
| `[general]` → `wdx_separator_char` | Settings → Search control characters → Character for metadata (`@`) | **Changed:** QSX1 used `/` to invoke WDX metadata. QSX2 uses `@` for metadata; `/` is now the local OR operator. See [Metadata](https://github.com/SamuelPlentz/QSX2#metadata). |
| `[general]` → `negate_char` | Settings → Search control characters → Character for negation (`!`) | **Same:** `!` is the default. It is now a modifier for individual conditions. |
| `[general]` → `case_sensitive` | Settings → Search behavior → Case sensitive by default | **Same behavior:** `0` = disabled. |
| `[general]` → `allow_empty_result` | Settings → Search behavior → Forces Total Commander to continue transmitting the search filter, even if intermediate states temporarily lead to 0 matches | **Same behavior:** `1` = enabled. This is now an expert setting. |
| `[general]` → `filter_files_and_folders` | — | **No direct equivalent required for the default value `3`** (files and folders). Use the `@attr` [Metadata Tag](https://github.com/SamuelPlentz/QSX2#metadata) for explicit file-attribute filtering. |
| `[general]` → `match_beginning` | Settings → Search behavior → Force match at start of text or word (`^`) for the first search term by default | **Same behavior:** `0` = disabled. |
| `[general]` → `use_pinyin` | Settings → Text Replacements → Enable PinYin search | **Same behavior:** `0` = disabled. |
| `[general]` → `use_korean` | Settings → Text Replacements → Enable Hangul search | **Same behavior:** `0` = disabled. |
| `[wdx]` → `wdx_cache` | Settings → Performance, Caching & Diagnostics → Metadata Cache → Metadata Cache - Limit for cache entries | **Changed:** QSX2 uses a general metadata cache instead of the QSX1 WDX cache. Select `Use fixed limit for cache entries` and set the limit to `1000`. |
| `[wdx]` → `debug_output` | Settings → Performance, Caching & Diagnostics → Internal logging verbosity (Log level) | **Changed:** QSX2 uses configurable logging levels instead of the QSX1 debug flag. Choose the appropriate level for your diagnostic needs. |
| `[gui]` → `one_line_gui` | Settings → Search Assistant Window | **No direct equivalent:** QSX2 uses a different Search Assistant UI. |
| `[gui]` → `show_presets` | Settings → Content and order of the Search Assistant → Text replacements | **Changed:** The QSX1 preset display no longer exists. QSX2 provides [text replacements / templates](https://github.com/SamuelPlentz/QSX2#templates) instead. |
| `[gui]` → `override_search` | Settings → Content and order of the Search Assistant → Quick access | **Changed:** QSX1 used this GUI option to select the current search mode. QSX2 provides direct search options through the Search Assistant's Quick access section. |
| `[gui]` → `invert_result` | — | **No direct equivalent:** QSX2 has no global result inversion option. Individual conditions can be negated using `!`. |

## Individual migration help

If you have a custom QSX1 `tcmatch.ini` and cannot find the corresponding QSX2 settings, post the file in the [Total Commander forum](https://www.ghisler.ch/board/viewtopic.php?t=88089) for help with the migration.