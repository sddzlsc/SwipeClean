# SwipeClean Support

SwipeClean helps you sort photos, videos, and locally imported audio with full-screen swipes, batch tools, and private on-device analysis.

## Contact

- **GitHub Issues:** https://github.com/sddzlsc/SwipeClean/issues
- **Email:** sddzlsc@163.com
- **Privacy Policy:** https://github.com/sddzlsc/SwipeClean/blob/main/docs/privacy-policy.md

When reporting an issue, please include your iPhone model, iOS version, app version (Settings → About shows the build), and what you expected to happen. Do not attach private photos or audio.

## Getting started

1. Open SwipeClean and tap **Choose My Photos**.
2. Allow photos access. You can choose **Full Access** or **Limited Access**. With limited access, use **Add More** in Library or Settings → Photos & data to update the selection.
3. On the Swipe tab, swipe left to mark an item for deletion, right to keep it, up for the next item, and down for the previous item. The same actions are available as buttons for accessibility.
4. Deletions are not immediate: marked items wait in **Pending Deletion**. Confirm there, or use Library / Smart Cleanup actions, to move photos and videos to the system Photos **Recently Deleted** folder.

## Frequently asked questions

**Is SwipeClean free?**  
Yes. The core photo/video browser, swipe sorting, undo, multi-select, batch delete/keep/favorite/tag/album, filters, sorting, exact duplicate photos, and large-video cleanup are free. SwipeClean Pro is a one-time, non-consumable purchase that unlocks the deep smart scan (similar media, bursts, quality scoring, smart library labels) and the local audio library. There is no subscription.

**How do I restore my Pro purchase?**  
Open Settings → SwipeClean Pro → See Pro, or any Pro upgrade prompt, and tap **Restore Purchases**. Use the same Apple Account that made the purchase. Purchases can also be restored after reinstalling. Refunds and billing are handled by Apple; use your Apple Account purchase history or reportaproblem.apple.com.

**Does SwipeClean upload my photos?**  
No. There is no account, no developer server, no analytics SDK, and no tracking. PhotoKit requests are made local-only. Smart analysis runs on the iPhone. Apple's StoreKit may use the network to process a purchase, but your media is not sent to us. See the Privacy Policy for details.

**Why do some photos show “not available offline”?**  
Those items are stored only in iCloud and have no local original. SwipeClean deliberately does not download them. You can make them available through the Photos app if you want to see them offline.

**Where do deleted photos and videos go?**  
They are deleted through the system Photos library, so iOS may place them in **Recently Deleted** for a limited period. You can recover them there using the Photos app. The system may ask you to confirm deletion. SwipeClean cannot recover items after Apple's Recently Deleted retention period or after you empty Recently Deleted.

**I imported audio. Where is the original file?**  
SwipeClean copies the chosen file into its private app storage. The original in the Files app is not changed. Deleting imported audio inside SwipeClean removes the app's copy but does not delete the original in Files.

**How do I switch language or theme?**  
Open Settings → Language to choose one of 50 languages, or Settings → Appearance for System / Light / Dark. SwipeClean follows the iPhone language when Language is set to System language.

**How do I erase my progress?**  
Open Settings → Photos & data. You can clear the analysis cache, reset organization progress, clear deletion history, or erase all local SwipeClean data. These actions do not change your Photos library or originals in Files.

**The app shows Limited Access and not all photos.**  
iOS lets you share only some photos. In Settings → Photos & data tap **Add More**, or open iOS Settings → Photos → SwipeClean and allow more items. You can also choose Full Access.

**A scan found nothing.**  
Exact duplicate scanning needs identical photo bytes or identical video metadata (resolution, rounded duration, file size). Similar photos, bursts, screenshots with similar composition, and quality suggestions require SwipeClean Pro's deep smart scan. Run it while the app is open; large libraries take longer and analysis stays on-device.

**Accessibility.**  
Swipe actions have equivalent buttons with VoiceOver labels. Dynamic Type, Reduce Motion-friendly transitions, and right-to-left layouts for Arabic, Hebrew, and Urdu are supported. If you need another accommodation, please open an issue.

## Legal

- Privacy Policy: https://github.com/sddzlsc/SwipeClean/blob/main/docs/privacy-policy.md
- Terms of Use (Apple Standard EULA): https://www.apple.com/legal/internet-services/itunes/dev/stdeula/
- Credits: https://github.com/sddzlsc/SwipeClean/blob/main/docs/credits.md
