# InfiniScribe
InfiniScribe is InfiniForge's independent document viewer/editor for supported text, ebook, and
document formats. Editing and format coverage vary by reader. See the [application scope and
implementation status](docs/APPLICATION.md).

Independent Android document viewer/editor and ebook reader. Application ID:
`com.infiniscribe`; Android 8.0 (API 26) or newer. Supports text and syntax-aware
editing, Markdown/HTML, CSV/workbooks, PDF, EPUB, supported legacy MindNode Touch
mind maps, and font preview through this application's viewer modules and the
optional backends in `libinfiniscribe`. The shared image viewer is supplied by
`libinfiniui`; document UI lives in this application's modules.

External files are selected through libinfiniselect and opened as Android content
references. Infinifolder supplies advanced remote/container storage when installed.
Without it, libinfiniselect provides local selection and its SAF fallback. No
remote clients, torrent engine, mounted filesystems, libinfinistore or
libinfinivault are bundled in this app.
Standard ZIP expansion needed by document formats belongs to document processing.

See [InfiniScribe architecture](docs/architecture.md), [storage integration](docs/storage.md),
and the [documentation index](docs/README.md) for app-owned boundaries and format
coverage. Infinifolder is an optional provider companion. File selection, source
resolution, grants, and save destinations use `libinfiniselect`.

Version 0.1.1 pins the corrected libinfiniselect result handoff: the internal
picker keeps grants already held by this application and excludes ungranted
canonical references from ClipData. Source resolution and format probing run
on a worker; failed access reports the provider error and returns to the picker.
Remote sources require the current InfiniFolder storage service as well as the
updated client. Build/unit checks are separate from device acceptance.

The 0.1.1 Android build passed `./build.sh --console=plain` on Termux with all
20 application unit tests passing. The packaged manifest reports version code 2.
Device reproduction of the picker/crash path remains unverified in this checkout.

## Build script

`./build.sh` builds the debug APK and runs the application's JVM unit tests.
It fetches only the pinned library closure before invoking this checkout's Gradle wrapper.
Additional Gradle arguments are forwarded unchanged, for example `--max-workers=1` or `-PtargetAbi=arm64-v8a`.

## Fresh checkout build

Install JDK 17 or 21, Python 3, Android SDK platform 36, build tools 35.0.0,
NDK 27.2.12479018 and CMake 3.22.1. Set `ANDROID_HOME`, or set `sdk.dir` in
this checkout's untracked `local.properties`.

```sh
git clone https://github.com/infiniforge/infiniscribe.git
cd infiniscribe
./build.sh --max-workers=1 --console=plain
```

The APK is `build/outputs/apk/debug/InfiniScribe-debug.apk` and `build.sh` copies it
to `InfiniScribe-debug.apk` at this repository's root. Add
`-PtargetAbi=arm64-v8a` to restrict application packaging. Gradle 9.7.1 and its
checksum are pinned in the wrapper. The complete source-dependency closure is
pinned in `dependencies.lock.json`; the bootstrap fetches only those libraries
inside `libraries/`. No parent or sibling checkout is consulted.
The flattened app pins choose one exact revision for each shared library and
verify that it descends from every library's declared dependency commit.

On Termux, install JDK, Python, clang and aapt2. The build script configures native aapt2 automatically; direct Gradle calls need
`android.aapt2FromMavenOverride` set to the installed executable.
The MOBI JNI bridge uses the Termux toolchain there and the pinned NDK elsewhere.

Shared UI/theme/icon code has one source owner in libinfiniui. The document library
contains processing backends; libinfinisound supplies the existing soundbank text
inspection used by the text viewer. It does not add the media-player application
or Android playback module. Every dependency's responsibility and public interface
are documented in its own repository.

Unit tests and compilation do not establish Android grant, rendering or lifecycle
correctness on a device. This README and the app-owned guides record the tested
checks and remaining device acceptance. Original code is licensed under MIT; see
LICENSE.md. Preserve bundled third-party notices and component terms when distributing the APK.

## Build environment discovery

`./build.sh` honors `ANDROID_HOME`, `ANDROID_SDK_ROOT` or this checkout's `local.properties`. With none configured, it discovers an installed SDK in `~/android-sdk`, `~/Android/Sdk` or `~/Library/Android/sdk`, and reports a clear error if absent. It does not install an SDK or write local configuration. On Termux it passes the installed native `aapt2` explicitly and defaults arm64 packaging to `arm64-v8a`; explicit Gradle arguments can override that default. Direct `./gradlew` invocation still requires SDK/tool configuration.

Run `python3 scripts/test-android-build-env.py` for the build entry point's isolated regression checks.

## Android verification checkpoint

On 2026-11-11, implementation commit `9f0ee73` produced its debug APK and passed 17 unit tests in the user's independent Termux checkout. `./build.sh --max-workers=1 --console=plain` ran with SDK environment variables unset and no local.properties, plus a guard rejecting project/source roots outside that checkout. The 11 build-environment regression checks also passed. APK inspection confirmed no media-player application or advanced Folder storage implementation. Device rendering/grants/lifecycle validation remains separate; Ubuntu testing and other platform ports are deferred.

## Shared image rendering update

The pinned Canvas decoder supports Infini SVG palette-cycling metadata directly, alongside existing indexed IFF animation. Its scheduler is now shared by UI image presentation and skin artwork; Scribe still does not include the Media application or its theme assets.

The shared rendering update at a51efa5 passed all 17 app tests and 11 build-environment checks in the independent checkout using build.sh without SDK variables or local.properties, with the source-root guard and library pin verification enabled. The debug APK was produced successfully. This verifies compilation/package compatibility; visible image animation remains a device acceptance check.

The SVG cycling performance update uses cached palette rasters for flat indexed artwork and frame deadlines for image playback. Animated gradient stops retain their vector fallback; mixed raster edges can have small color approximation differences. No Media application or theme assets are included.

The final shared SVG/first-frame update at 339e95b passed all 17 app tests and 11 environment checks in the independent checkout, with the source-root guard and pin verification enabled.

## Static SVG / saved-default follow-up

The updated Canvas/UI pins remove experimental SVG color cycling while preserving ordinary still SVG/SVGZ and IFF animation. Explicit type-wide external-app choices now replace same-MIME extension defaults. Implementation 6ac4aea passed the independent build.sh run with 17 tests and 11 environment cases, no SDK environment variables/local.properties, source-root guards and source-pin checks. The APK contains no SVG cycling implementation. No storage/backend or application dependency was added; visible Activity behavior remains separate device acceptance.

## Authoring thumbnails and image-order follow-up

Implementation 746855b passed this checkout's independent build.sh with 17 unit tests and 11 environment cases, source guards and source-pin checks. Canvas/Core preserve ORA/KRA/SVGZ identities and PostScript thumbnail aliases. Shared image UI consumes an optional app-private displayed-order snapshot; external-app launches retain their own navigation context. The fallback list has stable name order. No Folder backend or application dependency was added; visible navigation remains handset acceptance.

Debug builds share [standard screenshot/log export actions](docs/debug-actions.md).
