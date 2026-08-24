# Data and Licensing

## Bundled text

The bundled text is **Tanzil Quran Text (Uthmani, v1.1), CC BY 3.0**. Its
terms require:

- the source named and linked — the About page carries the credit, and
  `test/about_screen_test.dart` asserts it stays present
- the text shipped **unmodified** — re-run `scripts/sync-data.sh` for updates
  rather than editing chapter files by hand
- `TANZIL-LICENSE.txt` travelling with the data in `assets/qqldata/quran/`

## Application

Quran Reader itself is licensed **GPL-3.0-or-later**. Every source file starts
with `// SPDX-License-Identifier: GPL-3.0-or-later`.

## Privacy

No network access, accounts, or telemetry anywhere in the app.
