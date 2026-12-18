# SwipeClean

**像刷短视频一样整理照片、视频和音频。完全是本地运行，不上传、不登录、不追踪。**

SwipeClean 是一个原生 SwiftUI / iOS 17+ 应用：全屏卡片上滑下一个、下滑上一个、左滑标记删除、右滑保留；支持批量管理、本机重复/质量检测、视频清理、音频导入、存储报告、完整筛选与安全删除。免费核心 + StoreKit 2 一次性买断 Pro。

> 当前仓库包含应用源码、测试、App 图标、商店截图母版、50 个 App Store 本地化文案、隐私政策/支持文档与上架自动化记录。

## 已实现的核心功能（MVP 15/15）

- [x] 读取 iPhone 照片库（PhotoKit，支持完全访问、受限访问、拒绝/恢复）
- [x] 读取照片和视频（本地请求，`isNetworkAccessAllowed = false`）
- [x] 全屏媒体卡片（照片/视频/音频）
- [x] 上下滑动切换（可反转方向、可调灵敏度）
- [x] 左滑标记删除、右滑保留（支持按钮、触感、叠层印章）
- [x] 撤销上一次决策（持久化撤销栈，支持批量操作）
- [x] 全选、取消全选、反选、多选与按日期/大小/类型批量选择
- [x] 批量删除（带预览确认，照片/视频进入系统“最近删除”）
- [x] 按照片/视频/音频及 18 个智能分类浏览
- [x] 按文件大小、日期、时长、名称排序
- [x] 重复照片检测（内存内 SHA-256 精确匹配；Pro 增加相似、连拍、不同分辨率）
- [x] 大文件 / 长视频 / 录屏 / 分辨率视频清理与统计
- [x] 完全离线运行（无上传服务器、无第三方分析 SDK、无追踪）
- [x] StoreKit 2 `com.wanwei.swipeclean.pro` 一次性买断与恢复购买
- [x] 全库本地数据：进度、待删除、标签、收藏（音频）、删除记录、空间释放统计

## 功能地图

| 模块 | 实现 |
| --- | --- |
| Swipe | 全屏照片缩放（双击 2.15×）、自定义 AVPlayer 视频卡片、音频卡片、随机顺序、媒体类型筛选、进度计数、长按详情、撤销、自动保存 |
| Smart | 免费精确重复（照片字节 SHA-256 / 视频元数据签名）、大视频、存储报告；Pro 深度扫描（dHash 相似、不同分辨率、连拍、重复截图、视频相似）、质量评分（清晰度/分辨率/曝光/居中/闭眼风险）、Vision 分类 |
| Library | “全部媒体”与 18 个分类、搜索（文件名/标签/类型/格式）、多条件筛选（类型/格式/年/月/日期范围/大小/时长/照片分辨率/收藏/待删除/排序）、3 列网格、长按多选、批量收藏/标签/相册/保留/删除/取消标记、批量详情 |
| Audio | 仅本地导入（系统文件选择器，`UTType.audio`）、复制到应用沙盒、播放/暂停/±15 秒/拖动、列表排序、时长/大小/格式显示、分类（收藏/长音频/短片段）、批量收藏/删除 |
| Pending Deletion | 预览条 + 待删除列表、全选/取消全选、单条撤销标记、批量撤销、二次确认、删除后记录 |
| Settings | 外观（系统/浅色/深色）、自动播放、灵敏度、上下方向、浏览排序、默认媒体类型、进度开关、50 语言、照片权限状态/受限选择器、删除记录、清理缓存、重置进度、清除本机数据、隐私政策链接 |
| Pro | 免费核心完整可用；Pro 解锁深度智能扫描（相似媒体/连拍/质量/分类标签）和本地音频库，一次性付费、无订阅 |

## 隐私与权限

- Info.plist 仅声明 `NSPhotoLibraryUsageDescription`。用途：浏览、整理、收藏、移入相册、删除用户选择的照片/视频。
- App 不访问相机、麦克风、定位、通讯录；没有注册/登录；没有第三方分析、广告或崩溃 SDK。
- 所有 AI 分析（Vision、CPU 图像特征）在 iPhone 上运行。图像分析仅使用压缩预览与本地数据。
- `PHImageManager` 的所有图片/视频请求均明确 `isNetworkAccessAllowed = false`，iCloud-only 原片不会被下载。
- 删除照片/视频调用系统 PhotoKit，遵循“最近删除”；重新确认后系统仍会弹出所有权确认。导入音频是应用沙盒副本，删除后不可在应用内恢复，Files 中的原文件不受影响。
- 隐私政策：[docs/privacy-policy.md](docs/privacy-policy.md) · 支持：[docs/support.md](docs/support.md) · 第三方素材：[docs/credits.md](docs/credits.md)
- 线上地址（GitHub Markdown）：
  - https://github.com/sddzlsc/SwipeClean/blob/main/docs/privacy-policy.md
  - https://github.com/sddzlsc/SwipeClean/blob/main/docs/support.md

## 本地化

- 应用内与商店元数据均覆盖 **50 个 App Store Connect 本地化语言代码**（含阿拉伯语、希伯来语、乌尔都语的 RTL 布局支持）：
  `ar-SA bn-BD ca cs da de-DE el en-AU en-CA en-GB en-US es-ES es-MX fi fr-CA fr-FR gu-IN he hi hr hu id it ja kn-IN ko ml-IN mr-IN ms nl-NL no or-IN pa-IN pl pt-BR pt-PT ro ru sk sl-SI sv ta-IN te-IN th tr uk ur-PK vi zh-Hans zh-Hant`
- 运行时字符串使用本地 `Localizer` 读取编译后的资源；“系统语言”按 iPhone 语言自动匹配；用户可在设置内即时切换 50 种语言（不重启）。
- 商店元数据：`metadata/`（`app-info/` 与 `version/1.0/`，50 语言）、`marketing/iap_localizations.json`；本地化截图：`marketing/screenshots/`（50 语言、151 张，已上传 App Store Connect）。

## 构建

要求：Xcode 26.x / iOS 17+ SDK，XcodeGen，Apple Developer Team `7FS8WXSNF7`。

```bash
xcodegen generate
xcodebuild \
  -project SwipeClean.xcodeproj \
  -scheme SwipeClean \
  -configuration Debug \
  -destination 'platform=iOS Simulator,name=iPhone 17 Pro Max' \
  -derivedDataPath .build/DerivedData \
  build
```

- Bundle ID：`com.wanwei.swipeclean`
- App Store Connect App ID：`6848626108`
- SKU：`SWIPECLEAN-IOS-001`
- IAP：`com.wanwei.swipeclean.pro`（Non-Consumable / 一次性买断）
- 最低系统：iOS 17.0；仅 iPhone；竖屏。
- StoreKit 本地测试配置：`SwipeClean/Resources/SwipeClean.storekit`（已绑定到 Scheme 的 Run 配置）。

### 测试

```bash
# 单元测试（过滤、持久化、哈希/质量分析、重复引擎、50 语言常量）
xcodebuild -project SwipeClean.xcodeproj -scheme SwipeClean \
  -destination 'platform=iOS Simulator,name=SwipeClean QA' \
  -only-testing:SwipeCleanTests test

# 关键路径 UI 测试（授权 → Swipe 保留/撤销 → 精确重复扫描 → Library 选择 → 语言）
xcodebuild -project SwipeClean.xcodeproj -scheme SwipeClean \
  -destination 'platform=iOS Simulator,name=SwipeClean QA' \
  -only-testing:SwipeCleanUITests/SwipeCleanUITests/testCoreFlow test
```

UI 测试会自动处理“允许访问所有照片”系统弹窗；运行前请勿让其他进程同时占用同一个模拟器。

## 截图与上架

- `screenshots/export_final`：XCUITest 导出的 iPhone 17 Pro Max 真实本地化截图附件（1320×2868，App Store `APP_IPHONE_67` 槽位）。
- `marketing/screenshots`：按 locale 组织的商店截图成品（swipe / smart / library，en-US 另有 Pro 付费墙图）；`marketing/screenshots_overview.jpg` 是 50 语言一览。
- `metadata/`：`asc metadata` 规范目录与已推送到 App Store Connect 的 50 语言元数据。
- `docs/app-store-submission.md`：上架配置、审核提交记录、合规与当前真实状态。
- 已安装的 asc CLI（7.19.2）与 `asc-*` skills 用于签名、Build 上传、元数据、IAP、审核与发布。

## 上架状态（2026-12-18 UTC）

- App Store 版本 **1.0 (build 2)** 与一次性买断 IAP（`com.wanwei.swipeclean.pro`）已于 `2026-12-18T04:04:52Z` 一起提交 App Review，当前 **WAITING_FOR_REVIEW**（尚未上架）；审核通过后自动发布。审核提交 ID：`6612fe8c-e1ad-4fb7-a348-6310148fc39c`。
- build 2 是针对用户反馈的 Tab 加载卡顿修复版（主线程 PhotoKit 全库枚举与文件大小读取移出主线程并分批发布、启动不再等待 StoreKit、场景恢复不再无条件整库刷新、修复 Smart 的 O(n²) 统计与 Library 重复排序、增加图片查找和缩略图缓存）。详见 [docs/performance-fix-build2.md](docs/performance-fix-build2.md)。
- 原 build 1 的审核提交 `09ff1e3f-efdf-4b11-961d-e2b167dde94a` 已撤回（取消），版本仍为 1.0；build 2 ID `b809285f-556c-48d0-8ac6-4943f180fcf4` 已附加到版本。
- TestFlight 公测链接（build 2 的 Beta App Review 已通过）：https://testflight.apple.com/join/qmszfdRb 。内部测试组也已有 build 2。
- 归档、签名 IPA、App Store 元数据（50 语言）、151 张本地化截图、IAP 本地化与审核截图、隐私标签与网页合规声明均已提交/收集完毕；build 2 提交前 `asc validate` 0 errors / 0 blockers。

## 目录

```
SwipeClean/              SwiftUI 应用源码与资源
SwipeCleanTests/         XCTest 单元测试
SwipeCleanUITests/       XCUITest 端到端测试与截图采集
localization/            语言键、翻译（50 语言）
marketing/               商店文案、图标、截图成品
docs/                    隐私政策、支持、合规、上架记录
samples/                 用于模拟器演示的照片/视频/音频（不进入 App Bundle）
scripts/                 图标生成、按键提取、本地化、截图排版工具
```

## 许可与素材

- 应用代码：为本项目编写的原创代码；可随仓库交付。
- 示例照片来自 Unsplash（仅用于本仓库的模拟器和商店截图演示，不随应用功能分发），来源见 [docs/credits.md](docs/credits.md)。
- 示例视频由上述示例照片通过 FFmpeg 生成；示例音频为 FFmpeg 合成音。
