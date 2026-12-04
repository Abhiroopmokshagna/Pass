@codebase I need to build a Python utility script to correlate previously ingested on-prem Confluence pages with their migrated counterparts in Cloud Confluence so we can perform bulk ingestion.

### Context & Goal
- Our database has a `page_registry` table containing the `page_id` (and metadata/links) of pages ingested from the older on-prem Confluence.
- During migration to Cloud Confluence, page IDs changed, but **page titles remained the same**.
- We want to skip any pages that were not previously ingested, and generate an Excel report mapping old pages to new Cloud Confluence pages for manual validation and bulk ingestion.

### Requirements
1. **Inspect Existing Codebase:** Reuse our existing database connection setup and any existing Confluence API client/auth configuration found in this repo.
2. **Fetch Legacy Records:** Query the `page_registry` table to retrieve all previously ingested `page_id`s, `page_title`s (or fetch titles if only IDs are stored), and legacy page URLs.
3. **Search Cloud Confluence:** Using the Cloud Confluence REST API (CQL search by exact title, optionally scoped by space key if available), look up each legacy page title to find the matching page in Cloud Confluence.
   - Handle pagination, rate limiting (HTTP 429 with backoff), and API errors gracefully.
   - Flag edge cases clearly: `Exact Match`, `Multiple Matches` (if duplicate titles exist), or `Not Found`.
4. **Export to Excel:** Generate an `.xlsx` file (using `openpyxl` or `pandas`) with the following columns:
   - `Page Title`
   - `Previous Page ID`
   - `Previous Page Link`
   - `New Cloud Page ID`
   - `New Cloud Page Link`
   - `Match Status`
5. **CLI / Config:** Make the script runnable via CLI with options to filter by space key or run a dry-run on a small sample (e.g., `--limit 20`) before running across all ~2,400–4,000 pages.

First, inspect the codebase to confirm the exact schema of `page_registry` and how Confluence API credentials are configured, then propose a brief plan before generating the script.
