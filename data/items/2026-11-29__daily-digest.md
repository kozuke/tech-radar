# Tech Radar Daily Digest - 2026-11-29

今日の技術ニュースから注目のトピックをお届けします。

---

## 🔥 注目トピック

Amazon API Gatewayで新たに「API Portal」が発表されました。これは、組織内のAPIやAIエンドポイントを自動的に発見・管理・ドキュメント化するための統合プラットフォームです。これまで多くの組織が抱えていた「どのAPIが稼働し、どれが放置されているか不明」という可視性の課題を、トラフィックログと設定情報から自動的にインベントリを作成することで解決します。

特に注目すべきは、AIエンドポイント（MCPサーバーやLLMエンドポイントなど）の自動識別機能と、AWS WAFと連携したセキュリティ評価機能です。これにより、開発者はAPIのライフサイクル管理を効率化しつつ、セキュリティリスクを早期に発見できるようになります。内部・外部向けにブランド化されたドキュメントポータルも提供されるため、APIエコシステムのガバナンスと開発者体験の向上が期待されます。

---

## 📰 今日のニュース

### クラウド

#### AWS

##### AWS IoT Core quotas and usage are now visible in AWS Service Quotas console

AWS IoT Coreの主要なサービスクォータと現在の使用状況が、AWS Service Quotasコンソールで直接確認できるようになりました。これにより、API制限に達する前にアラームを設定したり、計画的なリソース増強に向けたクォータ引き上げ申請が容易になります。

**技術ポイント**

| 項目 | 詳細 |
|------|------|
| 主要技術 | AWS IoT Core, AWS Service Quotas, Amazon CloudWatch |
| 特徴・性能 | データプレーン（メッセージング）およびコントロールプレーンのクォータ可視化 |
| 対応環境 | 全AWSリージョン |
| 関連サービス | Amazon CloudWatch（アラーム設定用） |

> 🔗 **参考リンク**
> https://aws.amazon.com/about-aws/whats-new/2026/11/aws-iot-core-quota-usage-monitoring/

---

##### AWS Device Farm now supports Android emulators and iOS simulators

AWS Device Farmで、実機に加えてAndroidエミュレーターとiOSシミュレーターが利用可能になりました。これにより、開発パイプラインの初期段階（プルリクエストやビルド時）での高速なテストが可能となり、実機テストが必要な回帰テストと役割を分担することでコストと時間の最適化を実現します。

**技術ポイント**

| 項目 | 詳細 |
|------|------|
| 主要技術 | AWS Device Farm |
| 特徴・性能 | 仮想デバイスによる高速なテスト実行、既存のDevice Farm APIと互換性あり |
| 対応環境 | AWS Device Farm提供全リージョン |
| 関連サービス | Android/iOS開発環境 |

> 🔗 **参考リンク**
> https://aws.amazon.com/about-aws/whats-new/2026/11/device-farm-virtual-devices/

---

##### AWS IAM extends trusted identity propagation to IAM federation and IAM Roles Anywhere

AWSの「信頼されたID伝播（TIP）」機能が、IAMフェデレーションおよびIAM Roles Anywhereに拡張されました。これにより、ユーザーやワークロードのID情報をIAMロールセッション間で一貫して保持し、CloudTrailでの追跡やポリシー条件でのアクセス制御が容易になります。

**技術ポイント**

| 項目 | 詳細 |
|------|------|
| 主要技術 | AWS IAM, IAM Identity Center, SAML/OIDC |
| 特徴・性能 | ID情報の伝播、IAM outbound identity federationによるJWT発行 |
| 対応環境 | 全商用リージョン、GovCloud、欧州ソブリンクラウド |
| 関連サービス | AWS CloudTrail, IAM Identity Center |

> 🔗 **参考リンク**
> https://aws.amazon.com/about-aws/whats-new/2026/11/aws-iam/

---

##### Amazon OpenSearch Service optimized engine supports high-cardinality query and DSL

Amazon OpenSearch Serviceの最適化エンジンが、分散結合（Distributed Joins）や高カーディナリティ集計、OpenSearchクエリDSLをサポートしました。これにより、複数のインデックスにまたがるデータの結合や、数百万のホスト・ユーザーを対象とした集計が、データを単一インデックスにコピーすることなく高速に実行可能となります。

**技術ポイント**

| 項目 | 詳細 |
|------|------|
| 主要技術 | Amazon OpenSearch Service 3.9, PPL, SQL |
| 特徴・性能 | 分散結合、高カーディナリティ集計、クエリDSL対応 |
| 対応環境 | OpenSearch 3.9以降（主要リージョンで展開） |
| 関連サービス | Amazon OpenSearch Service |

> 🔗 **参考リンク**
> https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-opensearch-service-distributed-joins/

---

## 💡 今日のアクションポイント

| アクション | 対象者 | 優先度 |
|------------|--------|--------|
| API Portalを導入し、組織内のシャドウAPIやAIエンドポイントを棚卸しする | クラウド管理者/セキュリティ担当 | 🔴 高 |
| IoT Coreのクォータ監視アラームをCloudWatchで設定する | IoTインフラエンジニア | 🟡 中 |
| Device Farmの仮想デバイスをCI/CDパイプラインに組み込みテストを高速化する | モバイルアプリ開発者 | 🟡 中 |

---

## 📚 元記事一覧

| タイトル | カテゴリ | ソース | URL |
|---------|----------|--------|-----|
| AWS IoT Core quotas and usage are now visible in AWS Service Quotas console | クラウド | rss:aws_whats_new | https://aws.amazon.com/about-aws/whats-new/2026/11/aws-iot-core-quota-usage-monitoring/ |
| AWS Device Farm now supports Android emulators and iOS simulators | クラウド | rss:aws_whats_new | https://aws.amazon.com/about-aws/whats-new/2026/11/device-farm-virtual-devices/ |
| AWS IAM extends trusted identity propagation... | クラウド | rss:aws_whats_new | https://aws.amazon.com/about-aws/whats-new/2026/11/aws-iam/ |
| Amazon OpenSearch Service optimized engine supports high-cardinality query and DSL | クラウド | rss:aws_whats_new | https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-opensearch-service-distributed-joins/ |
| Amazon API Gateway announces API Portal | クラウド | rss:aws_whats_new | https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-api-gateway-announces-api-portal/ |

---

## 📢 Slack通知用サマリー

<!-- SLACK_SUMMARY_START -->
🚀 **今日の注目ポイント**

Amazon API Gatewayで、組織内のAPIやAIエンドポイントを自動発見・管理できる「API Portal」が発表されました。

📌 **ピックアップ**
• API Portal: API/AIエンドポイントの可視化とガバナンスを強化
• OpenSearch: 分散結合と高カーディナリティ集計をサポート
• Device Farm: Android/iOSの仮想デバイス対応でテストを高速化
• IAM: 信頼されたID伝播がフェデレーション等へ拡張

👉 詳細はサイトでチェック！
<!-- SLACK_SUMMARY_END -->

---

*生成日: 2026-11-29*