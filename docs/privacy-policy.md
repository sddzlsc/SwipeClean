# SwipeClean Privacy Policy

**Effective date:** December 17, 2026  
**Developer:** Beijing Wanwei Suda Technology Co., Ltd.  
**App:** SwipeClean for iPhone (bundle ID `com.wanwei.swipeclean`)

## The short version

SwipeClean is built to clean your library **on your iPhone**. We have no account system, no upload server, no advertising SDK, no analytics SDK, and no third-party tracking. We do not collect, sell, rent, or share personal data. Your photos, videos, and imported audio are never sent to us.

## What SwipeClean accesses on your device

1. **Photos and videos in your Photos library.** With your permission (full access or limited access), SwipeClean reads metadata such as capture date, media type, dimensions, duration, favorite status, format, and file size. It also requests preview images and local original data so it can display media and run on-device features such as duplicate detection, quality scoring, and visual classification.
2. **Photos permission for organization.** When you explicitly confirm a favorite, album addition, or deletion, SwipeClean asks the system Photos framework to perform that change. Deleted photos and videos go through the iOS Photos library and normally remain in **Recently Deleted** under Apple's controls.
3. **Audio files you choose to import.** You can pick local audio files through the system file picker. SwipeClean copies the selected files into its private app container so it can list and play them. It does not scan your whole Files library or access files you did not choose.
4. **On-device preferences and library progress.** Swipe decisions, viewed history, tags, undo history, audio favorites, analysis results, deletion records, and settings are stored in SwipeClean's private app container on this iPhone.

Photo library permission text shown by iOS:

> SwipeClean reads your photo library on this iPhone to help you browse, organize, and clean up photos and videos. Nothing is uploaded.

## On-device processing

- Photo quality and similarity analysis runs locally using Apple frameworks (including Vision), CPU image processing, and cryptographic hashing. No image content is transmitted off the device by SwipeClean.
- SwipeClean makes PhotoKit requests with network access disabled. If a photo or video exists only in iCloud and is not available locally, SwipeClean may show an “unavailable offline” state rather than downloading it.
- If you have enabled iCloud Photos, the iOS Photos app may sync your library according to your own Apple settings. That system-level sync is controlled by Apple and your device settings; SwipeClean does not operate an iCloud service or receive your library.
- SwipeClean contains no server backend and no third-party analytics, advertising, crash-reporting, attribution, or tracking SDK. It makes no developer-operated network requests.

## Purchases

SwipeClean Pro is an optional one-time, non-consumable purchase handled by Apple through StoreKit 2. Apple processes payment, receipts, refunds, and Family Sharing. SwipeClean receives only the product information and entitlement status needed to unlock Pro; we never see your payment card details. Apple's handling of purchase data is described in Apple's Privacy Policy.

The App Store, StoreKit, and iOS may use network connections for purchases, restoration, receipts, and store services. SwipeClean's core photo and video cleanup works without an account and without a developer server.

## What we do not collect

We do not collect or transmit:

- photos, videos, audio files, thumbnails, face data, or image-derived labels;
- contacts, location, advertising identifiers, device identifiers for tracking, or usage analytics;
- names, email addresses, phone numbers, or account credentials (there is no SwipeClean account);
- search history or content of tags/progress stored locally by the app.

We do not sell data. We do not use data for tracking across apps or websites. We do not use third-party artificial-intelligence services or remote inference APIs.

## Retention and your controls

Local app data stays on your iPhone until you remove it. In **Settings → Photos & data** you can:

- clear the analysis cache;
- reset organization progress;
- clear deletion history;
- erase all local SwipeClean data, including imported audio copies.

You can also delete the app. Photos and videos that you deleted through the system Photos library remain subject to Apple's **Recently Deleted** behavior, independent of SwipeClean's local data. Imported audio lives only as a copy in SwipeClean's container; the original file in Files is not modified by import.

You can change Photos access at any time in iOS Settings or by using the limited-library picker. If access is limited, SwipeClean sees only items you have shared with it.

## Security

SwipeClean uses the iOS app sandbox, system PhotoKit authorization, and Apple's StoreKit for payment. No method of storage is perfectly secure, but SwipeClean minimizes risk by not having an account, developer server, or upload channel. You are responsible for protecting access to your unlocked iPhone and backups.

## Children's privacy

SwipeClean is not directed to children under 13 (or the equivalent minimum age in your country). We do not knowingly collect personal information from children. The app's App Store age rating is set through Apple's age-rating questionnaire.

## International users

Because the developer does not collect or receive your media or personal data, there is no developer-side international transfer of that data. Apple's App Store and purchase services are provided by Apple entities under Apple's privacy policy.

## Changes

We may update this policy as the app evolves. The effective date above will change, and the updated Markdown document will be published at this URL. If a future version introduces any data collection or online service, we will describe it clearly and, where required, ask for your consent before it is used.

## Contact

- Privacy questions or requests: open an issue at https://github.com/sddzlsc/SwipeClean/issues or email **sddzlsc@163.com**.
- General support: https://github.com/sddzlsc/SwipeClean/blob/main/docs/support.md

This policy applies to the SwipeClean iOS app and its on-device processing. Apple's Standard End User License Agreement applies to your use of the app: https://www.apple.com/legal/internet-services/itunes/dev/stdeula/
