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