# アプリ概要および機能
LINEメッセンジャーボットを通じて希望する航空券の条件を登録し、該当条件（目標価格、日付など）に合致する航空券が検索された場合、自動で通知を受け取ることができる「航空券価格アラートサービス」です。

<img width="400" alt="line_screen" src="https://github.com/user-attachments/assets/58625cfc-9482-434a-b357-d4a5a196e500" />

<img width="400" alt="line_s2" src="https://github.com/user-attachments/assets/eb70f0ec-2ebc-4b49-8ed1-5f12d7b118ab" />

# 動作原理およびプロセス
- 条件登録: ユーザーがLINEチャットボットを通じて出発地／到着地、日付、目標価格などの情報を入力すると、これらのデータはユーザー固有のLINE User IDと紐付けられ、MongoDBに保存されます。（複数のフライト情報の登録・参照・削除が可能）
- 自動検索（Cron Job）: 1日2回、指定された時間（KST基準 午前5時・午後2時）にVercel CronおよびGitHub Actions SchedulerがバックエンドAPIをトリガーします。
- データ収集およびモニタリング: トリガーされたサーバーはDBからアクティブユーザーの航空アラート設定（FlightAlert）を取得し、SerpApi（Google Flights）を利用して最安値の航空券価格を検索します。
- 目標価格到達アラート: 検索結果の最安値がユーザーの設定した目標価格（Target Price）以下の場合にのみ、該当ユーザーへLINEメッセージで最適なフライト上位5件と予約URLを送信します。

# 技術スタックおよび構成情報

- Server: Vercel (Serverless Functions)
- DB: MongoDB
- Search API: SerpApi (Google Flights)
- Messenger API: LINE Messaging API (Webhook 使用)
- Scheduler: Vercel Cron, GitHub Actions
- Language: Node.js (JavaScript)

# Cronおよび自動化スケジュール

- 午前 5시 (KST): Vercel Cron (0 20 * * * UTC)
- 午後 2시 (KST): GitHub Actions (0 5 * * * UTC)

# DBに保存される情報

- 状態管理（UserState）: ユーザーのLINE ID、現在のチャットステップ（Step）、言語および通貨設定（Language, Currency）
- 航空情報（FlightAlert）: 出発地／到着地、フライトタイプ（往復／片道）、出発／帰国日、ユーザーの目標価格（Target Price）、通知の有効／無効

# 通知送信時に返されるデータ

- 目標価格を達成した最安値の航空券 Top1〜5 の情報（価格、航空会社、出発時刻、経由の有無 など）
- 該当検索結果へ即時に遷移できる予約（Google Flights）URL