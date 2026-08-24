# Quran Reader

A Flutter app for reading the Quran, built on [QQ-Lang](https://github.com/mazhar266/QQ-Lang).
Every ayah on screen comes from a QQL query (`Q:<surah>`) resolved by a native
Rust library over FFI — the app holds no scripture of its own.

- Application ID / namespace: `fi.mazhar.quran.reader`
- License: GPL-3.0-or-later
- Bundled text: Tanzil Quran Text (Uthmani, v1.1), CC BY 3.0

## Wiki pages

- [[Architecture]] — how QQL is wired in over FFI, data unpacking, repository layout
- [[Reading Modes]] — Reading vs Normal, and how resume/jump works in each
- [[Tajwid Engine]] — the pure-Dart rule engine and the Tanzil character inventory
- [[Arabic Fonts]] — the eight bundled faces and why ayah medallions are font-pinned
- [[Paper Mushaf Design]] — the cream/sepia/gold theme and the painted page frame
- [[Building]] — native artifacts, data sync, launcher icons, platform status
- [[Testing]] — what is tested, what is deliberately not, and why
- [[Data and Licensing]] — Tanzil CC BY 3.0 obligations

## Quick start

```sh
flutter pub get
scripts/build-native.sh   # builds libqql from a QQ-Lang checkout
flutter run
```

Set `QQL_DIR` if your QQ-Lang checkout is not at `~/Projects/QQ Lang`.
