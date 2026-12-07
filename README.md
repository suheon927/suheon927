# Yi Suheon · 이수헌 · イスウホン

日本で生まれ、13年間暮らした後、韓国に移りました。東京都市大学への交換留学を含めると、日本で過ごした期間は通算約14年です。東国大学校WISEキャンパスでコンピュータ工学を学び、2027年2月に卒業予定です。教会の青年部で使う出席・予約サービスを開発・運営しながら、日本でソフトウェアエンジニアとして働くことを目指しています。

[日本語のポートフォリオ](https://yisuheon.dev/ja/) · [한국어](https://yisuheon.dev/ko/) · [English](https://yisuheon.dev/en/) · [Email](mailto:suheon777@icloud.com)

## プロジェクトと担当した実装

| プロジェクト | 担当したことと、技術がその用途に合った理由 |
| --- | --- |
| **UP-Dream** · 個人開発・運営 | 会員アプリ、管理者Web、現場の管理者アプリと共通APIを開発。出席の更新と履歴は一緒に残す必要があるため、PostgreSQLの一つのトランザクションで保存します。 |
| **2024年 慶州地域課題解決ハッカソン** · 3人チーム、総合2位 | 工房の予約受付と確認メールを担当。実演には予約1件を保存できればよく、Pythonからファイルに直接書き込めるSQLiteなら、データベースサーバーの準備は不要でした。 |
| **Stack Snapshot** · 6人チーム | 完成写真はチームのJavaサーバーにあるため、既存のSpring BootにQR発行とダウンロードの処理を追加。QRを読み取ると、写真を別のサーバーにコピーせずに渡せます。 |
| **Naerim** · 個人開発 | 通信が途切れても豆やレシピを開いて一杯を記録できるよう、SwiftDataで端末に保存。保存した一杯は自分のiPadでも見たいので、普段のiCloudアカウントで同期できるCloudKitを使いました。 |

### UP-Dreamで画面とサーバーを分けた理由

2026年12月7日時点で、日曜礼拝に24回以上出席した青年部員63人のうち46人（73.0%）が登録を完了しました。

```mermaid
flowchart TD
    M["会員アプリ · 部屋の予約"] --> API["共通API · 権限を確認"]
    W["管理者Web · 登録を承認"] --> API
    A["管理者アプリ · 出席を入力"] --> API
    API --> D["PostgreSQL · 名簿、出席、予約"]
    API --> S["非公開S3 · 利用許諾を得た聖書本文"]
```

- **会員アプリ**の初期版は一人で両OSに届けるため、React Nativeで同じ予約画面と処理を共用し、Expoでビルド設定をまとめました。Androidは現在もこの構成です。iOS版2.0からはSwiftとSwiftUIを使い、例えば名簿の文字はiPhoneの文字サイズ設定に合わせています。
- **管理者Web**では、Reactで二つの名簿の検索語と選択を別々に管理し、片方を選び直しても、もう片方を見ながら比較できます。出席欄では未入力と欠席を区別するため、TypeScriptで選べる状態を「出席・欠席・未入力」に絞りました。
- **管理者アプリ**では、SwiftUIが伝える幅に応じて、出席履歴をiPhoneでは別に開き、広いiPadでは名簿の横に表示します。出席を書き換えてよいかは、どの画面からでも共通APIで確認します。

[会員向けデモ](https://yisuheon.dev/ja/projects/updream/#demo) · [管理者向けデモ](https://yisuheon.dev/ja/projects/updream-admin/#demo)

### 慶州で担当した工房予約

「2024 경주 지역문제해결 해커톤」は、慶州の高校生と大学生が観光や商店街などの課題を選び、解決策を開発して発表する大会です。私たち3人は、観光客があまり訪れない場所で写真を集め、工房で自分のランプを作る体験を企画しました。私は工房の予約を担当しました。[東国大学校の開催案内](https://wise.dongguk.ac.kr/article/generalnotice/detail/512998)

チームはDjangoで予約フォームと保存処理を作り、私はPythonで予約受付と確認メールを実装しました。Flaskが私の担当範囲に合っていたのは、一つのURLにPythonの関数を一つ割り当てれば、日時と人数を送るだけで予約処理を試せるからです。大会では予約番号を一度発行し、SQLiteに保存した番号と同じ番号をメールで返すところまで実演しました。

**今、作り直すなら。** チームのフォームは日時を一つの値で送り、私のAPIは日付・時刻・人数を別々に受け取っていました。今ならフォームに人数欄を加え、日時の渡し方をそろえます。予約はDjango側で一度だけ保存し、その番号をメールにも使います。

### 開発でのAIの使い方

UP-Dreamの感謝日記を開くと待ち時間があったので、私は起動中の先読みを提案しました。読み込み中に画面を開く場合を考え、Codexが進行中の取得処理を画面でも待つように実装しました。応答を意図的に遅らせたテストでは、1回の取得で日記が表示されました。

個人情報の一部をサーバーで暗号化する処理では、Codexを使ってテストを作りました。テスト用の文字列で、正常に復号できる場合と、暗号文を変更すると復号に失敗する場合を確認しました。

## In English

I grew up in Japan and later returned on exchange at Tokyo City University, spending about 14 years in Japan in all. I study computer engineering at Dongguk University WISE and am looking for software engineering roles in Japan. I built and operate UP-Dream for a church youth group. My team work includes workshop reservations at the Gyeongju hackathon and QR-based photo delivery for an event photo booth.

[Project notes in English](https://yisuheon.dev/en/) · [UP-Dream architecture](docs/updream.md#system-structure) · [Naerim design and tests](docs/naerim.md)
