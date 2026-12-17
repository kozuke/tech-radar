# Tech Radar Daily Digest - 2026-12-17

今日の技術ニュースから注目のトピックをお届けします。

---

## 🔥 注目トピック

**AIエージェントの評価と信頼性向上に向けたエコシステムの拡大**
GoogleとDevin（Cognition）の両社から、AIエージェントの運用と評価に関する重要なアップデートが相次ぎました。Googleは「Harbor」フレームワークや「AI Catalog」「ARD（Agentic Resource Discovery）」を通じ、エージェントが環境を操作する際の「結果」と「プロセス」を検証する標準化を推進しています。一方、Devinはレッドチームによるセキュリティスキャン機能を大幅に強化し、エージェントの自律的なアクションに伴うリスク（プロンプトインジェクションや権限の逸脱など）を自動検知する仕組みを拡充しました。これらの動きは、AIエージェントが実験段階からエンタープライズ環境での実用フェーズへ移行する中で、信頼性とガバナンスが最優先事項となっていることを示しています。

---

## 📰 今日のニュース

### AI/LLM

#### Claude Code / Anthropic
##### Claude Code v2.1.349-351
Claude CodeにMCPサーバーからのイベント購読機能や、Claude APIドキュメントを検索する組み込みプラグインが追加されました。また、Bashコマンドの誤検知修正や、Amazon Bedrock/Google Cloud Agent Platformでのモデル選択ロジックの改善など、信頼性向上のための修正が多数行われています。

**機能別の概要**

| 機能 | 概要 |
|------|------|
| MCPイベント購読 | MCPサーバーからのイベントをリアルタイムで受信可能に（Pro/Max/Ultraでベータ提供）。 |
| Claude Platformプラグイン | 開発中にClaude APIドキュメントをIDE内で直接検索可能に。 |
| Web検索モデル選択 | `CLAUDE_CODE_WEB_SEARCH_MODEL`でWeb検索に使用するモデルを指定可能に。 |

**技術ポイント**

| 項目 | 詳細 |
|------|------|
| 主要技術 | Claude Code, MCP, OpenTelemetry |
| 対応環境 | macOS, Linux, WSL |
| 関連サービス | Amazon Bedrock, Google Cloud Agent Platform |

> 🔗 **参考リンク**
> https://github.com/anthropics/claude-code/releases

---

#### Gemini / Google
##### Geminiエージェントの評価とADK for Java 2.0
Googleはエージェントの環境操作を検証するためのオープンフレームワーク「Harbor」と、Java環境でのエージェント開発を効率化する「ADK for Java 2.0」を発表しました。特にADK 2.0ではグラフベースのワークフローが導入され、エンタープライズ環境で求められる決定論的な制御と型安全なパイプライン構築が可能になります。

**機能別の概要**

| 機能 | 概要 |
|------|------|
| Harbor | エージェントのタスクと軌跡を標準化し、再現可能な環境で評価するフレームワーク。 |
| ADK for Java 2.0 | グラフベースのワークフローにより、LLMエージェントとビジネスロジックを統合。 |

**技術ポイント**

| 項目 | 詳細 |
|------|------|
| 主要技術 | Java 17+, RxJava, MCP |
| 特徴・性能 | グラフ構造による構築時の型検証と、ノード単位の再試行・タイムアウト設定。 |

> 🔗 **参考リンク**
> https://developers.googleblog.com/announcing-adk-for-java-20-graph-based-workflows-for-production-jvm-agents/

---

### クラウド

#### AWS
##### AWS IAM Cross Organization Delegation and Access (CODA)
AWSは、MSPや中央ITチームが複数の顧客アカウントを安全に管理するための新機能「CODA」をリリースしました。顧客は権限と期間を個別に承認でき、プロバイダーは短命な認証情報を使用してセキュアに運用作業を行えます。

**技術ポイント**

| 項目 | 詳細 |
|------|------|
| 主要技術 | AWS IAM, AWS CloudTrail |
| 対応環境 | 商用AWSリージョン（一部を除く） |
| 関連サービス | Business Support+, Enterprise Support |

> 🔗 **参考リンク**
> https://aws.amazon.com/about-aws/whats-new/2026/12/aws-iam-crossorgdelegationaccess/

---

## 💡 今日のアクションポイント

| アクション | 対象者 | 優先度 |
|------------|--------|--------|
| Claude Codeの最新版へのアップデートとMCP連携の確認 | 開発者 | 🟡 中 |
| Google Workspace管理コンソールでのGemini設定確認 | 管理者 | 🟡 中 |
| AWS環境でのCODA導入による権限管理の最適化検討 | クラウド管理者 | 🟢 低 |

---

## 📚 元記事一覧

| タイトル | カテゴリ | ソース | URL |
|---------|----------|--------|-----|
| AWS IAM Cross Organization Delegation and Access | クラウド | AWS | https://aws.amazon.com/about-aws/whats-new/2026/12/aws-iam-crossorgdelegationaccess/ |
| Amazon Aurora DSQL now supports savepoints | データベース | AWS | https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-dsql-savepoints/ |
| v2.1.349 (Claude Code) | AI/LLM | GitHub | https://github.com/anthropics/claude-code/releases/tag/v2.1.349 |
| Announcing ADK for Java 2.0 | AI/LLM | Google | https://developers.googleblog.com/announcing-adk-for-java-20-graph-based-workflows-for-production-jvm-agents/ |
| Bringing the Gemini agent to Workspace Business | Workspace | Google | http://workspaceupdates.googleblog.com/2026/12/bringing-gemini-agent-and-new-admin-controls-to-Google-Workspace-Business-plans.html |

---

## 📢 Slack通知用サマリー

<!-- SLACK_SUMMARY_START -->
🚀 **今日の注目ポイント**
AIエージェントの信頼性向上へ：Googleの評価フレームワーク「Harbor」とDevinのセキュリティスキャン強化が公開。

📌 **ピックアップ**
• Claude Code v2.1.349：MCPイベント購読やAPIドキュメント検索プラグインを追加。
• Google ADK for Java 2.0：グラフベースのワークフローでエージェント開発を堅牢化。
• AWS CODA：組織間での安全な権限委譲とアクセス管理を実現。

👉 詳細はサイトでチェック！
<!-- SLACK_SUMMARY_END -->

---

*生成日: 2026-12-17*