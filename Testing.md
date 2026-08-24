# Testing

`flutter test` runs everything — around 40 tests, no native library needed.
Tests deliberately avoid QQL: anything needing the native library is not
unit-tested.

| File | Concern |
| --- | --- |
| `test/tajwid_test.dart` | Pure-Dart rule tests against real Tanzil orthography; the boundary-blind idgham case is explicitly pinned |
| `test/settings_test.dart` | Persistence via `SharedPreferences.setMockInitialValues` |
| `test/reading_position_test.dart` | The position store, same mocking |
| `test/surah_heading_test.dart` | Widget test; the basmalah string must match 1:1 of the bundled text exactly |
| `test/about_screen_test.dart` | Asserts the Tanzil attribution is present — a CC BY 3.0 licence obligation, not decoration |

When testing widgets that read settings, pump them inside a `SettingsScope`
with a `SettingsController` loaded from mocked preferences.

`flutter analyze` must stay clean — stock `flutter_lints` 6.x, no custom
rules.
