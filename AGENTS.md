# How To Create Pin Input

HarmonyOS smart watch codelab with a 4-digit PIN entry screen. Four `Box` text cells show the digits, while the real input is a hidden `TextInput` (`InputType.Number`, `maxLength(4)`, width and height 0, opacity 0) that takes focus by default and when the row of boxes is tapped. An `ArcButton` "Verify" at the bottom edge shows a "Please fill the area" error when fewer than 4 digits are entered. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page |
| SDK | HarmonyOS 5.1.0(18), compatible (`build-profile.json5`; no `targetSdkVersion`) |
| Kits | ArkUI (`ArcButton`, `ArcButtonOptions`, `ColorMetrics`), Performance Analysis Kit (`hilog` in the logger) |
| Permissions | None |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | `VerificationWindowPage` (hidden `TextInput`, `updateBoxValues`, `ArcButton`) and the `Box` cell component |
| `entry/src/main/ets/common/constants/Constants.ets` | `FULL_PARENT` size constant |
| `entry/src/main/ets/common/utils/Logger.ets` | `hilog` wrapper (not used by the page) |
| `entry/src/main/resources/base/media/error.*` | Error icon shown below the boxes |

## How the input works

- Only the hidden `TextInput` receives keystrokes; `onChange` copies the text into `boxValues`, one character per box.
- Tapping the box row calls `focusControl.requestFocus('otpInput')`; keep the `id('otpInput')` in sync if you rename it.
- "Verify" has no success action: with 4 digits nothing happens. Add the real check there.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
