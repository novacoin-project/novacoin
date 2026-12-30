# NovaCoin Android Build Progress

## Current status
The `android-build` branch contains uncommitted Android portability changes. ARM64 and x86_64 APKs have now been built. The x86_64 APK was signed with a local debug key, installed, and launched successfully on the Windows Android emulator; no crash was observed in the initial logcat sample. The ARM64 APK was manually installed and launched successfully on a Xiaomi Mi 6 running Android 9. A Qt MIME-data warning remains to investigate separately.

## Architecture
- Native application: Qt 5 Widgets shared library packaged with `androiddeployqt`/Gradle.
- Android API: native API 21, compile SDK 31, target SDK 30.
- Current emulator: Windows AVD `NovaCoin_API30`, Android 11/API 30, ABI `x86_64`.
- Existing device build: ARM64 (`arm64-v8a`), intended for the Xiaomi Mi 6.
- New build: x86_64 Qt toolchain at `/opt/novacoin-deps/qt-5.15-android-x86_64`.

## Completed
- Inspected repository and Git branches.
- Prepared WSL2 Ubuntu 22.04 Android build environment.
- Built ARM64 Android dependencies and Qt 5.15.19.
- Added Android-specific CMake and API compatibility handling in `CMakeLists.txt` and `src/net.cpp`.
- Produced and inspected the ARM64 APK at `D:/Projects/novacoin/novacoin-qt.apk`.
- Repaired and booted the Windows x86_64 emulator; ADB reports `emulator-5554 device`, boot complete, ABI `x86_64`.
- Confirmed the ARM64 APK fails on the x86_64 emulator with `INSTALL_FAILED_NO_MATCHING_ABIS`.
- Configured and built Qt 5.15.19 for Android x86_64; x86_64 Qt libraries are installed under `/opt/novacoin-deps/qt-5.15-android-x86_64`.
- Built x86_64 OpenSSL static libraries and headers under `/opt/novacoin-deps/x86_64-linux-android`.
- Built x86_64 liboqs with Falcon-512 support and installed its CMake package under `/opt/novacoin-deps/x86_64-linux-android`.
- Updated `src/falconkey.h` to include liboqs's Falcon-specific public header; current liboqs keeps the Falcon size macros in `sig_falcon.h` rather than exposing them through `oqs.h` alone.
- Built and installed x86_64 Boost 1.84.0 static libraries (system, filesystem, program_options, thread, chrono) under `/opt/novacoin-deps/x86_64-linux-android` using the Android NDK clang++ toolchain.
- Built and installed x86_64 Berkeley DB 18.1.40 C/C++ static libraries and headers under `/opt/novacoin-deps/x86_64-linux-android` using the Android NDK clang/clang++ toolchain.
- Completed x86_64 NovaCoin compilation through all 89 build steps; final linking exposed that the Berkeley DB static C++ archive was built without position-independent code.
- Rebuilt x86_64 Berkeley DB C/C++ static libraries with `-fPIC` and reinstalled them into `/opt/novacoin-deps/x86_64-linux-android`.
- Linked the x86_64 NovaCoin shared library successfully at `/opt/novacoin-build-x86_64/android-build/libs/x86_64/libnovacoin-qt_x86_64.so`.
- Started x86_64 CMake configuration; Qt Linguist/QML packaging from the custom Qt install was incomplete, so unused `Qml` was removed from the required Qt components in `CMakeLists.txt`.
- Generated and packaged the x86_64 APK with `androiddeployqt`/Gradle; the unsigned artifact is `novacoin-qt-x86_64-unsigned.apk` and contains `lib/x86_64/libnovacoin-qt_x86_64.so` plus matching Qt libraries.
- Added reproducible Android build and packaging instructions in `doc/build-android.md`, including ABI-specific dependencies, PIC requirements, deployment settings, emulator validation, and ARM64 device validation.
- Signed the x86_64 APK with a local debug keystore as `D:/Projects/novacoin/novacoin-qt-x86_64-debug.apk`, installed it on `emulator-5554`, launched package `org.qtproject.example.novacoin_qt`, and confirmed the activity was displayed without fatal startup errors in logcat.
- User manually installed and tested `D:/Projects/novacoin/novacoin-qt.apk` on a Xiaomi Mi 6; the ARM64 application launched successfully and the device test passed.

## Remaining checklist
- [x] Rebuild Berkeley DB x86_64 C/C++ static libraries with `CFLAGS`/`CXXFLAGS` including `-fPIC`, reinstall them, and relink NovaCoin.
- [x] Build x86_64-compatible native dependencies (LevelDB, IXWebSocket, libqrencode as required; these are built by NovaCoin's CMake project).
- [x] Configure and build NovaCoin with `ANDROID_ABI=x86_64` against the x86_64 Qt/dependency prefix.
- [x] Package and verify the x86_64 APK; copied unsigned artifact to `D:/Projects/novacoin/novacoin-qt-x86_64-unsigned.apk` and verified `lib/x86_64` contents.
- [x] Install and launch the x86_64 APK on `NovaCoin_API30`; collect initial logcat/runtime results.
- [x] Connect and test the ARM64 APK on Xiaomi Mi 6 / Android 9 (manual user test passed).
- [x] Add/update `doc/build-android.md` with reproducible English build instructions.
- [x] Add `doc/build-android-ru.md` with the corresponding Russian build instructions.
- [x] Commit Android build support separately from future UI/appearance changes (`587f08d0`, `Add Android build support and documentation`).

## Known issues and decisions
- The current x86_64 liboqs install stores Falcon-512 size macros in `oqs/sig_falcon.h`; `src/falconkey.h` now includes that header explicitly. The algorithm constants remain unchanged, preserving the existing serialized key sizes.
- Qt x86_64 installation lacks the QML module libraries; NovaCoin does not reference QML targets, so the top-level `find_package(Qt5 ...)` no longer requests `Qml`.
- Berkeley DB x86_64 was configured with `--host=x86_64-linux-android`, static libraries, and C++ support; executable utility targets were produced but are not intended for the APK. The first build used `CFLAGS='-O3'` without `-fPIC`, causing `R_X86_64_PC32` relocation errors; rebuilding with `-fPIC` fixed the link.
- The generated deployment settings initially had an empty architecture map and pointed `sdk` at the NDK. For packaging, the x86_64 architecture entry was added and the SDK path corrected to `/opt/android/sdk`; this was a generated build artifact, not a repository source change.
- The first APK was unsigned and Android rejected it with `INSTALL_PARSE_FAILED_NO_CERTIFICATES`; signing with the local debug keystore resolved installation. The APK is for local validation only, not release distribution.
- Initial emulator logcat shows Qt warning `QMimeDatabase: Error loading internal MIME data` / premature end of XML; the app activity still displayed and no fatal exception appeared in the sampled logs.
- Boost x86_64 was built with B2 toolset `gcc-android`, pointing to NDK `x86_64-linux-android21-clang++`; the generated static archives are Android-targeted despite the toolset label.
- Do not attempt to install the ARM64 APK on the x86_64 emulator.
- Changing only `ANDROID_ABI` is insufficient; every native dependency and Qt library must match x86_64.
- The Windows emulator requires an explicit system image path: `-sysdir D:\Android\Sdk\system-images\android-30\default\x86_64`.
- The old Windows Android tooling directories are not trusted; WSL2 is the build environment.
- The focused Android source diff is small when ignoring line-ending normalization: `CMakeLists.txt` has 17 added/5 removed lines, `src/falconkey.h` adds one include, and `src/net.cpp` has one guarded compatibility change. The apparent large raw diff is due to existing CRLF/LF normalization.
- The current Git worktree also contains many pre-existing modifications outside the focused Android changes; these must not be mixed into the Android infrastructure commit.
- `PROGRESS.md` is maintained in the NovaCoin repository root as the project status record.
- ARM64 runtime validation is confirmed by the user's manual Xiaomi Mi 6 test; no device-side logs were collected by the build environment.
- Build documentation is available in English at `doc/build-android.md` and Russian at `doc/build-android-ru.md`; both describe the verified WSL2, x86_64 emulator, and generic Android device workflows, including Android 5.0/API 21 minimum, 64-bit ABI requirements, and minimum memory/storage guidance.
- Repository review completed for the focused Android infrastructure set: `CMakeLists.txt`, `src/falconkey.h`, `src/net.cpp`, `doc/build-android.md`, `doc/build-android-ru.md`, and `PROGRESS.md`. Numerous other worktree changes and generated APK/log artifacts remain unrelated and must not be included in the infrastructure commit.
- Android infrastructure was committed separately as `587f08d0` (`Add Android build support and documentation`). UI changes and unrelated generated artifacts remain outside that commit.
