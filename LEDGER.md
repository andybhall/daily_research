# LEDGER

The single source of truth for the Daily Dataset Hunt. **Every run reads this file
first.** A candidate that matches anything in **Found** or **Rejected** is dead on
arrival — do not surface it, do not re-litigate it.

- **Status values:** `seed` (surfaced in prior sessions, seeded here so the daily
  run never re-proposes it) · `new` (surfaced by a daily run, un-triaged) ·
  `spec'd` (promoted, has a project spec) · `building` · `published`.
- **Layers:** `information` · `representation` · `governance` (see the agenda at the
  bottom).
- Append-only in spirit: entries move status but are not deleted, so collisions
  stay detectable forever.

---

## Found

| Dataset | URL | Layer | Status |
|---------|-----|-------|--------|
| Congress Press / Derek Willis scrapers (congressional press releases, 26 yrs, ~675k releases) | https://github.com/dwillis/congress-press | information | seed |
| DCInbox — official congressional e-newsletters (~90k+ mailings since 2009) | https://www.dcinbox.com/ | information | seed |
| Princeton Corpus of Political Emails (300k+ emails, 2020 cycle) | https://electionemails2020.org/ | information | seed |
| FEC individual disbursements (bulk + API) | https://www.fec.gov/data/disbursements/ | representation | seed |
| Meta Ad Library (political & issue ads, with API) | https://www.facebook.com/ads/library/ | information | seed |
| Google Ads Transparency Center | https://adstransparency.google.com/ | information | seed |
| LocalView — local government meeting videos + transcripts (~140k videos) | https://localview.net/ | representation | seed |
| Legistar — municipal legislation / agendas / votes (Granicus API) | https://webapi.legistar.com/ | governance | seed |
| IRS Form 990 filings (nonprofits) via ProPublica Nonprofit Explorer | https://projects.propublica.org/nonprofits/ | governance | seed |
| Congressional hearing witnesses | https://www.congress.gov/committees | governance | seed |
| Regulations.gov — public comments on federal rulemaking (API) | https://www.regulations.gov/ | governance | seed |
| CourtListener / RECAP — federal dockets & opinions (API) | https://www.courtlistener.com/ | governance | seed |
| Glassdoor — employer reviews | https://www.glassdoor.com/ | information | seed |
| Blind — anonymous verified-employee posts | https://www.teamblind.com/ | information | seed |
| Wayback Machine — policy-page / ToS diffs over time | https://web.archive.org/ | information | seed |
| Kalshi — regulated event/prediction markets | https://kalshi.com/ | governance | seed |
| Polymarket — prediction markets | https://polymarket.com/ | governance | seed |
| Snapshot — off-chain DAO governance votes (GraphQL) | https://snapshot.org/ | governance | seed |
| Tally — on-chain DAO governance & proposals | https://www.tally.xyz/ | governance | seed |
| OpenRouter — LLM usage rankings / model marketplace | https://openrouter.ai/rankings | information | seed |
| LMArena (Chatbot Arena) — pairwise model preference battles | https://lmarena.ai/ | information | seed |
| Indian Parliament raw proceedings — Lok Sabha + Rajya Sabha questions/debates/mentions, all MPs → 31 Dec 2025 | https://zenodo.org/records/18146342 | representation | new |
| C-QUERI — congressional hearing questions/exchanges/responses (paired Q→A) | https://arxiv.org/abs/2509.21548 | governance | new |
| American local government elections DB (de Benedictis-Kessner et al.; ~78k candidates, 1989–2021) | https://www.nature.com/articles/s41597-023-02792-x | representation | new |
| Malaysian Election Corpus (MECo), 1955–2025 | https://arxiv.org/pdf/2505.06564 | representation | new |
| EU "Have Your Say" public-consultation full-text corpus (all input to EU legislation + attachments, through May 2025) | https://zenodo.org/records/15864330 | governance | new |
| Mexican municipal-elections precinct-level database (1994–2019; 456k precinct returns, 15.6k elections) | https://www.nature.com/articles/s41597-025-04918-9 | representation | new |
| Opioid Industry Documents Archive (OIDA) — millions of discovery-disgorged internal corporate documents; bulk-open on AWS | https://registry.opendata.aws/oida/ | governance | new |
| DataJud — Brazil CNJ National Judiciary Database (case metadata + docket movements, all courts, public API) | https://datajud-wiki.cnj.jus.br/api-publica/ | governance | new |
| FARA foreign-agent filings (registrants × foreign principals, 1942→2026; bulk CSV/XML + API) | https://efile.fara.gov/api | information | new |
| India electoral bonds — SBI/ECI disclosure (company→party donations, 22,217 bonds, Apr 2019–Feb 2024) | https://www.kaggle.com/datasets/shaundanielll/electoral-bond-data-state-bank-of-india | representation | new |
| GAO bid-protest decisions (firms contesting federal contract awards; 1,000+/yr) | https://www.gao.gov/legal/bid-protests/search | governance | new |
| IRS 527 / Form 8872 — political-org contributions & expenditures (weekly bulk since 2000) | https://www.irs.gov/charities-non-profits/political-organizations/political-organization-filing-and-disclosure | representation | new |
| World Bank debarment list + Contract Awards (FY2017+) — sanctioned firms + procurement awards | https://www.worldbank.org/en/projects-operations/procurement/debarred-firms | governance | new |
| Snap Political & Advocacy Ads Library — political ad creative + spend + impressions + 20 targeting fields (yearly bulk since 2018) | https://www.snap.com/political-ads | information | new |
| FCC OPIF Political Files — broadcast/cable political ad-buy filings (per station, ongoing; search API) | https://www.fcc.gov/search/api | information | new |
| TikTok Commercial Content Library — DSA-mandated paid-ad creative + targeting + impressions (gated research API) | https://developers.tiktok.com/products/commercial-content-api | information | new |
| Hugging Face Hub metadata exhaust — models/datasets/Spaces: downloads, likes, licenses, authors, timestamps (public API) | https://huggingface.co/docs/hub/en/api | information | new |
| DSA Transparency Database — content-moderation statements of reasons (700+ platforms, automated-decision flags; daily bulk) | https://transparency.dsa.ec.europa.eu/explore-data/download | governance | new |
| X Community Notes public data — crowd notes + ratings, bridging-ranked, LLM "AI Note Writers" (daily bulk since 2021) | https://github.com/twitter/communitynotes | information | new |
| US Federal Agency AI Use Case Inventory — mandated annual inventory of government AI systems (1.7k→3.6k cases; consolidated CSV) | https://github.com/ombegov/2025-Federal-Agency-AI-Use-Case-Inventory | governance | new |
| Netherlands Algorithm Register — public register of government algorithms/high-risk AI (~1,533; open-source platform) | https://algoritmes.overheid.nl/en | governance | new |
| UK Algorithmic Transparency Recording Standard (ATRS) — mandatory public-sector algorithm-use records | https://www.gov.uk/government/collections/algorithmic-transparency-recording-standard-hub | governance | new |
| L1B3RT4S — hobbyist LLM-jailbreak hoard, one file per AI vendor, 22 months of git history (elder-plinius) | https://github.com/elder-plinius/L1B3RT4S | governance | new |
| Civitai community model archive — Stable-Diffusion checkpoints/LoRAs: downloads, licenses, base-model lineage, poi flag, tips (API) | https://civitai.com/api/v1/models | information | new |
| Pixiv AI-generated artwork archive — user-tagged AI art on a hobbyist platform (~15.2M works, 16.2% AI-tagged; auth API) | https://arxiv.org/pdf/2402.18463 | information | new |
| AI shareholder resolutions & proxy voting — corporate-governance-of-AI proposals + votes (EDGAR DEF 14A + Form N-PX) | https://efts.sec.gov/LATEST/search-index?q=%22artificial+intelligence%22&forms=DEF+14A | governance | new |
| Manifold Markets AI questions — play-money prediction market on AI/AGI (open API + bulk dumps since 2021) | https://docs.manifold.markets/api | information | new |
| Metaculus AI questions — reputation-stakes forecasts on AI progress/governance (open API) | https://www.metaculus.com/api/ | information | new |
| Political Deepfakes Incident Database (PDID) — coded political deepfakes/cheapfakes, 2018→present (~939 img + 502 vid; GRAIL Lab) | https://www.grail-lab.org/project/political-deepfakes-incident-database | information | new |
| Gen-Review — parallel human/AI peer-review corpus, ICLR-era (Harvard Dataverse, CC-BY, 1.6GB) | https://doi.org/10.7910/DVN/PYDPEZ | governance | new |
| Human–AI political conversations — political subset (~3.9%) of real human-LLM chat corpora | https://arxiv.org/abs/2607.00551 | information | new |
| AI Hallucination Cases Database (Charlotin) — court decisions worldwide citing AI-fabricated citations (1,934+; daily CSV) | https://www.damiencharlotin.com/hallucinations/ | governance | new |
| AI copyright/IP litigation dockets — 70+ infringement suits vs AI companies (case trackers + PACER/RECAP) | https://www.mishcon.com/generative-ai-intellectual-property-cases-and-policy-tracker | governance | new |
| Judicial AI standing orders — 300+ judges' AI-disclosure/certification requirements (RAILS/tracker) | https://trace.law/kb/court-ai-disclosure-orders | governance | new |
| US federal AI procurement (USASpending AI slice) — agency×vendor×year AI-contract obligations (free API) | https://api.usaspending.gov/ | governance | new |
| AI lobbying disclosures (LDA) — quarterly filings on "artificial intelligence" issues (Senate/House bulk) | https://lda.senate.gov/api/ | governance | new |
| AI-safety / AI-policy philanthropy — Open Philanthropy/Coefficient Giving AI-risk grants database | https://www.openphilanthropy.org/grants/ | governance | new |
| Talk2AI — longitudinal human–AI persuasive conversations (3,080 convos, 770 people × 4 weekly sessions; GitHub) | https://arxiv.org/abs/2604.04354 | information | new |
| The Levers of Political Persuasion (Science 2025) — 19 LLMs × 707 political issues, 76,977 responses, 466k fact-checked claims | https://www.science.org/doi/10.1126/science.aea3884 | information | new |
| AI election-information audits — how AI assistants answer voter questions (States United/Reuters Inst./CDT; model×question×time) | https://statesunited.org/resources/ai-and-elections/ | information | new |
| SpeechMap.ai — AI refusal/compliance on controversial political speech (375 models, 795k responses, 2023→2026) | https://speechmap.ai/ | governance | new |
| Leaked system-prompt archives — hobbyist hoard of frontier-AI system prompts, 20+ vendors, version panel 2022→2026 | https://leaked-system-prompts.com/ | governance | new |
| TrackingAI.org — LLM political-bias tracker over time (Political Compass per model; Maxim Lott) | https://www.trackingai.org/home | information | new |
| China CAC generative-AI / algorithm registry — mandatory filings for all public gen-AI services (5,800+ entries; reg#/company/province/B2B-B2C) | https://beian.cac.gov.cn/ | governance | new |
| European public-sector AI registers beyond NL — Germany (1,305 AI projects), France public-algorithm repos, EU JRC Public Sector Tech DB | https://wp.oecd.ai/app/uploads/2025/05/algorithmic-transparency-in-the-public-sector.pdf | governance | new |
| India AI-in-elections — genAI campaign content (~$50M, ~40 campaigns) + Shakti fact-check collective, 2024 general election | https://www.techpolicy.press/indias-experiments-with-ai-in-the-2024-elections-the-good-the-bad-the-inbetween/ | information | new |
| Union AI provisions & NLRB AI filings — collectively-bargained AI rules (NewsGuild ~85-90; WGA/SAG-AFTRA/ILA) + labor-board disputes | https://allwork.space/2026/08/union-bargaining-tables-are-writing-americas-workplace-ai-rules | representation | new |
| NYC Local Law 144 AEDT bias audits — mandated algorithmic-hiring bias audits (selection rates/impact ratios); ACLU tracker | https://github.com/aclu-national/tracking-ll144-bias-audits | governance | new |
| Worker Info Exchange — gig-worker algorithmic-management data via 500+ subject access requests (Uber/Deliveroo/Amazon Flex…) | https://www.workerinfoexchange.org/ | governance | new |
| Corporate AI-risk disclosures (10-K, EDGAR) — firms naming AI as material risk (445→3,324/yr, 2019→2025; company×year panel) | https://efts.sec.gov/LATEST/search-index?q=%22artificial+intelligence%22&forms=10-K | governance | new |
| AI agents as autonomous market actors — AI trading agents on prediction markets (Polystrat/Olas) + ai16z AI-run fund | https://www.coindesk.com/tech/2026/03/15/ai-agents-are-quietly-rewriting-prediction-market-trading | governance | new |
| Bittensor dTAO on-chain AI-governance — subnet alpha-token markets + validator Senate votes (AI-native DAO governance) | https://bittensor.ai/subnets | governance | new |
| Deepfakes in the 2025 Canadian Election — in-the-wild AI-image measurement, X/Bluesky/Reddit (187,778 posts; 5.9% deepfakes) + OpenFake detector | https://arxiv.org/abs/2512.13915 | information | new |
| AI-powered influence operations (platform threat-report corpus) — OpenAI/Meta/Google reports on covert AI propaganda (20+ ops since 2025) | https://openai.com/index/disrupting-deceptive-uses-of-ai-by-covert-influence-operations/ | information | new |
| Ads inside AI answers — ChatGPT ads (Feb 2026, ~$100M annualized) + Google AI Mode/AI Overview ads (AI-native persuasion medium) | https://www.visiblie.com/blog/chatgpt-ads-marketing | information | new |
| Meta "AI Info"-labeled political ads — AI-generated-creative subset of the Ad Library (self-disclosure + auto-detection since Jun 2026) | https://transparency.meta.com/policies/ad-standards/SIEP-advertising/SIEP/ | information | new |
| MCP (Model Context Protocol) server registries — the AI-agent tool layer, version-stamped (official registry ~9,652 servers; open API) | https://registry.modelcontextprotocol.io/ | governance | new |
| AI Agent Marketplace Index (DeepNLP, Hugging Face) — agent metadata + monthly web-performance metrics (rankings, stars, arXiv refs) | https://huggingface.co/datasets/DeepNLP/AI-Agent-Marketplace-Legal-Law-Agent | information | new |
| AI-provider Usage-Policy / AUP change tracking — how AI cos revise permissible use over time (Anthropic/OpenAI; via Wayback + policy pages) | https://privacy.claude.com/en/articles/9301722-updates-to-our-acceptable-use-policy-now-usage-policy-consumer-terms-of-service-and-privacy-policy | governance | new |
| State AI legislation corpus (NCSL AI Legislation Database) — state AI bills/laws, topic-tagged (1,208 bills/145 laws 2025; 1,561/84 by mid-2026) | https://www.ncsl.org/financial-services/artificial-intelligence-legislation-database | governance | new |
| Federal Register AI rulemaking — executive AI rules/proposed-rules/EOs/notices (open API; 57→309→182→224 docs/yr 2019-2026) | https://www.federalregister.gov/developers/documentation/api/v1 | governance | new |
| Congressional AI hearings corpus — 28+ AI hearings + Schumer AI Insight Forums (transcripts/witnesses) | https://progresschamber.org/insights/we-used-ai-to-analyze-congressional-hearings-on-ai-heres-what-we-learned/ | governance | new |
| WikiProject AI Cleanup — volunteer catalog of AI-generated content polluting Wikipedia (flagged articles + AI "tells"; MediaWiki API) | https://en.wikipedia.org/wiki/Wikipedia:WikiProject_AI_Cleanup | information | new |
| EU AI-lobbying / Big Tech influence on the AI Act — Transparency Register + Commission meeting records (€151M spend; AI = #1 lobbied file) | https://www.integritywatch.eu/ecmeetings.php | governance | new |
| OECD.AI national AI policy database — 900+ national AI policies/initiatives across 80+ jurisdictions (live comparative panel) | https://oecd.ai/en/dashboards/national | governance | new |
| EU GPAI Code of Practice signatories — who signed/refused the EU voluntary GP-AI code (26 signed by Aug 2025; Meta refused; xAI partial) | https://digital-strategy.ec.europa.eu/en/policies/signatory-taskforce-gpai-code-practice | governance | new |
| LLM Election Data 2024 (Cen et al., MIT) — 8 LLMs × ~600 US-election questions, near-daily Jul–Nov 2024 (91,998 question-runs, 112 snapshots/question, partisan-steering panel) | https://huggingface.co/datasets/sarahcen/llm-election-data-2024 | information | new |
| Algorithmic Contestability Cases Database (Stewart, FAccT'26) — 168 coded lawsuits/regulatory actions over automated decisions (hiring/credit/CJ/benefits/housing/health), 2012–2025; dockets + outcomes + algorithm_type; CC-BY | https://zenodo.org/records/18340254 | governance | new |
| DAIL — Database of AI Litigation (GW Ethical Tech Initiative) — living tracker of ~260 AI-litigation cases from complaint forward (algorithmic hiring/credit/sentencing + generative-AI + companion liability) | https://etidail.com/ | governance | new |
| S.T.O.P. BIPA Litigation Tracker — 182 Illinois biometric-privacy suits, 51 facial-geometry/facial-recognition (Excel + PDF download) | https://www.stopspying.org/bipa-litigation-tracker | governance | new |
| Leading the Future — AI-industry super PAC campaign finance (FEC C00916114 + Think Big / American Mission PAC network; $75.8M receipts 2026 cycle, ~20 itemized donors dominated by a16z + OpenAI figures) | https://www.fec.gov/data/committee/C00916114/ | representation | new |
| Good Jobs First data-center subsidy tracker — 251 AI/data-center subsidy awards, 16 states, 2020–2026 (up to $8.2B Amazon/Indiana); Subsidy Tracker fields company/state/year/value/program | https://goodjobsfirst.org/subsidy-tracker/ | governance | new |
| AI model-card safety disclosures (Hugging Face) — governance CONTENT of model-card READMEs (risk/safety/intended-use/training-data sections) as a longitudinal disclosure panel; distinct from HF popularity metadata (08-12). Probe: top-60 models, 60% eval vs 3% safety sections | https://huggingface.co/api/models | governance | new |
| Canada Algorithmic Impact Assessment (AIA) registry — 30 published, scored risk questionnaires (~79 coded fields each) for federal automated-decision systems, 2020→2026; open CKAN/JSON; concentrated in immigration/benefits/border | https://open.canada.ca/data/en/dataset?q=algorithmic+impact+assessment | governance | new |
| AI-attributed layoffs (corporate self-disclosures) — companies tying job cuts to AI/automation on the record (Challenger: 101,743 US cuts through 6/2026, #1 reason 4 mos; DisplaceIndex: 377k/57 cos); buildable from SEC 8-Ks / earnings calls / WARN | https://displaceindex.com/trends/ai-layoffs-tracker/ | governance | new |
| Board AI-oversight & director-AI-expertise disclosures (DEF 14A) — corporate-governance-STRUCTURE leg of AI accountability; EDGAR FTS "oversight of artificial intelligence" 0→57 (2022→2026); distinct from 08-17 resolutions/votes and 08-27 10-K risk | https://efts.sec.gov/LATEST/search-index?q=%22oversight+of+artificial+intelligence%22&forms=DEF+14A | governance | new |
| "@Grok is this true?" LLM fact-checking requests on X — organic user requests for AI fact-checks (Grok/Perplexity), ~1.4–1.7M Feb–Sep 2025 (7.6% of bot interactions; partisan asymmetry; Grok↔Community-Notes decline); Renault/Rand/Mosleh (OSF); raw X data not openly redistributable | https://osf.io/preprints/psyarxiv/85quw_v1 | information | new |
| In re ChatGPT Product Liability Cases (JCCP 5431) — first coordinated AI-chatbot-harm mass tort; 23 cases (12 wrongful-death/suicide, 11 psych-injury) vs OpenAI/Altman + Microsoft, 4 CA counties; SF Superior Court ref CJC25005431 | https://reason.com/wp-content/uploads/2026/06/chatgpt-product-liability-cases-coordination.pdf | governance | new |
| AI-litigation discovery documents (NYT/Authors Guild v OpenAI, 1:25-md-03143 SDNY) — internal AI-company records disgorged in copyright discovery (78M-convo copyright-eval DB; Project Giraffe; destroyed Books1/Books2); mostly sealed/redacted | https://www.courtlistener.com/docket/69879510/in-re-openai-inc-copyright-infringement-litigation/ | governance | new |
| GAO federal-AI oversight recommendations — GAO's status-tracked AI audit recommendations to agencies (Open/Closed-Implemented/Not); ~50 AI products since 2018; flagship 35 recs/19 agencies (17 impl/15 open/3 not); Recommendations Database | https://www.gao.gov/reports-testimonies/recommendations-database | governance | new |
| Decensored / "abliterated" open-model ecosystem (Hugging Face) — hobbyist-published guardrail-removed open models; >1,000 models, ~38M downloads (top-500×2 deduped=963); top publishers HauhauCS/DavidAU/huihui-ai/mradermacher; Heretic tool | https://huggingface.co/models?search=abliterated | governance | new |
| Brazilian electoral deepfake jurisprudence corpus (Zenodo 22013413) — 129 coded TSE/TRE decisions, resolutions & laws on election deepfakes, 2023–2026 (47 judicial precedents; themes deepfake/free-speech/satire); non-US, Portuguese; CC-BY | https://zenodo.org/records/22013413 | governance | new |
| AI/ML H-1B labor market (DOL OFLC LCA disclosure data) — AI-talent import as regulatory exhaust; FY2025 7,536 AI/ML filings (+168% since FY2020), $277K avg (+131% premium), concentrated Amazon/Apple/Microsoft + CA/WA; bulk .xlsx FY2008-2025 (employer×role×wage×worksite) | https://www.dol.gov/agencies/eta/foreign-labor/performance | governance | new |
| Public comments on federal AI rulemakings (regulations.gov API) — open longitudinal panel of who contests U.S. AI governance; Copyright Office AI NOI (COLC-2023-0006) = 10,371 comments (verified live) vs NIST AI EO RFI 214 / OMB M-24-10 196; AI-generated mass comments now distorting the channel (GAO Jul 2026); docket×commenter×org×position×date | https://www.regulations.gov | governance | new |
| Bangladesh AI political-misinformation fact-check register (Mendeley h864gr3dyt) — 122 coded verified fact-checks of AI-generated/edited election misinformation, Jan 2025–Feb 2026, from 5 Bengali fact-checkers (Rumor Scanner 110 / Dismislab 6 / FactWatch 4 / BOOM 1 / Ajker Patrika 1); coded by synthetic-media format × narrative frame × audit status; CC-BY; non-US counterpart to PDID/Brazil/Canada | https://data.mendeley.com/datasets/h864gr3dyt/1 | information | new |
| Voter Prompts — real voters' AI conversations about the 2026 midterms (Helgason/Linker/Gurudevan, Yale SOM; HF bahelgason/voter-prompts) — ~2,268 coded chats from 2,430 voters in 35 Senate-race states who used ChatGPT/Claude/Gemini/Grok inside a survey to decide their vote (Oct 2026, preregistered); demand side of AI-in-elections; candidate-rec rates diverge by model (post-disclosure ChatGPT 79/Grok 66/Gemini 53/Claude 40); released 3 Nov 2026 | https://www.bahelgason.com/voter-prompts/ | representation | new |
| AI & algorithmic-management clauses in CBAs (WageIndicator / UNI Europa / FES) — coded cross-national record of what labor bargains for on workplace AI; 3,600+ CBAs across 76 countries since 2011; clauses on data protection/monitoring/algorithmic mgmt/human oversight/training; 2024 survey (148 affiliates/32 countries) 20% have AI clauses, 42% negotiating; CESSDA-archived. Deposited intl. counterpart to the 08-26 US union-AI find | https://www.uni-europa.org/news/a-database-of-ai-and-algorithmic-management-in-collective-bargaining-agreements/ | representation | new |
| World Bank AI Procurement Contracts (dataset 0067129) — global open panel of government AI-buying: 17,685 AI-related contracts (of ~6.1M LLM-classified) from EU TED + World Bank + Open Contracting, notice dates 2003–2025; fields incl. bid_title + task/tool_category/autonomy/income_group; 1,342 country codes, 102 countries ≥20 contracts; top functions Predictive Analytics 5,512 / Remote Sensing 2,099 / Surveillance & Biometric 1,159; CC-BY xlsx + DDH API; built for WDR-2026 (used for 2 figures only; row-level panel unclaimed). Cross-national counterpart to the US-only USASpending AI slice (08-20). NB classifier model=deepseek in file despite catalog's GPT-5 claim | https://datacatalog.worldbank.org/search/dataset/0067129/ai-procurement-contracts | governance | new |

<!-- Found delta 2026-08-08 (frontier 10): 4 added (sandboxed pass) + 2 added (open-egress re-run) -->
<!-- Found delta 2026-08-09 (frontier 1): 2 added -->
<!-- Found delta 2026-08-10 (frontier 2): 5 added -->
<!-- Found delta 2026-08-11 (frontier 3): 3 added -->
<!-- Found delta 2026-08-12 (frontier 4, AI-focus): 3 added -->
<!-- Found delta 2026-08-13 (frontier 5, AI-focus): 3 added -->
<!-- Found delta 2026-08-14 (frontier 6, AI-focus): 3 added -->
<!-- Found delta 2026-08-17 (frontier 9, AI-focus): 3 added -->
<!-- Found delta 2026-08-18 (frontier 10, AI-focus): 3 added -->
<!-- Found delta 2026-08-19 (frontier 1, AI-focus): 3 added -->
<!-- Found delta 2026-08-20 (frontier 2, AI-focus): 3 added -->
<!-- Found delta 2026-08-21 (frontier 3, AI-focus): 3 added -->
<!-- Found delta 2026-08-24 (frontier 6, AI-focus): 3 added -->
<!-- Found delta 2026-08-25 (frontier 7, AI-focus): 3 added -->
<!-- Found delta 2026-08-26 (frontier 8, AI-focus): 3 added -->
<!-- Found delta 2026-08-27 (frontier 9, AI-focus): 3 added -->
<!-- Found delta 2026-08-28 (frontier 10, AI-focus): 1 added (thin day) -->
<!-- Found delta 2026-08-31 (frontier 3, AI-focus): 3 added -->
<!-- Found delta 2026-09-01 (frontier 4, AI-focus): 3 added -->
<!-- Found delta 2026-09-02 (frontier 5, AI-focus): 3 added -->
<!-- Found delta 2026-09-03 (frontier 6, AI-focus): 1 added (leaner day) -->
<!-- Found delta 2026-09-04 (frontier 7, AI-focus): 3 added -->
<!-- Found delta 2026-09-07 (frontier 10, AI-focus): 1 added (lean day, well-mined frontier) -->
<!-- Found delta 2026-09-08 (frontier 1, AI-focus): 3 added -->
<!-- Found delta 2026-09-09 (frontier 2, AI-focus): 2 added -->
<!-- Found delta 2026-09-10 (frontier 3, AI-focus): 0 added (null day — frontier mined out) -->
<!-- Found delta 2026-09-11 (frontier 4, AI-focus): 1 added -->
<!-- Found delta 2026-09-14 (frontier 7, AI-focus): 1 added -->
<!-- Found delta 2026-09-15 (frontier 8, AI-focus): 1 added -->
<!-- Found delta 2026-09-16 (frontier 9, AI-focus): 1 added -->
<!-- Found delta 2026-09-17 (frontier 10, AI-focus): 1 added -->
<!-- Found delta 2026-09-18 (frontier 1, AI-focus): 2 added -->
<!-- Found delta 2026-09-21 (frontier 4, AI-focus): 0 added (null day — fresh objects off-agenda or unreleased) -->
<!-- Found delta 2026-09-22 (frontier 5, AI-focus): 1 added -->
<!-- Found delta 2026-09-23 (frontier 6, AI-focus): 1 added -->
<!-- Found delta 2026-09-24 (frontier 7, AI-focus): 1 added -->
<!-- Found delta 2026-09-25 (frontier 8, AI-focus): 1 added -->
<!-- Found delta 2026-09-28 (frontier 1, AI-focus): 0 added (null day — frontier mined out) -->
<!-- Found delta 2026-09-29 (frontier 2, AI-focus): 0 added (null day — frontier mined out) -->
<!-- Found delta 2026-09-30 (frontier 3, AI-focus): 0 added (null day — frontier mined out) -->
<!-- Found delta 2026-10-01 (frontier 4, AI-focus): 0 added (null day — frontier mined out) -->
<!-- Found delta 2026-10-02 (frontier 5, AI-focus): 1 added -->
<!-- Found delta 2026-10-05 (frontier 8, AI-focus): 1 added -->
<!-- Found delta 2026-10-06 (frontier 9, AI-focus): 0 added (null day — frontier mined out + 14a-8 being rescinded) -->
<!-- Found delta 2026-10-07 (frontier 10, AI-focus): 0 added (null day — trawl yielded only constructed/claimed/curated/restricted deposits) -->
<!-- Found delta 2026-10-08 (frontier 1, AI-focus): 0 added (null day — frontier mined out; only commercial trackers / paywalled / already-logged / shrinking FTC set) -->
<!-- Found delta 2026-10-09 (frontier 2, AI-focus): 0 added (null day — AI-money story mined; FEC data maximally claimed + other-half of 09-09 find) -->
<!-- Found delta 2026-10-12 (frontier 5, AI-focus): 0 added (null day — rich institutional-record objects logged; remaining corners unreleased/thin/dispersed) -->
<!-- Found delta 2026-10-13 (frontier 6, AI-focus): 0 added (null day — strong hobbyist AI hoards logged; best fresh candidate collides with TrackingAI) -->
<!-- Found delta 2026-10-14 (frontier 7, AI-focus): 0 added (null day — EU high-risk DB delayed to 2027; other registers pre-existing; India enforcement aggregates-only) -->
<!-- Found delta 2026-10-15 (frontier 8, AI-focus): 0 added (null day — on-agenda AI-labor objects logged; WARN AI fields return zero; data-worker organizing not a dataset) -->
<!-- Found delta 2026-10-16 (frontier 9, AI-focus): 0 added (null day — frontier mined + already null 10-06; DAO AI-voting has no dataset; AI proposals are an 08-17 refresh) -->
<!-- Found delta 2026-10-19 (frontier 2, AI-focus): 0 added (null day — money trails comprehensively logged; federal AI grants science-policy-leaning/mined/messy) -->
<!-- Found delta 2026-10-20 (frontier 3, AI-focus): 0 added (null day — persuasion-text AI corners logged; email-AI analysis unreleased; robocalls/ads no open corpus) -->
<!-- Found delta 2026-10-21 (frontier 4, AI-focus): 0 added (null day — platform corners logged; robots.txt deposited version is famous 2024 DPI; AI-search citation audits overlap 08-21) -->
<!-- Found delta 2026-10-22 (frontier 5, AI-focus): 0 added (null day — rich federal records logged; gov-AI-chatbot-logs FOIA corpus not yet released = strong watch; AI hearing witnesses build-it-yourself) -->
<!-- Found delta 2026-10-23 (frontier 6, AI-focus): 0 added (null day — hobbyist AI hoards logged; candidates are LLM-political-answer-monitoring variants or media products) -->
<!-- Found delta 2026-10-26 (frontier 9, AI-focus): 0 added (null day — frontier mined, 3rd consecutive F9 null; only refreshed resolutions / academic method / regulatory stories) -->
<!-- Found delta 2026-10-27 (frontier 10, AI-focus): 1 added (Bangladesh AI political-misinfo fact-check register — breaks 15-day null streak via a fresh non-US Mendeley deposit) -->
<!-- Found delta 2026-10-28 (frontier 1, AI-focus): 0 added (null day — frontier mined, 3rd F1 null; Charlotin AI Discovery DB thin/curator-adjacent → WATCH) -->
<!-- Found delta 2026-10-29 (frontier 2, AI-focus): 0 added (null day — money trails comprehensively mined, 4th F2 null; 990s delayed/Open-Phil-adjacent, rest commercial/vendor) -->
<!-- Found delta 2026-10-30 (frontier 3, AI-focus): 0 added (null day — persuasion-text corners logged/un-releasable, 4th F3 null; Pew data-center-ads off-frontier; WMP aggregates) -->
<!-- Found delta 2026-11-02 (frontier 6, AI-focus): 0 added (null day — hobbyist AI hoards logged, 3rd F6 null; midterm trackers all commercial/academic/logged, not collector hoards) -->
<!-- Found delta 2026-11-03 (frontier 7, AI-focus): 0 added (null day — non-US election deepfakes nothing fresh; EU AI Office enforcement/incident register not public yet = WATCH) -->
<!-- Found delta 2026-11-04 (frontier 8, AI-focus): 0 added (null day — on-agenda AI-labor objects logged; federal-workforce AI not AI-attributable; workplace-AI disclosure registries not public yet = WATCH) -->
<!-- Found delta 2026-11-05 (frontier 9, AI-focus): 0 added (null day — frontier mined, 4th F9 null; post-election prediction markets not-AI, AI-governance-market items commercial forecasts) -->
<!-- Found delta 2026-11-06 (frontier 10, AI-focus): 1 added (Voter Prompts — real voters' AI election conversations; catch-up run completed 11-09 after worker restart) -->
<!-- Found delta 2026-11-09 (frontier 3, AI-focus): 0 added (null day — persuasion-text corners logged/un-releasable, 5th F3 null; WMP final tally aggregates-only; fresh deposits off-object) -->
<!-- Found delta 2026-11-10 (frontier 4, AI-focus): 0 added (null day — platform corners logged, 4th F4 null; LLM-release metadata off-agenda; AI election-policy diffs un-deposited/adjacent to AUP+Watchtower) -->
<!-- Found delta 2026-11-11 (frontier 5, AI-focus): 0 added (null day — gov-AI-chatbot-logs FOIA corpus still not released = watch; Prophecy Gov comments no AI nexus) -->
<!-- Found delta 2026-11-12 (frontier 6, AI-focus): 0 added (null day — hobbyist AI hoards logged, 5th F6 null; clhforensics is a personal AI-essay archive, rest vendor/academic/logged-jailbreak) -->
<!-- Found delta 2026-11-13 (frontier 7, AI-focus): 0 added (null day — EU AI Office enforcement/incident register still not public [watch unchanged]; national registers logged/absent/meta) -->
<!-- Found delta 2026-11-16 (frontier 10, AI-focus): 0 added (null day — fresh deposits are constructed audits/ongoing studies; Zenodo Spain/LatAm chatbot audit = claimed replication data, genre logged 08-21) -->
<!-- Found delta 2026-11-17 (frontier 1, AI-focus): 0 added (null day — 4th F1 null; hallucination DB now 2,262 decisions is a refresh of the 08-19 find; rest commercial/claimed) -->
<!-- Found delta 2026-11-18 (frontier 2, AI-focus): 1 added (World Bank AI Procurement Contracts — global open AI-procurement panel, 17,685 contracts; breaks 4-visit F2 null streak; probed live) -->
<!-- Found delta 2026-11-19 (frontier 3, AI-focus): 0 added (null day — 6th consecutive F3 null; persuasion-text AI corners saturated; WMP ad tracker aggregates-only, AI campaign-texting private, rest constructed/withheld) -->
<!-- Found delta 2026-11-20 (frontier 4, AI-focus): 0 added (null day — 5th consecutive F4 null; on-agenda platform objects logged; fresh material is off-agenda security scrapes, marketplace snapshots, and election-policy trackers duplicating AUP-diff finds) -->
<!-- Found delta 2026-11-23 (frontier 7, AI-focus): 0 added (null day — 4th consecutive F7 null; EU AI Office incident register still not public [watch unchanged]; UK Full Fact register duplicates Bangladesh genre; Digital Policy Alert overlaps OECD.AI; China deep-synthesis a refresh of logged CAC) -->
<!-- Found delta 2026-11-24 (frontier 8, AI-focus): 0 added (null day — 3rd consecutive F8 null; workplace-AI disclosure registries still publish no data [watch unchanged]; Cornell strike tracker has no AI-demand code; EEOC no open AI-charge dataset; worker AI-sentiment proprietary Glassdoor analysis) -->
<!-- Found delta 2026-11-25 (frontier 9, AI-focus): 0 added (null day — 5th consecutive F9 null; AI markets/governance objects logged; AI-washing SCAs already built by consultancies/overlap DAIL; AI-agent DAO voting still no open dataset; 14a-8 process closed) -->
<!-- Found delta 2026-11-26 (frontier 10, AI-focus): 0 added (null day — 3rd F10 null [10-07, 11-16, 11-26]; trawl yielded only constructed audits/media content analyses/classifier benchmarks/restricted/logged objects; Purdue 2026-midterm DB = refresh of logged PDID) -->
<!-- Found delta 2026-11-27 (frontier 1, AI-focus): 0 added (null day — 5th consecutive F1 null; AI-litigation genre most-logged; "AI on Trial" 500-case/39-jurisdiction DB is Streamlit-only/no open data; rest commercial/journal/vendor-scrape/already-rejected; Charlotin AI Discovery watch unchanged) -->
<!-- Found delta 2026-11-30 (frontier 4, AI-focus): 0 added (null day — 6th consecutive F4 null; on-agenda platform objects logged; DSA Art-40 is gated researcher access; fresh policy objects [Conduct Atlas, HF policy matrix] are curated trackers duplicating the logged AUP find) -->
<!-- Found delta 2026-12-01 (frontier 5, AI-focus): 0 added (null day — 4th consecutive F5 null; gov AI-chatbot-log corpus WATCH upgraded to GovChat/ICML-2026 [3,216 threads] but no verifiable open release; agency M-25-21 compliance plans dispersed PDFs) -->
<!-- Found delta 2026-12-02 (frontier 6, AI-focus): 0 added (null day — 5th consecutive F6 null; hobbyist AI-political hoards logged; fresh candidates are LLM-bias-tracker mode collapse [Neural Net Neutrality/Trakkr/WaPo] + institutional deepfake DBs [PDID refresh]) -->
<!-- Found delta 2026-12-03 (frontier 7, AI-focus): 0 added (null day — 5th consecutive F7 null; new Australia DTA + Canada 409-system AI registers are the logged public-sector-register object [mode collapse]; India 2026 deepfake rules ship no dataset; EU AI Office register watch unchanged) -->
<!-- Found delta 2026-12-04 (frontier 8, AI-focus): 0 added (null day — 4th consecutive F8 null; Berkeley "Negotiating Tech" inventory overlaps logged union-AI [08-26] + WageIndicator [10-05], tech-broad; workplace-AI disclosure registries still no data [watch unchanged, CA AB 1898 held in committee]) -->
<!-- Found delta 2026-12-07 (frontier 1, AI-focus): 0 added (null day — 6th consecutive F1 null; only growing AI-legal dataset is the logged Charlotin hallucination DB [~2,300 decisions, a refresh]; rest already-rejected [AI on Trial, Visible to the Court, gemmozero, Cambridge Law Corpus]) -->
<!-- Found delta 2026-12-08 (frontier 2, AI-focus): 0 added (null day — first F2 null since the 11-18 WB AI-procurement find; fresh AI-money is FEC/OpenSecrets repackaging [Citation Needed/Public Citizen/CLC], state lobbying build-it-yourself, data-center finance = logged Good Jobs First + commercial) -->
<!-- Found delta 2026-12-09 (frontier 3, AI-focus): 0 added (null day — 7th consecutive F3 null; fresh work [arXiv 2611.11658] measures AI content in campaigns but releases no labeled corpus; rest commercial detector/synthetic/logged-rejects) -->
<!-- Found delta 2026-12-10 (frontier 4, AI-focus): 0 added (null day — 7th consecutive F4 null; on-agenda platform objects logged; fresh material is commercial AI-search-citation products [5W 680M] + constructed citation audits [arXiv 2507.05301], off-agenda/logged-genre; rest logged/rejected) -->
<!-- Found delta 2026-12-11 (frontier 5, AI-focus): 0 added (null day — 5th consecutive F5 null; GovChat corpus watch unchanged [ICML 2026, still no open release]; 2026 AI Use Case Inventory 3,611 cases = refresh of logged 08-13 inventory; no fresh rulemaking-comment corpus) -->
<!-- Found delta 2026-12-14 (frontier 8, AI-focus): 0 added (null day — 5th consecutive F8 null; Meo warn-layoff-atlas = general WARN data + imputed AI-score overlay, economic/off-agenda/genre-logged; workplace-AI registry + CA SB 951 watches unchanged) -->
<!-- Found delta 2026-12-15 (frontier 9, AI-focus): 0 added (null day — 6th consecutive F9 null; 2026 proxy-season AI proposals = refresh of logged AI-resolutions 08-17 + board-oversight 09-16; crypto leg = off-agenda AI forecasting/trading benchmarks + logged Polymarket/market-actor genre) -->
<!-- Found delta 2026-12-16 (frontier 10, AI-focus): 0 added (null day — 4th F10 null; @grokSet [1M+ human-Grok interactions on X] is a strong WATCH but not openly usable [ID file not locatable, paid rehydration, no license, no probe]; rest constructed audits/logged) -->
<!-- Found delta 2026-12-17 (frontier 1, AI-focus): 0 added (null day — 7th consecutive F1 null; fresh Mendeley Chinese AI-harm judgments dataset = 25 coded cases, supplementary data for one article [claimed], not panel-able; rest logged/rejected) -->
<!-- Found delta 2026-12-18 (frontier 2, AI-focus): 0 added (null day — 2nd F2 null since 11-18 find; federal AI/chip equity stakes = announced deals/no dataset/industrial-policy; data-center lobbying = subset of logged LDA find 08-20) -->
<!-- Found delta 2026-12-21 (frontier 5, AI-focus): 0 added (null day — 6th consecutive F5 null; GovChat corpus watch unchanged [still no open release]; AI-FOIA requests pending, HHS Radical-Transparency portal off-object, House AI hearings = logged 09-02) -->
<!-- Found delta 2026-12-22 (frontier 6, AI-focus): 0 added (null day — 6th consecutive F6 null; fresh LLM-bias evals [Anthropic/Promptfoo/Rozado] = TrackingAI/Rozado mode collapse [logged/rejected]; GRAIL/Purdue = logged PDID + refresh; no individual-collector hoard) -->
<!-- Found delta 2026-12-23 (frontier 7, AI-focus): 0 added (null day — 6th consecutive F7 null; EU AI Office Art-73 incident register still not public [watch unchanged]; AI Forensics EU-chatbot audit constructed/logged-genre; Rajasthan record a journal article; Brennan/ISD US-focused) -->
<!-- Found delta 2026-12-24 (frontier 8, AI-focus): 0 added (null day — 6th consecutive F8 null; fresh JRC AIM-WORK + Eurofound-ELA algorithmic-management datasets are stated-preference worker surveys [not exhaust]; registry + CA SB 951 watches unchanged) -->
<!-- Found delta 2026-12-25 (frontier 9, AI-focus): 0 added (null day — 7th consecutive F9 null; fresh large DAO-governance datasets [MSR-2026 85K/66M votes, Mendeley h8fmc8w45s] are human voting, no AI nexus [rule 6]; DAO-AI = logged reject; proxy AI data = 12-15 refresh) -->

## Rejected

_Datasets considered and rejected, with reasons — so they are never re-litigated._

| Dataset | URL | Reason |
|---------|-----|--------|
| School board elections, 16 states (openICPSR 229162) | https://www.openicpsr.org/openicpsr/project/229162/ | Replication data for a specific 2025 paper (Kogan/Lavertu/Peskowitz) — claimed. |
| US federal procurement 1979–2023 (~100M actions) | https://www.nature.com/articles/s41597-025-05714-1 | Underlying FPDS/USASpending source is heavily mined; harmonized panel is nice but not unclaimed. |
| Global contract-level public procurement (13 countries, GTI) | https://www.sciencedirect.com/science/article/pii/S2352340924003810 | Already exploited by depositors' corruption-risk research. |
| EUPDCorp / ParlaMint EU parliament debates | https://zenodo.org/records/15056399 | EU/ParlaMint parliamentary corpora are heavily mined in NLP. |
| Swiss Federal Supreme Court Dataset (SCD) | https://zenodo.org/records/11092977 | Legal-NLP space is crowded; marginal on unclaimed. |
| Corpus of Decisions: ICJ (CD-ICJ) | https://zenodo.org/records/10030647 | Single court, not panel-able at scale. |
| Conditional Congressional Communication (DVN/XRZ1UJ) | https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/XRZ1UJ | Collides with DCInbox (e-newsletters) and Congress Press (releases) seeds. |
| Revolving-door replication sets (DVN/MCYUKY; Amakudata) | https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/MCYUKY | Replication data for published papers — claimed by definition. |
| Fake Reviews Dataset (OSF, 2025) | https://osf.io/tyue9/ | Constructed/labeled ML dataset, not incidentally accumulated exhaust. |
| Annotated Spanish election debate transcriptions 1993–2023 | https://www.ncbi.nlm.nih.gov/pmc/articles/PMC12480686/ | Small and partly annotated for existing NLP tasks. |
| Apple App Store privacy labels (weekly since 2022) | https://arxiv.org/pdf/2206.02658 | Frontier-4 (platform exhaust), logged there; borderline on the trawl frontier. |
| ParlSpeech V2 (6.3M parliamentary speeches, 9 democracies) | https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/L4OAKN | One of the most-used comparative parliamentary corpora — not unclaimed. |
| Nomic Congressional Database (every congressional Tweet, daily-updated) | https://arxiv.org/abs/2505.00006 | Introduced by a published paper (digital-twin of Congress); congressional tweets heavily mined. |
| FCC net-neutrality comment corpus (~24M, Stanford RegLab) | https://reglab.stanford.edu/data/fcc-comment-dataset/ | The 2017 fake-comment episode is extensively studied — claimed. |
| AGORA — AI Governance & Regulatory Archive (Zenodo 20229467) | https://zenodo.org/records/20229467 | Deliberately curated "living collection," not incidentally accumulated exhaust. |
| MeetingBank — 6-city council meetings (video/transcript/minutes) | https://meetingbank.github.io/ | Small (6 cities), NLP-summarization-mined; overlaps LocalView seed genre. |
| BICAM — Bulk Ingestion of Congressional Actions & Materials | https://pubmed.ncbi.nlm.nih.gov/41006307/ | Curated congressional research dataset; congressional data saturated. |
| Telegram 2024 U.S. election corpus (~1B posts) | https://arxiv.org/pdf/2410.23638 | Constructed study corpus; platform exhaust (frontier 4), not a trawl deposit. |
| Grand Débat National citizen-consultation corpus (GDN-CC) | https://arxiv.org/pdf/2601.14944 | Single 2019 event, already studied; not panel-able. |
| Free Law Project judicial financial-disclosure DB (250k pp, 1.5M holdings, 2003–2020) | https://www.courtlistener.com/ | Collides with CourtListener seed; already mined by the WSJ recusal investigation. |
| EOIR immigration-court asylum decisions / Deportation Data Project | https://www.openimmigration.us/ | Asylum-judge disparity ("Refugee Roulette") is among the most-studied legal datasets. |
| "Lobbying by Brief" business-law amicus filings, 2005–2022 (NY/CA/DE/TX/NV) | https://scholar.smu.edu/smulr/vol78/iss1/4/ | No verifiable public deposit; data underlies a published law-review article. |
| Amici Space Project — amicus signers, SCOTUS merits 1953–2013 | https://amicispace.ucmerced.edu/data | SCOTUS amicus heavily studied; coverage ends 2013. |
| Debt Collection Lab — state civil-court default judgments | https://debtcollectionlab.org/research/ | Established research project (Pew/Wilf-Townsend); underlying dockets claimed. |
| Pile of Law — 256GB open legal corpus | https://arxiv.org/pdf/2207.00220 | Heavily used for LLM training/filtering; not unclaimed. |
| ProZorro — Ukraine open procurement (tenders/bids since 2015) | https://www.kaggle.com/datasets/oleksastepaniuk/prozorro-public-procurement-dataset | Flagship OCDS open-contracting dataset; real prior use (CGD/DOZORRO) — not unclaimed. |
| Brazil TSE campaign finance (DivulgaCandContas / dados abertos) | https://dadosabertos.tse.jus.br/ | Corporate-donation effects already mined (Boas/Hidalgo/Richardson); foundational but studied. |
| Congressional stock trades (STOCK Act periodic transaction reports) | https://www.capitoltrades.com/ | Saturated — multiple papers + Quiver/CapitolTrades/Unusual Whales trackers. |
| Upworthy Research Archive (32,487 headline A/B tests, 2013–2015) | https://www.nature.com/articles/s41597-021-00934-7 | Famous, heavily-used content-experiment benchmark — not unclaimed. |
| Change.org petitions (text + signature outcomes) | https://reshare.ukdataservice.ac.uk/851617/ | Petition-success prediction is a saturated subfield (Zhao datasets, many papers). |
| GoFundMe crowdfunding copy (text + funding outcomes) | https://arxiv.org/pdf/2505.11367 | Extensively studied (moral-framing, cancer-campaign success papers). |
| SnorCall robocall honeypot corpus (232,723 robocalls) | https://www.usenix.org/system/files/usenixsecurity23-prasad.pdf | Ideal exhaust, but authors state the corpus cannot be released. |
| GPT Store custom-GPT metadata (GPTZoo 730k; Beetrove 349k) | https://arxiv.org/pdf/2405.15630 | Released research datasets already exist (GPTZoo/Beetrove) + multiple papers — claimed. |
| AI Incident Database / OECD AI Incidents Monitor | https://oecd.ai/en/catalogue/tools/ai-incident-database | Curated collections (assembled to be studied), ~800–7k incidents; heavily used already. |
| US Copyright Office generative-AI comment corpus (10,000+ comments) | https://www.copyright.gov/policy/artificial-intelligence/ | Sits inside the Regulations.gov seed genre — collision, not a distinct object. |
| DiffusionDB (14M Stable-Diffusion images + prompts) | https://github.com/poloclub/diffusiondb | Famous published prompt-gallery benchmark (ACL'23) — claimed. |
| verazuo/jailbreak_llms (15,140 prompts, 1,405 jailbreaks) | https://github.com/verazuo/jailbreak_llms | The published CCS'24 jailbreak dataset — the claimed version of that genre. |
| Lexica (5M+ AI-generated images + prompts) | https://lexica.art/ | Search-only; does not release its internal database in bulk. |
| ISS Voting Analytics (general proxy-voting database) | https://library.maastrichtuniversity.nl/database/iss-voting-analysis/ | Standard, heavily-used proxy DB; the AI-proposal subset is the find, not the whole DB. |
| USPED — 2024 US-election deepfakes corpus (231 items) | https://zenodo.org/records/15412865 | Curated corpus, not incidental exhaust; access restricted to vetted researchers. |
| Nature 2025 "Persuading voters using human–AI dialogues" deposit | https://doi.org/10.7910/DVN/DODEXZ | Raw conversation transcripts withheld (dual-use); request-only, not openly usable. |
| Pretrial risk-assessment / COMPAS-style tools in courts | https://www.mdpi.com/2078-2489/17/3/234 | Algorithmic-fairness literature (ProPublica COMPAS + many papers) is saturated. |
| Commercial federal-AI-contract trackers (Govly / Fed-Spend / Presenc) | https://fed-spend.com/blog/federal-ai-cybersecurity-contract-awards-2026 | Paywalled repackaging of open USASpending data — use the source API instead. |
| DebunkBot / Costello et al. conspiracy-debunking persuasion (Science 2024) | https://www.science.org/doi/10.1126/science.adq1814 | Famous, heavily-covered AI-persuasion flagship — claimed. |
| David Rozado LLM political-orientation datasets | https://www.maximumtruth.org/p/my-new-tool-to-track-ai-bias-trackingaiorg | Published/claimed academic version of AI political-bias tracking (TrackingAI is the live hobbyist panel). |
| EU AI Act high-risk AI systems database (Art. 71) | https://artificialintelligenceact.eu/article/71/ | Registration deferred from Aug 2026 to Dec 2027 — DB not yet populated; revisit when live. |
| Lightcast AI-skills job-postings data | https://lightcast.io/resources/blog/can-job-postings-data-track-ai-demand | Commercial + heavily used (Stanford AI Index); economic labor-market signal, not political agenda. |
| AI Disclosures Project / Mendeley AI-risk firm-year panel | https://data.mendeley.com/datasets/nf88fc7f24/1 | Released academic slice (~50-60 firms) of 10-K AI-risk disclosures; the full EDGAR universe is the find. |
| OpenFake — open deepfake detector dataset (3M real + 1M synthetic images) | https://arxiv.org/html/2509.09495v2 | Constructed detection benchmark, not incidentally-accumulated exhaust. |
| LLM voting-advice / political-bias audit corpora (EU VAA; parliamentary-record bias) | https://arxiv.org/html/2601.08785v1 | Constructed audits, crowded area; adjacent to 08-21 AI-election-audits + 08-24 TrackingAI finds. |
| Twitter/X state-backed IO archive + AAAI labeled-IO datasets | https://ojs.aaai.org/index.php/ICWSM/article/download/35958/38112/40026 | Canonical general information-operations data, extensively studied; the AI-specific threat-report panel is the find. |
| MCP security/measurement corpora (MCPCrawler; server-security studies) | https://arxiv.org/abs/2509.25292 | Claimed security-snapshot slice of the MCP ecosystem; the longitudinal governance panel is the find. |
| MultiState / IAPP commercial state-AI-legislation trackers | https://www.multistate.ai/artificial-intelligence-ai-legislation | Commercial repackaging of public legislative data — use the NCSL database / LegiScan source. |
| LLM benchmark aggregators (BenchLM, BenchmarkAggregator, internal.ai) | https://benchlm.ai/ | Derivative collector panels of public benchmarks; ledger-adjacent to OpenRouter/LMArena seeds. |
| NewsGuard AI Content Farm / UAIN tracker (3,749 AI-slop news sites) | https://www.newsguardtech.com/special-reports/ai-tracking-center/ | On-agenda but commercial/contact-for-access — not an open or hobbyist dataset. |
| Japan AI Promotion Act / South Korea AI Basic Act | https://www.trade.gov/market-intelligence/south-korea-ai-basic-act | New Asian AI laws, but no public registry/disclosure dataset yet — revisit when compliance data materializes. |
| ShareChat — 142,808 real shared chatbot conversations (multi-platform, 101 languages) | https://arxiv.org/html/2512.17843v2 | Genuine AI exhaust, but paper says "will be publicly available" — no DOI/download yet, unverifiable today. Revisit on release. |
| Synthetic candidates & political parties (Zenodo 19521950) | https://zenodo.org/records/19521950 | First catalog of AI-run parties/candidates, but ~10 curated cases — cross-sectional, not panel-able. |
| Microsoft Copilot election answers, 2023 (Zenodo 10517697) | https://zenodo.org/records/10517697/latest | Constructed RAG audit (experts posed questions) already worked by AlgorithmWatch; not incidental, not unclaimed. |
| FTC algorithmic-disgorgement orders (Everalbum, Cambridge Analytica, Kurbo/WW, Ring, Edmodo, Rite Aid) | https://www.ftc.gov/ | ~7 orders — vivid AI-governance remedy but tiny N and already worked by law reviews (Richmond JOLT, SSRN). Not panel-able/unclaimed. |
| AI Lawsuit Tracker / Attorney-Match / MassTort AI-harm trackers | https://ailawsuittracker.com/ | Commercial SEO / lawyer-referral repackaging of public dockets — use DAIL or the dockets directly. |
| Cambridge Law Corpus (250k UK court cases) | https://arxiv.org/pdf/2309.12269 | Legal-AI training/annotation corpus, heavily used; general case law, not AI-litigation exhaust. |
| Granted AI federal-awards aggregator (NSF Awards + NIH RePORTER) | https://grantedai.com/federal-awards | Commercial repackaging of open federal grant data — use the source APIs (NSF Awards, NIH RePORTER). |
| LLM-Generated Persuasion Attacks corpus (Aptima) | https://arxiv.org/pdf/2511.19488 | Synthetic benchmark — messages generated to study/detect manipulation, explicitly not harvested from deployed platforms. OpenFake-genre kill. |
| LLM-persuasion lab-experiment cluster (Nature Comms 2025; PNAS 2412815122; arXiv 2606.05961) | https://www.nature.com/articles/s41467-025-61345-5 | Constructed one-shot AI-persuasion experiments; crowded and adjacent to Levers of Political Persuasion + Talk2AI (already Found). |
| AgoraSpeech — human+AI political-discourse annotation (Zenodo) | https://zenodo.org/ | Constructed multi-annotated corpus assembled to be studied; not incidental exhaust. |
| Audio-deepfake detection corpora (DeepSpeak; MLADDC) | https://arxiv.org/pdf/2606.10911 | Constructed detection benchmarks, not deployed exhaust; audio, not persuasion text. |
| AI Transparency Atlas — model-card scoring framework (50 models) | https://arxiv.org/html/2512.12443v1 | A scoring layer over model cards, not a standalone exhaust dataset (N=50); the raw HF model cards are the object (Found 09-11). Nearest-work to the disclosure-panel find. |
| AI companion-app review corpora (Character.AI/Replika/Nomi; App Store + Play) | https://www.aicompanionpick.com/ | No released dataset (blog/marketing roundups only); weak political-agenda fit. |
| Brazil (CNJ 615) / Australia (high-risk guardrails) / Peru public-sector AI registers | https://oecd.ai/en/dashboards/national | Legislated or planned, but no public register/disclosure dataset published yet — revisit when disclosures materialize. (Korea/Japan already logged.) |
| Algorithmic-management / worker-surveillance analyses (UC Berkeley Labor Center; AI Now) | https://laborcenter.berkeley.edu/data-algorithms-at-work/ | Policy primers and qualitative studies, not datasets; adjacent to Worker Info Exchange (already Found). |
| AI shareholder-proposal SEC no-action letters | https://news.ballotpedia.org/2026/08/19/sec-makes-shareholder-proposal-no-action-pause-permanent/ | SEC permanently ended the no-action referee process (Aug 2026); the historical AI-proposal set is closed and tiny — not a growing panel. |
| ParlaSpoof-BR / DeepFakeX / IssueBench | https://arxiv.org/pdf/2503.02857 | Constructed detection/eval benchmarks (voice-clone spoofing, synthetic deepfake videos, LLM issue-bias prompts) — synthetic, not incidental exhaust. OpenFake-genre kill. |
| Algorithmic-pricing antitrust litigation (RealPage et al.) | https://www.multifamilydive.com/news/algorithmic-rent-pricing-lawsuit-tracker/826178/ | Algorithmic-collusion theory rests on nonpublic data-pooling, not an AI/ML nexus (courts say so); off-agenda under anti-slop rule 6. |
| Character.AI community-bot corpus (3.06M–5.76M user-built bots) | https://arxiv.org/html/2505.13354v1 | Superb platform exhaust, but roleplay/anime/fiction content with no prominent political personas (off political agenda, e≈2); also academic-gated, not openly released. |
| TikTok/YouTube AI-content disclosure labels | https://storrito.com/resources/tiktoks-2026-ai-labeling-rules-and-what-they-signal-for-platform-governance/ | On-agenda (synthetic-media governance) but no open dataset — platform aggregate stats + tiny hand-collected study samples; not probe-able. |
| AI model release/pricing trackers (Evertune / LLM-Pricing-Tracker / Axis / BenchLM) | https://github.com/jayyao97/llm-pricing-tracker | Market-structure exhaust, weak political nexus (economic/technical); adjacent to OpenRouter/HF; BenchLM-genre already rejected. |
| White House visitor logs / AI-executive meetings | https://www.cnbc.com/2026/08/03/white-house-ai-companies-voluntary-framework-meeting.html | No released dataset under the current administration (Biden-era WH visitor logs discontinued/not published for AI access); journalism-only, not probe-able. |
| Hobbyist LLM political-compass / political-bias projects (AUTOMATIC1111, BennettPhil, WaPo eval) | https://github.com/AUTOMATIC1111/llm-political-compass | Saturated genre colliding with TrackingAI.org (Found 08-24), SpeechMap (08-24) and the Rozado political-orientation reject; constructed quizzes, not fresh exhaust. |
| EU AI Act GPAI systemic-risk model list (AI Office) | https://digital-strategy.ec.europa.eu/en/policies/guidelines-gpai-providers | Enforcement from Aug 2026, but still no official public registry of designated/notified systemic-risk models; the ~12-model count is a law-firm estimate, not a dataset — revisit if the AI Office publishes one. |
| Colorado AI Act (SB 26-189) employment / ADMT deployer disclosures | https://en.wikipedia.org/wiki/Colorado_AI_Act | Not effective until Jan 1 2027, and the 2026 rewrite dropped impact-assessment/registry requirements; no deployer dataset to pull yet — revisit when it takes effect. |
| AI voice-cloning / right-of-publicity litigation (ELVIS Act; NO FAKES Act; label + voice-actor suits) | https://voxbooster.com/blog/voice-cloning-legal-cases-2026-recap/ | No centralized open dataset (law-firm blog roundups); small N; sits inside DAIL's AI-litigation index (Found 09-08). |
| State-AG / multi-regulator AI enforcement actions (Troutman / AILawsuitTracker / ailawsbystate) | https://asksentinel.troutman.com/ | On-agenda but behind commercial trackers; no open aggregated dataset; ~11–130 actions scattered across AG press releases. |
| AI/deepfake evidence-authentication cases (Fed. R. Evid. 901(c)/707) | https://natlawreview.com/article/ai-generated-deepfakes-court-emerging-threat-evidence-authenticity | Commentary + proposed rule amendments, not a dataset of cases. |
| Gulf sovereign-wealth AI investment (MGX $100B; PIF/Humain; stakes in OpenAI/Anthropic/xAI) | https://www.forbes.com/sites/guneyyildiz/2026/07/03/abu-dhabis-49-billion-ai-fund-and-its-sovereign-rivals/ | On-agenda (foreign AI money/influence) but no open dataset — announced deals only; CFIUS review not public. |
| AI-safety funding ecosystem beyond Open Phil (SFF / Longview / Tallinn grantors) | https://aisafety.com/funding | Same genre as the logged Open Philanthropy grants find (08-20); no aggregated open dataset; SFF small ($5–15M/yr). |
| Frontier-AI vendors' federal contracts (GSA OneGov; DoD $200M each) | https://fedscoop.com/gsa-openai-google-alphabet-anthropic-multiple-award-schedule-federal-government/ | Subset of the USASpending AI-procurement find (08-20); OneGov token deals aren't standard obligations to pull. |
| WMP 2026 AI political-ad tracking (164 AI ads, ~$80M, 69% undisclosed) | https://mediaproject.wesleyan.edu/releases-090426/ | Aggregates only — no ad-level open dataset; spend via licensed AdImpact; access by email; heavily-claimed flagship project (fails unclaimed + open). |
| Archive of Political Emails (2M+ fundraising emails since 2019) | https://politicalemails.org/messages | Clean open exhaust but only indirect AI nexus (persuasion text, not AI data); genre already seeded (Princeton 2020 corpus). |
| AI-personalized political SMS / candidate-voice text bots | https://www.npr.org/2026/07/12/nx-s1-5867763/ai-artificial-intelligence-data-texts-bots-voters-campaigns | Intrinsic AI nexus, on-agenda, but no released corpus — vendor campaign practice, not a dataset. |
| GPT Store daily archive (AINativeLab/gptstore-data-backup) | https://github.com/AINativeLab/gptstore-data-backup | Open Willis-genre archive but off-agenda — generic categories, no political/campaign/government tagging (cf. 09-21 Character.AI). |
| Midas Project AI Policy Watchtower (RSP/ToS/safety-commitment diffs) | https://www.themidasproject.com/watchtower | On-agenda (model-governance/incident-reporting diffs) but web-only, ~60 curated entries, no download/API — not open incidental exhaust. |
| C2PA content credentials (provenance manifests) | https://en.wikipedia.org/wiki/Content_Credentials | An open standard/format, not a dataset — no probe-able manifest corpus to analyze. |
| NLRB algorithmic-management / electronic-surveillance framework (GC 23-02) | https://natlawreview.com/article/rescinded-guidance-unpacking-nlrb-acting-general-counsel-cowens-policy-overhaul | Guidance rescinded under the current acting GC — no AI-tagged case dataset accruing behind it (revisit if reinstated). |
| SEC no-action letters on AI shareholder proposals (14a-8 resolution disputes) | https://www.skadden.com/insights/publications/2026/08/sec-staff-withdraws-from-the-shareholder-proposal-process | SEC permanently withdrew from the 14a-8 no-action process (Aug 2026) + proposed rescinding Rule 14a-8 — no AI-exclusion-dispute dataset accruing (revisit only if restored). |
| AI agents trading political prediction markets (Polymarket on-chain) | https://www.coindesk.com/tech/2026/03/15/ai-agents-are-quietly-rewriting-prediction-market-trading | Open market data not intrinsically AI; AI-agent identification is vendor-estimated heuristics, not a clean labeled open dataset; adjacent to 08-27 market-agents; agenda-soft. |
| Synthetic candidates & political parties (Zenodo 19521950) | https://zenodo.org/records/19521950 | Novel Representation-layer object (AI running as candidates/parties) but a 10-case curated catalog (21 kB), not incidental exhaust, not panel-able (~15/25); revisit if it grows into a longitudinal registry. |
| "Synthetic Politics" AI-generated political images on X (arXiv 2502.11248) | https://arxiv.org/abs/2502.11248 | Real exhaust genre but no public dataset released; authors' own 2024 analysis (claimed, not fresh). |
| FTC AI enforcement consent decrees (Rite Aid / Evolv / DoNotPay / Sitejabber / accessiBe / Rytr) | https://www.hklaw.com/en/insights/publications/2026/08/a-look-at-the-ftcs-current-approach-to-ai-regulation | Real primary-source governance exhaust but ~10 actions, un-deposited (assemble from FTC.gov), subset of 09-28 enforcement reject, and shrinking under the AI Action Plan rollback (Rytr order vacated); revisit if a deposited accruing corpus emerges. |
| Commercial AI-litigation trackers (AI Lawsuit Tracker 246 cases; regulations.ai 280 actions; gemmozero/ai-litigation-2026 paywalled) | https://ailawsuittracker.com/cases/ | Repackaging of public CourtListener/PACER dockets / paywalled vendor feed — not open primary deposits; genre rejected 09-08 & 09-28. |
| AI-industry employee/exec political giving (FEC individual itemized) + Public First Action (AI-safety super PAC) | https://sfstandard.com/2026/07/18/ai-s-new-political-donor-class-already-outspending-big-tech-s-last-one/ | Real 2026 story (AI donor class; safety-vs-acceleration cleavage) but FEC individual data is maximally mined + AI slice already journalistically built this cycle (fails unclaimed); Public First Action is the other-half of the 09-09 Leading the Future find (update, not new object); AI nexus only via employer. |
| California AB 302 high-risk automated-decision-system inventory (CDT, annual) | https://www.cdt.ca.gov/wp-content/uploads/2026/06/High-Risk-ADS-Report-for-Program-Year-2025.pdf | Distinct state-level object (algorithmic decision-making in state institutions) but a thin self-reported annual PDF (PY2024 found zero systems), not a machine-readable panel; known undercount; revisit if a future program year yields a substantive list. |
| Federal Chief AI Officer roster / CAIO Council | https://www.meritalk.com/articles/meet-the-expanded-roster-of-federal-agency-caios/ | No official 2026 roster or council-membership list published; partial agency-by-agency reporting, not a deposited dataset. |
| Open-source LLM political-bias trackers (swissprismia/llm-political-bias-bench; KorbinY/LLM-Partisan-Leaning) | https://github.com/swissprismia/llm-political-bias-bench | Genuine open longitudinal individual hoards, but same object-type as TrackingAI (logged 08-24) — 4th LLM-political-bias tracker = mode collapse; KorbinY releases only a demo subset. |
| Grokipedia (xAI AI-generated encyclopedia) as a corpus | https://www.tcd.ie/news_events/articles/2026/grokipedia-research/ | Major AI-information object but a corporate product (not a hobbyist hoard), already saturated by 2026 academic studies (18K-pair corpora), no open dataset released; revisit if an open unclaimed scrape is deposited. |
| EU AI Act high-risk AI database (Article 71) | https://www.rapporteur.com/news/eus-high-risk-ai-database-pushed-back-to-mid-to-late-2027/ | Would be a strong EU-wide open registry of high-risk AI, but not operational — Digital Omnibus delayed registration + launch to late 2027; REVISIT when it launches. |
| National public-sector algorithm registers beyond NL/UK (France Etalab / Finland / Norway / Scotland) | https://wp.oecd.ai/app/uploads/2025/05/algorithmic-transparency-in-the-public-sector.pdf | Pre-existing, already catalogued (OECD 2025); same object-type as NL/UK registers logged 08-25 — incremental/mode collapse. |
| WARN-Act AI/automation layoff disclosure (NY field; CA SB 951) | https://www.hunton.com/hunton-employment-labor-perspectives/new-york-warn-act-no-ai-related-layoffs-reported-in-first-year-of-adding-ai-related-disclosure-to-the-system | NY field returned ZERO AI-attributed layoffs year one across 160+ filers (no usable dataset; cf. CA AB 302); CA SB 951 not effective until Jan 2027 — REVISIT in 2027 when both states have filings. |
| DAO AI-agent voting / treasury agents (Buterin stewards; Near; Optimism; Governatooorr) | https://www.coindesk.com/web3/2026/02/21/ethereum-s-vitalik-buterin-proposes-ai-stewards-to-help-reinvent-dao-governance | Novel governance phenomenon but still proposals/experiments — no on-chain dataset of AI-cast votes; AI-vs-human labeling problem; adjacent to 08-27 market-agents; revisit if an open panel emerges. |
| Federal AI research grants (NSF AI Institutes / NAIRR / DARPA-NSF AI Forge) | https://en.wikipedia.org/wiki/National_Artificial_Intelligence_Research_Institutes | Distinct money object (state funding + steering the AI research frontier), probe-able via NSF/USASpending assistance APIs, but science-policy-leaning vs the political agenda (which lists procurement, not research funding), on a maximally-mined source, and messy to define; revisit if framed around national-security steering + built as a recipient-concentration panel. |
| AI-written text in US political emails (Garimella analysis of dwillis archive + Pangram) | https://kirangarimella.substack.com/p/ai-written-text-in-us-political-emails | Confirms a real measurable AI nexus in the open political-email corpus (what 09-30 lacked), but it's an unreleased analysis (no AI-labeled dataset deposited), the archive alone is indirect-AI, and the author already published the finding; revisit if a labeled corpus is released. |
| News-vs-AI crawler / robots.txt access panel (DPI "Consent in Crisis"; Cloudflare; Common Crawl/IA) | https://www.dataprovenance.org/Consent_in_Crisis.pdf | Fresh, on-agenda (Information: news/AI data-access war), incidental, panel-able — but the clean deposited version is DPI's famous 2024 dataset (fails unclaimed, dated, IP-policy-framed); fresh 2026 reads are vendor/proprietary or build-from-raw; revisit if a fresh open politically-framed crawler-access panel is deposited (or build from Common Crawl/IA, news slice). |
| **WATCH (upgraded 12-01)** — Government AI chatbot-logs corpus = GovChat (Bateyko/Spangher/Yang/Ho, Stanford RegLab; ICML 2026) | https://icml.cc/virtual/2026/80664 | First-of-kind record of how the state actually uses AI — now documented as GovChat: 3,216 chat threads 2023-2026, 15 state/local jurisdictions (TX/CA/WA/GA/MN); deployment catalog 53 federal agencies/50 states/77 local govs; policy-analysis 20.2% / contracting 15.8% / outreach 9%; 19% of generated legal citations erroneous. BUT no verifiable public release (ICML links only to browser-gated OpenReview; no GitHub/Zenodo/HF/project page/license found this run). REVISIT the moment the corpus is published with a download + license (likely a clean Governance find then). |
| **WATCH** — Charlotin AI Discovery database (discoverability rulings on AI prompts/outputs) | https://www.damiencharlotin.com/ai-discovery/ | Fresh, open (CSV), on-agenda (how courts treat AI evidence) but only 15 decisions + same-curator companion to the logged Hallucination Cases DB (08-19) + adjacent to 09-28 AI-evidence screen (~16/25); REVISIT if it grows into a substantial panel. |
| **WATCH** — EU AI Office enforcement + Article-73 serious-incident reporting | https://digital-strategy.ec.europa.eu/en/policies/enforcement-ai-act | AI Act enforcement opened 2 Aug 2026; Office already receiving serious-incident reports + sending RFIs, but NO public enforcement/incident register yet (only commercial trackers, conflicting figures). REVISIT when a register/incident DB is published — likely a clean Governance find (AI incident reporting). |
| **WATCH** — Workplace-AI disclosure registries (Uruguay Law 20.396/2025; CA AB 1898; Canada registry proposal) | https://policyoptions.irpp.org/2026/06/workplace-ai-registry/ | Laws/proposals mandating disclosure of workplace algorithmic-management systems — would yield an on-agenda register, but no public registry data released yet. REVISIT when one publishes (esp. Uruguay, already in force). |
| Time 16M-response AI election-answer database (12 models, since Jul 2024) | https://time.com/7334897/how-ai-is-reshaping-politics/ | Large longitudinal corpus but same object-type as the MIT LLM-election panel (09-07) + TrackingAI (08-24) — mode collapse; a newsroom product, not a hobbyist hoard. LLM-political-answer-monitoring genre now saturated in the ledger. |
| ShareChat (142,808 in-the-wild chatbot conversations) + compar:IA (675k French gov chatbot-arena pairs, CC-BY) | https://huggingface.co/datasets/tucnguyen/ShareChat | Large open real-user conversation corpora but general, not political-specific (weak intrinsic political nexus); revisit for a built political slice. |
| RogueGPT / JudgeGPT / Expert-survey AI-disinfo datasets (Zenodo, Oct 2026) | https://alexloth.com/open-research-datasets-ai-disinformation-zenodo/ | Synthetic LLM-generated news-style stimuli + human judgments of synthetic stimuli + a 21-expert survey — constructed benchmarks, no real political/election content (recurring frontier-10 trap). |
| Campaign payments to AI vendors / congressional OpenAI subscriptions (FEC Schedule B) | https://aiweekly.co/alerts/wapo-39-campaigns-paid-openai-despite-its-political-ad-ban | Real 2026 exhaust (39 candidates paid OpenAI; ~80 committees since 2024) but already journalistically built by WaPo/CNBC/Fast Company on maximally-mined FEC data — fails unclaimed; adjacent to 09-09 FEC-individual-giving reject. |
| SBIR/STTR AI awards (sbir.gov Award API, 220k+ awards) | https://www.sbir.gov/awards | Open + longitudinal but AI is keyword-only (unlabeled), source heavily mined, and R&D funding sits off the political agenda (procurement, not research grants) — same profile as the NSF AI-grants reject (09-13 era). |
| UK Contracts Finder AI spend (Tussell / Resultsense / BidSkim trackers; Palantir ~30% of value) | https://www.tussell.com/insights/ai-procurement-tracker | On-agenda but figures live behind commercial trackers; no open AI-labeled register — UK tenders already flow into the WB AI-procurement find (0067129) via TED. |
| Data-center ballot-measure finance, 2026 (Ballotpedia, 38–41 local measures / 8–10 states) | https://ballotpedia.org/Data_center-related_ballot_measures,_2026 | Genuine 2026 money story but indirect AI nexus (land-use/zoning), finance data scattered, and the measure list is a curated Ballotpedia tracker, not incidental exhaust. |
| Section 117 foreign gifts/contracts to universities (ED portal) | https://www.case.org/resources/foreign-gift-reporting | Aggregate-only reporting, no AI-labeled slice, weak intrinsic AI nexus (AI only via a few PRC-funding investigations). |
| Ollama model-library pull-count exhaust (~239 models, ~1.04B pulls) | https://devtoolhub.com/ollama-model-library-by-the-numbers/ | Point-in-time snapshots + scraper tools only, no deposited longitudinal panel; weak political nexus (model popularity); HF-metadata-adjacent (08-12). |
| Chrome AI-extension security datasets (Incogni 442; arXiv 2512.10029, 5,551 extensions) | https://arxiv.org/pdf/2512.10029 | Privacy/malware security objects with no political-information nexus (rule 6); claimed by their own studies. |
| Pitt Cyber Social Media Election Policy Tracker | https://apps.cyber.pitt.edu/social-media-election-policies/timeline?embed=true | Curated, web-only version timeline of social-media (not AI-specific) election policies; overlaps the logged AI-provider AUP change-tracking (09-01) + Midas Watchtower reject — not fresh incidental exhaust. |
| Full Fact / University of Westminster UK AI-generated-misinformation register (112 items, 2025–2026) | https://fullfact.org/policy/reports/ai-generated-misinformation-in-the-uk-harm-context-and-classification/ | Coded AI-misinformation fact-check register genre already logged (Bangladesh, 10-27); small/cross-sectional, assembled for + claimed by Full Fact's own report, and the page states no download link/repository/license for the underlying items (access unverified). |
| Digital Policy Alert — global digital-policy change & enforcement-event tracker (~5,600 events, AI a policy area; REST API + download) | https://digitalpolicyalert.org/ai-governance | Curated cross-jurisdiction regulatory-event tracker (assembled to be studied), strongly overlaps the logged OECD.AI national-policy database (09-04) + rejected commercial AI-law trackers — not incidental exhaust. |
| Cornell ILR-LER Labor Action Tracker (AI/automation strikes subset) | https://striketracker.ilr.cornell.edu/methodology.html | Genuine work-stoppage panel but no AI/automation demand code in its coding — AI nexus is build-it-yourself keyword work; adjacent to the logged union-AI finds (08-26). |
| EEOC AI hiring-discrimination charges (algorithmic employment decisions) | https://thedailyrecord.com/2025/10/01/eeoc-disparate-impact-ai-discrimination/ | No public charge-level dataset; federal disparate-impact enforcement retreating (Sept 2025 memo closed those charges; 2022/2023 AI guidance withdrawn); live action is Mobley v. Workday, already in the logged DAIL AI-litigation tracker (09-08). |
| Worker AI-sentiment review corpora (Glassdoor economic research; Blind surveys) | https://the-decoder.com/ai-sentiment-is-turning-sour-as-employee-reviews-reveal-growing-frustration-across-the-workforce/ | Proprietary Glassdoor analysis of its own review corpus (a logged seed) — AI mentions +240% YoY, positive share 81%→43% — not an open coded deposit; Blind figures are stated-preference surveys, not exhaust. |
| AI-related / "AI-washing" securities class actions (CRA 87 SCAs 2021–Q1 2026; Cornerstone 15–16/yr) | https://www.crai.com/insights-events/publications/ai-related-securities-litigation/ | On-agenda (shareholders contesting corporate AI claims) but already assembled + published by CRA/Cornerstone/law-firm trackers (claimed); overlaps the logged DAIL AI-litigation tracker (09-08) + CourtListener dockets; SEC under Atkins stepped back from AI-washing enforcement. |
| AI-agent DAO governance refresh (DAO-AI framework; Event Horizon $204M delegated votes, collapsed) | https://arxiv.org/abs/2510.21117v2 | Constructed agentic research framework (simulated agent decisions, not real votes) + a collapsed AI-delegate platform; no open on-chain dataset of AI-cast votes; AI-vs-human labeling problem — same as the logged DAO AI-agent-voting reject (10-16). |
| ISD "Chatbots and the Ballot Box" (6 LLMs × 2,400 election prompts) + VoteGEO-Bench (GEO electoral visibility) | https://www.isdglobal.org/wp-content/uploads/2026/09/Chatbots-and-the-Ballot-Box-US-elections.pdf | Constructed AI-election-answer audits (researchers prompting models), the logged AI-election-audit genre (08-21 / MIT panel 09-07) — not incidental real-world exhaust. |
| Zenodo AI-committee voting thresholds (21637349, 28 LLMs) + Oslo AI-election media-coverage content analysis (20281727) | https://zenodo.org/records/21637349 | Constructed AI-agent decision-making / media content analysis replication deposits — recurring frontier-10 trap (assembled to be studied, not exhaust). |
| PolyglotFakeFacts — 18-language fake/real news classifier dataset (Mendeley) | https://data.mendeley.com/datasets/gff8bmr4ff | Text classifier benchmark for fake-news detection, not AI-generated-content exhaust; off-object (no AI-generation nexus). |
| Tilburg conversational voting-advice-application field study (DataverseNL) | https://research.tilburguniversity.edu/en/datasets/in-pursuit-of-informed-voters-three-experimental-studies-on-enhan/ | Constructed lab+field experiment on chatbot VAAs behind restricted access (OpenAccess false); not open incidental exhaust. |
| "AI on Trial" (Assunção/USP/Techlab) — 500 AI-litigation cases, 39 countries/jurisdictions, coded (jurisdiction/court/AI-issue/year), judicial + administrative | https://techpolicy.press/beyond-regulation-what-500-cases-reveal-about-the-future-of-ai-in-the-courts | Broader jurisdiction coverage than DAIL/Algorithmic Contestability, but access is a Streamlit dashboard only (no bulk download/CSV/API/repository/license; aggregate counts only); one researcher's curated project (May 2025), AI-litigation genre heavily logged. |
| J.S. Held AI Disputes Monitor + Mdpi 347-case ML litigation analysis | https://www.mdpi.com/2076-3417/16/1/235 | Commercial dashboard over third-party sources (J.S. Held, Mar 2026) / journal article with no released case set (Mdpi) — not open primary deposits; AI-litigation genre logged (DAIL 09-08). |
| Conduct Atlas — AI-platform ToS/policy-change tracker (per-change + per-provision records; OpenAI/Meta Llama API terms) | https://conductatlas.com/change/2026-07-26-openai-openai-api-data-usage-policies-3989/ | Curated third-party tracker (assembled to be studied) of AI-provider policy diffs; overlaps the logged AI-provider AUP change-tracking find (09-01) + Midas Watchtower / Pitt Cyber rejects — not fresh incidental exhaust. |
| HF ai-content-platform-policy-2026 (9-platform AI-content-policy matrix) + arXiv "Regulatory gray areas of LLM Terms" | https://huggingface.co/datasets/vincentcouey/ai-content-platform-policy-2026 | Small curated matrix of AI-training content-licensing policies across creator/marketplace platforms (off the political agenda) / constructed ToS analysis — not incidental political-information exhaust. |
| DSA Article 40 vetted-researcher data access (Delegated Reg 2025/2050; DSA Data Access Portal) | https://algorithmic-transparency.ec.europa.eu/news/faqs-dsa-data-access-researchers-2025-07-03_en | Gated per-researcher mechanism for non-public platform data (exposure logs/moderation/recommendation metrics) via national coordinators — not an open dataset; the public DSA data is the logged statements-of-reasons DB (08-12). |
| Federal agency AI compliance plans (OMB M-25-21; OPM/Treasury/NARA/HHS/Fed/GSA/EEOC/FTC/EPA) | https://www.gsa.gov/ai-strategies-and-compliance-plan | Posted as individual PDFs on each agency's own site — a dispersed build-it-yourself set, not a consolidated machine-readable deposit; adjacent to the logged Federal AI Use Case Inventory (08-13). |
| LLM political-bias trackers redux (Neural Net Neutrality; Trakkr Bias Index, Zenodo; WaPo political-bias-llm-eval) | https://garvcodes.github.io/Neural-Net-Neutrality/index.html | Community/newsroom LLM political-bias/output-drift trackers — the saturated TrackingAI (08-24) / Rozado genre; a 4th/5th such tracker is mode collapse, not a fresh collector hoard. |
| Australia DTA AI-transparency-statements register + Canada government-wide AI Register (409 systems, 40+ institutions) | https://www.dta.gov.au/articles/new-central-register-ai-transparency-statements-commonwealth-entities | Genuinely new 2026 national public-sector AI registers, but the same register object-type already logged for NL/UK (08-25) and Canada AIA (09-14); adding a 6th/7th national register is mode collapse (cf. the France/Finland/Norway/Scotland reject). |
| India MeitY/ECI 2026 AI-deepfake election rules (IT-Rules amendment; ECI labelling + 11,000+ takedowns) | https://www.businesstoday.in/technology/story/govt-tightens-rules-on-ai-generated-content-mandates-labels-and-faster-takedowns-515505-2026-02-10 | Regulation + aggregate enforcement counts, not an open dataset; ECI orders parties' synthetic-content records destroyed within 45 days of an election; India AI-in-elections already logged (2024 find). |
| Berkeley Labor Center "Negotiating Tech" inventory (175+ US union tech-provision CBAs) | https://laborcenter.berkeley.edu/negotiating-tech/ | Curated inventory of US union contracts by workplace function (monitoring/HR/work-task) — tech-broad, AI only a subset; overlaps the logged US union-AI provisions find (08-26) + WageIndicator CBA DB (10-05); Berkeley Labor Center already in a prior algorithmic-management reject. |
| AI-industry political-money trackers (Citation Needed AI-influence $207M/851 recipients; Public Citizen "Generative Influence"; CLC AI case study) | https://influence.citationneeded.news/2026/ai/beneficiaries | Journalist/advocacy repackaging of FEC + Senate/House LDA + OpenSecrets data already logged (AI lobbying 08-20; Leading the Future super PAC 09-09) or rejected (AI-industry individual giving); not a deposited open dataset. |
| State-level AI lobbying disclosures + data-center public-finance trackers (bhfs Data Center Friendliness Tracker) | https://www.bhfs.com/data-center-tracker/ | State AI lobbying has no centralized dataset (filed state-by-state, build-it-yourself); data-center finance's open data is the logged Good Jobs First subsidy tracker (08-17), the rest commercial/advocacy with an indirect AI nexus. |
| "Measuring Generative AI Content in Political Campaigns" (arXiv 2611.11658; ~12,977 candidates' content 2023–2025 + ~2,076 emails) | https://arxiv.org/pdf/2611.11658 | Detection/measurement study of AI authorship in campaign emails/ads, built on the rejected Archive of Political Emails + candidate content; no AI-labeled corpus deposited — same genre as the logged AI-in-political-email reject (Garimella). |
| AI-search-engine citation products + audits (5W Citation Source Index 680M; BrightEdge/Stacker/Yext/Tinuiti; arXiv 2507.05301 News Source Citing Patterns, 366k citations) | https://www.5wpr.com/research/citation-source-audit-q1-2026/5W_Citation_Source_Audit_Q1_2026.pdf | Commercial SEO/brand-visibility products (not open datasets, off political agenda) / constructed AI-answer audits in the logged AI-election-audit genre (08-21) + VoteGEO-adjacent; no open on-agenda political-citation deposit. |
| Meo Advisors "warn-layoff-atlas" (HF, 12.6k layoff records 2016–2026 + imputed ai_score) | https://huggingface.co/datasets/Meo-Advisors/warn-layoff-atlas | General state-WARN layoff data with a constructed AI-exposure overlay (only an imputed `ai_score`, no explicit AI-attribution field); economic labor-market object (off the political agenda, cf. Lightcast reject); AI-layoffs genre logged (Challenger/DisplaceIndex); WARN carries no real AI attribution (NY zero-AI finding); unstated provenance + data-quality issues. |
| AI-in-prediction-market benchmarks/studies (Foresight Arena on-chain AI-forecasting benchmark arXiv 2605.00420; Polymarket 700k-market dataset arXiv 2604.20421; autonomous-LLM-agents-on-Polymarket) | https://arxiv.org/html/2605.00420v1 | Off-agenda AI-capability/trading objects (AI forecasting/trading benchmarks) or human-market data on the logged Polymarket seed; the AI-agent-as-market-actor genre is logged (08-27) + the AI-agents-trading-prediction-markets reject. Not on-agenda political governance data. |
| **WATCH** — @grokSet: 1M+ real human–Grok interactions on X (arXiv 2602.21236; paper reports 1,098,394 tweets / 182,707 threads / 241,386 users, Mar–Oct 2025, politically-dominated top topics) | https://arxiv.org/html/2602.21236v1 | Genuinely novel real-world human–LLM-on-social-media exhaust, distinct from the logged "@Grok is this true?" fact-check slice (09-17). BUT the released repo (github.com/sarahlz01/GrokResearch) has only rehydration code — the `dehydrated.json` tweet-ID file is not locatable, rehydration needs paid twitterapi.io credits, no license, full text not redistributed (X ToS); could not verify open access or probe a single record this run (figures are the paper's self-report). REVISIT if an openly-downloadable, licensed version (IDs + coded fields, or a data deposit) appears. |
| Chinese Courts AI-harm coded civil-judgments dataset (Mendeley 84fggn5nk4, 2022–2026, CC BY 4.0) | https://data.mendeley.com/datasets/84fggn5nk4 | Genuinely novel non-US AI-litigation angle (civil judgments on algorithm/generative-AI harm from China Judgments Online) but only 25 "core" coded judgments (156 screened), explicitly supplementary data for one article ("Judicial Pathway of AI Governance in China," Chengdu Univ of Tech) = claimed, not panel-able; Western AI-litigation genre logged (DAIL / Algorithmic Contestability / Brazilian deepfake). Revisit if it grows into a substantial standalone panel. |
| US government equity stakes in AI/chip firms (~$30B, 41+ companies; Intel CHIPS conversion; Nvidia/AMD China revenue-share) | https://www.csis.org/analysis/understanding-federal-equity-investments-strategic-companies | Novel money-governance phenomenon but announced deals tracked by journalism/CSIS/a commercial tracker — no open structured dataset; partial/industrial-policy AI nexus (chips/rare earths, not AI systems); small N; adjacent to the rejected Gulf sovereign-wealth AI investment. Revisit if a structured deposit emerges. |
| AI data-center lobbying / federal-support trackers (FourWeekMBA LDA data-center count 9→122; AI Now data-center tracker; DOE AI-data-center site selections) | https://fourweekmba.com/ai-data-center-lobbying-reports-rose-from-9-to-122-in-3-years/ | Subset of the logged federal AI-lobbying disclosures (LDA) find (08-20), sliced to data centers, in analyses/advocacy trackers rather than a deposit; data-center infrastructure has an indirect (energy/land/tax) AI nexus. |
| EU algorithmic-management worker surveys (JRC AIM-WORK, EU-27; Eurofound–ELA platform-worker survey, 15 Member States) | https://publications.jrc.ec.europa.eu/repository/handle/JRC147505 | Genuinely novel cross-national algorithmic-management datasets but worker self-report SURVEYS (stated preference), constructed + published as working-paper replication data — not behaviorally-revealed exhaust (cf. the Blind-surveys reject 11-24); EU, not the US-labor core. |

<!-- Rejected delta 2026-08-08 (frontier 10): 11 added (sandboxed pass) + 8 added (open-egress re-run) -->
<!-- Rejected delta 2026-08-09 (frontier 1): 6 added -->
<!-- Rejected delta 2026-08-10 (frontier 2): 3 added -->
<!-- Rejected delta 2026-08-11 (frontier 3): 4 added -->
<!-- Rejected delta 2026-08-12 (frontier 4): 2 added -->
<!-- Rejected delta 2026-08-13 (frontier 5): 1 added -->
<!-- Rejected delta 2026-08-14 (frontier 6): 3 added -->
<!-- Rejected delta 2026-08-17 (frontier 9): 1 added -->
<!-- Rejected delta 2026-08-18 (frontier 10): 2 added -->
<!-- Rejected delta 2026-08-19 (frontier 1): 1 added -->
<!-- Rejected delta 2026-08-20 (frontier 2): 1 added -->
<!-- Rejected delta 2026-08-21 (frontier 3): 1 added -->
<!-- Rejected delta 2026-08-24 (frontier 6): 1 added -->
<!-- Rejected delta 2026-08-25 (frontier 7): 1 added -->
<!-- Rejected delta 2026-08-26 (frontier 8): 1 added -->
<!-- Rejected delta 2026-08-27 (frontier 9): 1 added -->
<!-- Rejected delta 2026-08-28 (frontier 10): 2 added -->
<!-- Rejected delta 2026-08-31 (frontier 3): 1 added -->
<!-- Rejected delta 2026-09-01 (frontier 4): 1 added -->
<!-- Rejected delta 2026-09-02 (frontier 5): 1 added -->
<!-- Rejected delta 2026-09-03 (frontier 6): 2 added -->
<!-- Rejected delta 2026-09-04 (frontier 7): 1 added -->
<!-- Rejected delta 2026-09-07 (frontier 10): 3 added -->
<!-- Rejected delta 2026-09-08 (frontier 1): 3 added -->
<!-- Rejected delta 2026-09-09 (frontier 2): 1 added -->
<!-- Rejected delta 2026-09-10 (frontier 3): 4 added (null day) -->
<!-- Rejected delta 2026-09-11 (frontier 4): 2 added -->
<!-- Rejected delta 2026-09-14 (frontier 7): 1 added -->
<!-- Rejected delta 2026-09-15 (frontier 8): 1 added -->
<!-- Rejected delta 2026-09-16 (frontier 9): 1 added -->
<!-- Rejected delta 2026-09-17 (frontier 10): 1 added -->
<!-- Rejected delta 2026-09-18 (frontier 1): 1 added -->
<!-- Rejected delta 2026-09-21 (frontier 4): 3 added (null day) -->
<!-- Rejected delta 2026-09-22 (frontier 5): 1 added -->
<!-- Rejected delta 2026-09-23 (frontier 6): 1 added -->
<!-- Rejected delta 2026-09-24 (frontier 7): 1 added -->
<!-- Rejected delta 2026-09-25 (frontier 8): 1 added -->
<!-- Rejected delta 2026-09-28 (frontier 1): 3 added (null day) -->
<!-- Rejected delta 2026-09-29 (frontier 2): 3 added (null day) -->
<!-- Rejected delta 2026-09-30 (frontier 3): 3 added (null day) -->
<!-- Rejected delta 2026-10-01 (frontier 4): 3 added (null day) -->
<!-- Rejected delta 2026-10-05 (frontier 8): 1 added -->
<!-- Rejected delta 2026-10-06 (frontier 9): 2 added (null day) -->
<!-- Rejected delta 2026-10-07 (frontier 10): 2 added (null day) -->
<!-- Rejected delta 2026-10-08 (frontier 1): 2 added (null day) -->
<!-- Rejected delta 2026-10-09 (frontier 2): 1 added (null day) -->
<!-- Rejected delta 2026-10-12 (frontier 5): 2 added (null day) -->
<!-- Rejected delta 2026-10-13 (frontier 6): 2 added (null day) -->
<!-- Rejected delta 2026-10-14 (frontier 7): 2 added (null day) -->
<!-- Rejected delta 2026-10-15 (frontier 8): 1 added (null day) -->
<!-- Rejected delta 2026-10-16 (frontier 9): 1 added (null day) -->
<!-- Rejected delta 2026-10-19 (frontier 2): 1 added (null day) -->
<!-- Rejected delta 2026-10-20 (frontier 3): 1 added (null day) -->
<!-- Rejected delta 2026-10-21 (frontier 4): 1 added (null day) -->
<!-- Rejected delta 2026-10-22 (frontier 5): 1 added (null day — + 1 strong WATCH: gov AI chatbot-logs FOIA corpus) -->
<!-- Rejected delta 2026-10-23 (frontier 6): 1 added (null day — Time 16M election-answer DB = MIT-panel collision + media product) -->
<!-- Rejected delta 2026-10-26 (frontier 9): 0 added (null day — nothing new beyond logged objects + regulatory stories) -->
<!-- Rejected delta 2026-10-27 (frontier 10): 1 added (RogueGPT/JudgeGPT/Expert-survey synthetic AI-disinfo datasets — constructed, no real political content) -->
<!-- Rejected delta 2026-10-28 (frontier 1): 1 added WATCH (Charlotin AI Discovery DB — thin 15-decision companion to logged Hallucination DB) -->
<!-- Rejected delta 2026-10-29 (frontier 2): 0 added (null day — nothing new beyond logged money objects + commercial/vendor repackaging) -->
<!-- Rejected delta 2026-10-30 (frontier 3): 0 added (null day — Pew data-center-ads off-frontier; WMP aggregates; rest logged/withheld) -->
<!-- Rejected delta 2026-11-02 (frontier 6): 0 added (null day — Resemble/NewsGuard commercial, MIT dashboard logged 09-07, Chang Instagram set unreleased) -->
<!-- Rejected delta 2026-11-03 (frontier 7): 1 added WATCH (EU AI Office enforcement + Art-73 serious-incident reports — not a public register yet) -->
<!-- Rejected delta 2026-11-04 (frontier 8): 1 added WATCH (workplace-AI disclosure registries — Uruguay Law 20.396 / CA AB 1898 / Canada proposal — no public registry data yet) -->
<!-- Rejected delta 2026-11-05 (frontier 9): 0 added (null day — post-election prediction markets not-AI + no open release; AI-governance-market items commercial forecasts) -->
<!-- Rejected delta 2026-11-06 (frontier 10): 2 added (ShareChat + compar:IA — large open conversation corpora but general, not political-specific) -->
<!-- Rejected delta 2026-11-09 (frontier 3): 0 added (null day — WMP final tally aggregates-only; SM-dot sentiment corpus off-object) -->
<!-- Rejected delta 2026-11-10 (frontier 4): 0 added (null day — LLM-release metadata off-agenda; AI election-policy diffs un-deposited, adjacent to AUP/Watchtower) -->
<!-- Rejected delta 2026-11-11 (frontier 5): 0 added (null day — gov-AI-chatbot-logs FOIA corpus still pending [watch unchanged]; Prophecy Gov comments no AI nexus) -->
<!-- Rejected delta 2026-11-12 (frontier 6): 0 added (null day — clhforensics personal AI-essay archive not a dataset; gemmozero vendor; Mendeley Indonesia academic) -->
<!-- Rejected delta 2026-11-13 (frontier 7): 0 added (null day — EU AI Office enforcement/incident register still pending [watch unchanged]; national registers logged/absent/meta) -->
<!-- Rejected delta 2026-11-16 (frontier 10): 1 added (Zenodo 23666063 Spain/LatAm chatbot disinfo-correction audit — constructed/claimed replication data, genre logged 08-21) -->
<!-- Rejected delta 2026-11-17 (frontier 1): 0 added (null day — hallucination DB [2,262] a refresh of 08-19 find; AI Discovery DB watch unchanged; rest commercial/claimed) -->
<!-- Rejected delta 2026-11-18 (frontier 2): 5 added (FEC campaign-AI-payments claimed/mined; SBIR AI awards unlabeled/mined/research-funding; UK Contracts Finder commercial trackers; data-center ballot finance indirect/curated; Section 117 no AI slice) -->
<!-- Rejected delta 2026-11-19 (frontier 3): 0 added (null day — all candidates collide with logged Found [Levers, human-AI convos] or Reject [WMP ad tracker, AI-SMS bots, Nature 2025 dialogues, LLM-persuasion lab cluster]) -->
<!-- Rejected delta 2026-11-20 (frontier 4): 3 added (Ollama pull-count exhaust no-deposit/HF-adjacent; Chrome AI-extension security datasets off-agenda/claimed; Pitt Cyber election-policy tracker curated/web-only/overlaps AUP+Watchtower) -->
<!-- Rejected delta 2026-11-23 (frontier 7): 2 added (Full Fact/Westminster UK AI-misinfo register — coded-register genre logged/small/claimed/no-open-deposit; Digital Policy Alert — curated reg-event tracker overlapping OECD.AI). EU AI Office register watch unchanged; China deep-synthesis = refresh of logged CAC -->
<!-- Rejected delta 2026-11-24 (frontier 8): 3 added (Cornell Labor Action Tracker no AI-demand code/union-AI-adjacent; EEOC AI hiring-discrimination no open dataset/enforcement retreating/Mobley in DAIL; worker AI-sentiment proprietary Glassdoor analysis/stated-preference surveys). Workplace-AI disclosure-registry watch unchanged -->
<!-- Rejected delta 2026-11-25 (frontier 9): 2 added (AI-washing securities class actions — consultancy-built/claimed, overlaps DAIL+CourtListener, SEC retreating; AI-agent DAO governance — DAO-AI framework + Event Horizon collapsed, no open on-chain AI-vote dataset). Polymarket/Kalshi AI markets = collision with Manifold/Metaculus + seeds -->
<!-- Rejected delta 2026-11-26 (frontier 10): 4 added (ISD/VoteGEO constructed election-answer audits; Zenodo AI-committee+Oslo media-coverage constructed/replication; PolyglotFakeFacts classifier benchmark off-object; Tilburg VAA constructed+restricted). Purdue 2026-midterm DB = refresh of logged PDID; ShareChat already rejected 11-06 -->
<!-- Rejected delta 2026-11-27 (frontier 1): 2 added ("AI on Trial" 500-case/39-jurisdiction DB — Streamlit-only/no open data/curated/genre-logged; J.S. Held AI Disputes Monitor commercial dashboard + Mdpi 347-case journal analysis). "Visible to the Court"/gemmozero already rejected; Charlotin AI Discovery watch unchanged -->
<!-- Rejected delta 2026-11-30 (frontier 4): 3 added (Conduct Atlas AI-platform ToS tracker overlaps AUP find; HF ai-content-policy matrix + arXiv LLM-terms off-agenda/constructed; DSA Art-40 gated access not open dataset) -->
<!-- Rejected delta 2026-12-01 (frontier 5): 1 added (federal agency M-25-21 AI compliance plans — dispersed agency PDFs, not a consolidated dataset, adjacent to logged use-case inventory) + GovChat WATCH upgraded to ICML-2026 (release unconfirmed) -->
<!-- Rejected delta 2026-12-02 (frontier 6): 1 added (LLM political-bias trackers redux — Neural Net Neutrality/Trakkr/WaPo, saturated TrackingAI/Rozado genre, mode collapse). Purdue DB = PDID refresh; Resemble/ICWSM commercial/academic -->
<!-- Rejected delta 2026-12-03 (frontier 7): 2 added (Australia DTA + Canada 409-system AI registers — new but same public-sector-register object as NL/UK/Canada, mode collapse; India MeitY/ECI 2026 deepfake rules — regulation/aggregates, no open dataset, records destroyed in 45 days). EU AI Office register watch unchanged -->
<!-- Rejected delta 2026-12-04 (frontier 8): 1 added (Berkeley "Negotiating Tech" 175+ US union tech-provision CBAs — curated, tech-broad, overlaps logged union-AI [08-26] + WageIndicator [10-05]). Workplace-AI disclosure-registry watch unchanged (CA AB 1898 held in committee) -->
<!-- Rejected delta 2026-12-07 (frontier 1): 0 added (null day — all candidates collide with logged Found [Charlotin hallucination DB ~2,300, DAIL] or existing Reject [AI on Trial Streamlit-only, Visible to the Court, gemmozero, Cambridge Law Corpus]; yenklabs open-evidence-corpus off-object). Charlotin AI Discovery watch unchanged -->
<!-- Rejected delta 2026-12-08 (frontier 2): 2 added (AI-industry political-money trackers Citation Needed/Public Citizen/CLC — FEC/OpenSecrets repackaging, claimed, logged LDA+Leading the Future; state AI lobbying + data-center finance bhfs tracker — build-it-yourself / commercial, open data = logged Good Jobs First) -->
<!-- Rejected delta 2026-12-09 (frontier 3): 1 added (arXiv 2611.11658 "Measuring GenAI Content in Political Campaigns" — detection study over rejected Archive of Political Emails, no labeled corpus, logged AI-in-political-email genre). Resemble/Sophos/VoteGEO/Aptima/APA22 collide with existing rejects or commercial/synthetic/non-AI -->
<!-- Rejected delta 2026-12-10 (frontier 4): 1 added (AI-search-engine citation products 5W/BrightEdge/Stacker + arXiv 2507.05301 news-citation audit — commercial SEO/off-agenda / constructed AI-answer audit, logged 08-21 genre). Mendeley/Resemble/OpenAI/training-data collide with existing rejects -->
<!-- Rejected delta 2026-12-11 (frontier 5): 0 added (null day — GovChat watch unchanged [ICML 2026, no open release]; AI Use Case Inventory 2026 [3,611 cases] = refresh of logged 08-13 find; GAO report = oversight analysis; regulations.gov AI comments logged 10-02) -->
<!-- Rejected delta 2026-12-14 (frontier 8): 1 added (Meo warn-layoff-atlas — general WARN layoff data + imputed ai_score overlay, economic/off-agenda, AI-layoffs genre logged, WARN no real AI attribution). Workplace-AI registry + CA SB 951 watches unchanged -->
<!-- Rejected delta 2026-12-15 (frontier 9): 1 added (AI-in-prediction-market benchmarks/studies Foresight Arena/Polymarket dataset/autonomous-LLM-agents — off-agenda AI forecasting/trading or logged Polymarket+market-actor genre). 2026 proxy-season AI proposals = refresh of logged 08-17 + 09-16 finds -->
<!-- Rejected delta 2026-12-16 (frontier 10): 1 added WATCH (@grokSet 1M+ human-Grok interactions on X — real-world/on-agenda/distinct from 09-17 but not openly usable: ID file not locatable, paid twitterapi.io rehydration, no license, no probe). AI Forensics/conspiracy-dialogue/misinfo-detection/AI Pandering = constructed/logged -->
<!-- Rejected delta 2026-12-17 (frontier 1): 1 added (Chinese Courts AI-harm coded judgments Mendeley 84fggn5nk4 — novel non-US angle but 25 coded cases, supplementary data for one article/claimed, not panel-able; revisit if it grows). Visible to the Court / AI on Trial / DAIL / Charlotin / Algorithmic Contestability already logged/rejected -->
<!-- Rejected delta 2026-12-18 (frontier 2): 2 added (US government AI/chip equity stakes — announced deals/no open dataset/industrial-policy nexus, adjacent to Gulf-SWF reject; AI data-center lobbying/federal-support trackers — subset of logged LDA find 08-20 / advocacy, indirect nexus). gemmozero/Public Citizen already rejected -->
<!-- Rejected delta 2026-12-21 (frontier 5): 0 added (null day — GovChat watch unchanged [no open release]; AI-FOIA requests pending/not a corpus; HHS Radical-Transparency portal off-object [AI-processes-FOIA]; House AI hearings = logged 09-02; HF gao-reports empty) -->
<!-- Rejected delta 2026-12-22 (frontier 6): 0 added (null day — Anthropic/Promptfoo/Rozado bias evals = logged TrackingAI/Rozado + "bias-trackers redux" reject 12-02; GRAIL/Purdue = logged PDID + refresh; Synthetic-Politics/art/museum already rejected/non-datasets) -->
<!-- Rejected delta 2026-12-23 (frontier 7): 0 added (null day — EU AI Office Art-73 incident register watch unchanged [no public register]; AI Forensics EU-chatbot audit constructed/logged genre 08-21; Rajasthan Zenodo = journal article; Brennan/ISD US-focused constructed audits) -->
<!-- Rejected delta 2026-12-24 (frontier 8): 1 added (JRC AIM-WORK + Eurofound-ELA EU algorithmic-management datasets — stated-preference worker surveys, constructed/claimed working-paper replication, not exhaust; EU not US-labor core). Equitable Growth/ILO/Oxford = analyses/toolkits; registry + CA SB 951 watches unchanged -->
<!-- Rejected delta 2026-12-25 (frontier 9): 0 added (null day — fresh DAO-governance datasets MSR-2026/Mendeley h8fmc8w45s = human voting, no AI nexus [rule 6, Snapshot/Tally seed genre]; DAO-AI logged reject 11-25; proxy AI data = 12-15 refresh) -->

---

## Active research agenda — AI × the three layers

**AI focus (hard gate).** The hunt now targets **AI's role in political systems**.
Every find must have a clear **AI nexus** — it reveals how AI systems behave, how AI
is built/deployed/governed, or how AI is reshaping the layers below. A dataset with
no AI connection is dead on arrival, however behaviorally rich (see HARNESS anti-slop
rule 6). Relevance is scored against this agenda (rubric criterion **e**): a find must
be AI-relevant *and* cleanly hit one layer.

- **Information** — how political information is produced, distributed, and
  distorted: persuasion, advertising, media, disclosure, strategic communication.
  *AI angle:* AI-generated/AI-optimized persuasion, synthetic media and deepfakes,
  chatbot/LLM outputs and logs, automated content and its detection.
- **Representation** — how citizen preferences and voices get expressed and
  aggregated into collective choice: elections, participation, deliberation,
  constituent contact, campaign finance. *AI angle:* AI in campaigning and
  deliberation, algorithmic constituent contact, AI-mediated civic participation.
- **Governance** — how institutions make, contest, and enforce binding decisions:
  courts, agencies, legislatures, procurement, corporate and DAO governance.
  *AI angle:* algorithmic decision-making in institutions, AI procurement, AI law
  and regulation, model governance, audits, and incident reporting.

*Historical note:* finds logged before the 2026-08-11 AI-focus pivot predate this
gate and are kept for collision-detection; they are not a template for new finds.

The Willis rubric (used every run in Phase 2):

1. **Optimized-under-pressure / behaviorally revealed** — revealed behavior under
   stakes, not stated preference.
2. **Incidentally accumulated / longitudinal** — a byproduct that piled up, not
   assembled to be studied.
3. **Unclaimed** — Google Scholar shows little prior academic use (required check).
4. **Panel-able** — repeated observations of the same units over time.
5. **Maps to a layer** — Information, Representation, or Governance.

Score 1–5 each, 25 max. Kill anything < 18/25.
