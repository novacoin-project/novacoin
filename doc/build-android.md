# Building NovaCoin for Android

This document describes the WSL2/Android build used for the NovaCoin Qt application. Build infrastructure changes should remain separate from later UI changes.

## Toolchain

The verified build uses:

- WSL2 Ubuntu 22.04
- Android NDK r21e: `/opt/android/ndk/android-ndk-r21e`
- Android SDK: `/opt/android/sdk`
- Android API 21 (Android 5.0) minimum, target SDK 30
- Qt 5.15.19 built for the selected ABI
- Supported device ABI: `arm64-v8a` for physical devices or `x86_64` for an emulator
- A 64-bit Android device with at least 2 GB of RAM and approximately 150 MB of free storage for installation
- CMake and Ninja

The x86_64 emulator uses Android API 30. Physical devices must use the `arm64-v8a` build. The application is intended for 64-bit Android devices running Android 5.0/API 21 or newer; devices with another ABI are not supported by the corresponding APK.

## Dependencies

Every native dependency and Qt library must use the same ABI as the NovaCoin build:

- OpenSSL
- liboqs with Falcon-512 enabled
- Boost 1.84.0
- Berkeley DB 18.1.40 with C++ support and `-fPIC`
- Bundled LevelDB, IXWebSocket, and libqrencode

For liboqs, verify that the installed `oqs/oqsconfig.h` defines `OQS_ENABLE_SIG_falcon_512`. NovaCoin includes `<oqs/sig_falcon.h>` because the Falcon size constants are declared there.

Berkeley DB static libraries are linked into the Android shared library and therefore must be compiled with both `CFLAGS='-O3 -fPIC'` and `CXXFLAGS='-O3 -fPIC'`.

## Configure and build

Set the dependency prefix and Qt directory for the selected ABI. The following example is for x86_64:

```bash
export NDK=/opt/android/ndk/android-ndk-r21e
export SDK=/opt/android/sdk
export DEPS=/opt/novacoin-deps/x86_64-linux-android
export QT=/opt/novacoin-deps/qt-5.15-android-x86_64
export PATH="$NDK/toolchains/llvm/prebuilt/linux-x86_64/bin:$SDK/platform-tools:$PATH"
export CC=x86_64-linux-android21-clang
export CXX=x86_64-linux-android21-clang++

cmake -S /mnt/d/Projects/novacoin -B /opt/novacoin-build-x86_64 -G Ninja \
  -DCMAKE_TOOLCHAIN_FILE="$NDK/build/cmake/android.toolchain.cmake" \
  -DANDROID_ABI=x86_64 \
  -DANDROID_PLATFORM=android-21 \
  -DANDROID_SDK="$SDK" \
  -DANDROID_SDK_BUILD_TOOLS_REVISION=30.0.3 \
  -DCMAKE_PREFIX_PATH="$QT;$DEPS" \
  -DQt5_DIR="$QT/lib/cmake/Qt5" \
  -DBoost_NO_BOOST_CMAKE=ON \
  -DBOOST_ROOT="$DEPS" \
  -DBoost_INCLUDE_DIR="$DEPS/include" \
  -DBoost_LIBRARY_DIR_RELEASE="$DEPS/lib" \
  -DBerkeleyDB_ROOT="$DEPS" \
  -DBerkeleyDB_INC="$DEPS/include" \
  -DBerkeleyDB_LIBS="$DEPS/lib" \
  -DOPENSSL_ROOT_DIR="$DEPS" \
  -DOPENSSL_INCLUDE_DIR="$DEPS/include" \
  -DOPENSSL_CRYPTO_LIBRARY="$DEPS/lib/libcrypto.a" \
  -DBoost_ATOMIC_LIBRARY_RELEASE="$DEPS/lib/libboost_atomic.a" \
  -DBoost_CHRONO_LIBRARY_RELEASE="$DEPS/lib/libboost_chrono.a" \
  -DBoost_FILESYSTEM_LIBRARY_RELEASE="$DEPS/lib/libboost_filesystem.a" \
  -DBoost_PROGRAM_OPTIONS_LIBRARY_RELEASE="$DEPS/lib/libboost_program_options.a" \
  -DBoost_THREAD_LIBRARY_RELEASE="$DEPS/lib/libboost_thread.a"

cmake --build /opt/novacoin-build-x86_64 -j4
```

For ARM64, use `ANDROID_ABI=arm64-v8a`, an ARM64 Qt prefix, ARM64 dependencies, and the corresponding `aarch64-linux-android21-clang` compiler.

## Package

Ensure the generated deployment settings contain an architecture entry and point `sdk` to the SDK rather than the NDK. For x86_64 the relevant values are:

```json
"architectures": {
  "x86_64": "x86_64-linux-android"
},
"sdk": "/opt/android/sdk"
```

Then package with the Qt deployment tool:

```bash
/opt/novacoin-deps/qt-5.15-android-x86_64/bin/androiddeployqt \
  --input /opt/novacoin-build-x86_64/android_deployment_settings.json \
  --output /opt/novacoin-build-x86_64/android-build \
  --android-platform android-30 \
  --gradle --release
```

The generated unsigned APK is under `android-build/build/outputs/apk/release/`. Android will reject an unsigned APK. For local testing only, sign it with a debug keystore and verify it with `apksigner`.

## Emulator validation

Start the x86_64 emulator with its explicit system image path when required:

```powershell
D:\Android\Sdk\emulator\emulator.exe -avd NovaCoin_API30 `
  -sysdir D:\Android\Sdk\system-images\android-30\default\x86_64
```

Install and launch the signed APK:

```powershell
D:\Android\Sdk\platform-tools\adb.exe -s emulator-5554 install -r D:\Projects\novacoin\novacoin-qt-x86_64-debug.apk
D:\Android\Sdk\platform-tools\adb.exe -s emulator-5554 shell monkey -p org.qtproject.example.novacoin_qt 1
D:\Android\Sdk\platform-tools\adb.exe -s emulator-5554 logcat -d -t 300
```

The verified x86_64 build installed and displayed its Qt activity on the emulator. The initial logcat contained a non-fatal Qt `QMimeDatabase` internal MIME-data warning; this should be investigated before release packaging.

## Device validation

After emulator validation, enable USB debugging on an Android device, connect it with ADB, confirm that `arm64-v8a` is reported, and install only the ARM64 APK. The minimum supported operating system is Android 5.0/API 21. The device must be 64-bit, use the `arm64-v8a` ABI, provide at least 2 GB of RAM, and have approximately 150 MB of free storage for the application and its runtime files. Devices meeting these requirements are the supported configuration; devices with a different ABI or an older Android version are not supported.

Record launch and logcat results separately from emulator results.
