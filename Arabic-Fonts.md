# Arabic Fonts

Eight Quranic faces are bundled and chosen under Settings → Arabic text, each
listed beside a sample set in itself. `UthmanicHafs` is the default.

| Family | Label |
| --- | --- |
| `UthmanicHafs` | Uthmanic Hafs (KFGQPC) |
| `QpcHafs` | QPC Hafs |
| `AlMajeed` | Al Majeed |
| `AlMushaf` | Al Mushaf |
| `IndoPak` | AlQuran IndoPak |
| `AmiriQuran` | Amiri Quran |
| `Muhammadi` | Muhammadi |
| `PDMSSaleem` | PDMS Saleem |

## Why ayah medallions are font-pinned

Every bundled face covers the text itself, but they differ elsewhere, and one
of those differences is load-bearing: **several map U+0660–0669 to blank
glyphs**. Those codepoints are the ayah numbers, and `UthmanicHafs` draws them
as the ornamented mushaf medallions with the number already inside. So the
marker span is pinned to `medallionFontFamily` rather than the selected face —
otherwise picking PDMS Saleem or Al Majeed would make every ayah number vanish.

`ayahMarkerText` is therefore just the number in Arabic-Indic digits, with
nothing drawn around it. U+06DD (ARABIC END OF AYAH) would add a second, empty
circle beside the medallion — do not add it.

## Known cosmetic gaps

Both left to font fallback:

- Al Mushaf has no U+06E5 or U+06E9.
- AlQuran IndoPak draws U+06DF blank.

## Surah heading

The heading is ordinary Arabic text in the same face — `سُورَة` plus the surah
name, with the basmalah beneath it, taken verbatim from 1:1 so it sets
identically to the page.
