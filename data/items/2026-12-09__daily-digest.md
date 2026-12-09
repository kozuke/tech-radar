# Tech Radar Daily Digest - 2026-12-09

今日の技術ニュースから注目のトピックをお届けします。

---

## 🔥 注目トピック

Googleは、オンデバイスAIのさらなる進化として、医療AIモデル「MedGemma 2」の提供開始と、Google AI Edgeにおける「構造化決定（Structured Decisions）」機能の拡充を発表しました。MedGemma 2は、リソースが限られた環境やオフライン環境でも高度な医療AIワークフローを実行可能にするもので、量子化技術により一般的なスマートフォンやラップトップでの動作を実現しています。

また、同時に発表された「構造化決定」機能は、AIが自由形式のテキストではなく、Boolean（真偽値）や選択肢、スコアといった構造化された出力をミリ秒単位で生成する仕組みです。これにより、リアルタイム性が求められるゲーム制御や、厳格なルールに基づく画像チェックなどを、クラウドコストゼロかつオフラインで実行可能になります。これらの技術は、AIを単なるチャットボットから、エッジデバイスで自律的に判断を下す実用的なツールへと進化させる重要な一歩と言えます。

---

## 📰 今日のニュース

### AI/LLM

#### Claude Code
##### v2.1.340
Claude Codeの最新版では、組織管理者が努力レベルを固定できる「lockedEffortLevel」設定や、Vertex AIを利用する組織向けのGoogleサインイン機能が追加されました。また、Intel (x64) Linuxコンテナでのクラッシュ修正や、Git操作時のハングアップ改善など、開発体験を向上させる多数のバグ修正が行われています。

**技術ポイント**

| 項目 | 詳細 |
|------|------|
| 主要技術 | Claude Code (CLIツール) |
| 特徴・性能 | 組織管理機能の強化、安定性の向上 |
| 対応環境 | macOS, Linux (コンテナ環境含む) |

> 🔗 **参考リンク**
> https://github.com/anthropics/claude-code/releases/tag/v2.1.340

---

#### OpenAI Codex CLI
##### 0.175.0
Codex CLIのメジャーアップデートにより、`codex exec --cloud`コマンドによるクラウドタスクの実行や、ストリーミング結果のJSON出力が可能になりました。また、TUI（ターミナルUI）のレスポンス改善や、Unicodeキーボードショートカットの設定機能など、操作性が大幅に向上しています。

**技術ポイント**

| 項目 | 詳細 |
|------|------|
| 主要技術 | Rust, CLIツール |
| 特徴・性能 | クラウド実行の統合、TUIの最適化 |
| 関連サービス | OpenAI API |

> 🔗 **参考リンク**
> https://github.com/openai/codex/releases/tag/rust-v0.175.0

---

### クラウド

#### AWS
##### Amazon RDS for Oracle October 2026 Release Update
Amazon RDS for Oracleが2026年10月のリリースアップデート（RU）および補足パッチバンドル（SPB）に対応しました。14件のセキュリティパッチが含まれており、カナダの一部地域におけるタイムゾーン変更（DST version 47）にも対応しています。

##### Account Resolution Centerの提供開始
AWS Support内に、アカウントの検証や復旧をガイド付きで実行できる「Account Resolution Center」が新設されました。これまで複数の窓口に分かれていた手続きが統合され、進捗状況の可視化とセルフサービスでの解決が可能になります。

##### Amazon S3 Tablesのクォータ拡大
S3 Tablesの1バケットあたりのテーブル上限が10,000から100,000に拡大されました。これにより、リージョンあたり最大1,000万テーブルまで管理可能となり、テナントごとにテーブルを分けるような大規模データレイクの運用が容易になります。

##### Amazon Aurora DSQLのメジャーバージョンアップ（プレビュー）
Aurora DSQLでPostgreSQL 18をベースとした「MVR 2026.1」のプレビューが開始されました。特筆すべきは「常時オンライン」でのメジャーバージョンアップ機能で、アップグレード中もクラスターがオンライン状態を維持し、読み書きを継続できる仕組みが導入されました。

---

### Workspace

#### Google Meet
##### 1080p HDビデオ対応の拡大
Logitech製のAndroidベースの会議室ハードウェアにおいて、1080pのフルHDビデオ送信がサポートされました。Spotlightモードや画面共有時など、高解像度が必要な場面で自動的に高品質な映像が送信されます。

##### “Take notes for me”の多言語対応
会議の自動議事録作成機能「Take notes for me」が、従来の8言語から25言語に拡大されました。アラビア語、中国語、チェコ語、オランダ語、タイ語、ベトナム語などが新たに追加され、グローバル組織での活用が促進されます。

---

## 💡 今日のアクションポイント

| アクション | 対象者 | 優先度 |
|------------|--------|--------|
| RDS for Oracleのパッチ適用計画の策定 | データベース管理者 | 🔴 高 |
| Claude Codeの最新版へのアップデート | 開発者 | 🟡 中 |
| Meetの多言語議事録機能の社内周知 | Workspace管理者 | 🟢 低 |

---

## 📚 元記事一覧

| タイトル | カテゴリ | ソース | URL |
|---------|----------|--------|-----|
| Amazon RDS for Oracle... | クラウド | AWS | [リンク](https://aws.amazon.com/about-aws/whats-new/2026/12/rds-oracle-oct-2026-ru-spb/) |
| Account Resolution Center... | クラウド | AWS | [リンク](https://aws.amazon.com/about-aws/whats-new/2026/12/account-resolution-center/) |
| Amazon S3 Tables... | クラウド | AWS | [リンク](https://aws.amazon.com/about-aws/whats-new/2026/12/s3-tables-100k-per-bucket/) |
| Amazon Aurora DSQL... | クラウド | AWS | [リンク](https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-dsql-major-version-upgrades-preview/) |
| v2.1.340 | AI/LLM | Claude Code | [リンク](https://github.com/anthropics/claude-code/releases/tag/v2.1.340) |
| 0.175.0 | AI/LLM | OpenAI Codex | [リンク](https://github.com/openai/codex/releases/tag/rust-v0.175.0) |
| Bringing Health AI... | AI/LLM | Google | [リンク](https://developers.googleblog.com/bringing-health-ai-to-the-edge-with-medgemma-2/) |

---

## 📢 Slack通知用サマリー

<!-- SLACK_SUMMARY_START -->
🚀 **今日の注目ポイント**
Googleが医療用AI「MedGemma 2」とエッジデバイス向け「構造化決定」機能を発表し、オフラインAIの活用範囲が大幅に拡大しました。

📌 **ピックアップ**
• AWS: RDS for Oracleのパッチ適用とAurora DSQLのオンラインアップグレード機能が登場
• Claude Code: 組織管理機能とバグ修正を含むv2.1.340をリリース
• Google Meet: 議事録機能が25言語に対応し、グローバル会議の利便性が向上

👉 詳細はサイトでチェック！
<!-- SLACK_SUMMARY_END -->

---

*生成日: 2026-12-09*