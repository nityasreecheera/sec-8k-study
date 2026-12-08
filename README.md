# SEC 8-K study

What US public company 8-K filings really say, and how stocks move around them.
About 3,900 companies, January 2024 to February 2026. Claude Sonnet (Anthropic Batches API)
labels each section by kind of news and checks whether it repeats another section of the same 8-K.

## Item 8.01: Other Events (`8.01/`)

| Notebook | What it does |
|---|---|
| `01_get_filings_and_stock_prices` | Collects the 8-K filings from SEC EDGAR and daily prices from Yahoo Finance |
| `02_label_filings_with_claude` | Labels each Item 8.01 by kind of news, subtype and tone |
| `03_explore_labeled_filings` | Kinds of news over time and by industry |
| `04_overlap_with_other_items` | Whether Item 8.01 repeats another Item in the same 8-K |
| `05_stock_moves` | Stock move against SPY from 10 days before to 10 days after the filing |

Reports in `8.01/reports/`: Other Events, industries and category trends (new news only), stock moves.

Results: 77% of Item 8.01 sections report news found nowhere else in the filing.

## Item 7.01: Regulation FD Disclosure (`7.01/`)

| Notebook | What it does |
|---|---|
| `01_label_701_and_compare_with_801` | Downloads and labels Item 7.01 the same way as 8.01, and compares the kinds of news |
| `02_overlap_with_other_items` | Whether Item 7.01 repeats another Item in the same 8-K |

Report in `7.01/reports/`: industries and category trends (new news only).

Results: 44% of Item 7.01 sections repeat another Item (against 23% for 8.01); the new news is mostly investor presentations.

## Data

Not in the repo (about 2 GB). The notebooks read and write it in the project folder one level up,
and rebuild it from SEC EDGAR and Yahoo Finance. The Claude notebooks ask for an Anthropic API key
when run; no key is stored here.
