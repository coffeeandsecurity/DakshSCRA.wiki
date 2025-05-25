## Prerequisites
- Python (version 3.3+ recommended) and all the libraries listed in requirements.txt

## Setting up environment to run this tool

#### 1. Setup a virtual environment
	# Recommended Method (Using venv)
		python3 -m venv venv             # Create virtual environment
		source venv/bin/activate         # Activate on macOS/Linux
		# OR
		.\venv\Scripts\activate          # Activate on Windows

	# Alternative (If You Have Multiple Python Installations)
		pip install virtualenv           # Install virtualenv if not already installed

		virtualenv -p python3 venv       # Create virtualenv using specific Python version
		# Example:
		# virtualenv -p python3 venv

		source venv/bin/activate         # Activate on macOS/Linux
		# OR
		.\venv\Scripts\activate          # Activate on Windows

After running the activate command you should see the name of your virtual env at the beginning of your terminal like this:
	(venv) $ 

#### 2. Ensure all required libraries are installed within the virtual environment
You must run the below command after activating the virtual environment as mentioned in the previous steps.

	pip install -r requirements.txt

Once the above step successfully installs all the required libraries, refer to the tool usage section for the commands to run the tool.