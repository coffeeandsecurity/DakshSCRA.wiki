# 🛠️ Usage

```bash
$ python3 dakshscra.py -h     # View available options and arguments
```

## Command Syntax

```
usage: dakshscra.py [-h] [-r RULE_FILE] [-f FILE_TYPES] [-v | -vv | -vvv] 
                    [-t TARGET_DIR] [-l {R,RF}] [-recon] [-estimate]
```

## Available Options

- `-h, --help`  
  Show help message and exit

- `-r RULE_FILE`  
  Specify rule types/platforms to apply. Supports comma-separated list (e.g., `php,java`), or use `auto` to auto-detect platforms

- `-f FILE_TYPES`  
  Manually specify filetypes (optional; auto-detected if omitted)

- `-v`, `-vv`, `-vvv`  
  Set verbosity level: `-v` (default), `-vv` (more details), `-vvv` (full rule-level breakdown)

- `-t TARGET_DIR`  
  Specify path to the target code directory

- `-l {R,RF}`, `--list {R,RF}`  
  List available rules (`R`) or both rules and filetypes (`RF`)

- `-recon`  
  Perform software-level reconnaissance to detect platform, language, and tech stack

- `-estimate`  
  Estimate code review effort (Beta feature)

---

## 🔍 Example Usage

### 📌 Platform-Specific Scanning
```bash
python3 dakshscra.py -r php -t /path/to/project
```

### 📌 Multi-Platform Scanning
```bash
python3 dakshscra.py -r php,java,cpp -t /path/to/project
```

### 📌 Smart Auto-Detection of Platforms and Rules
```bash
python3 dakshscra.py -r auto -t /path/to/project
```

### 📌 Override Filetype Detection
```bash
python3 dakshscra.py -r php -f dotnet -t /path/to/project
```

### 📌 Recon + Scan
```bash
python3 dakshscra.py -recon -r java -t /path/to/project
```

### 📌 Recon Only
```bash
python3 dakshscra.py -recon -t /path/to/project
```

### 📌 Effort Estimation (Beta)
```bash
python3 dakshscra.py -estimate -t /path/to/project
```

> 💡 Ensure you're using the correct Python environment (e.g., a virtualenv or Python 3+)

---

## 📊 Reports

The tool generates comprehensive reports in **HTML**, **PDF**, and **TEXT** formats.

### 🔒 Vulnerability Scanning Reports

| Format | Path |
|--------|------|
| **HTML** | `DakshSCRA/reports/html/report.html` |
| **PDF** | `DakshSCRA/reports/pdf/report.pdf` |
| **Raw Text** - Identified Patterns | `DakshSCRA/reports/text/areas_of_interest.txt` |
| **Raw Text** - File Paths (AoI) | `DakshSCRA/reports/text/filepaths_aoi.txt` |
| **Raw Text** - All Project Files | `DakshSCRA/runtime/filepaths.txt` |

---

### 🕵️ Reconnaissance Report

| Format | Path |
|--------|------|
| **TEXT** | `DakshSCRA/reports/text/recon.txt` |

> 📌 *Future versions will integrate recon data into HTML/PDF reports for better visual context.*

---

### 📈 Code Review Effort Estimation Report

| Format | Path |
|--------|------|
| **HTML** | `DakshSCRA/reports/html/estimation.html` |

> ⚠️ *This feature is in **beta**. The estimation formula is evolving and will be refined in future versions. PDF format support is planned.*