# Tech Radar Daily Digest - 2026-11-30

今日の技術ニュースから注目のトピックをお届けします。

---

## 🔥 注目トピック

AWS Glue 6.1の一般提供が開始され、データエンジニアリングの効率化とコスト削減が大幅に強化されました。今回のアップデートでは、Gravitonプロセッサの標準採用やApache Spark 4.1.3への対応に加え、データリネージの自動取得やIceberg形式でのシステムテーブル出力が標準機能として組み込まれています。これにより、パイプラインの可視化やトラブルシューティングが容易になるだけでなく、増分更新に対応したIcebergマテリアライズドビューによって計算コストを最大40%削減可能となり、大規模データ処理の経済性と運用性が飛躍的に向上しました。

また、Amazon OpenSearch Serviceが「兆（Trillion）スケール」のベクトル検索に対応したことも大きな進展です。コスト最適化されたストレージ技術とGPUアクセラレーションを組み合わせることで、従来の40分の1以下のコストで膨大なベクトルデータを保持・検索可能になりました。AIエージェントの普及に伴い増大するベクトルデータの管理において、パフォーマンスを維持しつつコストを抑制できるこのソリューションは、今後のAI基盤構築における重要な選択肢となるでしょう。

---

## 📰 今日のニュース

### AI/LLM

#### ML基盤

##### AWS Glue Data Catalog now supports built-in lineage for data and AI assets

AWS Glue Data CatalogがデータおよびAI資産のリネージ（データの来歴）を自動的にキャプチャする機能を標準搭載しました。これにより、データパイプラインの依存関係を可視化し、変更による影響範囲の特定やトラブルシューティング、モデルの学習データの追跡が容易になります。

**技術ポイント**

| 項目 | 詳細 |
|------|------|
| 主要技術 | OpenLineage, AWS Glue Data Catalog |
| 特徴・性能 | 自動的な列レベルのリネージ記録、依存関係グラフの生成 |
| 対応環境 | Amazon SageMaker AI, Amazon EMR, AWS Glue |
| 関連サービス | Amazon Athena, DuckDB (Iceberg経由) |

> 🔗 **参考リンク**
> https://aws.amazon.com/about-aws/whats-new/2026/11/aws-glue-data-catalog-lineage/

---

### クラウド

#### AWS

##### AWS Glue 6.1 delivers up to 40% lower costs with built-in lineage, system tables, and improved Iceberg materialized views

AWS Glue 6.1が一般提供され、Gravitonワーカーの標準化やSpark 4.1.3へのアップグレードにより、パフォーマンス向上とコスト削減を実現しました。また、Icebergマテリアライズドビューの増分更新機能が強化され、データ処理の効率が大幅に改善されています。

**機能別の概要**

| 機能 | 概要 |
|------|------|
| 自動リネージ | 全てのテーブル書き込み時にOpenLineageイベントを自動生成。 |
| システムテーブル | ジョブのメタデータや実行履歴をIceberg形式で出力し、Athena等で分析可能。 |
| 増分更新 | Icebergマテリアライズドビューにおいて、変更分のみを処理する増分更新をサポート。 |

**技術ポイント**

| 項目 | 詳細 |
|------|------|
| 主要技術 | Apache Spark 4.1.3, Python 3.14, Apache Iceberg |
| 特徴・性能 | 最大40%のコスト削減、最大35%の処理高速化 |
| 対応環境 | 全AWS商用リージョン、GovCloud、中国リージョン |
| 関連サービス | Amazon S3 Tables, Amazon Athena, Amazon Redshift |

> 🔗 **参考リンク**
> https://aws.amazon.com/about-aws/whats-new/2026/11/aws-glue-61-lower-costs-lineage-iceberg/

---

#### AWS

##### Amazon OpenSearch Service now supports trillion-scale vector search with fast, accurate results

Amazon OpenSearch Serviceが兆単位のベクトル検索をサポートし、コスト効率の高いストレージ技術により運用コストを大幅に削減しました。ホットデータに対する25ms以下の低レイテンシと90%以上の再現率を実現しています。

**技術ポイント**

| 項目 | 詳細 |
|------|------|
| 主要技術 | OpenSearch 3.9+, OI2インスタンス |
| 特徴・性能 | 兆スケール対応、従来比40倍のコスト効率、GPUアクセラレーション |
| 対応環境 | 特定のAWSリージョン（北米、欧州、アジア太平洋の一部） |
| 関連サービス | Amazon OpenSearch Service |

> 🔗 **参考リンク**
> https://aws.amazon.com/about-aws/whats-new/2026/11/opensearch-trillion-scale-vectors/

---

### Workspace

#### Google Workspace

##### Google Workspace Weekly Recap - November 27, 2026

Google Workspaceの最新アップデートとして、Google Chatでの表・見出し対応、Meetの1080p標準化、Gemini Notebookのフラッシュカード機能強化などが発表されました。また、開発者向けにWorkspace MCPサーバーやCLIが一般提供され、AIエージェントの構築・管理が簡素化されています。

**機能別の概要**

| 機能 | 概要 |
|------|------|
| Google Chat | アプリやエージェントのメッセージで表や見出しのフォーマットが利用可能に。 |
| Google Meet | 1080pビデオ送信が全ユーザーでデフォルト有効化。 |
| Gemini Notebook | フラッシュカードの学習機能が強化され、記憶定着をサポート。 |
| Workspace AI | MCPサーバーやCLIの一般提供により、AIエージェント開発を標準化。 |

> 🔗 **参考リンク**
> http://workspaceupdates.googleblog.com/2026/11/weekly-recap-11-27-2026.html

---

## 💡 今日のアクションポイント

| アクション | 対象者 | 優先度 |
|------------|--------|--------|
| AWS GlueジョブのGlue 6.1へのアップグレード検討 | データエンジニア | 🔴 高 |
| 新規GlueジョブでのGravitonワーカーの選択 | データエンジニア | 🟡 中 |
| ACMプランの組織内確認と管理の一元化 | セキュリティ管理者 | 🟡 中 |
| OpenSearchでのベクトル検索のコスト最適化設定確認 | インフラエンジニア | 🟢 低 |

---

## 📚 元記事一覧

| タイトル | カテゴリ | ソース | URL |
|---------|----------|--------|-----|
| AWS Glue Data Catalog now supports built-in lineage... | ML基盤 | aws_whats_new | https://aws.amazon.com/about-aws/whats-new/2026/11/aws-glue-data-catalog-lineage/ |
| AWS Certificate Manager announces Essentials and Pro plans | クラウド | aws_whats_new | https://aws.amazon.com/about-aws/whats-new/2026/11/aws-certificate-manager-essentials-pro-plans/ |
| AWS Glue now offers AWS Graviton-based workers... | クラウド | aws_whats_new | https://aws.amazon.com/about-aws/whats-new/2026/11/aws-glue-graviton-processors-lower-costs/ |
| AWS Glue 6.1 delivers up to 40% lower costs... | クラウド | aws_whats_new | https://aws.amazon.com/about-aws/whats-new/2026/11/aws-glue-61-lower-costs-lineage-iceberg/ |
| Amazon OpenSearch Service now supports trillion-scale... | クラウド | aws_whats_new | https://aws.amazon.com/about-aws/whats-new/2026/11/opensearch-trillion-scale-vectors/ |
| Google Workspace Weekly Recap - November 27, 2026 | Workspace | google_workspace | http://workspaceupdates.googleblog.com/2026/11/weekly-recap-11-27-2026.html |

---

## 📢 Slack通知用サマリー

<!-- SLACK_SUMMARY_START -->
🚀 **今日の注目ポイント**

AWS Glue 6.1が一般提供開始。Graviton標準化とIceberg増分更新で最大40%のコスト削減を実現。

📌 **ピックアップ**
• AWS Glue 6.1：リネージ自動取得とシステムテーブル出力に対応
• Amazon OpenSearch：兆スケールのベクトル検索を低コストで実現
• Google Workspace：AIエージェント開発用MCPサーバーが一般提供開始

👉 詳細はサイトでチェック！
<!-- SLACK_SUMMARY_END -->

---

*生成日: 2026-11-30*