# TableExport Pro — Export Any Web Table or ARIA Grid to Native Excel (`.xlsx`)

[![Chrome Web Store](https://img.shields.io/badge/Chrome_Web_Store-v1.0.1_Live-2563eb?style=for-the-badge&logo=googlechrome&logoColor=white)](https://chromewebstore.google.com/detail/gcckpmbahfjkgcojlgigocoobddndjfn)

**Install Free on Chrome Web Store:** https://chromewebstore.google.com/detail/gcckpmbahfjkgcojlgigocoobddndjfn

Turn any HTML `<table>`, Wikipedia table, financial dashboard, or modern React/Notion/Stripe/Airtable ARIA `[role="grid"]` into a **genuine native OpenXML Excel (`.xlsx`) workbook**, CSV, TSV, Markdown, or JSON — **100% locally inside Chrome with zero cloud uploads**.

## Key Engineering Highlights
- **Pure-JS OpenXML `.xlsx` + Valid CRC32 ZIP Generator (26 KB MV3)**: Opens cleanly in Microsoft Excel, Google Sheets, and Apple Numbers with **zero security warnings**.
- **Working `=SUM()` Formulas Immediately**: Smart multi-currency (`$`, `€`, `£`, `¥`), accounting negative (`($500.00)`), and percentage typing (`numFmts` 164–167) so Excel stores real numbers instead of broken text strings.
- **Visibility-Aware Live DOM Extraction**: Automatically skips hidden Wikipedia sort keys, reads live `<input>`/`<select>` values, and expands `rowspan`/`colspan` + `aria-colspan`.
- **Multi-Sheet & Multi-Page Pagination Merge**: Export every table on a page into separate Excel tabs, or click `+ Append Page` across paginated search results with automatic header deduplication.
- **Excel & CSV Safety Guards**: 32,767-char cell guard, reserved `"History"` sheet guard, and CSV formula-injection neutralization that preserves negative currency (`-$89.10`).

## Honest Pricing
- **Free Forever**: Unlimited Copy TSV/Markdown + 3 `.xlsx`/`.csv`/`.json` downloads per day (up to 100 rows) — zero account, zero tracking.
- **Optional One-Time Pro ($7.90 Lifetime vs $12/yr subscriptions)**: Unlimited rows, Multi-Sheet All-Tables workbooks, and unlimited multi-page pagination merge → [Get Lifetime Pro Key](https://www.creem.io/product/prod_4GieltaRjy4YUJsNQTSR0X).

## Sister 100% Browser-Local Privacy Tools
- **[ChatExport Pro (Chrome Web Store)](https://chromewebstore.google.com/detail/lhebbipahgipanflkopahkkfochmienp)** — Export ChatGPT, Claude, Gemini & Perplexity to Obsidian Markdown & Clean PDF.
- **[StatementCSV](https://statementcsv.edgesites.workers.dev/)** — Offline Bank Statement PDF → Excel `.xlsx`, QuickBooks & Xero CSV.
