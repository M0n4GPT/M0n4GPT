# Yanwen (Mona) Mei

<img align="right" alt="Coding cat" height="125" src="https://github.com/M0n4GPT/M0n4GPT/blob/main/img/cami-pusheencode.gif" />

I’m a software engineer working on data infrastructure, data quality, and pipeline reliability.

I’m especially interested in how to keep individual records correct when events arrive late or schemas change.

M.S. in Computer Engineering, New York University.

### 🔍 Selected projects

- **[Conversion Delay Audit](https://github.com/M0n4GPT/conversion-delay-audit)** — In a DuckDB experiment with synthetic data, swapping two timestamps flips two day-7 labels without changing any of the four window totals. [Reproduce the error](https://github.com/M0n4GPT/conversion-delay-audit#can-the-totals-pass-with-two-wrong-labels)
- **[Mem](https://github.com/M0n4GPT/mem)** — A local-first CLI for carrying project decisions and next steps across AI coding sessions. It stores Markdown notes in Git, previews the next session’s context, and flags privacy risks in local settings. [Try the local demo](https://github.com/M0n4GPT/mem#quick-start)

### 🔀 Upstream contributions

- **[Apache Paimon #12449](https://github.com/apache/paimon/pull/12449)** (merged) — A typo like `id NOT IN (,)` in a PyPaimon delete could remove every row with a non-null `id`. I fixed the `WHERE` parser to reject missing or misplaced commas in `IN` and `NOT IN` lists. Regression tests verify that rejected updates and deletes leave the rows and snapshot ID unchanged.
- **[Apache Fluss #5774](https://github.com/apache/fluss/pull/5774)** (merged) — A Flink SQL `UPDATE` could report success while leaving values in a sequence group unchanged. I updated Fluss to reject these assignments during query planning and added regression tests and documentation.
- **[Apache Paimon #12399](https://github.com/apache/paimon/pull/12399)** (merged) — I added a SQL example showing how to exclude `update_time` from changelog deduplication so a timestamp-only change updates the stored row without emitting an update pair.

### 🛠 Technical interests

Streaming systems · Lakehouse architecture · Data correctness · Distributed storage

### 💻 Languages and tools

![Java](https://img.shields.io/badge/Java-A64B21?style=flat&logo=openjdk&logoColor=white)
![Python](https://img.shields.io/badge/Python-32649A?style=flat&logo=python&logoColor=white)
![Go](https://img.shields.io/badge/Go-007D9C?style=flat&logo=go&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-13528B?style=flat&logo=cplusplus&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-3E6376?style=flat&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0id2hpdGUiIGZpbGwtcnVsZT0iZXZlbm9kZCIgZD0iTTIgNWExMCA0IDAgMSAwIDIwIDBBMTAgNCAwIDEgMCAyIDVNMiA4UTEyIDE1IDIyIDhWMTNRMTIgMjAgMiAxM1pNMiAxNlExMiAyMyAyMiAxNlYyMFExMiAyNyAyIDIwWiIvPjwvc3ZnPg%3D%3D&logoColor=white)
![Apache Flink](https://img.shields.io/badge/Apache%20Flink-C52B56?style=flat&logo=apacheflink&logoColor=white)
![Apache Kafka](https://img.shields.io/badge/Apache%20Kafka-231F20?style=flat&logo=apachekafka&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-22262B?style=flat&logo=duckdb&logoColor=FFEF00)
![pytest](https://img.shields.io/badge/pytest-345B75?style=flat&logo=pytest&logoColor=white)

![Linux](https://img.shields.io/badge/Linux-333A42?style=flat&logo=linux&logoColor=FFD439)
![Git](https://img.shields.io/badge/Git-BA3E25?style=flat&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-24292F?style=flat&logo=github&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-125FAE?style=flat&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-315FC1?style=flat&logo=kubernetes&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-295BC1?style=flat&logo=githubactions&logoColor=white)

<details>
<summary>More tools and platforms</summary>

![HTML5](https://img.shields.io/badge/HTML5-BE421C?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-245CAB?style=flat&logo=css&logoColor=white)
![Markdown](https://img.shields.io/badge/Markdown-273344?style=flat&logo=markdown&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL%20Server-A42931?style=flat&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0id2hpdGUiIGZpbGwtcnVsZT0iZXZlbm9kZCIgZD0iTTIgNWExMCA0IDAgMSAwIDIwIDBBMTAgNCAwIDEgMCAyIDVNMiA4UTEyIDE1IDIyIDhWMTNRMTIgMjAgMiAxM1pNMiAxNlExMiAyMyAyMiAxNlYyMFExMiAyNyAyIDIwWiIvPjwvc3ZnPg%3D%3D&logoColor=white)

![VS Code](https://img.shields.io/badge/VS%20Code-1468A2?style=flat&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0id2hpdGUiIGZpbGwtcnVsZT0iZXZlbm9kZCIgZD0iTTEgN0wzIDVMOSAxMEwxOCAxTDIzIDNWMjFMMTggMjNMOSAxNEwzIDE5TDEgMTdMNiAxMlpNMTIgMTJMMTggMTZWOFoiLz48L3N2Zz4%3D&logoColor=white)
![Eclipse](https://img.shields.io/badge/Eclipse-46396D?style=flat&logo=eclipseide&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-1567AA?style=flat&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0id2hpdGUiIGZpbGwtcnVsZT0iZXZlbm9kZCIgZD0iTTEgMkgxMVYxMkgxWk0xMyAySDIzVjEySDEzWk0xIDE0SDExVjI0SDFaTTEzIDE0SDIzVjI0SDEzWiIvPjwvc3ZnPg%3D%3D&logoColor=white)
![iOS](https://img.shields.io/badge/iOS-303035?style=flat&logo=apple&logoColor=white)

</details>

### 📊 GitHub activity

![GitHub contributions over the past year](https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=M0n4GPT&theme=github)

### 🎧 Listening

[![Current or most recent track via Last.fm · Open Spotify profile](https://novatorem-xi-topaz.vercel.app/api/listening)](https://open.spotify.com/user/315phjfmarifz4ersnlhixh4tq2m)
