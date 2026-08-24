# Building

The Rust library is *not* vendored as source — it is built from a QQ-Lang
checkout and only the binaries land here.

```sh
scripts/build-native.sh    # libqql for Linux + Android (iOS needs macOS)
scripts/sync-data.sh       # refresh the bundled Quran JSON
flutter pub get
flutter analyze            # must stay clean (flutter_lints 6.x)
flutter test               # full suite, no native library needed
flutter run                # needs the native artifact for your platform first
```

Set `QQL_DIR` if your QQ-Lang checkout is not at `~/Projects/QQ Lang`.
After `scripts/sync-data.sh`, bump `_dataVersion` in
`lib/src/data/quran_repository.dart` or existing installs keep their stale
copy.

## Native artifacts

| Platform | Path |
| --- | --- |
| Linux | `linux/lib/libqql.so` (installed into the bundle's `lib/`, found via rpath) |
| Android | `android/app/src/main/jniLibs/{arm64-v8a,armeabi-v7a,x86_64}/libqql.so` |
| iOS | `ios/Frameworks/libqql.a`, statically linked with `-force_load` |

## Platform status

| Platform | State |
| --- | --- |
| Linux | Built and run |
| Android | APK builds with all three ABIs; not yet run on a device |
| iOS | Not built — requires macOS with Xcode |

iOS forbids `dlopen` of a private dylib, so the binding resolves symbols with
`DynamicLibrary.process()` and expects `libqql.a` linked into the Runner
target with `-force_load`. `scripts/build-native.sh` produces that archive
when run on macOS; the Xcode target still has to be wired up by hand once.

## Launcher icons

`icon.png` at the repo root is the source (1043×1081, rounded corners and
transparency baked in). Two variants are derived into `assets/icon/`: a
squared `icon.png` (scaled, not distorted) and an alpha-free `icon_ios.png`
whose corner fill replicates each row's edge colour outward.

Regenerate the platform icons after changing either:

```sh
dart run flutter_launcher_icons
```

**Android** — adaptive icon, full-bleed foreground over a **transparent**
background (`assets/icon/icon_transparent.png`). The generated `ic_launcher.xml`
already insets the foreground by 16% onto the 72dp safe zone; do not pre-inset
the source. The background must stay transparent: the artwork is a
self-contained badge with its own rounded corners, a solid background layer
paints behind those corners, and the adaptive icon always wins on Android 8+,
so the icon would lose its shape and read as a plain filled tile.

**Linux** — `flutter_launcher_icons` has no Linux target; `my_application.cc`
sets the GTK window icon from the copy CMake installs at `data/icon.png`. For
a dock entry, install `linux/packaging/quran-reader.desktop` and the icon into
the hicolor theme.

## Releasing

Pushing a version tag runs `.github/workflows/release.yml`:

```sh
git tag v1.2.0 && git push origin v1.2.0
```

The workflow checks out the public QQ-Lang repo, builds libqql for Linux and
Android with `scripts/build-native.sh`, runs `flutter analyze` + tests, then
attaches to the tag's GitHub Release:

- split-per-ABI APKs (`arm64-v8a` covers almost every current phone)
- a Linux x86-64 tarball

The version number comes from the tag, not pubspec. APKs are signed with the
debug key until a release signing config is added, so Android may warn about
an unknown developer on install.
