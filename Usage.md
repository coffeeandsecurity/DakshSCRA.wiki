# HOWTO

## Pre-requisites
- Python (version 3.x recommended) and all the libraries listed in requirements.txt

## Setting up environment to run this tool

#### 1. Setup a virtual environment
	$ pip install virtualenv

	$ virtualenv -p python3 {name-of-virtual-env}  		// Create a virtualenv
	Example: virtualenv -p python3 venv

	$ source {name-of-virtual-env}/bin/activate 		// To activate virtual environment you just created
	Example: source venv/bin/activate

After running the activate command you should see the name of your virtual env at the beginning of your terminal like this:
	(venv) $ 

#### 2. Ensure all required libraries are installed within the virtual environment
You must run the below command after activating the virtual environment as mentioned in the previous steps.

	pip install -r requirements.txt

Once the above step successfully installs all the required libraries, refer to the following tool usage commands to run the tool.

## Tool Usage

$ python3 dakshscra.py -h		// To view avaialble options and arguments

	usage: dakshscra.py [-h] [-r RULE_FILE] [-f FILE_TYPES] [-v] [-t TARGET_DIR] [-l {R,RF}] [-recon] [-estimate]

	options:
	-h, --help            show this help message and exit
	-r RULE_FILE          Specify platform specific rule name
	-f FILE_TYPES         Specify file types to scan
	-v                    Specify verbosity level {'-v', '-vv', '-vvv'}
	-t TARGET_DIR         Specify target directory path
	-l {R,RF}, --list {R,RF}
							List rules [R] OR rules and filetypes [RF]
	-recon                Detects platform, framework and programming language used
	-estimate             Estimate efforts required for code review

## Command Line Arguments

The script accepts several command line arguments to customize the scan. Here are the available options:

- `-r <rule_file>`: Specify the platform-specific rule name.
- `-f <file_types>`: Specify file types to scan.
- `-v`: Increase verbosity level (use `-v`, `-vv`, or `-vvv`).
- `-t <target_dir>`: Specify the target directory path for scanning.
- `-l <rules_filetypes>`: List rules (`R`) or rules and file types (`RF`).
- `-recon`: Detect platform, framework, and programming language used.
- `-estimate`: Estimate efforts required for code review.



### Example Usage
$ python3 dakshscra.py		// To view tool usage along with examples

	Examples:
	# '-f' is optional. If not specified, it will default to the corresponding filetypes of the selected rule.
	dakshsca.py -r php -t /source_dir_path

	# To override default settings, other filetypes can be specified with '-f' option.
	dakshsca.py -r php -f dotnet -t /path_to_source_dir
	dakshsca.py -r php -f custom -t /path_to_source_dir

	# Perform reconnaissance and rule based scanning if '-recon' used with '-r' option.
	dakshsca.py  -recon -r php -t /path_to_source_dir

	# Perform only reconnaissance if '-recon' used without the '-r' option.
	dakshsca.py  -recon -t /path_to_source_dir

	# Verbosity: '-v' is default, '-vvv' will display all rules check within each rule category.
	dakshsca.py -r php -vv -t /path_to_source_dir


	Supported RULE_FILE: 	dotnet, java, php, javascript
	Supported FILE_TYPES:	dotnet, php, java, custom, allfiles


## Reports
The tool generates reports in three formats: HTML, PDF, and TEXT. Although the HTML and PDF reports are still being improved, they are currently in a reasonably good state. With each subsequent iteration, these reports will continue to be refined and improved even further.

### Vulnerability Scanning Report
###### HTML Report:
* DakshSCRA/reports/html/report.html	
###### PDF Report:
* DakshSCRA/reports/html/report.pdf
###### RAW TEXT Based Reports: 	
* Areas of Interest - Identified Patterns : 	DakshSCRA/reports/text/areas_of_interest.txt
* Areas of Interest - Project Files: 	DakshSCRA/reports/text/filepaths_aoi.txt
* Identified Project Files:		DakshSCRA/runtime/filepaths.txt	

### Reconnaissance (Recon) Report
* Reconnaissance Summary: /reports/text/recon.txt

Note: Currently, the reconnaissance report is created in a text format. However, in upcoming releases, the plan is to incorporate it into the vulnerability scanning report, which will be available in both HTML and PDF formats.


### Code Review Effort Estimation Report
* Effort estimation report: /reports/html/estimation.html

Note: At present, the effort estimation for the source code review is in its early stages. It is considered experimental and will be developed and refined through several iterations. Improvements will be made over multiple releases, as the formula and the concept are new and require time to be honed to achieve accuracy or reasonable estimation.

Currently, the report is generated in HTML format. However, in future releases, there are plans to also provide it in PDF format.

