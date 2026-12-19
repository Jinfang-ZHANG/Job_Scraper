# Automated Job Tracking & Data Collection

**Python · GitHub Actions · JSON · Data Cleaning**

[Explore the portfolio snapshot](https://jinfang-zhang.github.io/Job_Scraper/portfolio.html) · [Live job tracker](https://jinfang-zhang.github.io/Job_Scraper/triage.html)

## Introduction

I adapted an open-source job scraping project to make my own job search more structured. Instead of checking multiple platforms manually, I wanted to collect relevant listings in one place and review them using consistent filters.

## What I worked on

- Customized search keywords, locations and exclusion rules for data analytics, business analytics, customer insights and research roles in Sweden and Denmark.
- Configured GitHub Actions for scheduled data collection from LinkedIn and Indeed.
- Worked with the pipeline's job cleaning, deduplication and rule-based classification, including changes to sector categories in the tracker.
- Organized the results into structured JSON and used a browser dashboard to filter and review listings.

## Historical snapshot

The archived dataset from 2 November 2026 contains 36 listings across 32 employers: 24 from Sweden and 12 from Denmark. The portfolio snapshot lets you explore this data without depending on a new scraping run. It is not a list of current vacancies.

## Project files

- [scrape_jobs.py](scrape_jobs.py) — collection and data processing
- [config.json](config.json) — customized search rules
- [.github/workflows](.github/workflows) — automation
- [output/all_jobs.json](output/all_jobs.json) — archived source data

## Credits

Adapted from [Scott Coffin's Job Scraper + Triage Dashboard](https://github.com/ScottCoffin/Job_Scraper), originally based on [Ernesto Diaz's scraper](https://github.com/ernestod1998). The original setup guide is available in the upstream repository. Licensed under [GNU AGPL-3.0](LICENSE).
