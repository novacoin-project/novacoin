# Сборка NovaCoin для Android

Этот документ описывает проверенную сборку Qt-приложения NovaCoin для Android в WSL2. Изменения инфраструктуры сборки должны оставаться отдельными от последующих изменений внешнего вида и интерфейса.

## Инструменты

Проверенная сборка использует:

- WSL2 Ubuntu 22.04;
- Android NDK r21e: `/opt/android/ndk/android-ndk-r21e`;
- Android SDK: `/opt/android/sdk`;
- Android API 21 (Android 5.0) как минимальная версия, target SDK 30;
- Qt 5.15.19, собранный для выбранной ABI;
- поддерживаемая ABI устройства: `arm64-v8a` для физических устройств или `x86_64` для эмулятора;
- 64-битное Android-устройство минимум с 2 ГБ оперативной памяти и примерно 150 МБ свободного места для установки.
- CMake и Ninja.

Эмулятор x86_64 использует Android API 30. Для физических устройств требуется сборка `arm64-v8a`. Приложение предназначено для 64-битных устройств Android 5.0/API 21 или новее; устройства с другой ABI не поддерживаются соответствующим APK.

## Зависимости

Все нативные зависимости и библиотеки Qt должны быть собраны для той же ABI, что и NovaCoin:

- OpenSSL;
- liboqs с включённым Falcon-512;
- Boost 1.84.0;
- Berkeley DB 18.1.40 с поддержкой C++ и `-fPIC`;
- встроенные LevelDB, IXWebSocket и libqrencode.

Проверьте, что установленный файл `oqs/oqsconfig.h` содержит `OQS_ENABLE_SIG_falcon_512`. NovaCoin подключает `<oqs/sig_falcon.h>`, потому что константы размеров Falcon объявлены именно в этом заголовке.

Статические библиотеки Berkeley DB линкуются с Android shared library, поэтому их необходимо собирать с параметрами `CFLAGS='-O3 -fPIC'` и `CXXFLAGS='-O3 -fPIC'`.

## Настройка и сборка

Укажите каталог зависимостей и каталог Qt для выбранной ABI. Ниже приведён пример для `x86_64`:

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

Для ARM64 используйте `ANDROID_ABI=arm64-v8a`, каталог Qt для ARM64, зависимости ARM64 и соответствующий компилятор `aarch64-linux-android21-clang`.

## Создание APK

Проверьте, что сгенерированный файл настроек deployment содержит запись архитектуры и указывает SDK, а не NDK. Для x86_64 нужны следующие значения:

```json
"architectures": {
  "x86_64": "x86_64-linux-android"
},
"sdk": "/opt/android/sdk"
```

Затем запустите инструмент Qt для упаковки:

```bash
/opt/novacoin-deps/qt-5.15-android-x86_64/bin/androiddeployqt \
  --input /opt/novacoin-build-x86_64/android_deployment_settings.json \
  --output /opt/novacoin-build-x86_64/android-build \
  --android-platform android-30 \
  --gradle --release
```

Готовый неподписанный APK находится в каталоге `android-build/build/outputs/apk/release/`. Android не установит неподписанный APK. Для локального тестирования подпишите его debug-ключом и проверьте подпись с помощью `apksigner`.

## Проверка на эмуляторе

При необходимости запускайте эмулятор x86_64 с явным путём к системному образу:

```powershell
D:\Android\Sdk\emulator\emulator.exe -avd NovaCoin_API30 `
  -sysdir D:\Android\Sdk\system-images\android-30\default\x86_64
```

Установите и запустите подписанный APK:

```powershell
D:\Android\Sdk\platform-tools\adb.exe -s emulator-5554 install -r D:\Projects\novacoin\novacoin-qt-x86_64-debug.apk
D:\Android\Sdk\platform-tools\adb.exe -s emulator-5554 shell monkey -p org.qtproject.example.novacoin_qt 1
D:\Android\Sdk\platform-tools\adb.exe -s emulator-5554 logcat -d -t 300
```

Проверенная x86_64-сборка установилась и отобразила Qt activity на эмуляторе. В начальном logcat присутствовало нефатальное предупреждение Qt `QMimeDatabase` о внутренних MIME-данных; перед выпуском релизной версии его следует изучить отдельно.

## Проверка на реальном устройстве

После проверки на эмуляторе включите отладку по USB на Android-устройстве, подключите его через ADB, убедитесь, что используется `arm64-v8a`, и устанавливайте только ARM64 APK. Минимальная поддерживаемая операционная система — Android 5.0/API 21. Устройство должно быть 64-битным, использовать ABI `arm64-v8a`, иметь не менее 2 ГБ оперативной памяти и примерно 150 МБ свободного места для приложения и его рабочих файлов. Устройства с другой ABI или более старой версией Android не поддерживаются.

Результаты запуска и logcat устройства фиксируйте отдельно от результатов эмулятора.

APK для ARM64 находится в Windows по адресу:

```text
D:\Projects\novacoin\novacoin-qt.apk
```
