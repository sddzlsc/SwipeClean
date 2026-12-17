# App Review notes — SwipeClean 1.0 (build 1)

App: SwipeClean: Offline Cleanup (com.wanwei.swipeclean), iPhone, iOS 17.0+, portrait only.
Business model: free download with a complete free core. One optional non-consumable IAP, SwipeClean Pro (com.wanwei.swipeclean.pro, US$4.99 base), unlocks deep smart cleanup and the local audio library. No subscription, ads, account, or cloud.

## No login
There is no account, sign-in, or demo account. Everything is testable without credentials.

## Test the free core
1. On an iPhone with photos/videos in Photos (or a simulator with added media), launch, tap Choose My Photos, and allow Full Access. Limited Access also works: use Add More in Library or Settings.
2. Swipe: left marks deletion, right keeps, up/down changes the item. X, Keep, and info buttons mirror the gestures. Top-right undo reverses the last decision. Videos play/pause on tap; double-tap a photo zooms; long-press opens details.
3. Smart: Find duplicates is free (local SHA-256 photo data and identical-video metadata). Video cleanup and Storage report are free. Review pending deletion shows a preview and requires confirmation.
4. Library: categories, search, filters, multi-select, batch delete/keep/favorite/unfavorite/tag/album/details/unmark. Select menu includes select all, deselect all, invert, and select by date/size/type.
5. Confirming deletion calls the system Photos framework. iOS may show its own confirmation and places items in Recently Deleted. Imported audio is an app-sandbox copy; deleting it does not change the original in Files.
6. Settings: theme, autoplay, sensitivity, up/down direction, browse order, default media type, progress, 50 languages, access status, history, cache/progress reset, privacy policy.

## Test SwipeClean Pro
Product: com.wanwei.swipeclean.pro, non-consumable, US$4.99 base, no trial or renewal.
Entry: Settings → SwipeClean Pro card → See Pro; Smart → Deep smart scan; Library → Audio Library → Unlock Local Audio. Tap Unlock Lifetime Access. The paywall shows Apple's localized price; Restore Purchases is on the same screen and works with the same Apple Account. After purchase, Settings shows Pro unlocked, Deep smart scan works, and Audio Library allows Files import. No account is needed.

## Privacy, permissions, and services
All display, filtering, duplicate detection, quality scoring, Vision classification, and audio handling are on-device. PhotoKit requests set isNetworkAccessAllowed=false; iCloud-only originals are not downloaded. No third-party analytics, ads, tracking, developer server, or remote AI. Network use is limited to Apple StoreKit/App Store for purchase and receipt operations, plus opening GitHub links when tapped. App Privacy is published as Data Not Collected.
Photos read/write is requested after explanatory onboarding and used to browse, favorite, organize, and delete user-confirmed items and add to albums. No camera, mic, contacts, location, or tracking. Limited Photos access is supported.
Privacy: https://github.com/sddzlsc/SwipeClean/blob/main/docs/privacy-policy.md
Support: https://github.com/sddzlsc/SwipeClean/blob/main/docs/support.md

## Localization and testing
No regional feature differences. App UI and store metadata cover all 50 App Store Connect locales; Arabic, Hebrew, and Urdu use RTL layouts. Pricing/availability follow the storefront. Availability covers all territories with new territories enabled.
Automated unit tests cover filters, persistence, image analysis, duplicate grouping, and localization constants. XCUITest covers permission onboarding, swipe keep/undo, exact duplicate scan, Library selection, and language picker. QA ran on iPhone 17 Pro Max Simulator, iOS 26.1, Xcode 26.1.1. Physical-device testing was not performed; only public iOS 17+ APIs are used.
