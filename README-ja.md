<div align="center">

# こんにちは、PerryLink です 👋

**北京を拠点とする独立系オープンソース開発者**

<a href="README.md">简体中文</a> · <a href="README-en.md">English</a> · <a href="README-zh-TW.md">繁體中文</a> · <b>日本語</b> · <a href="README-ko.md">한국어</a> · <a href="README-hi.md">हिन्दी</a> · <a href="README-es.md">Español</a> · <a href="README-pt.md">Português</a> · <a href="README-fr.md">Français</a> · <a href="README-de.md">Deutsch</a> · <a href="README-ru.md">Русский</a>

</div>

---

<p align="center">
<a href="https://github.com/PerryLink?tab=repositories"><img alt="GitHub stars" src="https://img.shields.io/github/stars/PerryLink?label=stars&affiliations=OWNER&color=24292f"></a>
<a href="https://github.com/PerryLink/perrylink"><img alt="merged upstream" src="https://img.shields.io/badge/upstream%20merges-1030-6e7781"></a>
<img alt="npm downloads 30d" src="https://img.shields.io/badge/npm%20downloads%2030d-496.1k-6e7781">
<a href="https://api.securityscorecards.dev/projects/github.com/PerryLink/dsh-auto-review"><img alt="OpenSSF Scorecard — dsh-auto-review" src="https://img.shields.io/ossf-scorecard/github.com/PerryLink/dsh-auto-review?label=openssf%20scorecard"></a>
<a href="https://github.com/PerryLink/perrylink"><img alt="npm provenance" src="https://img.shields.io/badge/npm%20provenance-195%2F242-6e7781"></a>
<a href="https://perrylink.github.io/"><img alt="plugin index" src="https://img.shields.io/badge/plugin%20index-185%20pages-0b5fff"></a>
<a href="https://github.com/PerryLink/dsh-auto-review/blob/main/LICENSE"><img alt="license" src="https://img.shields.io/badge/license-Apache--2.0-blue"></a>
</p>

北京を拠点に活動する独立系オープンソース開発者の PerryLink です。DeepSeek 公式とは関係がありません。外部の上流プロジェクトの修正、[DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) プラグイン・エコシステムの維持、ローカルの typed-decision ラボ [Phocinae](https://github.com/Phocinae) の運営の三本柱で活動し、プラグイン・カーネル [Cordis](https://github.com/cordiverse/cordis) にも 18 件のマージ済み PR を貢献しています。

**中国語読者向け・資料だけを確認したい方へ** [手元の資料に合うチェッカーを選ぶ（中国語）→](https://perrylink.github.io/zh/checkers/choose/) · 新しいチェッカーとワークベンチツールは[コンプライアンス班](./FAMILY.md#5-compliance-checkers)にあります。

## ▶ はじめに

| 内容 | 場所 |
|---|---|
| **ファミリー索引** — 2026-12-14 時点で 173 件がアクティブ、13 件がアーカイブ（網羅的ではありません。FAMILY.md を参照） | [FAMILY.md](./FAMILY.md) · [サイトページ](https://perrylink.github.io/dsh-plugins/family.html) |
| **時間的証拠** — 公開情報源、5 つの時計、TEG、矛盾、ローカルで検証できるレポート | [dsh-sherlock](https://github.com/PerryLink/dsh-sherlock) · [0.5.9 リリース](https://github.com/PerryLink/dsh-sherlock/releases/tag/v0.5.9) · [時間モデル](https://github.com/PerryLink/dsh-sherlock/blob/main/docs/TIME-EVIDENCE-MODEL.md) |
| **標準とガイド** — ENTRY/FLOW/BOOST、チェッカー、ルール文書 | [dsh-standards](https://github.com/PerryLink/dsh-standards) · [dsh-plugin-guide](https://github.com/PerryLink/dsh-plugin-guide) · [dsh-plugin-spec](https://github.com/PerryLink/dsh-plugin-spec) |
| **開発者ツール** — start / ready / tools / dev、ひとつの入口 | [dsh-plugin-dev](https://github.com/PerryLink/dsh-plugin-dev) · [dsh-plugin-start](https://github.com/PerryLink/dsh-plugin-start) · [dsh-plugin-ready](https://github.com/PerryLink/dsh-plugin-ready) · [dsh-plugin-tools](https://github.com/PerryLink/dsh-plugin-tools) |
| **タスク優先マーケット** — 11 のタスクファミリー、5 つのシナリオパック、2 つのスイート | [market](https://perrylink.github.io/dsh-plugins/market.html) · [market/index.json](https://perrylink.github.io/dsh-plugins/market/index.json) · [packs](https://perrylink.github.io/dsh-plugins/packs/finance.html) |
| **Phocinae** — ローカルで動く型付き意思決定、テキスト生成なし | [Phocinae](https://github.com/Phocinae) · [dsh-phocinae](https://github.com/PerryLink/dsh-phocinae) |
| **メインラインのインストール** — デフォルト 41 件 + オプトイン spec 54 件 | [dsh-kit](https://github.com/PerryLink/dsh-kit) · [plugins.txt](https://github.com/PerryLink/dsh-kit/blob/main/plugins.txt) |

## 🔧 上流への貢献

以下のリポジトリはすべて `PerryLink/*` 以外のもので、各行はマージ済みの作業です（オープンな提案は含みません）。★ は 2026-12-14 時点の測定値で、順位ではありません。第 3 列にプロジェクトの帰属先を示すのは、アカウント名だけでは企業・標準化団体・個人の区別がつかないためです。メイン表には 10,000★ 超の 30 件、折りたたみには 1,000★〜10,000★ の 40 件を掲載しています。

| リポジトリ | ★ | プロジェクト帰属先 |
|---|---|---|
| [ohmyzsh](https://github.com/ohmyzsh/ohmyzsh) | 191,194 | **the ohmyzsh project** — the community `ohmyzsh` org; the Zsh configuration framework |
| [dify](https://github.com/langgenius/dify) | 163,044 | **LangGenius** — the official `langgenius` org; the open-source LLM application platform (dify.ai) |
| [axios](https://github.com/axios/axios) | 109,388 | **Axios** — the `axios` org; the promise-based HTTP client for the browser and Node.js |
| [awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers) | 99,167 | Punkpeye (Frank Fiegel) — individual maintainer; a community collection of MCP servers |
| [deer-flow](https://github.com/bytedance/deer-flow) | 86,434 | **ByteDance** — the official `bytedance` org |
| [ruflo](https://github.com/ruvnet/ruflo) | 84,294 | ruvnet (rUv / Reuven Cohen) — individual maintainer |
| [caddy](https://github.com/caddyserver/caddy) | 80,183 | the `caddyserver` org — independent open-source web server (caddyserver.com) |
| [milvus](https://github.com/milvus-io/milvus) | 46,873 | **LF AI & Data Foundation** — the `milvus-io` org; the vector database project donated by Zilliz |
| [reactive-resume](https://github.com/reactive-resume/reactive-resume) | 46,602 | `reactive-resume` org — independent open-source project (rxresu.me) |
| [black](https://github.com/psf/black) | 42,294 | **Python Software Foundation** — the official `psf` org; the Black formatter |
| [zoxide](https://github.com/ajeetdsouza/zoxide) | 41,111 | ajeetdsouza (Ajeet D'Souza) — individual maintainer; the smarter `cd` command |
| [fiber](https://github.com/gofiber/fiber) | 40,489 | **the gofiber project** — the official `gofiber` org (gofiber.io), the Express-inspired Go web framework |
| [laya](https://github.com/NandhaKishorM/laya) | 36,348 | NandhaKishorM — individual maintainer |
| [learn-harness-engineering](https://github.com/walkinglabs/learn-harness-engineering) | 27,177 | `walkinglabs` community org — the harness-engineering tutorial site |
| [awesome-dsh-plugin](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin) | 26,649 | `awesome-dsh-plugin` org — community catalog, no company behind it |
| [cli](https://github.com/urfave/cli) | 24,335 | the `urfave` org — community-maintained Go CLI framework |
| [go-redis](https://github.com/redis/go-redis) | 22,299 | **Redis** — the `redis` org; the Go client for Redis |
| [SkillOpt](https://github.com/microsoft/SkillOpt) | 19,918 | **Microsoft** — the official `microsoft` org |
| [MMKV](https://github.com/Tencent/MMKV) | 18,788 | **Tencent** — the official `Tencent` org; the key-value store behind WeChat |
| [ioredis](https://github.com/redis/ioredis) | 15,375 | **Redis** — the official `redis` org; the Node.js Redis client |
| [dsh-market](https://github.com/dsh-market/dsh-market) | 14,698 | `dsh-market` org — the community plugin market behind dshmarket.com |
| [pgx](https://github.com/jackc/pgx) | 14,636 | jackc (Jack Christensen) — individual maintainer; the PostgreSQL driver and toolkit for Go |
| [nakama](https://github.com/heroiclabs/nakama) | 13,877 | **Heroic Labs** — the official `heroiclabs` org; the open-source game backend |
| [txtai](https://github.com/neuml/txtai) | 13,841 | **NeuML** — the `txtai` project of NeuML, an independent open-source project |
| [FlashMLA](https://github.com/deepseek-ai/FlashMLA) | 13,362 | **DeepSeek** — the official `deepseek-ai` org |
| [webpack-bundle-analyzer](https://github.com/webpack/webpack-bundle-analyzer) | 12,655 | the `webpack` org — the bundle analysis plugin and CLI |
| [BrowserSkill](https://github.com/Tencent/BrowserSkill) | 11,079 | **Tencent** — the official `Tencent` org |
| [dsh-web](https://github.com/zhu1090093659/dsh-web) | 10,804 | zhu1090093659 — individual maintainer |
| [Cordis](https://github.com/cordiverse/cordis) | 10,242 | **cordiverse** org — the kernel DeepSeek Harness vendors as `@deepseek-ai/cordis` |
| [mcp](https://github.com/awslabs/mcp) | 10,026 | **Amazon Web Services (AWS)** — the official `awslabs` org |

<details>
<summary><b>1,000★〜10,000★ のさらに 40 件 — 各 1 行</b></summary>

| リポジトリ | ★ | プロジェクト帰属先 |
|---|---|---|
| [jc](https://github.com/kellyjonbrazil/jc) | 8,722 | kellyjonbrazil (Kelly Brazil) — individual maintainer |
| [models.dev](https://github.com/anomalyco/models.dev) | 7,923 | `anomalyco` org — the model-catalogue site behind models.dev |
| [openpencil](https://github.com/ZSeven-W/openpencil) | 7,609 | `ZSeven-W` org — an independent open-source vector-design tool |
| [kraken](https://github.com/uber/kraken) | 6,789 | **Uber** — the official `uber` org; the Kraken P2P Docker registry |
| [ouroboros](https://github.com/Q00/ouroboros) | 6,440 | Q00 (`@zep-us`) — individual maintainer |
| [koishi](https://github.com/koishijs/koishi) | 6,376 | `koishijs` org — the cross-platform chatbot framework |
| [mcp-atlassian](https://github.com/sooperset/mcp-atlassian) | 6,206 | sooperset — individual maintainer; an MCP server for Jira and Confluence |
| [teamai-cli](https://github.com/Tencent/teamai-cli) | 6,063 | **Tencent** — the official `Tencent` org |
| [client_golang](https://github.com/prometheus/client_golang) | 6,052 | **Prometheus** — the official `prometheus` org (CNCF project); the Go instrumentation client |
| [skillhub](https://github.com/iflytek/skillhub) | 5,566 | **iFLYTEK** — the official `iflytek` org; self-hosted registry for agent skills |
| [DSH-better-sidebar](https://github.com/omdsh-dev/DSH-better-sidebar) | 5,484 | `omdsh-dev` community org — the DeepSeek Harness sidebar plugin |
| [go-sdk](https://github.com/modelcontextprotocol/go-sdk) | 5,472 | the `modelcontextprotocol` org — the Go SDK for MCP |
| [aibrix](https://github.com/vllm-project/aibrix) | 5,250 | **the vLLM project** — the official `vllm-project` org |
| [embedding-atlas](https://github.com/apple/embedding-atlas) | 5,077 | **Apple** — the official `apple` org |
| [agent-client-protocol](https://github.com/agentclientprotocol/agent-client-protocol) | 4,882 | `agentclientprotocol` org — governed jointly by **Zed Industries** and **JetBrains** |
| [docker-agent](https://github.com/docker/docker-agent) | 4,745 | **Docker, Inc.** — the official `docker` org |
| [client_python](https://github.com/prometheus/client_python) | 4,388 | **Prometheus** — the official `prometheus` org (CNCF project); the Python instrumentation client |
| [Agents-Anywhere](https://github.com/anywhere-labs/Agents-Anywhere) | 4,100 | `anywhere-labs` community org — 3 public repos, created 2026-05; not a company |
| [evalscope](https://github.com/modelscope/evalscope) | 3,816 | `modelscope` org — the ModelScope model-hub project |
| [deepseek-harness-desktop](https://github.com/dsh-tauri/deepseek-harness-desktop) | 3,796 | `dsh-tauri` community org — self-described non-official and non-commercial |
| [content](https://github.com/nuxt/content) | 3,683 | **Nuxt** — the official `nuxt` org |
| [OpenChatCut](https://github.com/0xsline/OpenChatCut) | 3,615 | 0xsline — individual maintainer; a local-first conversational AI video editor |
| [fastmcp](https://github.com/punkpeye/fastmcp) | 3,293 | punkpeye (Frank Fiegel) — individual maintainer at Glama |
| [minio-go](https://github.com/minio/minio-go) | 3,024 | **MinIO** — the official `minio` org; the Go client for MinIO and S3-compatible storage |
| [claude-agent-acp](https://github.com/agentclientprotocol/claude-agent-acp) | 2,859 | `agentclientprotocol` org — governed by Zed and JetBrains |
| [open5gs](https://github.com/open5gs/open5gs) | 2,841 | the `open5gs` 5G core project — community, no company owner |
| [neural-compressor](https://github.com/intel/neural-compressor) | 2,737 | **Intel** — the official `intel` org; the neural-network compression toolkit |
| [NeMo-Agent-Toolkit](https://github.com/NVIDIA/NeMo-Agent-Toolkit) | 2,725 | **NVIDIA** — the official `NVIDIA` org |
| [awesome-jev](https://github.com/yibie/awesome-jev) | 2,689 | yibie — individual maintainer; community catalog for Jev |
| [deepfolio](https://github.com/AnotiaWang/deepfolio) | 2,233 | AnotiaWang — individual maintainer |
| [nginx-upsync-module](https://github.com/weibocom/nginx-upsync-module) | 1,842 | weibocom — the Weibo open-source org |
| [mcp-remote](https://github.com/punkpeye/mcp-remote) | 1,703 | punkpeye (Frank Fiegel) — individual maintainer at Glama |
| [dsh-plugin-radar](https://github.com/AdamPlatin123/dsh-plugin-radar) | 1,507 | AdamPlatin123 — individual maintainer, catalog is a generated artifact |
| [awesome-deepseek-harness](https://github.com/0xsline/awesome-deepseek-harness) | 1,443 | 0xsline — individual maintainer, community catalog |
| [dsh-vision-router](https://github.com/ysr666/dsh-vision-router) | 1,317 | ysr666 — individual maintainer |
| [dsh-browser](https://github.com/omdsh-dev/dsh-browser) | 1,229 | `omdsh-dev` community org — the DeepSeek Harness browser sidebar extension |
| [open-genjutsu](https://github.com/Anil-matcha/open-genjutsu) | 1,212 | Anil Chandra Naidu Matcha — individual maintainer; local-first AI video recasting |
| [dsh-genui](https://github.com/omdsh-dev/dsh-genui) | 1,148 | the `omdsh-dev` community org — the DSH generative-UI plugin |
| [Seedance-2.6-API](https://github.com/Anil-matcha/Seedance-2.6-API) | 1,077 | Anil Chandra Naidu Matcha — individual maintainer; Seedance 2.6 API guide |
| [dsh-handbook](https://github.com/Electricitysheep/dsh-handbook) | 1,057 | Electricitysheep — individual maintainer; the DSH handbook |

</details>

他に **1,000★ 未満の外部リポジトリ 51 件**にもマージ済みの作業があり、**1,030** 件のマージ済み PR 合計に含まれています（個別には掲載していません）。

## 📦 DSH プラグイン・ファミリー

このファミリーは**3 つの層と、独立した意思決定モデルの系列**で構成され、単一のインストールリストではありません。すべてのリポジトリは **[FAMILY.md](./FAMILY.md)** に索引化され、公開カタログは **[perrylink.github.io](https://perrylink.github.io/)** にあります。

| グループ | 件数 | 入口 |
|---|---:|---|
| 🧭 標準とチェック — ENTRY/FLOW 適合性、ルール文書、認定、clinic、score、preflight | 7 | [standards](https://github.com/PerryLink/dsh-standards) · [spec](https://github.com/PerryLink/dsh-plugin-spec) · [clinic](https://github.com/PerryLink/dsh-clinic)<br>[certification](https://github.com/PerryLink/dsh-certification) · [score](https://github.com/PerryLink/dsh-score) · [全 7 件](./FAMILY.md#1-three-level-standards-and-checks) |
| 📘 ガイド — ENTRY/FLOW/BOOST ガイドと実践入門 | 2 | [guide](https://github.com/PerryLink/dsh-plugin-guide) · [primer](https://github.com/PerryLink/dsh-primer) |
| 🛠️ 開発者ツールチェーン — start / ready / tools / dev / scaffold / codemod / test-drive | 8 | [dev](https://github.com/PerryLink/dsh-plugin-dev) · [start](https://github.com/PerryLink/dsh-plugin-start) · [scaffold](https://github.com/PerryLink/dsh-scaffold)<br>[codemod](https://github.com/PerryLink/dsh-codemod) · [test-drive](https://github.com/PerryLink/dsh-test-drive) · [全 8 件](./FAMILY.md#3-developer-toolchain) |
| 🧩 ランタイムプラグイン — セキュリティ、ワークフロー、UX、リサーチ、可観測性、メッセージング、開発者体験 | 32 | [auto-review](https://github.com/PerryLink/dsh-auto-review) · [industry-research](https://github.com/PerryLink/dsh-industry-research) · [research-report](https://github.com/PerryLink/dsh-research-report)<br>[memento](https://github.com/PerryLink/dsh-memento) · [permission-rules](https://github.com/PerryLink/dsh-permission-rules) · [全 32 件](./FAMILY.md#4-runtime-plugins) |
| **翻訳** — セッション自身のモデルルートでページ全体の UI を翻訳。旧パラメータ／JSON 修復プラグインは現在 `dsh-param-repair` です | — | [dsh-translate](https://github.com/PerryLink/dsh-translate) · [dsh-param-repair](https://github.com/PerryLink/dsh-param-repair) · [FAMILY §4](./FAMILY.md#4-runtime-plugins) |
| **時間的証拠** — ローカルで動く公開情報源のタイムライン／矛盾ワークベンチ。サイト構築、人物検索、真偽判定は行いません | — | [dsh-sherlock](https://github.com/PerryLink/dsh-sherlock) · [時間モデル](https://github.com/PerryLink/dsh-sherlock/blob/main/docs/TIME-EVIDENCE-MODEL.md) · [FAMILY §4](./FAMILY.md#4-runtime-plugins) |
| ✅ コンプライアンスチェッカー — 53 項目のチェッカースイートと新しいチェッカー／監査ツール | 62 | [check-pack](https://github.com/PerryLink/dsh-check-pack) · [contract-stance](https://github.com/PerryLink/dsh-contract-stance) · [invoice-ledger](https://github.com/PerryLink/dsh-invoice-ledger)<br>[excel-reconcile](https://github.com/PerryLink/dsh-excel-reconcile) · [チェッカー一覧](https://perrylink.github.io/zh/checkers/) · [全 62 件](./FAMILY.md#5-compliance-checkers) |
| 🏢 ドメイン業務 — 財務、法務、貿易、人事、建設、ESG、品質、文書 | 29 | [finops-suite](https://github.com/PerryLink/dsh-finops-suite) · [contract-suite](https://github.com/PerryLink/dsh-contract-suite) · [einvoice](https://github.com/PerryLink/dsh-einvoice)<br>[legal-intake](https://github.com/PerryLink/dsh-legal-intake) · [market](https://perrylink.github.io/dsh-plugins/market.html) · [全 29 件](./FAMILY.md#6-domain-operations) |
| 🦭 Phocinae — 型付き意思決定：サーバー、guard、MCP、CLI、rulepack、DSH プラグイン | 12 | [org](https://github.com/Phocinae) · [dsh-phocinae](https://github.com/PerryLink/dsh-phocinae) · [evidence](https://github.com/Phocinae/dsh-evidence)<br>[batch-triage](https://github.com/Phocinae/dsh-batch-triage) · [context-verdict](https://github.com/Phocinae/dsh-context-verdict) · [全 12 件](./FAMILY.md#7-phocinae) |
| 📦 カタログとインストール — dsh-kit、catalog、portal、ファミリーサイト | 5 | [kit](https://github.com/PerryLink/dsh-kit) · [portal](https://github.com/PerryLink/dsh-plugin-portal) · [catalog](https://github.com/PerryLink/dsh-family-catalog)<br>[site](https://perrylink.github.io/dsh-plugins/) · [全 5 件](./FAMILY.md#8-catalogs-and-install-surfaces) |

各行は代表的な入口のみで、`all N` リンクは [FAMILY.md](./FAMILY.md) の該当セクション全体を開きます。Phocinae の 12 リポジトリのうち 126/137 の名簿に数えられるのは `dsh-phocinae` のみで、残る 11 件は名簿外の独立した org 系列です。

凍結・移行・退役の項目は [FAMILY.md](./FAMILY.md#9-frozen-moved-and-retired) にまとめています。

ランタイム／ドメインの主名簿は **137 件：アクティブ 126、凍結 8、退役 3** です。インストール範囲は [ROSTER.md](https://github.com/PerryLink/dsh-plugins/blob/main/ROSTER.md)、リポジトリごとの詳細は [FAMILY.md](./FAMILY.md) を参照してください。

## 🌍 配布チャネルとミラー

- **GitHub / Gitee / GitCode** — ソース、CI、リリースは GitHub にあります。[Gitee](https://gitee.com/perrylink) はアクティブなファミリーをミラー（デフォルトブランチとタグ、最終成功同期 2026-12-14）しており、中国本土の読者はプロキシなしで閲覧・clone できます。[GitCode](https://gitcode.com/PerryLink) はもうひとつのミラーです。
- **[npm](https://www.npmjs.com/search?q=perrylink) と SLSA provenance** — `perrylink` npm アカウントは **242 のパッケージ名と 3,409 のバージョン**を保有しています（registry 検索 `maintainer:perrylink`、2026-12-14）。**195** 件が少なくとも 1 バージョンで SLSA provenance 証明を持ち、**189** 件が現在の `latest` で証明を持ち、**47** 件は持っていません。2026-12-13 までの 30 日間のダウンロードは **496,144 回**で、242 名すべてに完全な 30 日間の系列があります。
- **DSH Desktop Market** — Market → Sources に `https://cdn.jsdelivr.net/gh/PerryLink/dsh-family-catalog@main/deploy/artifacts/v1/plugins.json` を追加すると、アプリ内でファミリーを閲覧できます（**173 パッケージ、カタログ生成 2026-12-13**）。
- **[MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=perrylink) と GitHub Actions** — 4 つの MCP サーバーはすべて GitHub OIDC を使ったリリースワークフローから公開されています：`dsh-cert-mcp`（凍結、参照用のみ）、`dsh-customs-mcp`、`jevcore-mcp`、`laya-mcp`。[dsh-github](https://github.com/PerryLink/dsh-github) と [dsh-test-drive](https://github.com/PerryLink/dsh-test-drive) は composite action も提供しています（`uses: PerryLink/dsh-test-drive@vX`）。
- **サードパーティのディレクトリ** — 十数件の DSH リストやインデックスが [`dsh-plugin` topic](https://github.com/topics/dsh-plugin) を取り込んでいます。[dshfind](https://dshfind.com/plugins?q=PerryLink) は **9** 件のファミリープラグインにダウンロードバッジを掲載しており（丸められたティアの合計 **45,500+**）、旗艦の `dsh-auto-review` は [OpenSSF Scorecard](https://api.securityscorecards.dev/projects/github.com/PerryLink/dsh-auto-review) を持っています。

---

<sub>各数値の測定方法は [INSTRUMENTATION.md](https://github.com/PerryLink/perrylink/blob/main/INSTRUMENTATION.md)、各ラウンドの修正内容は [CHANGELOG.md](https://github.com/PerryLink/perrylink/blob/main/CHANGELOG.md) にあります。</sub>
