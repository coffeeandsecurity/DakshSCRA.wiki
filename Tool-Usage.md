# Tool Usage

## Basic Help

```bash
python dakshscra.py -h
```

## CLI Syntax

```text
usage: dakshscra.py [-h] [-r RULES] [-f FILE_TYPES] [-v] [-t TARGET_DIR]
                    [-l {R,RF}] [-recon] [-rs] [-estimate] [--pdf-from-json]
                    [-rpt FORMATS] [--json-input-dir PATH] [--pdf-output PATH]
                    [--pdf-multi-dir PATH] [--pdf-single-only] [--analysis]
                    [--no-analysis] [--loc] [--baseline-file PATH]
                    [--baseline-generate] [--no-baseline] [--resume-scan]
                    [--state-file PATH] [--state-disable] [--state-enable]
```

## Core Options

- `-r RULES`: Rule families to run (example: `php,java`) or `auto`
- `-f FILE_TYPES`: Override detected file types
- `-t TARGET_DIR`: Target source path
- `-v`, `-vv`, `-vvv`: Verbosity level
- `-l R` or `-l RF`: List rules or rules and filetypes

## Modes

- `-recon`: Reconnaissance mode for tech stack detection
- `-rs` or `--recon-strict`: High confidence recon filter
- `-estimate`: Effort estimation mode
- `--pdf-from-json`: Regenerate PDF from existing JSON output

## Analysis Controls

- `--analysis` or `--analyse`: Force enable analyzer stage
- `--no-analysis`: Disable analyzer stage for current run
- `--loc`: Count effective lines of code

## Baseline and Resume Controls

- `--baseline-file PATH`: Apply suppression baseline file
- `--baseline-generate`: Generate baseline from current findings
- `--no-baseline`: Disable baseline for current run
- `--resume-scan`: Resume interrupted scan
- `--state-file PATH`: Custom state file location
- `--state-disable`: Disable state checkpointing
- `--state-enable`: Force enable state checkpointing

## Common Workflows

### Scan a Single Platform

```bash
python dakshscra.py -r php -t ./src
```

### Scan Multiple Platforms

```bash
python dakshscra.py -r php,java,cpp -t ./src
```

### Auto Detect and Scan

```bash
python dakshscra.py -r auto -t ./src
```

### Recon Only

```bash
python dakshscra.py -recon -t ./src
```

### Recon with Strict Filtering

```bash
python dakshscra.py -recon -rs -t ./src
```

### Generate Baseline for Existing Findings

```bash
python dakshscra.py -r auto -t ./src --baseline-generate
```

### Resume Interrupted Run

```bash
python dakshscra.py -r auto -t ./src --resume-scan
```

### Generate PDF from Existing JSON

```bash
python dakshscra.py --pdf-from-json
```

## Outputs After Typical Scan

- `reports/html/`
- `reports/pdf/`
- `reports/text/`
- `reports/json/`

See [Reports and Outputs](Reports-and-Outputs) for exact paths.
For listing output reference, see [Supported Rules and Frameworks](Supported-Rules-and-Frameworks).

For detailed examples and blog-style walkthroughs, see https://dakshlabs.com/#docs.
