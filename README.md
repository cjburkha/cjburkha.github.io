# GTM Strategy & Operations portfolio

A static, multi-page portfolio of the go-to-market stack Chris Burkhardt built for Wisconsin Window Company / Windows by Burkhardt. Intended to be published at [cjburkha.github.io](https://cjburkha.github.io).

## Pages

- `index.html` — hub, headline metrics, and links to every workstream
- `case-study.html` — the published case study
- `website.html` — the Windows by Burkhardt consultation site
- `email-campaigns.html` — the lifecycle email and SMS engine
- `sales-analytics.html` — funnel and sold-dollar analytics, with a few aggregate charts
- `pdfs/case-study.pdf` — printable narrative (“Finding the 40%”)
- `pdfs/apex-reporting-anonymized.pdf` — anonymized extract of the July 2026 sales reports
- `css/styles.css` — shared visual system
- `img/` — aggregate charts used on the analytics page (no row-level data)
- `og.png` — Open Graph image

## What’s not in this repo

Customer lists, job-level records, the interactive ZIP map, credentials, and other private report output stay out of this site. The reporting PDF contains only aggregates (counts, rates, medians, city and state rollups).

Companion source repositories:

- [windows-by-burkhardt](https://github.com/cjburkha/windows-by-burkhardt)
- [apex-email-campaigns](https://github.com/cjburkha/apex-email-campaigns)
- [apex-sales-intel](https://github.com/cjburkha/apex-sales-intel)

## Preview locally

```bash
python3 -m http.server 8765
```

Then open `http://localhost:8765`.
