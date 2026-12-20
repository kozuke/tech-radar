# Tech Radar Daily Digest - 2026-12-20

今日の技術ニュースから注目のトピックをお届けします。

---

## 🔥 注目トピック

Google Workspaceは、AIエージェントの統合と管理機能を大幅に強化しました。Google Chat内に「エージェント」専用セクションが新設され、Geminiやサードパーティ製AIエージェントへのアクセスが容易になったほか、Workspace Studioを通じてAIエージェントの権限管理や承認履歴の確認が可能になりました。これにより、業務効率化を目的としたAIエージェントの活用がより直感的かつ安全に管理できるようになります。

また、Google Vidsの機能アップデートにより、Google DocsやPDFから生成される動画の品質とカスタマイズ性が向上しました。動画の長さやスタイルの指定、ドキュメント内の画像引用が可能になり、プレゼンテーションやトレーニング資料の作成プロセスが劇的に効率化されます。これらのアップデートは、AIを活用した「エージェント型ワークスペース」への移行を加速させる重要な一歩と言えます。

---

## 📰 今日のニュース

### AI/LLM

#### Workspace

##### Find and organize your AI agents in the new Agents section in Google Chat

Google Chatのインターフェースに、AIエージェントを整理・管理するための専用「エージェント」セクションが追加されました。Geminiやチーム用ミニエージェント、サードパーティ製エージェントが一箇所に集約され、ピン留めや並び替えが可能になることで、AIを活用したコミュニケーションがより効率的になります。

##### New Workspace MCP and CLI updates and Workspace Studio approval controls

Google WorkspaceのMCP（Model Context Protocol）ツールセットとCLIコマンドが拡張され、Google TasksやChatでの操作範囲が拡大しました。あわせてWorkspace Studioでは、サードパーティ製AIエージェントの権限管理や承認履歴の確認機能が強化され、セキュリティと利便性の両立が図られています。

**機能別の概要**

| 機能 | 概要 |
|------|------|
| Google Tasksツール | タスクリストの作成・更新、タスクの移動など3つの新ツールを追加。 |
| Google Chatツール | リアクション追加、スペース作成、メンバー管理など5つの新ツールを追加。 |
| 権限管理 | Workspace StudioでAIエージェントの「常に許可」権限の確認と取り消しが可能に。 |

---

### クラウド

#### AWS

##### AWS Lambda durable functions now supports stopping executions in bulk

AWS LambdaのDurable Functionsにおいて、実行中の処理をバルク（一括）で停止できるAPIが提供されました。バグや障害発生時に、特定の関数バージョンや開始時間に基づいて複数の実行を一度に停止できるため、大規模な本番環境での運用負荷が大幅に軽減されます。

##### Amazon VPC IPAM policies now support Network Load Balancers

Amazon VPC IPAM（IP Address Manager）のポリシーがNetwork Load Balancer（NLB）に対応しました。これにより、インターネット向けのNLBが使用するパブリックIPv4アドレスをIPAMで一元管理・制御できるようになり、ネットワークセキュリティとコンプライアンスの運用が簡素化されます。

##### AWS Clean Rooms supports larger worker types up to 32 vCPU for PySpark

AWS Clean RoomsのPySpark分析において、最大32 vCPU/244GBメモリの大型ワーカータイプが利用可能になりました。計算負荷の高い複雑なクエリや大規模データセットの処理性能が向上し、マルチタッチアトリビューションモデルなどの高度な分析をより効率的に実行できます。

---

### 開発ツール

#### その他

##### rust-v0.180.0-alpha.10

OpenAIのCodex CLIに関連するRust実装のアルファ版がリリースされました。詳細な変更内容は公開されていませんが、CLIツールの継続的なアップデートの一環として提供されています。

---

## 💡 今日のアクションポイント

| アクション | 対象者 | 優先度 |
|------------|--------|--------|
| Workspace StudioでのAIエージェント権限の棚卸し | 管理者/ユーザー | 🔴 高 |
| Lambda Durable Functionsのバルク停止APIの運用手順への組み込み | クラウドエンジニア | 🟡 中 |
| Google Sheetsの「Only」ボタンによるフィルタ操作の活用 | 全ユーザー | 🟢 低 |

---

## 📚 元記事一覧

| タイトル | カテゴリ | ソース | URL |
|---------|----------|--------|-----|
| AWS Lambda durable functions... | AWS | aws_whats_new | [URL](https://aws.amazon.com/about-aws/whats-new/2026/12/lambda-bulk-stop-executions/) |
| AWS Clean Rooms supports... | AWS | aws_whats_new | [URL](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-clean-rooms-32-vcpu-worker-types-pyspark/) |
| Amazon Connect Customer Global... | AWS | aws_whats_new | [URL](https://aws.amazon.com/about-aws/whats-new/2026/12/connect-customer-global-resiliency-customer-first-callback) |
| Amazon RDS for Db2 now supports... | AWS | aws_whats_new | [URL](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-rds-db2-major-version-upgrade) |
| Amazon VPC IPAM policies... | AWS | aws_whats_new | [URL](https://aws.amazon.com/about-aws/whats-new/2026/12/vpc-ipam-policies-support-nlb/) |
| rust-v0.180.0-alpha.10 | その他 | openai_codex_cli | [URL](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.10) |
| New Workspace MCP and CLI... | Workspace | google_workspace | [URL](http://workspaceupdates.googleblog.com/2026/12/new-workspace-mcp-and-cli-updates-and-workspace-studio-approval-controls.html) |
| Find and organize your AI agents... | Workspace | google_workspace | [URL](http://workspaceupdates.googleblog.com/2026/12/find-and-organize-your-ai-agents-in-new-Agents-section-in-Google-Chat.html) |
| More reliable refreshes for... | Workspace | google_workspace | [URL](http://workspaceupdates.googleblog.com/2026/12/more-reliable-refreshes-for-complex-BigQuery-queries-in-Connected-Sheets.html) |
| Filter data to a single value... | Workspace | google_workspace | [URL](http://workspaceupdates.googleblog.com/2026/12/filter-data-to-single-value-in-one-click-in-Google-Sheets.html) |
| Turn Google Docs and PDFs into... | Workspace | google_workspace | [URL](http://workspaceupdates.googleblog.com/2026/12/turn-google-docs-and-pdfs-into-higher-quality-customizable-videos-with-Google-Vids.html) |

---

## 📢 Slack通知用サマリー

<!-- SLACK_SUMMARY_START -->
🚀 **今日の注目ポイント**

Google WorkspaceがAIエージェント管理を強化し、Chat内の専用セクションやStudioでの権限管理が可能に。

📌 **ピックアップ**
• Google ChatにAIエージェント専用セクションが新設
• AWS LambdaでDurable Functionsの一括停止APIが利用可能に
• Google VidsがDocs/PDFからの動画生成機能を大幅強化
• AWS Clean RoomsがPySpark向けに最大32 vCPUの大型ワーカーをサポート

👉 詳細はサイトでチェック！
<!-- SLACK_SUMMARY_END -->

---

*生成日: 2026-12-20*