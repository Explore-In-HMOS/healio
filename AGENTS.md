# Healio

Smart wearable (HarmonyOS watch) health dashboard. The home page ("Your Activities") shows cards that open one page each: Calories, Heart Rate, Step Count, Body Temperature and Sleep. Heart rate and steps come from live sensors, sleep from Health Service Kit; calories and body temperature show fixed sample values. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with a `@Provide('NavPathStack')` builder map in `Index.ets` |
| SDK | HarmonyOS 5.1.0(18), compatible (`build-profile.json5`; no `targetSdkVersion`) |
| Kits | Sensor Service Kit (`sensor` HEART_RATE, PEDOMETER), Health Service Kit (`healthService.workout.onData` for sleep, data type id 1007), Ability Kit, Basic Services Kit, Core File Kit (backup ability), Performance Analysis Kit |
| Permissions | `ohos.permission.READ_HEALTH_DATA`, `ohos.permission.ACTIVITY_MOTION` (both requested in `EntryAbility.onCreate`) |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Card grid and the `PagesMap` router |
| `entry/src/main/ets/pages/HeartRate.ets` | Live heart rate (`sensor.on` / `sensor.off`) |
| `entry/src/main/ets/pages/StepCount.ets` | Live step count from the pedometer |
| `entry/src/main/ets/pages/SleepTracker.ets` | Sleep hours from Health Service Kit samples |
| `entry/src/main/ets/pages/Calorie.ets` | Static calorie card (hard-coded value and goal) |
| `entry/src/main/ets/pages/BodyTemp.ets` | Static temperature with a status label (hypothermia to high fever thresholds) |
| `entry/src/main/ets/entryability/EntryAbility.ets` | Permission request, loads `pages/Index` |
| `entry/src/test/`, `entry/src/ohosTest/` | DevEco template tests only |

## Before it runs

- Sleep data goes through Health Service Kit; the code calls `healthService.workout.onData` without an authorization step, so the page may show "No Data" until the app is set up for Health Service Kit in AppGallery Connect and authorized.
- The README describes four cards; the code has five (Sleep added).

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Sensor values need a physical watch. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Unsubscribe every sensor and Health Service listener in `aboutToDisappear`.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
