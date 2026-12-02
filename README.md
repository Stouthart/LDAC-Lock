<!-- 2.3 - Copyright (C) 2026 Stouthart. All rights reserved. -->

# Lock Bluetooth LDAC at its highest quality

A small Android app that sets your headphones' **LDAC** connection to its highest quality with one tap. Android starts every LDAC connection at adaptive quality, which lowers the bitrate whenever the connection gets busy, and on Samsung phones a plain change of the quality setting doesn't even reach the encoder. LDAC Lock makes the change stick, then checks what the encoder actually runs. Where the connection can't hold the top quality, it locks a lower fixed one instead. No internet access, no ads, no account, no background service, and nothing beyond Android itself: the app is about 108 KB.

<p align="center"><img src="docs/screenshot-s25.jpg" width="360" alt="LDAC Lock on a Galaxy S25 Edge, in light mode: the app's padlock icon beside Noble FoKus Amadeus, a headset at 90%; Current codec, LDAC with the Hi-Res badge and the Pause button, 48 kHz 24-bit · Stereo · 990 kbps, and under it in green Audio 48 kHz; Locked · HIGH quality in green; the Lock section, with Recommended sample rate's four choices and the pill on 48 kHz, where the music put it, Quality's two with the pill on 990 kbps, Lock now and the last lock, which took 281 ms; and App settings, closed, at the screen's edge"></p>

This is **version 2.3**. The [release notes](RELEASE.md) list what each version changed.

## What it sets

| Phone                   | LDAC encoder                      | LDAC Lock sets                    | Why that rate                                                                                 |
| ----------------------- | --------------------------------- | --------------------------------- | --------------------------------------------------------------------------------------------- |
| Samsung Galaxy (One UI) | In the Bluetooth stack (software) | 44.1 kHz, 24-bit, HIGH (909 kbps) | The mixer follows the codec, so music at 44.1 kHz, such as Spotify, isn't resampled at all    |
| RedMagic                | In the audio chip (hardware)      | 48 kHz, 24-bit, HIGH (990 kbps)   | The mixer runs at a fixed 48 kHz, so LDAC at 48 kHz avoids a second resample back to 44.1 kHz |
| Lenovo Legion Tab       | In the audio chip (hardware)      | 48 kHz, 32-bit, HIGH (990 kbps)   | The mixer runs at a fixed 48 kHz, as RedMagic's does                                          |

HIGH is LDAC's top quality, known as 990 kbps: it runs at 990 kbps at 48 and 96 kHz, and at 909 kbps at 44.1 and 88.2 kHz.

These are the defaults. **Sample rate** in the Lock section sets 44.1, 48, 88.2 or 96 kHz instead; a rate the headphones don't offer falls back to 44.1 or 48 kHz. Mind the mixer: on Samsung it follows the codec, so above 44.1 kHz the phone resamples 44.1 kHz music; RedMagic's and Lenovo's stay at 48 kHz, so there any other rate adds a resample in the audio chip.

Where LDAC offers 32-bit but no 24-bit, the lock uses 32-bit instead, and the screen checks for that depth.

**Quality**, below it, sets HIGH (the default) or MID: 660 kbps at 48 and 96 kHz, 606 kbps at 44.1 and 88.2 kHz. MID is for places where the air is busy, such as an office full of headphones and WiFi, and HIGH keeps dropping out. It's your choice: LDAC Lock never switches quality by itself. At MID, 44.1 or 48 kHz is the better choice: 88.2 and 96 kHz spread the same bitrate over twice the frequency range.

## Requirements

- **Android 14** or newer
- Headphones with **LDAC**
- **adb** on a computer, to grant one permission (recommended, see [Installation](#installation))
- To build it yourself: **JDK 21** and the **Android SDK** command-line tools with `platforms;android-37.0` and `build-tools;37.0.0`. The project brings its own Gradle.

Developed and tested on a **Samsung Galaxy S25 Edge** (One UI 9, Android 17), a **RedMagic Astra** (REDMAGIC OS 11, Android 16) and a **Lenovo Legion Tab** (ZUI 18.0 and 18.5, Android 16 and 17), with Noble FoKus Prestige Encore and FoKus Amadeus headphones. Other Samsung and RedMagic devices should work alike. On other phones LDAC Lock detects which kind of encoder they have and picks the matching method, but that is untested. So are Android 14 and 15: the method was worked out on Android 16 and 17, and an older Bluetooth stack may behave or report differently.

## Installation

Download `LDAC-Lock-2.3.apk` from the [latest release] and open it on the phone; Android asks to allow installing apps from that source first. Or install it from a computer with the phone connected over USB or wireless debugging:

```bash
adb install LDAC-Lock-2.3.apk
```

Then grant the one permission an app can't ask for itself:

```bash
adb shell pm grant nl.stouthart.ldaclock android.permission.DUMP
```

`DUMP` lets LDAC Lock read the encoder's real state and tell a software encoder from a hardware one; [Permissions](#permissions) says why that matters.

### Building it yourself

```bash
git clone https://github.com/Stouthart/LDAC-Lock.git
cd LDAC-Lock
echo "sdk.dir=$ANDROID_HOME" >local.properties   # the SDK's location
./gradlew assembleRelease
adb install app/build.nosync/outputs/apk/release/app-release.apk
```

`./gradlew test` runs the unit tests of the dump readers, the rate fallback, the lock verdict and the format line, on the computer.

Your build is signed with your own debug key, the release APK with mine. Android won't update one with the other, so uninstall the downloaded app before installing your own build, and grant `DUMP` again afterward.

[latest release]: https://github.com/Stouthart/LDAC-Lock/releases/latest

## Setup

1. Open **LDAC Lock** and allow **Nearby devices**.
2. With the headphones connected, tap **Pair headphones** and confirm the system dialog. Android lets an app change the headphones' codec only after this companion-device pairing; repeat it for each pair.

On a Lenovo Legion Tab, also choose **LDAC** under Developer options › **Bluetooth audio codec**, with the headphones connected: without that, LDAC isn't available at all.

## Usage

Tap **Lock now**. LDAC Lock works on the headphones Android is playing to; with two pairs connected, the other is left alone. Headphones without LDAC are left alone too: the lock says **These headphones don't support LDAC** and changes nothing, rather than detour to a codec it couldn't come back from.

- **Samsung (software encoder):** it switches to AAC and back to LDAC, at 44.1 kHz or the chosen **Sample rate**, with 32-bit and then 24-bit, each at the chosen **Quality**. The detour makes the phone reopen the stream, which a plain LDAC change doesn't do on Samsung, and the 32 → 24-bit step makes the stack pass the quality on. Music pauses for about a second and a half. Samsung resets LDAC on every connection, so tap once per connection.
- **RedMagic (hardware encoder):** one LDAC change to 48 kHz or the chosen **Sample rate**, 24-bit, at the chosen **Quality**, and only with playback paused: a change while music plays leaves the audio chip silent, sometimes until the headphones reconnect. The Bluetooth stream stays awake for about 3 seconds after a pause, so a tap right after one waits for it to sleep, for up to 5 seconds, and then locks; with `DUMP`, which tells a paused app from a playing one. While music plays, or without `DUMP`, a tap only shows **Pause playback first**. The setting stays across reconnects.
- **Lenovo Legion Tab (hardware encoder):** one LDAC change to 48 kHz or the chosen **Sample rate**, at the chosen **Quality**, and only with playback paused, as on RedMagic, but at 32-bit, the depth its LDAC offers. It resets LDAC on every connection, so tap once per connection.

The five-second wait includes its playback reads. If playback can no longer be read, or the wait expires, no codec change is sent. With no music app to ask, as right after a restart, the lock waits the same way while Android reports nothing playing.

The screen shows the headphones, the current codec and whether it is locked, and follows the headphones, Bluetooth and the codec as they change, such as HIGH falling back to MID. A codec other than SBC, AAC, aptX, aptX HD and LDAC, such as aptX Adaptive on the Legion Tab, goes by Android's name for it, from Android 15.

### The screen

| Status line                                     | Meaning                                                                                                                |
| ----------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| `Locked · <mode> quality`                       | The encoder runs at the chosen quality, HIGH or MID, read from the encoder itself                                      |
| `Not locked · <mode> quality`                   | LDAC, but the encoder runs adaptive (ABR) or another quality than the chosen one                                       |
| `Locked · quality not readable on this device`  | Rate, bit depth and the reported quality match; the audio chip, on RedMagic and Lenovo, doesn't report what it runs    |
| `Not verified · encoder not readable`           | Samsung with `DUMP`: the encoder's state couldn't be read this time, so the quality is unknown; lock again             |
| `Not verified · needs DUMP to read the encoder` | Without `DUMP`, rate and bit depth match, but nothing reads the encoder or tells which one the phone has; grant `DUMP` |
| `… · checked 08:06`                             | While music plays: the encoder as read at that time, as Android still reports the same codec                           |
| `Not verified · checked when playback stops`    | While music plays, with no read for the codec Android reports now: it's read once playback stops                       |
| `Not locked`                                    | Another codec, rate or bit depth                                                                                       |

At the top, the headphones' name and kind, and their battery when they report it to the phone, such as **Headset · 80%**, in orange from 15% down.

A line under the format in **Current codec** names a rate or two beside LDAC's own, right above it, and its color says what they mean together: green for no resample, orange for one that **Sample rate** avoids, gray for one nothing changes. Music above 96 kHz is gray with LDAC at the rate **Sample rate** moves to for it, as no setting does better. TalkBack reads the same in words.

On RedMagic and the Legion Tab the mixer runs at 48 kHz, whatever LDAC's rate. While music plays through it, the line names the rate its app hands it over at, and the mixer's where the two differ: `Audio 44.1 kHz · mixer 48 kHz` in gray with LDAC at 48 kHz, as the mixer resamples that music once whatever is set, and in orange with LDAC at another rate, which adds a second resample that setting 48 kHz avoids. Music at 48 kHz gets `Audio 48 kHz`, in green with LDAC at 48 kHz. With nothing playing the line is `Mixer 48 kHz` alone, in orange while LDAC is at another rate: it doesn't guess at a rate it hasn't read. While an app plays past the mixer, on a direct output to the headphones, the line tells of that stream instead: `Direct 44.1 kHz`, in green with LDAC at that rate, in orange with LDAC at another. What plays shows a moment after the music starts; when it stops, the line is the mixer's rate alone again. A direct output whose player is paused doesn't count. The line compares the output's rate with LDAC's: what a player did to the music before handing it to Android, it can't tell.

On Samsung the mixer follows the codec, so with `DUMP` the line tells of the music that plays through it, at the rate its app hands it to Android: `Audio 44.1 kHz`, in green with LDAC at that rate, in orange with LDAC at another, as the mixer then resamples the music to LDAC's rate. That is the app's rate, which isn't always the track's: an app that plays everything at 44.1 kHz shows 44.1 kHz. A notification or a call beside the music doesn't count, nor, on any phone, a sound loaded whole before it plays, such as a click, a game's effect or a looped test tone. With nothing playing there is no line on Samsung.

**Sample rate** follows the music this line tells of. On a direct output or through Samsung's mixer it moves to the music's rate by itself, where the headphones take LDAC at that rate, so the next lock leaves no resample. For music above 96 kHz, which LDAC doesn't carry, it moves to the highest rate of the same family that they take: 88.2 or 44.1 kHz for 176.4 and 352.8, 96 or 48 kHz for 192 and 384. Through RedMagic's or Lenovo's mixer it moves to the mixer's 48 kHz, the one rate that adds no resample there. Its label then reads **Recommended sample rate**, also where the pill stood at that rate already, and keeps reading so over a pause, ready for **Lock now**. It reads **Sample rate** again once you pick a rate yourself, other headphones take over, or music plays at a rate the headphones don't take. It never locks by itself.

In the **Current codec** panel, a round **Play/Pause** button shows while a music app plays or waits, such as Spotify paused. It sends the key a headset's button sends, so it pauses before a lock where one needs that, and plays on after. It changes at a tap, and checks again once the music app had a moment to follow. With `DUMP` it follows the app that gets the keys; without, it shows **Pause** only while something plays, as **Play** might start an app nobody meant.

Above **Lock now**, **Sample rate** and **Quality** set what the next lock aims at, each as a row of choices on one track, with a pill that slides to the one you tap: Sample rate's four rates, and Quality's two, which show their bitrate at the chosen rate, such as `909 kbps` and `606 kbps`. Sample rate also follows the music that plays, as told above, its pill sliding there by itself, and stays where you put it until the app reads the music again, when what plays changes or the next time it opens. Changing either never locks by itself. While a lock runs, the button says **Locking…**. Below, the last lock shows its time and how long it took, or in orange why it failed, or that playback needs pausing first.

**App settings** opens with a tap anywhere on it and closes with a tap on its title; it starts closed each time the app opens. When it opens, all of it scrolls into view. In it, **Appearance** sets the app's look: **System** follows the phone, **Light** and **Dark** set it for LDAC Lock alone. Its last line is the app's version and copyright.

## Permissions

| Permission                             | Why                                                                                                                                                                                                                                                                                                                                                                                                                           |
| -------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Nearby devices (`BLUETOOTH_CONNECT`)   | Reading and changing the codec                                                                                                                                                                                                                                                                                                                                                                                                |
| Companion device pairing               | Android lets an app change the headphones' codec only after you pair the app with them                                                                                                                                                                                                                                                                                                                                        |
| Foreground service (`connectedDevice`) | Keeps a lock running when you leave the app. It shows no notification, as the app doesn't ask to show one.                                                                                                                                                                                                                                                                                                                    |
| `DUMP`, granted over adb               | Reads the encoder's real state from `dumpsys bluetooth_manager`, and detects a hardware encoder, the mixer's rate and the rate of the music that plays, past the mixer or through it; and from `dumpsys media_session` whether the music app plays or waits, for the Play/Pause button. Without it, LDAC Lock can't verify the quality or tell which encoder the phone has, so to be safe it changes nothing during playback. |

No internet permission: nothing can leave the phone.

## Notes

- The codec calls are hidden Android APIs, reached by reflection: `getCodecStatus`, `setCodecConfigPreference` and `getActiveDevice`. They may change with an Android update; on a phone without them, the lock says so instead of the app failing to start.
- LDAC Lock detects the phone's encoder once per firmware build, and a lock detects it again after each restart, so switching hardware offload in Developer options is picked up; the screen keeps showing the last one meanwhile. An update that changes how the encoder is detected discards the earlier answer. It keeps only a certain answer: a dump that timed out or came back incomplete is read again at the next lock. Each dump read gives up after 2 seconds.
- An app that sets codecs automatically, such as a codec switcher with an auto-switch, can undo a lock. Turn that off.
- While music plays, LDAC Lock doesn't read the encoder: on Samsung that read makes the audio skip. While the codec Android reports is the same, the screen shows the encoder as last read, with the time. Otherwise the report alone tells: **Not locked** after a reconnect, else **Not verified · checked when playback stops**. It reads the encoder again once playback stops. Right after a lock it's still read, as the lock restarts the stream anyway.
- Nothing runs in the background: LDAC Lock only works when you tap, and listens to Bluetooth only while its screen is open. It starts in about 140 ms.
- The screen stays upright on a phone; on a tablet, from 600dp wide, it turns.
- Colors mean the same throughout: blue is what's chosen or on; green good news, such as a lock that holds and the **Hi-Res** badge; orange, or red in light mode, a problem, such as **Not locked**, a failed lock, Bluetooth off or no headphones connected.
- The text is Roboto, asked for by its own name: a device's theme can put a font of its own under Android's default name. A device without Roboto shows its system font.
- Build output goes to `build.nosync` folders, which iCloud Drive doesn't sync.

### Device quirks

- **Samsung** lets the headphones set up each connection, and then ignores LDAC changes that keep the codec: hence the detour via AAC. Its reported quality setting can say 990 while the encoder runs adaptive, so LDAC Lock reads the encoder itself.
- **RedMagic** encodes LDAC in its Qualcomm audio chip, whose driver can't reconfigure a stream while it plays. Its mixer is fixed at 48 kHz, so music at 44.1 kHz is always resampled once. RedMagic's DTS sound processing also runs in the audio path: turn **DTS Sound** off in Settings › Sound for an unaltered signal.
- **Lenovo's Legion Tab** encodes LDAC in its Qualcomm audio chip too, offers it at 32-bit rather than 24-bit, and resets it at every connection. Its Bluetooth dump has an LDAC block with the codec's settings alone, which LDAC Lock doesn't take for a software encoder. Its mixer is fixed at 48 kHz, and Dolby Atmos runs in the audio path: turn **Dolby Atmos** off in Settings › Sound & vibration for an unaltered signal; the switch is grayed out while the speakers play.

## Credits

The icons are Google's Material Icons `check_circle`, `error`, `expand_more`, `headphones`, `pause` and `play_arrow`, under the Apache License 2.0.

## License

Copyright (C) 2026 Stouthart. All rights reserved.

_The source code in this repository is free for personal use. However, it is NOT published under a software license. This implies - as stated in the [GitHub Docs] - that standard copyright law applies, meaning the owner retains all rights to the source code and no one may reproduce, distribute, or create derivative works from this work._

[GitHub Docs]: https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/licensing-a-repository
