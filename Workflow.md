CeylonLens -- Data Collection and Processing Workflow
1. Purpose
This document defines the planned workflow for collecting Sri Lankan
tourism statistics from the Sri Lanka Tourism Development Authority
(SLTDA), preserving the original files, transforming the data,
validating it and preparing it for database storage.

It is a design and implementation guide. A step is not considered
implemented until its code and tests exist and have been run
successfully.
2. Primary source
SLTDA -- Tourist Arrivals from All Countries

Official page:
https://www.sltda.gov.lk/en/tourist-arrivals-from-all-countries

The intended source is the Excel workbooks linked from the official
SLTDA statistics page. The collector should discover the currently
published workbook links rather than relying permanently on guessed or
hardcoded file URLs.

Before implementation, inspect the live page and confirm:
- Whether workbook links are present in the returned HTML.
- Whether links are absolute or relative.
- Whether the page requires redirects or client-side rendering.
- Which official host serves the workbook files.
- How reporting years and partial periods are represented in link
  labels or filenames.
Do not assume a public API exists unless one is verified.
3. High-level pipeline
SLTDA statistics page
        |
        v
1. Discover candidate Excel links
        |
        v
2. Select relevant reporting-period workbook
        |
        v
3. Download workbook over HTTP
        |
        v
4. Validate downloaded file
        |
        v
5. Preserve original workbook in raw storage
        |
        v
6. Read workbook using Pandas
        |
        v
7. Identify and standardise table structure
        |
        v
8. Clean and validate records
        |
        v
9. Export processed data
        |
        v
10. Load validated records into database
        |
        v
11. Calculate analytics and serve API responses
4. Collection workflow
Step 1 -- Discover source links
The collector requests the official SLTDA statistics page using the
Python requests library.

If the workbook links are available in the HTML response, BeautifulSoup
can parse the page and extract candidate .xlsx links.

Each candidate should be represented with enough metadata to identify
it:
- Display text or link label.
- Resolved download URL.
- Reporting year, if reliably identifiable.
- Reporting period, if reliably identifiable.
- Source page URL.
Do not infer a reporting year solely from an ambiguous filename. If a
link cannot be classified confidently, report it for review rather than
downloading it as a known period.
Step 2 -- Select a workbook
For the MVP, the collector should support selecting a reporting year or
a specific discovered workbook.

The collector should distinguish:
- Complete annual workbooks.
- Partial-year workbooks, such as January--November.
- Monthly reports, if they are separate from the country-wise
  workbook.
A partial-year workbook must never be represented as a complete annual
dataset.
Step 3 -- Download the workbook
Use requests with:
- A finite connection/read timeout.
- HTTP status validation (raise_for_status()).
- Streaming for file downloads where appropriate.
- A clear and identifiable user-agent.
- Sensible error messages.
Only download from verified official SLTDA hosts or explicitly approved
download hosts. Do not blindly follow arbitrary URLs discovered in page
content.
Step 4 -- Validate the download
Before saving the workbook as accepted raw data:
- Check that the response is successful.
- Check that the response is not an HTML error page.
- Check that the content is plausibly an Excel workbook.
- Open it with openpyxl or Pandas as a further validity check.
- Calculate a SHA-256 checksum.
- Record the original URL and retrieval timestamp.
A file extension alone is not proof that the content is a valid
workbook.
Step 5 -- Save raw data
Store original, unmodified workbooks under:
data/raw/sltda/
Use stable, descriptive filenames, for example:
tourist_arrivals_2025.xlsx
tourist_arrivals_2026_jan_nov.xlsx
The naming convention must reflect the actual reporting period. Do not
rename a partial-year workbook as a full-year workbook.

Do not silently overwrite a previously collected source file. If a
publisher replaces a workbook, preserve the earlier copy or record the
change explicitly.
5. Processing workflow
Step 6 -- Inspect the workbook
Use Pandas and openpyxl to inspect:
- Worksheet names.
- Worksheet dimensions.
- Header rows.
- Column labels.
- Repeated header rows.
- Empty or merged cells.
- Country rows and summary rows.
- Month columns.
- Total columns.
- Numeric and text data types.
Workbook layouts may vary across years. The processor should detect and
handle known variations explicitly rather than assuming every file has
identical columns.
Step 7 -- Standardise the structure
The target processed structure is long format:
year   month country                 arrivals

2025       1 India              example value
2025       2 India              example value
2025       1 United Kingdom     example value
The values above are illustrative placeholders, not published
statistics.

Recommended field meanings:
- year: reporting year from verified source metadata.
- month: month number, 1--12.
- country: source country/territory label, standardised carefully.
- arrivals: non-negative integer count, when the source value is
  valid.
Preserve the original source label if a country-name mapping is applied.
Do not merge country or territory names without a documented rule.
Step 8 -- Clean records
The processor should:
- Remove repeated header rows from the data region.
- Remove genuinely empty rows.
- Trim leading and trailing whitespace from labels.
- Standardise month labels.
- Convert numeric arrival values safely.
- Identify missing or invalid arrival values.
- Detect duplicate country-month-year records.
- Exclude ranking and grand-total rows from country-level records.
- Preserve missing values as missing, not as zero.
Do not silently discard records that fail validation. Produce a useful
warning or validation report.
Step 9 -- Validate records
Minimum validation checks:
1. Required columns are present.
2. Year and month values are valid.
3. Country labels are not empty.
4. Arrival values are valid non-negative counts.
5. There is at most one record per country, year and month, unless the
   source explicitly defines another grain.
6. Country monthly values reconcile with the source country total where
   available.
7. Sum of country totals is compared with the published grand total
   where available.
8. Monthly totals are compared with official monthly totals when a
   comparable source figure exists.
If a check fails, mark the dataset as not ready for database loading. Do
not silently modify figures to force totals to match.
Step 10 -- Export processed data
Save standardised data under:
data/processed/
A possible output filename is:
tourist_arrivals_2025_processed.csv
The processed output should be reproducible from the retained raw
workbook and the version of the processing code.
6. Database loading workflow
After processing and validation have passed:
1. Insert or update country reference records.
2. Insert monthly arrival records.
3. Enforce a uniqueness rule on (country_id, year, month).
4. Use a transaction so a failed import does not leave a partially
   imported dataset.
5. Record import metadata, including source filename, source URL,
   retrieval time and checksum, where practical.
6. Report inserted, updated, skipped and rejected record counts.
Repeated ingestion of the same source should be safe and should not
create duplicate records.

SQLite is the initial database choice for the MVP. SQLAlchemy can
provide a consistent database access layer.
7. Error handling and resilience
The collector and processor should handle:
- SLTDA website unavailable.
- Connection timeout.
- HTTP error response.
- Missing or changed download link.
- Unexpected redirect or unapproved host.
- HTML error page returned instead of an Excel file.
- Corrupt or unreadable workbook.
- Missing worksheet or required columns.
- Changed header layout.
- Invalid or missing arrival values.
- Duplicate records.
- Total reconciliation failure.
Errors should identify the failing stage and the relevant source file or
URL without exposing secrets.

A failed download or validation must not replace a previously accepted
raw file or cause unvalidated records to enter the database.
8. Repeatability and update strategy
For the MVP, collection will be started manually from a Python command.
Scheduling is a later enhancement.

On each run, the collector should:
1. Discover currently available source workbooks.
2. Compare candidate reporting periods with files already collected.
3. Skip unchanged files where this can be determined reliably.
4. Download new or changed files.
5. validate each download.
6. Preserve raw versions and metadata.
7. Pass accepted files to processing as a separate step.
Use a checksum to detect identical file contents. HTTP metadata such as
ETag or Last-Modified may be used when the source provides it, but
should not be assumed to exist.
9. Planned module responsibilities
  Module                              Responsibility
  collectors/tourism_collector.py   Discover links and download source
workbooks

  processors/tourism_processor.py   Read, clean, standardise and
validate workbook data

  database/connection.py            Configure database connection and
sessions

  database/models.py                Define relational database tables

  analytics/tourism_analysis.py     Calculate tourism indicators

  api/routes/tourism.py             Expose tourism data endpoints
api/routes/analytics.py           Expose analytics endpoints
Keep responsibilities separate. The collector should not clean data or
write directly to database tables.
10. Testing strategy
Tests should not depend on the live SLTDA website.

Use mocked HTTP responses and small fixture workbooks to test:
- Link discovery from representative HTML.
- Relative and absolute URL resolution.
- Rejection of unapproved hosts and non-Excel links.
- HTTP errors and timeouts.
- Invalid content returned with an .xlsx URL.
- Successful workbook download.
- Existing-file and checksum behaviour.
- Workbook layout variations.
- Repeated header removal.
- Missing values and invalid numbers.
- Duplicate country-month records.
- Monthly-to-total reconciliation.
- Idempotent database ingestion.
A separate manual smoke test can check the live source when needed.
11. Development sequence
  Stage                   Work                    Completion evidence
  1                       Inspect SLTDA page and  Verified page structure
workbook links          and sample links

  2                       Implement source        Tests pass with saved
discovery               HTML fixture

  3                       Implement file          Valid workbook
downloader              downloaded and verified

  4                       Inspect workbook        Documented sheets,
variations              headers and layouts

  5                       Implement Pandas        Standardised output
processor               produced

  6                       Implement data          Validation report and
validation              tests pass

  7                       Implement database      Records stored without
loading                 duplicates

  8                       Implement analytics     Results verified
against test data

  9                       Implement FastAPI       API tests pass
10                      Implement React         Dashboard uses backend
dashboard               API
12. Current status
- [x] Primary source selected: SLTDA.
- [x] 2025 full-year workbook obtained for exploration.
- [x] 2026 January--November workbook obtained for exploration.
- [ ] Inspect current SLTDA page HTML and verify how workbook links
  are published.
- [ ] Implement automated link discovery.
- [ ] Implement safe Excel download.
- [ ] Test collector against representative source responses.
- [ ] Finalise workbook parsing rules.
- [ ] Implement processing, validation and database loading.
Update this checklist only when the corresponding work has actually been
completed and tested.