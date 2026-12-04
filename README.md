# GDBR Mobile — Android source project

This is an Android WebView wrapper for the user-supplied `gdbr.swf`, running it through the Ruffle Flash emulator. It keeps the SWF itself unchanged and adds a mobile touch overlay.

## Included
- `app/src/main/assets/gdbr.swf` — the supplied 78 MB game file
- `app/src/main/assets/index.html` — landscape game view and touch controls
- Android Java/WebView launcher
- GitHub Actions workflow that downloads Ruffle at build time and bundles it into the APK

## Offline behavior
The build workflow downloads the Ruffle web runtime and places `ruffle.js` and `ruffle.wasm` inside the app assets. The game SWF is also bundled locally. After a successful build, gameplay does not require an internet connection.

## Build on Android or another Gradle environment
1. Upload the contents of this folder to a GitHub repository.
2. Open **Actions → Build GDBR Android APK → Run workflow**.
3. Download the `GDBR-Mobile-debug` artifact after the workflow succeeds.
4. Extract it and install `app-debug.apk`.

The project is a standard Gradle Android project and can also be opened by AndroidIDE or another compatible Android Gradle environment. The GitHub Actions workflow is the easiest build route on a phone because it downloads and bundles Ruffle automatically.

## Controls
- D-pad: arrow keys
- Main buttons: Z, X, S, O, K, L
- More keys: B, C, V
- Multitouch is supported; hold buttons for continuous input.
- The touch overlay is hidden until the SWF has loaded.

## Important testing notes
- This is a Ruffle-powered compatibility port, not a native rewrite of the Flash game. A successful APK build does not guarantee every game feature works in Ruffle.
- The uploaded `music.zip` was not included in this source bundle. The original SWF may therefore play without some external music or sound files unless those are separately bundled in the paths expected by the game.
- The build workflow requires internet access while compiling to download Ruffle. The installed APK is intended to run offline.
- Do not redistribute the game assets unless you have permission.
