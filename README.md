# Yi Suheon · 이수헌 · イスウホン

東国大学校WISEキャンパスでコンピュータ工学を学んでいます。2027年2月卒業予定です。教会の青年部向けに出席と予約をまとめるサービスを開発し、公開後も運営担当者の声を聞いて改善しています。チーム開発では、工房の予約受付や、イベントで撮った写真をスマホに届ける部分を担当しました。日本でソフトウェアエンジニアとして働くことを目指しています。

[日本語のポートフォリオ](https://yisuheon.dev/ja/) · [한국어](https://yisuheon.dev/ko/) · [English](https://yisuheon.dev/en/) · [Email](mailto:suheon777@icloud.com)

## プロジェクトと担当した実装

| プロジェクト | 自分の担当と判断 | コード・技術資料 |
| --- | --- | --- |
| **UP-Dream** · 個人開発・運営 | 会員アプリ、管理者Web、現場の管理者アプリ、サーバーと共通APIを担当。出席履歴のある名簿にログイン方法を結び付けました。 | [サービスの構成](docs/updream.md#system-structure) · [アカウント統合の事例](https://yisuheon.dev/ja/projects/updream/#ai-case) · [出席の同時編集を再現するTypeScriptの例とテスト](examples/attendance-versioning/) |
| **慶州地域課題解決ハッカソン** · 3人チーム、総合2位 | あまり知られていない場所で集めた写真を、工房でランプにする体験を企画。私は予約の受付・保存・確認メールを担当しました。 | [担当ブランチのFlask予約コード](https://github.com/Dongguk-Developer/2024hackathon_null/blob/209992cc284fb681edbc229a760b4001a6d2970a/Frontend/app.py) · [チームのリポジトリ](https://github.com/Dongguk-Developer/2024hackathon_null) |
| **Stack Snapshot** · 6人チーム | チームのJava・Spring Bootサーバーに、完成した4コマ写真を受け取るためのQR発行・ダウンロードAPIを追加しました。 | [QR発行・ダウンロードの担当コミット](https://github.com/mjgwon24/stack-snapshot-back/commit/88965a2bbc6e419ca10b7fc5641d73bf693046c4) |
| **Naerim** · 個人開発 | 一杯ごとの味を比べられるように、レシピを後から編集しても抽出時の湯量と手順が残る形で保存しました。 | [記録の設計](docs/naerim.md#1-keep-historical-brews-independent-of-editable-recipes) · [アプリから切り出したSwiftの湯量計算とテスト](https://github.com/suheon927/naerim-recipe-validation) |

### UP-Dreamで画面とサーバーを分けた理由

```mermaid
flowchart TD
    M["会員アプリ · 部屋の予約"] --> API["共通API · 権限を確認"]
    W["管理者Web · 登録を承認"] --> API
    A["管理者アプリ · 出席を入力"] --> API
    API --> D["PostgreSQL · 名簿、出席、予約"]
    API --> S["非公開S3 · 利用許諾を得た聖書本文"]
```

- **会員アプリ**では部屋を予約し、お知らせを読みます。一人で両OSに届けるため、初期版はReact NativeとExpoで画面と処理を共用しました。2026年11月の会員向けiOS版2.0からはSwiftUIを使い、AndroidではReact Nativeを使っています。
- **管理者Web**では机で名簿を見比べ、登録を承認します。**管理者アプリ**では日曜の現場で出席を入力します。公開後、担当者からの要望で参加頻度別に名簿を見られるようにしました。
- **共通API**で、どの画面からの変更にも同じ権限のルールを適用します。例えば出席を更新すると、サーバーは担当者の権限を確認し、PostgreSQLに出席と変更履歴をまとめて保存します。

[サービス全体の技術資料](docs/updream.md) · [会員向けデモ](https://yisuheon.dev/ja/projects/updream/#demo) · [管理者向けデモ](https://yisuheon.dev/ja/projects/updream-admin/#demo)

### 慶州で予約番号を使った理由

```mermaid
flowchart TD
    F["工房の予約を受け付ける"] --> D["予約番号と申込内容をSQLiteに保存"]
    D --> E["確認メールで同じ番号を知らせる"]
```

同じ方が二つの時間帯を予約したら、メールアドレスだけではどちらについての問い合わせか判断できません。担当ブランチではFlaskで申込みを受け、日時・人数・予約番号をSQLiteに保存し、同じ番号を確認メールにも載せました。SQLiteは別のDBサーバーを用意せずに使えます。チームのWeb側ではDjangoを使いました。

### 開発でのAIの使い方

UP-Dreamの感謝日記を開くと待ち時間があったので、私は起動中の先読みを提案しました。読み込み中に画面を開く場合を考え、Codexが進行中の取得処理を画面でも待つように実装しました。応答を意図的に遅らせたテストでは、1回の取得で日記が表示されました。

個人情報の一部をサーバーで暗号化する処理では、Codexを使ってテストを作りました。テスト用の文字列で、正常に復号できる場合と、暗号文を変更すると復号に失敗する場合を確認しました。

## In English

I study computer engineering at Dongguk University WISE and am looking for software engineering roles in Japan. I built and operate UP-Dream for a church youth group. My team work includes workshop reservations at the Gyeongju hackathon and QR-based photo delivery for an event photo booth.

[Project notes in English](https://yisuheon.dev/en/) · [UP-Dream architecture](docs/updream.md#system-structure) · [Naerim design and tests](docs/naerim.md) · [Study archive](https://suheon927.notion.site/11573099573e8045bec2c186c84ba43d?pvs=4)
