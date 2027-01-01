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