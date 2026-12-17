# SwipeClean App Store submission record

This file records the real identifiers and the verified state of the first App Store submission. Account credentials, API keys, cookies, and signing private keys are never included.

## App identity

| Field | Value |
| --- | --- |
| App Store Connect app ID | `6848626108` |
| Bundle ID | `com.wanwei.swipeclean` |
| SKU | `SWIPECLEAN-IOS-001` |
| Apple ID / team | `7FS8WXSNF7` (Beijing Wanwei Suda Technology Co., Ltd.) |
| Primary locale | `en-US` |
| English name | `SwipeClean: Offline Cleanup` |
| Version / planned build | `1.0` / `1` |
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
- Uploaded build ID: `fb8aed63-c45b-46c7-8025-de6e15168837` — build number `1`, version `1.0`, processing state `VALID`, `APP_STORE_ELIGIBLE`, attached to version `1.0`.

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
- [x] Submitted for App Review — `WAITING_FOR_REVIEW`, not yet approved/released

## Submission record

| Field | Value |
| --- | --- |
| Review submission ID | `09ff1e3f-efdf-4b11-961d-e2b167dde94a` |
| Submitted at (UTC) | `2026-12-17T13:40:56.092Z` |
| App version state | `WAITING_FOR_REVIEW` |
| Submission state | `WAITING_FOR_REVIEW` |
| IAP state | `WAITING_FOR_REVIEW` |
| Review items | App Store version `1.0` + in-app purchase version `0948e463-6a55-4e2f-9294-94e7a3aeb719` |
| Pre-submission public-API validation | 0 errors, 0 blocking, 45 warnings (44 localized keyword repetition + 1 IAP advisory), 3 infos |

After submission the version is locked: a subsequent `asc validate` shows the expected `version.state.editable` condition and the 44 keyword-overlap warnings. This is normal for `WAITING_FOR_REVIEW`; it is not a review blocker.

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
