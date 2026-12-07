# Source probe — 2026-12-07 13:58 UTC

_Ran from: github-actions · 150 candidates · concurrency 6 · timeout 15s_

| status | count | meaning |
|---|---:|---|
| ok | 53 | responded with parseable jobs → **can be added** |
| empty | 16 | 200 but nothing parsed → wrong parser or no jobs right now |
| blocked | 17 | 403/429/999/captcha → do not scrape from this IP; use an aggregator or ATS route |
| not_found | 53 | 404/410 → slug or endpoint is wrong |
| needs_key | 8 | add the secret and re-run |
| error | 3 | DNS/TLS/timeout |

## Answer: **46 new sources responded with jobs** (+7 baseline references)

## baseline  <sub>ok 7 · empty 0 · blocked 0 · not_found 0 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `baseline:arbeitnow` | 300 | 200 | 132 | Account Executive, Germany; Quereinstieg Vertrieb (m/w/d) - Dein Start im; Junior Account Executive (m/w/d) – Dein Karri |
| ✅ ok | `baseline:wwr` | 100 | 200 | 553 | Smartkarma: Sales Specialist - EMEA; Intermedia: Senior UI/UX Designer; Intermedia: Project Manager - AI Launch Manag |
| ✅ ok | `baseline:remoteok` | 99 | 200 | 446 | Implementation Engineer - Contract; Associate Attorney; Billing Specialist |
| ✅ ok | `baseline:jobicy` | 20 | 200 | 194 | Head of AI Native Operations; OrioleDB Deployment Engineer; AWS Partner Marketing Manager |
| ✅ ok | `baseline:himalayas` | 20 | 200 | 34 | Profesionales de Business Intelligence; Snowbell Smartphone Shopping Experience Surve; Polish to English Video-Remote Interpreter |
| ✅ ok | `baseline:freelancer-rss` | 20 | 200 | 13 | Chef de Partie Cuisine Fran&ccedil;aise; Accurate Contact Data Entry; Build a Modern Online Store |
| ✅ ok | `baseline:remotive` | 14 | 200 | 43 | US Remote Patient Care Advocate (Customer Ser; Freelance Writer; Freelance Copywriter |

## precision-queries  <sub>ok 8 · empty 0 · blocked 0 · not_found 0 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `precision:wwr-all-other` | 353 | 200 | 732 | Stripe: Partner Development Manager, Strategi; Pinterest: Staff Machine Learning Engineer, C; Coinbase: Regulatory Compliance Manager |
| ✅ ok | `precision:jobicy-translation` | 42 | 200 | 262 | English to German (Switzerland) Review Lead f; English to Georgian Review Lead for UI, Marke; Artemis AI Data Rater - Swedish |
| ✅ ok | `precision:workingnomads-api` | 37 | 200 | 63 | Senior Blockchain Developer; Personalized Internet Assessor - German; Personalized Internet Assessor - Spanish Spea |
| ✅ ok | `precision:jobicy-teaching` | 29 | 200 | 268 | Customer Support Engineer, Tier 2 - Mexico; OrioleDB Deployment Engineer; School of Product Management - Accelerator Me |
| ✅ ok | `precision:remoteok-writing` | 24 | 200 | 384 | Developer Relations; Senior Software Developer; Technical Lead Norm Compliance |
| ✅ ok | `precision:remotive-translator` | 14 | 200 | 20 | US Remote Patient Care Advocate (Customer Ser; Freelance Writer; Freelance Copywriter |
| ✅ ok | `precision:remotive-teacher` | 14 | 200 | 32 | US Remote Patient Care Advocate (Customer Ser; Freelance Writer; Freelance Copywriter |
| ✅ ok | `precision:remotive-writer` | 14 | 200 | 19 | US Remote Patient Care Advocate (Customer Ser; Freelance Writer; Freelance Copywriter |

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
| ❓ not_found | `themuse:writing-editing` | 0 | 404 | 87 | HTTP 404 |

## linkedin  <sub>ok 4 · empty 0 · blocked 0 · not_found 0 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `linkedin:guest-arabic-translator` | 10 | 200 | 422 | Game Localization Translators(Korean into Spa; Content Analyst – Bilingual, English + 2nd la; Mandarin Translator &amp; Personal Assistant |
| ✅ ok | `linkedin:guest-arabic-linguist` | 10 | 200 | 447 | Content Analyst – Bilingual, English + 2nd la; Subject Matter Expert Domain Expert - MENA; Subject Matter Expert Manager, Domain Expert  |
| ✅ ok | `linkedin:guest-esl` | 10 | 200 | 466 | Entry-Level ESOL Online Tutor (REFEDU7/26*); İngilizce Dil Eğitmeni; Specialista Linguistico da Remoto |
| ✅ ok | `linkedin:guest-proofreader` | 10 | 200 | 430 | Editor [AQ-29972]; Senior Copy Editor; German Proofreader (SEO) |

## freelance  <sub>ok 5 · empty 0 · blocked 2 · not_found 0 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `freelancer:api-arabic` | 20 | 200 | 109 | Review Arabic Academic Writing; Arabic Spelling and Grammar Revi; MENA Region Sales Representative Needed for L |
| ✅ ok | `freelancer:api-esl` | 20 | 200 | 121 | Meta Quest Fire Safety VR Training; On-Ground Retail & Wholesale Market Researche; ONLY LATIN AMERICA Feelancers - Fix Kommo CRM |
| ✅ ok | `freelancer:api-proofreading` | 20 | 200 | 135 | Wikipedia Biography — Existing Draft Review a; DaVinci Resolve Event Editing Mentor; Convert PDFs to Editable Word |
| ✅ ok | `workana:writing-translation` | 2 | 200 | 191 | Freelance Jobs; Writing &amp; Translation |
| ✅ ok | `pph:search-arabic` | 1 | 200 | 143 | Post Project |
| ⛔ blocked | `guru:arabic-translation` | 0 | 403 | 36 | HTTP 403 |
| ⛔ blocked | `truelancer:arabic` | 0 | 429 | 39 | HTTP 429 |

## ats-language-ai  <sub>ok 5 · empty 6 · blocked 0 · not_found 11 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `greenhouse:agency` | 827 | 200 | 117 | 3D Modeling & Python Specialist - Freelance A; Accounting Specialist - Freelance AI Trainer ; Actuarial Science Specialist - Freelance AI T |
| ✅ ok | `html:dataannotation` | 133 | 200 | 81 | Software EngineerCodingUp to $150+ / hr312 hi; GeneralistGeneralUp to $50 / hr452 hired rece; Data ScientistData &amp; MLUp to $150+ / hr92 |
| ✅ ok | `ashby:mercor` | 102 | 200 | 75 | Strategic Project Lead; Strategic Projects Lead, Deeptune; Administrative Generalist |
| ✅ ok | `greenhouse:turing` | 31 | 200 | 47 | AI Engagement Lead; Associate Research Partner, Frontier AI; Client Director, Financial Services (BFSI) |
| ✅ ok | `greenhouse:labelbox` | 14 | 200 | 33 | Cyber Security Intern (contract) ; Director of Marketing; Forward Deployed Engineer, Enterprise Account |
| ⚪ empty | `ashby:deel` | 0 | 200 | 19 | 28 bytes, application/json |
| ⚪ empty | `workable:prolific` | 0 | 200 | 45 | 46 bytes, application/json |
| ⚪ empty | `workable:superannotate` | 0 | 200 | 54 | 53 bytes, application/json |
| ⚪ empty | `workable:toloka` | 0 | 200 | 48 | 46 bytes, application/json |
| ⚪ empty | `smartrecruiters:TELUSInternational` | 0 | 200 | 189 | 52 bytes, application/json |
| ⚪ empty | `smartrecruiters:Welocalize` | 0 | 200 | 161 | 52 bytes, application/json |
| ❓ not_found | `greenhouse:joinhandshake` | 0 | 404 | 54 | HTTP 404 |
| ❓ not_found | `greenhouse:surgeai` | 0 | 404 | 37 | HTTP 404 |
| ❓ not_found | `ashby:surgeai` | 0 | 404 | 23 | HTTP 404 |
| ❓ not_found | `greenhouse:mercor` | 0 | 404 | 26 | HTTP 404 |
| ❓ not_found | `ashby:micro1` | 0 | 404 | 14 | HTTP 404 |
| ❓ not_found | `ashby:pareto` | 0 | 404 | 11 | HTTP 404 |
| ❓ not_found | `greenhouse:superannotate` | 0 | 404 | 21 | HTTP 404 |
| ❓ not_found | `greenhouse:clickworker` | 0 | 404 | 150 | HTTP 404 |
| ❓ not_found | `lever:welocalize` | 0 | 404 | 270 | HTTP 404 |
| ❓ not_found | `greenhouse:welocalize` | 0 | 404 | 43 | HTTP 404 |
| ❓ not_found | `greenhouse:centific` | 0 | 404 | 23 | HTTP 404 |

## ats-lsp  <sub>ok 4 · empty 5 · blocked 1 · not_found 15 · needs_key 0 · error 1</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `smartrecruiters:KeywordsStudios` | 28 | 200 | 219 | Rendering Engineer; シニア3D背景アーティスト; 3D 背景アーティスト |
| ✅ ok | `smartrecruiters:TransPerfect` | 18 | 200 | 171 | Account Manager - Client Services; Spanish Quality Manager & Tester; Project Coordinator |
| ✅ ok | `html:tarjama-careers` | 5 | 200 | 190 | 07
Careers; Open on LinkedIn; View all open positions |
| ✅ ok | `html:torjoman-careers` | 2 | 200 | 292 | العربية; Careers |
| ⚪ empty | `smartrecruiters:Acolad` | 0 | 200 | 164 | 52 bytes, application/json |
| ⚪ empty | `html:transperfect-careers` | 0 | 200 | 40 | 5576 bytes, text/html |
| ⚪ empty | `smartrecruiters:Lionbridge` | 0 | 200 | 166 | 52 bytes, application/json |
| ⚪ empty | `smartrecruiters:RWS` | 0 | 200 | 157 | 52 bytes, application/json |
| ⚪ empty | `html:saudisoft-careers` | 0 | 200 | 2967 | 133426 bytes, text/html |
| ⛔ blocked | `html:futuregroup-careers` | 0 | 202 | 210 | HTTP 202 + challenge page |
| ❓ not_found | `lever:unbabel` | 0 | 404 | 251 | HTTP 404 |
| ❓ not_found | `greenhouse:unbabel` | 0 | 404 | 20 | HTTP 404 |
| ❓ not_found | `lever:lilt` | 0 | 404 | 572 | HTTP 404 |
| ❓ not_found | `ashby:lilt` | 0 | 404 | 11 | HTTP 404 |
| ❓ not_found | `greenhouse:phrase` | 0 | 404 | 25 | HTTP 404 |
| ❓ not_found | `greenhouse:crowdin` | 0 | 404 | 23 | HTTP 404 |
| ❓ not_found | `lever:crowdin` | 0 | 404 | 228 | HTTP 404 |
| ❓ not_found | `greenhouse:keywordsstudios` | 0 | 404 | 21 | HTTP 404 |
| ❓ not_found | `greenhouse:acclaro` | 0 | 404 | 21 | HTTP 404 |
| ❓ not_found | `workable:argosmultilingual` | 0 | 404 | 35 | HTTP 404 |
| ❓ not_found | `workable:alconost` | 0 | 404 | 27 | HTTP 404 |
| ❓ not_found | `workable:straker` | 0 | 404 | 35 | HTTP 404 |
| ❓ not_found | `workable:getblend` | 0 | 404 | 29 | HTTP 404 |
| ❓ not_found | `greenhouse:languageline` | 0 | 404 | 21 | HTTP 404 |
| ❓ not_found | `greenhouse:propio` | 0 | 404 | 23 | HTTP 404 |
| 💥 error | `html:lionbridge-careers` | 0 |  | 119 | ClientResponseError: 400, message='Got more than 8190 bytes when reading: b"default-src \'self\' \'unsafe-inlin |

## ats-edtech  <sub>ok 0 · empty 2 · blocked 0 · not_found 17 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ⚪ empty | `html:nagwa-careers` | 0 | 200 | 2445 | 166614 bytes, text/html |
| ⚪ empty | `html:almentor-careers` | 0 | 200 | 1631 | 220901 bytes, text/html |
| ❓ not_found | `greenhouse:preply` | 0 | 404 | 20 | HTTP 404 |
| ❓ not_found | `lever:preply` | 0 | 404 | 136 | HTTP 404 |
| ❓ not_found | `greenhouse:babbel` | 0 | 404 | 21 | HTTP 404 |
| ❓ not_found | `teamtailor:babbel` | 0 | 404 | 284 | HTTP 404 |
| ❓ not_found | `greenhouse:busuu` | 0 | 404 | 24 | HTTP 404 |
| ❓ not_found | `recruitee:lingoda` | 0 | 404 | 362 | HTTP 404 |
| ❓ not_found | `teamtailor:lingoda` | 0 | 404 | 300 | HTTP 404 |
| ❓ not_found | `personio:lingoda` | 0 | 404 | 311 | HTTP 404 |
| ❓ not_found | `greenhouse:cambly` | 0 | 404 | 21 | HTTP 404 |
| ❓ not_found | `lever:cambly` | 0 | 404 | 412 | HTTP 404 |
| ❓ not_found | `recruitee:novakid` | 0 | 404 | 119 | HTTP 404 |
| ❓ not_found | `workable:novakid` | 0 | 404 | 29 | HTTP 404 |
| ❓ not_found | `greenhouse:openenglish` | 0 | 404 | 34 | HTTP 404 |
| ❓ not_found | `greenhouse:engoo` | 0 | 404 | 25 | HTTP 404 |
| ❓ not_found | `workable:abwaab` | 0 | 404 | 170 | HTTP 404 |
| ❓ not_found | `lever:noonacademy` | 0 | 404 | 370 | HTTP 404 |
| ❓ not_found | `html:edraak-careers` | 0 | 404 | 302 | HTTP 404 |

## ats-mena  <sub>ok 1 · empty 0 · blocked 0 · not_found 4 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `workable:tamatem` | 6 | 200 | 41 | Community & Support Intern - UAE Nationals; Freelance Marketing Artist: Video Editor, Mot; Freelance Marketing Artist: Video Editor, Mot |
| ❓ not_found | `lever:anghami` | 0 | 404 | 277 | HTTP 404 |
| ❓ not_found | `recruitee:tamatem` | 0 | 404 | 125 | HTTP 404 |
| ❓ not_found | `html:mawdoo3-careers` | 0 | 404 | 236 | HTTP 404 |
| ❓ not_found | `workable:sarwa` | 0 | 404 | 30 | HTTP 404 |

## remote-boards  <sub>ok 5 · empty 1 · blocked 2 · not_found 0 · needs_key 0 · error 1</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `json:remote1stjobs` | 25425 | 200 | 2197 | Tech Lead Engineering Manager, Consumer Facin; Senior Cloud Operations Engineer; Product Marketing Manager - GraphAware Soluti |
| ✅ ok | `html:remowork-arabic` | 525 | 200 | 302 | Jobs; Job Tracker; Browse Job Categories |
| ✅ ok | `rss:remotejobleads` | 16 | 200 | 481 | Unreal Engine Developer; Portuguese Language Expert (Portugal); French Language Expert (France) |
| ✅ ok | `html:jobgether` | 8 | 200 | 228 | Job search playbook; Job search playbook; Job search playbook |
| ✅ ok | `html:dailyremote` | 2 | 200 | 102 | Search jobs by job title; Job application tracker |
| ⚪ empty | `html:dynamitejobs` | 0 | 200 | 876 | 79792 bytes, text/html |
| ⛔ blocked | `rss:euremotejobs` | 0 | 202 | 349 | HTTP 202 + challenge page |
| ⛔ blocked | `html:europeremotely` | 0 | 403 | 554 | HTTP 403 |
| 💥 error | `html:remote-co` | 0 |  | 15820 | timeout >15s |

## translation-boards  <sub>ok 1 · empty 1 · blocked 2 · not_found 0 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `html:translationdirectory` | 2 | 200 | 1476 | Need More Linguistic Jobs?; Do you work for these translation agencies?  |
| ⚪ empty | `html:gotranscript` | 0 | 200 | 53 | 393941 bytes, text/html |
| ⛔ blocked | `html:proz-translation-jobs` | 0 | 403 | 23 | HTTP 403 + challenge page |
| ⛔ blocked | `html:translatorscafe` | 0 | 403 | 136 | HTTP 403 |

## esl-boards  <sub>ok 2 · empty 0 · blocked 0 · not_found 2 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `html:eslbase` | 41 | 200 | 650 | Get job alerts; Get job alerts; Part-time EFL Teacher needed at our school in |
| ✅ ok | `html:eslcafe-international` | 8 | 200 | 385 | Job Center; International Job Board; Korean Job Board |
| ❓ not_found | `html:tefl-online` | 0 | 404 | 57 | HTTP 404 |
| ❓ not_found | `html:teachaway-online` | 0 | 404 | 2198 | HTTP 404 |

## un-ngo  <sub>ok 3 · empty 0 · blocked 1 · not_found 0 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `html:untalent-arabic` | 179 | 200 | 1265 | Openings; Search; UNESCO - United Nations Educational, Scientif |
| ✅ ok | `html:impactpool-arabic` | 14 | 200 | 608 | Head of Arabic Language Department


Interpol; Ortho-prosthetist 2 (800243)


ICRC - Interna; Labour Migration Consultant


IOM - Internati |
| ✅ ok | `html:idealist-arabic` | 4 | 200 | 89 | Find a Job; Jobs; Find a Job |
| ⛔ blocked | `html:unjobs-translation` | 0 | 403 | 85 | HTTP 403 + challenge page |

## mena-boards  <sub>ok 3 · empty 0 · blocked 3 · not_found 1 · needs_key 0 · error 1</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `html:mostaql-writing-translation` | 9 | 200 | 394 | مشاريع أعمال; مشاريع برمجة; مشاريع ذكاء اصطناعي |
| ✅ ok | `html:tanqeeb-translator` | 7 | 200 | 152 | إدارة وظائفي; وظائف برواتب; صاحب عمل؟
                                    |
| ✅ ok | `html:akhtaboot-translator` | 3 | 200 | 1195 | Jobs in Jordan (59); Jobs in Saudi Arabia (7); Jobs in UAE (1) |
| ⛔ blocked | `html:bayt-translator` | 0 | 403 | 25 | HTTP 403 + challenge page |
| ⛔ blocked | `html:wuzzuf-translator` | 0 | 403 | 27 | HTTP 403 + challenge page |
| ⛔ blocked | `html:gulftalent-translator` | 0 | 403 | 64 | HTTP 403 + challenge page |
| ❓ not_found | `html:ureed-translation` | 0 | 404 | 2385 | HTTP 404 |
| 💥 error | `html:naukrigulf-translator` | 0 |  | 15705 | timeout >15s |

## academic-editing-watchers  <sub>ok 4 · empty 0 · blocked 1 · not_found 2 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `watch:cactus` | 18 | 200 | 1282 | Employer Brand Promise; Life at CACTUS; Open Positions |
| ✅ ok | `watch:enago` | 9 | 200 | 59 | Academic Editor; Reviewer and Journal Expert; Senior Scientific Editor |
| ✅ ok | `watch:scribbr` | 7 | 200 | 33 | Jobs; Jobs; Jobs |
| ✅ ok | `watch:papertrue` | 3 | 201 | 464 | Jobs; Jobs; Jobs |
| ⛔ blocked | `watch:prs` | 0 | 429 | 246 | HTTP 429 |
| ❓ not_found | `watch:scribendi` | 0 | 404 | 167 | HTTP 404 |
| ❓ not_found | `watch:wordvice` | 0 | 404 | 1303 | HTTP 404 |

## major-platforms-blocked  <sub>ok 1 · empty 1 · blocked 5 · not_found 0 · needs_key 0 · error 0</sub>

| status | id | items | http | ms | sample / detail |
|---|---|---:|---:|---:|---|
| ✅ ok | `wellfound:html` | 65 | 200 | 298 | Find Jobs; SDET, Agentic AI (Desktop Apps); Director of Research, Text-to-Speech |
| ⚪ empty | `google:jobs` | 0 | 200 | 101 | 95418 bytes, text/html |
| ⛔ blocked | `indeed:html` | 0 | 403 | 23 | HTTP 403 + challenge page |
| ⛔ blocked | `indeed:rss` | 0 | 403 | 17 | HTTP 403 + challenge page |
| ⛔ blocked | `glassdoor:html` | 0 | 403 | 31 | HTTP 403 + challenge page |
| ⛔ blocked | `ziprecruiter:html` | 0 | 403 | 16 | HTTP 403 + challenge page |
| ⛔ blocked | `upwork:search` | 0 | 403 | 47 | HTTP 403 |

## Ready-to-paste config (only boards that answered with jobs)

```python
# GREENHOUSE_COMPANIES additions — 3 boards
    ("Invisible Technologies", "agency"),   # 827 jobs
    ("Labelbox / Alignerr", "labelbox"),   # 14 jobs
    ("Turing", "turing"),   # 31 jobs
```

```python
# ASHBY_COMPANIES additions — 1 boards
    ("Mercor", "mercor"),   # 102 jobs
```

```python
# WORKABLE_COMPANIES additions — 1 boards
    ("Tamatem Games", "tamatem"),   # 6 jobs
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
