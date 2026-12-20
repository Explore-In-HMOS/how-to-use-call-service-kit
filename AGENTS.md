# How To Use Call Service Kit

HarmonyOS smart watch codelab for VoIP calls with Call Service Kit (`voipCall`). The start page has two buttons: "Incoming call" reports a ringing voice call from "Jack" with the system banner, "Outgoing Call" reports a dialing call and opens the in-call page. The in-call page (`VoipCallPage`, run by `VoipCallAbility`) shows the caller and state, answer/reject on ringing, and mute, hang-up and an `AVCastPicker` audio route button during the call. System call UI events (answer, reject, hang-up, mute, speaker) are handled on the start page; calls time out after 60 s. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, state shared through `AppStorage` |
| SDK | HarmonyOS 5.1.0(18), compatible (`build-profile.json5`; no `targetSdkVersion`); hvigor model 5.1.0 |
| Kits | Call Service Kit (`voipCall`), Telephony Kit (`observer` `callStateChange`), AVSession Kit (`AVCastPicker`), Image Kit (placeholder avatar `PixelMap`), Ability Kit (`abilityAccessCtrl`, `bundleManager`), Basic Services Kit |
| SysCaps | `entry/src/main/syscap.json` adds `SystemCapability.Telephony.VoipCallManager` |
| Permissions | None declared; `VoipCallPage` requests `ohos.permission.MICROPHONE` at runtime |
| Bundle | `com.hmosdemos.wearable.how_to_use_call_service_kit` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Incoming/outgoing buttons, `voipCall.on('voipCallUiEvent')` handler, 60 s timeouts; call IDs are `<bundleName>.<n>` |
| `entry/src/main/ets/pages/VoipCallPage.ets` | In-call UI driven by `@StorageLink('voipCallState')` and friends; reports state and audio changes; terminates `VoipCallAbility` 1 s after disconnect |
| `entry/src/main/ets/entryability/VoipCallAbility.ets` | Loads `VoipCallPage`; `handleWantCallId` syncs `AppStorage` from the `VoIPCallId` want parameter |
| `entry/src/main/ets/entryability/EntryAbility.ets` | Loads `Index`, stores its context as `AbilityContext` |
| `entry/src/main/ets/model/CallDataManager.ets` | Singleton call list (add, remove, update state) |
| `entry/src/main/ets/model/TypeUtils.ets` | `DefaultCallData` |
| `entry/src/main/resources/base/media/ic_public_*.svg` | Answer, video answer, hang-up, mute icons |

## How the call flow works

- The app reports every state change with `voipCall.reportCallStateChange` and mirrors it in `AppStorage` (`voipCallId`, `voipCallState`, `voipCallType`, `voipCallMuteState`, `isVoiceAnswerSupported`).
- `reportIncomingCall`/`reportOutgoingCall` name `abilityName: 'VoipCallAbility'`, and the outgoing path starts it with `startAbility`. `module.json5` declares only `EntryAbility`; add `VoipCallAbility` to `abilities` or the in-call page cannot open.
- `getCallStateLabel` returns `$r(...).toString()`, which is not the resolved string; use `getContext().resourceManager.getStringSync` or pass the `Resource` to `Text`.
- There is no real media path: the sample only drives the system call UI.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a physical watch (VoIP call management is a device capability). Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- Unsubscribe `voipCallUiEvent` in `aboutToDisappear` (already done) and keep `AppStorage` keys identical across pages and abilities.
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
