# Tech Radar Daily Digest - 2026-12-18

今日の技術ニュースから注目のトピックをお届けします。

---

## 🔥 注目トピック

**Apache Iceberg マテリアライズド・ビューによるデータパイプラインのSQL化**
AWSは、Apache Icebergマテリアライズド・ビューを使用して、データレイクのパイプライン全体をSQLで構築・管理できる機能を発表しました。従来、複雑なオーケストレーションコードやテーブルの完全再構築が必要だったパイプライン処理を、Governed（管理された）マテリアライズド・ビューとして定義することで、増分更新が可能になります。AWSのテストでは、分析クエリが直接クエリする場合と比較して9倍以上高速化しており、データエンジニアリングの効率とパフォーマンスが大幅に向上します。

**Google Workspaceのセキュリティ・運用管理機能の強化**
Googleは、Workspaceの監査ログをGoogle Cloud Loggingへ直接ストリーミングする機能や、管理コンソールでのネストされたフィルタリング機能を拡充しました。これにより、GmailやDriveなどのアクティビティログをGoogle Cloudの強力な分析ツールで一元管理し、サードパーティのSIEMとの連携や、より詳細なセキュリティ調査が可能になります。また、AI開発プラットフォーム「Google Antigravity」がWorkspaceアカウントから直接利用可能になるなど、エンタープライズ環境でのAI活用とガバナンスの両立が加速しています。

---

## 📰 今日のニュース

### AI/LLM

#### Claude Code

##### v2.1.352

Claude Codeに、スタックされたブランチをまとめてレビューする機能や、MCPツールへのアクセス制御設定の強化など、開発者体験を向上させる多数のアップデートが実装されました。また、macOS環境でのローカルポート接続許可や、RustプロジェクトでのAnthropic SDK利用の推奨など、より実用的な開発環境への最適化が進んでいます。

**機能別の概要**

| 機能 | 概要 |
|------|------|
| スタックレビュー | `/code-review --stack` でブランチとその依存先をまとめてレビュー可能に。 |
| MCP制御 | 設定ファイルでMCPツールのパラメータ単位のアクセス制御（deny/ask）が可能に。 |
| 高速モード | Google Cloud上のClaudeモデルで、Opus 5.5等の高速実行モード（`/fast`）を追加。 |

**技術ポイント**

| 項目 | 詳細 |
|------|------|
| 主要技術 | Claude Code, MCP (Model Context Protocol) |
| 特徴・性能 | スタックブランチ対応、Rust SDK統合、サンドボックスのネットワーク制御 |
| 対応環境 | macOS, Linux, Chrome |

> 🔗 **参考リンク**
> https://github.com/anthropics/claude-code/releases/tag/v2.1.352

---

#### Gemini / Google AI

##### Beyond the chat window: Calling Gemini Enterprise agents with A2A

Gemini Enterpriseのカスタムエージェントを、チャット画面以外から呼び出すための「Agent2Agent (A2A)」プロトコル活用ガイドが公開されました。マネージドA2Aプロキシを利用することで、追加のサーバー構築なしに、既存のADKエージェントを外部アプリやSlack/Teamsボットから安全に呼び出すことが可能になります。

> 🔗 **参考リンク**
> https://developers.googleblog.com/beyond-the-chat-window-calling-gemini-enterprise-agents-with-a2a/

##### Run Gemma 4 faster on desktop with new LiteRT accelerators

LiteRTランタイムがアップデートされ、Gemma 4モデルのデスクトップ実行が最大1.6倍高速化しました。NVIDIA TensorRT、Apple Core AI、Intel OpenVINOの各バックエンドに対応し、ハードウェアアクセラレーションを活用することで、オフラインでの推論や低遅延なコード生成がより効率的に実現されます。

> 🔗 **参考リンク**
> https://developers.googleblog.com/run-gemma-4-faster-on-desktop-with-new-litert-accelerators/

---

### クラウド

#### AWS

##### AWS CloudFormation introduces stack alias

CloudFormationでスタックにエイリアス（別名）を付与できるようになりました。これにより、リソースを再作成することなくスタック名を変更できるため、組織の命名規則変更やチーム再編に柔軟に対応可能です。

> 🔗 **参考リンク**
> https://aws.amazon.com/about-aws/whats-new/2026/12/cloudformation-stack-aliases/

---

## 💡 今日のアクションポイント

| アクション | 対象者 | 優先度 |
|------------|--------|--------|
| Icebergマテリアライズド・ビューの検証 | データエンジニア | 🔴 高 |
| Workspace監査ログのCloud Logging連携設定 | セキュリティ管理者 | 🟡 中 |
| Claude Codeのアップデートと設定確認 | 開発者 | 🟢 低 |

---

## 📚 元記事一覧

| タイトル | カテゴリ | ソース | URL |
|---------|----------|--------|-----|
| Apache Iceberg materialized views... | クラウド | AWS | [URL](https://aws.amazon.com/about-aws/whats-new/2026/12/iceberg-materialized-views-for-data-pipelines/) |
| AWS CloudFormation introduces stack alias... | クラウド | AWS | [URL](https://aws.amazon.com/about-aws/whats-new/2026/12/cloudformation-stack-aliases/) |
| v2.1.352 | AI/LLM | Anthropic | [URL](https://github.com/anthropics/claude-code/releases/tag/v2.1.352) |
| Beyond the chat window: Calling Gemini... | AI/LLM | Google | [URL](https://developers.googleblog.com/beyond-the-chat-window-calling-gemini-enterprise-agents-with-a2a/) |
| Stream Google Workspace audit log... | Workspace | Google | [URL](http://workspaceupdates.googleblog.com/2026/12/stream-google-workspace-audit-log-events-directly-to-Google-Cloud-Logging.html) |

---

## 📢 Slack通知用サマリー

<!-- SLACK_SUMMARY_START -->
🚀 **今日の注目ポイント**

Apache Icebergのマテリアライズド・ビューがSQLでのパイプライン構築に対応し、クエリが最大9倍高速化しました。

📌 **ピックアップ**
• Claude Code v2.1.352：スタックブランチレビューやMCP制御が強化
• Gemini Enterprise：A2Aプロトコルでエージェントの外部連携が容易に
• Google Workspace：監査ログのCloud Logging直接ストリーミングが可能に

👉 詳細はサイトでチェック！
<!-- SLACK_SUMMARY_END -->

*生成日: 2026-12-18*