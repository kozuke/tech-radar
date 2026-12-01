# Tech Radar Daily Digest - 2026-12-01

今日の技術ニュースから注目のトピックをお届けします。

---

## 🔥 注目トピック

**Amazon EBSが「Adaptive Volumes」を発表し、従量課金モデルへ転換**
Amazon EBSは、プロビジョニングしたボリュームサイズではなく、実際に使用したデータ量に基づいて課金される「Adaptive Volumes」を発表しました。これまでユーザーは将来のデータ増加を見越して過剰な容量を確保し、未使用分に対してもコストを支払う必要がありましたが、この新機能によりストレージコストを大幅に削減可能となります。特にgp3a（General Purpose）では最大50%、io2a（Provisioned IOPS）では最大25%のコスト削減が見込まれており、クラウドストレージの経済性が大きく向上します。

**Google Cloud TPUによる大規模MoEモデルのトレーニング効率化**
Googleは、第7世代TPU「Ironwood」を用いて、671BパラメータのMoEモデル「DeepSeek-V3」を8,192チップ規模でトレーニングするベンチマーク結果を公開しました。FSDP（Fully Sharded Data Parallel）とEP（Expert Parallelism）を組み合わせた最適化レシピにより、8,192チップでのトレーニングを1.7分で完了させる高いスケーラビリティを実証しました。大規模モデルの学習における計算・メモリ・インターコネクトのボトルネックを解消する手法として、今後の大規模AI開発の指針となる重要な成果です。

---

## 📰 今日のニュース

### AI/LLM

#### Claude Code / Anthropic
##### v2.1.333（Claude Code）
Claude Codeの最新リリースでは、リポジトリルートの`REVIEW.md`に基づいたローカルコードレビュー機能が追加されました。また、エージェントの並列実行制御や、プラグイン開発者向けのOpenTelemetry連携、UIカスタマイズ機能が大幅に強化されています。

**機能別の概要**

| 機能 | 概要 |
|------|------|
| コードレビュー | リポジトリの`REVIEW.md`に従ったローカルレビューをサポート。 |
| エージェント制御 | ワークフロー内の特定エージェントのみを停止する機能を追加。 |
| プラグイン拡張 | `$.ui.render`や`$.http.stream`など、プラグインがUIや通信を制御するAPIを拡充。 |

**技術ポイント**

| 項目 | 詳細 |
|------|------|
| 主要技術 | Claude Code CLI, OpenTelemetry |
| 特徴・性能 | 柔軟なプラグインシステムとエージェント制御の強化 |

> 🔗 **参考リンク**
> https://github.com/anthropics/claude-code/releases/tag/v2.1.333

##### v2.15.0（Anthropic Python SDK）
Anthropic Python SDKのアップデートでは、Admin API向けのエラーコード追加や、構造化出力ヘルパーの堅牢化が行われました。また、古いClaude Sonnet 4.5モデルのサポート終了に伴うクリーンアップも実施されています。

> 🔗 **参考リンク**
> https://github.com/anthropics/anthropic-sdk-python/releases/tag/v2.15.0

#### OpenAI / Codex
##### 0.174.0-alpha.11〜15
Codex CLIのアルファ版リリースが連続して行われました。主に内部的な修正や安定性の向上が図られており、開発環境におけるCLIツールの継続的な改善が続いています。

> 🔗 **参考リンク**
> https://github.com/openai/codex/releases/tag/rust-v0.174.0-alpha.15

#### Devin
##### 2026-11-30 リリースノート
Devinの最新アップデートでは、ボット設定のUI刷新や、組織管理者によるクラウドIDE/ターミナルの無効化機能など、エンタープライズ向けの制御機能が強化されました。また、パブリックリポジトリのレビューが個人のアカウントポリシーに準拠するよう変更されました。

> 🔗 **参考リンク**
> https://docs.devin.ai/release-notes/overview#2026-11-30-bots

---

### クラウド

#### AWS
##### AWS Interconnect - last mile (AT&T対応)
AWS Interconnect - last mileがAT&Tのネットワークに対応し、一般提供が開始されました。データセンターからAWSへのマネージドなプライベート接続を、MACsec暗号化付きで提供し、1Gbpsから100Gbpsまでオンデマンドで拡張可能です。

> 🔗 **参考リンク**
> https://aws.amazon.com/about-aws/whats-new/2026/11/interconnect-last-mile-ga-att/

##### Amazon EBS Multi-AZ Volumes
EBSがマルチAZボリュームをサポートし、同一リージョン内の2つのAZ間で同期的なデータ書き込みが可能になりました。これにより、アプリケーション側でレプリケーションを管理することなく、高い可用性と耐久性を実現します。

> 🔗 **参考リンク**
> https://aws.amazon.com/about-aws/whats-new/2026/11/ebs-multi-az-volumes

##### AWS Amplifyの刷新
Amplifyがホスティング、PostgreSQL、認証、Data APIを統合したサービスとして再定義されました。AIコーディングエージェントとの親和性を高め、コードからライブURLへのデプロイを1分以内に行える環境を提供します。

> 🔗 **参考リンク**
> https://aws.amazon.com/about-aws/whats-new/2026/11/reintroducing-aws-amplify-for-web-apps/

---

## 💡 今日のアクションポイント

| アクション | 対象者 | 優先度 |
|------------|--------|--------|
| EBSボリュームのコスト最適化（gp3a/io2aへの移行検討） | クラウドインフラ管理者 | 🔴 高 |
| AWS AmplifyのAIエージェント連携機能の試用 | フロントエンド/フルスタック開発者 | 🟡 中 |
| Claude Codeの`REVIEW.md`導入によるレビュー標準化 | チームリード/開発者 | 🟡 中 |

---

## 📚 元記事一覧

| タイトル | カテゴリ | ソース | URL |
|---------|----------|--------|-----|
| AWS Interconnect - last mile is now generally available with AT&T | クラウド | AWS | [URL](https://aws.amazon.com/about-aws/whats-new/2026/11/interconnect-last-mile-ga-att/) |
| Amazon EBS announces Adaptive Volumes | クラウド | AWS | [URL](https://aws.amazon.com/about-aws/whats-new/2026/11/ebs-adaptive-volumes) |
| Amazon EBS now supports multi-Availability Zone volumes | クラウド | AWS | [URL](https://aws.amazon.com/about-aws/whats-new/2026/11/ebs-multi-az-volumes) |
| AWS Elastic Disaster Recovery now supports Amazon EBS multi-AZ volumes | クラウド | AWS | [URL](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-drs-supports-ebs-multi-az/) |
| Reintroducing AWS Amplify | クラウド | AWS | [URL](https://aws.amazon.com/about-aws/whats-new/2026/11/reintroducing-aws-amplify-for-web-apps/) |
| v2.1.333 (Claude Code) | AI/LLM | GitHub | [URL](https://github.com/anthropics/claude-code/releases/tag/v2.1.333) |
| Benchmarking MoE Training on Ironwood | AI/LLM | Google | [URL](https://developers.googleblog.com/benchmarking-moe-training-on-ironwood-part-1-scaling-to-8k-chips/) |
| v2.15.0 (Anthropic SDK) | AI/LLM | GitHub | [URL](https://github.com/anthropics/anthropic-sdk-python/releases/tag/v2.15.0) |
| Devin Release Notes (2026-11-30) | AI/LLM | Devin | [URL](https://docs.devin.ai/release-notes/overview#2026-11-30-bots) |

---

## 📢 Slack通知用サマリー

<!-- SLACK_SUMMARY_START -->
🚀 **今日の注目ポイント**
Amazon EBSが従量課金制の「Adaptive Volumes」を発表し、ストレージコストの大幅削減が可能に。

📌 **ピックアップ**
• AWS Amplifyがデータベース統合とAIエージェント連携で刷新
• GoogleがTPUで大規模MoEモデルの高速学習を実証
• Claude Codeがリポジトリベースのコードレビューに対応

👉 詳細はサイトでチェック！
<!-- SLACK_SUMMARY_END -->

---

*生成日: 2026-12-01*