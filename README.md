# Arvo OS

**[Open Arvo OS](https://magicys.cv)** · [Contact Rachel](mailto:rachel@magicys.cv)

Arvo OS helps Chinese-speaking workers on Australian working holidays (417/462) search for jobs and check the original requirements before applying.

Job ads are scattered across employer pages, recruitment agencies and job boards. Many are in English only. A promising listing may have expired, carry signs of a scam or restrict applications to Australian citizens or permanent residents. Arvo OS puts the original wording alongside Chinese search results so you can check those details yourself.

**Try it on mobile.** Go to 招聘索引 → 岗位 and search for `珀斯 工地` (Perth construction). Expand a listing and look for 要求原文 to read the employer’s wording where available. Follow the application link to check the worksite, restrictions and closing date. Search for `零工` to find short gigs.

## Live snapshot · 2026-12-31

| In Arvo OS | Published data |
| --- | ---: |
| Vacancy records | 898 |
| Records marked open | 851 |
| Employers | 486 |
| Recruitment channels | 244 |
| Sources | 1,006 |

The **948-term bilingual CN↔EN search** groups related terms into 120 families. For example, `珀斯` and `伯斯` both match `Perth`. The interface is in Simplified Chinese and retains original English job titles and fields.

An open label describes the record at the time of the snapshot. Some entries invite expressions of interest. Check the original listing before applying.

You can also explore 37 construction projects, compare everyday costs and estimate take-home pay and savings across jobs.

## How listings reach your phone

Arvo OS is an offline-capable progressive web app (PWA) on Cloudflare Pages. A deterministic build reads a consistent SQLite snapshot and publishes static data in separate files called shards.

```mermaid
flowchart TD
    A["Job ads and recruitment sources"] --> B["SQLite · single source of truth"]
    B --> C["Export · remove inactive records, personal identifiers and sensitive URL parameters"]
    C --> D["Structural checks and source circuit breaker"]
    L["Last-known-good snapshots by source"] -->|Recover a degraded source when safe| D
    D --> E["Expiry guard and publication count checks"]
    E --> F["Content-hashed static JSON shards and manifest"]
    F --> G["Cloudflare Pages · single-file PWA shell"]
    G --> H["Service worker · offline shell"]
    G --> I["IndexedDB · cached data and background refresh"]
```

- **Source checks.** If a source loses a large share of its records, the build can recover a recent valid snapshot. Without a safe fallback, it stops. Recovered records still face expiry checks.
- **Evidence checks.** The private pipeline removes unsupported pay figures and clears pay, visa and certification quotes that cannot be matched word for word to the source. A separate 462 postcode check uses Home Affairs rules for syntax and ranges only. It cannot establish visa eligibility or confirm an address.
- **Offline use.** After a successful online visit, the service worker can reopen the shell and IndexedDB can supply the last saved data. The app checks for updates in the background when connected. Opening external job ads requires a connection.

## What’s in this repository

This is the public product page and archive for Arvo OS. The live app is closed-source. The data collection and operations pipeline, including the build tooling, remains private. The repository name and older filenames reflect earlier releases.

| Earlier offline release | Contents |
| --- | --- |
| [Arvo_OS_2.2.4.html](./Arvo_OS_2.2.4.html) | Archived HTML release 2.2.4 |
| [Arvo_OS_2.1.html](./Arvo_OS_2.1.html) | Archived HTML release 2.1 with the 18 December 2026 snapshot |
| [Australia-OS.html](./Australia-OS.html) | Earlier offline HTML release under its original filename |

For current listings, use the [live app](https://magicys.cv). If you use the 2.1 archive, export your saved notes and follow-ups before changing browsers or moving the file. Keep personal backups private.

## How Arvo OS is built today

Grok Bot agents coordinate the human-directed multi-agent workflow that builds and maintains Arvo OS. They delegate tasks, coordinate data cleaning and merges, and organize adversarial audits and review. Bulk structured extraction and auditing currently run through Gemini via Antigravity CLI. Neither the live site nor the data pipeline calls the Grok API today.

## Planned Grok API integration

The first step is a trial alongside the existing extraction process. The goal is daily coverage across Australia.

1. Process new and changed job ads daily. Extract pay, location, requirements and closing dates with matching source text.
2. Normalize Chinese and English titles and locations for search while retaining the original wording.
3. Run an independent review for scam indicators, explicit citizenship or permanent residency requirements, security clearance and working holiday exclusions. Flag ambiguous cases for human review.
4. Combine link checks with quoted closing dates to triage dead and expired listings. Retry blocked pages separately. Keep short gigs searchable as a group.

Before switching any source, compare missed restrictions, unsupported quotes and cost per reviewed post against the existing process. Publication checks stay deterministic.

## 中文简介

Arvo OS 面向在澳洲打工度假的中文求职者（417/462）。在「招聘索引 → 岗位」里搜「珀斯 工地」，展开岗位卡片，有「要求原文」时可以直接查看英文条件。想找短工就搜「零工」。离线时可以浏览已缓存的数据，投递前请联网打开招聘原文，核对岗位状态、工作地点和申请条件。

本仓库提供产品说明及历史离线版本。最新数据请查看[线上版](https://magicys.cv)。线上应用闭源，数据采集和发布流程由内部维护。

## License

Proprietary. All rights reserved. Third-party components and data retain their respective licenses and notices.
