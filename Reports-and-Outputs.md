# Reports and Outputs

DakshSCRA produces multiple output formats for operational use and evidence packaging.

## Main Output Paths

### HTML

- `reports/html/report.html`
- `reports/html/multi-file/`

### PDF

- `reports/pdf/report.pdf`
- `reports/pdf/multi-file/`

### Text

- `reports/text/areas_of_interest.txt`
- `reports/text/filepaths_aoi.txt`
- `reports/text/recon.txt`

### JSON

- `reports/json/` (findings, summaries and recon metadata)

### Runtime Inventory

- `runtime/filepaths.txt`

## Analysis Reports

### Legacy Analyzer

- `reports/analysis/<platform>/analysis.html`
- `reports/analysis/<platform>/analysis_xref.html`
- `reports/analysis/<platform>/analysis.json`

### Modern Analyzer Themes

- `reports/analysis-modern/hacker-mode/<platform>/...`
- `reports/analysis-modern/professional-mode/<platform>/...`

Theme behavior depends on `config/tool.yaml` settings.

## PDF Regeneration from JSON

Regenerate without running a fresh scan:

```bash
python dakshscra.py --pdf-from-json
```

Custom paths:

```bash
python dakshscra.py --pdf-from-json \
  --json-input-dir ./custom/reports/json \
  --pdf-output ./reports/pdf/custom-report.pdf \
  --pdf-multi-dir ./reports/pdf/multi-file
```

## Operational Recommendation

- Use HTML for active triage
- Use PDF for stakeholder distribution
- Keep JSON for automation and archival workflows

For report interpretation examples and review playbooks, see https://dakshlabs.com/#docs.
