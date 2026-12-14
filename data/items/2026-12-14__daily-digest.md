# Tech Radar Daily Digest - 2026-12-14

今日の技術ニュースから注目のトピックをお届けします。

---

## 🔥 注目トピック

Amazon Aurora DSQLで「ポイントインタイムリカバリ（PITR）」がサポートされました。これにより、最大35日間の保持期間内で、ナノ秒単位の精度でデータベースを任意の時点に復元することが可能になります。従来のスナップショットベースのバックアップでは、バックアップ間隔で発生したデータの変更を復旧できないという課題がありましたが、今回のアップデートにより、人為的ミスやアプリケーションエラーによるデータ損失からの回復力が大幅に向上しました。ミッションクリティカルなシステムにおいて、より高い可用性とデータ保護を実現する重要な機能強化です。

また、AWS HealthOmicsがNVIDIA Blackwell GPUを搭載したG7およびG7eインスタンスに対応しました。これにより、大規模な生物学的基盤モデルの実行や、より複雑なデータ処理が可能になります。G7インスタンスはG6と比較して最大4.6倍のAI推論性能を実現しており、ヘルスケア・ライフサイエンス分野における科学的発見の加速が期待されます。

---

## 📰 今日のニュース

### クラウド

#### AWS

##### Amazon Aurora DSQL now supports point-in-time recovery

Amazon Aurora DSQLで、最大35日間の保持期間内でナノ秒単位の復元を可能にするポイントインタイムリカバリ（PITR）が利用可能になりました。この機能により、サブ秒単位の継続的なバックアップが提供され、意図しないデータ変更からの迅速な復旧が可能となります。

**技術ポイント**

| 項目 | 詳細 |
|------|------|
| 主要技術 | Amazon Aurora DSQL |
| 特徴・性能 | 最大35日間の保持、ナノ秒単位の復元、サブ秒単位のバックアップ |
| 対応環境 | Aurora DSQL利用可能な全リージョン |
| 関連サービス | AWS CLI, AWS SDKs, Aurora DSQLコンソール |

> 🔗 **参考リンク**
> https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-dsql-point-in-time-recovery/

---

##### AWS HealthOmics now supports G7 and G7e instances

AWS HealthOmicsが、NVIDIA RTX PRO 4500および6000 Blackwell Server Edition GPUを搭載したG7/G7eインスタンスをサポートしました。これにより、生物学的基盤モデルの実行性能が大幅に向上し、より大規模なデータセットの処理が可能になります。

**技術ポイント**

| 項目 | 詳細 |
|------|------|
| 主要技術 | AWS HealthOmics, NVIDIA Blackwell GPU |
| 特徴・性能 | G7はG6比で最大4.6倍の推論性能、G7eはG6e比で最大2.3倍 |
| 対応環境 | 米国東部、米国西部、欧州の一部リージョン |
| 関連サービス | ワークフロー定義（アクセラレータ指定） |

> 🔗 **参考リンク**
> https://aws.amazon.com/about-aws/whats-new/2026/12/healthomics-g7-g7e-instances/

---

##### Amazon CloudFront VPC origins now support NLBs with TLS listeners

Amazon CloudFrontのVPCオリジンが、TLSリスナーを持つネットワークロードバランサー（NLB）をサポートしました。これにより、TLS終端をNLBで行いつつ、プライベートサブネット内で安全に運用することが可能となり、セキュリティ管理が簡素化されます。

**技術ポイント**

| 項目 | 詳細 |
|------|------|
| 主要技術 | Amazon CloudFront, Network Load Balancer (NLB) |
| 特徴・性能 | TLS終端のNLBをプライベートサブネットに配置可能 |
| 対応環境 | VPCオリジン対応の全商用リージョン |
| 関連サービス | Amazon VPC |

> 🔗 **参考リンク**
> https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-cloudfront-vpc-origins-nlb-tls/

---

##### Route 53 Resolver endpoints is now available on Second Generation Outpost

第2世代AWS Outpostsラックにおいて、Route 53 Resolverエンドポイントが利用可能になりました。これにより、オンプレミス環境とOutpost間での管理されたDNS解決がローカルで実行され、親リージョンとの接続が切断された場合でもDNS解決が継続されます。

**技術ポイント**

| 項目 | 詳細 |
|------|------|
| 主要技術 | Amazon Route 53 Resolver, AWS Outposts |
| 特徴・性能 | ローカルDNS解決、IPv4対応、耐障害性向上 |
| 対応環境 | 第2世代マルチラックOutposts |
| 関連サービス | AWS Outposts |

> 🔗 **参考リンク**
> https://aws.amazon.com/about-aws/whats-new/2026/12/route-53-resolver-outpost-gen-2/

---

##### AWS Marketplace now supports Tax collection and self-service tax management for sellers in Colombia

AWS Marketplaceがコロンビアにおける付加価値税（IVA）の徴収と、セルフサービスでの税務管理をサポートしました。コロンビアの販売者は、AWS Partner Centralを通じて税務書類や請求書を一元管理できるようになります。

**機能別の概要**

| 機能 | 概要 |
|------|------|
| 税金徴収 | コロンビアのプロフェッショナルサービス購入に対するIVAの自動計算と請求書への反映。 |
| セルフサービス管理 | AWS Partner Centralでの税務設定、書類アップロード、請求書管理の一元化。 |

**技術ポイント**

| 項目 | 詳細 |
|------|------|
| 主要技術 | AWS Marketplace, AWS Partner Central |
| 特徴・性能 | コロンビアの税規制への準拠、RUT証明書の検証サポート |
| 対応環境 | コロンビアのAWS Marketplace利用者 |
| 関連サービス | AWS Billing and Cost Management |

> 🔗 **参考リンク**
> https://aws.amazon.com/about-aws/whats-new/2026/11/aws-marketplace-colombia-tax-collection/

---

## 💡 今日のアクションポイント

| アクション | 対象者 | 優先度 |
|------------|--------|--------|
| Aurora DSQLのPITR設定を確認し、バックアップ要件に合わせ保持期間を設定する | DB管理者 | 🔴 高 |
| CloudFront VPCオリジンのNLB構成を見直し、TLS終端をNLBへ移行してセキュリティを強化する | インフラエンジニア | 🟡 中 |
| HealthOmicsワークフローでG7/G7eインスタンスの利用を検討する | データサイエンティスト | 🟢 低 |

---

## 📚 元記事一覧

| タイトル | カテゴリ | ソース | URL |
|---------|----------|--------|-----|
| AWS Marketplace now supports Tax collection... | クラウド | aws_whats_new | https://aws.amazon.com/about-aws/whats-new/2026/11/aws-marketplace-colombia-tax-collection/ |
| Route 53 Resolver endpoints is now available... | クラウド | aws_whats_new | https://aws.amazon.com/about-aws/whats-new/2026/12/route-53-resolver-outpost-gen-2/ |
| Amazon Aurora DSQL now supports point-in-time recovery | クラウド | aws_whats_new | https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-dsql-point-in-time-recovery/ |
| AWS HealthOmics now supports G7 and G7e instances | クラウド | aws_whats_new | https://aws.amazon.com/about-aws/whats-new/2026/12/healthomics-g7-g7e-instances/ |
| Amazon CloudFront VPC origins now support NLBs with TLS listeners | クラウド | aws_whats_new | https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-cloudfront-vpc-origins-nlb-tls/ |

---

## 📢 Slack通知用サマリー

<!-- SLACK_SUMMARY_START -->
🚀 **今日の注目ポイント**

Amazon Aurora DSQLでナノ秒単位の復元を可能にする「ポイントインタイムリカバリ」がサポートされました。

📌 **ピックアップ**
• Aurora DSQL: 最大35日間の保持期間で任意の時点へ復元可能に
• HealthOmics: NVIDIA Blackwell GPU (G7/G7e) 対応で推論性能が最大4.6倍に
• CloudFront: VPCオリジンでTLSリスナー付きNLBが利用可能に

👉 詳細はサイトでチェック！
<!-- SLACK_SUMMARY_END -->

---

*生成日: 2026-12-14*