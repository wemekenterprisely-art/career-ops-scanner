# Source probe — 2026-11-30 14:10 UTC

_Ran from: github-actions · 150 candidates · concurrency 6 · timeout 15s_

| status | count | meaning |
|---|---:|---|
| ok | 53 | responded with parseable jobs → **can be added** |
| empty | 18 | 200 but nothing parsed → wrong parser or no jobs right now |
| blocked | 13 | 403/429/999/captcha → do not scrape from this IP; use an aggregator or ATS route |
| not_found | 53 | 404/410 → slug or endpoint is wrong |
| needs_key | 8 | add the secret and re-run |
| error | 5 | DNS/TLS/timeout |

## Answer: **46 new sources responded with jobs** (+7 baseline references)

## baseline  <sub>ok 7 · empty 0 · blocked 0 · not_found 0 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `baseline:arbeitnow` | 300 | 200 | 172 | Netzwerk- & IT-Security-Spezialist (m/w/d); Senior Grafikdesigner Amazon Visual Content (; Nachwuchsberater Giro/Zahlungsverkehr gewerbl |
| ✅ ok | `baseline:remoteok` | 100 | 200 | 538 | Field Service Engineer - Glasgow; Field Service Engineer - Derby; Field Service Engineers Midlands |
| ✅ ok | `baseline:wwr` | 100 | 200 | 624 | Snowflake: Account Executive, Latin America; AbbVie: Therapeutic Specialist – Gynecology &; AbbVie: Data Science Program Lead II |
| ✅ ok | `baseline:jobicy` | 20 | 200 | 280 | Cloud Support Engineer; Security Software Engineer; Engineering Manager - MLOps & Analytics |
| ✅ ok | `baseline:himalayas` | 20 | 200 | 89 | Brazil TT Game & Code 3; Legal Expert (Property Law); Senior Full-Stack Software Engineer |
| ✅ ok | `baseline:freelancer-rss` | 20 | 200 | 38 | Creative Short Story Writer &ndash; Beginners; Health Management App Development; 1-Year Marketing &amp; Advertising Partner fo |
| ✅ ok | `baseline:remotive` | 15 | 200 | 110 | Produktspezialist:in (German-speaking); WordPress Theme & Plugin Developer; Content Reviewer - United States |

## precision-queries  <sub>ok 8 · empty 0 · blocked 0 · not_found 0 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `precision:wwr-all-other` | 274 | 200 | 770 | AbbVie: Therapeutic Specialist – Gynecology &; BetterHelp: Psychosociaal Counselor; BetterHelp: Psycholoog |
| ✅ ok | `precision:remoteok-writing` | 36 | 200 | 428 | Senior Software Developer; Technical Lead Norm Compliance; Research Engineer Privacy and Anonymization |
| ✅ ok | `precision:workingnomads-api` | 36 | 200 | 609 | Senior Back-end Developer; Business Development Representative (German S; Senior Analytics Engineer / BI Developer (dbt |
| ✅ ok | `precision:jobicy-teaching` | 35 | 200 | 294 | Senior / Staff AI Engineer; Enterprise Sales Executive, AI Solutions - US; Regional Sales Director, Nordics (Sweden) |
| ✅ ok | `precision:jobicy-translation` | 34 | 200 | 362 | Project Sceptrum - Multilingual AI Coding Eva; Project Sceptrum - Multilingual AI Coding Eva; Project Sceptrum - Multilingual AI Coding Eva |
| ✅ ok | `precision:remotive-translator` | 15 | 200 | 28 | Produktspezialist:in (German-speaking); WordPress Theme & Plugin Developer; Content Reviewer - United States |
| ✅ ok | `precision:remotive-teacher` | 15 | 200 | 37 | Produktspezialist:in (German-speaking); WordPress Theme & Plugin Developer; Content Reviewer - United States |
| ✅ ok | `precision:remotive-writer` | 15 | 200 | 43 | Produktspezialist:in (German-speaking); WordPress Theme & Plugin Developer; Content Reviewer - United States |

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
| ❓ not_found | `themuse:writing-editing` | 0 | 404 | 309 | HTTP 404 |

## linkedin  <sub>ok 2 · empty 0 · blocked 2 · not_found 0 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `linkedin:guest-arabic-translator` | 10 | 200 | 447 | Translators &amp; Linguistic Reviewers; Translation Executive; Translators &amp; Linguistic Reviewers |
| ✅ ok | `linkedin:guest-arabic-linguist` | 10 | 200 | 541 | Postdoctor in critical sociolinguistics; Translation Executive; Translators &amp; Linguistic Reviewers |
| ⛔ blocked | `linkedin:guest-esl` | 0 | 429 | 115 | HTTP 429 |
| ⛔ blocked | `linkedin:guest-proofreader` | 0 | 429 | 76 | HTTP 429 |

## freelance  <sub>ok 5 · empty 0 · blocked 2 · not_found 0 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `freelancer:api-arabic` | 20 | 200 | 193 | Arabic OTT QA Engineer Needed; Vietnamese-English Language Specialist Needed; Cinematic AI Videos for Arabic Stories |
| ✅ ok | `freelancer:api-esl` | 20 | 200 | 196 | Gaming Tech Instagram Collaboration Outreach; Casual PC & Mobile Game Testers -- 2; Handwritten Notes to Word  |
| ✅ ok | `freelancer:api-proofreading` | 20 | 200 | 218 | Engaging Social Media Videography; Sales Driven Lifestyle Content Manager; Real Estate Ad Graphics Design |
| ✅ ok | `workana:writing-translation` | 2 | 200 | 330 | Freelance Jobs; Writing &amp; Translation |
| ✅ ok | `pph:search-arabic` | 1 | 200 | 526 | Post Project |
| ⛔ blocked | `guru:arabic-translation` | 0 | 403 | 85 | HTTP 403 |
| ⛔ blocked | `truelancer:arabic` | 0 | 429 | 70 | HTTP 429 |

## ats-language-ai  <sub>ok 5 · empty 6 · blocked 0 · not_found 11 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `greenhouse:agency` | 827 | 200 | 273 | 3D Modeling & Python Specialist - Freelance A; Accounting Specialist - Freelance AI Trainer ; Actuarial Science Specialist - Freelance AI T |
| ✅ ok | `html:dataannotation` | 133 | 200 | 121 | Software EngineerCodingUp to $150+ / hr312 hi; GeneralistGeneralUp to $50 / hr452 hired rece; Data ScientistData &amp; MLUp to $150+ / hr92 |
| ✅ ok | `ashby:mercor` | 107 | 200 | 77 | Strategic Project Lead; Strategic Projects Lead, Deeptune; Administrative Generalist |
| ✅ ok | `greenhouse:turing` | 31 | 200 | 68 | AI Engagement Lead; Client Director, Financial Services (BFSI); Client Engagement Lead - Pharma & Life Scienc |
| ✅ ok | `greenhouse:labelbox` | 13 | 200 | 56 | Director of Marketing; Forward Deployed Engineer, Enterprise Account; Forward Deployed Engineering Manager |
| ⚪ empty | `ashby:deel` | 0 | 200 | 32 | 28 bytes, application/json |
| ⚪ empty | `workable:prolific` | 0 | 200 | 144 | 46 bytes, application/json |
| ⚪ empty | `workable:superannotate` | 0 | 200 | 137 | 53 bytes, application/json |
| ⚪ empty | `workable:toloka` | 0 | 200 | 127 | 46 bytes, application/json |
| ⚪ empty | `smartrecruiters:TELUSInternational` | 0 | 200 | 232 | 52 bytes, application/json |
| ⚪ empty | `smartrecruiters:Welocalize` | 0 | 200 | 202 | 52 bytes, application/json |
| ❓ not_found | `greenhouse:joinhandshake` | 0 | 404 | 40 | HTTP 404 |
| ❓ not_found | `greenhouse:surgeai` | 0 | 404 | 60 | HTTP 404 |
| ❓ not_found | `ashby:surgeai` | 0 | 404 | 120 | HTTP 404 |
| ❓ not_found | `greenhouse:mercor` | 0 | 404 | 33 | HTTP 404 |
| ❓ not_found | `ashby:micro1` | 0 | 404 | 13 | HTTP 404 |
| ❓ not_found | `ashby:pareto` | 0 | 404 | 12 | HTTP 404 |
| ❓ not_found | `greenhouse:superannotate` | 0 | 404 | 34 | HTTP 404 |
| ❓ not_found | `greenhouse:clickworker` | 0 | 404 | 34 | HTTP 404 |
| ❓ not_found | `lever:welocalize` | 0 | 404 | 10862 | HTTP 404 |
| ❓ not_found | `greenhouse:welocalize` | 0 | 404 | 33 | HTTP 404 |
| ❓ not_found | `greenhouse:centific` | 0 | 404 | 34 | HTTP 404 |

## ats-lsp  <sub>ok 4 · empty 5 · blocked 0 · not_found 15 · needs_key 0 · error 2</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `smartrecruiters:KeywordsStudios` | 28 | 200 | 233 | Rendering Engineer; シニア3D背景アーティスト; 3D 背景アーティスト |
| ✅ ok | `smartrecruiters:TransPerfect` | 18 | 200 | 224 | Account Manager - Client Services; Spanish Quality Manager & Tester; Project Coordinator |
| ✅ ok | `html:tarjama-careers` | 5 | 200 | 389 | 07
Careers; Open on LinkedIn; View all open positions |
| ✅ ok | `html:torjoman-careers` | 2 | 200 | 761 | العربية; Careers |
| ⚪ empty | `smartrecruiters:Acolad` | 0 | 200 | 202 | 52 bytes, application/json |
| ⚪ empty | `html:transperfect-careers` | 0 | 200 | 147 | 5576 bytes, text/html |
| ⚪ empty | `smartrecruiters:Lionbridge` | 0 | 200 | 219 | 52 bytes, application/json |
| ⚪ empty | `smartrecruiters:RWS` | 0 | 200 | 212 | 52 bytes, application/json |
| ⚪ empty | `html:saudisoft-careers` | 0 | 200 | 5033 | 133427 bytes, text/html |
| ❓ not_found | `lever:unbabel` | 0 | 404 | 17 | HTTP 404 |
| ❓ not_found | `greenhouse:unbabel` | 0 | 404 | 39 | HTTP 404 |
| ❓ not_found | `lever:lilt` | 0 | 404 | 9 | HTTP 404 |
| ❓ not_found | `ashby:lilt` | 0 | 404 | 95 | HTTP 404 |
| ❓ not_found | `greenhouse:phrase` | 0 | 404 | 32 | HTTP 404 |
| ❓ not_found | `greenhouse:crowdin` | 0 | 404 | 35 | HTTP 404 |
| ❓ not_found | `lever:crowdin` | 0 | 404 | 7 | HTTP 404 |
| ❓ not_found | `greenhouse:keywordsstudios` | 0 | 404 | 36 | HTTP 404 |
| ❓ not_found | `greenhouse:acclaro` | 0 | 404 | 36 | HTTP 404 |
| ❓ not_found | `workable:argosmultilingual` | 0 | 404 | 114 | HTTP 404 |
| ❓ not_found | `workable:alconost` | 0 | 404 | 117 | HTTP 404 |
| ❓ not_found | `workable:straker` | 0 | 404 | 106 | HTTP 404 |
| ❓ not_found | `workable:getblend` | 0 | 404 | 121 | HTTP 404 |
| ❓ not_found | `greenhouse:languageline` | 0 | 404 | 33 | HTTP 404 |
| ❓ not_found | `greenhouse:propio` | 0 | 404 | 33 | HTTP 404 |
| 💥 error | `html:lionbridge-careers` | 0 |  | 580 | ClientResponseError: 400, message='Got more than 8190 bytes when reading: b"default-src \'self\' \'unsafe-inlin |
| 💥 error | `html:futuregroup-careers` | 0 |  | 186 | ServerDisconnectedError: Server disconnected |

## ats-edtech  <sub>ok 0 · empty 2 · blocked 0 · not_found 17 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ⚪ empty | `html:nagwa-careers` | 0 | 200 | 1429 | 166617 bytes, text/html |
| ⚪ empty | `html:almentor-careers` | 0 | 200 | 1767 | 220845 bytes, text/html |
| ❓ not_found | `greenhouse:preply` | 0 | 404 | 35 | HTTP 404 |
| ❓ not_found | `lever:preply` | 0 | 404 | 5 | HTTP 404 |
| ❓ not_found | `greenhouse:babbel` | 0 | 404 | 33 | HTTP 404 |
| ❓ not_found | `teamtailor:babbel` | 0 | 404 | 489 | HTTP 404 |
| ❓ not_found | `greenhouse:busuu` | 0 | 404 | 32 | HTTP 404 |
| ❓ not_found | `recruitee:lingoda` | 0 | 404 | 189 | HTTP 404 |
| ❓ not_found | `teamtailor:lingoda` | 0 | 404 | 418 | HTTP 404 |
| ❓ not_found | `personio:lingoda` | 0 | 404 | 689 | HTTP 404 |
| ❓ not_found | `greenhouse:cambly` | 0 | 404 | 35 | HTTP 404 |
| ❓ not_found | `lever:cambly` | 0 | 404 | 66 | HTTP 404 |
| ❓ not_found | `recruitee:novakid` | 0 | 404 | 209 | HTTP 404 |
| ❓ not_found | `workable:novakid` | 0 | 404 | 106 | HTTP 404 |
| ❓ not_found | `greenhouse:openenglish` | 0 | 404 | 36 | HTTP 404 |
| ❓ not_found | `greenhouse:engoo` | 0 | 404 | 33 | HTTP 404 |
| ❓ not_found | `workable:abwaab` | 0 | 404 | 113 | HTTP 404 |
| ❓ not_found | `lever:noonacademy` | 0 | 404 | 45 | HTTP 404 |
| ❓ not_found | `html:edraak-careers` | 0 | 404 | 430 | HTTP 404 |

## ats-mena  <sub>ok 1 · empty 0 · blocked 0 · not_found 4 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `workable:tamatem` | 9 | 200 | 128 | AI Artist; AI Artist; AI Artist |
| ❓ not_found | `lever:anghami` | 0 | 404 | 11 | HTTP 404 |
| ❓ not_found | `recruitee:tamatem` | 0 | 404 | 202 | HTTP 404 |
| ❓ not_found | `html:mawdoo3-careers` | 0 | 404 | 465 | HTTP 404 |
| ❓ not_found | `workable:sarwa` | 0 | 404 | 110 | HTTP 404 |

## remote-boards  <sub>ok 5 · empty 1 · blocked 1 · not_found 0 · needs_key 0 · error 2</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `json:remote1stjobs` | 33987 | 200 | 3811 | Community Manager; Business Development Manager (Romania); Assistant VIP Relationship Manager |
| ✅ ok | `html:remowork-arabic` | 473 | 200 | 1122 | Jobs; Job Tracker; Browse Job Categories |
| ✅ ok | `rss:remotejobleads` | 16 | 200 | 499 | Medicare Counselor; Passport Acceptance Agent; Student Loan Counselor |
| ✅ ok | `html:jobgether` | 8 | 200 | 497 | Job search playbook; Job search playbook; Job search playbook |
| ✅ ok | `html:dailyremote` | 2 | 200 | 171 | Search jobs by job title; Job application tracker |
| ⚪ empty | `html:dynamitejobs` | 0 | 200 | 243 | 79774 bytes, text/html |
| ⛔ blocked | `html:europeremotely` | 0 | 403 | 782 | HTTP 403 |
| 💥 error | `rss:euremotejobs` | 0 | 520 | 714 | HTTP 520 |
| 💥 error | `html:remote-co` | 0 |  | 15378 | timeout >15s |

## translation-boards  <sub>ok 1 · empty 2 · blocked 1 · not_found 0 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `html:translationdirectory` | 2 | 200 | 2150 | Need More Linguistic Jobs?; Do you work for these translation agencies?  |
| ⚪ empty | `html:translatorscafe` | 0 | 200 | 580 | 0 bytes, text/html |
| ⚪ empty | `html:gotranscript` | 0 | 200 | 374 | 393712 bytes, text/html |
| ⛔ blocked | `html:proz-translation-jobs` | 0 | 403 | 71 | HTTP 403 + challenge page |

## esl-boards  <sub>ok 2 · empty 0 · blocked 0 · not_found 2 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `html:eslbase` | 41 | 200 | 2745 | Get job alerts; Get job alerts; English Instructor (Gangnam, Seoul) |
| ✅ ok | `html:eslcafe-international` | 8 | 200 | 213 | Job Center; International Job Board; Korean Job Board |
| ❓ not_found | `html:tefl-online` | 0 | 404 | 296 | HTTP 404 |
| ❓ not_found | `html:teachaway-online` | 0 | 404 | 308 | HTTP 404 |

## un-ngo  <sub>ok 4 · empty 0 · blocked 0 · not_found 0 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `html:untalent-arabic` | 200 | 200 | 1476 | Openings; Search; WHO - World Health Organization |
| ✅ ok | `html:impactpool-arabic` | 15 | 200 | 642 | Arabic Language Interpreter


IRC - Internati; New job:
Head of Arabic Language Department

; Labour Migration Consultant


IOM - Internati |
| ✅ ok | `html:idealist-arabic` | 4 | 200 | 290 | Find a Job; Jobs; Find a Job |
| ✅ ok | `html:unjobs-translation` | 3 | 200 | 1033 | Roster - Conference Interpreter, Geneva, Swit; Register as a Conference and Language Service; Register as Conference Short-term Staff, Rome |

## mena-boards  <sub>ok 4 · empty 0 · blocked 2 · not_found 1 · needs_key 0 · error 1</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `html:bayt-translator` | 181 | 200 | 4371 | Job Search; Jobs by Location; Executive Jobs |
| ✅ ok | `html:mostaql-writing-translation` | 9 | 200 | 555 | مشاريع أعمال; مشاريع برمجة; مشاريع ذكاء اصطناعي |
| ✅ ok | `html:tanqeeb-translator` | 7 | 200 | 453 | إدارة وظائفي; وظائف برواتب; صاحب عمل؟
                                    |
| ✅ ok | `html:akhtaboot-translator` | 4 | 200 | 1895 | Jobs in Jordan (45); Jobs in Saudi Arabia (7); Jobs in Qatar (3) |
| ⛔ blocked | `html:wuzzuf-translator` | 0 | 403 | 58 | HTTP 403 + challenge page |
| ⛔ blocked | `html:gulftalent-translator` | 0 | 403 | 121 | HTTP 403 + challenge page |
| ❓ not_found | `html:ureed-translation` | 0 | 404 | 2224 | HTTP 404 |
| 💥 error | `html:naukrigulf-translator` | 0 |  | 15560 | timeout >15s |

## academic-editing-watchers  <sub>ok 4 · empty 1 · blocked 0 · not_found 2 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `watch:cactus` | 18 | 200 | 2289 | Employer Brand Promise; Life at CACTUS; Open Positions |
| ✅ ok | `watch:enago` | 9 | 200 | 409 | Academic Editor; Reviewer and Journal Expert; Senior Scientific Editor |
| ✅ ok | `watch:scribbr` | 7 | 200 | 105 | Jobs; Jobs; Jobs |
| ✅ ok | `watch:papertrue` | 3 | 201 | 381 | Jobs; Jobs; Jobs |
| ⚪ empty | `watch:prs` | 0 | 200 | 369 | 386331 bytes, text/html |
| ❓ not_found | `watch:scribendi` | 0 | 404 | 301 | HTTP 404 |
| ❓ not_found | `watch:wordvice` | 0 | 404 | 1126 | HTTP 404 |

## major-platforms-blocked  <sub>ok 1 · empty 1 · blocked 5 · not_found 0 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `wellfound:html` | 70 | 200 | 597 | Find Jobs; Staff Engineering Manager, Security; Staff Software Engineer |
| ⚪ empty | `google:jobs` | 0 | 200 | 131 | 94013 bytes, text/html |
| ⛔ blocked | `indeed:html` | 0 | 401 | 39 | HTTP 401 + challenge page |
| ⛔ blocked | `indeed:rss` | 0 | 403 | 30 | HTTP 403 + challenge page |
| ⛔ blocked | `glassdoor:html` | 0 | 403 | 39 | HTTP 403 + challenge page |
| ⛔ blocked | `ziprecruiter:html` | 0 | 403 | 36 | HTTP 403 + challenge page |
| ⛔ blocked | `upwork:search` | 0 | 403 | 66 | HTTP 403 |

## Ready-to-paste config (only boards that answered with jobs)

```python
# GREENHOUSE_COMPANIES additions — 3 boards
    ("Invisible Technologies", "agency"),   # 827 jobs
    ("Labelbox / Alignerr", "labelbox"),   # 13 jobs
    ("Turing", "turing"),   # 31 jobs
```

```python
# ASHBY_COMPANIES additions — 1 boards
    ("Mercor", "mercor"),   # 107 jobs
```

```python
# WORKABLE_COMPANIES additions — 1 boards
    ("Tamatem Games", "tamatem"),   # 9 jobs
```

```python
# SMARTRECRUITERS_COMPANIES additions — 2 boards
    ("Keywords Studios", "KeywordsStudios"),   # 28 jobs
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
