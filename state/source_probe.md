# Source probe — 2026-12-14 19:50 UTC

_Ran from: github-actions · 150 candidates · concurrency 6 · timeout 15s_

| status | count | meaning |
|---|---:|---|
| ok | 45 | responded with parseable jobs → **can be added** |
| empty | 20 | 200 but nothing parsed → wrong parser or no jobs right now |
| blocked | 18 | 403/429/999/captcha → do not scrape from this IP; use an aggregator or ATS route |
| not_found | 53 | 404/410 → slug or endpoint is wrong |
| needs_key | 8 | add the secret and re-run |
| error | 6 | DNS/TLS/timeout |

## Answer: **38 new sources responded with jobs** (+7 baseline references)

## baseline  <sub>ok 7 · empty 0 · blocked 0 · not_found 0 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `baseline:arbeitnow` | 300 | 200 | 368 | Chief of Staff; UAV System Engineer - Data Operations (All ge; (Senior) Robotics Software Engineer (All gend |
| ✅ ok | `baseline:remoteok` | 100 | 200 | 638 | Regional Sales Director - Commercial, New Yor; Staff Backend Engineer, Unified Search and Qu; Senior Backend Engineer, GitLab Orbit |
| ✅ ok | `baseline:wwr` | 100 | 200 | 91 | Formidable: General Counsel; Acera: DeFi Trader; Contra: Copy Writer |
| ✅ ok | `baseline:jobicy` | 20 | 200 | 346 | Product Manager - Administration & Governance; Software Engineer - AI Tooling Infrastructure; Software Engineer - Turso |
| ✅ ok | `baseline:himalayas` | 20 | 200 | 78 | Senior Construction Supervisor (Open to Remot; Inbound Sales Development Representative \| Br; Employee Referral Program (Internal Referral  |
| ✅ ok | `baseline:freelancer-rss` | 20 | 200 | 60 | Automotive Business Rebrand; Website or App Development; Customer Support and Order Assistant |
| ✅ ok | `baseline:remotive` | 12 | 200 | 113 | Remote Office Assistant; Customer Service Representative; Inside Sales Contractor |

## precision-queries  <sub>ok 8 · empty 0 · blocked 0 · not_found 0 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `precision:wwr-all-other` | 412 | 200 | 52 | Formidable: General Counsel; Acera: DeFi Trader; Contra: Copy Writer |
| ✅ ok | `precision:jobicy-translation` | 50 | 200 | 502 | Marketing Demand Generation Manager, Europe; Head of Risk; English to Portuguese (Brazil) Linguist for P |
| ✅ ok | `precision:workingnomads-api` | 38 | 200 | 177 | Senior Magento Developer; Senior Vue Developer; Senior C++ Developer |
| ✅ ok | `precision:jobicy-teaching` | 33 | 200 | 466 | Senior Software Engineer; Manager of Implementations, High Touch - EMEA; Field Intelligence Analyst (Tokyo) |
| ✅ ok | `precision:remoteok-writing` | 23 | 200 | 464 | Content Marketer; Business Operations & Admin Coordinator; Senior Software Developer |
| ✅ ok | `precision:remotive-translator` | 12 | 200 | 44 | Remote Office Assistant; Customer Service Representative; Inside Sales Contractor |
| ✅ ok | `precision:remotive-teacher` | 12 | 200 | 63 | Remote Office Assistant; Customer Service Representative; Inside Sales Contractor |
| ✅ ok | `precision:remotive-writer` | 12 | 200 | 125 | Remote Office Assistant; Customer Service Representative; Inside Sales Contractor |

## aggregator-keyed  <sub>ok 0 · empty 0 · blocked 0 · not_found 1 · needs_key 8 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| 🔑 needs_key | `jsearch:arabic-translator` | 0 |  |  | missing secret(s): RAPIDAPI_KEY |
| 🔑 needs_key | `jsearch:esl-teacher` | 0 |  |  | missing secret(s): RAPIDAPI_KEY |
| 🔑 needs_key | `adzuna:gb` | 0 |  |  | missing secret(s): ADZUNA_APP_ID, ADZUNA_APP_KEY |
| 🔑 needs_key | `adzuna:us` | 0 |  |  | missing secret(s): ADZUNA_APP_ID, ADZUNA_APP_KEY |
| 🔑 needs_key | `jooble:arabic-translator` | 0 |  |  | missing secret(s): JOOBLE_API_KEY |
| 🔑 needs_key | `careerjet:arabic-translator` | 0 |  |  | missing secret(s): CAREERJET_AFFID |
| 🔑 needs_key | `reliefweb:arabic` | 0 |  |  | missing secret(s): RELIEFWEB_APPNAME |
| 🔑 needs_key | `reed:arabic-translator` | 0 |  |  | missing secret(s): REED_API_KEY_B64 |
| ❓ not_found | `themuse:writing-editing` | 0 | 404 | 118 | HTTP 404 |

## linkedin  <sub>ok 0 · empty 0 · blocked 4 · not_found 0 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ⛔ blocked | `linkedin:guest-arabic-translator` | 0 | 429 | 82 | HTTP 429 |
| ⛔ blocked | `linkedin:guest-arabic-linguist` | 0 | 429 | 165 | HTTP 429 |
| ⛔ blocked | `linkedin:guest-esl` | 0 | 429 | 117 | HTTP 429 |
| ⛔ blocked | `linkedin:guest-proofreader` | 0 | 429 | 33 | HTTP 429 |

## freelance  <sub>ok 4 · empty 1 · blocked 2 · not_found 0 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `freelancer:api-arabic` | 20 | 200 | 112 | AVEVA E3D Tank Farm Modeling; Legal Translation of Will; Literal French Book Translation Needed |
| ✅ ok | `freelancer:api-esl` | 20 | 200 | 124 | Experienced Phone Sales Closer Needed – Luxur; Creative Marketing & Content Executive; Healthcare SEO Copywriter to Create Patient-F |
| ✅ ok | `freelancer:api-proofreading` | 20 | 200 | 180 | Build Monday.com Media Workflow; Creative Marketing & Content Executive; iPhone Photography Assistance |
| ✅ ok | `workana:writing-translation` | 2 | 200 | 343 | Freelance Jobs; Writing &amp; Translation |
| ⚪ empty | `pph:search-arabic` | 0 | 202 | 110 | 2371 bytes, text/html |
| ⛔ blocked | `guru:arabic-translation` | 0 | 403 | 125 | HTTP 403 |
| ⛔ blocked | `truelancer:arabic` | 0 | 429 | 145 | HTTP 429 |

## ats-language-ai  <sub>ok 5 · empty 6 · blocked 0 · not_found 11 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `greenhouse:agency` | 820 | 200 | 293 | 3D Modeling & Python Specialist - Freelance A; Accounting Specialist - Freelance AI Trainer ; Actuarial Science Specialist - Freelance AI T |
| ✅ ok | `html:dataannotation` | 153 | 200 | 140 | Software EngineerCodingUp to $150+ / hr312 hi; GeneralistGeneralUp to $50 / hr452 hired rece; Data ScientistData &amp; MLUp to $150+ / hr92 |
| ✅ ok | `ashby:mercor` | 100 | 200 | 94 | Strategic Project Lead; Strategic Projects Lead, Deeptune; Administrative Generalist |
| ✅ ok | `greenhouse:turing` | 30 | 200 | 53 | AI Engagement Lead; AI Engagement Lead (Enterprise AI Daniel); Associate Research Partner, Frontier AI |
| ✅ ok | `greenhouse:labelbox` | 15 | 200 | 124 | Cyber Security Intern (contract) ; Director of Marketing; Forward Deployed Engineer, Enterprise Account |
| ⚪ empty | `ashby:deel` | 0 | 200 | 43 | 28 bytes, application/json |
| ⚪ empty | `workable:prolific` | 0 | 200 | 111 | 46 bytes, application/json |
| ⚪ empty | `workable:superannotate` | 0 | 200 | 114 | 53 bytes, application/json |
| ⚪ empty | `workable:toloka` | 0 | 200 | 105 | 46 bytes, application/json |
| ⚪ empty | `smartrecruiters:TELUSInternational` | 0 | 200 | 208 | 52 bytes, application/json |
| ⚪ empty | `smartrecruiters:Welocalize` | 0 | 200 | 176 | 52 bytes, application/json |
| ❓ not_found | `greenhouse:joinhandshake` | 0 | 404 | 48 | HTTP 404 |
| ❓ not_found | `greenhouse:surgeai` | 0 | 404 | 41 | HTTP 404 |
| ❓ not_found | `ashby:surgeai` | 0 | 404 | 116 | HTTP 404 |
| ❓ not_found | `greenhouse:mercor` | 0 | 404 | 27 | HTTP 404 |
| ❓ not_found | `ashby:micro1` | 0 | 404 | 58 | HTTP 404 |
| ❓ not_found | `ashby:pareto` | 0 | 404 | 46 | HTTP 404 |
| ❓ not_found | `greenhouse:superannotate` | 0 | 404 | 26 | HTTP 404 |
| ❓ not_found | `greenhouse:clickworker` | 0 | 404 | 32 | HTTP 404 |
| ❓ not_found | `lever:welocalize` | 0 | 404 | 483 | HTTP 404 |
| ❓ not_found | `greenhouse:welocalize` | 0 | 404 | 28 | HTTP 404 |
| ❓ not_found | `greenhouse:centific` | 0 | 404 | 28 | HTTP 404 |

## ats-lsp  <sub>ok 4 · empty 5 · blocked 0 · not_found 15 · needs_key 0 · error 2</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `smartrecruiters:KeywordsStudios` | 29 | 200 | 186 | Audio Director; Rendering Engineer; シニア3D背景アーティスト |
| ✅ ok | `smartrecruiters:TransPerfect` | 18 | 200 | 179 | Account Manager - Client Services; Spanish Quality Manager & Tester; Project Coordinator |
| ✅ ok | `html:tarjama-careers` | 5 | 200 | 245 | 07
Careers; Open on LinkedIn; View all open positions |
| ✅ ok | `html:torjoman-careers` | 2 | 200 | 389 | العربية; Careers |
| ⚪ empty | `smartrecruiters:Acolad` | 0 | 200 | 175 | 52 bytes, application/json |
| ⚪ empty | `html:transperfect-careers` | 0 | 200 | 127 | 5576 bytes, text/html |
| ⚪ empty | `smartrecruiters:Lionbridge` | 0 | 200 | 160 | 52 bytes, application/json |
| ⚪ empty | `smartrecruiters:RWS` | 0 | 200 | 164 | 52 bytes, application/json |
| ⚪ empty | `html:saudisoft-careers` | 0 | 200 | 4814 | 133427 bytes, text/html |
| ❓ not_found | `lever:unbabel` | 0 | 404 | 327 | HTTP 404 |
| ❓ not_found | `greenhouse:unbabel` | 0 | 404 | 29 | HTTP 404 |
| ❓ not_found | `lever:lilt` | 0 | 404 | 315 | HTTP 404 |
| ❓ not_found | `ashby:lilt` | 0 | 404 | 21 | HTTP 404 |
| ❓ not_found | `greenhouse:phrase` | 0 | 404 | 27 | HTTP 404 |
| ❓ not_found | `greenhouse:crowdin` | 0 | 404 | 27 | HTTP 404 |
| ❓ not_found | `lever:crowdin` | 0 | 404 | 330 | HTTP 404 |
| ❓ not_found | `greenhouse:keywordsstudios` | 0 | 404 | 26 | HTTP 404 |
| ❓ not_found | `greenhouse:acclaro` | 0 | 404 | 26 | HTTP 404 |
| ❓ not_found | `workable:argosmultilingual` | 0 | 404 | 36 | HTTP 404 |
| ❓ not_found | `workable:alconost` | 0 | 404 | 41 | HTTP 404 |
| ❓ not_found | `workable:straker` | 0 | 404 | 39 | HTTP 404 |
| ❓ not_found | `workable:getblend` | 0 | 404 | 39 | HTTP 404 |
| ❓ not_found | `greenhouse:languageline` | 0 | 404 | 28 | HTTP 404 |
| ❓ not_found | `greenhouse:propio` | 0 | 404 | 32 | HTTP 404 |
| 💥 error | `html:lionbridge-careers` | 0 |  | 133 | ClientResponseError: 400, message='Got more than 8190 bytes when reading: b"default-src \'self\' \'unsafe-inlin |
| 💥 error | `html:futuregroup-careers` | 0 |  | 399 | ServerDisconnectedError: Server disconnected |

## ats-edtech  <sub>ok 0 · empty 2 · blocked 0 · not_found 17 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ⚪ empty | `html:nagwa-careers` | 0 | 200 | 1171 | 166616 bytes, text/html |
| ⚪ empty | `html:almentor-careers` | 0 | 200 | 82 | 220903 bytes, text/html |
| ❓ not_found | `greenhouse:preply` | 0 | 404 | 32 | HTTP 404 |
| ❓ not_found | `lever:preply` | 0 | 404 | 85 | HTTP 404 |
| ❓ not_found | `greenhouse:babbel` | 0 | 404 | 26 | HTTP 404 |
| ❓ not_found | `teamtailor:babbel` | 0 | 404 | 383 | HTTP 404 |
| ❓ not_found | `greenhouse:busuu` | 0 | 404 | 31 | HTTP 404 |
| ❓ not_found | `recruitee:lingoda` | 0 | 404 | 401 | HTTP 404 |
| ❓ not_found | `teamtailor:lingoda` | 0 | 404 | 578 | HTTP 404 |
| ❓ not_found | `personio:lingoda` | 0 | 404 | 498 | HTTP 404 |
| ❓ not_found | `greenhouse:cambly` | 0 | 404 | 26 | HTTP 404 |
| ❓ not_found | `lever:cambly` | 0 | 404 | 186 | HTTP 404 |
| ❓ not_found | `recruitee:novakid` | 0 | 404 | 157 | HTTP 404 |
| ❓ not_found | `workable:novakid` | 0 | 404 | 32 | HTTP 404 |
| ❓ not_found | `greenhouse:openenglish` | 0 | 404 | 28 | HTTP 404 |
| ❓ not_found | `greenhouse:engoo` | 0 | 404 | 28 | HTTP 404 |
| ❓ not_found | `workable:abwaab` | 0 | 404 | 38 | HTTP 404 |
| ❓ not_found | `lever:noonacademy` | 0 | 404 | 89 | HTTP 404 |
| ❓ not_found | `html:edraak-careers` | 0 | 404 | 373 | HTTP 404 |

## ats-mena  <sub>ok 1 · empty 0 · blocked 0 · not_found 4 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `workable:tamatem` | 6 | 200 | 42 | Community & Support Intern - UAE Nationals; Freelance Marketing Artist: Video Editor, Mot; Freelance Marketing Artist: Video Editor, Mot |
| ❓ not_found | `lever:anghami` | 0 | 404 | 84 | HTTP 404 |
| ❓ not_found | `recruitee:tamatem` | 0 | 404 | 535 | HTTP 404 |
| ❓ not_found | `html:mawdoo3-careers` | 0 | 404 | 327 | HTTP 404 |
| ❓ not_found | `workable:sarwa` | 0 | 404 | 34 | HTTP 404 |

## remote-boards  <sub>ok 3 · empty 1 · blocked 2 · not_found 0 · needs_key 0 · error 3</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `json:remote1stjobs` | 16364 | 200 | 2285 | Lead Energy Trading & Risk Architect 12 month; Salesforce Technical Lead - 6 month FTC; CUSTOMER SUPPORT ASSOCIATE |
| ✅ ok | `html:remowork-arabic` | 504 | 200 | 773 | Jobs; Job Tracker; Browse Job Categories |
| ✅ ok | `html:dailyremote` | 2 | 200 | 304 | Search jobs by job title; Job application tracker |
| ⚪ empty | `html:dynamitejobs` | 0 | 200 | 141 | 79792 bytes, text/html |
| ⛔ blocked | `html:jobgether` | 0 | 403 | 55 | HTTP 403 + challenge page |
| ⛔ blocked | `html:europeremotely` | 0 | 403 | 381 | HTTP 403 |
| 💥 error | `rss:euremotejobs` | 0 | 520 | 450 | HTTP 520 |
| 💥 error | `rss:remotejobleads` | 0 |  | 15541 | timeout >15s |
| 💥 error | `html:remote-co` | 0 |  | 15367 | timeout >15s |

## translation-boards  <sub>ok 1 · empty 2 · blocked 1 · not_found 0 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `html:translationdirectory` | 2 | 200 | 5095 | Need More Linguistic Jobs?; Do you work for these translation agencies?  |
| ⚪ empty | `html:translatorscafe` | 0 | 200 | 1556 | 0 bytes, text/html |
| ⚪ empty | `html:gotranscript` | 0 | 200 | 109 | 394584 bytes, text/html |
| ⛔ blocked | `html:proz-translation-jobs` | 0 | 403 | 105 | HTTP 403 + challenge page |

## esl-boards  <sub>ok 2 · empty 0 · blocked 0 · not_found 2 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `html:eslbase` | 41 | 200 | 778 | Get job alerts; Get job alerts; In-company English Teacher – Alicante centre  |
| ✅ ok | `html:eslcafe-international` | 8 | 200 | 262 | Job Center; International Job Board; Korean Job Board |
| ❓ not_found | `html:tefl-online` | 0 | 404 | 109 | HTTP 404 |
| ❓ not_found | `html:teachaway-online` | 0 | 404 | 314 | HTTP 404 |

## un-ngo  <sub>ok 4 · empty 0 · blocked 0 · not_found 0 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `html:untalent-arabic` | 193 | 200 | 1389 | Openings; Search; UNHCR - UN High Commissioner for Refugees |
| ✅ ok | `html:impactpool-arabic` | 19 | 200 | 858 | Closing tomorrow:
TRANSLATOR, ARABIC


UNSMIL; Head of Arabic Language Department


Interpol; Closing today:
Interpreter (Arabic-French)


 |
| ✅ ok | `html:idealist-arabic` | 4 | 200 | 284 | Find a Job; Jobs; Find a Job |
| ✅ ok | `html:unjobs-translation` | 1 | 200 | 1108 | Roster - Conference Interpreter, Geneva, Swit |

## mena-boards  <sub>ok 1 · empty 1 · blocked 4 · not_found 1 · needs_key 0 · error 1</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `html:akhtaboot-translator` | 3 | 200 | 1609 | Jobs in Jordan (62); Jobs in Saudi Arabia (7); Jobs in UAE (1) |
| ⚪ empty | `html:mostaql-writing-translation` | 0 | 202 | 246 | 2387 bytes, text/html |
| ⛔ blocked | `html:bayt-translator` | 0 | 403 | 120 | HTTP 403 + challenge page |
| ⛔ blocked | `html:wuzzuf-translator` | 0 | 403 | 99 | HTTP 403 + challenge page |
| ⛔ blocked | `html:gulftalent-translator` | 0 | 403 | 67 | HTTP 403 + challenge page |
| ⛔ blocked | `html:tanqeeb-translator` | 0 | 403 | 134 | HTTP 403 |
| ❓ not_found | `html:ureed-translation` | 0 | 404 | 1600 | HTTP 404 |
| 💥 error | `html:naukrigulf-translator` | 0 |  | 15104 | timeout >15s |

## academic-editing-watchers  <sub>ok 4 · empty 1 · blocked 0 · not_found 2 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `watch:cactus` | 18 | 200 | 1415 | Employer Brand Promise; Life at CACTUS; Open Positions |
| ✅ ok | `watch:enago` | 9 | 200 | 257 | Academic Editor; Reviewer and Journal Expert; Senior Scientific Editor |
| ✅ ok | `watch:scribbr` | 7 | 200 | 71 | Jobs; Jobs; Jobs |
| ✅ ok | `watch:papertrue` | 3 | 201 | 584 | Jobs; Jobs; Jobs |
| ⚪ empty | `watch:prs` | 0 | 200 | 459 | 393325 bytes, text/html |
| ❓ not_found | `watch:scribendi` | 0 | 404 | 367 | HTTP 404 |
| ❓ not_found | `watch:wordvice` | 0 | 404 | 1016 | HTTP 404 |

## major-platforms-blocked  <sub>ok 1 · empty 1 · blocked 5 · not_found 0 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `wellfound:html` | 70 | 200 | 489 | Find Jobs; Customer Success Director; Member of Technical Staff — Audio and Voice A |
| ⚪ empty | `google:jobs` | 0 | 200 | 136 | 94422 bytes, text/html |
| ⛔ blocked | `indeed:html` | 0 | 403 | 42 | HTTP 403 + challenge page |
| ⛔ blocked | `indeed:rss` | 0 | 403 | 27 | HTTP 403 + challenge page |
| ⛔ blocked | `glassdoor:html` | 0 | 403 | 39 | HTTP 403 + challenge page |
| ⛔ blocked | `ziprecruiter:html` | 0 | 403 | 66 | HTTP 403 + challenge page |
| ⛔ blocked | `upwork:search` | 0 | 403 | 65 | HTTP 403 |

## Ready-to-paste config (only boards that answered with jobs)

```python
# GREENHOUSE_COMPANIES additions — 3 boards
    ("Invisible Technologies", "agency"),   # 820 jobs
    ("Labelbox / Alignerr", "labelbox"),   # 15 jobs
    ("Turing", "turing"),   # 30 jobs
```

```python
# ASHBY_COMPANIES additions — 1 boards
    ("Mercor", "mercor"),   # 100 jobs
```

```python
# WORKABLE_COMPANIES additions — 1 boards
    ("Tamatem Games", "tamatem"),   # 6 jobs
```

```python
# SMARTRECRUITERS_COMPANIES additions — 2 boards
    ("Keywords Studios", "KeywordsStudios"),   # 29 jobs
    ("TransPerfect", "TransPerfect"),   # 18 jobs
```

```json
// source_registry.json additions
{"url": "https://weworkremotely.com/categories/all-other-remote-jobs.rss", "source_name": "wwr-all-other", "type": "rss"},
{"url": "https://www.workingnomads.com/api/exposed_jobs/", "source_name": "workingnomads-api", "type": "json"},
{"url": "https://www.remote1stjobs.com/jobs.json", "source_name": "remote1stjobs", "type": "json"},
```

## Secrets to add for the keyed aggregators

Settings → Secrets and variables → Actions → New repository secret: `ADZUNA_APP_ID`, `ADZUNA_APP_KEY`, `CAREERJET_AFFID`, `JOOBLE_API_KEY`, `RAPIDAPI_KEY`, `REED_API_KEY_B64`, `RELIEFWEB_APPNAME`
