<!-- 2.3 - Copyright (C) 2026 Stouthart. All rights reserved. -->

# Release notes

Highlights per version, newest first, with 1.x condensed. 2.3 is the version distributed; the entries below it show how the app got there.

## 2.3 - December 2026

- **A tap right after a pause waits, on RedMagic:** the Bluetooth stream stays awake for about 3 seconds after a pause, and the hardware encoder takes no change until it sleeps, so a tap in that time showed **Pause playback first**. It now waits for the stream to sleep, for up to 5 seconds, and locks; with `DUMP`, which tells a paused app from a playing one. While music plays, or without `DUMP`, a tap still only shows **Pause playback first**. A playback read that becomes unavailable ends the wait, and a late read cannot extend its deadline.
- **No Quick Settings tile:** LDAC Lock locks with **Lock now** in the app alone.
- **A new launcher icon:** a white padlock with three level bars in the accent blue in its body. The themed icon is the padlock with the bars cut out of it, so it keeps them in one color.
- **Lenovo's Legion Tab:** LDAC encoded in its audio chip, told apart from a software encoder by its Bluetooth dump, and locked at 48 kHz by default with one change while playback is paused. The tablet resets LDAC at every connection, so tap once per connection.
- **32-bit where there's no 24-bit:** where LDAC offers 32-bit but no 24-bit, as on the Legion Tab, the lock uses 32-bit, and the screen checks for that depth.
- **Other codecs by name:** a codec other than SBC, AAC, aptX, aptX HD and LDAC, such as aptX Adaptive on the Legion Tab, is shown by Android's name for it, from Android 15.
- **Music above 96 kHz:** LDAC has no such rate, so on a direct output or through Samsung's mixer **Sample rate** moves to the highest of the music's family that the headphones take: 88.2 or 44.1 kHz for 176.4 and 352.8, 96 or 48 kHz for 192 and 384. With LDAC at that rate, the line under the format is gray, as no setting avoids the resample.
- **The text is Roboto on every device,** also where a device's theme has a font of its own.

## 2.2 - November 2026

- **The music's rate on Samsung:** with `DUMP`, while music plays, a line under the format in **Current codec** tells its rate against LDAC's, as RedMagic's line does for a direct output: `Audio 44.1 kHz`, in green at LDAC's own rate and in orange at another. Samsung's mixer runs at LDAC's rate, so music at another rate is resampled to it.
- **RedMagic's mixer line by the music's real rate:** while music plays through the mixer, the line names the rate its app hands it over at, where it counted on 44.1 kHz: music at 48 kHz with LDAC at 48 kHz gets `Audio 48 kHz` in green.
- **Shorter lines:** the line names a rate or two beside LDAC's own, right above it, and its color says the rest: `Direct 44.1 kHz`, `Audio 48 kHz`, `Mixer 48 kHz` or `Audio 44.1 kHz · mixer 48 kHz`, in green for no resample, in orange for one that Sample rate avoids, in gray for one nothing changes. TalkBack reads the same in words. A rate is only named when it was read: with nothing playing, RedMagic's line is the mixer's rate alone. They were sentences, such as `Direct output at 44.1 kHz: LDAC at 48 kHz adds a resample.`
- **Sample rate as a row of choices:** the four rates are on one track with a pill that slides to the one you tap, as Quality's are, where there was a slider; when Sample rate follows the music, the pill slides there by itself.
- **Sample rate follows the music:** while music plays on Samsung or on RedMagic's direct output, **Sample rate** moves to the music's rate by itself, ready for the next lock; through RedMagic's mixer it moves to the mixer's 48 kHz. Its label then reads **Recommended sample rate**, until you pick a rate yourself. It never locks by itself. Only to a rate the headphones take for LDAC, and only while the app is open: a rate you set by hand stays until the app reads the music again.
- **The direct output's tracks:** a direct output counts only when its tracks confirm music that plays, not a paused track, a notification or a call. An incomplete table gives no rate rather than a guess from the mixer.
- **Sturdier checks:** the screen and tile discard an encoder read overtaken by a Bluetooth change, before it can change the kept reading or the lock's status. Closing and reopening Quick Settings quickly no longer lets late Bluetooth replies start two encoder reads. A tile left open leaves **Locking…** after 30 seconds without a result and checks any earlier lock again.

## 2.1 - November 2026

- **Past the mixer:** on RedMagic, while an app plays on a direct output to the headphones, the line under the format in **Current codec** tells of that stream instead of the mixer: `Direct output at 44.1 kHz, LDAC's own rate: no resample.`, or in orange, with LDAC at another rate, `Direct output at 44.1 kHz: LDAC at 48 kHz adds a resample.` It shows a moment after the music starts, from the Play/Pause button or anywhere else, and goes when it stops; a direct output whose player is paused doesn't count.
- **Rows of choices:** Quality and Appearance are each one track, the chosen one a pill on it, which slides to the one you tap; a choice is no wider than three times its height.
- **Appearance** has shorter names: **System**, **Light** and **Dark**.
- **App settings** starts closed each time the app opens, rather than as it was left, and opens and closes as quickly as the pill slides.
- **Easier to read:** the **Current codec** heading is as bright as the text below it, rather than dimmed.

## 2.0 - November 2026

- **New corners:** the cards are a little less round, and the **Current codec** panel less round still, as a panel within a card. Quality's and Appearance's choices, **Lock now**, **Pair headphones** and the **Hi-Res** badge are capsules, with round ends.
- **Play/Pause stays put:** the button in **Current codec** changes at a tap and no longer flips back for a moment when a check of the music app that began before the tap comes back. For a moment after the tap, a check that disagrees is left out while the music app follows and the music goes quiet; the check after that has the last word, also when no app took the key.
- **Locking… stays:** while a lock runs, from the app or the tile, **Lock now** keeps saying **Locking…** and stays grayed out, and the tile keeps its **Locking…**, also when something else redraws them meanwhile, as the headphones' battery changing or Quick Settings opening again. A lock that never reports lets go after 30 seconds.
- **Sturdier:** leaving the app and opening it again quickly no longer leaves a second connection to Android's Bluetooth audio open.

## 1.x - November 2026

The first release, then Sample rate, Quality, new colors, the Play/Pause button and the headphones' battery.

- **1.0** - LDAC at its highest quality with one tap, from a Quick Settings tile or the app, on the headphones Android is playing to. Samsung gets a detour via AAC and ends at 44.1 kHz, 24-bit, 909 kbps, checked against the encoder itself; RedMagic one LDAC change to 48 kHz, 24-bit, 990 kbps, only while playback is paused. The phone's encoder and mixer rate detected once per firmware build, with the `DUMP` permission granted over adb. A screen with the headphones, the current codec and whether it's locked, and a tile that shows the result. 71 KB, no libraries, no internet permission, nothing running in the background.
- **1.1** - Android 14 and 15 as well, untested so far; **Sample rate**, 44.1, 48, 88.2 or 96 kHz, for the app and the tile alike; a new icon in the logo's blues.
- **1.2** - **Quality**, HIGH or MID for a steadier connection, each with its bitrate at the chosen rate; sturdier locks, only on the headphones Android plays to and never on headphones without LDAC; settings that fold away; buttons and choices at one height; **headphones** throughout.
- **1.3** - New colors, white and light gray with one clear blue, or near-black grays; the screen and the tile following the codec as it changes by itself, such as HIGH falling back to MID; no audio skips while music plays, with the encoder as last read and the time it was read; a **Play/Pause** button in **Current codec**; sturdier verdicts, the same in the lock, the screen and the tile; **App settings**.
- **1.4** - Calmer corners, and even spacing around the Sample rate slider and App settings.
- **1.5** - The headphones' battery next to their kind, in orange from 15% down; a refused or failed lock in orange; on RedMagic, what its mixer resamples; the version in App settings; upright on a phone; App settings opening with a tap anywhere on its card; sturdier locks and tile, and a Play/Pause button that no longer jumps back after a pause.
