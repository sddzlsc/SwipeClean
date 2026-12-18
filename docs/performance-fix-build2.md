# SwipeClean performance fix — build 2

Report: tab media loading (Swipe, Smart, Library) felt slow on iPhone 15 Pro. This document records the causes found in code and the changes shipped in **version 1.0 (build 2)**.

## Root causes

1. **Whole photo library + resource metadata loaded synchronously on the main thread.**
   `AppModel.refreshLibrary()` called `PhotoLibraryService.fetchItems()` directly on the main actor. For every PHAsset it called `PHAssetResource.assetResources(for:)` and read `fileSize` via KVC inside the same `enumerateObjects` loop. On a real multi-thousand-item library this blocks the run loop before the first item is published, so all three media tabs appear frozen.
2. **Startup waited for StoreKit before loading the local library.**
   `AppModel.start()` awaited `StoreKitManager.start()` (product lookup) before refreshing the local library, adding network-dependent latency to an offline-first screen.
3. **Full library refresh ran on every scene activation.**
   `handleAppActive()` called `refreshLibrary()` whenever the app became active — Control Center, permission alerts, app switching — re-enumerating every asset even when Photos had not changed.
4. **O(n²) Smart summary calculation.**
   `recommendedDeletionIDs` looked up the key of every recommended `QualityReport` by scanning the whole dictionary with `first(where:)`. After a deep scan with thousands of reports, every SmartView body evaluation became quadratic, freezing the Smart tab.
5. **LibraryView re-filtered and re-sorted the entire library repeatedly.**
   `visibleItems` was a computed property read by header, content, selection and byte totals. Each read copied, filtered and sorted the full item array; the default newest sort was also unnecessary because `items` was already newest-first.
6. **O(n) lookups during Swipe drags.**
   `currentItem` searched `model.items` by id on every dragOffset body update. Also the default newest `swipeQueue` re-sorted the whole library.
7. **Thumbnail requests were not cached.**
   Every LazyVGrid cell creation called `PHAsset.fetchAssets(withLocalIdentifiers:)` again and re-requested a high-quality 420 px image, even when the same thumbnail had just been shown.

## Fixes

- `PhotoLibraryService.loadBaseSnapshot()` enumerates PHAssets with only cheap asset properties on a detached background task. `refreshLibrary` publishes these base items immediately; an asset-id lookup table is installed for O(1) image/video requests.
- Original filename/format/size are read on a background task in a 160-item priority batch, then 1500-item batches. Results are published progressively; already-cached metadata is reused across refreshes. `MediaItem.metadataLoaded` marks pending records.
- `AppModel.start()` now launches StoreKit in an independent Task; the local library loads without waiting for StoreKit network work. The redundant audio rescan on startup was removed (audio loads concurrently with the photo snapshot).
- `handleAppActive()` compares `PHPhotoLibrary.currentChangeToken` with the token from the last completed load and skips unchanged refreshes. Tokens are refreshed after our own delete/favorite/album mutations.
- `recommendedDeletionIDs` is a direct dictionary loop (O(n)); `sortedQualityReports()` caches low-score-first ordering and invalidates automatically when reports change.
- `LibraryView.computeVisibleItems()` is computed once per body, skips the sort in the default newest mode, and selection/byte totals are derived from that one snapshot.
- `AppModel` maintains an `itemByID` dictionary (rebuilt once per `items` assignment) and `SwipeView` / detail views use `model.item(withID:)`. `swipeQueue` skips sorting when the default newest order is already satisfied.
- `PhotoLibraryService` has an in-memory `NSCache` for 420 px thumbnails (300 items / ~100 MB), and `MediaThumbnail` uses it. Full-screen images still request high-quality 1800 px data. (Attempting `.fastFormat` for thumbnails on the simulator produced blank grid cells, so thumbnails were kept on high-quality delivery.)
- Scan actions wait for metadata enrichment to finish before reading byte sizes.

## Verification

- Unit tests: **8/8 passed**, including the new `PerformanceRegressionTests.testRecommendedDeletionIDsScalesLinearlyWithManyReports` (20,000 reports, 5,000 recommended; 0.006 s on the simulator test host).
- UI core flow: **passed (27.1 s)** after the changes.
- Preview smoke UI test (`testScreenshotPreview`) passed with 21 items (20.2 s) and on an isolated iPhone 17 Pro simulator with **506 photos** (21.0 s). Both screenshots show loaded thumbnails for all visible cells; Library header reported `506 items · 181.9 MB`.
- Final Release archive: version 1.0, build **2** (build ID `b809285f-556c-48d0-8ac6-4943f180fcf4`); IPA validated by Apple and uploaded. Build 2 is attached to App Store version 1.0 and included in both TestFlight groups; Beta App Review for build 2 is `APPROVED`.
- Build 1 App Store submission was withdrawn (cancelled) and build 2 was resubmitted with the Pro IAP as review submission `6612fe8c-e1ad-4fb7-a348-6310148fc39c` at `2026-12-18T04:04:52Z`. Current state: `WAITING_FOR_REVIEW`.
