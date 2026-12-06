# データの流れの監査

対象はガマンの main `1ac648575b9d750c4db5d621e1fba7927a24603f` の `Gaman/` 以下にある追跡済みテキスト 53 ファイルです。本体、共有コード、拡張、テスト、ビルド設定、文字列、権限ファイルを含めました。件数は検索項目ごとの一致行数で、同じ行が複数の項目に一致することがあります。

## 保存先とデータの行き先

- 記録する項目は ID、種類、金額、ジャンル、なにを、ひとこと、日時です。SwiftData の `Entry` に保存されます（`Gaman/GamanShared/Entry.swift:4–15`）。
- 本体とウィジェットは同じ App Group `group.com.ryuki.gaman` を利用し、その端末のコンテナ内に `Gaman.store` を置きます。`EntryStore.open()` のディスク・メモリ両設定で `cloudKitDatabase: .none` を明示しています（`Gaman/GamanShared/EntryStore.swift:5,18–46`、本体と拡張の entitlements）。
- 本体の保存・編集・削除はこのストアに対して行い、保存後は同じ端末の WidgetKit に再読込を依頼します（`Gaman/Gaman/RecordBook.swift:28–48`）。アプリの削除で消える対象は、このインストールが使う端末内の記録です。OS バックアップから別の端末に復元されるかは実機で検証していません。
- ウィジェットは同じストアを読み、月別集計と候補を表示します。候補を押す操作は同じストアに1件を挿入します（`Gaman/GamanWidgets/GamanWidgets.swift:11–41`、`Gaman/GamanShared/SaveWidgetCandidateIntent.swift:26–39`）。
- 画面遷移で組み立てる URL は `gaman://home` または `gaman://record?kind=saved|spent` です。記録の内容は URL に含めません（`Gaman/GamanShared/AppRoute.swift:26–35`）。HTTP(S) 文字列の一致は plist の宣言、テストのコメント、別スキームを拒否するテストです。
- DEBUG 撮影とストア検証にはメモリ内ストアを使います（`Gaman/Gaman/DebugFixtures.swift:17–37`、`Gaman/GamanTests/WidgetAndRouteTests.swift:94–113`）。
- **アプリのコードが端末の外へデータを送る経路は0件です。** 開発者が記録を読める送信経路、アカウント、広告、解析、第三者パッケージは見つかりませんでした。本体と拡張間の共有、OS のバックアップ、サポートページで利用者が自分で送るメールは、アプリがデータを送る経路の件数に含めていません。

## 機械検索と全一致行

| 検索項目 | 一致行 | 検索式（大文字・小文字の区別なし） |
|---|---:|---|
| URLSession | 0 | `URLSession` |
| URLRequest | 0 | `URLRequest` |
| Network | 0 | `\bNetwork\b\|NWConnection\|NWListener\|NWPathMonitor\|CFNetwork\|Alamofire\|NSURLConnection\|URLProtocol` |
| CloudKit | 2 | `CloudKit` |
| CKContainer | 0 | `CKContainer\|CKDatabase\|CKRecord` |
| WKWebView | 0 | `WKWebView\|WebKit` |
| SFSafari | 0 | `SFSafari\|SafariServices` |
| UIPasteboard | 0 | `UIPasteboard\|PasteButton\|NSPasteboard\|Pasteboard` |
| 位置情報 | 0 | `CoreLocation\|CLLocation\|MapKit\|NSLocation` |
| 連絡先 | 0 | `\bContacts(UI)?\b\|CNContact\|NSContacts` |
| 写真 | 0 | `\bPhotos(UI)?\b\|PHPhoto\|PHAsset\|PhotosPicker\|UIImagePicker\|NSPhotoLibrary` |
| カメラ | 0 | `AVCapture\|DataScannerViewController\|CodeScanner\|NSCamera\|AVFoundation` |
| マイク | 0 | `AVAudio\|AudioKit\|NSMicrophone\|requestRecordPermission\|SpeechRecognizer\|NSSpeech` |
| 通知 | 0 | `UserNotifications\|UNUserNotification\|UNNotification\|registerForRemoteNotifications\|NotificationCenter\|aps-environment\|PushKit` |
| 解析 SDK | 0 | `Firebase\|Analytics\|Crashlytics\|Sentry\|Mixpanel\|Amplitude\|AppCenter\|GoogleService-Info\|PostHog\|Segment\.Analytics\|Bugsnag\|TelemetryDeck` |
| 広告 SDK | 0 | `GoogleMobileAds\|AdMob\|GADBanner\|GADInterstitial\|AdSupport\|AdServices\|AppTrackingTransparency\|ATTrackingManager\|SKAdNetwork\|AppsFlyer\|AdjustSdk\|MetaAudienceNetwork` |
| UserDefaults | 0 | `UserDefaults\|@AppStorage\|\bCFPreferences` |
| FileManager | 1 | `FileManager` |
| App Group | 8 | `App Group\|application-groups\|forSecurityApplicationGroupIdentifier\|appGroupIdentifier\|group\.com\.ryuki\.gaman` |
| キーチェーン | 0 | `Keychain\|SecItem\|kSecAttr\|kSecClass\|keychain-access-groups\|Security\.framework` |
| HTTP(S) 文字列 | 8 | `https?://` |
| URL の受信・組み立て・リンク | 17 | `\bonOpenURL\b\|\bopenURL\b\|\bwidgetURL\b\|Link\(destination\|gaman://` |
| ストアの読み書き | 45 | `EntryStore\.open\|EntryStore\.readRecords\|ModelContainer\|ModelContext\|FetchDescriptor\|\bcontext\.(save\|delete\|insert\|fetch)\(` |
| WidgetKit の更新 | 3 | `WidgetCenter\|reloadAllTimelines` |
| 外部パッケージ | 0 | `XCRemoteSwiftPackageReference\|XCLocalSwiftPackageReference\|CocoaPods\|Carthage` |
| 独自のファイル送受信・共有 | 0 | `FileHandle\|Data\(contentsOf:\|String\(contentsOf:\|write\(to:\|ShareLink\|UIActivityViewController\|NSUbiquitousKeyValueStore\|ubiquity-container` |

### CloudKit

```text
Gaman/GamanShared/EntryStore.swift:26: cloudKitDatabase: .none
Gaman/GamanShared/EntryStore.swift:37: cloudKitDatabase: .none
```

### FileManager

```text
Gaman/GamanShared/EntryStore.swift:29: guard let directory = FileManager.default.containerURL(
```

### App Group

```text
Gaman/Gaman/Gaman.entitlements:5: <key>com.apple.security.application-groups</key>
Gaman/Gaman/Gaman.entitlements:7: <string>group.com.ryuki.gaman</string>
Gaman/GamanShared/EntryStore.swift:5: static let appGroupIdentifier = "group.com.ryuki.gaman"
Gaman/GamanShared/EntryStore.swift:13: "App Group container is unavailable (\(identifier))."
Gaman/GamanShared/EntryStore.swift:30: forSecurityApplicationGroupIdentifier: appGroupIdentifier
Gaman/GamanShared/EntryStore.swift:32: throw OpenError.appGroupUnavailable(appGroupIdentifier)
Gaman/GamanWidgetsExtension.entitlements:5: <key>com.apple.security.application-groups</key>
Gaman/GamanWidgetsExtension.entitlements:7: <string>group.com.ryuki.gaman</string>
```

### HTTP(S) 文字列

```text
Gaman/Gaman/Gaman.entitlements:2: <!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
Gaman/Gaman/Info.plist:2: <!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
Gaman/GamanTests/GamanTests.swift:16: // https://developer.apple.com/documentation/testing
Gaman/GamanTests/WidgetAndRouteTests.swift:78: #expect(AppRoute.parse(try url("https://record?kind=spent")) == nil)
Gaman/GamanUITests/GamanUITests.swift:33: // https://developer.apple.com/documentation/xcuiautomation
Gaman/GamanUITests/GamanUITestsLaunchTests.swift:28: // https://developer.apple.com/documentation/xcuiautomation
Gaman/GamanWidgets/Info.plist:2: <!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
Gaman/GamanWidgetsExtension.entitlements:2: <!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
```

### URL の受信・組み立て・リンク

```text
Gaman/Gaman/ContentView.swift:36: .onOpenURL(perform: openURL)
Gaman/Gaman/ContentView.swift:45: private func openURL(_ url: URL) {
Gaman/GamanShared/AppRoute.swift:31: URL(string: "gaman://home")!
Gaman/GamanShared/AppRoute.swift:33: URL(string: "gaman://record?kind=\(kind.rawValue)")!
Gaman/GamanShared/GamanWidgetView.swift:116: Link(destination: AppRoute.record(kind).url) {
Gaman/GamanTests/WidgetAndRouteTests.swift:70: #expect(AppRoute.parse(try url("gaman://home")) == .home)
Gaman/GamanTests/WidgetAndRouteTests.swift:71: #expect(AppRoute.parse(try url("gaman://record?kind=saved")) == .record(.saved))
Gaman/GamanTests/WidgetAndRouteTests.swift:72: #expect(AppRoute.parse(try url("gaman://record?kind=spent")) == .record(.spent))
Gaman/GamanTests/WidgetAndRouteTests.swift:76: #expect(AppRoute.parse(try url("gaman://record")) == nil)
Gaman/GamanTests/WidgetAndRouteTests.swift:77: #expect(AppRoute.parse(try url("gaman://record?kind=other")) == nil)
Gaman/GamanTests/WidgetAndRouteTests.swift:79: #expect(AppRoute.parse(try url("gaman://other")) == nil)
Gaman/GamanTests/WidgetAndRouteTests.swift:83: #expect(AppRoute.parse(try url("gaman://record?kind=saved&foo=1")) == nil)
Gaman/GamanTests/WidgetAndRouteTests.swift:84: #expect(AppRoute.parse(try url("gaman://record?kind=saved&kind=spent")) == nil)
Gaman/GamanTests/WidgetAndRouteTests.swift:85: #expect(AppRoute.parse(try url("gaman://home?kind=saved")) == nil)
Gaman/GamanTests/WidgetAndRouteTests.swift:86: #expect(AppRoute.parse(try url("gaman://record/extra?kind=saved")) == nil)
Gaman/GamanUITests/DeepLinkTests.swift:39: app.open(try XCTUnwrap(URL(string: "gaman://\(route)")))
Gaman/GamanWidgets/GamanWidgets.swift:54: .widgetURL(destination)
```

### ストアの読み書き

```text
Gaman/Gaman/DebugFixtures.swift:24: let container = try EntryStore.open(inMemory: true)
Gaman/Gaman/DebugFixtures.swift:96: private static func insert(_ seeds: [Seed], into container: ModelContainer, calendar: Calendar) throws {
Gaman/Gaman/DebugFixtures.swift:97: let context = ModelContext(container)
Gaman/Gaman/DebugFixtures.swift:101: context.insert(Entry(id: UUID(), kind: seed.kind, genre: seed.genre, input: input, date: timestamp))
Gaman/Gaman/DebugFixtures.swift:103: try context.save()
Gaman/Gaman/GamanApp.swift:15: return try RecordBook(container: EntryStore.open(), clock: .live)
Gaman/Gaman/GamanApp.swift:49: Text(verbatim: AppStrings.text(error is EntryStore.OpenError ? "failure.group" : "failure.store"))
Gaman/Gaman/RecordBook.swift:9: private let container: ModelContainer
Gaman/Gaman/RecordBook.swift:14: init(container: ModelContainer, clock: AppClock) throws {
Gaman/Gaman/RecordBook.swift:22: let context = ModelContext(container)
Gaman/Gaman/RecordBook.swift:23: let descriptor = FetchDescriptor<Entry>(sortBy: [SortDescriptor(\.date, order: .reverse)])
Gaman/Gaman/RecordBook.swift:24: records = try context.fetch(descriptor).map(\.record)
Gaman/Gaman/RecordBook.swift:29: let context = ModelContext(container)
Gaman/Gaman/RecordBook.swift:31: let fetch = FetchDescriptor<Entry>(predicate: #Predicate { $0.id == id })
Gaman/Gaman/RecordBook.swift:32: if let entry = try context.fetch(fetch).first {
Gaman/Gaman/RecordBook.swift:36: context.insert(Entry(id: id, kind: draft.kind, genre: genre, input: input, date: clock.read().now))
Gaman/Gaman/RecordBook.swift:38: try context.save()
Gaman/Gaman/RecordBook.swift:43: let context = ModelContext(container)
Gaman/Gaman/RecordBook.swift:44: let fetch = FetchDescriptor<Entry>(predicate: #Predicate { $0.id == id })
Gaman/Gaman/RecordBook.swift:45: if let entry = try context.fetch(fetch).first {
Gaman/Gaman/RecordBook.swift:46: context.delete(entry)
Gaman/Gaman/RecordBook.swift:47: try context.save()
Gaman/GamanShared/EntryStore.swift:18: static func open(inMemory: Bool = false) throws -> ModelContainer {
Gaman/GamanShared/EntryStore.swift:41: return try ModelContainer(for: schema, configurations: configuration)
Gaman/GamanShared/EntryStore.swift:45: let context = ModelContext(try open())
Gaman/GamanShared/EntryStore.swift:46: return try context.fetch(FetchDescriptor<Entry>()).map(\.record)
Gaman/GamanShared/SaveWidgetCandidateIntent.swift:30: try save(in: EntryStore.open(), at: pressedAt)
Gaman/GamanShared/SaveWidgetCandidateIntent.swift:34: func save(in container: ModelContainer, at date: Date) throws {
Gaman/GamanShared/SaveWidgetCandidateIntent.swift:37: let context = ModelContext(container)
Gaman/GamanShared/SaveWidgetCandidateIntent.swift:38: context.insert(Entry(id: UUID(), kind: .saved, genre: genre, input: input, date: date))
Gaman/GamanShared/SaveWidgetCandidateIntent.swift:39: try context.save()
Gaman/GamanTests/DomainTests.swift:247: let container = try EntryStore.open(inMemory: true)
Gaman/GamanTests/DomainTests.swift:248: let context = ModelContext(container)
Gaman/GamanTests/DomainTests.swift:252: context.insert(entry)
Gaman/GamanTests/DomainTests.swift:253: try context.save()
Gaman/GamanTests/DomainTests.swift:255: let readContext = ModelContext(container)
Gaman/GamanTests/DomainTests.swift:256: let entries = try readContext.fetch(FetchDescriptor<Entry>())
Gaman/GamanTests/WidgetAndRouteTests.swift:94: let container = try EntryStore.open(inMemory: true)
Gaman/GamanTests/WidgetAndRouteTests.swift:97: let context = ModelContext(container)
Gaman/GamanTests/WidgetAndRouteTests.swift:98: #expect(try context.fetchCount(FetchDescriptor<Entry>()) == 1)
Gaman/GamanTests/WidgetAndRouteTests.swift:100: let entries = try ModelContext(container).fetch(FetchDescriptor<Entry>(sortBy: [SortDescriptor(\.date)]))
Gaman/GamanTests/WidgetAndRouteTests.swift:109: let container = try EntryStore.open(inMemory: true)
Gaman/GamanTests/WidgetAndRouteTests.swift:113: #expect(try ModelContext(container).fetchCount(FetchDescriptor<Entry>()) == 0)
Gaman/GamanWidgets/GamanWidgets.swift:18: completion(makeEntry(try EntryStore.readRecords(), at: reference.now, calendar: reference.calendar))
Gaman/GamanWidgets/GamanWidgets.swift:27: let records = try EntryStore.readRecords()
```

### WidgetKit の更新

```text
Gaman/Gaman/RecordBook.swift:39: WidgetCenter.shared.reloadAllTimelines()
Gaman/Gaman/RecordBook.swift:48: WidgetCenter.shared.reloadAllTimelines()
Gaman/GamanShared/SaveWidgetCandidateIntent.swift:29: defer { WidgetCenter.shared.reloadAllTimelines() }
```
