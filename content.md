# Content Reference

Content inventory, data models, and indexes for the bestofai.io directory.

## Content inventory

| Path | Count | Purpose |
|---|---|---|
| `content/tools/*.md` | ~2220 | One file per AI tool |
| `content/professionals/*.md` | ~538 | Profession pages aggregating tools |
| `content/categories/*.md` | ~142 | Auto-generated from `data/categories.yaml` |
| `data/categories.yaml` | 142 entries | Source of truth for category slugs/names/order |
| `content/companies/*.md` | ~775 | One file per AI company/lab |
| `content/hardware/*.md` | ~200 (target) | One file per GPU/AI accelerator |
| `content/models/*.md` | varies | One file per AI model/LLM |
| `content/skills/*.md` | ~318 | One file per Agent Skill for Claude/LLMs |
| `data/skill_categories.yaml` | 9 entries | Source of truth for skill category slugs/names/order |
| `content/help/*.md` | 9 | Help Center articles, listed at `/help/` |
| `content_es/**/*.md`, `content_fr/**/*.md`, `content_ja/**/*.md` | grows | Spanish, French, and Japanese translations; each mirrors `content/` path for path (see "Translations") |
| `data/*_es.yaml`, `data/*_fr.yaml` | overlays | Spanish and French `name` / `description` overlays for the category datasets, plus badge labels |
| `i18n/en.yaml`, `i18n/es.yaml`, `i18n/fr.yaml`, `i18n/ja.yaml` | ~750 keys | Every UI string used by the templates |

## Data model

### Tool (`content/tools/<slug>.md`)

Frontmatter only — no body content. The body is ignored unless present, in which case `layouts/tools/single.html` renders it inside `.prose` instead of the `description` field.

```yaml
---
title: 'Tool Name'
name: 'Tool Name'
subtitle: 'Short one-liner shown on cards (preferred over description truncation)'
slug: 'tool-slug'            # must match filename exactly
description: '1–2 sentences, factual.'
website: 'https://example.com'
logo_url: ''                 # optional; falls back to Google favicon API
category: 'category-slug'   # must match a slug in data/categories.yaml
category_name: 'Category Name'
company: 'company-slug'      # optional; must match a slug in content/companies/
price: 'Free|Freemium|Paid'
featured: false
rank: 5                      # 1-10 brand recognition; see add-ranks.py
alternatives: [slug-a, slug-b]  # slugs of competing tools; drives /alternatives/<slug>/
dead: true                   # optional; set only when the tool is discontinued (see below)
dead_reason: 'One plain sentence on what happened.'   # optional, only with dead
dead_date: 'YYYY-MM-DD'      # optional, only with dead; YYYY-MM or YYYY is fine when the day is unknown
date: 'YYYY-MM-DD'
tags: [tag1, tag2]           # added by add-tags.py; drives /tags/ taxonomy pages
---
```

**Discontinued tools.** Set `dead: true` (plus optional `dead_reason` and `dead_date`) when a tool has shut down, been sunset, or been absorbed into another product so the standalone tool is gone. Do not set it for tools that are merely renamed or acquired but still sold under the same name. Dead tools stay in the directory so their `/alternatives/` pages keep working, but they sort to the end of every list and show a ghost icon.

### Profession (`content/professionals/<slug>.md`)

```yaml
---
title: 'AI for <Profession>'
slug: 'profession-slug'
name: 'Profession Name'
subtitle: '...'
description: '...'
icon: '🗿'
sort_order: 47    # lower number = higher in nav; 0 = alphabetical after pinned ones
categories:       # list of category slugs — pulls all tools from these categories
  - 3d
  - animation
specific_tools:   # tool slugs built for this profession's own work; no limit; shown first
  - some-tool
general_tools:    # broadly useful tool slugs; max 10; shown second
  - chatgpt
---
```

**Related professions**: not a frontmatter field — `layouts/professionals/single.html` computes it at build time by ranking every other profession page by how many `categories` slugs it shares with the current one, then takes the top 10 (ties broken by page order). Shown as a "// related professions" section in place of the old flat "other professions" list. A profession with zero category overlap with any other page falls back to the full alphabetical list.

### Company (`content/companies/<slug>.md`)

One file per AI company/lab. Tools link to a company via the tool's `company:` field (a company slug), the same way tools link to a category. `layouts/companies/list.html` paginates all companies at 25/page; `layouts/companies/single.html` shows the company profile plus a grid of its tools.

```yaml
---
title: 'Company Name'
name: 'Company Name'
slug: 'company-slug'
subtitle: 'Short one-liner'
description: '1–3 sentences about what the company builds.'
website: 'https://example.com'
logo_url: ''            # optional; falls back to Google favicon API
founded: '2015'
headquarters: 'City, Country'
founders:
  - 'Founder Name'
ai_native: true         # true if founded around AI as the core product; false for established firms that added AI later
date: 'YYYY-MM-DD'
---
```

To link a tool to a company, add `company: 'company-slug'` to the tool's frontmatter.

### Hardware (`content/hardware/<slug>.md`)

One file per GPU or AI accelerator. `layouts/hardware/list.html` is a searchable/sortable/filterable directory at `/hardware/` (search box, type tabs, manufacturer filter, sort by price/VRAM/release date/popularity/A–Z). `layouts/hardware/single.html` renders a full spec sheet. A part links to its maker via `manufacturer:` (a company slug, same convention as a tool's `company:` field) — `layouts/companies/single.html` shows a "// hardware by {company}" grid on any company page that makes hardware.

```yaml
---
title: 'NVIDIA H100 SXM'
name: 'NVIDIA H100 SXM'
slug: 'nvidia-h100-sxm'
subtitle: 'Short one-liner'
description: '1–2 sentences, factual.'
manufacturer: 'nvidia'          # slug into content/companies/, required
type: 'Datacenter'              # Consumer | Workstation | Datacenter | Mobile | Embedded | Accelerator
architecture: 'Hopper'
release_date: 'YYYY-MM-DD'
process_node: '4nm'
msrp_usd: 30000                 # numeric USD; 0/omitted renders as "Contact for pricing"
vram_gb: 80
memory_type: 'HBM3'
memory_bus_bit: 5120
memory_bandwidth_gbps: 3350
core_count: 16896                # CUDA cores / stream processors / matrix units, vendor-specific
tensor_cores: 528                # optional
base_clock_mhz: 1590
boost_clock_mhz: 1980
tdp_watts: 700
fp32_tflops: 67                  # optional, used for perf-based sort
interface: 'PCIe 5.0 x16 / SXM5'
product_url: 'https://example.com/product'
logo_url: ''                     # optional; falls back to manufacturer favicon
rank: 10                         # 1-10 default sort weight, same convention as tools/companies
date: 'YYYY-MM-DD'
tags: [datacenter-gpu, hopper, hbm3]   # optional, shares the /tags/ taxonomy with tools
---
```

All numeric spec fields are optional — the single-page template skips any row left blank.

### Skill (`content/skills/<slug>.md`)

One file per GitHub repository that packages one or more Agent Skills (reusable `SKILL.md` instruction packages that teach Claude or another LLM how to handle a specific task). `layouts/skills/list.html` is a card grid at `/skills/` filterable by category and price, sorted by GitHub stars; `layouts/skills/single.html` renders a detail page. A skill repo links to its category via `skill_type`, which must match a `filter_value` in `data/skill_categories.yaml` — the same convention as a model's `model_type`.

Star counts come from two GitHub sources: `stars` is the repo's current total (`stargazers_count` from the REST API / repository search), used for ranking and display. `stars_this_week` is sourced from GitHub's newer privacy-safe [star history endpoint](https://docs.github.com/en/rest/activity/starring) (`GET /repos/{owner}/{repo}/stargazers/history`), which returns weekly star deltas without exposing individual stargazer identities — the most recent week's `total` field is used as a "stars this week" momentum stat. Re-run `scripts/generate-skills.py` periodically to refresh both figures; it stamps `stars_updated` with the fetch date.

If a repo bundles multiple distinct named skills, list each one in the page's **body** (Markdown below the frontmatter) rather than in `description` — `layouts/skills/single.html` renders `.Content` when present. Keep `description`/`subtitle` to a short factual one-liner about the repo as a whole; put the "skills in this repo" enumeration in the body as a bullet list.

```yaml
---
title: 'Repo Display Name'
name: 'Repo Display Name'
slug: 'owner-repo'
subtitle: 'Short one-liner about the repo'
description: '1–2 sentences, factual.'
author: 'owner-login'                        # GitHub org/user, plain text, not a company slug
skill_type: 'Development & Engineering'      # must match a filter_value in data/skill_categories.yaml
source_url: 'https://github.com/owner/repo'
compatible_with: ['Claude Code', 'Claude.ai', 'Claude API']
install: 'Clone the repo and copy the skill folder into ~/.claude/skills/'
price: 'Free'
open_source: true
license: 'MIT'                # optional, omit if unstated
stars: 282612                 # current total, from GitHub repo/search API
stars_this_week: 494          # most recent week's delta, from the GitHub star-history endpoint
stars_updated: 'YYYY-MM-DD'   # date the star figures were fetched
rank: 8                       # 1-10 default sort weight, same convention as tools/models (not used for list sorting — stars is)
date: 'YYYY-MM-DD'
tags: [agent-skills, github, development]
---

Body: a bullet list of the individual skills this repo contains, one by one, each with a short
factual description — e.g. `- **pdf** — extracts text and tables from PDF files.`
```

### Category (`data/categories.yaml`)

Single source of truth. `generate-categories.py` derives `content/categories/*.md` from this file — edit the YAML, not the generated Markdown.

```yaml
-
  id: 99
  name: 'My Category'
  description: 'Optional. Shown on category hero and in README.'
  slug: 'my-category'
  sort_order: 0   # 1–20 = pinned at top; 0 = alphabetical
```

### Help (`content/help/<slug>.md`)

Evergreen help/support articles, listed at `/help/`. Not chronological — sorted by `order`, not `date`. `layouts/help/list.html` renders the hub; `layouts/help/single.html` renders each article plus a cross-link list to the other help pages. The right sidebar shows a "Help Topics" nav in place of the usual "By Profession" list when browsing this section.

```yaml
---
title: 'Article Title'
slug: 'article-slug'        # must match filename
subtitle: 'One-liner shown on the hub card and article header'
order: 1                    # controls position in the hub list and sidebar nav
---
```

## Translations

Spanish lives in `content_es/`, French in `content_fr/`, and Japanese in `content_ja/`, one file per English file with the same relative path (`content/tools/chatgpt.md` → `content_es/tools/chatgpt.md`, `content_fr/tools/chatgpt.md`, and `content_ja/tools/chatgpt.md`). A page without a translation shows the English text under `/es/`, `/fr/`, or `/ja/` (noindex) until one exists. Rules for a translated file:

- Copy the English frontmatter. Translate only the text keys for that section: `subtitle`, `description`, `category_name`, `dead_reason` and the body for tools; `title`, `name`, `subtitle`, `description` for professions, help, journal and category pages; `subtitle`, `description` and the body for companies, hardware, models and skills. The full table is `TEXT_KEYS` in `scripts/i18n/rules.py`.
- Leave every other key identical: slugs, URLs, tags, `rank`, `price`, `model_type`, `hardware_type`, `skill_type`, `alternatives`, `specific_tools`, `general_tools`, dates and numbers. They drive filters and lookups.
- `category_name` must equal that category's translated `name` in `data/categories_es.yaml`, `data/categories_fr.yaml`, or `data/categories_ja.yaml`.
- Keep the body structure: same paragraphs, headings, links (same URLs, same order) and code blocks.
- Add `i18n_source` by running `python3 scripts/validate-translation.py --stamp --lang es <file>` (or `--lang fr` / `--lang ja`). It stores a hash of the English file, so `scripts/translation-status.py` can tell when the English changed afterwards.
- Style and terminology: `scripts/i18n/glossary-es.md`, `scripts/i18n/glossary-fr.md`, and `scripts/i18n/glossary-ja.md`.

Frontmatter-only stubs (`content/alternatives/`, `content/company-pages/`) are shared; `scripts/i18n/sync-stubs.py` writes the `content_es/company-pages/`, `content_fr/company-pages/`, and `content_ja/company-pages/` copies because Hugo adds no language prefix to an explicit `url:`.

## Adding content

**New tool:**
1. Create `content/tools/<slug>.md` with required frontmatter fields (`name`, `slug`, `description`, `website`, `category`, `category_name`, `price`).
2. Run `python3 scripts/generate-readme.py` to sync `README.md`.
3. Optionally run `python3 scripts/add-tags.py` to auto-tag it.

**New category:**
1. Add entry to `data/categories.yaml`.
2. Run `python3 scripts/generate-categories.py` to generate its `content/categories/<slug>.md`.
3. Run `python3 scripts/generate-readme.py` to sync `README.md`.

**New profession:**
Create `content/professionals/<slug>.md` — no script needed. Set `categories` to the list of existing category slugs to aggregate.

**New hardware:**
1. Add the part to `scripts/generate-gpus.py`'s curated list (or hand-author `content/hardware/<slug>.md` directly) with the frontmatter schema above. Set `manufacturer` to an existing slug in `content/companies/` (create one first if the maker isn't listed yet).
2. Run `python3 scripts/add-hardware-ranks.py` to assign a default `rank`.

**New skill:**
1. Add the entry to `scripts/generate-skills.py`'s `SKILLS` list (or hand-author `content/skills/<slug>.md` directly) with the frontmatter schema above. Set `skill_type` to an existing `filter_value` in `data/skill_categories.yaml` (add a category there first if it doesn't fit an existing one).
2. Run `python3 scripts/generate-skills.py` to regenerate the file.

---

## Index: Categories (142)

| Slug | Name |
|---|---|
| `3d` | 3D |
| `3d-printing` | 3D Printing |
| `academia` | Academia |
| `accessibility` | Accessibility |
| `ad-generator` | Ad Generator |
| `ai-agents` | AI Agents |
| `ai-companion` | AI Companion |
| `ai-directories` | AI Directories |
| `animation` | Animation |
| `api-tools` | API Tools |
| `app-builders` | App Builders |
| `ar-vr` | AR/VR |
| `architecture` | Architecture |
| `audio` | Audio |
| `automation` | Automation |
| `background-remover` | Background Remover |
| `biotech` | Biotech |
| `business-tools` | Business Tools |
| `calendar-scheduling` | Calendar Scheduling |
| `character-design` | Character Design |
| `chatbot-builders` | Chatbot Builders |
| `chatbots` | Chatbots |
| `cleantech` | CleanTech |
| `climate` | Climate |
| `cloud-management` | Cloud Management |
| `code-assistant` | Code Assistant |
| `compliance` | Compliance |
| `computer-vision` | Computer Vision |
| `construction` | Construction |
| `content-moderation` | Content Moderation |
| `contract-management` | Contract Management |
| `copywriting` | Copywriting |
| `crm` | CRM |
| `customer-support` | Customer Support |
| `cybersecurity` | Cybersecurity |
| `data` | Data |
| `data-labeling` | Data Labeling |
| `database-tools` | Database Tools |
| `dating` | Dating |
| `debugging` | Debugging |
| `devtools` | DevTools |
| `diagramming` | Diagramming |
| `document-ai` | Document AI |
| `documentation` | Documentation |
| `drug-discovery` | Drug Discovery |
| `dubbing` | Dubbing |
| `e-commerce` | E-Commerce |
| `email-assistants` | Email Assistants |
| `energy` | Energy |
| `events` | Events |
| `farming` | Farming |
| `fashion` | Fashion |
| `finance` | Finance |
| `fintech` | FinTech |
| `fitness` | Fitness |
| `fleet-management` | Fleet Management |
| `food` | Food |
| `gaming` | Gaming |
| `geospatial` | Geospatial |
| `government` | Government |
| `graphic-design` | Graphic Design |
| `healthcare` | Healthcare |
| `home-design` | Home Design |
| `hr` | HR |
| `identity` | Identity |
| `image-editing` | Image Editing |
| `image-generation` | Image Generation |
| `infographics` | Infographics |
| `insurance` | Insurance |
| `iot` | IoT |
| `job-tools` | Job Tools |
| `knowledge-management` | Knowledge Management |
| `language-learning` | Language Learning |
| `lead-generation` | Lead Generation |
| `learning-tools` | Learning Tools |
| `legal-assistants` | Legal Assistants |
| `local-search-engines` | Local Search Engines |
| `localization` | Localization |
| `logo-generator` | Logo Generator |
| `manufacturing` | Manufacturing |
| `market-research` | Market Research |
| `marketing` | Marketing |
| `medical-imaging` | Medical Imaging |
| `meeting-assistants` | Meeting Assistants |
| `meme-generator` | Meme Generator |
| `mental-health` | Mental Health |
| `mind-mapping` | Mind Mapping |
| `models` | Models |
| `music-generation` | Music Generation |
| `no-code` | No-Code |
| `nonprofit` | Nonprofit |
| `note-taking-apps` | Note-Taking Apps |
| `nutrition` | Nutrition |
| `observability` | Observability |
| `others` | Others |
| `parenting` | Parenting |
| `patent-tools` | Patent Tools |
| `personal-assistants` | Personal Assistants |
| `pets` | Pets |
| `podcast` | Podcast |
| `presentation` | Presentation |
| `privacy` | Privacy |
| `productivity` | Productivity |
| `project-management` | Project Management |
| `prompt-tools` | Prompt Tools |
| `reading` | Reading |
| `real-estate` | Real Estate |
| `recruiting` | Recruiting |
| `research-tools` | Research Tools |
| `resume-tools` | Resume Tools |
| `robotics` | Robotics |
| `sales-tools` | Sales Tools |
| `search-engines` | Search Engines |
| `sentiment-analysis` | Sentiment Analysis |
| `seo` | SEO |
| `social-media-tools` | Social Media Tools |
| `software-testing` | Software Testing |
| `space-tech` | Space Tech |
| `sports-analytics` | Sports Analytics |
| `spreadsheets` | Spreadsheets |
| `storytelling` | Storytelling |
| `supply-chain` | Supply Chain |
| `synthetic-data` | Synthetic Data |
| `talking-avatar-generator` | Talking Avatar Generator |
| `tax-accounting` | Tax & Accounting |
| `telemedicine` | Telemedicine |
| `text-to-speech` | Text to Speech |
| `transcription` | Transcription |
| `translator` | Translator |
| `travel` | Travel |
| `video` | Video |
| `video-editor` | Video Editor |
| `video-enhancer` | Video Enhancer |
| `video-generator` | Video Generator |
| `video-subtitling` | Video Subtitling |
| `voice-cloning` | Voice Cloning |
| `weather` | Weather |
| `web3` | Web3 |
| `website-builders` | Website Builders |
| `wellness` | Wellness |
| `workflow-automation` | Workflow Automation |
| `writing-assistants` | Writing Assistants |

---

## Index: Professions (213)

| Slug | Name |
|---|---|
| `3d-artists` | 3D Artists |
| `accountants` | Accountants |
| `aerospace-engineers` | Aerospace Engineers |
| `animators` | Animators |
| `anthropologists` | Anthropologists |
| `architects-software` | Software Architects |
| `architects` | Architects |
| `art-directors` | Art Directors |
| `athletes` | Athletes |
| `audiologists` | Audiologists |
| `automotive-engineers` | Automotive Engineers |
| `biologists` | Biologists |
| `biomedical-engineers` | Biomedical Engineers |
| `blockchain-developers` | Blockchain Developers |
| `brand-managers` | Brand Managers |
| `budget-analysts` | Budget Analysts |
| `business-owners` | Business Owners |
| `chefs` | Chefs |
| `chemists` | Chemists |
| `chiropractors` | Chiropractors |
| `civil-engineers` | Civil Engineers |
| `clinical-psychologists` | Clinical Psychologists |
| `clinical-researchers` | Clinical Researchers |
| `cloud-architects` | Cloud Architects |
| `coaches` | Life Coaches |
| `community-managers` | Community Managers |
| `compliance-officers` | Compliance Officers |
| `construction-managers` | Construction Managers |
| `consultants` | Consultants |
| `content-creators` | Content Creators |
| `content-strategists` | Content Strategists |
| `copywriters` | Copywriters |
| `corporate-trainers` | Corporate Trainers |
| `costume-designers` | Costume Designers |
| `creative-directors` | Creative Directors |
| `crisis-managers` | Crisis Managers |
| `customer-experience-managers` | Customer Experience Managers |
| `customer-success-managers` | Customer Success Managers |
| `customer-support-agents` | Customer Support Agents |
| `cybersecurity-analysts` | Cybersecurity Analysts |
| `cybersecurity-professionals` | Cybersecurity Professionals |
| `data-analysts` | Data Analysts |
| `data-engineers` | Data Engineers |
| `data-scientists` | Data Scientists |
| `data-visualization-specialists` | Data Visualization Specialists |
| `dentists` | Dentists |
| `designers` | Designers |
| `developers` | Developers |
| `devops-engineers` | DevOps Engineers |
| `digital-nomads` | Digital Nomads |
| `doctors` | Doctors |
| `drug-discovery-scientists` | Drug Discovery Scientists |
| `ecommerce-managers` | E-Commerce Managers |
| `economists` | Economists |
| `educators` | Educators |
| `elearning-developers` | eLearning Developers |
| `electrical-engineers` | Electrical Engineers |
| `emergency-responders` | Emergency Responders |
| `energy-consultants` | Energy Consultants |
| `entrepreneurs` | Entrepreneurs |
| `environmental-engineers` | Environmental Engineers |
| `environmental-scientists` | Environmental Scientists |
| `epidemiologists` | Epidemiologists |
| `estate-planners` | Estate Planners |
| `event-planners` | Event Planners |
| `executive-assistants` | Executive Assistants |
| `executives` | Executives |
| `export-managers` | Export Managers |
| `farmers` | Farmers |
| `fashion-designers` | Fashion Designers |
| `fashion-stylists` | Fashion Stylists |
| `filmmakers` | Filmmakers |
| `finance` | Finance Professionals |
| `financial-advisors` | Financial Advisors |
| `fintech-developers` | Fintech Developers |
| `fleet-managers` | Fleet Managers |
| `food-scientists` | Food Scientists |
| `forensic-accountants` | Forensic Accountants |
| `forensic-scientists` | Forensic Scientists |
| `freelancers` | Freelancers |
| `fundraisers` | Fundraisers |
| `game-developers` | Game Developers |
| `genealogists` | Genealogists |
| `geologists` | Geologists |
| `geospatial-analysts` | Geospatial Analysts |
| `government-employees` | Government Employees |
| `grant-writers` | Grant Writers |
| `graphic-designers` | Graphic Designers |
| `growth-marketers` | Growth Marketers |
| `healthcare` | Healthcare Professionals |
| `healthcare-administrators` | Healthcare Administrators |
| `historians` | Historians |
| `hospitality-managers` | Hospitality Managers |
| `hr` | HR & Recruiters |
| `hr-business-partners` | HR Business Partners |
| `illustrators` | Illustrators |
| `immigration-consultants` | Immigration Consultants |
| `industrial-designers` | Industrial Designers |
| `industrial-engineers` | Industrial Engineers |
| `instructional-designers` | Instructional Designers |
| `insurance-professionals` | Insurance Professionals |
| `interior-designers` | Interior Designers |
| `investment-bankers` | Investment Bankers |
| `iot-engineers` | IoT Engineers |
| `it-managers` | IT Managers |
| `it-support-specialists` | IT Support Specialists |
| `journalists` | Journalists |
| `landscape-architects` | Landscape Architects |
| `language-teachers` | Language Teachers |
| `lawyers` | Lawyers |
| `legal` | Legal Professionals |
| `librarians` | Librarians |
| `linguists` | Linguists |
| `logistics-managers` | Logistics Managers |
| `manufacturing-engineers` | Manufacturing Engineers |
| `marine-scientists` | Marine Scientists |
| `marketers` | Marketers |
| `marketing-analysts` | Marketing Analysts |
| `mathematicians` | Mathematicians |
| `mechanical-engineers` | Mechanical Engineers |
| `media-buyers` | Media Buyers |
| `media-producers` | Media Producers |
| `medical-writers` | Medical Writers |
| `mental-health-counselors` | Mental Health Counselors |
| `meteorologists` | Meteorologists |
| `midwives` | Midwives |
| `military-analysts` | Military Analysts |
| `ml-engineers` | ML Engineers |
| `mobile-developers` | Mobile Developers |
| `motion-designers` | Motion Designers |
| `museum-curators` | Museum Curators |
| `music-producers` | Music Producers |
| `musicians` | Musicians |
| `network-engineers` | Network Engineers |
| `nonprofit-workers` | Nonprofit Workers |
| `nurses` | Nurses |
| `nutritionists` | Nutritionists |
| `occupational-therapists` | Occupational Therapists |
| `oceanographers` | Oceanographers |
| `oil-gas-professionals` | Oil & Gas Professionals |
| `operations-managers` | Operations Managers |
| `optometrists` | Optometrists |
| `paralegals` | Paralegals |
| `patent-attorneys` | Patent Attorneys |
| `personal-trainers` | Personal Trainers |
| `pharmacists` | Pharmacists |
| `philosophers` | Philosophers |
| `photographers` | Photographers |
| `physical-therapists` | Physical Therapists |
| `physicists` | Physicists |
| `podcasters` | Podcasters |
| `policy-analysts` | Policy Analysts |
| `political-scientists` | Political Scientists |
| `portfolio-managers` | Portfolio Managers |
| `pr-professionals` | PR & Communications Professionals |
| `procurement-managers` | Procurement Managers |
| `product-managers` | Product Managers |
| `program-managers` | Program Managers |
| `project-managers` | Project Managers |
| `property-managers` | Property Managers |
| `psychologists` | Psychologists |
| `public-health-officials` | Public Health Officials |
| `qa-engineers` | QA Engineers |
| `quality-managers` | Quality Managers |
| `radiologists` | Radiologists |
| `real-estate-agents` | Real Estate Agents |
| `real-estate-investors` | Real Estate Investors |
| `recruiters` | Recruiters |
| `regulatory-specialists` | Regulatory Affairs Specialists |
| `researchers` | Researchers & Students |
| `risk-managers` | Risk Managers |
| `robotics-engineers` | Robotics Engineers |
| `sales` | Sales Professionals |
| `school-counselors` | School Counselors |
| `screenwriters` | Screenwriters |
| `seo-specialists` | SEO Specialists |
| `site-reliability-engineers` | Site Reliability Engineers |
| `social-entrepreneurs` | Social Entrepreneurs |
| `social-media-managers` | Social Media Managers |
| `social-workers` | Social Workers |
| `sociologists` | Sociologists |
| `software-architects` | Software Architects |
| `sound-engineers` | Sound Engineers |
| `space-scientists` | Space Scientists |
| `sports-analysts` | Sports Analysts |
| `sports-coaches` | Sports Coaches |
| `startup-founders` | Startup Founders |
| `students` | Students |
| `supply-chain-managers` | Supply Chain Managers |
| `sustainability-managers` | Sustainability Managers |
| `sysadmins` | System Administrators |
| `tax-professionals` | Tax Professionals |
| `teachers` | Teachers |
| `technical-writers` | Technical Writers |
| `telecommunications-engineers` | Telecommunications Engineers |
| `therapists` | Therapists |
| `tour-guides` | Tour Guides |
| `translators` | Translators |
| `travel-agents` | Travel Agents |
| `ui-designers` | UI Designers |
| `urban-planners` | Urban Planners |
| `ux-designers` | UX Designers |
| `ux-researchers` | UX Researchers |
| `ux-writers` | UX Writers |
| `veterinarians` | Veterinarians |
| `video-creators` | Video Creators |
| `video-game-designers` | Video Game Designers |
| `voice-actors` | Voice Actors |
| `warehouse-managers` | Warehouse Managers |
| `web-developers` | Web Developers |
| `wedding-planners` | Wedding Planners |
| `wildlife-biologists` | Wildlife Biologists |
| `writers` | Writers |

---

## Index: Tools (1304)

Format: `slug` — Name [category]

| Slug | Name | Category |
|---|---|---|
| `01-ai` | 01.AI | models |
| `10web` | 10Web | website-builders |
| `15five-ai` | 15Five | hr |
| `6sense-ai` | 6sense | marketing |
| `8th-wall` | 8th Wall | ar-vr |
| `abbyy` | ABBYY | document-ai |
| `abridge-ai` | Abridge | healthcare |
| `accessibe` | accessiBe | accessibility |
| `ace-studio` | ACE Studio | audio |
| `activecampaign-ai` | ActiveCampaign AI | email-assistants |
| `activepieces` | Activepieces | automation |
| `acuity-scheduling` | Acuity Scheduling | calendar-scheduling |
| `ada-health` | Ada Health | healthcare |
| `ada` | Ada | customer-support |
| `adalo` | Adalo | app-builders |
| `adcreative-ai` | AdCreative.ai | ad-generator |
| `adobe-acrobat-ai` | Adobe Acrobat AI | document-ai |
| `adobe-character-animator` | Adobe Character Animator | character-design |
| `adobe-enhance-speech` | Adobe Enhance Speech | audio |
| `adobe-express` | Adobe Express | graphic-design |
| `adobe-firefly` | Adobe Firefly | graphic-design |
| `adobe-lightroom-ai` | Adobe Lightroom AI | image-editing |
| `adobe-podcast` | Adobe Podcast | audio |
| `adobe-premiere-pro-ai` | Adobe Premiere Pro AI | video-editor |
| `adobe-sensei` | Adobe Sensei | graphic-design |
| `adp` | ADP | hr |
| `after-effects` | Adobe After Effects | animation |
| `agentgpt` | Agent GPT | ai-agents |
| `agentops` | AgentOps | devtools |
| `agiloft` | Agiloft | contract-management |
| `agno-ai` | Agno | ai-agents |
| `ahrefs` | Ahrefs | seo |
| `ai-aware` | AI Aware | content-moderation |
| `ai-dungeon` | AI Dungeon | gaming |
| `ai-for-developer` | AI For Developer | ai-directories |
| `ai-writer` | AI-Writer | writing-assistants |
| `ai21-labs` | AI21 Labs | models |
| `aide` | Aide | code-assistant |
| `aider` | Aider | code-assistant |
| `aiter-io` | Aiter.io | ad-generator |
| `aidir-wiki` | AIDir.wiki | ai-directories |
| `aidoc-ai` | Aidoc | healthcare |
| `aiprm` | AIPRM | productivity |
| `aiwritebook` | AIWriteBook | writing-assistants |
| `airbyte-ai` | Airbyte | data |
| `airtable` | Airtable | no-code |
| `aisera` | Aisera | customer-support |
| `aiva` | AIVA | music-generation |
| `aive` | AIVE | video-enhancer |
| `ajelix` | Ajelix | spreadsheets |
| `akiflow` | Akiflow | productivity |
| `alchemy-web3` | Alchemy | web3 |
| `aleph-alpha` | Aleph Alpha | models |
| `alexa-ai` | Alexa AI | personal-assistants |
| `alli-ai` | Alli AI | seo |
| `alpha3d` | Alpha3D | 3d |
| `alphafold-ai` | AlphaFold | healthcare |
| `alphasense` | AlphaSense | finance |
| `altered-ai` | Altered AI | voice-cloning |
| `altern` | Altern | ai-directories |
| `amazon-bedrock` | Amazon Bedrock | devtools |
| `amazon-codewhisperer` | Amazon CodeWhisperer | code-assistant |
| `amazon-polly` | Amazon Polly | text-to-speech |
| `amazon-q` | Amazon Q Developer | code-assistant |
| `amplemarket` | Amplemarket | sales-tools |
| `amplenote` | Amplenote | note-taking-apps |
| `amplitude-ai` | Amplitude AI | data |
| `amwell` | Amwell | telemedicine |
| `andi-search` | Andi | search-engines |
| `anima-ai` | Anima | devtools |
| `animaker` | Animaker | animation |
| `animoto` | Animoto | video-generator |
| `anna-ai` | Anna | ai-companion |
| `anyscale` | Anyscale | devtools |
| `anything-llm` | AnythingLLM | knowledge-management |
| `anytype-ai` | Anytype | knowledge-management |
| `anyword` | Anyword | copywriting |
| `apollo-leads` | Apollo | lead-generation |
| `apollo` | Apollo | sales-tools |
| `appen` | Appen | data-labeling |
| `apple-maps` | Apple Maps | local-search-engines |
| `appdeploy-ai` | AppDeploy | devtools |
| `applitools` | Applitools | software-testing |
| `appsheet` | AppSheet | app-builders |
| `arc-browser` | Arc Browser | search-engines |
| `arcade-software` | Arcade | marketing |
| `arcadia` | Arcadia | cleantech |
| `arcgis` | ArcGIS | geospatial |
| `archbee` | Archbee | documentation |
| `arize` | Arize AI | devtools |
| `artbreeder` | Artbreeder | image-generation |
| `arterys` | Arterys | medical-imaging |
| `article-forge` | Article Forge | writing-assistants |
| `artisan` | Artisan AI | ai-agents |
| `asana-pm` | Asana | project-management |
| `asana` | Asana | productivity |
| `ashby` | Ashby | hr |
| `assemblyai` | AssemblyAI | transcription |
| `atomwise` | Atomwise | drug-discovery |
| `attention-insight` | Attention Insight | market-research |
| `attentive-ai` | Attentive | marketing |
| `attio` | Attio | crm |
| `audible` | Audible | reading |
| `augment-code` | Augment Code | code-assistant |
| `augury` | Augury | manufacturing |
| `auphonic` | Auphonic | audio |
| `aurora-solar` | Aurora Solar | cleantech |
| `autodesk-construction` | Autodesk Construction Cloud | construction |
| `autogen-ai` | AutoGen | ai-agents |
| `autogpt` | AutoGPT | ai-agents |
| `autogrid` | AutoGrid | energy |
| `avalara` | Avalara | tax-accounting |
| `automateed` | Automateed | writing-assistants |
| `averi-ai` | Averi AI | marketing |
| `avoma` | Avoma | meeting-assistants |
| `aws-govcloud` | AWS GovCloud | government |
| `aws-iot` | AWS IoT Core | iot |
| `aws-rekognition` | AWS Rekognition | computer-vision |
| `azure-content-moderator` | Azure Content Moderator | content-moderation |
| `azure-iot` | Azure IoT Hub | iot |
| `azure-openai` | Azure OpenAI Service | devtools |
| `babbel` | Babbel | language-learning |
| `base44` | Base44 | app-builders |
| `babylon-health` | Babylon Health | healthcare |
| `balto-ai` | Balto | customer-support |
| `bamboohr` | BambooHR | hr |
| `bambu-studio` | Bambu Studio | 3d-printing |
| `baseten` | Baseten | devtools |
| `be-my-eyes` | Be My Eyes | accessibility |
| `beamery` | Beamery | hr |
| `beatoven-ai` | Beatoven.ai | music-generation |
| `beautiful-ai` | Beautiful.ai | presentation |
| `beehiiv` | Beehiiv | writing-assistants |
| `bestphoto-ai` | BestPhotoAI | image-editing |
| `befunky` | BeFunky | image-editing |
| `benchling` | Benchling | biotech |
| `benevolentai` | BenevolentAI | healthcare |
| `bentoml` | BentoML | devtools |
| `betterhelp` | BetterHelp | mental-health |
| `betterup` | BetterUp | wellness |
| `betterworks-ai` | Betterworks | hr |
| `bigcommerce` | BigCommerce | e-commerce |
| `bigid` | BigID | privacy |
| `bill-com-ai` | BILL AI | finance |
| `bing-chat` | Microsoft Copilot | search-engines |
| `bing-image-creator` | Bing Image Creator | image-generation |
| `biteable-ai` | Biteable | video-generator |
| `biela-dev` | biela.dev | code-assistant |
| `bito-ai` | Bito AI | code-assistant |
| `bizzabo` | Bizzabo | events |
| `blackbox-ai` | Blackbox AI | code-assistant |
| `blogseo` | BlogSEO | seo |
| `blinkist` | Blinkist | reading |
| `bloomerang` | Bloomerang | nonprofit |
| `bloomfire` | Bloomfire | knowledge-management |
| `bloomreach` | Bloomreach | e-commerce |
| `blue-yonder` | Blue Yonder | supply-chain |
| `bolt-new` | Bolt.new | code-assistant |
| `bonterra` | Bonterra | nonprofit |
| `bookbud-ai` | Bookbud | writing-assistants |
| `boomerang` | Boomerang | email-assistants |
| `boomy` | Boomy | music-generation |
| `botkeeper` | Botkeeper | finance |
| `botpress` | Botpress | chatbot-builders |
| `braintrust` | Braintrust | devtools |
| `brandmark` | Brandmark | logo-generator |
| `brandwatch` | Brandwatch | market-research |
| `brave-leo` | Brave Leo | personal-assistants |
| `braze` | Braze | marketing |
| `brevo-ai` | Brevo AI | email-assistants |
| `brex` | Brex | fintech |
| `brilliant` | Brilliant | learning-tools |
| `browserbase` | Browserbase | devtools |
| `bubble-nocode` | Bubble | no-code |
| `bubble` | Bubble | app-builders |
| `buffer` | Buffer | social-media-tools |
| `bugsnag` | Bugsnag | debugging |
| `buildxact` | Buildxact | construction |
| `buoy-health` | Buoy Health | healthcare |
| `busuu` | Busuu | language-learning |
| `buzzsprout` | Buzzsprout | podcast |
| `c3-ai` | C3.ai | business-tools |
| `cal-com` | Cal.com | calendar-scheduling |
| `calendly` | Calendly | calendar-scheduling |
| `calm` | Calm | wellness |
| `canva-infographics` | Canva | infographics |
| `canva` | Canva | graphic-design |
| `capacities` | Capacities | knowledge-management |
| `capacity-ai` | Capacity | customer-support |
| `capcut` | CapCut | video-editor |
| `captions-ai` | Captions AI | video-editor |
| `carbon-trust` | Carbon Trust | climate |
| `carnegie-learning` | Carnegie Learning | learning-tools |
| `cartesia` | Cartesia | text-to-speech |
| `casetext` | Casetext | legal-assistants |
| `cassidy-ai` | Cassidy AI | ai-agents |
| `catapult-sports` | Catapult Sports | sports-analytics |
| `causal-app` | Causal | finance |
| `cb-insights-ai` | CB Insights | market-research |
| `cerebras` | Cerebras | devtools |
| `chai` | Chai | ai-companion |
| `character-ai` | Character.ai | ai-companion |
| `character-creator` | Character Creator | character-design |
| `charisma-ai` | Charisma.ai | gaming |
| `charlie-hr` | CharlieHR | hr |
| `chatbase` | Chatbase | customer-support |
| `chatplayground-ai` | ChatPlayground AI | chatbots |
| `chatgpt` | ChatGPT | chatbots |
| `chatpdf` | ChatPDF | document-ai |
| `chegg-ai` | Chegg AI | learning-tools |
| `choosaro` | Choosaro | productivity |
| `chibi-ai` | Chibi AI | writing-assistants |
| `chorus-ai` | Chorus.ai | sales-tools |
| `chroma` | Chroma | devtools |
| `churnzero` | ChurnZero | customer-support |
| `civitai` | Civitai | image-generation |
| `claap` | Claap | meeting-assistants |
| `clipfinder-ai` | ClipFinder | video-editor |
| `clari-ai` | Clari | sales-tools |
| `clarifai` | Clarifai | computer-vision |
| `claude-3` | Claude 4 | models |
| `claude-code` | Claude Code | code-assistant |
| `claude` | Claude | chatbots |
| `clay` | Clay | sales-tools |
| `cleanfeed-ai` | Cleanfeed | audio |
| `cleanlab` | Cleanlab | data |
| `cleanup-pictures` | Cleanup.pictures | image-editing |
| `cleanvoice` | Cleanvoice | podcast |
| `clearml` | ClearML | devtools |
| `clearscope` | Clearscope | seo |
| `clevertap` | CleverTap | marketing |
| `clickup` | Clickup | productivity |
| `clideo-ai` | Clideo | video-editor |
| `climate-fieldview` | Climate FieldView | farming |
| `climate-trace` | Climate TRACE | climate |
| `cline` | Cline | code-assistant |
| `clipdrop` | ClipDrop | background-remover |
| `clockwise-ai` | Clockwise | calendar-scheduling |
| `close` | Close | crm |
| `cloudflare-workers-ai` | Cloudflare Workers AI | devtools |
| `cloudhealth` | CloudHealth by VMware | cloud-management |
| `coda-ai` | Coda AI | productivity |
| `codecademy` | Codecademy | learning-tools |
| `codeium` | Codeium | code-assistant |
| `codemod` | Codemod | devtools |
| `coderabbit-ai` | CodeRabbit | code-assistant |
| `coderabbit` | CodeRabbit | code-assistant |
| `codiga` | Codiga | devtools |
| `collate-ai` | Collate | productivity |
| `coggle` | Coggle | mind-mapping |
| `cognism` | Cognism | lead-generation |
| `cohere` | Cohere | models |
| `colossyan` | Colossyan | talking-avatar-generator |
| `comet-ml` | Comet ML | devtools |
| `comfyui` | ComfyUI | image-generation |
| `compass` | Compass | real-estate |
| `competitor-analyzer` | Competitor Analyzer | market-research |
| `compose-ai` | Compose AI | writing-assistants |
| `composio-ai` | Composio | ai-agents |
| `confluence-ai` | Confluence AI | documentation |
| `connected-papers` | Connected Papers | research-tools |
| `consensus` | Consensus | academia |
| `constructor` | Constructor | e-commerce |
| `content-at-scale` | Content at Scale | writing-assistants |
| `contentstudio-ai` | ContentStudio | social-media-tools |
| `continue-dev` | Continue | code-assistant |
| `contractpodai` | ContractPodAi | contract-management |
| `contractsafe` | ContractSafe | contract-management |
| `convai` | Convai | gaming |
| `conversica-ai` | Conversica | lead-generation |
| `convertkit` | ConvertKit | email-assistants |
| `copilot-workspace` | GitHub Copilot Workspace | code-assistant |
| `cora-intelligence` | Cora Intelligence | sales-tools |
| `copper` | Copper | crm |
| `copy-ai-copy` | Copy.ai | copywriting |
| `copy-ai` | Copy.ai | writing-assistants |
| `copyleaks-ai` | Copyleaks | learning-tools |
| `copysmith` | Copysmith | copywriting |
| `coreweave-ai` | CoreWeave | models |
| `cosine` | Cosine | code-assistant |
| `coupa` | Coupa | supply-chain |
| `coursera` | Coursera | learning-tools |
| `covariant` | Covariant | robotics |
| `coze` | Coze | ai-agents |
| `craft-docs` | Craft Docs | note-taking-apps |
| `cresh-ai` | Cresh | market-research |
| `craiyon` | Craiyon | image-generation |
| `crayon` | Crayon | marketing |
| `creately` | Creately | diagramming |
| `crewai` | CrewAI | ai-agents |
| `crimson-hexagon` | Crimson Hexagon | market-research |
| `cronometer` | Cronometer | nutrition |
| `crowdin` | Crowdin | localization |
| `crowdstrike` | CrowdStrike | cybersecurity |
| `crunchbase-ai` | Crunchbase | market-research |
| `csm-ai` | CSM AI | 3d |
| `culture-amp-ai` | Culture Amp | hr |
| `cursor-composer` | Cursor Composer | code-assistant |
| `cursor` | Cursor | devtools |
| `cutout-pro` | Cutout.Pro | background-remover |
| `cvat` | CVAT | data-labeling |
| `d-id` | D-ID | talking-avatar-generator |
| `dalle` | DALL-E 3 | image-generation |
| `dark-sky` | Dark Sky | weather |
| `darktrace` | Darktrace | cybersecurity |
| `databricks` | Databricks | data |
| `datadog` | Datadog | observability |
| `datarobot` | DataRobot | data |
| `datastax` | DataStax | devtools |
| `dbt-cloud` | dbt Cloud | data |
| `decktopus` | Decktopus | presentation |
| `deepdub` | Deepdub | dubbing |
| `deepmind-gemini-advanced` | Gemini Advanced | chatbots |
| `deepgram` | Deepgram | transcription |
| `deepinfra` | DeepInfra | devtools |
| `deepl` | DeepL | translator |
| `gemini-advanced` | Gemini Advanced | chatbots |
| `deepseek` | DeepSeek | models |
| `denovo-ai` | Denovo | business-tools |
| `demandbase-ai` | Demandbase | marketing |
| `derwent-innovation` | Derwent Innovation | patent-tools |
| `descript-podcast` | Descript | podcast |
| `descript-studio-sound` | Descript Studio Sound | audio |
| `descript-video` | Descript | video-editor |
| `descript` | Descript | audio |
| `devin` | Devin | code-assistant |
| `echowrite` | EchoWrite | audio |
| `devv-ai` | Devv.ai | search-engines |
| `diffbot` | Diffbot | devtools |
| `dify` | Dify | ai-agents |
| `dimensions-ai` | Dimensions | research-tools |
| `dnanexus` | DNAnexus | biotech |
| `docsumo` | Docsumo | document-ai |
| `document360` | Document360 | knowledge-management |
| `docusign-ai` | DocuSign AI | business-tools |
| `dolby-io-ai` | Dolby.io | audio |
| `domo-ai` | Domo AI | data |
| `donotpay` | DoNotPay | legal-assistants |
| `dora-ai` | Dora | no-code |
| `dovetail-ai` | Dovetail | research-tools |
| `doximity` | Doximity | healthcare |
| `doxy-me` | Doxy.me | telemedicine |
| `drata` | Drata | compliance |
| `drawio` | Draw.io | diagramming |
| `dream-wombo` | Dream by WOMBO | image-generation |
| `dreambox-learning` | DreamBox Learning | learning-tools |
| `drift` | Drift | customer-support |
| `dubverse` | Dubverse | dubbing |
| `dune-analytics` | Dune Analytics | web3 |
| `duolingo` | Duolingo | language-learning |
| `durable` | Durable | website-builders |
| `dust` | Dust | ai-agents |
| `dvc` | DVC | devtools |
| `dynamic-yield` | Dynamic Yield | e-commerce |
| `e2b-ai` | E2B | ai-agents |
| `eden-ai` | Eden AI | devtools |
| `edx` | edX | learning-tools |
| `eightfold-ai` | Eightfold AI | hr |
| `elai` | Elai.io | talking-avatar-generator |
| `eleven-labs-sound-effects` | ElevenLabs Sound Effects | audio |
| `eleven-labs-voice-isolator` | ElevenLabs Sound Effects | audio |
| `elevenlabs-voice` | ElevenLabs | voice-cloning |
| `elevenlabs` | ElevenLabs | audio |
| `elicit-research` | Elicit | research-tools |
| `elicit` | Elicit | academia |
| `embark` | Embark Veterinary | pets |
| `evalyze` | Evalyze | finance |
| `enhancv` | Enhancv | resume-tools |
| `erasebg` | Erase.bg | background-remover |
| `eraser-io` | Eraser | devtools |
| `evidently-ai` | Evidently AI | devtools |
| `evisort` | Evisort | legal-assistants |
| `exa-ai` | Exa AI | search-engines |
| `expensify-ai` | Expensify | finance |
| `explainpaper` | Explainpaper | research-tools |
| `factorial-ai` | Factorial | hr |
| `factory-ai` | Factory AI | code-assistant |
| `fabricate-ai` | Fabricate | code-assistant |
| `fal-ai` | Fal.ai | devtools |
| `fantastical` | Fantastical | calendar-scheduling |
| `farmlogs` | FarmLogs | farming |
| `fashwell` | Fashwell | fashion |
| `fastbots-ai` | FastBots | chatbot-builders |
| `fathom` | Fathom | meeting-assistants |
| `fauna` | Fauna | database-tools |
| `fellow-ai` | Fellow | meeting-assistants |
| `figma` | Figma | graphic-design |
| `finch3d` | Finch3D | architecture |
| `firecrawl` | Firecrawl | devtools |
| `fireflies-ai` | Fireflies.ai | meeting-assistants |
| `fireworks-ai` | Fireworks AI | devtools |
| `fish-audio` | Fish Audio | text-to-speech |
| `fitbod` | Fitbod | fitness |
| `fivetran-ai` | Fivetran | data |
| `fliz-ai` | Fliz | video-editor |
| `flatiron-health` | Flatiron Health | healthcare |
| `fleetio` | Fleetio | fleet-management |
| `flexclip` | FlexClip | video-editor |
| `flick-ai` | Flick AI | social-media-tools |
| `fliki-ai` | Fliki | video-generator |
| `flowgpt` | FlowGPT | prompt-tools |
| `flowise` | Flowise | ai-agents |
| `floot` | Floot | app-builders |
| `flutterflow` | FlutterFlow | app-builders |
| `flux` | Flux | image-generation |
| `fly-io` | Fly.io | devtools |
| `freebeat-ai` | freebeat AI | video-generator |
| `folk` | Folk | crm |
| `forethought-ai` | Forethought AI | customer-support |
| `formant` | Formant | robotics |
| `formula-bot` | Formula Bot | spreadsheets |
| `fotor` | Fotor | image-editing |
| `foursquare` | Foursquare | local-search-engines |
| `framer` | Framer | website-builders |
| `frase` | Frase | seo |
| `freeletics` | Freeletics | fitness |
| `freepik-ai` | Freepik AI | image-generation |
| `freshdesk` | Freshdesk | customer-support |
| `freshsales` | Freshsales | crm |
| `front` | Front | customer-support |
| `gainsight` | Gainsight | crm |
| `galileo-ai` | Galileo AI | graphic-design |
| `gamma` | Gamma | presentation |
| `gcs-cheats` | GCS Cheats | others |
| `gem` | Gem | hr |
| `gemini-pro` | Gemini 2.0 | models |
| `gemini-workspace` | Gemini in Workspace | productivity |
| `gemini` | Gemini | chatbots |
| `gemma` | Gemma | models |
| `gen-2` | Runway Gen-3 Alpha | video-generator |
| `gencraft` | Gencraft | image-generation |
| `geneious` | Geneious | biotech |
| `generated-photos` | Generated Photos | image-generation |
| `genmo` | Genmo | video-generator |
| `geotab` | Geotab | fleet-management |
| `getimg-ai` | GetIMG.ai | image-generation |
| `getresponse` | GetResponse | email-assistants |
| `ghost` | Ghost | writing-assistants |
| `giskard` | Giskard | devtools |
| `gitbook` | GitBook | documentation |
| `github-copilot` | GitHub Copilot | devtools |
| `gitlens-ai` | GitLens AI | devtools |
| `gladia` | Gladia | transcription |
| `gladly-ai` | Gladly | customer-support |
| `glassbox` | Glassbox | market-research |
| `ghostwall` | Ghostwall | cybersecurity |
| `glassdoor` | Glassdoor | job-tools |
| `glean` | Glean | knowledge-management |
| `glide` | Glide | app-builders |
| `gong` | Gong | sales-tools |
| `goai-app` | GoAI | finance |
| `google-ai-studio` | Google AI Studio | devtools |
| `google-assistant` | Google Assistant | personal-assistants |
| `google-jules` | Google Jules | code-assistant |
| `google-maps` | Google Maps | local-search-engines |
| `google-translate` | Google Translate | translator |
| `gorgias` | Gorgias | customer-support |
| `gpt-4` | GPT-4o | models |
| `gptengineer` | GPT Engineer | code-assistant |
| `gptzero` | GPTZero | learning-tools |
| `grain` | Grain | meeting-assistants |
| `grammarly` | Grammarly | writing-assistants |
| `granular` | Granular | farming |
| `greenhouse` | Greenhouse | hr |
| `gretel-ai` | Gretel.ai | synthetic-data |
| `grip-events` | Grip | events |
| `grok` | Grok | chatbots |
| `groq` | Groq | devtools |
| `growthbar` | GrowthBar | seo |
| `guru` | Guru | knowledge-management |
| `h2o-ai` | H2O.ai | data |
| `hailuo-ai` | Hailuo AI | video-generator |
| `haiper` | Haiper | video-generator |
| `happyscribe` | Happy Scribe | video-subtitling |
| `harvey` | Harvey | legal-assistants |
| `hatchful` | Hatchful | logo-generator |
| `haystack` | Haystack | devtools |
| `headspace` | Headspace | wellness |
| `hedra` | Hedra | talking-avatar-generator |
| `hedy-ai` | Hedy AI | meeting-assistants |
| `height` | Height | project-management |
| `helicone` | Helicone | devtools |
| `helpshift-ai` | Helpshift | customer-support |
| `hemingway-editor` | Hemingway Editor | writing-assistants |
| `heptabase` | Heptabase | note-taking-apps |
| `hex` | Hex | data |
| `heygen` | HeyGen | talking-avatar-generator |
| `hibob-ai` | HiBob | hr |
| `higgsfield` | Higgsfield AI | video-generator |
| `highspot` | Highspot | sales-tools |
| `hinge` | Hinge | dating |
| `hirevue` | HireVue | hr |
| `hive-moderation` | Hive Moderation | content-moderation |
| `hocoos` | Hocoos | website-builders |
| `homer-learning` | Homer | parenting |
| `homestyler` | Homestyler | home-design |
| `honeycomb` | Honeycomb | observability |
| `hootsuite-social` | Hootsuite | social-media-tools |
| `hopin` | Hopin | events |
| `hopper` | Hopper | travel |
| `hotjar-ai` | Hotjar AI | market-research |
| `hour-one` | Hour One | talking-avatar-generator |
| `houzz` | Houzz | home-design |
| `hubspot-business` | HubSpot | business-tools |
| `hubspot-crm` | HubSpot CRM | crm |
| `hubspot` | HubSpot | marketing |
| `hudl` | Hudl | sports-analytics |
| `hugging-face` | Hugging Face | models |
| `humanloop` | Humanloop | devtools |
| `humata` | Humata | document-ai |
| `hume-ai` | Hume AI | text-to-speech |
| `hunter` | Hunter | lead-generation |
| `humanizerfree` | HumanizerFree.com | writing-assistants |
| `huntr` | Huntr | job-tools |
| `hyperscience` | HyperScience | document-ai |
| `hyperwrite` | HyperWrite | writing-assistants |
| `hypotenuse-ai` | Hypotenuse AI | copywriting |
| `ibm-watson-gov` | IBM Watson Government | government |
| `iconosquare` | Iconosquare | social-media-tools |
| `ideamap-ai` | Ideamap | mind-mapping |
| `ideogram` | Ideogram | image-generation |
| `imgflip` | Imgflip | meme-generator |
| `inciteful` | Inciteful | research-tools |
| `influencer-ai` | The Influencer AI | marketing |
| `indeed` | Indeed | job-tools |
| `infermedica-ai` | Infermedica | healthcare |
| `infogram` | Infogram | infographics |
| `ink-editor` | INK Editor | writing-assistants |
| `inngest` | Inngest | devtools |
| `insider` | Insider | marketing |
| `insilico-medicine` | Insilico Medicine | healthcare |
| `insomnia` | Insomnia | api-tools |
| `instabase` | Instabase | document-ai |
| `instantly` | Instantly | sales-tools |
| `instawebai` | InstaWebAI | website-builders |
| `instapage` | Instapage | marketing |
| `intercom` | Intercom | customer-support |
| `intuo-ai` | Intuo | sales-tools |
| `intrinsic` | Intrinsic | robotics |
| `invideo` | InVideo | video-editor |
| `invision-ai` | InVision | graphic-design |
| `inworld-ai` | Inworld AI | gaming |
| `iplytics` | IPlytics | patent-tools |
| `iris-ai` | Iris.ai | research-tools |
| `iris-dating` | Iris Dating | dating |
| `ironclad-ai` | Ironclad | legal-assistants |
| `iterable` | Iterable | marketing |
| `ixl-ai` | IXL | learning-tools |
| `izotope-rx` | iZotope RX | audio |
| `jason-ai` | Jason AI | sales-tools |
| `jammable` | Jammable | music-generation |
| `jan-ai` | Jan | devtools |
| `jasper-copy` | Jasper | copywriting |
| `jasper-marketing` | Jasper | marketing |
| `jasper` | Jasper | writing-assistants |
| `jobbyo` | Jobbyo | job-tools |
| `jobgpt-ai` | JobGPT | job-tools |
| `jenni-ai` | Jenni AI | writing-assistants |
| `jetbrains-ai` | JetBrains AI Assistant | code-assistant |
| `jiminny` | Jiminny | sales-tools |
| `jina-ai` | Jina AI | devtools |
| `jira` | Jira | project-management |
| `jobscan` | Jobscan | resume-tools |
| `john-deere-ops` | John Deere Operations Center | farming |
| `julius-ai` | Julius AI | data |
| `jupid` | Jupid | finance |
| `jumio` | Jumio | identity |
| `juro-ai` | Juro | legal-assistants |
| `k-health` | K Health | healthcare |
| `kaedim` | Kaedim | 3d |
| `kikivoice` | KikiVoice | voice-cloning |
| `kagi` | Kagi | search-engines |
| `kaiber` | Kaiber | video-generator |
| `kapwing` | Kapwing | meme-generator |
| `kaspr` | Kaspr | lead-generation |
| `kensho` | Kensho | finance |
| `keyword-insights` | Keyword Insights | seo |
| `khan-academy` | Khan Academy | learning-tools |
| `khanmigo` | Khanmigo | learning-tools |
| `khroma` | Khroma | graphic-design |
| `kickresume` | Kickresume | resume-tools |
| `kimi` | Kimi | chatbots |
| `kinaxis` | Kinaxis | supply-chain |
| `kin-personal-ai` | Kin Personal AI | personal-assistants |
| `kindroid` | Kindroid | ai-companion |
| `kinedu` | Kinedu | parenting |
| `kira-systems` | Kira Systems | legal-assistants |
| `kits-ai` | Kits AI | voice-cloning |
| `komos-ai` | Komos | automation |
| `kixie` | Kixie | sales-tools |
| `klap` | Klap | video-editor |
| `klaviyo-ai` | Klaviyo AI | email-assistants |
| `klevu` | Klevu | e-commerce |
| `kling-ai` | Kling AI | video-generator |
| `koala-ai` | Koala AI | writing-assistants |
| `kokoro` | Kokoro TTS | text-to-speech |
| `kommunicate` | Kommunicate | customer-support |
| `krea-ai` | Krea AI | image-generation |
| `krisp` | Krisp | audio |
| `kustomer-ai` | Kustomer AI | customer-support |
| `labelbox` | Labelbox | data-labeling |
| `lakera` | Lakera | devtools |
| `lambda-labs` | Lambda Labs | models |
| `lancedb` | LanceDB | devtools |
| `leania-ai` | leania.ai | workflow-automation |
| `landbot` | Landbot | chatbots |
| `landing-ai` | Landing AI | computer-vision |
| `landr-ai` | LANDR | audio |
| `langchain` | LangChain | ai-agents |
| `langflow` | Langflow | ai-agents |
| `langfuse` | Langfuse | devtools |
| `langsmith` | LangSmith | devtools |
| `languagetool` | LanguageTool | writing-assistants |
| `later` | Later | social-media-tools |
| `latitude` | Latitude | gaming |
| `latte-social` | Latte Social | social-media-tools |
| `lattice-ai` | Lattice AI | hr |
| `lavender` | Lavender | sales-tools |
| `lawgeex` | LawGeex | legal-assistants |
| `laxis` | Laxis | meeting-assistants |
| `leapsome-ai` | Leapsome | hr |
| `lemonade` | Lemonade | insurance |
| `lens-org` | Lens.org | research-tools |
| `lensa-ai` | Lensa AI | image-editing |
| `leonardo-ai` | Leonardo AI | image-generation |
| `lets-enhance` | "Let | image-editing |
| `letta` | Letta | ai-agents |
| `lever` | Lever | recruiting |
| `lex-page` | Lex | writing-assistants |
| `lexalytics` | Lexalytics | sentiment-analysis |
| `lexica` | Lexica | image-generation |
| `lexion-ai` | Lexion | legal-assistants |
| `lifesum` | Lifesum | food |
| `lindy-ai` | Lindy AI | ai-agents |
| `lindy` | Lindy | ai-agents |
| `lightfield-ai` | Lightfield | crm |
| `linear` | Linear | project-management |
| `littlebird-ai` | Littlebird | personal-assistants |
| `liner-ai` | Liner | knowledge-management |
| `linkedin-sales-navigator` | LinkedIn Sales Navigator | lead-generation |
| `linkedin` | LinkedIn | job-tools |
| `litellm` | LiteLLM | devtools |
| `litera` | Litera | legal-assistants |
| `litmaps` | Litmaps | academia |
| `llama-3` | Llama 4 | models |
| `llamaindex` | LlamaIndex | devtools |
| `llamasoft` | Llamasoft | supply-chain |
| `lm-studio` | LM Studio | devtools |
| `locofy` | Locofy.ai | devtools |
| `logoai` | LogoAI | logo-generator |
| `logseq` | Logseq | knowledge-management |
| `lokalise-ai` | Lokalise AI | translator |
| `longshot-ai` | LongShot AI | writing-assistants |
| `looka` | Looka | logo-generator |
| `loom` | Loom | video |
| `loomly` | Loomly | social-media-tools |
| `lottie` | Lottie | animation |
| `loudly` | Loudly | music-generation |
| `lovable` | Lovable | code-assistant |
| `lovo` | Lovo AI | text-to-speech |
| `lucidchart-ai` | Lucidchart AI | graphic-design |
| `ludo-ai` | Ludo.ai | gaming |
| `luma-ai` | Luma AI | 3d |
| `luma-dream-machine` | Luma Dream Machine | video-generator |
| `luminance-ai` | Luminance | legal-assistants |
| `luminar-neo` | Luminar Neo | image-editing |
| `lummi` | Lummi | image-generation |
| `lunit-ai` | Lunit | healthcare |
| `lusha` | Lusha | lead-generation |
| `lyra-health` | Lyra Health | healthcare |
| `mabl` | Mabl | software-testing |
| `madgicx` | Madgicx | ad-generator |
| `mage-space` | Mage.space | image-generation |
| `magiclight-ai` | MagicLight | video-generator |
| `magicslides` | MagicSlides | presentation |
| `magento` | Magento | e-commerce |
| `magic-patterns` | Magic Patterns | graphic-design |
| `magnific-ai` | Magnific AI | image-editing |
| `magnific` | Magnific AI | image-editing |
| `mailchimp` | Mailchimp | email-assistants |
| `mailerlite` | MailerLite | email-assistants |
| `make` | Make | automation |
| `marketalerts-ai` | MarketAlerts.ai | finance |
| `manus` | Manus | ai-agents |
| `manychat` | ManyChat | chatbot-builders |
| `mapbox` | Mapbox | geospatial |
| `marketinguys` | Marketinguys | others |
| `marketmuse` | MarketMuse | marketing |
| `marqo` | Marqo | devtools |
| `masterpiece-studio` | Masterpiece Studio | 3d |
| `mastra` | Mastra | devtools |
| `mathway-ai` | Mathway | learning-tools |
| `matterport` | Matterport | real-estate |
| `mavenoid` | Mavenoid | customer-support |
| `maxar` | Maxar Technologies | space-tech |
| `maze-ai` | Maze | market-research |
| `meetgeek` | MeetGeek | meeting-assistants |
| `mem-ai` | Mem | knowledge-management |
| `mem0` | Mem0 | devtools |
| `mematic` | Mematic | meme-generator |
| `memegenerator` | Meme Generator | meme-generator |
| `memoq` | memoQ | translator |
| `mercury` | Mercury | fintech |
| `mermaid-chart` | Mermaid Chart | diagramming |
| `meshcapade` | Meshcapade | 3d |
| `meshy-ai` | Meshy | 3d |
| `meta-ai` | Meta AI | personal-assistants |
| `meta-quest` | Meta Quest | ar-vr |
| `metabase-ai` | Metabase | data |
| `metaflow` | Metaflow | devtools |
| `metricool` | Metricool | social-media-tools |
| `microsoft-copilot` | Microsoft Copilot | chatbots |
| `microsoft-designer` | Microsoft Designer | graphic-design |
| `microsoft-gov-cloud` | Microsoft Government Cloud | government |
| `microsoft-phi` | Microsoft Phi | models |
| `microsoft-translator` | Microsoft Translator | translator |
| `midjourney` | Midjourney | graphic-design |
| `milvus` | Milvus | devtools |
| `mindmeister` | MindMeister | mind-mapping |
| `minimax-ai` | Minimax | video-generator |
| `mintlify` | Mintlify | devtools |
| `miro-ai` | Miro AI | productivity |
| `missinglettr` | Missinglettr | social-media-tools |
| `mistral-le-chat` | Le Chat | chatbots |
| `mistral` | Mistral AI | models |
| `mixmax` | Mixmax | email-assistants |
| `mlflow` | MLflow | devtools |
| `modal-ai` | Modal | models |
| `moises` | Moises | audio |
| `monarch-money` | Monarch Money | finance |
| `moltbook` | Moltbook | ai-agents |
| `monday` | Monday.com | project-management |
| `monkeylearn` | MonkeyLearn | sentiment-analysis |
| `moonvalley` | Moonvalley | video-generator |
| `moovly` | Moovly | video-generator |
| `moralis` | Moralis | web3 |
| `morningstar-ai` | Morningstar AI | finance |
| `morph-studio` | Morph Studio | video-generator |
| `mosaic-tech` | Mosaic | finance |
| `mostly-ai` | MOSTLY AI | synthetic-data |
| `motherduck` | MotherDuck | data |
| `mova-guide` | MOVA Guide | travel |
| `motion` | Motion | calendar-scheduling |
| `movio` | Movio | talking-avatar-generator |
| `moz-ai` | Moz Pro | seo |
| `mubert` | Mubert | music-generation |
| `mumble-ai` | Mumble AI | meeting-assistants |
| `multion` | MultiOn | ai-agents |
| `munch` | Munch | video-editor |
| `murf-voice` | Murf | voice-cloning |
| `murf` | Murf | audio |
| `musicfy` | Musicfy | music-generation |
| `myspec-ai` | MySpec | devtools |
| `mutable-ai` | Mutable AI | code-assistant |
| `mutiny` | Mutiny | marketing |
| `myfitnesspal` | MyFitnessPal | nutrition |
| `n8n` | n8n | automation |
| `nabla` | Nabla | healthcare |
| `nanonets` | Nanonets | document-ai |
| `narrato` | Narrato | writing-assistants |
| `naturalreader` | NaturalReader | accessibility |
| `navattic` | Navattic | marketing |
| `navina-ai` | Navina | healthcare |
| `nearmap` | Nearmap | geospatial |
| `neets-ai` | Neets AI | text-to-speech |
| `noodletomato` | Noodle Tomato | video-generator |
| `notis-ai` | Notis | personal-assistants |
| `neon-db` | Neon | database-tools |
| `neon` | Neon | devtools |
| `netlify-ai` | Netlify | devtools |
| `netomi-ai` | Netomi | customer-support |
| `neural-love` | Neural.love | image-editing |
| `neural-text` | NeuralText | seo |
| `new-relic` | New Relic | observability |
| `next-insurance` | Next Insurance | insurance |
| `niantic-lightship` | Niantic Lightship | ar-vr |
| `nightcafe` | NightCafe Studio | image-generation |
| `nightfall` | Nightfall AI | devtools |
| `nintex` | Nintex | workflow-automation |
| `noom` | Noom | nutrition |
| `nosto-ai` | Nosto | e-commerce |
| `notebook-lm-plus` | NotebookLM Plus | research-tools |
| `notebooklm` | NotebookLM | document-ai |
| `notion-ai` | Notion AI | knowledge-management |
| `notion-notes` | Notion | note-taking-apps |
| `notion` | Notion | productivity |
| `notta` | Notta | transcription |
| `noty-ai` | Noty.ai | meeting-assistants |
| `nous-research` | Nous Research | models |
| `novelai` | NovelAI | writing-assistants |
| `nuance-dax` | Nuance DAX | healthcare |
| `numerous` | Numerous | spreadsheets |
| `observe-ai` | Observe.AI | customer-support |
| `obsidian-ai` | Obsidian AI | knowledge-management |
| `obsidian` | Obsidian | note-taking-apps |
| `obviously-ai` | Obviously AI | data |
| `octane-ai` | Octane AI | e-commerce |
| `okendo-ai` | Okendo | e-commerce |
| `okta` | Okta | identity |
| `oliv-ai` | Oliv AI | sales-tools |
| `ollama` | Ollama | devtools |
| `on1-photo-ai` | ON1 Photo AI | image-editing |
| `onetrust` | OneTrust | compliance |
| `open-webui` | Open WebUI | devtools |
| `openclaw` | OpenClaw | ai-agents |
| `openai-canvas` | ChatGPT Canvas | writing-assistants |
| `openai-o3` | OpenAI o3 | models |
| `openai-operator` | OpenAI Operator | ai-agents |
| `openai-realtime-api` | OpenAI Realtime API | devtools |
| `opendoor` | Opendoor | real-estate |
| `openhandss` | OpenHands | ai-agents |
| `openread` | OpenRead | research-tools |
| `openrouter` | OpenRouter | devtools |
| `opus-clip` | Opus Clip | video-editor |
| `oracle-scm` | Oracle SCM | supply-chain |
| `originality-ai` | Originality.ai | writing-assistants |
| `osano` | Osano | privacy |
| `otter-ai` | Otter.ai | meeting-assistants |
| `otter-subtitles` | Otter.ai | video-subtitling |
| `outfit-fm` | Outfit.fm | fashion |
| `outreach` | Outreach | sales-tools |
| `pachama` | Pachama | climate |
| `paige-ai` | Paige.AI | healthcare |
| `palantir-gotham` | Palantir Gotham | government |
| `palette-fm` | Palette.fm | image-editing |
| `pallyy` | Pallyy | social-media-tools |
| `palmetto` | Palmetto | cleantech |
| `pandadoc-ai` | PandaDoc AI | business-tools |
| `page-pulse` | Page Pulse | data |
| `paper-digest` | Paper Digest | research-tools |
| `papercup` | Papercup | dubbing |
| `paperspace-ai` | Paperspace | models |
| `paradox-ai` | Paradox | hr |
| `paragraph-ai` | Paragraph AI | writing-assistants |
| `particle-iot` | Particle | iot |
| `patch` | Patch | climate |
| `pathai` | PathAI | healthcare |
| `patronus-ai` | Patronus AI | devtools |
| `patsnap` | PatSnap | patent-tools |
| `pattern89` | Pattern89 | ad-generator |
| `pdf-ai` | PDF.ai | document-ai |
| `pearai` | PearAI | code-assistant |
| `pencil` | Pencil | ad-generator |
| `penpot-ai` | Penpot | graphic-design |
| `people-ai` | People.ai | sales-tools |
| `peppertype-ai` | Peppertype.ai | copywriting |
| `perplexity-labs` | Perplexity Labs | research-tools |
| `perplexity-pages` | Perplexity Pages | research-tools |
| `perplexity-pro` | Perplexity Pro | search-engines |
| `perplexity-research` | Perplexity | research-tools |
| `perplexity-search` | Perplexity AI | search-engines |
| `perplexity-sonar` | Perplexity Sonar | devtools |
| `perplexity` | Perplexity | chatbots |
| `persado` | Persado | marketing |
| `persona` | Persona | identity |
| `personio-ai` | Personio | hr |
| `perspective-api` | Perspective API | content-moderation |
| `petcube` | Petcube | pets |
| `phenom` | Phenom | hr |
| `phidata-ai` | Phidata | ai-agents |
| `phind` | Phind | search-engines |
| `photoroom` | Photoroom | image-editing |
| `phrase-ai` | Phrase | translator |
| `phrasee` | Phrasee | marketing |
| `pi-ai` | Pi | personal-assistants |
| `picsart-ai` | Picsart AI | image-editing |
| `pictory` | Pictory | video-editor |
| `pieces-for-developers` | Pieces for Developers | devtools |
| `pika-labs` | Pika Labs | video |
| `pika-video` | Pika Labs | video-generator |
| `piktochart` | Piktochart | infographics |
| `pilot-ai` | Pilot | finance |
| `pimsleur` | Pimsleur | language-learning |
| `pinecone` | Pinecone | devtools |
| `pipedream` | Pipedream | automation |
| `pipedrive` | Pipedrive | crm |
| `pitch` | Pitch | presentation |
| `pixverse` | PixVerse | video-generator |
| `pitchbook-ai` | PitchBook | finance |
| `pixai` | PixAI | image-generation |
| `pixelcut-ai` | Pixelcut | image-editing |
| `pixlr` | Pixlr | image-editing |
| `plaid` | Plaid | finance |
| `planable` | Planable | social-media-tools |
| `plandex` | Plandex | code-assistant |
| `planet-labs` | Planet Labs | climate |
| `planetscale` | PlanetScale | database-tools |
| `planner5d` | Planner 5D | home-design |
| `plantnet` | PlantNet | food |
| `plasmic` | Plasmic | no-code |
| `playground-ai` | Playground AI | image-generation |
| `playht` | PlayHT | text-to-speech |
| `plus-ai` | Plus AI | presentation |
| `podcastle` | Podcastle | podcast |
| `pounce-ai` | Pounce | social-media-tools |
| `poe` | Poe | chatbots |
| `polycam-ai` | Polycam | 3d |
| `poolside` | Poolside | code-assistant |
| `portkey` | Portkey | devtools |
| `pory` | Pory | no-code |
| `posthog-ai` | PostHog AI | data |
| `postman` | Postman | api-tools |
| `power-automate-workflow` | Microsoft Power Automate | workflow-automation |
| `power-automate` | Microsoft Power Automate | automation |
| `power-bi` | Power BI | data |
| `powtoon` | Powtoon | animation |
| `predis-ai` | Predis.ai | social-media-tools |
| `prefect` | Prefect | devtools |
| `preply` | Preply | language-learning |
| `privy-ai` | Privy | e-commerce |
| `procore` | Procore | construction |
| `productivity-directory` | Productivity Directory | ai-directories |
| `prome-ai` | Prome AI | graphic-design |
| `promethean-ai` | Promethean AI | gaming |
| `promptessor` | PrompTessor | prompt-tools |
| `promptbase` | PromptBase | prompt-tools |
| `promptfoo` | Promptfoo | devtools |
| `prompthero` | PromptHero | prompt-tools |
| `promptlayer` | PromptLayer | devtools |
| `proposify-ai` | Proposify | business-tools |
| `prowritingaid` | ProWritingAid | writing-assistants |
| `prusaslicer` | PrusaSlicer | 3d-printing |
| `publer` | Publer | social-media-tools |
| `qdrant` | Qdrant | devtools |
| `qodo-ai` | Qodo AI | code-assistant |
| `quantified-ai` | Quantified AI | sales-tools |
| `quantilope` | Quantilope | market-research |
| `quillbot` | QuillBot | writing-assistants |
| `quizlet-ai` | Quizlet AI | learning-tools |
| `qwen` | Qwen | models |
| `qwilr-ai` | Qwilr | business-tools |
| `raccoon-ai` | Raccoon AI | ai-agents |
| `ragas` | Ragas | devtools |
| `railway-app` | Railway | devtools |
| `ramp` | Ramp | finance |
| `rapidapi` | RapidAPI | api-tools |
| `raw-shorts` | Raw Shorts | video-generator |
| `ray` | Ray | devtools |
| `raycast-ai` | Raycast AI | productivity |
| `recall-ai` | Recall | knowledge-management |
| `read-ai` | Read AI | meeting-assistants |
| `readwise-reader` | Readwise Reader | knowledge-management |
| `readwise` | Readwise | reading |
| `ready-player-me` | Ready Player Me | character-design |
| `real-esrgan` | Real-ESRGAN | video-enhancer |
| `recharge-ai` | Recharge | e-commerce |
| `reclaim-ai` | Reclaim AI | productivity |
| `recraft` | Recraft | image-generation |
| `recursion` | Recursion Pharmaceuticals | drug-discovery |
| `redfin` | Redfin | real-estate |
| `remio` | remio | knowledge-management |
| `reducto` | Reducto | document-ai |
| `refact-ai` | Refact.ai | code-assistant |
| `reflect` | Reflect | knowledge-management |
| `reka-ai` | Reka AI | models |
| `relay-app` | Relay | workflow-automation |
| `relevance-ai` | Relevance AI | ai-agents |
| `remesh` | Remesh | market-research |
| `remini-ai` | Remini | image-editing |
| `remnote` | RemNote | note-taking-apps |
| `removebg` | Remove.bg | background-remover |
| `render` | Render | devtools |
| `renderforest` | Renderforest | video-generator |
| `replica-studios` | Replica Studios | voice-cloning |
| `replicate` | Replicate | devtools |
| `replika` | Replika | personal-assistants |
| `replit` | Replit | devtools |
| `repustate` | Repustate | sentiment-analysis |
| `research-rabbit` | ResearchRabbit | academia |
| `resemble-ai` | Resemble AI | voice-cloning |
| `respeecher` | Respeecher | voice-cloning |
| `reztune` | Reztune | resume-tools |
| `resume-io` | Resume.io | resume-tools |
| `retool-ai` | Retool AI | app-builders |
| `rev` | Rev | video-subtitling |
| `revenue-io` | Revenue.io | sales-tools |
| `reverso` | Reverso | translator |
| `rewatch` | Rewatch | meeting-assistants |
| `rezi` | Rezi | resume-tools |
| `riffusion` | Riffusion | music-generation |
| `rippling-ai` | Rippling | hr |
| `rive` | Rive | animation |
| `riverside` | Riverside | podcast |
| `rocket-ai` | Rocket | code-assistant |
| `roam-research` | Roam Research | note-taking-apps |
| `robin-ai` | Robin AI | legal-assistants |
| `roboflow` | Roboflow | devtools |
| `rodin` | Rodin | 3d |
| `rookout` | Rookout | debugging |
| `roomgpt` | RoomGPT | home-design |
| `root-insurance` | Root Insurance | insurance |
| `rosetta-stone` | Rosetta Stone | language-learning |
| `rossum` | Rossum | document-ai |
| `runpod-ai` | RunPod | models |
| `runway-editor` | Runway | video-editor |
| `runway-gen3` | Runway Gen-3 | video-generator |
| `runway` | Runway | video |
| `rytr` | Rytr | writing-assistants |
| `scalerx` | scalerX | chatbot-builders |
| `salesflare` | Salesflare | crm |
| `salesforce-einstein` | Salesforce Einstein | business-tools |
| `salesforce` | Salesforce | crm |
| `salesloft` | SalesLoft | sales-tools |
| `sambanova` | SambaNova | models |
| `samsara` | Samsara | fleet-management |
| `sanebox` | SaneBox | email-assistants |
| `sap-ariba` | SAP Ariba | supply-chain |
| `sapling` | Sapling | customer-support |
| `sassbook-ai` | Sassbook AI | writing-assistants |
| `satellogic` | Satellogic | space-tech |
| `scale-ai` | Scale AI | data |
| `scalenut` | Scalenut | writing-assistants |
| `scenario` | Scenario | gaming |
| `scholarcy` | Scholarcy | academia |
| `schrodinger` | Schrödinger | drug-discovery |
| `scinapse` | Scinapse | research-tools |
| `scispace` | SciSpace | research-tools |
| `scite-ai` | Scite | research-tools |
| `scrapegraph-ai` | ScrapeGraph AI | devtools |
| `scribbr-ai` | Scribbr | writing-assistants |
| `seaart` | SeaArt | image-generation |
| `seamless-ai` | Seamless AI | lead-generation |
| `seekout` | SeekOut | hr |
| `seismic` | Seismic | sales-tools |
| `semantic-scholar` | Semantic Scholar | research-tools |
| `sembly-ai` | Sembly AI | meeting-assistants |
| `seojuice` | SEOJuice | seo |
| `serno-ai` | Serno | productivity |
| `semgrep-ai` | Semgrep | devtools |
| `semrush-research` | SEMrush | market-research |
| `semrush` | SEMrush | seo |
| `sentry` | Sentry | debugging |
| `servicenow` | ServiceNow | business-tools |
| `sheet-plus` | Sheet+ | spreadsheets |
| `shopify` | Shopify | e-commerce |
| `shorthand` | Shorthand | storytelling |
| `shortly-ai` | Shortly AI | writing-assistants |
| `shortwave` | Shortwave | email-assistants |
| `showpad` | Showpad | sales-tools |
| `sidechef` | SideChef | food |
| `sight-machine` | Sight Machine | manufacturing |
| `similarweb` | SimilarWeb | market-research |
| `simpleshow-ai` | simpleshow | video-generator |
| `siri` | Siri | personal-assistants |
| `sisense-ai` | Sisense | data |
| `sketch-ai` | Sketch | graphic-design |
| `sketchup` | SketchUp | home-design |
| `slab` | Slab | knowledge-management |
| `slashspace` | Slashspace | productivity |
| `slack-ai` | Slack AI | productivity |
| `slidebean` | Slidebean | presentation |
| `slidesai` | SlidesAI | presentation |
| `sloyd` | Sloyd | 3d |
| `smartcat-ai` | Smartcat | translator |
| `smartling` | Smartling | translator |
| `smartly` | Smartly.io | ad-generator |
| `smartrecruiters` | SmartRecruiters | recruiting |
| `smartsheet-ai` | Smartsheet AI | project-management |
| `smolagents` | SmolAgents | ai-agents |
| `snowflake` | Snowflake | data |
| `snyk-ai` | Snyk AI | devtools |
| `socialbee-ai` | SocialBee | social-media-tools |
| `socratic-google` | Socratic by Google | learning-tools |
| `softr-ai` | Softr | app-builders |
| `sonix` | Sonix | transcription |
| `sora` | Sora | video-generator |
| `soundful` | Soundful | music-generation |
| `soundraw` | Soundraw | music-generation |
| `sourcegraph-cody` | Sourcegraph Cody | code-assistant |
| `spacemaker-ai` | Spacemaker AI | architecture |
| `spark-mail` | Spark Mail | email-assistants |
| `speechify` | Speechify | voice-cloning |
| `speechmatics` | Speechmatics | transcription |
| `spellbook` | Spellbook | legal-assistants |
| `spike` | Spike | email-assistants |
| `spire-global` | Spire Global | space-tech |
| `splice` | Splice | music-generation |
| `spline` | Spline | 3d |
| `spot-io` | Spot.io | cloud-management |
| `spotify-podcasters` | Spotify for Podcasters | podcast |
| `spring-health` | Spring Health | healthcare |
| `sprinklr` | Sprinklr | social-media-tools |
| `sprout-social` | Sprout Social | social-media-tools |
| `stability-ai` | Stability AI | models |
| `stable-audio` | Stable Audio | music-generation |
| `stable-diffusion` | Stable Diffusion | image-generation |
| `stable-video` | Stable Video Diffusion | video-generator |
| `stablecog` | Stablecog | image-generation |
| `stack-ai` | Stack AI | ai-agents |
| `stamped-io` | Stamped.io | e-commerce |
| `stampli-ai` | Stampli | finance |
| `starryai` | StarryAI | image-generation |
| `stats-perform` | Stats Perform | sports-analytics |
| `stem-ai` | Stem AI | energy |
| `stepsize-ai` | Stepsize | devtools |
| `steve-ai` | Steve AI | video-generator |
| `stitchfix` | Stitch Fix | fashion |
| `stockcake` | Stockcake | image-generation |
| `stockimg-ai` | StockImg AI | image-generation |
| `storybird` | Storybird | storytelling |
| `storychief` | StoryChief | storytelling |
| `streak` | Streak | crm |
| `stripe` | Stripe | fintech |
| `studysmarter` | StudySmarter | learning-tools |
| `submagic` | Submagic | video-subtitling |
| `subtitlebee` | SubtitleBee | video-subtitling |
| `sudowrite` | Sudowrite | writing-assistants |
| `suki-ai` | Suki AI | healthcare |
| `suno` | Suno | music-generation |
| `sunsama` | Sunsama | productivity |
| `supabase-ai` | Supabase AI | devtools |
| `supademo` | Supademo | marketing |
| `superhuman` | Superhuman | email-assistants |
| `supermaven` | Supermaven | code-assistant |
| `supernormal` | Supernormal | meeting-assistants |
| `surfer-seo` | Surfer SEO | seo |
| `sweep-ai` | Sweep AI | code-assistant |
| `swimm-ai` | Swimm | devtools |
| `sylvera` | Sylvera | climate |
| `synthesia-avatar` | Synthesia | talking-avatar-generator |
| `synthesia` | Synthesia | video |
| `synthesis` | Synthesis | learning-tools |
| `systran` | SYSTRAN | translator |
| `tableau` | Tableau | data |
| `tabnine` | Tabnine | devtools |
| `tactiq` | Tactiq | meeting-assistants |
| `tailor-brands` | Tailor Brands | logo-generator |
| `talkdesk-ai` | Talkdesk | customer-support |
| `talkwalker` | Talkwalker | market-research |
| `tana-ai` | Tana | note-taking-apps |
| `taplio` | Taplio | social-media-tools |
| `taskade` | Taskade | project-management |
| `tavily` | Tavily | devtools |
| `taxjar` | TaxJar | tax-accounting |
| `teal` | Teal | job-tools |
| `teladoc` | Teladoc Health | telemedicine |
| `team-pulse-ai` | Team Pulse | project-management |
| `tempus-ai` | Tempus AI | healthcare |
| `tensor-art` | Tensor.Art | image-generation |
| `testfit` | TestFit | architecture |
| `testim` | Testim | software-testing |
| `tettra` | Tettra | knowledge-management |
| `textio` | Textio | writing-assistants |
| `the-seo-agent` | The SEO Agent | seo |
| `thea-ai` | Thea | learning-tools |
| `theaudiostuff` | The Audio Stuff | audio |
| `thelibrarian` | TheLibrarian.io | personal-assistants |
| `theyes` | The Yes | fashion |
| `theo-ai` | THEO | marketing |
| `thoughtspot` | ThoughtSpot | data |
| `thumbnailcreator` | ThumbnailCreator.com | image-generation |
| `tidio` | Tidio | customer-support |
| `tinybeans` | Tinybeans | parenting |
| `tipalti-ai` | Tipalti | finance |
| `tldv` | tl;dv | meeting-assistants |
| `todoist` | Todoist | productivity |
| `together-ai` | Together AI | devtools |
| `together-inference` | Together AI | models |
| `tome` | Tome | presentation |
| `tomorrow-io` | ClimaCell | weather |
| `tonic-ai` | Tonic AI | synthetic-data |
| `topaz-photo-ai` | Topaz Photo AI | image-editing |
| `topaz-video-ai` | Topaz Video AI | video-enhancer |
| `totango` | Totango | customer-support |
| `transcend-privacy` | Transcend | privacy |
| `transifex` | Transifex | localization |
| `transistor` | Transistor | podcast |
| `transkriptor` | Transkriptor | transcription |
| `tray-io` | Tray.io | workflow-automation |
| `trieve` | Trieve | devtools |
| `trigger-dev` | Trigger.dev | devtools |
| `trint` | Trint | transcription |
| `tripadvisor` | Tripadvisor | travel |
| `tripo3d` | Tripo3D | 3d |
| `trullion` | Trullion | finance |
| `tulip` | Tulip | manufacturing |
| `turbonomic` | Turbonomic | cloud-management |
| `turbopuffer` | Turbopuffer | devtools |
| `turbotax` | TurboTax | tax-accounting |
| `turnitin-ai` | Turnitin | learning-tools |
| `turso` | Turso | devtools |
| `typeform` | Typeform | marketing |
| `typefully` | Typefully | social-media-tools |
| `udemy` | Udemy | learning-tools |
| `udio` | Udio | music-generation |
| `uipath` | UiPath | workflow-automation |
| `uizard` | Uizard | graphic-design |
| `ultimaker-cura` | Ultimaker Cura | 3d-printing |
| `unakin` | Unakin | gaming |
| `unbounce-ai` | Unbounce AI | marketing |
| `undermind` | Undermind | research-tools |
| `unstructured` | Unstructured | devtools |
| `uplight` | Uplight | energy |
| `upscayl` | Upscayl | image-editing |
| `v0` | v0 by Vercel | code-assistant |
| `val-town` | Val Town | devtools |
| `vanta` | Vanta | compliance |
| `vapi` | Vapi | devtools |
| `vast-ai` | Vast.ai | models |
| `vectara` | Vectara | devtools |
| `vectorizer-ai` | Vectorizer.ai | image-editing |
| `vectra-ai` | Vectra AI | devtools |
| `veed-io` | VEED.io | video-editor |
| `vellum` | Vellum | devtools |
| `venice-ai` | Venice AI | chatbots |
| `venngage` | Venngage | infographics |
| `veo2` | Veo 2 | video-generator |
| `verbit` | Verbit | transcription |
| `vercel-ai-platform` | Vercel AI | devtools |
| `vertech-academy` | Vertech Academy | learning-tools |
| `vertex-ai` | Vertex AI | devtools |
| `vic-ai` | Vic.ai | finance |
| `vidflux` | VidFlux | video-generator |
| `vidnoz` | Vidnoz | talking-avatar-generator |
| `vidu` | Vidu | video-generator |
| `vidyo-ai` | Vidyo.ai | video-editor |
| `viggle` | Viggle | video-generator |
| `virtuous` | Virtuous | nonprofit |
| `visily` | Visily | graphic-design |
| `visme-ai` | Visme AI | presentation |
| `vista-social` | Vista Social | social-media-tools |
| `viz-ai` | Viz.ai | medical-imaging |
| `vizard` | Vizard | video-editor |
| `vizcom` | Vizcom | graphic-design |
| `voicetype-ai` | Voicetype AI | transcription |
| `voiceflow` | Voiceflow | chatbot-builders |
| `voicemod` | Voicemod | audio |
| `vue-ai` | Vue.ai | fashion |
| `vyond` | Vyond | animation |
| `waifu2x` | Waifu2x | video-enhancer |
| `wandb-weave` | W&B Weave | devtools |
| `wan-video` | Wan Video | video-generator |
| `wanderlog` | Wanderlog | travel |
| `warmbox` | Warmbox | email-assistants |
| `warp` | Warp | devtools |
| `watermelon-ai` | Watermelon | customer-support |
| `watershed` | Watershed | climate |
| `wave-video` | Wave.video | video-editor |
| `weather-ai` | Weather.ai | weather |
| `weatherbug` | WeatherBug | weather |
| `weaviate` | Weaviate | devtools |
| `webflow` | Webflow | no-code |
| `weglot` | Weglot | localization |
| `weights-biases` | Weights & Biases | devtools |
| `wellsaid-labs` | WellSaid Labs | text-to-speech |
| `whimsical-ai` | Whimsical AI | graphic-design |
| `whisk` | Whisk | food |
| `whisper` | Whisper | transcription |
| `whistle-pets` | Whistle | pets |
| `whoop` | Whoop | fitness |
| `windsurf` | Windsurf | code-assistant |
| `wispr-flow` | Wispr Flow | productivity |
| `wingman` | Wingman | dating |
| `wisecut` | Wisecut | video-editor |
| `whacka` | Whacka | app-builders |
| `wix-adi` | Wix ADI | website-builders |
| `wiz` | Wiz | cybersecurity |
| `woebot` | Woebot | mental-health |
| `wolfram-alpha-ai` | Wolfram Alpha AI | research-tools |
| `wondershare-filmora-ai` | Filmora AI | video-editor |
| `woocommerce` | WooCommerce | e-commerce |
| `wordrific` | Wordrific | seo |
| `wordai` | WordAI | writing-assistants |
| `wordsmith-ai` | Wordsmith | writing-assistants |
| `wordtune` | Wordtune | writing-assistants |
| `wordware` | Wordware | devtools |
| `workable` | Workable | recruiting |
| `workato-ai` | Workato | workflow-automation |
| `workday` | Workday | hr |
| `writecream` | Writecream | copywriting |
| `writeabookai` | WriteABookAI | writing-assistants |
| `writer` | Writer | writing-assistants |
| `writerly` | Writerly | writing-assistants |
| `writesonic-copy` | Writesonic | copywriting |
| `writesonic` | Writesonic | writing-assistants |
| `wysa` | Wysa | mental-health |
| `xpilot-ai` | X-Pilot AI | video-generator |
| `x-ai` | x.ai | calendar-scheduling |
| `xmind` | XMind | mind-mapping |
| `yellow-ai` | Yellow.ai | customer-support |
| `yelp` | Yelp | local-search-engines |
| `younet-ai` | Younet | ai-agents |
| `yodlee` | Yodlee | finance |
| `yotpo-ai` | Yotpo | e-commerce |
| `you-search` | You.com | search-engines |
| `yuka` | Yuka | food |
| `zapier-nocode` | Zapier | no-code |
| `zapier-workflow` | Zapier | workflow-automation |
| `zapier` | Zapier | automation |
| `zebra-medical` | Zebra Medical Vision | medical-imaging |
| `zed-ai` | Zed AI | code-assistant |
| `zendesk` | Zendesk | customer-support |
| `zeni-ai` | Zeni | finance |
| `zenml` | ZenML | devtools |
| `zety` | Zety | resume-tools |
| `zerotwo-ai` | ZeroTwo | productivity |
| `zilliz` | Zilliz | devtools |
| `zillow` | Zillow | real-estate |
| `ziprecruiter` | ZipRecruiter | job-tools |
| `zoho-crm` | Zoho CRM | crm |
| `zoho` | Zoho | business-tools |
| `zoom-ai` | Zoom AI Companion | meeting-assistants |
| `zoominfo` | ZoomInfo | lead-generation |
| `zotero-ai` | Zotero | research-tools |
| `zowie-ai` | Zowie | customer-support |
| `zumper` | Zumper | real-estate |
