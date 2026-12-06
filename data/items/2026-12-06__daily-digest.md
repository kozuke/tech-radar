# Tech Radar Daily Digest - 2026-12-06

今日の技術ニュースから注目のトピックをお届けします。

---

## 🔥 注目トピック

**AWSがAIを活用した包括的なコンプライアンスサービス「AWS Assurance」を一般提供開始**
AWSは、GRC（ガバナンス・リスク・コンプライアンス）チームの監査準備を自動化する「AWS Assurance」の一般提供を開始しました。本サービスは、SOC 2やPCI DSS、NIST 800-53など15以上の規制フレームワークに対し、AWS環境内のリソースを継続的に監視・評価します。特に、Amazon Bedrock上のAIエージェントを含む600以上のリソースをネイティブにサポートしており、AIワークロードの拡大に伴うコンプライアンス維持の負荷を大幅に軽減します。また、Model Context Protocol (MCP) を通じて既存のAIアシスタントや開発ワークフローと連携可能であり、監査の効率化と透明性の向上を強力に支援します。

---

## 📰 今日のニュース

### AI/LLM

#### Z.ai / Amazon Bedrock

##### GLM 5.4 by Z.ai is now generally available on Amazon Bedrock

Z.aiの最新フラッグシップモデル「GLM 5.4」がAmazon Bedrockで利用可能になりました。Loop Transformerアーキテクチャを採用し、750Bパラメータ規模で2T〜3Tパラメータ相当の推論能力を実現しており、コーディングから3Dモデル設計まで幅広いタスクに対応します。

**技術ポイント**

| 項目 | 詳細 |
|------|------|
| 主要技術 | Loop Transformerアーキテクチャ |
| 特徴・性能 | 100万トークンのコンテキストウィンドウ、推論難易度に応じた設定 |
| 対応環境 | Amazon Bedrock (US/Global) |

> 🔗 **参考リンク**
> https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-bedrock-glm-5-4/

---

#### Devin

##### Sessions & Workspace

AIエンジニアリングツール「Devin」がアップデートされ、ワークスペースの操作性やアクセシビリティが向上しました。Azure DevOpsでのインラインレビュー対応や、大規模なフォントサイズ設定、キーボードによるCodeMaps操作などが追加され、エンタープライズ向けの管理機能も強化されています。

> 🔗 **参考リンク**
> https://docs.devin.ai/release-notes/overview#2026-12-04-sessions-workspace

---

### クラウド

#### AWS

##### AWS Ops Agent adds constellations for cross-team incident response

AWS Ops Agentに、チーム横断的なインシデント対応を可能にする「Constellations」機能が追加されました。複数のチームのAgent Spaceを連携させ、インシデント司令塔となるエージェントが各チームのリソースを自律的に調査することで、コンテキストの断絶を防ぎ迅速な根本原因特定を支援します。

##### AWS CodeDeploy agent now supports macOS

CodeDeployエージェントがmacOSをサポートし、Appleプラットフォーム向けのビルドサーバーや開発マシンへのデプロイが自動化可能になりました。これにより、Windows、Linux、macOSを単一のサービスで統合管理するパイプライン構築が実現します。

##### AWS Ops Agent adds directed mitigation plans to speed up incident response

AWS Ops Agentに「Directed Mitigation Plans（指示型緩和計画）」が導入されました。根本原因の特定だけでなく、安全な緩和アクションの実行をガイドし、承認プロセスを経て自動的に解決まで導くことで、運用負荷を下げつつ制御を維持します。

---

### Workspace

#### Google Workspace

##### Create and import scatter charts with straight and smooth lines in Google Sheets

Google Sheetsで散布図の表現力が向上し、直線や滑らかな曲線を用いたグラフ作成が可能になりました。Microsoft Excelとの互換性も強化され、インポート・エクスポート時にこれらのスタイルが保持されるようになっています。

##### Clearer, consolidated in-meeting badges for recording, transcripts, and Take notes for me in Google Meet

Google Meetの会議中に表示される「録画」「文字起こし」「メモ作成」などのバッジが「Capturing」バッジとして統合されました。これにより、会議のキャプチャ状況がひと目で把握しやすくなり、ユーザーはバッジからアクティビティトレイを開いて詳細を確認できます。

---

## 💡 今日のアクションポイント

| アクション | 対象者 | 優先度 |
|------------|--------|--------|
| AWS Assuranceのトライアル開始とコンプライアンス状況の確認 | GRC担当者 | 🔴 高 |
| CodeDeployでのmacOSデプロイ環境の検証 | インフラエンジニア | 🟡 中 |
| Google Meetの新しい「Capturing」バッジの仕様確認 | 全ユーザー | 🟢 低 |

---

## 📚 元記事一覧

| タイトル | カテゴリ | ソース | URL |
|---------|----------|--------|-----|
| GLM 5.4 by Z.ai... | AI/LLM | aws_whats_new | https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-bedrock-glm-5-4/ |
| AWS Ops Agent adds constellations... | クラウド | aws_whats_new | https://aws.amazon.com/about-aws/whats-new/2026/12/aws-ops-agent-constellations/ |
| AWS CodeDeploy agent now supports macOS | クラウド | aws_whats_new | https://aws.amazon.com/about-aws/whats-new/2026/12/aws-codedeploy-agent-now-supports-macos/ |
| AWS Ops Agent adds directed mitigation... | クラウド | aws_whats_new | https://aws.amazon.com/about-aws/whats-new/2026/12/aws-ops-agent-directed-mitigation-plans/ |
| Announcing AWS Assurance... | クラウド | aws_whats_new | https://aws.amazon.com/about-aws/whats-new/2026/12/aws-assurance-ga/ |
| Create and import scatter charts... | Workspace | google_workspace | http://workspaceupdates.googleblog.com/2026/12/create-and-import-scatter-charts-with-straight-and-smooth-lines-in-Google-Sheets.html |
| Clearer, consolidated in-meeting badges... | Workspace | google_workspace | http://workspaceupdates.googleblog.com/2026/12/clearer-consolidated-in-meeting-badges-for-recording-transcripts-and-Take-notes-for-me-in-Google-Meet.html |
| Sessions & Workspace | AI/LLM | devin | https://docs.devin.ai/release-notes/overview#2026-12-04-sessions-workspace |

---

## 📢 Slack通知用サマリー

<!-- SLACK_SUMMARY_START -->
🚀 **今日の注目ポイント**

AWSがAIを活用した監査準備・コンプライアンス監視サービス「AWS Assurance」を一般提供開始。

📌 **ピックアップ**
• Z.aiの高性能モデル「GLM 5.4」がAmazon Bedrockで利用可能に
• AWS Ops Agentがチーム横断的なインシデント対応と緩和計画実行を強化
• CodeDeployがmacOSデプロイをサポートし、マルチプラットフォーム管理が向上
• Google Meetの会議キャプチャ通知が統合され、視認性が向上

👉 詳細はサイトでチェック！
<!-- SLACK_SUMMARY_END -->

---

*生成日: 2026-12-06*