# SwipeClean QA report — version 1.0 (builds 1 and 2)

Environment: Xcode 26.1.1 / iOS 26.1 Simulator SDK, isolated iPhone 17 Pro Max Simulator named **SwipeClean QA** (UDID `3877B811-8029-4330-8937-9A25F97967F0`), 1320×2868 captures, status bar overridden to 9:41 and battery 100%. The simulator Photos library was seeded with 15 photos, 6 videos and 3 local audio fixtures; two video copies and one photo copy were used for local duplicate tests. No physical-device testing was performed.

## Build 2 performance re-test (2026-12-18)

See [performance-fix-build2.md](performance-fix-build2.md) for the root causes and implementation details. Summary after the tab-loading fixes:

- **8/8 unit tests passed**, including the new O(n²) regression test (`recommendedDeletionIDs` over 20,000 reports in 0.006 s).
- **testCoreFlow passed (27.1 s)**; preview smoke UI test passed with 21 items (20.2 s) and on an isolated iPhone 17 Pro simulator with **506 photos** (21.0 s).
- All visible Library thumbnails loaded on both previews; the 506-photo Library header reported `506 items · 181.9 MB`.
- Build 2 (1.0 build 2, ID `b809285f-556c-48d0-8ac6-4943f180fcf4`) archived, Apple-validated, uploaded and attached. Build 1 review submission was withdrawn and version 1.0 + IAP were resubmitted under `6612fe8c-e1ad-4fb7-a348-6310148fc39c` at `2026-12-18T04:04:52Z` (`WAITING_FOR_REVIEW`).
- TestFlight: build 1 and build 2 Beta App Review both `APPROVED`; public link active; internal group lists both builds.

## Final regression run (after localization)

```text
Executed 7 tests, with 0 failures (0 unexpected) in 0.019 seconds
Test Case '-[SwipeCleanUITests.SwipeCleanUITests testCoreFlow]' passed (27.113 seconds).
** TEST SUCCEEDED **
```

- **7/7 unit tests passed**: filter criteria (type/size/resolution/favorites/pending), date/month filters, local JSON persistence round trip, 50 App Store locales list, dHash stability + Hamming distance, duplicate engine (exact/similar/burst/video), image feature extraction and quality report.
- **testCoreFlow UI test passed**: onboarding/permission handling → Swipe keep → undo → exact duplicate scan → Library selection → Settings → language sheet.
- **testScreenshotLocales UI test passed** for all 50 locales: `1430.644 seconds`. It rebooted/relaunched the app per locale via `-AppleLanguages`/`-AppleLocale`, kept local scan state, and captured Swipe, Smart, Library and paywall screenshots into XCUITest attachments.
- **Screenshot export:** 200 attachments (50 locales × 4), 151 prepared for upload (en-US has 4; other locales have 3 because the paywall screenshot shows the US list price). All 151 reached `COMPLETE` in App Store Connect with 0 failures. Pre-submission `asc validate`: `errors: 0, warnings: 45 (44 keyword-overlap + 1 IAP review-readiness advisory), infos: 3, blocking: 0`.
- **Build validation:** `asc xcode validate` reported `VERIFY SUCCEEDED with no errors, 1 warning` (iOS 26.1 SDK notice with an April 2027 SDK floor). Uploaded build processing state `VALID`; `asc publish appstore` reported `uploaded: true, attached: true, submitted: false` before the explicit review submission.
- **Build 1 App Store submission (superseded, withdrawn):** version + IAP both attached to review submission `09ff1e3f-efdf-4b11-961d-e2b167dde94a`; `WAITING_FOR_REVIEW` at `2026-12-17T13:40:56Z`. It was cancelled on 2026-12-18 to submit build 2. The build 2 submission (see above) is currently waiting for review.

## Resolved QA findings

1. **Library thumbnails showed placeholders.** PhotoKit `.fastFormat` responses returned no usable image; `MediaThumbnail` now requests `.highQualityFormat` (still 420 px thumbnails). Final Library screenshot shows actual image/video thumbnails for all 21 items.
2. **Norwegian locale bundle.** Xcode compiles the `no` localization as `nb.lproj`; `Localizer` now explicitly maps `no` to the `nb` bundle before falling back. The final no screenshot is Norwegian.
3. **Screenshot locale override.** `-AppleLanguages`/`-AppleLocale` are now passed for en-US as well as other locales. Final overview shows each localized UI in its matching locale folder.
4. **Italian/Hebrew/Persian-family UI placeholders.** Fallback translations preserve format placeholders; the String Catalog validator checked 453 keys per locale, placeholder multisets, and newline counts. All 50 locales validated before generating `Localizable.xcstrings`.
5. **Slovenian Store description invalid character.** Replaced the U+FFFD from the machine translation before rebuilding/pushing metadata; `asc metadata validate` returned zero errors.
6. **China mainland compliance requirements.** App Compliance web forms for `SECURITY_ASSESSMENT` and `AI_GENERATED_CONTENT` were pending and blocked review submission; both were answered as not applicable (`COLLECTED_VERIFY_NOT_NECESSARY`) because SwipeClean is offline and does not provide AI-generated/synthetic content. Optional medical-device declaration was also answered false (`COLLECTED`).

## Honest product limitations

- Smart cleanup is local heuristics/Vision analysis, not a generative AI model. Closed-eye detection is a face-landmark heuristic and is presented as a hint. Quality and similarity suggestions are advisory; users must confirm deletion.
- Similar-composition and video-similarity detection rely on lightweight local fingerprints, so results are approximate.
- iCloud-only originals are intentionally not downloaded (privacy/offline constraint); such assets may not produce thumbnails/analysis until made local.
- The US Pro screenshot shows the US$4.99 list price. It is intentionally included only on en-US; actual localized storefront pricing is shown by StoreKit at runtime.

## Residual non-blocking warnings

- 44 metadata warnings: localized keyword fields repeat words from the app name or subtitle. They neither block submission nor hide the metadata; they are ASO optimization suggestions.
- The IAP readiness advisory was cleared by adding the IAP version to the review submission; after submission the IAP state is `WAITING_FOR_REVIEW`. Running `asc validate` after submission now reports `version.state.editable` because the version is locked for review — that is expected, not a submission blocker.
- Info-level advisories remain because public APIs cannot independently verify App Privacy publish state or iPad screenshot needs; the App Privacy “Data Not Collected” state was published earlier and the app targets iPhone only.

## Artifacts

- Source and tests: `SwipeClean/`, `SwipeCleanTests/`, `SwipeCleanUITests/`
- Release archive / signed IPA: `.build/SwipeClean.xcarchive`, `.build/export/SwipeClean.ipa` (git-ignored)
- Localized screenshots: `marketing/screenshots/`, overview `marketing/screenshots_overview.jpg`
- Store metadata: `metadata/`, `marketing/iap_localizations.json`
- Submission record: [docs/app-store-submission.md](app-store-submission.md)
