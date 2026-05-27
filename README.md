# Mizu 💧

A hydration tracker built on real hardware. A load cell under your water bottle
measures how much water you drink; an ESP32 streams those weight readings over
Bluetooth Low Energy; an Android app turns them into hydration tracking.

> **Mizu** (水) — Japanese for *water*.

## How it works

```
┌─────────────┐   weight   ┌─────────────┐    BLE     ┌──────────────┐
│  Load cell  │ ─────────▶ │    ESP32    │ ─────────▶ │  Android app │
│   + HX711   │   (analog) │  (firmware) │  (GATT,    │    (Mizu)    │
└─────────────┘            └─────────────┘   notify)  └──────────────┘
   esp32-hx711-ble submodule                              hydration-android submodule
```

The bottle's weight drops as you drink. The firmware notifies the new weight ~1×
per second; the app subscribes, derives intake over time, and shows your daily
hydration progress, history, and streaks.

## Repository layout

This is a meta-repo that ties two components together as submodules:

| Submodule | What it is | Stack |
|-----------|-----------|-------|
| [`esp32-hx711-ble`](./esp32-hx711-ble) | Weight-sensor firmware | ESP32 + HX711 + Arduino/C++, BLE GATT |
| [`hydration-android`](./hydration-android) | Consumer-facing mobile app | Kotlin, Jetpack Compose, MVVM + Hilt + Room |

Each submodule has its own README with build and run instructions.

## Status

**Early but real.** The firmware is production-ready BLE; the app implements a
modern Android architecture end to end. The two are not yet wired together over a
live connection — **the app currently runs on mock weight data** behind a sensor
interface, so the BLE integration is a one-implementation swap rather than a
rewrite.

| Component | State |
|-----------|-------|
| BLE firmware (read load cell → notify weight) | ✅ Implemented |
| Android UI (dashboard / history / settings) | ✅ Implemented |
| App architecture (MVVM, Hilt DI, Room, coroutines/Flow) | ✅ Implemented |
| App test coverage (ViewModel, DAO, Compose UI) | ✅ Present |
| App data source | 🟡 Mock data (real sensor swappable via DI) |
| Live BLE link between app and firmware | ⬜ Planned |
| Background polling (WorkManager) | ⬜ Planned |

The app's full learning roadmap and phase breakdown live in
[`hydration-android/LEARN.md`](./hydration-android/LEARN.md).

## Getting started

```bash
# clone with submodules
git clone --recurse-submodules <repo-url>

# firmware  — see esp32-hx711-ble/README.md
cd esp32-hx711-ble && arduino-cli compile --profile esp32

# app       — see hydration-android/README.md (or open hydration-android/ in Android Studio)
cd hydration-android && ./gradlew assembleDebug
```

## License

[MIT](./LICENSE)
