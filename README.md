# TimeFirst Pilot

> **This repository has moved.** TimeFirst Pilot is now developed together with TimeFirst in [tristanmarl/TimeFirst](https://github.com/tristanmarl/TimeFirst/tree/main/pilot), with its full history. Please report problems and ideas [there](https://github.com/tristanmarl/TimeFirst/issues). What is here stays at version 1.10.0.

**[Get TimeFirst Pilot in the Connect IQ Store](https://apps.garmin.com/apps/d36d8b24-5ac0-4bb8-b1a5-460f82a2c362)**, free. Prefer digits? TimeFirst is the digital version: [GitHub](https://github.com/tristanmarl/TimeFirst), [Connect IQ Store](https://apps.garmin.com/apps/4403927e-a1c0-4e17-82db-af7fac582542).

<p align="center"><img src="docs/makes-way.gif" width="480" alt="The fields and the date move out of the way of the hands"></p>

<p align="center">
  <img src="docs/store/screen-01-pilot-look.jpg" width="32%" alt="The triangle at 12 is the battery, the minute ring the step goal, the amber dot the next sunset">
  <img src="docs/store/screen-03-colors.jpg" width="32%" alt="Eight colors: blue, green, lime, yellow, orange, pink, violet, silver">
  <img src="docs/store/screen-04-always-on.jpg" width="32%" alt="Always-on with the hands or with the whole dial">
</p>

Analog watch face in the style of a classic pilot's watch, for Garmin watches with a round AMOLED or MIP display such as the Forerunner 965 and 265 or the fēnix 7 and 8. Hands first, then day and date at 3 and three configurable fields, which can also be empty. Default: weather at 12, heart rate at 9, steps at 6.

## Features

The dial itself shows:

- The triangle at 12 is the battery and empties from the top. It can show any value of the minute ring instead, or be plain. A battery below 20 % turns it red, the top field then shows the exact value, unless a field shows it already, and in always-on with the hands only the triangle shows it in red.
- The minute ring lights up clockwise: steps toward the daily goal, or Body Battery, sleep score, battery, stress, floors or intensity minutes, in the accent color. It can be off, then it is a plain minute track.
- The amber dot sits where the hour hand will be at the next sunrise or sunset. It can be off.
- A white triangle can show the second time zone where its hour hand would be, the same zone as the field: UTC (the default) or one of 22 cities, with daylight saving. The marker is off by default.

More:

- A field can also show the digital time, the second time zone or the ISO week. The sleep score is only offered on watches that have it for watch faces (API 6.0.2, not the Forerunner 965 or 265).
- A crossed out phone below the triangle means that the phone is out of reach.
- The second hand, in the accent color, sweeps in eight steps a second like an automatic movement, or ticks, or is off. It only runs while the watch is awake.
- Values from 10000 are shortened: 12840 steps show as 12.8k.
- The fields and the date move out of the way of the hands. With long values the icon makes room first; if there is still none, the hand covers the value for a few minutes. Or let nothing move: the hands are then see-through, or they cover the data like on a real watch.
- Press and hold on a field, the triangle or the date opens Garmin's app for it.
- °C/°F, meters/feet, km/miles and 12/24 hours (sunrise, sunset) follow the watch settings.
- Always-on (AMOLED) shows the same hands, glowing green like lume or in the pale paint of the awake face, with day and date, or the whole dial with new data every minute, and moves within 4 px (burn-in protection).
- The menu is in English. The weekday can follow the watch language, except for Arabic, Chinese, Hebrew, Japanese, Korean, Thai and Vietnamese.

## Settings

On the watch only: watch face list > TimeFirst Pilot > Customize.

- What can be set: the fields, the triangle, the minute ring, the sun dot and the marker of the second time zone (under "Data"), its city, the color, the icons (colored or gray), the second hand, what happens to data under the hands, always-on (hands or whole dial) with its color (green or as awake) and brightness, and the language of the weekday.
- Looks are previewed on the face: up and down or the arrows to try, START or a tap elsewhere to keep, BACK to cancel.
- The list of cities opens when a field is set to "Second time zone" or the marker is switched on, both share one city.
- "Date language" is only there if the watch has another language than English that the face can write.

## Watches

Round watches with Connect IQ 5.2 or newer. AMOLED:

- Forerunner 70, 165, 170, 265, 265S, 570, 965, 970
- fēnix 8 AMOLED, 8 Pro, 9, 9 Pro and E, tactix 8 AMOLED, quatix 8 and 8 Pro (AMOLED)
- epix (Gen 2), epix Pro, tactix 7 AMOLED, quatix 7 Sapphire and 7 Pro, MARQ (Gen 2)
- Venu 4, vívoactive 6
- D2 Mach 1, Mach 1 Pro, Mach 2, Mach 2 Pro, Air X15

MIP (64 colors, always visible):

- fēnix 7, 7S, 7X and their Pro models
- fēnix 8 Solar, fēnix 9 Pro Solar
- Enduro 2 and 3, tactix 7, tactix 8 Solar, quatix 7 and 7X Solar
- Forerunner 955

There the colors are the closest of the 64, without gradients and shades, and the face stays complete while the watch sleeps, only without seconds, with new data every minute. Not the older or smaller ones without Connect IQ 5.2 or without scalable fonts, such as fēnix 6, Forerunner 245, 255, 945 and Instinct.

Worn on a Forerunner 965. The other watches are checked in the simulator only.

## Technical rules

- No images except the launcher icon, no bundled fonts, no network, no background service.
- `source/DataFace.mc`, `source/Settings.mc`, `source/SharedTests.mc`, the `Canvas.mc` and `Look.mc` files, the jungle files and `tools` are the same in [TimeFirst](https://github.com/tristanmarl/TimeFirst). `tools/watch.py` compares them if both folders are next to each other.

## Build

Connect IQ SDK 9.2.0 with its `bin` on `PATH`.

```sh
mkdir -p bin
KEY="$HOME/.garmin-keys/PilotPlateDeveloperKey.der"
# Only if there is none yet. Keep a backup: without this key the published app can never be updated.
[ -e "$KEY" ] || openssl genrsa 4096 | openssl pkcs8 -topk8 -nocrypt -outform DER -out "$KEY"
monkeyc -r -w -f monkey.jungle -d fr965 -o bin/TimeFirstPilot.prg -y "$KEY"
monkeyc -e -r -w -f monkey.jungle -o bin/TimeFirstPilot.iq -y "$KEY"             # store package
monkeyc -e -r -w -f monkey.beta.jungle -o bin/TimeFirstPilot-beta.iq -y "$KEY"   # beta package
connectiq && monkeydo bin/TimeFirstPilot.prg fr965
```

`tools/watch.py` does the same and more: `build` and `package` as above but several at a time, `test` runs the unit tests in the simulator, `show fenix7s` opens the face on any watch, with other settings, a fixed time or another language if you like. Without arguments it lists everything. It is written for a Mac.

To run it on the watch, copy `bin/TimeFirstPilot.prg` to `GARMIN/APPS` over USB. For another watch, build it with its id, for example `-d fenix847mm`; the other ids are in `manifest.xml`, the store packages contain all of them.

The beta has its own app ID (`manifest.beta.xml`); keep its version and permissions the same as in `manifest.xml`. Upload it with "Beta App" checked, it is then visible to your own account only. Text and images for the store are in `docs/store`.

## License

[GNU AGPL v3.0](LICENSE) © 2026 Tristan Marl
