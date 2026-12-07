# East Africa SDG Indicator Pipeline

**What:** A Python workflow that retrieves public UN SDG indicator observations. **Why:** Make the source-to-analysis step easier to inspect and reproduce for development and policy analysis.

Independent portfolio project. It is not commissioned by or affiliated with a UN agency.

## Screenshot

![SDG pipeline screenshot placeholder](docs/screenshots/sdg-pipeline-overview.png)

Replace this placeholder with a screenshot of the actual ingestion output or a verified report. Do not publish a mock dashboard as a live result.

## Problem and intended users

Programme analysts and policy teams need indicator values with clear source references, geography, time period and definitions. This repository currently provides a starting point for retrieving UN SDG indicator observations and saving them for later analysis.

## Current scope

- Python ingestion through the UN SDG Global Database API.
- The checked example retrieves indicator 3.2.1 (under-five mortality rate).
- The ingestion function accepts an indicator code and an optional area code.
- The current script writes the retrieved records to a JSON file in the raw-data directory.

The repository name describes the intended East Africa focus. Do not interpret the current sample script as a completed multi-country, multi-indicator dashboard.

## Stack

- Python
- pandas
- requests
- UN SDG Global Database API
- Git for version control

## 60-second quickstart

```bash
git clone https://github.com/collins-muchiri/un-sdg-east-africa.git
cd un-sdg-east-africa
python -m venv .venv
```

Activate the environment:

```bash
# Windows PowerShell
.venv\\Scripts\\Activate.ps1

# macOS / Linux
source .venv/bin/activate
```

Install requirements and run the current ingestion example:

```bash
pip install -r requirements.txt

# Windows PowerShell
$env:PYTHONPATH = "src"
python src/ingest/pull_un_sdg.py

# macOS / Linux
PYTHONPATH=src python src/ingest/pull_un_sdg.py
```

Expected output: a JSON file containing the retrieved observations. The script requires network access to the UN SDG API.

## Architecture

```text
UN SDG Global Database API
        |
        v
src/ingest/pull_un_sdg.py
        |  requests + pandas
        v
Raw JSON output
        |
        v
Further validation, transformation and reporting
        (planned / verify committed artefacts before use)
```

## Results

**Implemented and checkable:** `fetch_indicator()` requests the UN SDG API, converts the returned records to a pandas DataFrame, and the script saves the selected indicator response as JSON.

**Not claimed:** no published performance benchmark, complete East Africa indicator panel, validated SDG composite index or publicly accessible Power BI dashboard is asserted by this README. Add those claims only after the corresponding data, code and report files are committed and reviewed.

## Data sources

- **Implemented:** [UN SDG Global Database API](https://unstats.un.org/SDGAPI/swagger/), endpoint `/sdg/Indicator/Data`; the current example calls indicator `3.2.1`.
- **Planned / not verified as implemented:** World Bank indicator integration. The current `src/ingest/pull_worldbank.py` file is empty.
- Other sources such as WHO or UNICEF are not listed as active inputs until ingestion code and provenance records are present.

## Limitations

- The checked ingestion example is a narrow starting point, not a complete M&E indicator framework.
- Country, time-period and disaggregation validation still need to be formalised.
- The World Bank fetcher is currently empty; do not combine World Bank data into analysis until that integration is implemented and tested.
- A Power BI dashboard or live hosted dashboard was not verified in the repository during this review.
- API availability, revisions and indicator metadata can affect repeatability. Record retrieval date and source metadata with each extract.
- Indicator values are not, by themselves, evidence of programme attribution or intervention impact.

## Roadmap

1. Implement and test multi-indicator and country-level ingestion.
2. Complete the World Bank integration or remove it from the documented scope.
3. Add schema checks for indicator, geography, year, unit and disaggregation.
4. Add a data dictionary, source register and retrieval timestamp to each extract.
5. Build and commit a reproducible transformation layer.
6. Publish a Power BI report only after its source data and measures can be reproduced from the repository.

## Licence

MIT. See [LICENSE](LICENSE).