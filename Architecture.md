# Architecture

## How QQL is wired in

QQL resolves queries against JSON files on a real filesystem path, but on
Android and iOS the bundled data lives inside the app package where no such
path exists. So:

1. The data is bundled under `assets/qqldata/`, mirroring QQ-Lang's `sources/`
   layout byte for byte — currently `quran/chapters/{n}.json`, which is what
   the resolver expects. That layout has changed before, so re-run
   `scripts/sync-data.sh` rather than copying by hand.
2. On first launch `QuranRepository` unpacks it into the app support
   directory, preserving that layout.
3. A native context is opened on the unpacked directory and reused for the
   life of the app.

Bump `_dataVersion` in `lib/src/data/quran_repository.dart` whenever the
bundled data changes, or existing installs keep their old copy. The dataset
has no `index.json`, so `scripts/sync-data.sh` derives
`assets/surah_index.json` from the chapter files.

`lib/src/qql/qql.dart` is vendored from QQ-Lang's `bindings/dart/qql.dart`.
The only change is how the library is located per platform; keep the C
signatures in sync with QQ-Lang's `include/qql.h`.

## FFI rules

- Native memory is manual: `Qql` holds a Rust context — call `dispose()`.
- String results are copied to Dart, then released with `qql_free_string`.
  Never free a native string any other way.
- The JSON contract: `"ok": false` errors become `QqlException`, and
  `executeJson` itself never throws them.

## Repository layout

| Path | Holds |
| --- | --- |
| `lib/main.dart` | Entry point; opens the repository once, wires the theme |
| `lib/src/qql/qql.dart` | Dart FFI binding to libqql (vendored) |
| `lib/src/data/` | `QuranRepository`, plain `Surah`/`Ayah` models, `ReadingPositionStore` |
| `lib/src/tajwid/` | Rule engine (pure Dart) + span styling |
| `lib/src/mushaf/` | Paper theme and the painted page frame |
| `lib/src/settings/` | `SettingsController` + `SettingsScope` |
| `lib/src/screens/` | Surah list, reader, heading, settings, about |
| `assets/qqldata/` | Tanzil text as `quran/chapters/{n}.json` + licence |
| `assets/fonts/` | Eight bundled Quranic typefaces |
| `scripts/` | `build-native.sh`, `sync-data.sh` |

## State management

Deliberately simple: `ChangeNotifier` + `InheritedNotifier` +
`AnimatedBuilder`. Do not add a state-management package.
