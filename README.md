# Where to Publish?

An interactive database of for-profit and non-profit scientific journals in biology.

🌐 **Website**: [wheretopublish.github.io](https://wheretopublish.github.io/)

📖 **Documentation**: [Wiki](https://github.com/WhereToPublish/WhereToPublish.github.io/wiki)

---

## Quick Links

| Resource          | Link                                                                                                                                 |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| About the Project | [Wiki: About](https://github.com/WhereToPublish/WhereToPublish.github.io/wiki/1.-About)                                               |
| Using the Website | [Wiki: Using the Website](https://github.com/WhereToPublish/WhereToPublish.github.io/wiki/2.-Using-the-Website)                       |
| Data Sources      | [Wiki: The Data](https://github.com/WhereToPublish/WhereToPublish.github.io/wiki/3.-Data)                                             |
| Contributing      | [Wiki: Contributing](https://github.com/WhereToPublish/WhereToPublish.github.io/wiki/4.-Contributing)                                 |
| Add a Journal     | [Google Form](https://docs.google.com/forms/d/e/1FAIpQLSfTWQ8PaFCL_zabYwUidZZlh8GR_SZJ1rWaQfZWX3ZS98pm3g/viewform)                    |
| Edit Data         | [Google Sheets](https://docs.google.com/spreadsheets/d/1PRXViyQlo5ZMjpCJ_XpcHfsnZEJmmdCiXjnkazMyua8/edit?gid=897920130#gid=897920130) |
| Report Issues     | [GitHub Issues](https://github.com/WhereToPublish/WhereToPublish.github.io/issues)                                                    |

---

## Developer Documentation

### Technology Stack

- **Frontend**: HTML, CSS, JavaScript
- **Libraries**: [DataTables](https://datatables.net/) with extensions (responsive, buttons, column visibility, fixed header)
- **Data Processing**: Python 3 with [Polars](https://pola.rs/)
- **Hosting**: GitHub Pages

### Project Structure

```
├── index.html              # Main webpage
├── css/styles.css          # Stylesheet
├── js/scripts.js           # Application logic
├── apps_script/            # Google Apps Script applying approved review-tab rows
├── config/                 # Configuration and lookup caches
│   ├── country_formatting.json   # Publisher→country mapping from the 'variables' Google Sheet tab
│   │                               #   (columns: "main For-profit Publishers", "main Filtered-out Publishers",
│   │                               #    "main University Press Publishers", "main non-profit Publishers" + country column)
│   └── ISSN_type.csv             # ISSN type cache (print/electronic/linking) — built by Scimago_ISSN_type.py
├── data/                   # Processed CSV files (used by website)
├── data_extracted/         # Raw CSV files from Google Sheets
├── data_extraction/        # External data sources (Scimago, OpenAPC, DOAJ, APC Dataverse)
├── scripts/                # Python and shell scripts for data processing
├── vendor/                 # Third-party libraries (DataTables, jQuery, etc.)
└── img/                    # Images and logo
```

### Website filters (index.html)

The filter buttons above the journal table are data-driven: each button carries a
`data-*` attribute and a single delegated click handler in `js/scripts.js` applies the
corresponding DataTables column search.

- **Field buttons** (`.data-source-button`): `data-source` (CSV path) and `data-label`.
- **Publisher type buttons** (`.profit-status-button`): `data-publisher-filter`, whose
  keys are defined in the `PUBLISHER_TYPE_FILTERS` map at the top of `js/scripts.js`.
  Each entry gives the column search term (a regex for the pooled entry), a local `match`
  function used to count rows, and the button selector. The pooled
  **Non-profit + University Press** entry (`^(Non-profit|University Press)` regex on the
  *Publisher Type* column) shows all non-profit and university-press journals — the
  "ethical" journals — in one click, including their *associated with a society*
  variants; its button label shows the summed NP + UP count.
- **Business model buttons** (`.business-model-button`): `data-business-model`, keys
  defined in `BUSINESS_MODEL_FILTERS` (same structure).

Button labels show live counts, recomputed on every table draw. Column searches are
saved in `localStorage` (`wtp_global_state_v1`) and therefore persist when switching
field datasets within a page session (including the pooled regex filter); the saved
state is cleared on every full page load.

The publisher-type buttons and the matching table rows use a single-hue ramp from the
Material Design green palette (UP = green 50 `#E8F5E9`, NP = green 100 `#C8E6C9`,
pooled NP+UP = green 200 `#A5D6A7`; for-profit stays red 50 `#FFEBEE`), so the three
"ethical" shades harmonize and darken as more categories are pooled. All three pass
WCAG AA contrast (≥ 4.5:1) against the button text color `#2D3748`.

### Journal-table CSV Column Schema

Output CSV files in `data/` contain these 18 columns in order:

```
Journal, Field, Publisher, Publisher type, Business model,
Institution, Institution type, Country, Website, APC Euros,
Scimago Rank, Scimago Quartile, H index, Impact Factor (IF), PCI partner,
e-ISSN, p-ISSN, APC year
```

**Impact Factor (IF).** Scimago does not publish impact factors; `Impact Factor (IF)` is filled from Scimago's `Citations / Doc. (2years)` column (the average number of citations per document over a 2-year window, the closest equivalent of a 2-year impact factor), for every journal matched to Scimago. The website hides this column by default. The **Impact Factor** entry of the "Show/Hide more columns" dropdown first opens a modal explaining why the Impact Factor was originally left out (with a link to the DORA guidance). The modal has a "hold WhereToPublish harmless" checkbox, a **Display IF** button that is enabled only once the checkbox is ticked, and an **Ok, I don't want to display IF** button that closes the modal and leaves the column hidden. Once **Display IF** is used, the acceptance is kept in the `impactFactorAccepted` variable of `js/scripts.js` (no cookie or localStorage, so it is forgotten on page reload): the modal never reappears and the **Impact Factor** entry becomes a regular show/hide toggle, also after switching dataset or resetting the columns.

**APC and APC year.** `APC Euros` is the *latest* entry among the APC sources (OpenAPC, DOAJ, Dataverse), not an average across sources, and `APC year` is the year of that entry. The website shows it as `167 (2025)`; sorting, the APC range filter and the histogram use only the numeric amount. Per-source years: OpenAPC = latest year with payments for the journal (amount = mean of that year's payments), Dataverse = latest year with an APC, DOAJ = the year of the record's `Last updated Date`. A source value replaces the current one when its year is more recent (or the current row has no year); for the same year the highest APC is kept. Existing manual APCs have no year and are only kept when no source provides an APC. `APC year` is the last column, so the Google Sheet gains a new last column on the next upload.

The ISSN columns are filled from external sources in priority order: Scimago (via `config/ISSN_type.csv`) → OpenAPC → DOAJ. ISSN-L (linking ISSN) is stored in intermediate files in `data_extracted/` but is not published to the website.

**Business model / APC derivation rules** (applied after every enrichment step):

- If APC Euros > 0 and Business model is empty or `Subscription` → set Business model to `Hybrid`.
- If Business model is `OA diamond` → set APC Euros to `0`.
- If Business model is `Subscription` → set APC Euros to `null` (subscription journals do not charge APCs).

These rules are applied in the order listed so that a journal with `Subscription` + `APC > 0` is first promoted to `Hybrid` (keeping its APC) before the `Subscription → null` rule is evaluated.

**Scimago Business model derivation**: Scimago provides `Open Access Diamond` and `Open Access` flags but no APC column.

- `Open Access Diamond == Yes` → `OA diamond`
- `Open Access == Yes` → `OA`
- otherwise → no value (the journal keeps its current business model)

Intermediate files in `data_extracted/` (the Google Sheet tabs) carry more columns than the website CSVs. The sheet columns are, in order (`FINAL_COLUMNS` in `scripts/libraries.py`, which `upload_sheets.py` asserts before uploading):

```
Field, Journal, Website, Publisher type, Publisher,
Institution, Institution type, Country, Business model, APC Euros,
Alternative journal name, Present in Scimago, Present in DOAJ, Present in openAPC,
Present in Scholcommlab APC, Scimago Rank, Scimago Quartile, H index,
Impact Factor (IF), PCI partner, e-ISSN, p-ISSN, ISSN-L, APC year
```

The former leading `Journal's MAIN field` column was removed from every field tab: it was constant per tab and therefore redundant with the tab name (the per-journal subfield lives in the separate `Field` column, which is published to the website).

The columns below are not published to the website:

- `Alternative journal name` — used as a fallback join key during enrichment when the primary journal name does not match an external source.
- `Present in Scimago`, `Present in DOAJ`, `Present in openAPC`, `Present in Scholcommlab APC` — records how each journal was matched to the corresponding external source (`Present in Scholcommlab APC` refers to the Dataverse file `scholcommlab_apc_dataset_2019_2025-2.csv.gz`, which only covers 14 publishers, so `No` there does not mean the journal has no APC). Possible values:

  - `"Yes"` — matched via normalized journal name
  - `"With alternative journal name"` — matched via the alternative journal name
  - `"ISSN-L match"` — matched via ISSN-L
  - `"e-ISSN match"` — matched via e-ISSN
  - `"p-ISSN match"` — matched via p-ISSN
  - `"Ambiguous"` — a candidate key was found in both tables but was duplicated on one side, or the only matching lookup row was already claimed by another journal
  - `"No"` — no match found by any key

  These columns are discarded by `data_process.py`.

The APC Explorer uses separate tables generated by `scripts/APC_process.py`. It creates
`APC_<Publisher>.csv` tables with yearly APC values and a last-recorded APC, plus
`APC_all.csv` with only the last-recorded APC. The APC display includes the year of its
latest available value (for example, `167 (2025)`); the year is stored separately from
the numeric amount so APC sorting and histogram filtering remain numeric. Yearly values
are hidden by default in publisher-specific tables; `APC_all.csv` does not include
yearly APC columns.

### Data Pipeline

The data is updated manually: a maintainer starts the *Extract Data* GitHub Action (there is no automatic schedule), which runs:

```bash
# 1. Download raw data from Google Sheets (via Sheets API)
#    Also reads the 'variables' tab into config/country_formatting.json; the
#    filtered-out publisher group is read from the "main Filtered-out Publishers"
#    column (stored under the "filtered_out_publishers" JSON key).
python3 scripts/download_sheets.py

# 2. Enrich with external sources (Scimago, OpenAPC, DOAJ, Dataverse)
#    Matches each journal to external sources using unique keys. Scimago, OpenAPC, and
#    DOAJ use normalized title, alternative title, then ISSNs. Dataverse prioritizes
#    ISSN-L and its two ISSN values before normalized title matching.
#    A key is only used when it is unique on both sides; ambiguous matches are flagged.
#    Dataverse uses 2025 records when available, otherwise the journal's latest year.
#    Also generates logs/disagreements.csv — the review report of conflicts between
#    the dataset and external sources (Scimago, OpenAPC, DOAJ; not Dataverse),
#    plus an internal consistency check on Publisher type.
#    External columns checked: Publisher, Business model, e-ISSN, p-ISSN, APC Euros.
#    Internal Publisher type check: compares the dataset "Publisher type" against the
#    type inferred from the normalized "Publisher" name using config/country_formatting.json.
#    Society-run variants (e.g. "For-profit Society-Run") are not flagged when the inferred
#    base category matches (e.g. "For-profit"). Unknown publishers are not flagged here;
#    they are reported separately by data_process.py in missing_publisher_in_configs.csv.
#    Report rows follow the shared review schema (scripts/review_common.py): a Status
#    column (pending/approve/reject), the verified apply columns (journal, field,
#    current_value, suggested_value, suggestion_type), and the exact target cell
#    (data_tab, target_row, target_col) so the Google Apps Script applies approved
#    rows with a single verified cell write. suggested_value is the majority external
#    value (empty when sources tie or already match the dataset — fill it in in the
#    sheet before approving); publisher-type rows suggest the inferred type.
#    Evidence columns: priority (Utmost priority, Highest, High, Medium, Low), url,
#    Scimago_value, DOAJ_value, OpenAPC_value, and a factual reasoning sentence
#    explaining the conflict (which sources report what, whether they agree, and —
#    for Publisher rows — the publisher-type each source implies), so reviewers can
#    judge the priority from facts.
#    Internal Publisher type mismatches are assigned priority "Utmost priority" so they
#    appear first in the report.
#    APC disagreement is flagged only when one source has 0 and another has non-zero.
#    Rows where the field is an ISSN get source-value cells hyperlinked to the ISSN
#    portal on upload.
python3 scripts/update_extracted.py

# 3. Process, clean, and deduplicate
#    Rows from filtered-out publishers are excluded from the published data/ CSVs:
#    a row is dropped when its Publisher type is 'Filtered out' or when its publisher
#    is listed in the 'filtered_out_publishers' group of config/country_formatting.json
#    (the latter also catches rows whose Publisher type cell still carries a legacy label).
#    Also generates logs/missing_publisher_in_configs.csv — journals whose publisher
#    is not found in config/country_formatting.json after normalization.
#    Report columns: journal, publisher, country, publisher_type
#    (sorted by publisher then journal).
python3 scripts/data_process.py

# 4. Upload enriched data and pipeline reports back to Google Sheets
#    - Uploads enriched field CSVs to their corresponding field tabs (in-place).
#      Safety checks run for every tab before any write (a failure on any tab
#      aborts the whole upload): row count and Journal order must match the
#      download metadata, the CSV columns must match FINAL_COLUMNS, and the live
#      tab's header row must match FINAL_COLUMNS as well — so a manual sheet
#      layout change (e.g. adding/removing a column) aborts the upload instead
#      of shifting columns.
#    - Uploads logs/disagreements.csv to the "Disagreements" review tab (values
#      cleared then rewritten, formatting preserved): rows carry the shared
#      Status/apply/target schema of scripts/review_common.py and start as
#      "pending"; a pending/approve/reject dropdown is applied to the Status
#      column. Publisher-type per-cell background colors come from the
#      "#RRGGBB; value" report prefixes (stripped on upload). 'Low' priority rows
#      are skipped on upload when more than 10 higher-priority rows exist (the
#      full report stays in logs/disagreements.csv).
#    - Uploads logs/missing_publisher_in_configs.csv to the "Missing publishers" tab
#      (values cleared then rewritten, formatting preserved).
#    - Report tabs are styled on upload: Roboto size 10, left/top alignment, white
#      data-cell background, grey header row, and Publisher disagreement value cells
#      colored by publisher type.
#    Approved Disagreements rows are applied to the data tabs by the Google Apps
#    Script (apps_script/GOOGLE_APP_SCRIPT.md + apps_script/ApplyReviewedChanges.gs),
#    never by these scripts: each approval is a single verified cell write to the
#    recorded target_row/target_col of data_tab.
python3 scripts/upload_sheets.py
```

A Google service-account key is required. See [API_SETUP.md](API_SETUP.md) for
credential setup instructions (local and GitHub Actions).

**Important**: Run Python scripts from the repository root (not from `scripts/`):

```bash
# Correct
python scripts/data_process.py

# Incorrect
cd scripts && python data_process.py
```

### Key Scripts

| Script                             | Purpose                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| ---------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `scripts/download_sheets.py`     | Downloads all field tabs from Google Sheets API to`data_extracted/`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| `scripts/upload_sheets.py`       | Uploads enriched`data_extracted/` field CSVs back to Google Sheets (field tabs updated in-place). All tabs are validated before any write: row count/Journal order against the download metadata, CSV columns against `FINAL_COLUMNS`, and the live tab header row against `FINAL_COLUMNS` (aborts on any manual sheet layout change). Also uploads `logs/disagreements.csv` to the **Disagreements** review tab and `logs/missing_publisher_in_configs.csv` to a **Missing publishers** tab by clearing tab values then rewriting (tab formatting is preserved), via the shared helpers of `scripts/review_common.py`. Disagreements rows are uploaded as `pending` with a pending/approve/reject dropdown on the Status column; ISSN source values are hyperlinked to the ISSN portal; report tabs are styled on upload (Roboto size 10, left/top alignment, grey header, white data cells); Publisher disagreement value cells are color-coded by publisher type. |
| `scripts/fetch_sheet.py`         | Downloads a single field tab (CLI helper)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| `scripts/download_extraction.sh` | Downloads external data sources to`data_extraction/`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| `scripts/update_extracted.py`    | Enriches raw data with Scimago, OpenAPC, DOAJ, and Dataverse. The APC is the latest entry (by dataset year) among OpenAPC, DOAJ and Dataverse; Dataverse uses its latest year with an APC, matching by ISSN-L and the dataset's ISSNs before falling back to journal title. Candidate keys must be unique on both sides; ambiguous matches are skipped. Fills the four `Present in …` match columns (including `Present in Scholcommlab APC` for Dataverse) and `Impact Factor (IF)` from Scimago. Also writes`logs/disagreements.csv` — the review report of Scimago, OpenAPC, and DOAJ conflicts plus internal Publisher-type checks — following the shared review schema of `scripts/review_common.py` (Status `pending`, apply columns, and the precomputed target cell in the data tab; `suggested_value` is the majority external value).                                                                                                                                                                                 |
| `scripts/APC_process.py`         | Processes the 2019–2025 Harvard Dataverse APC dataset into publisher-specific yearly APC tables and the compact`APC_all.csv` table used by APC Explorer.                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `scripts/data_process.py`        | Cleans, normalizes, deduplicates, and outputs to`data/`. Also writes `logs/missing_publisher_in_configs.csv` — journals whose publisher (after normalization) is not found in `config/country_formatting.json`, with columns `journal`, `publisher`, `country`, `publisher_type` (sorted by `publisher`, then `journal`).                                                                                                                                                                                                                                                                            |
| `scripts/review_common.py`      | Shared review-tab schema and helpers used by both review workflows: the deterministic disagreement report (`logs/disagreements.csv` → `Disagreements` tab) and the AI suggestions of `journal-metadata-enrichment/` (`Agent_suggestions` tab). Defines the Status/apply/target column schema, resolves journal → data-tab cell locations from `data_extracted/`, and provides the clear-and-rewrite review-tab upload (Status dropdown + report formatting). Imported by both projects; the Google Apps Script applies approved rows. |
| `scripts/libraries.py`           | Shared utility functions                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| `scripts/sheets_client.py`       | Google Sheets API client (shared by download and upload scripts)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| `scripts/run.sh`                 | Runs the full pipeline                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| `scripts/Scimago_ISSN_type.py`   | Classifies Scimago ISSNs as print/electronic/linking via the[ISSN Portal API](https://portal.issn.org/); results cached in `config/ISSN_type.csv`. Run with `--limit N` for incremental processing (~50k ISSNs total, first run is slow). Used by `update_extracted.py` to populate e-ISSN and p-ISSN from Scimago data.                                                                                                                                                                                                                                                                                           |

### External Data Sources

| Source                                         | File                                                            | Description                                                                                                                                    |
| ---------------------------------------------- | --------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| [Scimago](https://www.scimagojr.com/)           | `data_extraction/scimagojr.csv.gz`                            | Journal rankings, quartiles, H-index, impact factor (`Citations / Doc. (2years)`)                                                              |
| [OpenAPC](https://openapc.net/)                 | `data_extraction/openapc.csv.gz`                              | Article Processing Charges — uses only the most recent year's records per journal; journals with no data within the last 3 years are excluded |
| [DOAJ](https://doaj.org/)                       | `data_extraction/DOAJ.csv.gz`                                 | Open access journal metadata                                                                                                                   |
| [Dataverse](https://doi.org/10.7910/DVN/AZ985C) | `data_extraction/scholcommlab_apc_dataset_2019_2025-2.csv.gz` | Annual APC list prices for 14 publishers, 2019–2025                                                                                           |

### Local Development

1. Clone the repository:

   ```bash
   git clone https://github.com/WhereToPublish/WhereToPublish.github.io.git
   cd WhereToPublish.github.io
   ```
2. Install Python dependencies:

   ```bash
   pip install -r requirements.txt
   ```
3. Set up Google Sheets API credentials (required for download/upload steps):

   ```bash
   # See API_SETUP.md for full instructions
   mkdir -p ~/.config/wheretopublish
   cp /path/to/google_service_account.json ~/.config/wheretopublish/google_service_account.json
   ```
4. Generate the APC website tables locally (does not upload to Google Sheets):

   ```bash
   python -m scripts.APC_process
   ```

   `APC_process.py` reads `data_extraction/scholcommlab_apc_dataset_2019_2025-2.csv.gz`
   and writes the resulting APC tables to `data/`.
5. Run the data pipeline:

   ```bash
   bash scripts/run.sh
   ```
6. Serve locally (any static file server):

   ```bash
   python -m http.server 8000
   ```
7. Open [http://localhost:8000](http://localhost:8000)

---

## License

This project is open source. See the repository for license details.

## Contact

For maintainer inquiries: [thibault.latrille@ens-lyon.org](mailto:thibault.latrille@ens-lyon.org)
