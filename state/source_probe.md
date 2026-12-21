# Source probe — 2026-12-21 10:59 UTC

_Ran from: github-actions · 150 candidates · concurrency 6 · timeout 15s_

| status | count | meaning |
|---|---:|---|
| ok | 50 | responded with parseable jobs → **can be added** |
| empty | 17 | 200 but nothing parsed → wrong parser or no jobs right now |
| blocked | 16 | 403/429/999/captcha → do not scrape from this IP; use an aggregator or ATS route |
| not_found | 54 | 404/410 → slug or endpoint is wrong |
| needs_key | 8 | add the secret and re-run |
| error | 5 | DNS/TLS/timeout |

## Answer: **43 new sources responded with jobs** (+7 baseline references)

## baseline  <sub>ok 7 · empty 0 · blocked 0 · not_found 0 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `baseline:arbeitnow` | 300 | 200 | 155 | Founding Account Executive (DACH); Ärztin / Arzt in Weiterbildung für Allgemeinm; Verkaufsberater:in im Aussendienst – Krantech |
| ✅ ok | `baseline:wwr` | 100 | 200 | 109 | garden3d: Motion Designer; Code4AI: Python Coding AI Trainer; Grouse Software Labs Inc: Part Time: Growth & |
| ✅ ok | `baseline:remoteok` | 99 | 200 | 442 | Nexthink Experience Delivery Lead; Procurement Excellence and AI Lead; Sr. Manager, Transformation |
| ✅ ok | `baseline:himalayas` | 20 | 200 | 127 | Commercial Marketing Specialist - Americas AV; Talent Specialist; Senior Observability Architect \| Netherlands  |
| ✅ ok | `baseline:freelancer-rss` | 20 | 200 | 93 | Natural Full-Property Landscape Design; Classic Oil-Painting Family Portrait; BDM - ERP &amp; Software Development Projects |
| ✅ ok | `baseline:jobicy` | 14 | 200 | 228 | Account Director; Conceptual Copywriter; Senior Engineering Manager |
| ✅ ok | `baseline:remotive` | 13 | 200 | 126 | Senior React Full-stack Developer; Relentlessly Curious Payments Operations Spec; Tech Lead Full-Stack Rails Engineer |

## precision-queries  <sub>ok 8 · empty 0 · blocked 0 · not_found 0 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `precision:wwr-all-other` | 393 | 200 | 38 | Code4AI: Python Coding AI Trainer; Oasis Marketing Solutions: Healthcare Sales S; Acera: DeFi Trader |
| ✅ ok | `precision:workingnomads-api` | 38 | 200 | 179 | Relentlessly Curious Payments Operations Spec; Protocol Review Specialist; Appointment Setting Representative |
| ✅ ok | `precision:jobicy-translation` | 36 | 200 | 288 | Alpheratz Project - Valencia (Spain) Translat; Alpheratz Project - Polish (Poland) Translati; Alpheratz Project - Galician (Spain) Translat |
| ✅ ok | `precision:jobicy-teaching` | 24 | 200 | 263 | RVP, Enterprise Sales Leader; Group Exercise & Education Provider – Pulmona; Developer Relations Engineer (London, UK) |
| ✅ ok | `precision:remoteok-writing` | 24 | 200 | 357 | Senior Recruiter; Firearms and Ammunition Specialist; Head of Marketing & Communications |
| ✅ ok | `precision:remotive-translator` | 13 | 200 | 17 | Senior React Full-stack Developer; Relentlessly Curious Payments Operations Spec; Tech Lead Full-Stack Rails Engineer |
| ✅ ok | `precision:remotive-teacher` | 13 | 200 | 58 | Senior React Full-stack Developer; Relentlessly Curious Payments Operations Spec; Tech Lead Full-Stack Rails Engineer |
| ✅ ok | `precision:remotive-writer` | 13 | 200 | 41 | Senior React Full-stack Developer; Relentlessly Curious Payments Operations Spec; Tech Lead Full-Stack Rails Engineer |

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
| ❓ not_found | `themuse:writing-editing` | 0 | 404 | 151 | HTTP 404 |

## linkedin  <sub>ok 3 · empty 0 · blocked 1 · not_found 0 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `linkedin:guest-arabic-translator` | 10 | 200 | 430 | Penerjemah Mandarin; Trilingual Translator &amp; Interpreter Speci; Brazilian Portuguese Translator |
| ✅ ok | `linkedin:guest-arabic-linguist` | 10 | 200 | 419 | Assistant Professor- Spanish &amp; Portuguese; Singhalese Linguist CAT II - CENTCOM; Specialist Dermatologist (Arabic Speaker) - A |
| ✅ ok | `linkedin:guest-esl` | 10 | 200 | 482 | Full-Time Bilingual English Teacher \| Speakin; ინგლისური ენის პედაგოგი; IELTS &amp; English Tutor (Remote) |
| ⛔ blocked | `linkedin:guest-proofreader` | 0 | 429 | 41 | HTTP 429 |

## freelance  <sub>ok 5 · empty 0 · blocked 2 · not_found 0 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `freelancer:api-arabic` | 20 | 200 | 105 | Polish Hebrew-English Educational Book; Vietnamese to English Translator Required -- ; English Spanish Marketing Translation |
| ✅ ok | `freelancer:api-esl` | 20 | 200 | 100 | Japanese-English Executive Assistant KL; Personal/Virtual Assistant – Fluent in Englis; Sales Development Representative, B2B outboun |
| ✅ ok | `freelancer:api-proofreading` | 20 | 200 | 124 | Scandinavian Brand Design & 3D Content; Clean YouTube Video Editing; Host Live TikTok Remote Indonesia |
| ✅ ok | `workana:writing-translation` | 2 | 200 | 217 | Freelance Jobs; Writing &amp; Translation |
| ✅ ok | `pph:search-arabic` | 1 | 200 | 393 | Post Project |
| ⛔ blocked | `guru:arabic-translation` | 0 | 403 | 108 | HTTP 403 |
| ⛔ blocked | `truelancer:arabic` | 0 | 429 | 73 | HTTP 429 |

## ats-language-ai  <sub>ok 5 · empty 6 · blocked 0 · not_found 11 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `greenhouse:agency` | 817 | 200 | 210 | 3D Modeling & Python Specialist - Freelance A; Accounting Specialist - Freelance AI Trainer ; Actuarial Science Specialist - Freelance AI T |
| ✅ ok | `html:dataannotation` | 153 | 200 | 129 | Software EngineerCodingUp to $150+ / hr312 hi; GeneralistGeneralUp to $50 / hr452 hired rece; Data ScientistData &amp; MLUp to $150+ / hr92 |
| ✅ ok | `ashby:mercor` | 95 | 200 | 89 | Security Engineer; Strategic Project Lead; Strategic Projects Lead, Deeptune |
| ✅ ok | `greenhouse:turing` | 27 | 200 | 57 | AI Engagement Lead; AI Engagement Lead (Enterprise AI Daniel); Associate Research Partner, Frontier AI |
| ✅ ok | `greenhouse:labelbox` | 14 | 200 | 65 | Cyber Security Intern (contract) ; Director of Marketing; Forward Deployed Engineer, Enterprise Account |
| ⚪ empty | `ashby:deel` | 0 | 200 | 56 | 28 bytes, application/json |
| ⚪ empty | `workable:prolific` | 0 | 200 | 65 | 46 bytes, application/json |
| ⚪ empty | `workable:superannotate` | 0 | 200 | 68 | 53 bytes, application/json |
| ⚪ empty | `workable:toloka` | 0 | 200 | 69 | 46 bytes, application/json |
| ⚪ empty | `smartrecruiters:TELUSInternational` | 0 | 200 | 190 | 52 bytes, application/json |
| ⚪ empty | `smartrecruiters:Welocalize` | 0 | 200 | 222 | 52 bytes, application/json |
| ❓ not_found | `greenhouse:joinhandshake` | 0 | 404 | 43 | HTTP 404 |
| ❓ not_found | `greenhouse:surgeai` | 0 | 404 | 42 | HTTP 404 |
| ❓ not_found | `ashby:surgeai` | 0 | 404 | 78 | HTTP 404 |
| ❓ not_found | `greenhouse:mercor` | 0 | 404 | 40 | HTTP 404 |
| ❓ not_found | `ashby:micro1` | 0 | 404 | 34 | HTTP 404 |
| ❓ not_found | `ashby:pareto` | 0 | 404 | 28 | HTTP 404 |
| ❓ not_found | `greenhouse:superannotate` | 0 | 404 | 30 | HTTP 404 |
| ❓ not_found | `greenhouse:clickworker` | 0 | 404 | 23 | HTTP 404 |
| ❓ not_found | `lever:welocalize` | 0 | 404 | 339 | HTTP 404 |
| ❓ not_found | `greenhouse:welocalize` | 0 | 404 | 26 | HTTP 404 |
| ❓ not_found | `greenhouse:centific` | 0 | 404 | 29 | HTTP 404 |

## ats-lsp  <sub>ok 4 · empty 5 · blocked 0 · not_found 15 · needs_key 0 · error 2</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `smartrecruiters:KeywordsStudios` | 31 | 200 | 207 | Art Director ; Account Manager - Japan ; Audio Director |
| ✅ ok | `smartrecruiters:TransPerfect` | 18 | 200 | 246 | Account Manager - Client Services; Spanish Quality Manager & Tester; Project Coordinator |
| ✅ ok | `html:tarjama-careers` | 5 | 200 | 254 | 07
Careers; Open on LinkedIn; View all open positions |
| ✅ ok | `html:torjoman-careers` | 2 | 200 | 441 | العربية; Careers |
| ⚪ empty | `smartrecruiters:Acolad` | 0 | 200 | 269 | 52 bytes, application/json |
| ⚪ empty | `html:transperfect-careers` | 0 | 200 | 128 | 5576 bytes, text/html |
| ⚪ empty | `smartrecruiters:Lionbridge` | 0 | 200 | 146 | 52 bytes, application/json |
| ⚪ empty | `smartrecruiters:RWS` | 0 | 200 | 174 | 52 bytes, application/json |
| ⚪ empty | `html:saudisoft-careers` | 0 | 200 | 2445 | 133428 bytes, text/html |
| ❓ not_found | `lever:unbabel` | 0 | 404 | 783 | HTTP 404 |
| ❓ not_found | `greenhouse:unbabel` | 0 | 404 | 27 | HTTP 404 |
| ❓ not_found | `lever:lilt` | 0 | 404 | 336 | HTTP 404 |
| ❓ not_found | `ashby:lilt` | 0 | 404 | 15 | HTTP 404 |
| ❓ not_found | `greenhouse:phrase` | 0 | 404 | 28 | HTTP 404 |
| ❓ not_found | `greenhouse:crowdin` | 0 | 404 | 29 | HTTP 404 |
| ❓ not_found | `lever:crowdin` | 0 | 404 | 321 | HTTP 404 |
| ❓ not_found | `greenhouse:keywordsstudios` | 0 | 404 | 27 | HTTP 404 |
| ❓ not_found | `greenhouse:acclaro` | 0 | 404 | 30 | HTTP 404 |
| ❓ not_found | `workable:argosmultilingual` | 0 | 404 | 32 | HTTP 404 |
| ❓ not_found | `workable:alconost` | 0 | 404 | 238 | HTTP 404 |
| ❓ not_found | `workable:straker` | 0 | 404 | 94 | HTTP 404 |
| ❓ not_found | `workable:getblend` | 0 | 404 | 35 | HTTP 404 |
| ❓ not_found | `greenhouse:languageline` | 0 | 404 | 28 | HTTP 404 |
| ❓ not_found | `greenhouse:propio` | 0 | 404 | 30 | HTTP 404 |
| 💥 error | `html:lionbridge-careers` | 0 |  | 143 | ClientResponseError: 400, message='Got more than 8190 bytes when reading: b"default-src \'self\' \'unsafe-inlin |
| 💥 error | `html:futuregroup-careers` | 0 |  | 425 | ServerDisconnectedError: Server disconnected |

## ats-edtech  <sub>ok 0 · empty 1 · blocked 0 · not_found 18 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ⚪ empty | `html:nagwa-careers` | 0 | 200 | 379 | 169514 bytes, text/html |
| ❓ not_found | `greenhouse:preply` | 0 | 404 | 26 | HTTP 404 |
| ❓ not_found | `lever:preply` | 0 | 404 | 82 | HTTP 404 |
| ❓ not_found | `greenhouse:babbel` | 0 | 404 | 41 | HTTP 404 |
| ❓ not_found | `teamtailor:babbel` | 0 | 404 | 373 | HTTP 404 |
| ❓ not_found | `greenhouse:busuu` | 0 | 404 | 26 | HTTP 404 |
| ❓ not_found | `recruitee:lingoda` | 0 | 404 | 194 | HTTP 404 |
| ❓ not_found | `teamtailor:lingoda` | 0 | 404 | 405 | HTTP 404 |
| ❓ not_found | `personio:lingoda` | 0 | 404 | 570 | HTTP 404 |
| ❓ not_found | `greenhouse:cambly` | 0 | 404 | 28 | HTTP 404 |
| ❓ not_found | `lever:cambly` | 0 | 404 | 98 | HTTP 404 |
| ❓ not_found | `recruitee:novakid` | 0 | 404 | 521 | HTTP 404 |
| ❓ not_found | `workable:novakid` | 0 | 404 | 34 | HTTP 404 |
| ❓ not_found | `greenhouse:openenglish` | 0 | 404 | 27 | HTTP 404 |
| ❓ not_found | `greenhouse:engoo` | 0 | 404 | 24 | HTTP 404 |
| ❓ not_found | `workable:abwaab` | 0 | 404 | 56 | HTTP 404 |
| ❓ not_found | `lever:noonacademy` | 0 | 404 | 418 | HTTP 404 |
| ❓ not_found | `html:edraak-careers` | 0 | 404 | 542 | HTTP 404 |
| ❓ not_found | `html:almentor-careers` | 0 | 404 | 1719 | HTTP 404 |

## ats-mena  <sub>ok 1 · empty 0 · blocked 0 · not_found 4 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `workable:tamatem` | 6 | 200 | 53 | Community & Support Intern - UAE Nationals; Freelance Marketing Artist: Video Editor, Mot; Freelance Marketing Artist: Video Editor, Mot |
| ❓ not_found | `lever:anghami` | 0 | 404 | 82 | HTTP 404 |
| ❓ not_found | `recruitee:tamatem` | 0 | 404 | 144 | HTTP 404 |
| ❓ not_found | `html:mawdoo3-careers` | 0 | 404 | 572 | HTTP 404 |
| ❓ not_found | `workable:sarwa` | 0 | 404 | 34 | HTTP 404 |

## remote-boards  <sub>ok 4 · empty 1 · blocked 2 · not_found 0 · needs_key 0 · error 2</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `json:remote1stjobs` | 18827 | 200 | 2111 | Sr. Product Manager, Mobile App; Senior Marketing Designer; Customer Care System |
| ✅ ok | `html:remowork-arabic` | 581 | 200 | 365 | Jobs; Job Tracker; Browse Job Categories |
| ✅ ok | `rss:remotejobleads` | 16 | 200 | 732 | Architectural &#038; Interior Visualization S; Architectural &#038; Interior Visualization S; Piping &#038; Instrumentation Diagram (P&#038 |
| ✅ ok | `html:dailyremote` | 2 | 200 | 124 | Search jobs by job title; Job application tracker |
| ⚪ empty | `html:dynamitejobs` | 0 | 200 | 189 | 214005 bytes, text/html |
| ⛔ blocked | `html:jobgether` | 0 | 403 | 61 | HTTP 403 + challenge page |
| ⛔ blocked | `html:europeremotely` | 0 | 403 | 463 | HTTP 403 |
| 💥 error | `rss:euremotejobs` | 0 | 520 | 195 | HTTP 520 |
| 💥 error | `html:remote-co` | 0 |  | 15613 | timeout >15s |

## translation-boards  <sub>ok 1 · empty 1 · blocked 2 · not_found 0 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `html:translationdirectory` | 2 | 200 | 1736 | Need More Linguistic Jobs?; Do you work for these translation agencies?  |
| ⚪ empty | `html:gotranscript` | 0 | 200 | 120 | 394680 bytes, text/html |
| ⛔ blocked | `html:proz-translation-jobs` | 0 | 403 | 68 | HTTP 403 + challenge page |
| ⛔ blocked | `html:translatorscafe` | 0 | 503 | 254 | HTTP 503 |

## esl-boards  <sub>ok 2 · empty 0 · blocked 0 · not_found 2 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `html:eslbase` | 40 | 200 | 2157 | Get job alerts; Get job alerts; English language assistants for Galicia (Febr |
| ✅ ok | `html:eslcafe-international` | 8 | 200 | 413 | Job Center; International Job Board; Korean Job Board |
| ❓ not_found | `html:tefl-online` | 0 | 404 | 175 | HTTP 404 |
| ❓ not_found | `html:teachaway-online` | 0 | 404 | 236 | HTTP 404 |

## un-ngo  <sub>ok 4 · empty 0 · blocked 0 · not_found 0 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `html:untalent-arabic` | 179 | 200 | 1270 | Openings; Search; CERN - European Organization for Nuclear Rese |
| ✅ ok | `html:impactpool-arabic` | 16 | 200 | 575 | TRANSLATOR, ARABIC


UNSMIL - United Nations ; Job is closed:
Head of Arabic Language Depart; Interpreter (Arabic)


IOM - International Or |
| ✅ ok | `html:idealist-arabic` | 4 | 200 | 162 | Find a Job; Jobs; Find a Job |
| ✅ ok | `html:unjobs-translation` | 1 | 200 | 942 | Roster - Conference Interpreter, Geneva, Swit |

## mena-boards  <sub>ok 1 · empty 1 · blocked 4 · not_found 1 · needs_key 0 · error 1</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `html:akhtaboot-translator` | 4 | 200 | 1433 | Jobs in Jordan (59); Jobs in Saudi Arabia (7); Jobs in UAE (5) |
| ⚪ empty | `html:mostaql-writing-translation` | 0 | 202 | 296 | 2387 bytes, text/html |
| ⛔ blocked | `html:bayt-translator` | 0 | 403 | 81 | HTTP 403 + challenge page |
| ⛔ blocked | `html:wuzzuf-translator` | 0 | 403 | 236 | HTTP 403 + challenge page |
| ⛔ blocked | `html:gulftalent-translator` | 0 | 403 | 86 | HTTP 403 + challenge page |
| ⛔ blocked | `html:tanqeeb-translator` | 0 | 403 | 169 | HTTP 403 |
| ❓ not_found | `html:ureed-translation` | 0 | 404 | 1006 | HTTP 404 |
| 💥 error | `html:naukrigulf-translator` | 0 |  | 15328 | timeout >15s |

## academic-editing-watchers  <sub>ok 4 · empty 1 · blocked 0 · not_found 2 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `watch:cactus` | 18 | 200 | 1766 | Employer Brand Promise; Life at CACTUS; Open Positions |
| ✅ ok | `watch:enago` | 9 | 200 | 194 | Academic Editor; Reviewer and Journal Expert; Senior Scientific Editor |
| ✅ ok | `watch:scribbr` | 7 | 200 | 90 | Jobs; Jobs; Jobs |
| ✅ ok | `watch:papertrue` | 3 | 201 | 504 | Jobs; Jobs; Jobs |
| ⚪ empty | `watch:prs` | 0 | 200 | 462 | 396159 bytes, text/html |
| ❓ not_found | `watch:scribendi` | 0 | 404 | 292 | HTTP 404 |
| ❓ not_found | `watch:wordvice` | 0 | 404 | 1083 | HTTP 404 |

## major-platforms-blocked  <sub>ok 1 · empty 1 · blocked 5 · not_found 0 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `wellfound:html` | 69 | 200 | 325 | Find Jobs; Senior Data Scientist -  Retention &amp; Life; Director, Data Science |
| ⚪ empty | `google:jobs` | 0 | 200 | 129 | 95312 bytes, text/html |
| ⛔ blocked | `indeed:html` | 0 | 403 | 71 | HTTP 403 + challenge page |
| ⛔ blocked | `indeed:rss` | 0 | 403 | 31 | HTTP 403 + challenge page |
| ⛔ blocked | `glassdoor:html` | 0 | 403 | 46 | HTTP 403 + challenge page |
| ⛔ blocked | `ziprecruiter:html` | 0 | 403 | 91 | HTTP 403 + challenge page |
| ⛔ blocked | `upwork:search` | 0 | 403 | 102 | HTTP 403 |

## Ready-to-paste config (only boards that answered with jobs)

```python
# GREENHOUSE_COMPANIES additions — 3 boards
    ("Invisible Technologies", "agency"),   # 817 jobs
    ("Labelbox / Alignerr", "labelbox"),   # 14 jobs
    ("Turing", "turing"),   # 27 jobs
```

```python
# ASHBY_COMPANIES additions — 1 boards
    ("Mercor", "mercor"),   # 95 jobs
```

```python
# WORKABLE_COMPANIES additions — 1 boards
    ("Tamatem Games", "tamatem"),   # 6 jobs
```

```python
# SMARTRECRUITERS_COMPANIES additions — 2 boards
    ("Keywords Studios", "KeywordsStudios"),   # 31 jobs
    ("TransPerfect", "TransPerfect"),   # 18 jobs
```

```json
// source_registry.json additions
{"url": "https://weworkremotely.com/categories/all-other-remote-jobs.rss", "source_name": "wwr-all-other", "type": "rss"},
{"url": "https://www.workingnomads.com/api/exposed_jobs/", "source_name": "workingnomads-api", "type": "json"},
{"url": "https://www.remotejobleads.com/feed/", "source_name": "remotejobleads", "type": "rss"},
{"url": "https://www.remote1stjobs.com/jobs.json", "source_name": "remote1stjobs", "type": "json"},
```

## Secrets to add for the keyed aggregators

Settings → Secrets and variables → Actions → New repository secret: `ADZUNA_APP_ID`, `ADZUNA_APP_KEY`, `CAREERJET_AFFID`, `JOOBLE_API_KEY`, `RAPIDAPI_KEY`, `REED_API_KEY_B64`, `RELIEFWEB_APPNAME`
