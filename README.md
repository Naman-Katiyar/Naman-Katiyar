# Hi, I'm Naman Katiyar

B.Tech CSE student (2024–2028) at Axis Institute of Technology and Management, Kanpur. I build full-stack web applications with the MERN stack, solve DSA problems in Java, and contribute to open source.

Google Student Ambassador · Hackathon Coordinator, SanganakShila Society (CSE/IT)

## Open Source

**57 merged pull requests** across Apache Superset (46), checkstyle (10) and FOSSASIA (1), as of 2 January 2027. [All merged PRs](https://github.com/search?q=author%3ANaman-Katiyar+is%3Apr+is%3Amerged&type=pullrequests)

### Apache — [apache/superset](https://github.com/apache/superset) (46 merged)

- [#47070](https://github.com/apache/superset/pull/47070) — fix(excel): quote formulas in categorical columns on Excel export (merged 2026-12-08)
- [#47132](https://github.com/apache/superset/pull/47132) — fix(dataset): preserve column settings when duplicating a dataset (merged 2026-12-09)
- [#47193](https://github.com/apache/superset/pull/47193) — fix(postprocessing): trim incomplete rolling windows by observation count (merged 2026-12-11)
- [#47268](https://github.com/apache/superset/pull/47268) — fix(excel): preserve Decimal precision in Excel exports (merged 2026-12-11)
- [#47289](https://github.com/apache/superset/pull/47289) — fix(prune): skip prune runs with an invalid retention period (merged 2026-12-11)
- [#47347](https://github.com/apache/superset/pull/47347) — fix(sql): floor negative epoch_ms/epoch_us values instead of truncating toward zero (merged 2026-12-12)
- [#47389](https://github.com/apache/superset/pull/47389) — fix(dashboard): give exported orphan-chart rows a collision-free id (merged 2026-12-11)
- [#47424](https://github.com/apache/superset/pull/47424) — fix(time-comparison): key week joins by bucket date so year boundaries align (merged 2026-12-14)
- [#47447](https://github.com/apache/superset/pull/47447) — fix(core): apply month/year time shifts as calendar arithmetic per row (merged 2026-12-14)
- [#47496](https://github.com/apache/superset/pull/47496) — fix(utils): fail loudly when date arithmetic overflows the supported range (merged 2026-12-19)
- [#47525](https://github.com/apache/superset/pull/47525) — fix(geography): keep rows with missing locations in spatial post-processing (merged 2026-12-15)
- [#47571](https://github.com/apache/superset/pull/47571) — fix(post-processing): forecast prophet series with NULL gaps instead of dropping them (merged 2026-12-15)
- [#47603](https://github.com/apache/superset/pull/47603) — docs(charts): describe per-row calendar time_shift behaviour in schema (merged 2026-12-17)
- [#47606](https://github.com/apache/superset/pull/47606) — fix(sql): fall back when a line comment contains a block-comment opener (merged 2026-12-15)
- [#47639](https://github.com/apache/superset/pull/47639) — fix(sql): respect quoted dots in partition macro table names (merged 2026-12-20)
- [#47711](https://github.com/apache/superset/pull/47711) — fix(post-processing): stop linear resample extrapolating past series ends (merged 2026-12-19)
- [#47729](https://github.com/apache/superset/pull/47729) — fix(sql): keep Oracle complex FETCH caps from breaking on duplicate output names (merged 2026-12-22)
- [#47731](https://github.com/apache/superset/pull/47731) — fix(dashboard): merge extra_form_data append keys instead of dropping them (merged 2026-12-21)
- [#47815](https://github.com/apache/superset/pull/47815) — fix(jinja): return no-value operators from get_filters (merged 2026-12-21)
- [#47892](https://github.com/apache/superset/pull/47892) — fix(post-processing): keep pivot aggregates that share a source column (merged 2026-12-20)
- [#47894](https://github.com/apache/superset/pull/47894) — fix(dataset): stop json_to_dict corrupting string values (merged 2026-12-20)
- [#47929](https://github.com/apache/superset/pull/47929) — fix(export): include ids in database and dataset export filenames (merged 2026-12-21)
- [#47936](https://github.com/apache/superset/pull/47936) — fix(sqllab): cap, never enlarge, a non-fixed SQL limit (merged 2026-12-23)
- [#48294](https://github.com/apache/superset/pull/48294) — fix(dashboard): keep cloned charts queryable when copying with charts (merged 2026-12-23)
- [#48371](https://github.com/apache/superset/pull/48371) — fix(post-processing): rank rows in the NULL group instead of leaving them unranked (merged 2026-12-22)
- [#48380](https://github.com/apache/superset/pull/48380) — fix(dashboard): keep default filters when copying with duplicated charts (merged 2026-12-25)
- [#48457](https://github.com/apache/superset/pull/48457) — fix(currency): ignore blank or malformed codes in AUTO currency detection (merged 2026-12-27)
- [#48586](https://github.com/apache/superset/pull/48586) — fix(pandas-postprocessing): keep all-NULL sum/prod groups null in aggregate (merged 2026-12-28)
- [#48623](https://github.com/apache/superset/pull/48623) — fix(post-processing): reject pairwise rolling corr/cov instead of corrupting rows (merged 2026-12-28)
- [#48695](https://github.com/apache/superset/pull/48695) — fix(dashboard): keep extra filters with 0 or false values (merged 2026-12-27)
- [#48710](https://github.com/apache/superset/pull/48710) — fix(time-range): parse quarter phrases in parse_human_datetime (merged 2026-12-29)
- [#48715](https://github.com/apache/superset/pull/48715) — fix(pivot-table): apply Series limit in server-side query rebuilds (merged 2026-12-28)
- [#47886](https://github.com/apache/superset/pull/47886) — fix(sql): convert bare-year columns before time grains on Postgres and DuckDB (merged 2026-12-30)
- [#47939](https://github.com/apache/superset/pull/47939) — fix(time-comparison): keep main-page groups in offset queries (merged 2026-12-30)
- [#48192](https://github.com/apache/superset/pull/48192) — fix(versioning): refuse version restores that reclaim a taken identity (merged 2026-12-30)
- [#48353](https://github.com/apache/superset/pull/48353) — fix(export): keep saved queries whose export filenames collide (merged 2026-12-31)
- [#48555](https://github.com/apache/superset/pull/48555) — fix(pandas-postprocessing): keep std/var on numpy population statistics (merged 2026-12-30)
- [#48570](https://github.com/apache/superset/pull/48570) — fix(mssql): keep sub-second precision for epoch_ms/epoch_us columns (merged 2027-01-01)
- [#48752](https://github.com/apache/superset/pull/48752) — fix(db_engine_specs): stop classifying INTERVAL columns as Integer (merged 2026-12-30)
- [#48755](https://github.com/apache/superset/pull/48755) — fix(db_engine_specs): floor BigQuery/Datastore sub-hour time grains for pre-1970 timestamps (merged 2026-12-30)
- [#48761](https://github.com/apache/superset/pull/48761) — fix(db_engine_specs): stop classifying SQL Server timestamp/rowversion columns as temporal (merged 2026-12-31)
- [#48801](https://github.com/apache/superset/pull/48801) — fix(dataframe)!: quote big integers nested in array and JSON cells (merged 2026-12-31)
- [#48840](https://github.com/apache/superset/pull/48840) — fix(dashboard): keep exact Decimal values in dashboard Excel exports (merged 2027-01-01)
- [#48990](https://github.com/apache/superset/pull/48990) — fix(pivot-table): count non-null observations for sample variance/stddev cells (merged 2026-12-30)
- [#49106](https://github.com/apache/superset/pull/49106) — fix(alerts): handle array and JSON values in alert validators (merged 2027-01-01)
- [#49126](https://github.com/apache/superset/pull/49126) — fix(histogram): skip infinite values instead of failing the chart (merged 2027-01-02)

### checkstyle — [checkstyle/checkstyle](https://github.com/checkstyle/checkstyle) (10 merged)

- [#23332](https://github.com/checkstyle/checkstyle/pull/23332) — Issue #22768: Add flexible constructor body coverage for OneStatementPerLineCheck (merged 2026-12-09)
- [#23367](https://github.com/checkstyle/checkstyle/pull/23367) — Issue #22929: Run InputUnusedImportsWithLinkAndMethodTagSuperClass in UnusedImportsCheckTest (merged 2026-12-19)
- [#23404](https://github.com/checkstyle/checkstyle/pull/23404) — Issue #21417: Replace multiline concatenations in XpathRegressionSuppressWarningsTest (merged 2026-12-13)
- [#23407](https://github.com/checkstyle/checkstyle/pull/23407) — Issue #21417: Replace multiline concatenations in XpathRegressionMatchXpathTest (merged 2026-12-13)
- [#23428](https://github.com/checkstyle/checkstyle/pull/23428) — Issue #21417: Replace multiline concatenations in XpathRegressionReturnCountTest (merged 2026-12-17)
- [#23443](https://github.com/checkstyle/checkstyle/pull/23443) — Issue #21417: Replace multiline concatenations in XpathRegressionUnnecessaryParenthesesTest (merged 2026-12-17)
- [#23489](https://github.com/checkstyle/checkstyle/pull/23489) — Issue #21417: Replace multiline concatenations in XpathRegressionMultipleVariableDeclarationsTest (merged 2026-12-18)
- [#23522](https://github.com/checkstyle/checkstyle/pull/23522) — Issue #21417: Replace multiline concatenations in XpathRegressionMutableExceptionTest (merged 2026-12-19)
- [#23525](https://github.com/checkstyle/checkstyle/pull/23525) — Issue #21417: Replace multiline concatenations in XpathRegressionUpperEllTest (merged 2026-12-19)
- [#23530](https://github.com/checkstyle/checkstyle/pull/23530) — Issue #21417: Replace multiline concatenations in XpathRegressionAvoidNestedBlocksTest (merged 2026-12-21)

### FOSSASIA — [fossasia/scrum_helper](https://github.com/fossasia/scrum_helper) (1 merged)

- [#1009](https://github.com/fossasia/scrum_helper/pull/1009) — refactor: centralize formatLocalDate in scrumHelper.js (merged 2026-12-13)

## Projects

- **[Wanderlust](https://github.com/Naman-Katiyar/wanderlust-mern)** — full-stack travel listing and review platform with image uploads and location-based search. [Live demo](https://wanderlust-mern-0tbp.onrender.com/listings)
- **[MuleEngine Pro](https://github.com/Raman-Katiyar/MuleEngine-Pro)** — financial intelligence platform for detecting money-muling networks in transaction data, built with my hackathon team. [Live demo](https://muleengine-pro-rpv1.onrender.com)

## Skills

- **Languages:** Java (DSA, OOP), JavaScript
- **Frontend:** HTML, CSS, Bootstrap, Tailwind CSS, React.js
- **Backend:** Node.js, Express.js, RESTful APIs
- **Databases:** SQL, MongoDB
- **Tools:** Git, GitHub

## Connect

- [LinkedIn](https://www.linkedin.com/in/namankatiyar/)
- [LeetCode](https://leetcode.com/u/naman__katiyar/) — 300+ problems solved
