<div align="center">

# こんにちは、PerryLink です 👋

<a href="README.md">简体中文</a> · <a href="README-en.md">English</a> · <a href="README-zh-TW.md">繁體中文</a> · <b>日本語</b> · <a href="README-ko.md">한국어</a> · <a href="README-hi.md">हिन्दी</a> · <a href="README-es.md">Español</a> · <a href="README-pt.md">Português</a> · <a href="README-fr.md">Français</a> · <a href="README-de.md">Deutsch</a> · <a href="README-ru.md">Русский</a>

</div>

---

<p align="center">
<a href="https://github.com/PerryLink?tab=repositories"><img alt="GitHub stars" src="https://img.shields.io/github/stars/PerryLink?label=stars&affiliations=OWNER&color=24292f"></a>
<a href="https://github.com/PerryLink?tab=followers"><img alt="GitHub followers" src="https://img.shields.io/github/followers/PerryLink?label=followers&color=24292f"></a>
<a href="https://github.com/PerryLink/perrylink"><img alt="merged upstream" src="https://img.shields.io/badge/upstream%20merges-1077-6e7781"></a>
<a href="https://www.npmjs.com/search?q=perrylink"><img alt="npm downloads 30d" src="https://img.shields.io/badge/npm%20downloads%2030d-526.2k-6e7781"></a>
<a href="https://api.securityscorecards.dev/projects/github.com/PerryLink/dsh-auto-review"><img alt="OpenSSF Scorecard — dsh-auto-review" src="https://img.shields.io/ossf-scorecard/github.com/PerryLink/dsh-auto-review?label=openssf%20scorecard"></a>
<a href="https://github.com/PerryLink/perrylink"><img alt="npm provenance" src="https://img.shields.io/badge/npm%20provenance-209%2F262-6e7781"></a>
<a href="https://gitee.com/perrylink"><img alt="Gitee mirror" src="https://img.shields.io/badge/Gitee-mirror-c71d23?logo=gitee"></a>
<a href="https://gitcode.com/PerryLink"><img alt="GitCode mirror" src="https://img.shields.io/badge/GitCode-mirror-2f6f4f"></a>
<a href="https://dshfind.com/plugins?q=PerryLink"><img alt="dshfind downloads across the family" src="https://img.shields.io/badge/dshfind%20downloads-45.5k%2B%20across%209%20plugins-6e7781"></a>
<a href="https://cdn.jsdelivr.net/gh/PerryLink/dsh-family-catalog@main/deploy/catalog-source.json"><img alt="DSH Desktop Market source" src="https://img.shields.io/badge/DSH%20Desktop%20Market-source-0969da"></a>
<a href="https://github.com/PerryLink/nc-licenses"><img alt="NC License Family" src="https://img.shields.io/badge/NC%20licenses-No%20Claude%20copyleft-blueviolet"></a>
</p>

北京を拠点に活動する独立系オープンソース開発者の PerryLink です。DeepSeek 公式とは関係がありません。外部の上流プロジェクトの修正、[DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) プラグイン・エコシステムの維持、ローカルの typed-decision ラボ [Phocinae](https://github.com/Phocinae) の運営の三本柱で活動し、プラグイン・カーネル [Cordis](https://github.com/cordiverse/cordis) にも 19 件のマージ済み PR を貢献しています。

## ▶ はじめに

| 内容 | 場所 |
|---|---|
| **すぐにインストールして使う** — メインラインを一括インストール、またはオンラインのプラグインマーケットを見る | [dsh-kit](https://github.com/PerryLink/dsh-kit) · [オンラインカタログ](https://perrylink.github.io/) · [タスクマーケット](https://perrylink.github.io/dsh-plugins/market.html) |
| **エコシステム全体を見る** — 2026-12-19 時点で GitHub 上の PerryLink 名義 dsh-* リポジトリは 228 件（アクティブ 215 + アーカイブ 13） | [FAMILY.md](./FAMILY.md) · [エコシステム概要](https://perrylink.github.io/dsh-plugins/family.html) · [GitHub リポジトリ一覧](https://github.com/PerryLink?tab=repositories&q=dsh-) |
| **DSH プラグインを開発する** — ENTRY/FLOW/BOOST の標準、開発ガイド、ツールチェーン | [dsh-plugin-dev](https://github.com/PerryLink/dsh-plugin-dev) · [dsh-standards](https://github.com/PerryLink/dsh-standards) · [dsh-plugin-guide](https://github.com/PerryLink/dsh-plugin-guide) · [dsh-plugin-spec](https://github.com/PerryLink/dsh-plugin-spec) |
| **独立した専門ツール** — ローカルで動く型付き意思決定と公開情報源の時間的証拠 | [Phocinae](https://github.com/Phocinae) · [dsh-phocinae](https://github.com/PerryLink/dsh-phocinae) · [dsh-sherlock](https://github.com/PerryLink/dsh-sherlock) |

## 📦 DSH プラグイン・ファミリー

このファミリーは**3 つの層と、独立した意思決定モデルの系列**で構成されています。グループ別索引は **[FAMILY.md](./FAMILY.md)**、公開カタログは **[perrylink.github.io](https://perrylink.github.io/)** にあります。

| グループ | 件数 | 入口 |
|---|---:|---|
| 🧭 標準とチェック — ENTRY/FLOW 適合性、ルール文書、認定、clinic、score、preflight | 7 | [standards](https://github.com/PerryLink/dsh-standards) · [spec](https://github.com/PerryLink/dsh-plugin-spec) · [clinic](https://github.com/PerryLink/dsh-clinic) · [certification](https://github.com/PerryLink/dsh-certification) · [全 7 件](./FAMILY.md#1-three-level-standards-and-checks) |
| 📘 ガイド — ENTRY/FLOW/BOOST ガイドと実践入門 | 2 | [guide](https://github.com/PerryLink/dsh-plugin-guide) · [primer](https://github.com/PerryLink/dsh-primer) · [全 2 件](./FAMILY.md#2-three-level-guides) |
| 🛠️ 開発者ツールチェーン — start / ready / tools / dev / scaffold / codemod / test-drive | 8 | [dev](https://github.com/PerryLink/dsh-plugin-dev) · [start](https://github.com/PerryLink/dsh-plugin-start) · [scaffold](https://github.com/PerryLink/dsh-scaffold) · [test-drive](https://github.com/PerryLink/dsh-test-drive) · [全 8 件](./FAMILY.md#3-developer-toolchain) |
| 🧩 ランタイムプラグイン — セキュリティ、ワークフロー、UX、リサーチ、可観測性、メッセージング、開発者体験 | 33 | [auto-review](https://github.com/PerryLink/dsh-auto-review) · [industry-research](https://github.com/PerryLink/dsh-industry-research) · [research-report](https://github.com/PerryLink/dsh-research-report) · [memento](https://github.com/PerryLink/dsh-memento) · [全 33 件](./FAMILY.md#4-runtime-plugins) |
| 🔎 専門ワークベンチ — ページ全体の翻訳、パラメータ修復、公開情報源のタイムライン／矛盾ワークベンチ | 3 | [dsh-translate](https://github.com/PerryLink/dsh-translate) · [dsh-param-repair](https://github.com/PerryLink/dsh-param-repair) · [dsh-sherlock](https://github.com/PerryLink/dsh-sherlock) · [FAMILY §4](./FAMILY.md#4-runtime-plugins) |
| ✅ コンプライアンスチェッカー — 53 項目のチェッカースイートと新しいチェッカー／監査ツール | 62 | [check-pack](https://github.com/PerryLink/dsh-check-pack) · [contract-stance](https://github.com/PerryLink/dsh-contract-stance) · [invoice-ledger](https://github.com/PerryLink/dsh-invoice-ledger) · [excel-reconcile](https://github.com/PerryLink/dsh-excel-reconcile) · [全 62 件](./FAMILY.md#5-compliance-checkers) |
| 🏢 ドメイン業務 — 財務、法務、貿易、人事、建設、ESG、品質、文書 | 29 | [finops-suite](https://github.com/PerryLink/dsh-finops-suite) · [contract-suite](https://github.com/PerryLink/dsh-contract-suite) · [einvoice](https://github.com/PerryLink/dsh-einvoice) · [legal-intake](https://github.com/PerryLink/dsh-legal-intake) · [全 29 件](./FAMILY.md#6-domain-operations) |
| 🦭 Phocinae — 型付き意思決定：サーバー、guard、MCP、CLI、rulepack、DSH プラグイン | 12 | [org](https://github.com/Phocinae) · [dsh-phocinae](https://github.com/PerryLink/dsh-phocinae) · [evidence](https://github.com/Phocinae/dsh-evidence) · [batch-triage](https://github.com/Phocinae/dsh-batch-triage) · [全 12 件](./FAMILY.md#7-phocinae) |
| 📦 カタログとインストール — dsh-kit、catalog、portal、ファミリーサイト | 5 | [kit](https://github.com/PerryLink/dsh-kit) · [portal](https://github.com/PerryLink/dsh-plugin-portal) · [catalog](https://github.com/PerryLink/dsh-family-catalog) · [全 5 件](./FAMILY.md#8-catalogs-and-install-surfaces) |

> 注：2026-12-19 時点で、GitHub 上の PerryLink 名義の非 fork dsh-* リポジトリは **228 件**（アクティブ 215 / アーカイブ 13）あります。[FAMILY.md](./FAMILY.md) は 2026-12-14 時点の索引スナップショット（全件ではありません）。[family.json](https://github.com/PerryLink/dsh-plugins/blob/main/family.json) の名簿は **137 件**（アクティブ 126 / 凍結 8 / 退役 3）で、内訳はメインライン 43、コンプライアンスチェッカー 62、ドメイン業務 29、インフラ 3 です。上の表は FAMILY.md の用途別グループで、リポジトリは複数のグループにまたがるため、グループ件数は合計できません。Phocinae の 12 リポジトリは名簿外です。グループ詳細は [FAMILY.md](./FAMILY.md)、インストール範囲は [ROSTER.md](https://github.com/PerryLink/dsh-plugins/blob/main/ROSTER.md) を参照してください。

## 🔧 上流への貢献

以下の 66 件の外部リポジトリは、いずれも GitHub の Contributors 一覧に私が表示されるものです（PR がマージされたかどうかでは判定しません。★ は 2026-12-14 時点のスナップショット）：メイン表は 10,000★ 超の 27 件、折りたたみは 10,000★ 以下の 39 件です。

| リポジトリ | ★ | 帰属先・概要 |
|---|---:|---|
| [axios](https://github.com/axios/axios) | 109,388 | Axios 組織 · ブラウザーと Node.js 向けの Promise ベース HTTP クライアント |
| [deer-flow](https://github.com/bytedance/deer-flow) | 86,434 | ByteDance 公式 |
| [ruflo](https://github.com/ruvnet/ruflo) | 84,294 | ruvnet（rUv / Reuven Cohen）個人メンテナー |
| [caddy](https://github.com/caddyserver/caddy) | 80,183 | caddyserver 組織 · 独立系オープンソース Web サーバー |
| [milvus](https://github.com/milvus-io/milvus) | 46,873 | LF AI & Data Foundation · milvus-io のベクトルデータベース |
| [reactive-resume](https://github.com/reactive-resume/reactive-resume) | 46,602 | reactive-resume 組織 · 独立系オープンソースプロジェクト |
| [black](https://github.com/psf/black) | 42,294 | Python Software Foundation 公式 · Black コードフォーマッター |
| [zoxide](https://github.com/ajeetdsouza/zoxide) | 41,111 | ajeetdsouza（Ajeet D'Souza）個人メンテナー · よりスマートな cd コマンド |
| [fiber](https://github.com/gofiber/fiber) | 40,489 | gofiber プロジェクト公式 · Go Web フレームワーク |
| [laya](https://github.com/NandhaKishorM/laya) | 36,348 | NandhaKishorM 個人メンテナー |
| [learn-harness-engineering](https://github.com/walkinglabs/learn-harness-engineering) | 27,177 | walkinglabs コミュニティ組織 · ハーネスエンジニアリングのチュートリアルサイト |
| [awesome-dsh-plugin](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin) | 26,649 | awesome-dsh-plugin 組織 · コミュニティカタログ |
| [cli](https://github.com/urfave/cli) | 24,335 | urfave 組織 · コミュニティが維持する Go CLI フレームワーク |
| [go-redis](https://github.com/redis/go-redis) | 22,299 | Redis 公式 · Redis の Go クライアント |
| [SkillOpt](https://github.com/microsoft/SkillOpt) | 19,918 | Microsoft 公式 |
| [MMKV](https://github.com/Tencent/MMKV) | 18,788 | Tencent 公式 · WeChat を支えるキーバリューストア |
| [ioredis](https://github.com/redis/ioredis) | 15,375 | Redis 公式 · Node.js 向け Redis クライアント |
| [dsh-market](https://github.com/dsh-market/dsh-market) | 14,698 | dsh-market 組織 · コミュニティのプラグインマーケット |
| [pgx](https://github.com/jackc/pgx) | 14,636 | jackc（Jack Christensen）個人メンテナー · Go 向け PostgreSQL ドライバーとツールキット |
| [nakama](https://github.com/heroiclabs/nakama) | 13,877 | Heroic Labs 公式 · オープンソースのゲームバックエンド |
| [txtai](https://github.com/neuml/txtai) | 13,841 | NeuML の独立系オープンソースプロジェクト |
| [FlashMLA](https://github.com/deepseek-ai/FlashMLA) | 13,362 | DeepSeek 公式 |
| [webpack-bundle-analyzer](https://github.com/webpack/webpack-bundle-analyzer) | 12,655 | webpack 組織 · バンドル分析プラグインと CLI |
| [BrowserSkill](https://github.com/Tencent/BrowserSkill) | 11,079 | Tencent 公式 |
| [dsh-web](https://github.com/zhu1090093659/dsh-web) | 10,804 | zhu1090093659 個人メンテナー |
| [Cordis](https://github.com/cordiverse/cordis) | 10,242 | cordiverse 組織 · DSH のプラグインカーネル |
| [mcp](https://github.com/awslabs/mcp) | 10,026 | Amazon Web Services（AWS）公式 |

<details>
<summary><b>10,000★ 以下の外部リポジトリ 39 件を表示</b></summary>

| リポジトリ | ★ | 帰属先・概要 |
|---|---:|---|
| [jc](https://github.com/kellyjonbrazil/jc) | 8,722 | kellyjonbrazil（Kelly Brazil）個人メンテナー |
| [models.dev](https://github.com/anomalyco/models.dev) | 7,923 | anomalyco 組織 · モデルカタログサイト |
| [openpencil](https://github.com/ZSeven-W/openpencil) | 7,609 | ZSeven-W 組織 · 独立系オープンソースのベクターデザインツール |
| [kraken](https://github.com/uber/kraken) | 6,789 | Uber 公式 · Kraken P2P Docker レジストリ |
| [ouroboros](https://github.com/Q00/ouroboros) | 6,440 | Q00（@zep-us）個人メンテナー |
| [koishi](https://github.com/koishijs/koishi) | 6,376 | koishijs 組織 · クロスプラットフォームのチャットボットフレームワーク |
| [mcp-atlassian](https://github.com/sooperset/mcp-atlassian) | 6,206 | sooperset 個人メンテナー · Jira と Confluence 向けの MCP サーバー |
| [teamai-cli](https://github.com/Tencent/teamai-cli) | 6,063 | Tencent 公式 |
| [client_golang](https://github.com/prometheus/client_golang) | 6,052 | Prometheus 公式 · Go 向けインストルメンテーションクライアント |
| [skillhub](https://github.com/iflytek/skillhub) | 5,566 | iFLYTEK 公式 · エージェントスキル向けのセルフホスト型レジストリ |
| [DSH-better-sidebar](https://github.com/omdsh-dev/DSH-better-sidebar) | 5,484 | omdsh-dev コミュニティ組織 · DSH サイドバープラグイン |
| [go-sdk](https://github.com/modelcontextprotocol/go-sdk) | 5,472 | modelcontextprotocol 組織 · MCP の Go SDK |
| [aibrix](https://github.com/vllm-project/aibrix) | 5,250 | vLLM プロジェクト公式 |
| [embedding-atlas](https://github.com/apple/embedding-atlas) | 5,077 | Apple 公式 |
| [agent-client-protocol](https://github.com/agentclientprotocol/agent-client-protocol) | 4,882 | agentclientprotocol 組織 · Zed Industries と JetBrains が共同運営 |
| [docker-agent](https://github.com/docker/docker-agent) | 4,745 | Docker, Inc. 公式 |
| [client_python](https://github.com/prometheus/client_python) | 4,388 | Prometheus 公式 · Python 向けインストルメンテーションクライアント |
| [Agents-Anywhere](https://github.com/anywhere-labs/Agents-Anywhere) | 4,100 | anywhere-labs コミュニティ組織 |
| [evalscope](https://github.com/modelscope/evalscope) | 3,816 | modelscope 組織 · ModelScope モデルハブプロジェクト |
| [deepseek-harness-desktop](https://github.com/dsh-tauri/deepseek-harness-desktop) | 3,796 | dsh-tauri コミュニティ組織 |
| [content](https://github.com/nuxt/content) | 3,683 | Nuxt 公式 |
| [OpenChatCut](https://github.com/0xsline/OpenChatCut) | 3,615 | 0xsline 個人メンテナー · ローカルファーストの会話型 AI 動画エディター |
| [fastmcp](https://github.com/punkpeye/fastmcp) | 3,293 | punkpeye（Frank Fiegel）個人メンテナー |
| [minio-go](https://github.com/minio/minio-go) | 3,024 | MinIO 公式 · MinIO と S3 互換ストレージ向けの Go クライアント |
| [claude-agent-acp](https://github.com/agentclientprotocol/claude-agent-acp) | 2,859 | agentclientprotocol 組織 · Zed と JetBrains が運営 |
| [open5gs](https://github.com/open5gs/open5gs) | 2,841 | open5gs コミュニティ · 5G コアプロジェクト |
| [neural-compressor](https://github.com/intel/neural-compressor) | 2,737 | Intel 公式 · ニューラルネットワーク圧縮ツールキット |
| [NeMo-Agent-Toolkit](https://github.com/NVIDIA/NeMo-Agent-Toolkit) | 2,725 | NVIDIA 公式 |
| [awesome-jev](https://github.com/yibie/awesome-jev) | 2,689 | yibie 個人メンテナー · Jev のコミュニティカタログ |
| [deepfolio](https://github.com/AnotiaWang/deepfolio) | 2,233 | AnotiaWang 個人メンテナー |
| [nginx-upsync-module](https://github.com/weibocom/nginx-upsync-module) | 1,842 | weibocom · Weibo のオープンソース組織 |
| [mcp-remote](https://github.com/punkpeye/mcp-remote) | 1,703 | punkpeye（Frank Fiegel）個人メンテナー |
| [dsh-plugin-radar](https://github.com/AdamPlatin123/dsh-plugin-radar) | 1,507 | AdamPlatin123 個人メンテナー · 自動生成カタログ |
| [awesome-deepseek-harness](https://github.com/0xsline/awesome-deepseek-harness) | 1,443 | 0xsline 個人メンテナー · コミュニティカタログ |
| [dsh-vision-router](https://github.com/ysr666/dsh-vision-router) | 1,317 | ysr666 個人メンテナー |
| [dsh-browser](https://github.com/omdsh-dev/dsh-browser) | 1,229 | omdsh-dev コミュニティ組織 · DSH ブラウザーサイドバー拡張 |
| [dsh-genui](https://github.com/omdsh-dev/dsh-genui) | 1,148 | omdsh-dev コミュニティ組織 · DSH 生成 UI プラグイン |
| [Seedance-2.6-API](https://github.com/Anil-matcha/Seedance-2.6-API) | 1,077 | Anil Chandra Naidu Matcha 個人メンテナー · Seedance 2.6 API ガイド |
| [dsh-handbook](https://github.com/Electricitysheep/dsh-handbook) | 1,057 | Electricitysheep 個人メンテナー · DSH ハンドブック |

</details>

## 🌍 配布チャネルとミラー

- **GitHub / Gitee / GitCode** — ソース、CI、リリースは GitHub にあります。[Gitee](https://gitee.com/perrylink) はアクティブなファミリーをミラー（デフォルトブランチとタグ、最終成功同期 2026-12-14）しており、中国本土の読者はプロキシなしで閲覧・clone できます。[GitCode](https://gitcode.com/PerryLink) はもうひとつのミラーです。
- **[npm](https://www.npmjs.com/search?q=perrylink) と SLSA provenance** — `perrylink` アカウントは **262 のパッケージ名と 3,780 のバージョン**を持ち、そのうち **209** 件が少なくとも 1 バージョンで SLSA provenance 証明を持ちます。npm の直近 30 日間（2026-11-18〜2026-12-17）のダウンロードは **526,229 回**です。
- **DSH Desktop Market** — Market → Sources に `https://cdn.jsdelivr.net/gh/PerryLink/dsh-family-catalog@main/deploy/artifacts/v1/plugins.json` を追加すると、アプリ内でファミリーを閲覧できます（**174 パッケージ：ファミリー 173 件 + サードパーティ 1 件、カタログ生成 2026-12-18**）。
- **[MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=perrylink) と GitHub Actions** — 4 つの MCP サーバーはすべて GitHub OIDC を使ったリリースワークフローから公開されています：`dsh-cert-mcp`（凍結、参照用のみ）、`dsh-customs-mcp`、`jevcore-mcp`、`laya-mcp`。[dsh-github](https://github.com/PerryLink/dsh-github) と [dsh-test-drive](https://github.com/PerryLink/dsh-test-drive) は composite action も提供しています（`uses: PerryLink/dsh-test-drive@vX`）。
- **サードパーティのディレクトリ** — 十数件の DSH リストやインデックスが [`dsh-plugin` topic](https://github.com/topics/dsh-plugin) を取り込んでいます。[dshfind](https://dshfind.com/plugins?q=PerryLink) は家族プラグインを収録してダウンロードバッジを掲載し、旗艦の `dsh-auto-review` は [OpenSSF Scorecard](https://api.securityscorecards.dev/projects/github.com/PerryLink/dsh-auto-review) を持っています。
