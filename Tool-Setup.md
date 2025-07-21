# 🛠️ Prerequisites

- **Python 3.8+** (minimum supported: 3.6)
- Required Python packages listed in `requirements.txt`
- **Playwright and Chromium** (used for HTML to PDF generation)



# ⚙️ Setting Up the Environment

To avoid dependency conflicts and maintain portability, it is recommended to use a **Python virtual environment**.



## ✅ Step 1: One-Step Setup (Recommended)

Use the included `setup_env.py` script to automatically set up everything:

```
python setup_env.py
```

This will:

- Create a virtual environment in `venv/`
- Activate the environment
- Install required Python packages
- Install Playwright and Chromium (needed for PDF generation)



## 🔧 Step 2: Manual Setup (Alternative)

### 2A. Create and Activate a Virtual Environment

#### Using `venv` (built-in module)

```
# Create virtual environment
python3 -m venv venv

# Activate on macOS/Linux
source venv/bin/activate

# Activate on Windows
.\venv\Scripts\activate
```

#### Using `virtualenv` (optional, for multiple Python versions)

```
# Install virtualenv
pip install virtualenv

# Create virtual environment with specific Python version
virtualenv -p python3 venv

# Activate on macOS/Linux
source venv/bin/activate

# Activate on Windows
.\venv\Scripts\activate
```

> After activation, your terminal should look like:
> ```
> (venv) $
> ```



### 2B. Install Python Dependencies

```
pip install -r requirements.txt
```



### 2C. Install Playwright and Chromium

```
pip install playwright
playwright install chromium
```



## 📄 PDF Rendering Note

**DakshSCRA now uses [Playwright](https://playwright.dev/python/) instead of WeasyPrint** for HTML to PDF export due to:

- Frequent rendering issues and crashes with large reports in WeasyPrint
- Limited support for modern HTML/CSS features

**Benefits of Playwright-based PDF Export:**

- Supports large HTML files (e.g., 70MB+) more reliably
- Handles modern HTML/CSS/JS rendering accurately
- Generates **smaller** and more visually accurate PDFs



## 🎯 Next Step

Once your environment is ready, proceed to the [Tool Usage Guide](https://github.com/coffeeandsecurity/DakshSCRA/wiki/Tool-Usage) for available options and example commands.
