# Paper Mushaf Design

The app is themed to read like a printed mushaf: cream paper, sepia ink, and
antique-gold tooling. There are three themes — daylight paper, a warm "night
paper" dark scheme rather than blue-grey, and a true-black **OLED** variant
that saves power because black pixels are unlit. The palette and all three
`ThemeData`s live in `lib/src/mushaf/mushaf_theme.dart`.

The theme choice is an `AppTheme` (system / light / dark / OLED), not
Flutter's `ThemeMode`, which has no fourth value; `materialThemeMode` maps
OLED onto `ThemeMode.dark` and `MaterialApp.darkTheme` becomes the OLED theme.

Widgets never read the palette directly — they read the `ColorScheme` roles
the themes fill (gold is `primary`, ink `onSurface`, the page tint
`surfaceContainerHighest`, hairlines `dividerColor`), so a new theme only has
to exist in that one file to take effect everywhere.

## The page frame

The reader's page border — thin outer rule, heavier inner rule,
diamond-and-dot corners — is **painted**, not an asset
(`lib/src/mushaf/mushaf_frame.dart`), so it costs nothing to ship and scales
to any screen. It is fixed to the viewport rather than scrolling with the
text, like a real page border; keeping it outside the scroll view also means
the reading-mode paragraph measurements never have to know it exists.
`MushafFrame.contentInset` is the single number the text margins derive from.

## Shared vocabulary

The same double-rule and corner-diamond motif decorates:

- the surah heading's cartouche (`surah_title.dart`), with the name in gold ink
- the number medallions in the surah list (gilded diamonds)
- the ayah medallions, which stay font-drawn by `UthmanicHafs` — see
  [[Arabic Fonts]] for why they are never drawn in the selected face

English translations are set in the platform's generic serif (no bundled Latin
font); Arabic stays in the reader's chosen Quranic face. Normal-mode ayah
separators are short centred hairlines, not full-width dividers.
