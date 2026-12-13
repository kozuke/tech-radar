# Tech Radar Daily Digest - 2026-12-13

今日の技術ニュースから注目のトピックをお届けします。

---

## 🔥 注目トピック

**AIエージェントの記憶を永続化する「NeptuneMemory」の登場**
Amazon Neptuneが発表した「NeptuneMemory」は、AIエージェントにセッションを超えた長期記憶を持たせるためのオープンソースのグラフベースメモリシステムです。従来、AIエージェントはセッションごとに知識がリセットされ、過去の文脈や学習内容を保持できないという課題がありました。本システムはAmazon Neptune Analytics上で知識を共有グラフとして保持することで、チームやプロジェクト間での知識共有を可能にし、エージェントがチームの慣習や過去の決定事項を理解した上で動作できるようになります。Model Context Protocol (MCP) に対応しており、特定のツールに依存せず、開発効率とエージェントの精度を大幅に向上させる重要な技術革新です。

**Amazon SESによるAI駆動の「Autonomous Replies」**
Amazon SESが発表した「Autonomous Replies」は、メールコミュニケーションをAIエージェントによる双方向の対話型体験へと変革する新機能です。企業は、注文確認や予約リマインダーなどの定型メールを、ユーザーがそのまま返信して質問やタスク完了を行えるインタラクティブなものに進化させることができます。Amazon Bedrock AgentCoreやAWS Lambdaと連携し、メールの受信からスレッド管理までをSESが担うため、開発者はエージェントのロジック構築に集中できるのが大きな利点です。

---

## 📰 今日のニュース

### AI/LLM

#### OpenAI (Codex CLI)

##### Codex CLI リリース (0.177.4, 0.178.0-alpha.4/5)

Codex CLIの最新版およびプレリリース版が相次いで公開されました。これらのリリースには、CLIツールの安定性向上やバグ修正が含まれており、開発環境におけるエージェントの操作性が継続的に改善されています。

**技術ポイント**

| 項目 | 詳細 |
|------|------|
| 主要技術 | Rust, OpenAI Codex |
| 対応環境 | CLI環境 |

> 🔗 **参考リンク**
> https://github.com/openai/codex/releases

---

### クラウド

#### AWS

##### AWS Sign-In が GovCloud (US) で VPC エンドポイントをサポート

AWS GovCloud (US) リージョンにおいて、AWS Sign-In がインターフェイスVPCエンドポイントをサポートしました。これにより、パブリックインターネットを経由せずに、セキュアなネットワーク環境内からサインインおよび認証ワークフローを実行可能となり、厳格なネットワーク分離要件を満たすことが容易になります。

> 🔗 **参考リンク**
> https://aws.amazon.com/about-aws/whats-new/2026/12/aws-sign-in-vpc-govcloud-us/

##### IAM Unused Access Analyzer の無料期間を120日に延長

AWS IAMは、未使用のアクセス権限を特定する「Unused Access Analyzer」の無料試用期間を、従来の90日から120日に延長しました。ロールマネージャーを無効にしているすべてのアカウントが対象となり、最小権限の原則に基づいた権限管理をより長期間、コスト負担なしで検証できるようになります。

> 🔗 **参考リンク**
> https://aws.amazon.com/about-aws/whats-new/2026/12/iam-extends-no-cost-analyzer/

##### Amazon Location Service の API クォータを大幅引き上げ

Amazon Location Serviceにおいて、Routes、Places、Maps関連の主要APIのデフォルトクォータが最大20倍に引き上げられました。これにより、高スループットなワークロードを運用する企業は、事前の申請なしでより大規模なトラフィックを処理できるようになり、運用負荷が軽減されます。

> 🔗 **参考リンク**
> https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-location-service-api-default-quota-increase/

---

### Workspace

#### Google Workspace

##### Google カレンダーの会議室検索・フィルタ機能が強化

Google カレンダーのWeb版において、会議室の検索およびフィルタリング機能が拡張されました。管理者が設定した「建物の階数」や「設備（ホワイトボードやアクセシビリティ対応など）」を条件に会議室を絞り込めるようになり、適切な会議スペースの確保がより迅速に行えるようになります。

> 🔗 **参考リンク**
> http://workspaceupdates.googleblog.com/2026/12/more-filter-and-search-options-for-meeting-rooms-in-Google-Calendar.html

---

## 💡 今日のアクションポイント

| アクション | 対象者 | 優先度 |
|------------|--------|--------|
| NeptuneMemoryを導入しエージェントの記憶を永続化する | AI開発者 | 🔴 高 |
| Amazon SESのAutonomous Repliesでメール対応を自動化する | カスタマーサポート担当 | 🟡 中 |
| IAM Unused Access Analyzerで不要な権限を棚卸しする | セキュリティ管理者 | 🟡 中 |
| Googleカレンダーの会議室属性を管理コンソールで定義する | Workspace管理者 | 🟢 低 |

---

## 📚 元記事一覧

| タイトル | カテゴリ | ソース | URL |
|---------|----------|--------|-----|
| AWS Sign-In now supports interface VPC endpoints... | クラウド | AWS | [link](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-sign-in-vpc-govcloud-us/) |
| AWS IAM extends the no-cost unused access analyzer... | クラウド | AWS | [link](https://aws.amazon.com/about-aws/whats-new/2026/12/iam-extends-no-cost-analyzer/) |
| Amazon Neptune announces NeptuneMemory... | クラウド | AWS | [link](https://aws.amazon.com/about-aws/whats-new/2026/12/neptunememory-amazon-neptune/) |
| Amazon Location Service increases default quotas... | クラウド | AWS | [link](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-location-service-api-default-quota-increase/) |
| Amazon SES introduces Autonomous Replies... | クラウド | AWS | [link](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-ses-autonomous-replies/) |
| 0.178.0-alpha.5 | AI/LLM | GitHub | [link](https://github.com/openai/codex/releases/tag/rust-v0.178.0-alpha.5) |
| 0.178.0-alpha.4 | AI/LLM | GitHub | [link](https://github.com/openai/codex/releases/tag/rust-v0.178.0-alpha.4) |
| 0.177.4 | AI/LLM | GitHub | [link](https://github.com/openai/codex/releases/tag/rust-v0.177.4) |
| More filter and search options for meeting rooms... | Workspace | Google | [link](http://workspaceupdates.googleblog.com/2026/12/more-filter-and-search-options-for-meeting-rooms-in-Google-Calendar.html) |

---

## 📢 Slack通知用サマリー

<!-- SLACK_SUMMARY_START -->
🚀 **今日の注目ポイント**

AIエージェントに長期記憶を与える「NeptuneMemory」が登場。

📌 **ピックアップ**
• Amazon SESがAIによる自動メール返信機能「Autonomous Replies」を発表
• AWS Location ServiceのAPIクォータが最大20倍に大幅増強
• IAMの未使用アクセス分析ツールが無料期間を120日に延長
• Googleカレンダーで会議室の設備・階数フィルタリングが可能に

👉 詳細はサイトでチェック！
<!-- SLACK_SUMMARY_END -->

---

*生成日: 2026-12-13*