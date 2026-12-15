# Instrumentation

Everything that used to sit in `README.md` as invisible HTML comments lives here, plus the rules
that keep the page's numbers honest. **Read this before editing any figure in the README.**

The README carries one pointer comment to this file and nothing else. Round narratives live in
[`CHANGELOG.md`](CHANGELOG.md).

---

## 1. Authoritative value table — one site per figure

The page drifted badly when the same figure was restated in five or six places: as of 2026-10-05
`README.md` asserted the merged-PR total as **350** in one place and **348** in four others, the
laya merged count as 46 and 45, and described `laya#925` as still open after it had been closed
unmerged. **A figure may live in exactly one prose site.** Everything else either links or is
absent. The two sanctioned exceptions are marked.

| Figure | Authoritative site | Update trigger |
|---|---|---|
| 126 actively maintained / 137 in the roster | README § intro sentence for 126; README § family note for 137 | a repo joins, leaves, freezes or retires |
| **plugins badge** *(exception: badge row is the live copy)* | README badge row — carries the actively maintained count, 126 | same |
| Family roster (which plugins exist, and each one's status) — 137 rows | [`dsh-plugins/family.json`](https://github.com/PerryLink/dsh-plugins/blob/main/family.json) — 137 items with a status each (132 plugins, 2 suites, 3 infrastructure); 134 declare `dsh.bundle.patch` | any release |
| dsh-kit mainline — **95 specs (41 defaults + 54 opt-in)** | [`dsh-kit/plugins.txt`](https://github.com/PerryLink/dsh-kit); README § Start here and § family note | any release |
| Per-repo maintenance status (`active` / `frozen` / `retired`) | `dsh-plugins/family.json` `status` field (137 rows); [`dsh-plugin-kit/data/repos.json`](https://github.com/PerryLink/dsh-plugin-kit/blob/main/data/repos.json) is the portal's older 99-row cut and is not the page source | when a repo freezes or retires |
| npm 30-day downloads | README § Where the plugins live | monthly |
| **npm downloads badge** *(exception)* | README badge row | same |
| npm names / versions / non-deprecated latest | README § Where the plugins live | monthly |
| npm provenance — **state the metric**: **195** names carry SLSA provenance on at least one version; **189** carry it on the current `latest`; **47** carry it nowhere (measured 2026-12-14, over the 242 names registry search enumerates) | README § Where the plugins live | monthly |
| dshfind aggregate tier — **how to read it**: dshfind publishes a badge per plugin at `/api/badge/<owner>/<repo>?metric=downloads` (the `<img>` every plugin page embeds). Nine of the family's repositories answer with a download tier, 27 fall back to ★. The 36 indexed repositories are counted from its sitemap shards (`/sitemap/plugins-N.xml`), not from the search page, which is client-side | README § Where the plugins live (tier counts) | when dshfind re-renders |
| dsh host corridor / node engine / license | README badge row (each links to the file it is read from) | when the declared range or the engines change |
| external contributor repos / merges / above-1,000★ | README § Upstream (the aggregate line and the two tables) | on re-derivation |
| Cordis contribution (18 merged PRs) | README intro, the Cordis sentence | on re-derivation |
| The named star table — **30 rows above 10,000★** in the direct table, **40 between 1,000★ and 10,000★** in the fold (credited-only subset: 29 / 39) | README § Upstream | on re-derivation |
| Long-form file | **none** — `PROJECTS.md` was removed on 2026-10-31; `README.md` is the only page | — |
| Family groups — 10 | FAMILY.md sections 1–10 (the numbered `##` headings) | a family section is added or removed |
| Task-first market — 11 families, 5 scenario packs, 2 suites | `market/index.json` metadata categories, the five pages under `dsh-plugins/packs/`, plus the two suite repositories (`dsh-finops-suite`, `dsh-contract-suite`) | a market family, pack or suite changes |
| Business tools — 27 tools plus 2 suites (29 FAMILY §6 rows) | FAMILY.md §6 table rows; six feed the finance/contract suites | when a domain tool joins, leaves or is reclassified |
| Domain tool versions — 27 plugins at npm latest **0.2.2–0.3.2**, no alpha tag | npm packument `dist-tags.latest` for the 27 `family.json` domain-ops plugin rows (measured 2026-12-14) | when a domain tool releases |
| Compliance collection — 62 (53-checker suite + 9 newer tools) | `dsh-plugins/family.json` collection `compliance` = 62; `dsh-kit/plugins.txt` carries the 53 individual checker specs plus the opt-in `dsh-check-pack` (54 opt-in specs, 41 default specs; measured 2026-12-14) | when the suite or newer tools change |
| laya merged / opened / open / closed | not on the profile page; the 52/56/0/4 figures live in `CHANGELOG.md` | on re-derivation |
| `deepseek-ai` totals | not on the profile page; the 22/1/13 figures live in `CHANGELOG.md` | on re-derivation |
| The 10,000★ direct / 1,000★ fold threshold and the attribution rule | README § Upstream, the lead paragraph | rule change only |
| Round narratives | [`CHANGELOG.md`](CHANGELOG.md) | every round |
| rule-pack size and rules with no verbatim clause text | [`catalog.json`](https://perrylink.github.io/catalog.json), rendered per domain at [the checker index](https://perrylink.github.io/zh/checkers/) | when a rule pack is rebuilt |
| DSH Desktop Market catalog — **173 packages, generated 2026-12-13**; includes the 24-package research suite and `dsh-sherlock` (catalog-only / outside the install roster) | README § Where the plugins live, DSH Desktop Market bullet | when the catalogue is regenerated |
| Research suite — 23 plugins + 1 REP core + 1 benchmark data repository; 24 npm packages (3 scoped), catalog-only | FAMILY §10 and its benchmark paragraph; `dsh-research-bench/data/*/SUMMARY.json`; each plugin README | a research package or benchmark changes |
| Family coverage — 173 active + 13 archived own DSH repositories (2026-12-14; 187 unique PerryLink links, one old pointer, 13 archived) | FAMILY.md header coverage line and its linked repository list; README § Start here repeats the headline | a repository joins, leaves, freezes or is archived |
| Mirror freshness — Gitee last successful sync 2026-12-13; GitCode manual run on 2026-12-15 synced 217, found 79 current, skipped `.github`, and refused 5 diverged mirrors (last clean sync 2026-11-10) | run history of `.github/workflows/gitee-sync.yml` and `gitcode-sync.yml`; README § Where the plugins live | when either scheduled run succeeds or fails |
| Phocinae benchmark figures | **not on the profile page**; they live in the Phocinae repositories and their READMEs | a Phocinae release re-benchmarks |
| Phocinae org / project map | README § Start here and the family table; the org profile at [github.com/Phocinae](https://github.com/Phocinae) is the long map | when the org changes |

The 126 is the active install-roster count. It does not include the 24 catalog-only research
packages, the catalog-only `dsh-translate`, or the outside-roster `dsh-sherlock`; the 137-row
roster is a different figure. Family coverage (173) counts the own DSH repositories indexed in
FAMILY, including the 24 research npm repositories but not the `dsh-research-bench` data
repository.

**Never** restate an authoritative figure in the intro, in a round, or in the Chinese block. The
Chinese block is a mirror of the story, not a second home for numbers — if it needs a figure, it
links to the English site.

### Re-measurement log — 2026-12-14

Every volatile figure was re-derived on 2026-12-14. Cutoff for the API reads: **2026-12-14T12:12Z** (GitHub);
npm registry read at **2026-12-14T12:11Z**, downloads series through **2026-12-13**; site and catalogue reads
at **2026-12-14T12:13Z**.

* **Upstream / stars** — GraphQL `search(query:"is:pr is:merged author:PerryLink", type:ISSUE)` enumerated in
  monthly slices; filtered to owners outside `PerryLink`, `Phocinae`, `dsh-standards`, `dsh-plugin-guide`;
  every surviving repository probed with `defaultBranchRef.target.history(author:{id:"U_kgDODz0m7A"})` and
  `stargazerCount`. **1030 merges / 121 external repositories**; **996 credited / 118 repositories**;
  **34 uncredited / 3 repositories**; **238 open PRs / 139 repositories**. Star buckets: **30 / 40 / 51**
  (all external, including uncredited MMKV and open-genjutsu); credited-only subset **29 / 39 / 50**.
  Cordis contributed **18** merged PRs. Two repositories were renamed, not newly counted:
  `AnotiaWang/deep-research-web-ui` → `AnotiaWang/deepfolio`, and
  `Anil-matcha/awesome-agent-apis` → `Anil-matcha/Seedance-2.6-API` (the old `awesome-agent-apis` name
  was recreated on 2026-12-11 and holds no merged PR of ours). Newly counted: `omdsh-dev/dsh-browser`
  (1,229★, above the 1,000★ fold) and `cordiverse/unyaml` (3★, below the fold).
* **npm** — registry search returned 242 names, every full packument re-read and checked for `perrylink`
  in `maintainers`; versions summed; provenance from `versions[*].dist.attestations`; downloads summed per
  name over **2026-11-14..2026-12-13** (all 242 names complete): **242 names / 3,409 versions / 195 any /
  189 latest / 47 none; 496,144 downloads** over the 30 days.
* **Domain tools** — the 27 `family.json` domain-ops plugin rows resolve on npm to latest versions
  **0.2.2–0.3.2** (two at 0.3.2: `dsh-einvoice` and `dsh-policy-ledger`), none alpha; the two suites are
  at 0.1.1.
* **Catalogue** — `https://cdn.jsdelivr.net/gh/PerryLink/dsh-family-catalog@main/deploy/artifacts/v1/plugins.json`
  returned `items.length=173`, `generatedAt=2026-12-13T08:31:08.533Z`.
* **Site pages** — `https://perrylink.github.io/sitemap.xml` has 115 `<loc>` entries including the root
  (114 besides it); `dsh-plugins` has 186 `docs/**/*.html`, 185 besides `docs/index.html`.
* **Family** — `dsh-plugins/family.json` still counts `{total:137, active:126, frozen:8, retired:3}`;
  `dsh-kit/plugins.txt` has **95 specs (41 default + 54 opt-in)** after the 2026-12-08 opt-in change
  (53 individual checkers plus `dsh-check-pack`); `FAMILY.md` coverage **173 active + 13 archived**
  (187 unique PerryLink links, 186 canonical repositories after resolving the `dsh-catalog` pointer).
  `family.json` still records `dsh-laya` at the now-404 `laya-family/dsh-laya`; the live repository is
  `PerryLink/dsh-laya`, which `FAMILY.md` now links from its runtime table; the repository was already
  counted through the old §4 note, so the coverage figure does not move.
  A package.json read of all 137 rows found 137/137 present and 134 declaring `dsh.bundle.patch` (132
  plugins + 2 suites; `dsh-kit`, `dsh-catalog` and `dsh-certification` do not). The 3 retired rows are
  archived and carry README retired banners but are not npm-deprecated; the 8 frozen rows carry README
  frozen banners and are neither archived nor npm-deprecated. `dsh-catalog` is npm-deprecated but is
  kept as active infrastructure / old-name redirect.
* **dshfind / MCP** — dshfind sitemap shards list 36 PerryLink repositories; 9 return a download tier
  totalling 45,500+ (floor); MCP registry has 19 version entries across 4 servers.
* **Mirrors** — the 2026-12-13 Gitee sync run succeeded and handled all 174 mirrors. The GitCode
  sync was repaired on 2026-12-15: after the repository secret update, manual run 49518743608
  finished with `synced=217`, `already-current=79`, `skipped=1` (`.github`) and `failed=5`. The five
  failures are mirrors with GitCode-only commits — `embedding-atlas` (1), `mcp` (1), `SkillOpt` (1),
  `dsh-plugin-ready` (198) and `dsh-plugin-start` (180) — which were intentionally not
  force-overwritten. The previous scheduled failures were authentication-related; this run confirms
  the updated credential can write. The page now reports the mostly-current mirror and leaves these
  five diverged mirrors visibly unresolved rather than claiming all mirrors are current.
* **Badges** — 22 badges in rows 7/5/5/5; widths **712 / 768 / 642 / 771** (sum 2,893). Hand-written
  counters moved: upstream merges 1019→1030, credited 116→118, npm downloads 554.5k→496.1k; node and
  dsh host corridor were read from the pinned `dsh-mcp-panel/package.json`.
* **Link health** — two GET passes over the 166 unique URLs in `README.md` on 2026-12-14: the npmjs
  search URL answers 403 to a non-browser client both times; the second pass saw transient GitHub
  timeouts on 20 repository links that had answered 200 in the first pass, so they are recorded as
  transient, not broken. All 22 badge SVGs answered 200; `raw.githubusercontent.com` failed
  intermittently (1 of 3 repeated reads returned 000), while `cdn.jsdelivr.net` served the same
  catalogue and certified-badge files. Nothing was removed on the strength of a failed probe.
  `FAMILY.md`'s repository links were checked through the GitHub API; the single 404 was
  `laya-family/dsh-laya`, repointed to the live `PerryLink/dsh-laya`.
* **Profile field** — `/user` bio at 2026-12-14 still reads `80k+ weekly npm downloads`, while the
  page's 30-day total of 496,144 implies about 115.8k per week. `PATCH /user` is stopped for approval
  and was not sent.

The 2026-12-03 log below is kept as history; its figures are superseded by this section.

### Re-measurement log — 2026-12-03

Every volatile figure was re-derived on 2026-12-03. Cutoff for the API reads: **2026-12-03T04:10Z**.

* **Upstream / stars** — GraphQL `search(query:"is:pr is:merged author:PerryLink", type:ISSUE)` enumerated in monthly slices (GitHub search caps at 1000 per query); filtered to owners outside `PerryLink`, `Phocinae`, `dsh-standards`, `dsh-plugin-guide`; every surviving repository probed with `defaultBranchRef.target.history(author:{id:"U_kgDODz0m7A"})` and `stargazerCount`. **1019 merges / 119 external repositories**; **985 credited / 116 repositories**, **34 uncredited / 3 repositories**; **235 open PRs / 143 repositories**. Star buckets: **29 / 40 / 50** (all external, incl. uncredited MMKV and open-genjutsu); credited-only subset 28 / 39 / 49. Cordis contributed **17** merged PRs.
* **npm** — `GET https://registry.npmjs.org/-/v1/search?text=maintainer:perrylink&size=250` returned `total=242`, `objects.length=242`; every full packument checked for `perrylink` in `maintainers`; versions summed; provenance from `versions[*].dist.attestations`; downloads summed from `https://api.npmjs.org/downloads/range/2026-11-03:2026-12-02/<name>` for all 242 names (all complete). **242 names / 3,355 versions / 195 any / 178 latest / 47 none; 554,506 downloads over the 30 complete days** (not a lower bound).
* **Catalogue** — `https://cdn.jsdelivr.net/gh/PerryLink/dsh-family-catalog@main/deploy/artifacts/v1/plugins.json` returned `items.length=171`, `generatedAt=2026-12-01T11:33:38.818Z`.
* **Site pages** — `https://perrylink.github.io/sitemap.xml` has 115 `<loc>` entries including the root (114 besides it); `dsh-plugins` has 186 `docs/**/*.html`, 185 besides `docs/index.html`.
* **Family** — `dsh-plugins/family.json` still counts `{total:137, active:126, frozen:8, retired:3}`; `dsh-kit/plugins.txt` 96 specs (43 default + 53 opt-in); `FAMILY.md` coverage **175 active + 11 archived** (188 unique PerryLink links minus 11 archived and 2 old names).
* **dshfind / MCP** — dshfind sitemap shards list **36** PerryLink repositories; **9** return a download tier totaling **45,500+** (floor); MCP registry has 19 version entries across **4** servers.
* **Badges** — 22 badges in rows 7/5/5/5; widths **712 / 738 / 658 / 771** (sum 2,879). Hand-written counters moved: credited 110→116, npm names 190→242, downloads 382.4k→554.5k, provenance 140/190→195/242.

The 2026-11-12 log below is kept as history; its figures are superseded by this section.

### Re-measurement log — 2026-11-12

Every volatile figure on the page was re-derived on this date. The commands below are the ones that
produced the values in this file; rerun them before changing a figure.

- **Upstream / stars** — GraphQL `search(query:"is:pr is:merged author:PerryLink", type:ISSUE)` paginated
  to exhaustion, filtered to owners outside `PerryLink`, `Phocinae`, `dsh-standards` and
  `dsh-plugin-guide`; each surviving repository probed with
  `defaultBranchRef.target.history(author:{id:"U_kgDODz0m7A"}, first:1){totalCount}`; stars read from
  `stargazerCount` in the same pass. Cutoff **2026-11-12T05:07:51Z**: 624 merges / 110 repositories,
  590 / 107 credited, 34 / 3 uncredited, 206 open PRs / 153 repositories.
- **npm** — `GET https://registry.npmjs.org/-/v1/search?text=maintainer:perrylink&size=250` returned
  `total=190`, `objects.length=190`; every packument re-read and every `maintainers` entry checked for
  `perrylink`; versions summed from `versions`; provenance from `versions[*].dist.attestations`; downloads
  from `https://api.npmjs.org/downloads/point/2026-10-13:2026-11-11/<name>` per name. Cutoff
  **2026-11-12T05:12:54Z**: 190 names / 2,422 versions / 140 any / 69 latest / 50 none; 382,430 downloads
  over 30 complete days, with 3 names (all created 2026-11-11) not yet in the downloads series.
- **Catalogue** — `https://cdn.jsdelivr.net/gh/PerryLink/dsh-family-catalog@main/deploy/artifacts/v1/plugins.json`
  returned `items.length=152`, `generatedAt=2026-11-11T04:09:27.768Z`.
- **Site pages** — `https://perrylink.github.io/sitemap.xml` has 115 `<loc>` entries including the root
  (114 besides it). The `dsh-plugins` default-branch tree has 186 `docs/**/*.html` files; excluding the
  root `docs/index.html` gives the 185-page index figure.
- **Family** — `dsh-plugins/family.json` counts `{total:137, active:126, frozen:8, retired:3}`;
  `dsh-kit/plugins.txt` has 96 uncommented specs (43 default + 53 `opt-in`); `FAMILY.md` sections 1–8
  carry 158 rows, of which 32 are runtime plugins excluding the separately-listed `dsh-translate`, and
  §10 carries 24 research packages. The 175 / 11 coverage pair is the `FAMILY.md` header (updated
  2026-11-11); a link audit resolves 198 of 199 unique `PerryLink` / `Phocinae` repository links (the old
  `dsh-catalog` name redirects to `dsh-family-catalog`), with 11 archived and 11 in the Phocinae org.
- **Badges** — each badge's own SVG `width` at the 20px render height; the four rows total 706 / 738 /
  668 / 771px (see §4).
- **dshfind / MCP** — dshfind's `plugins-*.xml` shards list 35 `PerryLink` repositories; 9 badge
  endpoints return a download tier totaling 45,500+; the MCP registry returns 16 version entries
  covering 4 distinct server names.
- **GitHub profile field** — `/user` on 2026-11-12 now reads `175 DSH repos` and `624 merged PRs`
  (156-character bio); the PATCH was verified with a fresh `/user` read after the page commit.

---

## 2. The attribution rule and its probes

The README's upstream section counts a repository only when **its default branch carries at least
one commit authored by this account**. That is the rule; the probe is an implementation detail, and
two implementations were tried and rejected before the current one.

| Probe | Result | Verdict |
|---|---|---|
| `/repos/{r}/contributors` | computed list, **capped at 100 entries**; returns no entry for `yibie/awesome-jev` although that branch carries one of our commits | **rejected** — false negatives |
| `/repos/{r}/commits?author=<login>` | returns `[]` for `pan17/dsh-wechat`, whose default branch holds **three** commits authored by this account | **rejected** — false negatives |
| `defaultBranchRef.target.history(author:{id:<node id>})` | reads real history; agrees with the raw commit-author list on every case tested | **in use** |

The node id for this account is `U_kgDODz0m7A` (GraphQL `user.id`, read 2026-10-26).

### Counter-examples are load-bearing — do not delete them

- **`SihanTeng/awesome-deepseek-harness-plugins`** took **32** of this account's merged pull
  requests and credits **no** commit on its default branch.

**2026-11-12 — the uncredited set is three, and all three are named on the page.** Besides
`SihanTeng/awesome-deepseek-harness-plugins` (32 merges), the other two are `Tencent/MMKV` (1 merge,
default branch `master`, 0 attributed commits) and `Anil-matcha/open-genjutsu` (1 merge, `main`, 0
attributed commits). The README's aggregate sentence names all three; do not reduce it to a count.

That one exists to answer "your 56 is padded". Removing it turns a rule into a sales pitch.

`omdsh-dev/DSH-better-sidebar` was the second entry here until 2026-10-18, recorded as having merged once
(2026-10-04) with no commit of ours on `main`. Re-probed that day: `main` carries **1** commit of this
account, which is why its row sits in the star table at all. It was removed rather than left to age — a
counter-example that has stopped being true is worse than none.

`kellyjonbrazil/jc` was the third, added 2026-10-18 and removed 2026-10-19 for the same reason. Its merge
([#783](https://github.com/kellyjonbrazil/jc/pull/783), 2026-10-17T21:51:22Z) landed on `dev` while the
default branch is `master`; re-probed 2026-10-19, `master` had advanced to `7e67daf2` on
2026-10-18T20:39:02Z and `GET /compare/dev...master` returns `ahead_by: 1`, `behind_by: 0`, so `b6f93354`
is reachable from the default branch and `defaultBranchRef.target.history(author:{id})` returns **1**. It
now earns credit like any other merge.

**A third case was listed here until 2026-10-07 and it was simply wrong.** `MoonshotAI/checkpoint-engine`
(1,006★) was recorded as having merged a pull request of ours while carrying no commit of ours. Re-probed
2026-10-07: this account's only pull request there,
[#108](https://github.com/MoonshotAI/checkpoint-engine/pull/108), is **open and was never merged**
(`state=open`, `merged=false`), and `defaultBranchRef.target.history(author:{id})` returns
`totalCount: 0`. It is not a counter-example at all — it is an open proposal, which the section below
already excludes — so its absence from the star table never needed this entry. The lesson is the one the
table above already taught twice: a remembered case is not a measured one.

### Open proposals are deliberately not listed

The star table is merged work only. Every repository carrying an open proposal is excluded from it
by design, and the README says so in both the lead paragraph and the "rest of the contributor set"
paragraph. Keep both sentences.

---

## 3. The 126 / 137 roster counting note

The page's most attackable number, so the note in the README's family section is the defence. **The
heading and the badge carry the actively maintained count (126). The roster figure (137) is stated once,
inside that note** — the intro sentence is the authoritative prose site for 126, not for 137. The
107 / 125 / 127 / 120 / 190 / 136 figures below are the 2026-10-31 derivation and are kept as history;
where they differ, the current 126 / 137 pair wins.

Measured one repo at a time from each repo's own `package.json` at its default branch (re-derived 2026-10-31,
after the freeze batch):

| Count | Meaning |
|---|---|
| **126** | actively maintained — the roster minus 3 🚫 retired and 8 🧊 frozen (the seven S1 demos were unfrozen on 2026-11-01). **This is the number the heading carries.** |
| **137** | the `dsh-plugins/family.json` roster: 132 plugin rows + 2 suite rows + 3 infrastructure rows; 134 declare `dsh.bundle.patch` and the 3 infrastructure rows (`dsh-kit`, `dsh-catalog`, `dsh-certification`) do not. The 2 retired corridor legs are outside it. Grew by 12 on 2026-11-02/03 (`dsh-provider-params`, `dsh-pdf-table`, `dsh-contract-renewal`, `dsh-rfq-compare`, `dsh-labor-contract`, `dsh-progress-payment`, `dsh-ar-aging`, `dsh-import-customs-check`, `dsh-ar-collection`, `dsh-settlement-docs`, `dsh-attendance-check`, `dsh-store-replenish`), all GA. It includes the three 2026-10-31 bundle repos (`dsh-eval-pack`, `dsh-finops-suite`, `dsh-contract-suite`); `dsh-eval-harness` is archived and replaced by `dsh-eval-pack`. `dsh-plugin-kit/data/repos.json` still records the previous **99** cut (2026-10-19); `dsh-kit/plugins.txt` lists 96 published specs and the 2026-10-31 freeze batch as comments |
| **127** | a naive scan of the account — 125 canonical **+ 2 retired corridor legs** (`dsh-plugin-upgrade-015`, not archived; `dsh-plugin-upgrade-016`, archived; both still carrying the manifest) |
| **120** | underlying roster rows across the eleven categories: 118 of the 125 roster + 2 rows that are not roster plugins (`jevcore`, which declares no `dsh.bundle`, and the third-party `pan17/dsh-wechat`). The README renders only the eleven category counts, not the 120 rows. Five support/tooling roster entries are left out: `dsh-plugin-kit`, `dsh-cert-mcp`, `dsh-plugin-doctor`, `dsh-checkers`, `dsh-community-bench` |
| **190** | non-fork repositories this account owns in total; **136** carry a `package.json` and **127** of those declare `dsh.bundle.patch`, so 63 are outside the contract |
| **136** | `package.json` files at the default branch — the cross-check for the npm-name set, not a page figure |

**2026-10-08: the roster grew by 53.** A set of 53 compliance checkers was published that day
(`dsh-hazchem-check`, `dsh-tender-matrix`, `dsh-icd-rule-check` and so on — the full list is the
`### ✅ Compliance checkers` section of the README). They declare `dsh.bundle.patch` like every other
roster entry, so under this page's own membership rule they are roster plugins, and the counts above
were raised accordingly: 33 → 86, 42 → 95, 41 → 94, 47 → 100, 48 → 101, 105 → 159. The count of
non-plugin repos fell from 58 to 57 because one previously-unclassified repository is accounted for
in the new total.

**2026-10-19: re-derived again.** Two more repositories began declaring `dsh.bundle.patch`
(`dsh-checkers`, `dsh-community-bench`), which moves the roster 97 → 99, the naive scan 99 → 101 and
the actively maintained set 89 → 91; the figures in the table above supersede the 10-08 line. The
non-fork repository total was re-counted the same day: 164, of which 63 declare no
`dsh.bundle.patch`.

**2026-10-20: `dsh-phocinae` moved from the exclusion list into the tables.** It is a roster plugin (its own
`package.json` declares `dsh.bundle.patch`, npm `dsh-phocinae`) that the family note had been leaving out as an
"other product line" repository, so it carried no row, no "Start here" row and no link at all — the page named it
only as an install command. It now has a row, a "Start here" row and a link from the Phocinae section, which moves
the row count to **95** (93 of the 99 roster + `jevcore` + `dsh-wechat`), leaves **six** exclusions, and takes the
linked PerryLink-owned repositories to **103** and the named ones to **104**. The 99 / 91 / 101 figures are unchanged:
the roster it belongs to did not grow.

**2026-10-26: nine new tools and a full re-derivation.** Nine compliance tools published 2026-10-23
(`dsh-bid-health-check`, `dsh-canteen-retention-check`, `dsh-construction-doc-check`, `dsh-excel-reconcile`,
`dsh-invoice-ledger`, `dsh-payroll-audit`, `dsh-safety-ledger-check`, `dsh-table-ingest`,
`dsh-tender-requirements`) declare `dsh.bundle.patch` and are published with a non-deprecated latest. The
naive scan moves 101 → 110, the roster 99 → 108 and the actively maintained set 91 → 100; the tables gain
ten rows (nine tools plus `dsh-phone-inbox`), 95 → 105. The account now owns 175 non-fork repositories, 121
of which carry a `package.json`, and 110 of those declare the contract. The 53-checker suite is unchanged —
the nine are a separate toolchain table. These figures supersede every earlier line in this section.

**2026-10-31: fifteen public/synthetic demos and a full re-derivation.** Fifteen S1 demo tools published
2026-10-31 (`dsh-ap-three-way`, `dsh-bankrec`, `dsh-docx-redline`, `dsh-einvoice`, `dsh-eval-harness`,
`dsh-freight-audit`, `dsh-ghg`, `dsh-hs-candidate`, `dsh-ifc-qto`, `dsh-legal-clause`, `dsh-legal-intake`,
`dsh-pim-lint`, `dsh-policy-ledger`, `dsh-qms-capa`, `dsh-travel-recon`) declare `dsh.bundle.patch` and are
published with a non-deprecated latest. The naive scan moves 110 → 125, the roster 108 → 123 and the actively
maintained set 100 → 115; the underlying roster gains fifteen rows, 105 → 120, in a new eleventh category
(the page now renders only the eleven category counts). The account now
owns 190 non-fork repositories, 136 of which carry a `package.json`, and 125 of those declare the contract.
The fifteen are public/synthetic, partial and not GA in their own READMEs; they count under the mechanical
membership rule and the page says so, and they are not part of the 53-checker suite. These figures supersede
every earlier line in this section.

**2026-11-08 / 11-09: roster 137 / 126 and outside-roster entries.** The 12 GA tools added on
2026-11-02/03 move the roster to **137** and the active set to **126**; the 24 research npm
packages (five added 2026-11-10), the catalog-only `dsh-translate`, and the outside-roster
`dsh-sherlock` are outside that roster and are covered by the family-coverage figure (**175**)
rather than by 126 / 137.

`Phocinae/*` is the account's other org. Its repos and DSH plugins are **not** counted in the
126 / 137 roster: they are a separate line, mentioned in README § Phocinae. The 497 contains no PR to a
`Phocinae/*` repository (re-checked 2026-10-31), so no external-contribution figure moves.

They are a second workspace on disk (`D:\Projects\dsh-plugins`, disjoint from `D:\Projects\dsh\plugins`)
and carry their own memory file; their maintenance rules, version policy and citation-gate discipline
are recorded there rather than here.

**Reconciled 2026-10-07.** The figure previously drifted: `dsh-kit`'s own repository description said
**41**, its README headline said 42, its family table carried 45 rows, and the per-plugin family tables
said **44** over 45 rows. All of them now derive from one file. `dsh-kit/plugins.txt` then listed **39 npm
specs** — 33 actively maintained plus the 6 frozen, each frozen line carrying a trailing `# 🧊 FROZEN`,
and the 5 retired names documented in the file's header as forbidden. `scripts/check-parity.mjs` derived
33 / 6 / 39 / 42 from that file at the time, fails if a retired package is added back, and fails if a family-table
row's cell count stops matching its header — the defect that had been silently dropping every 🧊 FROZEN
annotation from GitHub's rendering.

---

## 4. Badge row

**The criterion is scope: this is a personal profile, so a badge must describe the account or the
family it maintains, never one repository.** Measured from each badge's own SVG `width`/`height` at
the 20px render height, then partitioned into balanced rows under the cap below.

**Current, re-solved 2026-12-14 for 22 badges in four rows** — every width read from the badge's own
SVG on that date. All 22 answered; the Zenodo DOI badge is no longer on the page.

| Row | px | Badges |
|---|---|---|
| 1 — reach and counters | 712 | stars (90), followers (112), repos (72), upstream merges 1030 (144), credited repos 118 (120), plugins 126 (80), compliance 62 (94) |
| 2 — npm and stack | 768 | npm 242 names (123), npm downloads 30d 496.1k (170), npm provenance 195/242 (160), license (120), node (195) |
| 3 — quality and registry | 642 | dsh host corridor (130), OpenSSF Scorecard (126), Glama (110), certified (132), MCP Registry 4 servers (144) |
| 4 — index, mirror, feeds | 771 | plugin index 185 pages (144), Gitee (101), GitCode (98), dshfind 45.5k+ across 9 (256), Desktop Market source (172) |

The hand-written badges on that date — `upstream merges`, `credited repos`, `plugins`, `compliance`, `npm
names`, `npm downloads 30d`, `npm provenance`, `MCP Registry`, `plugin index`, `dshfind downloads`,
`Gitee` / `GitCode`, `license`, `node` and `dsh host corridor` — each mirror a README site and must move
with it; the rest self-update. The scope rule above still applies to `OpenSSF Scorecard` and `certified`
only as far as their `alt` text says which repository they name.

Re-solved 2026-10-08 for **21 badges in four rows** (historical). Every width below was re-measured from
each badge's own SVG at the 20px render height:

| Row | px | Badges |
|---|---|---|
| 1 — reach | 748 | stars, followers, repos, npm names, npm downloads 30d, plugins, node |
| 2 — quality, licence, registry | 678 | license, OpenSSF Scorecard, Glama, MCP Registry, awesome-dsh-plugin |
| 3 — listings, mirror, toolchain | 781 | DSH Directory, plugin index, DSH Market, Gitee, dsh host corridor |
| 4 — footprint & research | 753 | dshfind aggregate, Desktop Market source, certified, Zenodo DOI |

**Why `node` moved out of row 3.** Adding the `plugin index` badge (144px) to its natural row — the
listings row — took it to 919px, and every other row was already within 75px of the ~800px cap, so
the new badge had nowhere to go without a swap. `node` (138px) is the toolchain badge whose subject
is least tied to the listings, so it moved to row 1 and the listings row landed at 781px. Moving the
new badge itself to row 1 would also have fit (754px) but would have split the four listings across
two rows, which is the grouping a reader actually uses.

Previously, 2026-10-05, **20 badges in four rows (2,808px)**:

| Row | px | Badges |
|---|---|---|
| 1 — reach | 627 | stars, followers, repos, npm names, npm downloads 30d, plugins |
| 2 — quality, licence, registry | 678 | license, OpenSSF Scorecard, Glama, MCP Registry, awesome-dsh-plugin |
| 3 — listings, mirror, toolchain | 750 | DSH Directory, DSH Market, Gitee, dsh host corridor, node |
| 4 — footprint & research | 753 | dshfind aggregate, Desktop Market source, certified, Zenodo DOI |

**No external source may appear twice.** An expansion to 28 badges had violated that: two Glama
badges (one per MCP server) and two dshfind badges (downloads and score for the same repository),
plus four numbers that belonged to a single repository — `forks 2`, `release v0.12.11`,
`last commit` and `contributors 3`, all of them `dsh-auto-review`'s. A reader sees "forks: 2" on a
personal page and cannot tell whose forks those are or why they matter. Eight were removed:

| Removed | Why |
|---|---|
| Glama (dsh-cert-mcp) | same site as the Glama badge kept, second server — a duplicate, not a second fact |
| dshfind downloads, dshfind score | both are `dsh-auto-review`'s; the family aggregate says the same thing at the right scope |
| `forks 2` | one repository's fork count |
| `release v0.12.11` | one repository's version tag |
| `last commit` | one repository's last commit |
| `contributors 3` | one repository's contributor count |
| `dsh-plugin topic` | a global topic with 17,592 repositories; not this account's property |

Two badges are **kept but scoped in their alt text** — OpenSSF Scorecard and `certified` both point
at the flagship `dsh-auto-review`, and their `alt` now says so, so the badge cannot be read as an
account-wide claim. They are the family's only external quality signal and its own certification
programme, and both were in the original 17.

**The sizing rule is a cap, not a target.** An earlier solve packed five rows and let the widest
reach 836px; that exceeded the ~811px which earlier editions had already proven renders as one row,
so the last badge on it wrapped and was **stranded alone on the following line**. Keep every row at
or under ~800px. The two surfaces are not the same width — the file view is ~888px and the profile
column, which is the one that matters, is narrower — so solve against the narrower one. A row that
is merely "balanced" is not enough: balance is exactly what produced the 836px row.

**Hand-written values** (each mirrors a README site and must move with it):

| Badge | Value | Mirrors |
|---|---|---|
| upstream merges | 1030 | "Upstream" |
| credited repos | 118 | "Upstream" |
| plugins | 126 | the intro sentence |
| compliance | 62 | the 53-checker suite plus the nine 2026-10-23 tools (the fifteen 2026-10-31 demos are not counted here) |
| npm names | 242 | "Where the plugins live" |
| npm downloads 30d | 496.1k | "Where the plugins live" (496,144 over 2026-11-14..2026-12-13; all 242 names have a complete series) |
| npm provenance | 195/242 | "Where the plugins live" (195 any / 189 latest / 47 none) |
| MCP Registry | 4 servers | "Where the plugins live" |
| plugin index | 185 pages | "Where the plugins live" (186 `docs/**/*.html` in `dsh-plugins` minus the root `docs/index.html`; sitemap 114 besides root) |
| DSH Desktop Market source | (no number) | the catalog URL — reached over jsDelivr, see the reachability note in §4 |
| Gitee / GitCode mirror | (no number) | the mirror claim (a count would drift with every new repo) |
| dsh host corridor | ≥0.2.2-0 <0.3.0 | `dsh-mcp-panel/package.json` `engines.dsh` (read 2026-12-14) |
| node | ^24.22.3 \|\| >=26.13.1 | the linked `dsh-mcp-panel` manifest's `engines.node` (`^24.22.3 \|\| >=26.13.1`, read 2026-12-14) |
| license | Apache-2.0 | the `LICENSE` file |
| dshfind aggregate | 45,500+ over the 9 repositories that carry a badge, of 36 listed | "Where the plugins live"; tier counts stated there |

Live badges (stars, followers, repos, OpenSSF Scorecard, Glama, certified) need no
maintenance; the counters, aggregates and third-party listing badges above are hand-written.

Three candidates were probed and **not** included, with reasons: a GitHub Sponsors badge
(`.github/FUNDING.yml` is `github: [PerryLink]`, but the badge renders the sponsor count, which is
0 — a counter that reads as a negative is not recognition), and badges for the other DSH
directories this account is listed in (`0xsline`, `walkinglabs`, `AdamPlatin123`, `dsh-suite` and
`deepseek1024.com` all return 404 or HTML for a badge path — they publish none).

Rules that still hold:

- The shields.io badges use the default `flat` style, matching the family. The Gitee red `c71d23`
  and npm `cb3837` are the sources' own.
- **Do not append a badge to a row.** Adding one changes the total and loses the partition; re-solve
  it and re-measure the widths.
- Do not reuse the widths above after a label change — a single label edit shifts a row.
- The rows are **one `<p>`, not three**, joined by `<br>`: three separate `<p>` blocks each pay
  GitHub's 16px paragraph margin, and a 20px image also shows the font's descent under the text
  baseline. Measured ink-to-ink on the live profile: 21px with three `<p>`, 5px with one.
- The profile renders the README at 14px/21px while the file view uses 16px/24px, so anything tied
  to the line box lands differently on each surface. `align="top"` measured 1px on the profile
  against 4px in the file view and was left off. **Re-measure both surfaces before touching this.**
- The counts, aggregates and third-party listing badges above have no live source and must be updated by
  hand; the star/follower/repo/OpenSSF/Glama/certified badges update themselves.

### Reachability, measured 2026-10-08

A link on this page is only worth its URL if the reader can open it. Most of this project's audience
is in mainland China, where some hosts are interfered with, so the host matters as much as the path:

| Host | Result | Note |
|---|---|---|
| `perrylink-dsh-catalog.perrylink.workers.dev` | **HTTP 000, repeatedly** | DNS resolves to Meta ranges (`66.220.147.11`, `2a03:2880:…:face:b00c:…`), which `*.workers.dev` cannot legitimately be. Interference, not an outage. Replaced by the jsDelivr URL below. |
| `cdn.jsdelivr.net/gh/<owner>/<repo>@<ref>/<path>` | **HTTP 200** | Now carries the catalog source. Has mainland nodes. **Prefer this for any GitHub-hosted file a reader must fetch.** |
| `raw.githubusercontent.com` | **HTTP 200, 6 of 6** | ✅ Reachable. An earlier `HTTP 000` on one request was transient, **not** a block — do not act on a single failure here. |
| `cdn.statically.io` | HTTP 000 | Do not use. |

**Rule:** test a host with repeated requests before concluding it is blocked. One failure is noise;
the `workers.dev` verdict rests on repeated failures plus the DNS evidence, and the
`raw.githubusercontent.com` verdict was corrected the same way after a single failure misled a
first reading.

---

## 5. Round rule

Rounds are **narrative only** — no snapshot or counter lines. Live counts belong to the badge row
and to "Where the plugins live", and per-edition copies go stale.

- A round is a **dated snapshot**. Its counters are that round's, not the page's. **Never "fix" an
  old round's numbers when a later round moves them** — the correction belongs to the later round.
  That is the entire purpose of the rule, and it is what lets dated contradictions coexist on the
  page without either being a lie.
- Rounds live in [`CHANGELOG.md`](CHANGELOG.md). The README links to it and carries no round text.
- Long-lived references — security advisories, and anything else expected to outlive a round —
  belong in the README's Upstream section, not in a round. The GHSA advisory is the worked example.
- **Write date-stamped phrasing, never current-tense phrasing, for anything that moves.** "One is
  open there" rotted within four minutes on 2026-10-04; "as of `<date>`, one was open" cannot.
- **Never commit a whole-file replacement built from a copy you did not re-fetch.** On 2026-10-08 a
  `README.md` written from a pre-raise copy reverted every family figure that the same day's raise had
  moved and deleted the whole 53-checker section, while this file and `CHANGELOG.md` kept the new
  values — so for two hours the page contradicted its own value table. Edit the file you just fetched,
  and write through the Git Data API with a **blob-sha precondition** on every file plus a non-forced
  ref update, so a race aborts the write instead of silently reverting whatever landed in between.

---

## 6. Prose rules

The 2026-10-05 audit measured the page at **337 lines / ~4,300 visible English words / 297 links /
89 table rows**, against a median among 29 well-known maintainer profile READMEs of **26 lines /
125 words / 0 table rows** — 34× the median word count and longer than the largest README in that
sample. The restructure targets roughly 150 lines and a 6–7 minute read.

- Keep the visible page short; **fold, do not delete**. `<details>` is GitHub's only built-in length
  control and is [officially recommended for profile READMEs](https://github.blog/developer-skills/github/5-tips-for-making-your-github-profile-page-accessible/).
- Every figure keeps its **date stamp**. Removing the date turns "measured" into "claimed".
- Keep the **floor and rounding disclaimers** (npm download series has zero-value days; dshfind
  reports rounded tiers). Writing a floor as an exact count is a false claim.
- Split sentences before adding words: the audit found a median sentence of 37 words and five over
  100. One sentence carried nine separate claims.
- Prefer the measured figure over the adjective. "Widely used" is not a measurement.
