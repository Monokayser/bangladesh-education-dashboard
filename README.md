<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/banner-dark.svg"><img src=".github/assets/banner-light.svg" width="100%" alt="Bangladesh Education Dashboard"></picture>
</p>

<p align="center">
  An interactive Streamlit dashboard for exploring schools, colleges, madrasas and universities across Bangladesh.
</p>

<p align="center">
  <a href="https://bd-edu-institutes-explorer-6565.netlify.app"><b>Open the live preview</b></a> ·
  <a href="docs/demo/web_app_demo_1080p.mp4">Demo video</a> ·
  <a href="report/Project_Report.pdf">Report (PDF)</a> ·
  <a href="docs/user_guide.md">User guide</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11%2B-1f2937?style=flat-square&labelColor=1f2937&logo=python&logoColor=white" alt="Python 3.11+">
  <img src="https://img.shields.io/badge/Streamlit-1f2937?style=flat-square&labelColor=1f2937&logo=streamlit&logoColor=white" alt="Streamlit">
  <img src="https://img.shields.io/badge/Plotly-1f2937?style=flat-square&labelColor=1f2937&logo=plotly&logoColor=white" alt="Plotly">
  <img src="https://img.shields.io/badge/pandas-1f2937?style=flat-square&labelColor=1f2937&logo=pandas&logoColor=white" alt="pandas">
  <img src="https://img.shields.io/badge/License-MIT-1f2937?style=flat-square&labelColor=1f2937" alt="License MIT">
</p>

![Dashboard home with filters, headline figures and the district view](assets/screenshots/home_landing.png)

## What the data shows

<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/chart-types-dark.svg"><img src=".github/assets/chart-types-light.svg" width="49%" alt="Institutes by type: schools 19,575, madrasas 9,287, colleges 3,321, technical 2,084, school and college 1,424, four other types 469"></picture>
  <picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/chart-districts-dark.svg"><img src=".github/assets/chart-districts-light.svg" width="49%" alt="Institutes in the six largest districts: Dhaka 1,380, Chattogram 1,362, Mymensingh 1,236, Cumilla 1,211, Dinajpur 1,173, Rajshahi 1,090"></picture>
</p>

The data has no latitude or longitude, so the dashboard groups institutes by district and does not claim exact locations.

## Features

- **Filter** by district, upazila, type, level, management, MPO status, study type, area and geography.
- **Search** by name, EIIN, address, post office, district or upazila.
- **Compare** types, levels, management groups, and public with private institutes.
- **Look closer** at a single institute, or download the filtered records as CSV or Excel.
- **Ask the AI assistant** (optional) to explain the filtered data, its patterns and its limits. It receives a summary, never the full dataset.

<p align="center">
  <img src="assets/screenshots/chart_section.png" width="49%" alt="District chart">
  <img src="assets/screenshots/data_table.png" width="49%" alt="Filtered data table">
</p>

## How it works

```mermaid
flowchart LR
    X[("Excel workbook<br>10 sheets")] --> C["Clean and normalize"]
    C --> F["Filters and search"]
    F --> P["Plotly charts"]
    F --> T["Table and downloads"]
    F --> S["Short summary"] --> A["AI assistant<br>optional"]
```

More diagrams: [data processing](assets/diagrams/data_processing_workflow.svg), [user interaction](assets/diagrams/user_interaction_flowchart.svg), [application architecture](assets/diagrams/app_architecture.svg) and [AI flow](assets/diagrams/ai_interaction_flow.svg).

## Quick start

```bash
git clone https://github.com/Monokayser/bangladesh-education-dashboard.git
cd bangladesh-education-dashboard
python -m venv .venv
```

Activate the environment with `.venv\Scripts\activate` on Windows, or `source .venv/bin/activate` on macOS and Linux. Then:

```bash
pip install -r requirements.txt
streamlit run app.py
```

The dashboard opens at http://localhost:8501.

### Turn on the AI assistant

Copy `.env.example` to `.env` and add an [OpenRouter](https://openrouter.ai) key. Without one, everything else still works.

```text
OPENROUTER_API_KEY=your_private_key_here
OPENROUTER_MODEL=openrouter/free
```

Never commit the key. See the [AI setup guide](deployment/version_2_ai_setup.md).

## Dataset

The workbook is [`data/raw/edu_institutes.xlsx`](data/raw/edu_institutes.xlsx). A [cleaned CSV](data/processed/edu_institutes_cleaned.csv) is included.

| Sheet | Records |
|---|---:|
| `All` (used by default) | 36,160 |
| `Schools` | 19,575 |
| `Madrasas` | 9,287 |
| `Colleges` | 3,321 |
| `Technical` | 2,084 |
| `Schools_Colleges` | 1,424 |
| `Professionals` | 175 |
| `Teachers Training` | 148 |
| `Private Universities` | 100 |
| `Public Universities` | 46 |

The app corrects two misspelled column names when it loads the file: `MOBAILE` becomes `MOBILE`, and `GEOGRPY` becomes `GEOGRAPHY`.

## Project structure

```text
app.py         Streamlit entry point
src/           Loading, cleaning, charts and AI assistant
data/          Source workbook and cleaned data
assets/        Styles, screenshots and diagrams
report/        Academic report (DOCX and PDF)
docs/          User guide, demo video and test evidence
deployment/    Hosting and AI setup guides
scripts/       Build helpers
tests/         Python tests and a live app check
```

## Deploy

| Host | Setup |
|---|---|
| **Streamlit Community Cloud** | Choose this repository and set the main file to `app.py`. [Guide](deployment/streamlit_cloud_deployment.md) |
| **Render** | Build with `pip install -r requirements.txt`, start with `streamlit run app.py --server.port=$PORT --server.address=0.0.0.0`. [Guide](deployment/render_deployment.md) |

The public link above is a static preview. The full AI version needs a Python host: see the [hosting notes](deployment/hosting_notes.md).

## Next steps

- District boundaries for a true map
- Checks for EIIN and mobile number formats
- Chart image export
- Support for uploaded datasets

## Author and license

Created by **S. M. Monowar Kayser** ([@Monokayser](https://github.com/Monokayser)), Daffodil International University. Released under the [MIT License](LICENSE).
