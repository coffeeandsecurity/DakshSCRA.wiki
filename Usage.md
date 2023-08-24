# HOWTO
Daksh SCRA is designed for software code analysis. It provides various options for scanning, rule-based pattern matching, and generating reports. This guide will walk you through the steps to use the tool effectively.

## Prerequisites
- Python (version 3.x recommended)

## Usage
- TBD

## Command Line Arguments

The script accepts several command line arguments to customize the scan. Here are the available options:

- `-r <rule_file>`: Specify the platform-specific rule name.
- `-f <file_types>`: Specify file types to scan.
- `-v`: Increase verbosity level (use `-v`, `-vv`, or `-vvv`).
- `-t <target_dir>`: Specify the target directory path for scanning.
- `-l <rules_filetypes>`: List rules (`R`) or rules and file types (`RF`).
- `-recon`: Detect platform, framework, and programming language used.
- `-estimate`: Estimate efforts required for code review.

## Examples

- To perform a reconnaissance scan: `python dakshsca.py -t /path_to_target_dir -recon`

- To perform a scan with specific rule and file types: `python dakshsca.py -r dotnet -f dotnet -t /path_to_target_dir`

- To estimate efforts for code review: `python dakshsca.py -r dotnet -t /path_to_target_dir -estimate`

- For more examples and options, use: `python dakshsca.py --help`