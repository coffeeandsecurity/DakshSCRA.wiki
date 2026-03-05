# Tool Setup

## Prerequisites

- Python 3.8 or later
- `pip` available in your shell
- Project dependencies in `requirements.txt`
- Playwright Chromium runtime for PDF rendering

## Recommended Setup (One Command)

From the repository root:

```bash
python setup_env.py
```

This sets up a virtual environment and installs required packages including Playwright Chromium.

## Manual Setup

### Windows

```bash
python -m venv venv
.\\venv\\Scripts\\activate
pip install -r requirements.txt
pip install playwright
playwright install chromium
```

### Linux or macOS

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
pip install playwright
playwright install chromium
```

## Verify Installation

```bash
python dakshscra.py -h
```

If the help screen prints, setup is complete.

## Common Setup Issues

### `playwright: command not found`

Use module execution:

```bash
python -m playwright install chromium
```

### Wrong Python version

Confirm interpreter:

```bash
python --version
```

Use `python3` if `python` resolves to an older version.

## Next Step

Proceed to [Tool Usage](Tool-Usage).

For broader setup guides and supporting material, see https://dakshlabs.com/#docs.
