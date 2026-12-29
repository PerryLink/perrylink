<div align="center">

# 안녕하세요, PerryLink입니다 👋

<a href="README.md">简体中文</a> · <a href="README-en.md">English</a> · <a href="README-zh-TW.md">繁體中文</a> · <a href="README-ja.md">日本語</a> · <b>한국어</b> · <a href="README-hi.md">हिन्दी</a> · <a href="README-es.md">Español</a> · <a href="README-pt.md">Português</a> · <a href="README-fr.md">Français</a> · <a href="README-de.md">Deutsch</a> · <a href="README-ru.md">Русский</a>

</div>

---

<p align="center">
<a href="https://github.com/PerryLink?tab=repositories"><img alt="GitHub stars" src="https://img.shields.io/github/stars/PerryLink?label=stars&affiliations=OWNER&color=24292f"></a>
<a href="https://github.com/PerryLink?tab=followers"><img alt="GitHub followers" src="https://img.shields.io/github/followers/PerryLink?label=followers&color=24292f"></a>
<a href="https://github.com/PerryLink/perrylink"><img alt="merged upstream" src="https://img.shields.io/badge/upstream%20merges-293-6e7781"></a>
<a href="https://www.npmjs.com/search?q=perrylink"><img alt="npm downloads total" src="https://img.shields.io/badge/npm%20downloads%20total-1.78M-6e7781"></a>
<a href="https://www.npmjs.com/search?q=perrylink"><img alt="npm downloads 30d" src="https://img.shields.io/badge/npm%20downloads%2030d-526.2k-6e7781"></a>
<a href="https://api.securityscorecards.dev/projects/github.com/PerryLink/dsh-auto-review"><img alt="OpenSSF Scorecard — dsh-auto-review" src="https://img.shields.io/ossf-scorecard/github.com/PerryLink/dsh-auto-review?label=openssf%20scorecard"></a>
<a href="https://github.com/PerryLink/perrylink"><img alt="npm provenance" src="https://img.shields.io/badge/npm%20provenance-209%2F262-6e7781"></a>
<a href="https://gitee.com/perrylink"><img alt="Gitee mirror" src="https://img.shields.io/badge/Gitee-mirror-c71d23?logo=gitee"></a>
<a href="https://gitcode.com/PerryLink"><img alt="GitCode mirror" src="https://img.shields.io/badge/GitCode-mirror-2f6f4f"></a>
<a href="https://cdn.jsdelivr.net/gh/PerryLink/dsh-family-catalog@main/deploy/catalog-source.json"><img alt="DSH Desktop Market source" src="https://img.shields.io/badge/DSH%20Desktop%20Market-source-0969da"></a>
<a href="https://github.com/PerryLink/nc-licenses"><img alt="NC License Family" src="https://img.shields.io/badge/NC%20licenses-No%20Claude%20copyleft-blueviolet"></a>
</p>

저는 베이징에서 활동하는 독립 오픈소스 개발자 PerryLink이며, DeepSeek 공식 팀 소속이 아닙니다. 현재는 [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) 플러그인 유지보수, 외부 업스트림 프로젝트의 문제 수정, 그리고 로컬 타입 기반 의사결정 모델 시리즈 [Phocinae](https://github.com/Phocinae) 발전에 주로 집중하고 있습니다. 또한 [Cordis](https://github.com/cordiverse/cordis)에 제출한 19개의 PR이 모두 병합되었습니다.

## ▶ 시작하기

| 내용 | 위치 |
|---|---|
| **바로 설치해 사용** — 메인라인을 한 번에 설치하거나 온라인 플러그인 마켓 둘러보기 | [perrylink-dsh-kit](https://github.com/PerryLink/dsh-kit) · [온라인 플러그인 카탈로그](https://perrylink.github.io/) · [작업 마켓](https://perrylink.github.io/dsh-plugins/market.html) |
| **전체 생태계 둘러보기** — 2026-12-29 기준 GitHub의 PerryLink 소유 dsh-* 저장소 279개(활성 261 + 보관 18), FAMILY.md는 316개 현행 공개 패키지를 개별 색인 | [FAMILY.md](./FAMILY.md) · [생태계 개요](https://perrylink.github.io/dsh-plugins/family.html) · [GitHub 저장소 목록](https://github.com/PerryLink?tab=repositories&q=dsh-) |
| **DSH 플러그인 개발** — ENTRY/FLOW/BOOST 표준, 개발 가이드, 툴체인 | [dsh-plugin-dev](https://github.com/PerryLink/dsh-plugin-dev) · [dsh-standards](https://github.com/PerryLink/dsh-standards) · [dsh-plugin-guide](https://github.com/PerryLink/dsh-plugin-guide) · [dsh-plugin-spec](https://github.com/PerryLink/dsh-plugin-spec) |
| **독립 전문 도구** — 로컬 타입 기반 의사결정과 공개 출처 시간 증거 | [Phocinae](https://github.com/Phocinae) · [dsh-phocinae](https://github.com/PerryLink/dsh-phocinae) · [dsh-sherlock](https://github.com/PerryLink/dsh-sherlock) |

## 📦 DSH 플러그인 패밀리

이 패밀리는 **세 개의 계층과 별도의 의사결정 모델 계열**로 이루어져 있습니다. 그룹별 색인은 **[FAMILY.md](./FAMILY.md)**, 공개 카탈로그는 **[perrylink.github.io](https://perrylink.github.io/)**에 있습니다.

| 그룹 | 수 | 시작점 |
|---|---:|---|
| 🧭 표준과 검사 — ENTRY/FLOW 적합성, 규칙 문서, 인증, clinic, score, preflight | 7 | [standards](https://github.com/PerryLink/dsh-standards) · [spec](https://github.com/PerryLink/dsh-plugin-spec) · [clinic](https://github.com/PerryLink/dsh-clinic) · [certification](https://github.com/PerryLink/dsh-certification) · [전체 7개](./FAMILY.md#1-three-level-standards-and-checks) |
| 📘 가이드 — ENTRY/FLOW/BOOST 가이드와 실전 입문서 | 2 | [guide](https://github.com/PerryLink/dsh-plugin-guide) · [primer](https://github.com/PerryLink/dsh-primer) · [전체 2개](./FAMILY.md#2-three-level-guides) |
| 🛠️ 개발자 툴체인 — start / ready / tools / dev / scaffold / codemod / test-drive | 8 | [dev](https://github.com/PerryLink/dsh-plugin-dev) · [start](https://github.com/PerryLink/dsh-plugin-start) · [scaffold](https://github.com/PerryLink/dsh-scaffold) · [test-drive](https://github.com/PerryLink/dsh-test-drive) · [전체 8개](./FAMILY.md#3-developer-toolchain) |
| 🧩 런타임 플러그인 — 보안, 워크플로, UX, 리서치, 관측성, 메시징, 개발자 경험 | 33 | [auto-review](https://github.com/PerryLink/dsh-auto-review) · [industry-research](https://github.com/PerryLink/dsh-industry-research) · [research-report](https://github.com/PerryLink/dsh-research-report) · [memento](https://github.com/PerryLink/dsh-memento) · [전체 33개](./FAMILY.md#4-runtime-plugins) |
| 🔎 전문 워크벤치 — 전체 페이지 번역, 파라미터 복구, 공개 출처 타임라인/충돌 워크벤치 | 3 | [dsh-translate](https://github.com/PerryLink/dsh-translate) · [dsh-param-repair](https://github.com/PerryLink/dsh-param-repair) · [dsh-sherlock](https://github.com/PerryLink/dsh-sherlock) · [FAMILY §4](./FAMILY.md#4-runtime-plugins) |
| ✅ 컴플라이언스 검사기 — 53개 검사기 스위트와 최신 검사/감사 도구 | 62 | [check-pack](https://github.com/PerryLink/dsh-check-pack) · [contract-stance](https://github.com/PerryLink/dsh-contract-stance) · [invoice-ledger](https://github.com/PerryLink/dsh-invoice-ledger) · [excel-reconcile](https://github.com/PerryLink/dsh-excel-reconcile) · [전체 62개](./FAMILY.md#5-compliance-checkers) |
| 🏢 도메인 운영 — 재무, 법무, 무역, 인사, 건설, ESG, 품질, 문서 | 29 | [finops-suite](https://github.com/PerryLink/dsh-finops-suite) · [contract-suite](https://github.com/PerryLink/dsh-contract-suite) · [einvoice](https://github.com/PerryLink/dsh-einvoice) · [legal-intake](https://github.com/PerryLink/dsh-legal-intake) · [전체 29개](./FAMILY.md#6-domain-operations) |
| 🦭 Phocinae — 타입 기반 의사결정: 서버, guard, MCP, CLI, rulepack, DSH 플러그인 | 12 | [org](https://github.com/Phocinae) · [dsh-phocinae](https://github.com/PerryLink/dsh-phocinae) · [evidence](https://github.com/Phocinae/dsh-evidence) · [batch-triage](https://github.com/Phocinae/dsh-batch-triage) · [전체 12개](./FAMILY.md#7-phocinae) |
| 📦 카탈로그와 설치 — perrylink-dsh-kit, catalog, portal, 패밀리 사이트 | 5 | [kit](https://github.com/PerryLink/dsh-kit) · [portal](https://github.com/PerryLink/dsh-plugin-portal) · [catalog](https://github.com/PerryLink/dsh-family-catalog) · [전체 5개](./FAMILY.md#8-catalogs-and-install-surfaces) |

> 참고: 2026-12-29 기준 GitHub에서 PerryLink 소유의 비포크 dsh-* 저장소는 **279개**(활성 261 / 보관 18)입니다. [FAMILY.md](./FAMILY.md)는 현재 공개 패키지 **316개**의 전체 색인이며, [family.json](https://github.com/PerryLink/dsh-plugins/blob/main/family.json) 명단은 **137개 항목**(활성 126 / 동결 8 / 은퇴 3)의 설치용 부분집합입니다. 위 표는 FAMILY.md의 용도별 그룹이라 저장소가 여러 그룹에 중복될 수 있으므로 그룹 수를 단순 합산할 수 없습니다. 공식 제출 출처별 중복 없는 집계는 아래 표와 같습니다.

공식 제출 출처별 공개 패키지 전체 집계(중복 없음, 합계 316):

| 출처 | 패키지 | 색인 |
|---|---:|---|
| 패밀리 디렉터리 — 기타 플러그인 | 109 | [FAMILY §4–§6](./FAMILY.md#4-runtime-plugins) |
| 패밀리 디렉터리 — 컴플라이언스 검사기 | 53 | [FAMILY §5](./FAMILY.md#5-compliance-checkers) |
| perrylink-dsh-suite | 56 | [FAMILY §11](./FAMILY.md#11-perrylink-dsh-suite-56) |
| dsh-os + dsh-os-suite | 25 | [FAMILY §12](./FAMILY.md#12-dsh-os-25) |
| 2026-12 신규 플러그인 | 71 | [FAMILY §13](./FAMILY.md#13-2026-12-new-plugins-71) |
| 외부 저장소 플러그인 | 2 | [FAMILY §14](./FAMILY.md#14-family-directory-additions-and-external-repositories-6) |
| **합계** | **316** | [FAMILY.md](./FAMILY.md) |

## 🔧 업스트림 기여

아래 57개 외부 저장소는 모두 제가 병합된 PR을 가진 저장소입니다(effective credited; DSH 생태계/목록, 금지 저장소, 과거 회피 목록 제외; ★는 2026-12-24 스냅샷). 본표에는 10,000★ 초과 25개, 접힌 영역에는 10,000★ 이하 32개를 담았습니다.

| 저장소 | ★ | 소유자·한 줄 소개 |
|---|---:|---|
| [ohmyzsh](https://github.com/ohmyzsh/ohmyzsh) | 191,557 | ohmyzsh 조직 · Zsh 설정을 관리하는 커뮤니티 기반 프레임워크 |
| [dify](https://github.com/langgenius/dify) | 163,652 | LangGenius 공식 · 오픈소스 LLM 앱 개발 플랫폼 |
| [axios](https://github.com/axios/axios) | 109,546 | Axios 조직 · 브라우저와 Node.js용 프로미스 기반 HTTP 클라이언트 |
| [awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers) | 99,547 | punkpeye(Frank Fiegel) 개인 유지보수 · 선별된 MCP 서버 목록 |
| [deer-flow](https://github.com/bytedance/deer-flow) | 86,756 | ByteDance 공식 |
| [ruflo](https://github.com/ruvnet/ruflo) | 85,104 | ruvnet(rUv / Reuven Cohen) 개인 유지보수 |
| [caddy](https://github.com/caddyserver/caddy) | 80,432 | caddyserver 조직 · 독립 오픈소스 웹 서버 |
| [milvus](https://github.com/milvus-io/milvus) | 46,949 | LF AI & Data Foundation · milvus-io 벡터 데이터베이스 |
| [reactive-resume](https://github.com/reactive-resume/reactive-resume) | 46,876 | reactive-resume 조직 · 독립 오픈소스 프로젝트 |
| [black](https://github.com/psf/black) | 42,351 | Python Software Foundation 공식 · Black 코드 포매터 |
| [zoxide](https://github.com/ajeetdsouza/zoxide) | 41,247 | ajeetdsouza(Ajeet D'Souza) 개인 유지보수 · 더 똑똑한 cd 명령어 |
| [fiber](https://github.com/gofiber/fiber) | 41,189 | gofiber 프로젝트 공식 · Go 웹 프레임워크 |
| [laya](https://github.com/NandhaKishorM/laya) | 36,504 | NandhaKishorM 개인 유지보수 |
| [learn-harness-engineering](https://github.com/walkinglabs/learn-harness-engineering) | 27,508 | walkinglabs 커뮤니티 조직 · 하네스 엔지니어링 튜토리얼 사이트 |
| [cli](https://github.com/urfave/cli) | 24,342 | urfave 조직 · 커뮤니티가 유지보수하는 Go CLI 프레임워크 |
| [go-redis](https://github.com/redis/go-redis) | 22,306 | Redis 공식 · Redis용 Go 클라이언트 |
| [SkillOpt](https://github.com/microsoft/SkillOpt) | 20,272 | Microsoft 공식 |
| [MMKV](https://github.com/Tencent/MMKV) | 18,784 | Tencent 공식 · WeChat이 사용하는 키-값 저장소 |
| [ioredis](https://github.com/redis/ioredis) | 15,377 | Redis 공식 · Node.js Redis 클라이언트 |
| [pgx](https://github.com/jackc/pgx) | 14,580 | jackc(Jack Christensen) 개인 유지보수 · Go용 PostgreSQL 드라이버 및 툴킷 |
| [nakama](https://github.com/heroiclabs/nakama) | 13,939 | Heroic Labs 공식 · 오픈소스 게임 백엔드 |
| [FlashMLA](https://github.com/deepseek-ai/FlashMLA) | 13,384 | DeepSeek 공식 |
| [webpack-bundle-analyzer](https://github.com/webpack/webpack-bundle-analyzer) | 12,655 | webpack 조직 · 번들 분석 플러그인 및 CLI |
| [BrowserSkill](https://github.com/Tencent/BrowserSkill) | 11,217 | Tencent 공식 |
| [mcp](https://github.com/awslabs/mcp) | 10,062 | Amazon Web Services(AWS) 공식 |

<details>
<summary><b>10,000★ 이하 외부 저장소 32개 펼치기</b></summary>

| 저장소 | ★ | 소유자·한 줄 소개 |
|---|---:|---|
| [jc](https://github.com/kellyjonbrazil/jc) | 8,726 | kellyjonbrazil(Kelly Brazil) 개인 유지보수 |
| [models.dev](https://github.com/anomalyco/models.dev) | 8,089 | anomalyco 조직 · 모델 카탈로그 사이트 |
| [op-studio](https://github.com/ZSeven-W/op-studio) | 7,982 | ZSeven-W 조직 · AI 네이티브 에디터: 벡터 디자인, 프로토타입, 편집 가능한 3D 장면 |
| [kraken](https://github.com/uber/kraken) | 6,791 | Uber 공식 · Kraken P2P Docker 레지스트리 |
| [ouroboros](https://github.com/Q00/ouroboros) | 6,454 | Q00(@zep-us) 개인 유지보수 |
| [mcp-atlassian](https://github.com/sooperset/mcp-atlassian) | 6,245 | sooperset 개인 유지보수 · Jira와 Confluence용 MCP 서버 |
| [teamai-cli](https://github.com/Tencent/teamai-cli) | 6,102 | Tencent 공식 |
| [client_golang](https://github.com/prometheus/client_golang) | 6,055 | Prometheus 공식 · Go 계측 클라이언트 |
| [certmagic](https://github.com/caddyserver/certmagic) | 5,636 | caddyserver 조직 · Go용 자동 HTTPS 및 ACME 인증서 관리 |
| [skillhub](https://github.com/iflytek/skillhub) | 5,613 | iFLYTEK 공식 · 에이전트 스킬용 셀프 호스팅 레지스트리 |
| [raygui](https://github.com/raysan5/raygui) | 5,348 | raysan5 개인 유지보수 · 간단하고 사용하기 쉬운 즉시 모드 GUI 라이브러리 |
| [aibrix](https://github.com/vllm-project/aibrix) | 5,270 | vLLM 프로젝트 공식 |
| [embedding-atlas](https://github.com/apple/embedding-atlas) | 5,088 | Apple 공식 |
| [agent-client-protocol](https://github.com/agentclientprotocol/agent-client-protocol) | 4,947 | agentclientprotocol 조직 · Zed Industries와 JetBrains가 공동 관리 |
| [docker-agent](https://github.com/docker/docker-agent) | 4,764 | Docker, Inc. 공식 |
| [client_python](https://github.com/prometheus/client_python) | 4,393 | Prometheus 공식 · Python 계측 클라이언트 |
| [crossterm](https://github.com/crossterm-rs/crossterm) | 4,297 | crossterm-rs 조직 · 크로스 플랫폼 터미널 조작 라이브러리 |
| [Agents-Anywhere](https://github.com/anywhere-labs/Agents-Anywhere) | 4,272 | anywhere-labs 커뮤니티 조직 |
| [evalscope](https://github.com/modelscope/evalscope) | 3,855 | modelscope 조직 · ModelScope 모델 허브 프로젝트 |
| [OpenChatCut](https://github.com/0xsline/OpenChatCut) | 3,760 | 0xsline 개인 유지보수 · 로컬 우선 대화형 AI 비디오 편집기 |
| [content](https://github.com/nuxt/content) | 3,686 | Nuxt 공식 |
| [fastmcp](https://github.com/punkpeye/fastmcp) | 3,295 | punkpeye(Frank Fiegel) 개인 유지보수 |
| [minio-go](https://github.com/minio/minio-go) | 3,027 | MinIO 공식 · MinIO 및 S3 호환 스토리지용 Go 클라이언트 |
| [claude-agent-acp](https://github.com/agentclientprotocol/claude-agent-acp) | 2,886 | agentclientprotocol 조직 · Zed와 JetBrains가 관리 |
| [open5gs](https://github.com/open5gs/open5gs) | 2,858 | open5gs 커뮤니티 · 5G 코어 프로젝트 |
| [neural-compressor](https://github.com/intel/neural-compressor) | 2,744 | Intel 공식 · 신경망 압축 툴킷 |
| [NeMo-Agent-Toolkit](https://github.com/NVIDIA/NeMo-Agent-Toolkit) | 2,725 | NVIDIA 공식 |
| [awesome-jev](https://github.com/yibie/awesome-jev) | 2,703 | yibie 개인 유지보수 · Jev 커뮤니티 카탈로그 |
| [deepfolio](https://github.com/AnotiaWang/deepfolio) | 2,238 | AnotiaWang 개인 유지보수 |
| [nginx-upsync-module](https://github.com/weibocom/nginx-upsync-module) | 1,841 | weibocom · Weibo 오픈소스 조직 |
| [mcp-remote](https://github.com/punkpeye/mcp-remote) | 1,716 | punkpeye(Frank Fiegel) 개인 유지보수 |
| [Seedance-2.6-API](https://github.com/Anil-matcha/Seedance-2.6-API) | 1,079 | Anil Chandra Naidu Matcha 개인 유지보수 · Seedance 2.6 API 가이드 |

</details>

## 🌍 배포 채널과 미러

- **GitHub / Gitee / GitCode** — 소스, CI, 릴리스는 GitHub에 있습니다. [Gitee](https://gitee.com/perrylink)는 활성 패밀리를 미러링하며(기본 브랜치와 태그, 마지막 성공 동기화 2026-12-25) 중국 본토 독자가 프록시 없이 둘러보거나 clone할 수 있게 합니다. [GitCode](https://gitcode.com/PerryLink)는 또 다른 미러입니다.
- **[npm](https://www.npmjs.com/search?q=perrylink)과 SLSA provenance** — `perrylink` 계정은 **262개 패키지 이름과 3,780개 버전**을 보유하며, 그중 **209**개가 하나 이상의 버전에 SLSA provenance 증명을 갖고 있습니다. npm 최근 30일(2026-11-18~2026-12-17) 다운로드는 **526,229회**입니다.
- **DSH Desktop Market** — Market → Sources에 `https://cdn.jsdelivr.net/gh/PerryLink/dsh-family-catalog@main/deploy/artifacts/v1/plugins.json`을 추가하면 앱 안에서 패밀리를 둘러볼 수 있습니다(**174개 패키지: 패밀리 173개 + 서드파티 1개, 카탈로그 생성 2026-12-18**).
- **[MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=perrylink)와 GitHub Actions** — 네 개의 MCP 서버는 모두 GitHub OIDC를 이용한 릴리스 워크플로에서 게시됩니다: `dsh-cert-mcp`(동결, 참고용), `dsh-customs-mcp`, `jevcore-mcp`, `laya-mcp`. [dsh-github](https://github.com/PerryLink/dsh-github)과 [dsh-test-drive](https://github.com/PerryLink/dsh-test-drive)는 composite action도 제공합니다(`uses: PerryLink/dsh-test-drive@vX`).
- **서드파티 디렉터리** — 십여 개가 넘는 DSH 목록과 색인이 [`dsh-plugin` topic](https://github.com/topics/dsh-plugin)을 수집합니다. [dshfind](https://dshfind.com/plugins?q=PerryLink)는 패밀리 플러그인을 수록하고 다운로드 배지를 표시하며, 대표 프로젝트 `dsh-auto-review`는 [OpenSSF Scorecard](https://api.securityscorecards.dev/projects/github.com/PerryLink/dsh-auto-review)를 갖추고 있습니다.
