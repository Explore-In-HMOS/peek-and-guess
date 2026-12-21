# Peek & Guess App

Smart watch guessing game: pick a category (City, Animal, Food), tap tiles of a 3x3 cover to uncover a picture, then type what it shows. Vibration and sound effects mark taps, right and wrong answers and game over. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with a `navDestination` builder |
| SDK | HarmonyOS 5.1.0(18) compatible; no target set (`build-profile.json5`) |
| Kits | Sensor Service Kit (`vibrator`), Media (`@ohos.multimedia.media` `AVPlayer`), Crypto (`@ohos.security.cryptoFramework`), Basic Services Kit |
| Permissions | `ohos.permission.VIBRATE`, `ohos.permission.ACTIVITY_MOTION` (no code uses the second) |
| Tested on | Huawei Watch 5 |

## Layout

Sources are under `entry/src/main/ets/`.

| Path | Role |
|---|---|
| `pages/HomePage.ets` | Entry page: title, Start, `PageMap` with the `CategoryPage` and `GamePage` routes |
| `pages/CategoryPage.ets` | Category list; shows the rules dialog, then opens `GamePage` with `{ category }` |
| `pages/GamePage.ets` | Game: `images` and `labels` maps, tiles, guess input, win and game over overlays |
| `services/AudioService.ets` | One cached `AVPlayer` per sound effect, loaded from `rawfile` |
| `services/HapticsService.ets` | Preset vibrations with timed fallback |
| `utils/SecureRandom.ets` | `secureRandomInt(min, max)` |
| `entryability/EntryAbility.ets` | Initializes and releases `AudioService` |
| `entry/src/main/resources/` | Pictures in `base/media`, sounds in `rawfile` |

## How a round works

- `images` and `labels` in `GamePage.ets` are parallel arrays per category: the same index must be the same subject. Labels are lower case; the guess is trimmed and lower-cased before the comparison.
- To add a picture, put it in `base/media` and append to both arrays. A new category also needs the `Category` enum, the check in `onReady` and the list in `CategoryPage.ets`.
- A wrong guess costs nothing. "Reveal" uncovers everything and ends the round.
- `secureRandomInt` includes `max`, and `pickRandom` passes the array length, so it can return an index past the end (no picture).
- `startNewRound` runs in `aboutToAppear`, but the category param is read later in `onReady`; the first round is therefore drawn from the default category, Animal.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Add new routes to `PageMap` in `HomePage.ets`; there is no route map file.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
