# 🛠️ Prerequisites

- **Python 3.6+** (minimum 3.3, but 3.6+ recommended)
- Required Python packages listed in `requirements.txt`

---

# ⚙️ Setting Up the Environment

To avoid dependency conflicts and maintain portability, it's recommended to use a **Python virtual environment**.

---

## ✅ Step 1: Create and Activate a Virtual Environment

### Using `venv` (Built-in Module — Recommended)

```bash
# Create a virtual environment
python3 -m venv venv

# Activate on macOS/Linux
source venv/bin/activate

# OR activate on Windows
.env\Scriptsctivate
```

---

### Using `virtualenv` (Optional for Multi-Version Management)

```bash
# Install virtualenv if not already installed
pip install virtualenv

# Create virtual environment using a specific Python version
virtualenv -p python3 venv

# Activate on macOS/Linux
source venv/bin/activate

# OR activate on Windows
.env\Scriptsctivate
```

> After activation, your terminal prompt should look like:
> ```bash
> (venv) $
> ```

---

## ✅ Step 2: Install Dependencies

Ensure the virtual environment is activated, then run:

```bash
pip install -r requirements.txt
```

---

## 🎯 Next Step

Once the environment is ready and dependencies are installed, proceed to the [Tool Usage Guide](https://github.com/coffeeandsecurity/DakshSCRA/wiki/Tool-Usage) for available options and commands.

---
