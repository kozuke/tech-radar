# Tech Radar Daily Digest - 2026-12-07

今日の技術ニュースから注目のトピックをお届けします。

---

## 🔥 注目トピック

AWSは、AIエージェントや開発者の生産性を高めるための「AWS Agent Registry」の機能強化と、AIエージェントの運用を支える「Claude Managed Agents for Amazon Bedrock」のプレビュー公開を発表しました。特にAgent Registryの「Fleet View」は、組織内の全エージェントを中央管理し、リスク監視やクォンティティ（隔離）をワンクリックで実行できる強力なガバナンス機能を提供します。

また、Cursorも「Cloud Agents」のマルチプレイヤー（チーム共同作業）対応を強化し、SlackやGitHubなどの共有環境でチーム共有のサービスアカウントを用いて安全にエージェントを操作・制御できる仕組みを導入しました。これらの動きは、AIエージェントが個人の実験段階から、企業組織のワークフローに深く組み込まれる「運用フェーズ」へ移行していることを強く示唆しています。

---

## 📰 今日のニュース

### AI/LLM

#### AWS (Amazon Bedrock / AgentCore)

##### Amazon Bedrock AgentCoreのコスト可視化と評価機能の強化

Amazon Bedrock AgentCoreは、AIエージェントのコストをセッションやトレース単位で詳細に可視化する機能を導入し、予測困難だったエージェントの運用コスト管理を容易にしました。また、組み込み評価機能の価格を最大10倍引き下げることで、開発者がコストを気にせず頻繁にエージェントの品質評価を行える環境を提供します。

**技術ポイント**

| 項目 | 詳細 |
|------|------|
| 主要技術 | Amazon Bedrock AgentCore |
| 特徴・性能 | コストのリアルタイム可視化、評価コストの10倍削減 |
| 対応環境 | AWS US West/Eastリージョン |

> 🔗 **参考リンク**
> https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-agent-fleet-cost-visibility/

##### Claude Managed Agents for Amazon Bedrock (Preview)

AnthropicのClaudeをベースにしたAIエージェントを、AWSの信頼された環境内でフルマネージドで実行できるサービスがプレビュー公開されました。IAMによるアクセス制御やCloudTrailによる監査が可能で、既存のAWSインフラと統合されたセキュアなエージェント運用を実現します。

> 🔗 **参考リンク**
> https://aws.amazon.com/about-aws/whats-new/2026/12/claude-managed-agents-amazon-bedrock-preview/

##### Amazon ErgoのAmazon Bedrock対応

ソフトウェアエンジニアリングとエージェントワークフローに特化したオープンウェイトモデル「Amazon Ergo」がBedrockで利用可能になりました。高速なタスク完了と低コストを両立し、SageMaker AIでのファインチューニングもサポートしています。

> 🔗 **参考リンク**
> https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-ergo-open-weight-foundation-model-amazon-bedrock/

#### Cursor

##### Cloud Agentsのマルチプレイヤー対応強化

CursorのCloud Agentsがチームでの共同作業を前提とした設計に刷新されました。SlackやGitHubなどの共有プラットフォーム上で、チーム共有のサービスアカウントを使用してエージェントを操作でき、個人の認証情報に依存しない安全なマルチプレイヤー・ステアリングが可能になりました。

> 🔗 **参考リンク**
> https://cursor.com/changelog#2026-12-07-cloud-agents-are-now-built-for-multiplayer-teamwork-and-steering-by-default-ment

---

### クラウド

#### AWS

##### AWS Continuum for software supply chain (Preview)

ソフトウェアサプライチェーン攻撃から開発者やAIエージェントを保護するための新機能がプレビュー公開されました。オープンソースパッケージやMCPサーバーをインストール前にスキャンして悪意のあるものをブロックするほか、セキュアなコンテナランタイムイメージを提供します。

> 🔗 **参考リンク**
> https://aws.amazon.com/about-aws/whats-new/2026/12/continuum-software-supply-chain-preview/

##### AWS Agent RegistryのFleet View機能

組織内の全エージェントを中央管理する「Fleet View」が一般提供されました。EKSやDevOps Agentを含む多様なエージェントを可視化し、リスクデータに基づく承認ワークフローや、問題発生時の即時隔離機能を提供します。

> 🔗 **参考リンク**
> https://aws.amazon.com/about-aws/whats-new/2026/12/aws-agent-registry-fleet-view-governance/

---

## 💡 今日のアクションポイント

| アクション | 対象者 | 優先度 |
|------------|--------|--------|
| AgentCoreのコスト可視化設定の有効化 | AIインフラ管理者 | 🔴 高 |
| Cursor Cloud Agentsのチーム共有設定の確認 | 開発チームリーダー | 🟡 中 |
| AWS Continuumによるサプライチェーン保護の導入検討 | セキュリティエンジニア | 🟡 中 |

---

## 📚 元記事一覧

| タイトル | カテゴリ | ソース | URL |
|---------|----------|--------|-----|
| AWS Continuum for software supply chain | クラウド | AWS | [リンク](https://aws.amazon.com/about-aws/whats-new/2026/12/continuum-software-supply-chain-preview/) |
| Claude Managed Agents for Amazon Bedrock | AI/LLM | AWS | [リンク](https://aws.amazon.com/about-aws/whats-new/2026/12/claude-managed-agents-amazon-bedrock-preview/) |
| Amazon Bedrock AgentCore cost visibility | AI/LLM | AWS | [リンク](https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-agent-fleet-cost-visibility/) |
| Amazon Ergo on Amazon Bedrock | AI/LLM | AWS | [リンク](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-ergo-open-weight-foundation-model-amazon-bedrock/) |
| AWS Agent Registry Fleet View | クラウド | AWS | [リンク](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-agent-registry-fleet-view-governance/) |
| Devin Sessions & Workspace updates | AI/LLM | Cognition | [リンク](https://docs.devin.ai/release-notes/overview#2026-12-03-sessions-workspace) |
| Cursor Cloud Agents Multiplayer | AI/LLM | Cursor | [リンク](https://cursor.com/changelog#2026-12-07-cloud-agents-are-now-built-for-multiplayer-teamwork-and-steering-by-default-ment) |

---

## 📢 Slack通知用サマリー

<!-- SLACK_SUMMARY_START -->
🚀 **今日の注目ポイント**

AWSがAIエージェントの運用ガバナンスを強化。Agent RegistryのFleet ViewやClaude Managed Agentsで、企業レベルの安全なAI運用が可能に。

📌 **ピックアップ**
• AWS: エージェントのコスト可視化とサプライチェーン保護機能がプレビュー公開
• Cursor: Cloud Agentsがチーム共同作業に最適化、安全なマルチプレイヤー操作を実現
• Amazon Ergo: ソフトウェア開発特化のオープンウェイトモデルがBedrockに登場

👉 詳細はサイトでチェック！
<!-- SLACK_SUMMARY_END -->

---

*生成日: 2026-12-07*