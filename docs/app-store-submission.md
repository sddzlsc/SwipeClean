# SwipeClean App Store submission record

This file records the real identifiers and the verified state of the App Store submission, including the build-2 performance replacement. Account credentials, API keys, cookies, and signing private keys are never included.

## App identity

| Field | Value |
| --- | --- |
| App Store Connect app ID | `6848626108` |
| Bundle ID | `com.wanwei.swipeclean` |
| SKU | `SWIPECLEAN-IOS-001` |
| Apple ID / team | `7FS8WXSNF7` (Beijing Wanwei Suda Technology Co., Ltd.) |
| Primary locale | `en-US` |
| English name | `SwipeClean: Offline Cleanup` |
| Version / submitted build | `1.0` / `2` (build 1 superseded after user-reported tab loading slowness) |
| Version resource ID | `1bbc1477-d1b0-4572-8375-e49b1d911f7f` |
| App Info ID | `da2aac2b-3e86-4dca-8e60-95406d5b75d2` |
| en-US version localization ID | `f18f729e-a234-4ee7-be80-56c5366e9dad` |
| en-US app info localization ID | `46d77c60-41cc-4a92-b978-3e87860a67f5` |
| Platform | iOS, iPhone only, portrait, minimum iOS 17.0 |
| Primary category | Utilities |
| Secondary category | Photo & Video |
| Content rights | Does not use third-party content |
| Age rating | 4+ (all questionnaire answers set to none/false) |
| App price | Free (US base price $0.00) |
| App availability | All territories, available in new territories |
| App Privacy | Data Not Collected — published |

## In-App Purchase

| Field | Value |
| --- | --- |
| Product ID | `com.wanwei.swipeclean.pro` |
| Reference name | `SwipeClean Pro Lifetime` |
| Type | Non-consumable (one-time purchase) |
| IAP resource ID | `6848639816` |
| IAP version ID | `0948e463-6a55-4e2f-9294-94e7a3aeb719` |
| en-US IAP localization ID | `490d93a2-96c1-4698-b8a1-2f2bae7655a4` |
| Base territory / price | United States / US$4.99 |
| Family Sharing | Enabled |
| Subscription | None |
| Localized IAP name/description | 50 locales in `marketing/iap_localizations.json` |
| `StoreKit` local test file | `SwipeClean/Resources/SwipeClean.storekit` |

## Public URLs

- Privacy Policy (GitHub Markdown): https://github.com/sddzlsc/SwipeClean/blob/main/docs/privacy-policy.md
- Support (GitHub Markdown): https://github.com/sddzlsc/SwipeClean/blob/main/docs/support.md
- Marketing URL: https://github.com/sddzlsc/SwipeClean
- Standard EULA: https://www.apple.com/legal/internet-services/itunes/dev/stdeula/

## Store metadata and localization

- Canonical metadata: `metadata/app-info/<locale>.json` and `metadata/version/1.0/<locale>.json` for all 50 App Store Connect locales.
- Fields: localized subtitle, description, keywords, promotional text, support URL, marketing URL, and privacy-policy URL. The first-version What's New field is intentionally omitted because App Store Connect rejects editing it before a build is attached.
- App name is the global brand descriptor `SwipeClean: Offline Cleanup` for every locale.
- In-app UI uses `SwipeClean/Resources/Localizable.xcstrings` with 453 keys and 50 locales; `InfoPlist.xcstrings` localizes the photo library usage description.
- Right-to-left layout is enabled for `ar-SA`, `he`, and `ur-PK`.
- Screenshot captions and App Review notes are also localized/archived in `marketing/`.

## Screenshots

- Captured from the built app in an isolated iPhone 17 Pro Max Simulator, iOS 26.1 (`1320×2868`, accepted App Store Connect display type `APP_IPHONE_67`).
- Per-locale set: `01_swipe.jpg`, `02_smart_cleanup.jpg`, `03_library.jpg`, plus `04_pro.jpg` for en-US only (so the US$4.99 price screen is not shown against other storefront prices). 151 images total: 50 locales × 3 + en-US Pro.
- All 151 images reached `COMPLETE` in App Store Connect; 0 failures.
- See `marketing/screenshots/` and `marketing/screenshots_overview.jpg`.

## Signing and build

- Signing assets fetched with `asc signing fetch`.
- Active App Store provisioning profile: `IOS_APP_STORE-20261217-com.wanwei.swipeclean`, UUID `1ed378b6-8f60-44d1-bc29-ffc3369a6788`; installed locally.
- Signing certificate in profile: Apple Distribution, SHA-1 `F874150A08E3023504693517996D5F49AA06BC63` (team `7FS8WXSNF7`).
- No private keys, `.p12` files, cookies, or API keys are committed.
- Release archive: `.build/SwipeClean.xcarchive`; signed IPA `.build/export/SwipeClean.ipa`.
- `asc xcode validate` succeeded (one non-blocking warning about the iOS 26.1 SDK and a future April 2027 SDK floor).
- Current build ID: `b809285f-556c-48d0-8ac6-4943f180fcf4` — build number `2`, version `1.0`, processing state `VALID`, `APP_STORE_ELIGIBLE`, attached to version `1.0`.
- Previous build ID: `fb8aed63-c45b-46c7-8025-de6e15168837` — build number `1`, version `1.0`; superseded by build 2 after the tab-loading performance fix.
- Build 2 verification: unit tests 8/8, core UI flow passed, large-library simulator smoke (506 photos) passed, Release IPA validated by Apple (only the non-blocking April 2027 SDK-floor notice).

## Submission checklist

- [x] Bundle ID registered (`83HAX32YP6`)
- [x] App record created
- [x] App name, subtitle, descriptions, keywords and localization (50 locales)
- [x] Free price and worldwide availability
- [x] Age rating (4+) and content rights
- [x] App Privacy: Data Not Collected, published
- [x] Review contact and review notes
- [x] StoreKit 2 product definition and local StoreKit test configuration
- [x] Non-consumable IAP created with US$4.99 price and en-US localization
- [x] IAP localized in all 50 locales and review screenshot uploaded (`cda49069-95bd-47ae-b7fc-894659b31ac2`)
- [x] Release build archived, signed, validated, uploaded and processed
- [x] Version screenshots uploaded — 50 locale sets, 151 images, all COMPLETE
- [x] Build attached to version 1.0
- [x] Pre-submission `asc validate` zero errors, zero blockers (44 keyword-overlap warnings plus 1 IAP advisory until the IAP was added to the submission; the IAP is now `WAITING_FOR_REVIEW`)
- [x] Build 2 re-archived, validated, uploaded, processed and attached — 1.0 (2) submitted for App Review and `WAITING_FOR_REVIEW`, not yet approved/released

## Submission record

| Field | Value |
| --- | --- |
| Review submission ID | `6612fe8c-e1ad-4fb7-a348-6310148fc39c` |
| Submitted at (UTC) | `2026-12-18T04:04:52.353Z` |
| Current build | `b809285f-556c-48d0-8ac6-4943f180fcf4` — version 1.0, build 2 |
| App version state | `WAITING_FOR_REVIEW` |
| Submission state | `WAITING_FOR_REVIEW` |
| IAP state | `WAITING_FOR_REVIEW` |
| Review items | App Store version `1.0` + in-app purchase version `0948e463-6a55-4e2f-9294-94e7a3aeb719` |
| Pre-submission public-API validation | 0 errors, 0 blocking, 45 warnings (44 localized keyword repetition + 1 IAP advisory), 3 infos |

After submission the version is locked: a subsequent `asc validate` shows the expected `version.state.editable` condition and the 44 keyword-overlap warnings. This is normal for `WAITING_FOR_REVIEW`; it is not a review blocker.

**Build 1 history:** submission `09ff1e3f-efdf-4b11-961d-e2b167dde94a` was submitted on `2026-12-17T13:40:56.092Z` and remained `WAITING_FOR_REVIEW`. On 2026-12-18 the user reported slow tab loading; build 1 was withdrawn (cancelled, submission state `COMPLETE`) and build 2 was attached and resubmitted under submission `6612fe8c-e1ad-4fb7-a348-6310148fc39c`. The IAP returned to `READY_TO_SUBMIT`, was re-added to the new submission, and is again `WAITING_FOR_REVIEW`. The pre-submission build-2 validation was 0 errors / 0 blockers.

## TestFlight public beta

| Field | Value |
| --- | --- |
| Public TestFlight link | https://testflight.apple.com/join/qmszfdRb |
| Beta group | `SwipeClean Testers` (`fe750e98-2e2d-426a-ae46-552ee80e1131`, external) |
| Public link ID | `qmszfdRb` (enabled; tester limit 1000; feedback enabled) |
| Builds in group | `fb8aed63-c45b-46c7-8025-de6e15168837` — version 1.0, build 1; `b809285f-556c-48d0-8ac6-4943f180fcf4` — version 1.0, build 2 |
| Beta App Review detail | `6848626108` (contact filled; no demo account required) |
| Beta app description / feedback email | Set for en-US; feedback goes to `sddzlsc@163.com` |
| What to Test | en-US and Chinese testing instructions saved on build 1 |
| Beta App Review submissions | build 1 `fb8aed63-…` — **APPROVED**; build 2 `b809285f-…` — **APPROVED** |
| Internal beta group | `SwipeClean Internal` (`e6c2ac92-5c66-4c02-b543-d07dc46d2ddc`, internal, access-all-builds) |
| Internal tester invite | `sddzlsc@163.com` — tester `25eb74ac-252d-42f0-a911-c797a95ff816`, state `INVITED`; invitation `5d954baa-7b39-43e5-b285-a6273fd695eb` |

The public link is now active: Beta App Review approved build 1 and then build 2. Opening the link installs build 2 (the performance fix) through TestFlight on an iPhone running iOS 17 or later (iPhone 15 Pro is supported). TestFlight from the App Store is required; no UDID or developer account is needed.

For immediate access, the account-holder email `sddzlsc@163.com` was also added as an internal tester and an invitation email was sent; the internal group has access to all builds and already lists both build 1 and build 2. Open the invitation on the iPhone signed in with that Apple ID to accept and install the latest build 2.

### Web-only compliance declarations collected (required before submission)

- `SECURITY_ASSESSMENT` (China mainland): not applicable/declared false → `COLLECTED_VERIFY_NOT_NECESSARY`.
- `AI_GENERATED_CONTENT` (China mainland): not applicable/declared false → `COLLECTED_VERIFY_NOT_NECESSARY`. SwipeClean performs on-device classification/analysis but provides no generated or synthetic content service.
- `MEDICAL_DEVICE` (EEA/UK/USA): not a regulated medical device → `COLLECTED`. This one was optional.

The submission is now with Apple. Approval and general public availability have not yet occurred; App Store review normally takes hours to days. First release is set to release automatically after approval (`AFTER_APPROVAL`).

## Commands used

```bash
asc metadata validate --dir metadata
asc metadata push --app 6848626108 --version 1.0 --platform IOS --dir metadata
asc iap pricing availability set --iap-id 6848639816 --all-territories
asc iap versions localizations import --version-id 0948e463-6a55-4e2f-9294-94e7a3aeb719 --file marketing/iap_localizations.json --confirm
asc screenshots upload --app 6848626108 --version 1.0 --path marketing/screenshots --device-type IPHONE_67
asc review submissions-create --app 6848626108 --platform IOS
asc review items-add --submission <SUBMISSION_ID> --item-type appStoreVersions --item-id <VERSION_ID>
asc review items-add --submission <SUBMISSION_ID> --item-type inAppPurchaseVersions --item-id <IAP_VERSION_ID>
asc review submissions-submit --id <SUBMISSION_ID> --confirm
```
