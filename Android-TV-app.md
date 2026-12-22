# Install the Android TV app

`mf` has an app for Android TV and Google TV. The TV finds, downloads and plays the episodes itself. You need a computer only to build and install the app.

There is no store version. You build the app from source and install it with `adb` (sideload).

The app was tested on a Google TV Streamer with Android 14. It needs Android 8.0 or later, and an ARM processor (32-bit or 64-bit).

## What you need

- An [AniList](https://anilist.co/) account
- A computer and a phone on the same network as the TV
- The [Rust toolchain](https://rustup.rs/)
- [Android Studio](https://developer.android.com/studio), for the Android SDK, `adb` and a JDK

## 1. Prepare the computer

1. In Android Studio, open the SDK Manager. On the "SDK Tools" tab, select "Show Package Details" and install NDK `29.0.14206865`.
2. Set `ANDROID_HOME` and `JAVA_HOME`. On macOS, the usual locations are:

   ```sh
   export ANDROID_HOME="$HOME/Library/Android/sdk"
   export JAVA_HOME="/Applications/Android Studio.app/Contents/jbr/Contents/Home"
   export PATH="$PATH:$ANDROID_HOME/platform-tools"
   ```

3. Install the Rust tools for Android:

   ```sh
   cargo install cargo-ndk
   rustup target add armv7-linux-androideabi aarch64-linux-android
   ```

## 2. Prepare the TV

These menu names are from the Google TV Streamer. Other TVs can have different names.

1. Go to Settings > System > About. Press "Android TV OS build" 7 times to enable Developer options.
2. Go to Settings > System > Developer options. Turn on "Wireless debugging" and open it.
3. The first time only, select "Pair device with pairing code". On the computer, run this command and enter the code:

   ```sh
   adb pair <ip>:<pairing-port>
   ```

4. Connect with the "IP address & Port" from the Wireless debugging screen. This port is not the pairing port.

   ```sh
   adb connect <ip>:<port>
   ```

5. Run `adb devices -l`. The TV must show as `device`.

## 3. Build and install

```sh
git clone https://github.com/yonson2/mf.git
cd mf/android
./gradlew assembleRelease
adb install -r app/build/outputs/apk/release/app-release.apk
```

If more than one device is connected, use `adb -s <device> install -r ...` with the name from `adb devices`.

## 4. Sign in

1. Open `mf` on the TV. It shows a QR code.
2. Scan the code with the phone.
3. Tap "Open AniList", sign in, and copy the token.
4. Go back to the page, paste the token, and send it.

The phone sends the token to the TV over plain HTTP. Use a network that you trust.

## Remote control

| Where | Button | Action |
| --- | --- | --- |
| Shows | OK | Choose a release |
| Shows | Hold OK | Mark the episode as watched, or drop the show |
| Player | Left and right | Seek |
| Player | OK | Pause |
| Player | Down | Subtitles and audio |
| Player | Back | Exit |

After 5 minutes of playback, the app marks the episode as watched on AniList.

## Update

Pull the new code, then build and install again. The app stays signed in.

## Problems

- **`adb` does not find the TV.** The port changes each time wireless debugging turns on, and a restart of the TV can turn it off. Turn it on and connect again with the new port.
- **`INSTALL_FAILED_UPDATE_INCOMPATIBLE`.** The installed app was built on a different computer, so its signing key is different. Run `adb uninstall me.pramos.mf`, then install again. You must sign in again.
- **The phone cannot open the sign-in page.** Make sure that the phone and the TV are on the same network. Guest networks often block this.
