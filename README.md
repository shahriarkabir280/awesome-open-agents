# Awesome Open Agents

A curated list of open-source AI agents that do real work for people and businesses, grouped by whom they act for:

- **Personal agents** act for one person. They run all the time, keep that person's memory, use tools such as email, calendar, messages and the browser, and can take messages from others.
- **Service agents** offer one service that other people, agents or businesses use: research, writing, translation, documents, data, marketing, sales and more.
- **Organization agents** are a business's own front desk or back office: support desks, receptionists, shop and hotel assistants, and internal helpdesks.

Each entry was checked on its repository in December 2026: the license, recent activity, which models it works with, and how to talk to it. Licenses and projects change, so check the repository before you use one.

**Not listed:** coding agents, agent frameworks and SDKs, tutorials, toy demos, and plain tool servers that do no reasoning of their own.

**License key:** ✅ permissive (MIT, Apache-2.0, BSD, MPL). ⚠️ copyleft (AGPL, GPL): fine to run unchanged; if you change it and offer it over a network, you must publish your changes. ❌ restrictive (non-commercial, source-available, or extra terms).

**Interface:** A2A is the Agent2Agent protocol. MCP is the Model Context Protocol. "Library" means there is no server of its own, so you add a thin API around it.

## Contents

- [Personal agents](#personal-agents)
  - [Always-on personal agents](#always-on-personal-agents)
  - [Agents for one task](#agents-for-one-task)
  - [Personal AI apps](#personal-ai-apps)
- [Service agents](#service-agents)
  - [Research](#research)
  - [Writing](#writing)
  - [Summaries, transcripts and meetings](#summaries-transcripts-and-meetings)
  - [Slides and diagrams](#slides-and-diagrams)
  - [Translation](#translation)
  - [Documents and data extraction](#documents-and-data-extraction)
  - [Data and analytics](#data-and-analytics)
  - [Marketing and media](#marketing-and-media)
  - [Sales and leads](#sales-and-leads)
  - [Finance and bookkeeping](#finance-and-bookkeeping)
  - [Legal](#legal)
  - [Hiring and careers](#hiring-and-careers)
  - [Education](#education)
  - [Travel](#travel)
  - [Shipping](#shipping)
  - [Procurement and bids](#procurement-and-bids)
  - [Construction](#construction)
  - [Health information](#health-information)
  - [Real estate](#real-estate)
  - [Browser tasks](#browser-tasks)
  - [News and fact-checking](#news-and-fact-checking)
- [Organization agents](#organization-agents)
  - [Support desks and knowledge](#support-desks-and-knowledge)
  - [Receptionists and voice](#receptionists-and-voice)
  - [Shops and commerce](#shops-and-commerce)
  - [Restaurants](#restaurants)
  - [Clinics](#clinics)
  - [Property management](#property-management)
  - [Hotels](#hotels)
  - [Inside a company](#inside-a-company)
- [Cloud-bound samples](#cloud-bound-samples)
- [Platforms for building agents](#platforms-for-building-agents)
- [Agents that already speak A2A](#agents-that-already-speak-a2a)
- [Still missing](#still-missing)
- [Not listed, and why](#not-listed-and-why)
- [Contributing](#contributing)

## Personal agents

### Always-on personal agents

| Agent | What it does | License | Interface | Notes |
|---|---|---|---|---|
| [OpenClaw](https://github.com/openclaw/openclaw) | Personal assistant in 20+ chat apps, with memory, tools and skills | ✅ MIT | A2A, OpenAI-compatible API, MCP | The most mature. Run its tools in a sandbox; third-party skills are a supply-chain risk. |
| [Hermes Agent](https://github.com/NousResearch/hermes-agent) | Personal agent that improves itself: memory, skills, chat gateway | ✅ MIT | A2A plugin, OpenAI-style API, MCP | Works with any provider |
| [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw) | Personal agent in one Rust binary, 30+ channels, approval gates | ✅ MIT or Apache-2.0 | A2A, HTTP/WebSocket gateway, MCP | Very active; pre-1.0 |
| [nanobot](https://github.com/HKUDS/nanobot) | Lightweight personal agent: chat apps, email, web UI | ✅ MIT | WebSocket API, MCP | Under 1 GB; runs on local models |
| [NullClaw](https://github.com/nullclaw/nullclaw) | Tiny personal agent (about 1 MB), 19 channels, sandboxing | ✅ MIT | A2A, MCP | No release since May 2026 |
| [OpenCrabs](https://github.com/opencrabs/opencrabs) | Personal agent with secure defaults | ✅ MIT | A2A, MCP | No telemetry; listens on loopback unless an API key is set |
| [QwenPaw](https://github.com/agentscope-ai/QwenPaw) | Personal agent from the AgentScope team, local or cloud models | ✅ Apache-2.0 | A2A (plugin), MCP | Sends usage data once per version unless you opt out |
| [Moltis](https://github.com/moltis-org/moltis) | Personal agent with Gmail, email and CalDAV built in, sandboxed | ✅ MIT | Gateway, MCP | |
| [IronClaw](https://github.com/nearai/ironclaw) | Security-first personal agent, WASM and Docker sandbox | ✅ MIT or Apache-2.0 | Web gateway, webhooks, MCP | No telemetry |
| [RsClaw](https://github.com/rsclaw-ai/rsclaw) | Personal agent in Rust with an OpenClaw migration tool | ✅ Apache-2.0 | A2A | Docs partly in Chinese |
| [NanoClaw](https://github.com/nanocoai/nanoclaw) | Personal agent made to be forked and changed | ✅ MIT | Chat apps, MCP | Claude by default; its WhatsApp client is unofficial |
| [PicoClaw](https://github.com/sipeed/picoclaw) | Small personal agent in Go | ✅ MIT | Gateway, MCP | Not for production before v1.0, per its README |
| [OwnPilot](https://github.com/ownpilot/OwnPilot) | Personal agent with heartbeat tasks and a budget per cycle | ✅ MIT | HTTP API, chat apps, MCP | Small project |
| [microclaw](https://github.com/microclaw/microclaw) | Personal agent in Rust | ✅ MIT | Webhook, chat apps, MCP | Small project |
| [zeph](https://github.com/bug-ops/zeph) | Personal agent in Rust | ✅ MIT | A2A (server build) | Small project |
| [Bitterbot](https://github.com/Bitterbot-AI/bitterbot-desktop) | Desktop personal agent | ✅ MIT | A2A (opt-in), OpenAI-compatible API | Includes a crypto wallet and payments; keep them off if you don't need them |
| [Nod](https://github.com/n8n-io/nod) | Personal agent with its own browser for chores; asks before acting | ✅ Apache-2.0 | Desktop, chat apps, MCP | Heavy; sends usage data by default |
| [Nextcloud Context Agent](https://github.com/nextcloud/context_agent) | Acts inside Nextcloud: email, Talk messages, calendar | ⚠️ AGPL-3.0 | Nextcloud | For Nextcloud users |
| [echo-agent](https://github.com/fuyuxiang/echo-agent) | Always-on personal agent | ⚠️ AGPL-3.0 | A2A | Docs in Chinese |
| [actual-ai](https://github.com/sakowicz/actual-ai) | Categorises transactions in Actual Budget | ✅ MIT | Scheduled job | Narrow |
| [CowAgent](https://github.com/zhayujie/CowAgent) | Personal agent in 12 channels, including WeChat through Tencent's official API (formerly chatgpt-on-wechat) | ✅ MIT | OpenAI-compatible API (runs the full agent), MCP | Mature; keep the consumer-subscription option off |
| [HybridClaw](https://github.com/HybridAIOne/hybridclaw) | Personal or team agent with office, CRM and finance skills; sandbox, approvals, audit trail | ✅ MIT | OpenAI-compatible API, MCP, chat apps, email | From Germany; optional hosted memory |
| [home-generative-agent](https://github.com/goruck/home-generative-agent) | Agent inside Home Assistant: controls devices, remembers, watches for anomalies, writes automations | ✅ MIT | Home Assistant | Runs on local models; useful for elder care; face recognition is optional |
| [Clawbolt](https://github.com/mozilla-ai/clawbolt) | Assistant for tradespeople over SMS, iMessage and Telegram: rates, job notes, estimates, invoices | ✅ Apache-2.0 | Chat apps | Archived in 2026; pin the last release |

### Agents for one task

| Agent | What it does | License | Notes |
|---|---|---|---|
| [Inbox Zero](https://github.com/elie222/inbox-zero) | Email assistant: labels, reply drafts | ⚠️ AGPL-3.0 with extra terms | Read the extra terms |
| [Khoj](https://github.com/khoj-ai/khoj) | Personal assistant with research and automations | ⚠️ AGPL-3.0 | |
| [Rowboat](https://github.com/rowboatlabs/rowboat) | Assistant with a memory of email, meetings and Slack | ✅ Apache-2.0 | Telemetry present |

### Personal AI apps

These answer when opened but don't run on their own. Several work well behind a service API.

| App | What it does | License |
|---|---|---|
| [Open Notebook](https://github.com/lfnovo/open-notebook) | Private NotebookLM alternative: notes, research, podcasts; full REST API | ✅ MIT |
| [SurfSense](https://github.com/MODSetter/SurfSense) | Knowledge assistant over your documents | ✅ Apache-2.0 |
| [Paperless-AI](https://github.com/clusterzx/paperless-ai) | Files your documents and answers questions about them (Paperless-ngx) | ✅ MIT |
| [paperless-gpt](https://github.com/icereed/paperless-gpt) | LLM vision OCR and tagging for Paperless-ngx | ✅ MIT |
| [GymCoach](https://github.com/gymcoach-app/gymcoach) | Workout tracker with an AI coach | ✅ MIT |
| [ironm](https://github.com/thetahealth/ironm) | AI fitness coach: training, food, sleep | ✅ Apache-2.0 |
| [Kai](https://github.com/SimonSchubert/Kai) | Phone and desktop assistant with memory | ✅ Apache-2.0 |
| [Eigent](https://github.com/eigent-ai/eigent) | Desktop "cowork" app with scheduled tasks | ✅ Apache-2.0 |
| [LobsterAI](https://github.com/netease-youdao/LobsterAI) | Desktop agent you can reach from chat apps | ✅ MIT |
| [Sure](https://github.com/we-promise/sure) | Budget and net-worth app with an AI assistant | ⚠️ AGPL-3.0 |
| [FreeLingo](https://github.com/artcc/freelingo) | Language tutor with voice practice | ⚠️ AGPL-3.0 |
| [Family-OS](https://github.com/onurceri/family-os) | Family organizer: AI suggests, people approve | ⚠️ AGPL-3.0 |
| [open-mechanic](https://github.com/speed785/open-mechanic) | Car OBD-II readings to plain-English diagnosis (needs an adapter) | ✅ MIT |
| [CarWatch](https://github.com/ThinkOffApp/CarWatch) | The car as an offline chat agent on a Raspberry Pi | ⚠️ AGPL-3.0 |

## Service agents

### Research

| Agent | What it does | License | Interface | Notes |
|---|---|---|---|---|
| [GPT Researcher](https://github.com/assafelovic/gpt-researcher) | Research reports with sources | ✅ Apache-2.0 | HTTP/WebSocket API, MCP | Needs a search API key |
| [Local Deep Research](https://github.com/LearningCircuit/local-deep-research) | Research reports with sources, fully local | ✅ MIT | Web UI | Runs on Ollama; no telemetry |
| [Vane](https://github.com/ItzCrazyKns/Vane) | Answer engine with sources (formerly Perplexica) | ✅ MIT | HTTP API | Runs on local models |
| [company-research-agent](https://github.com/guy-hartstein/company-research-agent) | Company name in, sourced briefing out | ✅ Apache-2.0 | HTTP `POST /research` | Stateless; needs a search API key |
| [paper-qa](https://github.com/Future-House/paper-qa) | Answers with citations from scientific papers | ✅ Apache-2.0 | Library, CLI | |
| [DeerFlow](https://github.com/bytedance/deer-flow) | Research, reports and slides | ✅ MIT | Web UI, MCP | Heavy; also writes code |
| [Kotaemon](https://github.com/Cinnamon/kotaemon) | Questions over documents | ✅ Apache-2.0 | Web UI | Slowing |
| [Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | Market and strategy research | ✅ MIT | API, MCP | Use for research only, never automatic trading |
| [TradingAgents](https://github.com/TauricResearch/TradingAgents) | Team of analyst agents studies a stock | ✅ Apache-2.0 | CLI | Not financial advice |
| [daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | Stock in, daily analysis report out | ✅ MIT | FastAPI, chat apps | Not financial advice |
| [dexter-jp](https://github.com/edinetdb/dexter-jp) | Research on Japanese listed companies | ✅ MIT | CLI | Needs an EDINET DB key |
| [FinRobot](https://github.com/AI4Finance-Foundation/FinRobot) | Equity research reports | ✅ Apache-2.0 | | Platform-like |
| [Financial Advisor](https://github.com/google/adk-recipes/tree/main/contrib/python/financial-advisor) | Market analysis, strategy and risk notes for a ticker | ✅ Apache-2.0 | ADK HTTP API | Google sample; Gemini; not financial advice |

### Writing

| Agent | What it does | License | Interface | Notes |
|---|---|---|---|---|
| [Fabric](https://github.com/danielmiessler/Fabric) | 200+ patterns: summarise, rewrite, extract, YouTube | ✅ MIT | CLI, REST (`fabric --serve`) | One small binary |
| [OpenDraft](https://github.com/federicodeponte/opendraft) | Papers, literature reviews, thesis chapters with checked citations | ✅ MIT | CLI | |
| [show-me-the-story](https://github.com/Nigh/show-me-the-story) | Long fiction: outlines, chapters, revision | ✅ MIT | Web UI | One small Go binary |

### Summaries, transcripts and meetings

| Agent | What it does | License | Interface | Notes |
|---|---|---|---|---|
| [summarize](https://github.com/steipete/summarize) | URL, YouTube, podcast or file to summary | ✅ MIT | CLI with JSON output | |
| [content-core](https://github.com/lfnovo/content-core) | Read and summarise any URL or file | ✅ MIT | Library, CLI, MCP | |
| [AI-Video-Transcriber](https://github.com/wendy7756/AI-Video-Transcriber) | Video or podcast to transcript, summary and translation | ✅ Apache-2.0 | HTTP API | Downloads may break video platforms' terms |
| [Minute](https://github.com/i-dot-ai/minute) | Meeting recording to minutes (UK government AI team) | ✅ MIT | HTTP API | Incubation; cloud transcription |
| [Vexa](https://github.com/Vexa-ai/vexa) | Meeting bots for Meet, Teams and Zoom with live transcripts | ✅ Apache-2.0 | REST, WebSocket | Transcription needs a GPU or a hosted token |

### Slides and diagrams

| Agent | What it does | License | Interface | Notes |
|---|---|---|---|---|
| [Presenton](https://github.com/presenton/presenton) | Slides from a topic, document or template | ✅ Apache-2.0 | HTTP API, MCP | Anonymous telemetry on by default |
| [slide-deck-ai](https://github.com/barun-saha/slide-deck-ai) | Topic to PowerPoint | ✅ MIT | Library, CLI | |
| [Paper2Slides](https://github.com/HKUDS/Paper2Slides) | Paper to slides or poster | ✅ MIT | CLI, API | |
| [PPTAgent](https://github.com/icip-cas/PPTAgent) | Slide generation with reflection | ✅ MIT | MCP, CLI | Prefers a vision model |
| [MultiAgentPPT](https://github.com/johnson7788/MultiAgentPPT) | Slides by a team of agents | ✅ MIT | A2A, MCP | Demo-grade |
| [next-ai-draw-io](https://github.com/DayuanJiang/next-ai-draw-io) | Text to draw.io diagrams | ✅ Apache-2.0 | MCP, web | |

### Translation

| Agent | What it does | License | Interface | Notes |
|---|---|---|---|---|
| [DocuTranslate](https://github.com/xunbu/docutranslate) | PDF, Word, Excel, EPUB and subtitle translation | ✅ MPL-2.0 | REST, MCP | |
| [VideoLingo](https://github.com/Huanshere/VideoLingo) | Video subtitles, translation and dubbing | ✅ Apache-2.0 | Local HTTP API | Needs a GPU |
| [llm-subtrans](https://github.com/machinewrapped/llm-subtrans) | Subtitle translation | ✅ MIT | CLI | |
| [bilingual_book_maker](https://github.com/yihong0618/bilingual_book_maker) | Book and document translation | ✅ MIT | CLI | Only for material you have rights to |
| [PDFMathTranslate](https://github.com/PDFMathTranslate/PDFMathTranslate) | PDF translation that keeps the layout | ⚠️ AGPL-3.0 | UI, CLI | |

### Documents and data extraction

| Agent | What it does | License | Interface | Notes |
|---|---|---|---|---|
| [LangExtract](https://github.com/google/langextract) | Text to structured data, tied to the source | ✅ Apache-2.0 | Library | Works with local models |
| [ExtractThinker](https://github.com/enoch3712/ExtractThinker) | Invoice, ID and KYC document extraction | ✅ Apache-2.0 | Library | |
| [docext](https://github.com/NanoNets/docext) | Invoice and ID fields, on your own server | ✅ Apache-2.0 | REST | GPU |
| [llm-scraper](https://github.com/mishushakov/llm-scraper) | Web page to typed data | ✅ MIT | Library | |
| [ScrapeGraphAI](https://github.com/ScrapeGraphAI/Scrapegraph-ai) | Web page to JSON | ✅ MIT | Library | Telemetry on by default |
| [Unstract](https://github.com/Zipstack/unstract) | Any document to JSON over an API | ⚠️ AGPL-3.0 | REST, MCP | Heavy |

### Data and analytics

| Agent | What it does | License | Interface | Notes |
|---|---|---|---|---|
| [DeepAnalyze](https://github.com/ruc-datalab/DeepAnalyze) | Data files and a question in, analysis report out | ✅ MIT | API, CLI | Runs code, so sandbox it; GPU for its model |
| [DB-GPT](https://github.com/eosphoros-ai/DB-GPT) | Data agents over databases | ✅ MIT | Web, API | |

### Marketing and media

| Agent | What it does | License | Interface | Notes |
|---|---|---|---|---|
| [MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) | Topic to short promo video | ✅ MIT | REST | Check stock-footage licensing |
| [AiToEarn](https://github.com/yikart/AiToEarn) | AI content posted to social platforms | ✅ MIT | Web UI | Platform terms |
| [ViMax](https://github.com/HKUDS/ViMax) | Idea or script to video | ✅ MIT | CLI, MCP, web | Cost per video |
| [AI-Youtube-Shorts-Generator](https://github.com/Anil-matcha/AI-Youtube-Shorts-Generator) | Long video to shorts | ✅ MIT | CLI | |
| [AI SEO Audit Team](https://github.com/fetchai/innovation-lab-examples/tree/main/google-adk/ai_seo_audit_team) | URL in, SEO audit report out | ✅ MIT | uAgents (Fetch.ai) | Sample; Gemini; needs Firecrawl |
| [GBP Autopilot](https://github.com/tanzeeldevAi/google-business-profile-ai-automation) | Local business review replies and Google profile posts | ✅ MIT | CLI | Needs each business's Google access |
| [podcast-creator](https://github.com/lfnovo/podcast-creator) | Text to multi-voice podcast | ✅ MIT | Library | Text-to-speech cost |
| [Postiz](https://github.com/gitroomhq/postiz-app) | Social media scheduling with AI | ⚠️ AGPL-3.0 | | |
| [OpenMontage](https://github.com/OpenMontageInc/OpenMontage) | Plain request to a produced video | ⚠️ AGPL-3.0 | | |

### Sales and leads

| Agent | What it does | License | Interface | Notes |
|---|---|---|---|---|
| [AgentSDR](https://github.com/Kandid-ai/AgentSDR) | Outreach by email, LinkedIn and WhatsApp; drafts every reply | ✅ MIT | Web, MCP | Young; LinkedIn automation risks LinkedIn's terms |
| [OpenOutreach](https://github.com/eracle/OpenOutreach) | Finds people who fit a product and emails them | ✅ Apache-2.0 | CLI | |
| [meeting-prep-agent](https://github.com/tavily-ai/meeting-prep-agent) | Sales meeting preparation | ✅ MIT | HTTP | Demo quality |

### Finance and bookkeeping

| Agent | What it does | License | Interface |
|---|---|---|---|
| [TaxHacker](https://github.com/vas3k/TaxHacker) | Receipts, invoices and transactions for freelancers and small businesses | ✅ MIT | Web UI |

### Legal

| Agent | What it does | License | Interface | Notes |
|---|---|---|---|---|
| [OpenContracts](https://github.com/Open-Source-Legal/OpenContracts) | Contract and clause analysis with cited answers | ✅ MIT | REST, GraphQL, MCP | Heavy |
| [LawGlance](https://github.com/lawglance/lawglance) | Legal Q&A over Indian law | ✅ Apache-2.0 | API | India only |

### Hiring and careers

| Agent | What it does | License | Interface | Notes |
|---|---|---|---|---|
| [Resume-Matcher](https://github.com/srbhr/Resume-Matcher) | Tailors a resume to a job, writes a cover letter | ✅ Apache-2.0 | FastAPI, MCP | Single-user database |
| [Aural](https://github.com/1146345502/aural-oss) | AI interviews by voice, chat or video | ✅ MIT | REST | Young |
| [FoloUp](https://github.com/FoloUp/FoloUp) | AI voice interviewer | ✅ MIT | Web UI | Needs several paid services |

### Education

| Agent | What it does | License | Interface |
|---|---|---|---|
| [DeepTutor](https://github.com/HKUDS/DeepTutor) | Personal tutor: knowledge base, quizzes, study plans | ✅ Apache-2.0 | Web UI, API |
| [OpenMAIC](https://github.com/THU-MAIC/OpenMAIC) | Topic or document to an interactive multi-agent class | ✅ MIT | Web, HTTP API |

### Travel

| Agent | What it does | License | Interface | Notes |
|---|---|---|---|---|
| [Paladio](https://github.com/Leandro-Juan/paladio) | Trip plans, flight and hotel deal watching | ⚠️ AGPL-3.0 | REST, MCP | Single maintainer |
| [AI Travel Agents](https://github.com/Azure-Samples/azure-ai-travel-agents) | Understands a trip request, suggests places, plans an itinerary (no booking) | ✅ MIT | MCP servers | Microsoft sample; Azure OpenAI or local models; heavy |
| [duffel-agent](https://github.com/fetchai/innovation-lab-examples/tree/main/duffel-agent) | Searches and books real flights through the Duffel API | ✅ MIT | uAgents | Sample; its payment check uses crypto, keep it off |

### Shipping

| Agent | What it does | License | Interface | Notes |
|---|---|---|---|---|
| [shipping-label-agent](https://github.com/fetchai/innovation-lab-examples/tree/main/pydantic-agent/shipping-label-agent) | Compares carrier rates (Shippo) and buys the label after the price is approved | ✅ MIT | uAgents | Fetch.ai sample; rates and labels, not tracking |

### Procurement and bids

| Agent | What it does | License | Interface | Notes |
|---|---|---|---|---|
| [ForgeFlow](https://github.com/JayleeBot/ForgeFlow) | Reads supplier replies to price requests (price breaks, lead time, MOQ, terms) and drafts follow-ups; a person approves | ✅ MIT | FastAPI | Claude only; Outlook through Microsoft Graph |
| [BidMaster-Pro](https://github.com/guangshu100/BidMaster-Pro) | Reads a tender, writes the bid, checks compliance | ⚠️ AGPL-3.0 | REST | Chinese tendering rules |

### Construction

| Agent | What it does | License | Interface | Notes |
|---|---|---|---|---|
| [OpenConstructionERP](https://github.com/datadrivenconstruction/OpenConstructionERP) | Takeoff from PDF, CAD, BIM or photos to bill of quantities and cost estimate, with an AI cost advisor | ⚠️ AGPL-3.0 | REST API, web | Active; any of ~20 model providers |

### Health information

| Agent | What it does | License | Interface | Notes |
|---|---|---|---|---|
| [MediGenius](https://github.com/Md-Emon-Hasan/MediGenius) | Medical information behind a fixed safety gate: crisis detection, refused topics, dosage checked against sources | ✅ MIT | FastAPI | Information, not diagnosis; review before any use |

### Real estate

| Agent | What it does | License | Interface | Notes |
|---|---|---|---|---|
| [PropVector](https://github.com/AleksNeStu/ai-real-estate-assistant) | Price analysis from similar sales, property search, Q&A | ✅ MIT | REST, WebMCP | Price data covers Poland |
| [conversational-property-finder](https://github.com/fetchai/innovation-lab-examples/tree/main/stripe-payment-agents/conversational-property-finder) | Property search in plain language over an MLS API | ✅ MIT | uAgents | Demo-grade; paid MLS key |
| [real-estate-search-agent](https://github.com/fetchai/innovation-lab-examples/tree/main/Claude%20Agent%20SDK/real-estate-search-agent) | Property search, results to Google Sheets | ✅ MIT | uAgents | Scrapes listing sites (their terms of service) |

### Browser tasks

| Agent | What it does | License | Interface | Notes |
|---|---|---|---|---|
| [Skyvern](https://github.com/Skyvern-AI/skyvern) | Fills forms, gets quotes, downloads invoices from portals | ⚠️ AGPL-3.0 | REST, MCP | Telemetry on by default |

### News and fact-checking

| Agent | What it does | License | Interface | Notes |
|---|---|---|---|---|
| [LLM Auditor](https://github.com/google/adk-recipes/tree/main/contrib/python/llm-auditor) | Text in: claims checked on the web, report and corrected text out | ✅ Apache-2.0 | ADK HTTP API | Google sample; Gemini (uses Google Search) |
| [factpack](https://github.com/Horace-Maxwell/factpack) | News briefings checked against their sources | ✅ Apache-2.0 | Docker | Runs on local models |
| [Horizon](https://github.com/Thysrael/Horizon) | Daily briefing from RSS, Hacker News, Reddit and more | ✅ MIT | CLI, MCP | Runs as a batch job |
| [TrendRadar](https://github.com/sansan0/TrendRadar) | Trend monitoring with AI analysis | ⚠️ GPL-3.0 | MCP | Mostly Chinese platforms |

## Organization agents

### Support desks and knowledge

| Agent | What it does | License | Interface | Notes |
|---|---|---|---|---|
| [DocsGPT](https://github.com/arc53/DocsGPT) | A business's support agent grounded in its own docs | ✅ MIT | OpenAI-compatible API, MCP, widget | Mature |
| [WeKnora](https://github.com/Tencent/WeKnora) | Knowledge Q&A and support agent with workspaces | ✅ MIT | REST, MCP, widget, chat apps | Heavy |
| [AgentDesk](https://github.com/huabeitech/agent-desk) | Knowledge-base answers, hand-off to a person, tickets | ✅ Apache-2.0 | Web chat | Docs mostly in Chinese |
| [NexusDesk](https://github.com/GroundedCoreAI/nexusdesk) | Customer-service "AI employee" | ✅ Apache-2.0 | UI, webhooks | Young |
| [FeedLog](https://github.com/linkcraftstudio/feedlog) | Support widget, knowledge base and feedback for SaaS | ✅ MIT | Widget | |
| [LibreDesk](https://github.com/abhinavxd/libredesk) | Helpdesk with an AI agent for live chat | ⚠️ AGPL-3.0 | API, webhooks | Mature |
| [Zammad](https://github.com/zammad/zammad) | Helpdesk with AI agents for ticket triage | ⚠️ AGPL-3.0 | REST | Triage, not customer chat |
| [Cossistant](https://github.com/cossistantcom/cossistant) | Support widget with AI agents | ⚠️ AGPL-3.0 | API | |

### Receptionists and voice

| Agent | What it does | License | Interface | Notes |
|---|---|---|---|---|
| [LobbyStack](https://github.com/lobbystack/lobbystack) | Receptionist for clinics, salons and restaurants: calls, chat, booking | ✅ MIT (since September 2026) | REST, MCP | Young; voice needs OpenAI |
| [AI-native callcenter](https://github.com/rasonyang/ai-native-callcenter) | Answers a business's phone calls; a person can take over | ✅ Apache-2.0 | HTTP API | Telephony setup needed |
| [Aiva](https://github.com/7XLabs/Aiva) | Receptionist on phone, web chat, SMS and WhatsApp | ✅ MIT | Webhooks | Very new |
| [Linedesk](https://github.com/linedesk/linedesk) | Voice receptionist with Shopify orders during calls | ✅ MIT | OpenAPI, MCP | Very new |
| [WhatsApp Receptionist](https://github.com/Hiberius/whatsapp-receptionist) | WhatsApp booking for clinics and salons | ✅ MIT | WhatsApp | Claude only |
| [AI Receptionist](https://github.com/kirklandsig/AIReceptionist) | Phone receptionist for small businesses | ⚠️ AGPL-3.0 | Voice | OpenAI Realtime only |
| [AVA](https://github.com/hkjarral/AVA-AI-Voice-Agent-for-Asterisk) | Phone receptionist on Asterisk or FreePBX: transfers, voicemail, calendar booking | ✅ MIT | Admin API, MCP, outbound A2A | Can run fully local; needs a PBX |
| [Vocero CRM](https://github.com/kevinrivm/vocero-crm) + [Nea](https://github.com/kevinrivm/nea-agent) | Qualifies leads and books appointments over WhatsApp, Instagram, Messenger and TikTok | ✅ MIT | REST | Official Meta API; Spanish docs; young |
| [fazer.ai agents](https://github.com/fazer-ai/agents) | WhatsApp front desk: scheduling, quotes, billing, hand-off (Brazil) | ✅ Apache-2.0 | REST, MCP, webhooks | Open core; check self-hosting without an account |

Note: LobbyStack moved from AGPL-3.0 to MIT on 2026-09-16. Versions before that date are AGPL-3.0.

### Shops and commerce

| Agent | What it does | License | Interface | Notes |
|---|---|---|---|---|
| [Retail Catalog Enrichment](https://github.com/NVIDIA-AI-Blueprints/Retail-Catalog-Enrichment) | Product image to listings in 10 languages, FAQ and policy check | ✅ Apache-2.0 | HTTP | Check model and API terms |
| [Enthusiast](https://github.com/upsidelab/enthusiast) | Catalogue enrichment, orders from purchase orders, invoices | ✅ MIT | API | Shopify, WooCommerce, Medusa |
| [commerce-agents](https://github.com/anthropics/commerce-agents) | Shopping agent for customers and a merchant back office | ✅ Apache-2.0 | Local HTTP API | A reference blueprint; Claude only |
| [DeskcommCRM](https://github.com/melgarafael/DeskcommCRM) | AI sales agents on WhatsApp inside a CRM | ✅ MIT | WhatsApp | Unofficial WhatsApp client |
| [ZapFlow](https://github.com/matheusmongarde/zapflow) | WhatsApp CRM with AI agents, Pix payments and scheduling (Brazil) | ✅ MIT | REST, MCP | Very new; use the official Meta API mode |
| [whatsapp-chatbot](https://github.com/bibinprathap/whatsapp-chatbot) | Restaurant ordering over WhatsApp | ✅ MIT | WhatsApp | Unofficial WhatsApp client |

### Restaurants

| Agent | What it does | License | Interface | Notes |
|---|---|---|---|---|
| [mcp-agent-langchainjs](https://github.com/Azure-Samples/mcp-agent-langchainjs) | A whole burger shop: orders API, MCP server and an ordering agent | ✅ MIT | HTTP API, MCP | Microsoft sample; runs on Ollama or any OpenAI-compatible model; demo menu |

### Clinics

| Agent | What it does | License | Interface | Notes |
|---|---|---|---|---|
| [healthcare-appointment-agent](https://github.com/awslabs/agentcore-samples/tree/main/02-use-cases/01-conversational-agents/healthcare-appointment-agent) | Immunization status, open slots and booking over FHIR R4 | ✅ Apache-2.0 | MCP | AWS sample; built for HealthLake; health data |
| [OpenVPM](https://github.com/evangauer/openvpm) | Vet practice software with an AI agent: patients, summaries, overdue vaccines, booking | ⚠️ AGPL-3.0 | REST `/api/v1`, webhooks | Dose suggestions must be checked by a person |

### Property management

| Project | What it does | License | Notes |
|---|---|---|---|
| [Condo](https://github.com/open-condo-software/condo) | Property-management software with AI flows: ticket and notice rewriting, questions over files | ✅ MIT | AI features rather than an agent; heavy |

### Hotels

| Agent | What it does | License | Interface |
|---|---|---|---|
| [Kamra PMS](https://github.com/Kamra-PMS/kamra-pms) | Hotel system with a front-desk assistant | ✅ Apache-2.0 | REST, MCP |

### Inside a company

| Agent | What it does | License | Interface | Notes |
|---|---|---|---|---|
| [Onyx](https://github.com/onyx-dot-app/onyx) | Internal knowledge, HR and IT helpdesk agent | ✅ MIT (outside `ee/`) | API, MCP | Heavy; a lite mode exists |
| [Datus-agent](https://github.com/Datus-ai/Datus-agent) | Ask-your-data agent with a semantic layer | ✅ Apache-2.0 | REST, MCP, CLI | |
| [nao](https://github.com/getnao/nao) | Agentic BI | ✅ Apache-2.0 with enterprise parts | UI, Slack, MCP | |
| [Frappe Assistant Core](https://github.com/buildswithpaul/Frappe_Assistant_Core) | Assistant for ERPNext businesses | ⚠️ AGPL-3.0 | MCP | |

## Cloud-bound samples

Complete agents from cloud vendors that need that vendor's services or run on sample data. Good starting points, not ready to run elsewhere.

| Sample | What it does | Ties |
|---|---|---|
| [Event-driven claims agent](https://github.com/awslabs/agentcore-samples/tree/main/02-use-cases/02-workflow-automation-agents/event-driven-claims-agent) | Insurance claim triage and routing | AWS (Bedrock, Lambda, DynamoDB); synthetic claims |
| [adk-recipes](https://github.com/google/adk-recipes) | Loan underwriting, retail product search, brand search optimization | Google Cloud (Gemini, Firestore, BigQuery, Vertex) |
| [Banking assistant](https://github.com/Azure-Samples/agent-openai-java-banking-assistant) | Balances, transactions, paying invoices from a scan | Azure OpenAI; demo services |
| [Customer chatbot accelerator](https://github.com/microsoft/customer-chatbot-solution-accelerator) | Support widget for shop, hospital and bank scenarios | Azure (Foundry Agent Service, Cosmos DB) |

## Platforms for building agents

Not agents themselves; you build agents on them.

| Platform | For | License |
|---|---|---|
| [Dograh](https://github.com/dograh-hq/dograh) | Voice agents | ✅ BSD-2-Clause |
| [Tiledesk](https://github.com/Tiledesk/tiledesk) | Website and messaging bots | ✅ MIT |
| [RAGFlow](https://github.com/infiniflow/ragflow) | Knowledge-base agents | ✅ Apache-2.0 |
| [OpenFang](https://github.com/RightNow-AI/openfang) | Agent operating system with A2A | ✅ Apache-2.0 |
| [OpenJarvis](https://github.com/open-jarvis/OpenJarvis) | Personal-agent harness | ✅ Apache-2.0 |
| [OpenLivery](https://github.com/sarrazola/openlivery) | WhatsApp agents for agencies | ✅ MIT |
| [Yosemite Crew](https://github.com/YosemiteCrew/Yosemite-Crew) | Animal-health software with MCP | ⚠️ AGPL-3.0 |
| [massing](https://github.com/ibuilder/massing) | BIM and general-contractor portal | ✅ MIT |
| [OpenTakeoff](https://github.com/Kentucky-ai/opentakeoff) | Construction takeoff and estimating (AI from a paid marketplace) | ⚠️ AGPL-3.0 |

## Agents that already speak A2A

Ready to talk to other agents over the Agent2Agent protocol without an adapter: OpenClaw, Hermes Agent (plugin), ZeroClaw, NullClaw, OpenCrabs, RsClaw, QwenPaw (plugin), zeph, Bitterbot, echo-agent, MultiAgentPPT and AVA (outbound). So far A2A shows up mostly in personal agents. We found no mature service or organization agent that ships with it.

## Still missing

No good open-source agent was found for these yet. Contributions are welcome.

- Restaurant reservations (ordering exists; see Restaurants)
- Clinic intake forms and prescription refills
- Shipment tracking and delivery scheduling
- Sales proposals, quotes and call analysis
- Email campaigns
- Real-estate listing writing and viewing booking
- Hotel concierge
- Insurance and banking agents that aren't tied to one cloud
- Farm advice, field-service dispatch, energy and utilities support
- Government benefits, immigration help, legal aid and nonprofit grant writing
- Accessibility (plain-language rewriting) and mobile-money assistants

## Not listed, and why

- **Non-commercial or source-available licenses:** GAIA, FamilyWell, Hexabot, Attendee, LogisticsX, microrealestate, SparkyFitness, Notifuse, Bytedesk.
- **Extra license terms:** Sparrow, Evo CRM, SQLBot, Ignitic, tgo.
- **Paid license needed:** Chatwoot's AI agent needs its enterprise license.
- **Archived or no longer maintained:** SalesGPT, Vanna, open_deep_research, STORM, Dataherald, Second-Me, OpenHealth, Mail-0/Zero, Dialoqbase, WebWhiz, JoyAgent-JDGenie, Loki.
- **Unofficial messaging clients:** KakaoTalk and WeChat login bridges.
- **Mental-health companions** without clinical review.
- **Terms-of-service risk:** tools that run on consumer chat subscriptions instead of API keys, and auto-posting or auto-apply bots.
- **No license file:** BettaFish, WriteHERE, dexter.
- **Frameworks or platforms rather than agents:** Botpress, Parlant, Agent Zero, smolagents, AgentScope, Qwen-Agent, MaxKB.

## Contributing

Pull requests are welcome. For a new entry, check the project's LICENSE file and recent activity, and say what it does in one line. Keep to agents that do real work for a person, as a service, or for a business.

## License

[CC0 1.0](LICENSE): no rights reserved.
