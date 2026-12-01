# Automated and AI-Assisted Web Accessibility Assessment

BSc (Hons) Computer Science and Artificial Intelligence capstone project.
A comparative study of automated and AI-assisted web accessibility tools
against manual WCAG audits.

## Research question (draft)

What proportion of manually confirmed WCAG failures on Mauritian public
websites are detected by automated tools alone, and by tools plus a triage
model, and which categories are missed?

## Dataset

AccessGuru (University of Stuttgart, DaRUS):
https://darus.uni-stuttgart.de/dataset.xhtml?persistentId=doi:10.18419/DARUS-5177
DOI: 10.18419/DARUS-5177

Paper: Fathallah, N., Hernandez, D., & Staab, S. (2025). AccessGuru:
Leveraging LLMs to Detect and Correct Web Accessibility Violations in HTML Code.

Licence: see docs/data_report.md.

The data is not stored in Git. Download it from the link above and place
these files in `data/raw/accessguru/`:

- Original_full_data_new.csv
- html_pages_async.zip (extract it in the same folder)
- semantic_html_pages_async.zip
- MANIFEST.TXT

## Setup (Windows, PowerShell)

```powershell
git clone https://github.com/Mungada21/capstone-accessibility.git
cd capstone-accessibility
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m ipykernel install --user --name capstone-accessibility --display-name "Python 3.11 (Accessibility Capstone)"
```

Requires Python 3.11. In VS Code, select the kernel
"Python 3.11 (Accessibility Capstone)" when opening a notebook.

## Project structure

- `data/raw/`: original dataset files, never edited
- `data/processed/`: cleaned data and the fixed train/validation/test split
- `notebooks/`: data inspection and experiments
- `src/`: application and machine learning code
- `docs/`: data report and WCAG audit rubric