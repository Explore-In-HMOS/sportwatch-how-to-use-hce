# How To Use HCE

SportWatch sample of a contactless payment flow with NFC host card emulation (HCE). The user adds or removes a demo card; when a payment terminal sends an APDU command, the app answers with a dummy response, uses up one stored key (SUK) and shows a success page, or a "No suk left" page when none remain. No real payment is made. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | SportWatch, `deviceType: ["liteWearable"]` in `config.json` |
| Language | JavaScript with HML and CSS (lite JS framework, FA model). Not ArkTS: there is no `.ets` code and no `module.json5` |
| SDK | Compatible 4.0.0(10), target 5.1.1(19) (`build-profile.json5`) |
| System modules | `@ohos.nfc.cardEmulation` (`HceService`), `@ohos.router`, `@system.file`, `@system.storage` |
| Permissions | `ohos.permission.NFC_CARD_EMULATION` |
| Supported devices (README) | Huawei Watch GT 4/5/6, GT 4/5 Pro, Watch Fit 3/4, Watch D2, Watch Ultimate |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/config.json` | App and module config: bundle name, device type, ability, page list, permissions |
| `entry/src/main/js/MainAbility/app.js` | Creates the SUK folder on start |
| `entry/src/main/js/MainAbility/util/hce.js` | HCE service: AID list, `hceCmd` handler, dummy response, page routing |
| `entry/src/main/js/MainAbility/util/dataStore.js` | Card and SUK files (`@system.file`) |
| `entry/src/main/js/MainAbility/util/keyStore.js` | Read, write and delete helpers over `@system.storage`; plain key-value storage, not a secure key store |
| `entry/src/main/js/MainAbility/common/js/router.js` | `go(uri, params)` wrapper over `router.replace` |
| `entry/src/main/js/MainAbility/pages/index/` | Card name with Add Card and Remove buttons |
| `entry/src/main/js/MainAbility/pages/cardTransferSuccess/` | Success page with the remaining SUK count; swipe right to go back |
| `entry/src/main/js/MainAbility/pages/noSuk/` | Shown when the card has no SUK left; swipe right to go back |

## Before it runs

- The AID list exists twice and must match: `paymentAid` in `util/hce.js` and `metaData.customizeData` in `config.json`.
- `util/hce.js` passes `com.hmosdemos.hcepaymentlite` to `HceService.start` and `stop`, but the bundle name in `config.json` is `com.hmosdemos.lite_wearable.how_to_use_hce`. Align them before testing HCE.
- The real terminal exchange is not implemented: see `TODO: make payment` in `util/hce.js`.

## How the payment flow works

- Add Card writes `internal://app/card.json`, stores `cardName` in `@system.storage`, and creates five empty SUK files `internal://app/suks/<n>.json`.
- `hce()` loads the card and the SUK with the lowest index into module variables, then starts the service and registers `hceCmd`. It runs on every `onInit` of the index page and after Add Card.
- On `hceCmd` with a card and a SUK: send the dummy response ending in `0x90 0x00`, delete that SUK, clear the module state, open `cardTransferSuccess`. Returning to the index page loads the next SUK.
- `dataStore.js` and `keyStore.js` return values set inside `success` callbacks, so they rely on those callbacks running synchronously. Do not port this pattern to asynchronous APIs.
- Remove deletes the card, its name and all SUK files, but `deleteHce()` only clears variables; it does not stop the service.

## Build and run

1. Open the repository root in DevEco Studio 5.1.1 or later (`modelVersion` 5.1.1 in `hvigor/hvigor-config.json5`) and let it sync.
2. UI work: open a page `.hml` file and use the Previewer. It cannot receive APDU commands.
3. The payment flow needs a physical SportWatch with NFC and a card reader or payment terminal that selects one of the AIDs.
4. `signingConfigs` is empty in `build-profile.json5`; set up signing locally before installing on a watch. Device setup: [Run on a SportWatch](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#6-run-on-a-sportwatch).
5. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools. There are no tests in the repo.

## Conventions

- Lite JS only: `@system.*` modules and the `@ohos.*` modules already used here (`nfc.cardEmulation`, `router`). No `@kit.*` imports, no ArkUI components.
- Keep card data and keys out of logs and plain files if this is extended beyond the demo.
- A new page needs its `.hml`, `.css` and `.js` files plus an entry in `module.js[0].pages` of `config.json`.
- Write "SportWatch" in this repo, not the older platform name. Keep `liteWearable` in `config.json` and `lite_wearable` in the bundle name: they are identifiers.
- Write "HarmonyOS", with no suffix and no space.
- The first line of `README.md` is the catalog index note; keep it first. Title-case "How To ..." in every word.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
