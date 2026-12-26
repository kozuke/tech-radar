# Tech Radar Daily Digest - 2026-12-26

今日の技術ニュースから注目のトピックをお届けします。

---

## 🔥 注目トピック

AWSは、最新の第5世代カスタムCPU「AWS Graviton5」を搭載したEC2インスタンス（C9gdおよびM9gd）の提供リージョンを拡大しました。Graviton5は、前世代のGraviton4と比較して最大25%の計算性能向上を実現しており、データベースやWebアプリケーション、機械学習ワークロードにおいて大幅な高速化を可能にします。

特に注目すべきは、これらのインスタンスが第6世代AWS Nitro Systemを基盤とし、新たに「Nitro Isolation Engine」を搭載した点です。これは形式検証を用いてワークロード間の隔離を数学的に保証するもので、クラウドセキュリティにおける新たな信頼性の基準を打ち立てるものです。高性能なローカルNVMeストレージも備えており、HPCやリアルタイム分析など、高負荷な処理を必要とする環境での活用が期待されます。

---

## 📰 今日のニュース

### クラウド

#### AWS

##### Amazon EC2 C9gd / M9gd インスタンスの提供リージョン拡大

AWS Graviton5プロセッサを搭載したC9gdおよびM9gdインスタンスが、ストックホルムリージョンで利用可能になりました。これらのインスタンスは、前世代比で最大25%の性能向上と、Nitro Isolation Engineによる高度なセキュリティを提供します。

**技術ポイント**

| 項目 | 詳細 |
|------|------|
| 主要技術 | AWS Graviton5, Nitro Isolation Engine |
| 特徴・性能 | 前世代比最大25%の性能向上、数学的隔離保証 |
| 対応環境 | AWS Europe (Stockholm) |
| 関連サービス | Amazon EC2, Nitro System |

> 🔗 **参考リンク**
> [C9gd](https://aws.amazon.com/about-aws/whats-new/2026/12/c9gd-instances-europe-stockholm/) / [M9gd](https://aws.amazon.com/about-aws/whats-new/2026/12/ec2-m9gd-instances-europe-stockholm/)

##### Amazon EC2 M8gd / C8gd / C8id インスタンスの展開拡大

Graviton4搭載のM8gd、C8gdおよびIntelベースのC8idインスタンスが、大阪、テルアビブ、パリ、アイルランド、ロンドンの各リージョンで利用可能になりました。これらのインスタンスは、I/O集約型のデータベースやリアルタイム分析において、前世代を大幅に上回るパフォーマンスを提供します。

**技術ポイント**

| 項目 | 詳細 |
|------|------|
| 主要技術 | AWS Graviton4, Intel Xeon (C8id) |
| 特徴・性能 | I/O性能最大40%向上、帯域幅の柔軟な調整機能 |
| 対応環境 | Asia Pacific (Osaka), Israel (Tel Aviv), Europe (Paris/Ireland/London) |
| 関連サービス | Amazon EBS, Elastic Fabric Adapter (EFA) |

> 🔗 **参考リンク**
> [M8gd](https://aws.amazon.com/about-aws/whats-new/2026/12/m8gd-in-additional-regions/) / [C8id](https://aws.amazon.com/about-aws/whats-new/2026/12/ec2-c8id-instances-europe-regions/) / [C8gd](https://aws.amazon.com/about-aws/whats-new/2026/12/ec2-c8gd-instances-europe-paris/)

---

### AI/LLM

#### Devin

##### Devin CLI v3000.18.2 リリース

Devin CLIの最新アップデートでは、セッション再開時の挙動が修正されました。コマンドライン引数で指定したパーミッションモードが、保存されたセッションのモードよりも優先して適用されるようになり、操作性が向上しています。

> 🔗 **参考リンク**
> https://cli.devin.ai/docs/changelog/stable#2026-12-25-merry-christmas

---

## 💡 今日のアクションポイント

| アクション | 対象者 | 優先度 |
|------------|--------|--------|
| Graviton5インスタンスの検証と移行検討 | クラウドアーキテクト | 🟡 中 |
| EC2帯域幅調整機能の活用によるコスト最適化 | インフラエンジニア | 🟢 低 |
| Devin CLIのアップデート適用 | Devinユーザー | 🟢 低 |

---

## 📚 元記事一覧

| タイトル | カテゴリ | ソース | URL |
|---------|----------|--------|-----|
| Amazon EC2 C9gd instances are now available in Europe (Stockholm) | AWS | rss:aws_whats_new | https://aws.amazon.com/about-aws/whats-new/2026/12/c9gd-instances-europe-stockholm/ |
| Amazon EC2 M8gd instances are now available in additional regions | AWS | rss:aws_whats_new | https://aws.amazon.com/about-aws/whats-new/2026/12/m8gd-in-additional-regions/ |
| Amazon EC2 M9gd instances are now available in Europe (Stockholm) | AWS | rss:aws_whats_new | https://aws.amazon.com/about-aws/whats-new/2026/12/ec2-m9gd-instances-europe-stockholm/ |
| Amazon EC2 C8id instances now available in Europe (Ireland) and Europe (London) | AWS | rss:aws_whats_new | https://aws.amazon.com/about-aws/whats-new/2026/12/ec2-c8id-instances-europe-regions/ |
| Amazon EC2 C8gd instances now available in Europe (Paris) Region | AWS | rss:aws_whats_new | https://aws.amazon.com/about-aws/whats-new/2026/12/ec2-c8gd-instances-europe-paris/ |
| 0.181.0-alpha.22 | AI | rss:openai_codex_cli_releases | https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.22 |
| 0.181.0-alpha.16 | AI | rss:openai_codex_cli_releases | https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.16 |
| Merry Christmas! | AI | scrape:devin_cli_changelog | https://cli.devin.ai/docs/changelog/stable#2026-12-25-merry-christmas |

---

## 📢 Slack通知用サマリー

<!-- SLACK_SUMMARY_START -->
🚀 **今日の注目ポイント**

AWSが最新のGraviton5搭載EC2インスタンスを欧州で提供開始。数学的隔離を保証する「Nitro Isolation Engine」を初搭載。

📌 **ピックアップ**
• AWS: Graviton5搭載のC9gd/M9gdがストックホルムで利用可能に。
• AWS: M8gd/C8gd/C8idの提供リージョンが拡大。
• Devin: CLIのセッション再開時のパーミッション設定を改善。

👉 詳細はサイトでチェック！
<!-- SLACK_SUMMARY_END -->

---

*生成日: 2026-12-26*