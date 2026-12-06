# 公開ページの文言照合

アプリの根拠は ryufuji0113/gaman の main `1ac648575b9d750c4db5d621e1fba7927a24603f` です。アプリの画面名・ボタン名は各カタログの ja 値と完全一致します。
上部・下部のサイト内ナビゲーションはサイトの見出しで、アプリの画面名には含めていません。問い合わせ先は手本 `wakekko-support` の公開アドレスです。

照合 19 項目。文言の不一致は0件。OS のバックアップへの収録と機種変更時の復元は未検証のため、可否を公開ページには記載していません。

| 公開ページ | 掲載文 | 根拠 |
|---|---|---|
| [index.html#overview](./index.html#overview) | 買いたくなったものを我慢できたときは、使わずに済んだ金額を記録します。買ったときは、使った金額を記録します。今月の合計と、月ごと・ジャンルごとの内訳を見られます。 | spec.md §1、§5.2、§5.4。HistoryView.swift、ReviewView.swift。  |
| [index.html#create](./index.html#create) | 「きろく」で「我慢した」または「使った」を押します。「金額」を入れてジャンルを選び、必要に応じて「なにを」と「ひとこと」を入れて「記録する」を押します。 | Gaman/Gaman/HistoryView.swift、Gaman/Gaman/RecordSheet.swift。 `Gaman/Gaman/Localizable.xcstrings / tab.history` `Gaman/Gaman/Localizable.xcstrings / kind.saved` `Gaman/Gaman/Localizable.xcstrings / kind.spent` `Gaman/Gaman/Localizable.xcstrings / record.amount` `Gaman/Gaman/Localizable.xcstrings / record.item` `Gaman/Gaman/Localizable.xcstrings / record.note` `Gaman/Gaman/Localizable.xcstrings / record.save` |
| [index.html#candidates](./index.html#candidates) | 「前に記録したもの」があるときは、候補を横に送って選べます。候補を押すと金額・ジャンル・「なにを」が入ります。「記録する」を押すと保存されます。 | Gaman/Gaman/RecordSheet.swift:120–162,274–280。 `Gaman/Gaman/Localizable.xcstrings / record.candidates` `Gaman/Gaman/Localizable.xcstrings / record.item` `Gaman/Gaman/Localizable.xcstrings / record.save` |
| [index.html#review](./index.html#review) | 「ふりかえり」の「月ごと」では、今月を含む6か月の合計が見られます。月を押すと、その月のジャンル別の内訳が表示されます。 | Gaman/Gaman/ReviewView.swift、Gaman/GamanShared/EntryCalculations.swift。 `Gaman/Gaman/Localizable.xcstrings / tab.review` `Gaman/Gaman/Localizable.xcstrings / review.history` |
| [index.html#edit](./index.html#edit) | 「きろく」の一覧で該当する記録を押します。金額、ジャンル、「なにを」、「ひとこと」を編集して「記録する」を押します。 | Gaman/Gaman/ContentView.swift、Gaman/Gaman/HistoryView.swift、Gaman/Gaman/RecordBook.swift:28–39。 `Gaman/Gaman/Localizable.xcstrings / tab.history` `Gaman/Gaman/Localizable.xcstrings / record.item` `Gaman/Gaman/Localizable.xcstrings / record.note` `Gaman/Gaman/Localizable.xcstrings / record.save` |
| [index.html#delete](./index.html#delete) | 「きろく」の一覧で記録を開き、「この記録を消す」を押します。「この記録を消しますか？」が表示されたら「消す」を押すと、その記録が一覧と合計から消えます。 | Gaman/Gaman/RecordSheet.swift:78–80,254–268,286–296、Gaman/Gaman/RecordBook.swift:42–49。 `Gaman/Gaman/Localizable.xcstrings / tab.history` `Gaman/Gaman/Localizable.xcstrings / record.delete` `Gaman/Gaman/Localizable.xcstrings / record.confirmDelete` `Gaman/Gaman/Localizable.xcstrings / action.delete` |
| [index.html#add-widget](./index.html#add-widget) | ホーム画面を長押しして編集に入り、ウィジェットの追加画面で「今日のがまん。」を選びます。ロック画面では、ロック画面の編集でウィジェットの追加画面を開き、「今日のがまん。」を選びます。 | Gaman/GamanWidgets/GamanWidgets.swift:72–74（ギャラリー表示名と対応するサイズ）。追加の入口は iOS の操作。 `Gaman/GamanWidgets/Widget.xcstrings / widget.name` |
| [index.html#small](./index.html#small) | 小は今月の合計を表示します。押すと「きろく」が開きます。 | Gaman/GamanWidgets/GamanWidgets.swift:46–62、Gaman/Gaman/ContentView.swift:45–51。 `Gaman/Gaman/Localizable.xcstrings / tab.history` |
| [index.html#medium](./index.html#medium) | 中は、上の候補を押すとアプリを開かずに「我慢した」の記録を1件追加します。「金額を入れる」は記録シートを開きます。候補がないときは「我慢した」と「使った」からそれぞれの記録シートを開けます。 | Gaman/GamanShared/GamanWidgetView.swift:87–121、Gaman/GamanShared/SaveWidgetCandidateIntent.swift:26–39。 `Gaman/GamanWidgets/Widget.xcstrings / widget.saved` `Gaman/GamanWidgets/Widget.xcstrings / widget.enterAmount` `Gaman/GamanWidgets/Widget.xcstrings / widget.spentAction` |
| [index.html#lock](./index.html#lock) | ロック画面のウィジェットは今月の我慢で浮いた金額を表示します。押すと「我慢した」の記録シートが開きます。 | Gaman/GamanShared/GamanWidgetView.swift:36–40、Gaman/GamanWidgets/GamanWidgets.swift:59–62。 `Gaman/Gaman/Localizable.xcstrings / kind.saved` |
| [index.html#migration](./index.html#migration) | 機種変更についてのご質問は、お問い合わせ先へご連絡ください。 | 問い合わせ先は手本の support.html:62。端末バックアップの検証結果は audit.md。  |
| [index.html#refresh-widget](./index.html#refresh-widget) | まずアプリを開いて「きろく」の今月の合計を確認してください。「アプリを開いてください」と表示されている場合も、本体を開いてください。表示が変わらない場合は、どのサイズのウィジェットで起きたかを添えてお問い合わせください。 | Gaman/Gaman/ContentView.swift:32–35、Gaman/GamanWidgets/GamanWidgets.swift:24–38,59、Gaman/Gaman/RecordBook.swift:38–48。 `Gaman/Gaman/Localizable.xcstrings / tab.history` `Gaman/GamanWidgets/Widget.xcstrings / widget.openApp` |
| [index.html#contact](./index.html#contact) | ryufuji0113@gmail.com | wakekko-support/support.html:62、privacy.html:139 の公開用問い合わせ先。  |
| [privacy.html#collection](./privacy.html#collection) | 「今日のがまん。」（以下、本アプリ）が収集するデータはありません。入力された記録を開発者が受け取ったり閲覧したりすることはありません。 | audit.md「保存先とデータの行き先」「機械検索と全一致行」。 `Gaman/GamanWidgets/Widget.xcstrings / widget.name` |
| [privacy.html#storage](./privacy.html#storage) | 種類、金額、ジャンル、「なにを」、「ひとこと」、記録日時と、記録を区別するIDは、お使いの端末の中だけに保存されます。本体とウィジェットは、同じ端末内の保存領域を使用します。 | audit.md「保存先とデータの行き先」。Gaman/GamanShared/Entry.swift:4–15、Gaman/GamanShared/EntryStore.swift:29–41。 `Gaman/Gaman/Localizable.xcstrings / record.item` `Gaman/Gaman/Localizable.xcstrings / record.note` |
| [privacy.html#sending](./privacy.html#sending) | 本アプリから端末の外へデータを送信する機能はありません。利用状況の解析、広告の表示、アカウントの作成も行いません。 | audit.md「保存先とデータの行き先」、機械検索の URLSession・Network・解析 SDK・広告 SDK・外部パッケージ。  |
| [privacy.html#removal](./privacy.html#removal) | 記録は本アプリから個別に消せます。端末から本アプリを削除すると、その端末の記録も消えます。 | audit.md「保存先とデータの行き先」。Gaman/Gaman/RecordBook.swift:42–49、Gaman/GamanShared/EntryStore.swift:29–41。  |
| [privacy.html#date](./privacy.html#date) | 制定日 2026年12月6日 | 作業指定の制定日 2026-12-06。  |
| [privacy.html#contact](./privacy.html#contact) | ryufuji0113@gmail.com | wakekko-support/support.html:62、privacy.html:139 の公開用問い合わせ先。  |
