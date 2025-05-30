# 📌 Extending Scanning Rules in DakshSCRA

**DakshSCRA** is designed to be modular and easily extensible. Adding support for a new programming language or platform requires no changes to the core engine. Instead, it only involves creating structured XML-based rule files and updating the rule configuration registry.

---

## 🧩 Steps to Add a New Platform or Language

### Step 1: Register the Rule File
Update the rule configuration file:

- **File Path:** `rules/scanning/rulesconfig.xml`
- **Action:** Add a new `<rule>` entry pointing to the desired platform-specific rule file.

### Step 2: Create the Rule File
- Navigate to: `rules/scanning/platform/`
- Create a subdirectory named after the platform (e.g., `go/`, `ruby/`)
- Inside the directory, create a rule file using the same name as the platform (e.g., `go.xml`)

Rules should follow the existing XML schema that includes categories, patterns (regex), severities, file associations, and remediation notes.

---

## 📁 Example Directory Structure

```bash
rules/
└── scanning/
    ├── rulesconfig.xml                 # Main configuration file to register rules
    └── platform/
        ├── php/php.xml
        ├── java/java.xml
        ├── go/go.xml                   # Example: New platform rule added here
```

---

## ▶️ Running with Custom Rules

Once the rule file is added and configured, scanning can be initiated as follows:

```bash
python dakshscra.py -r go -t /path/to/codebase
```

For scanning multiple platforms:

```bash
python dakshscra.py -r php,go,java -t /path/to/project
```

Or use the **auto-detection** feature:

```bash
python dakshscra.py -r auto -t /path/to/project
```

---

## 🛠 Rule Structure and Format

Each rule XML entry typically includes:

- `Category`: Logical grouping (e.g., Input Validation, Cryptographic Issues)
- `Pattern`: Regex-based detection criteria
- `Description`: Brief explanation of the issue
- `Remediation`: Suggested mitigation
- `FileTypes`: Target file extensions

Refer to examples in:

- `rules/scanning/platform/php/php.xml`
- `rules/scanning/platform/java/java.xml`

---

## 🤝 Contributing Scanning Rules

Community contributions are welcome. Suggestions for new platforms or rule categories can be proposed via [GitHub Issues](https://github.com/YourRepoHere/issues) or pull requests.

Submissions focused on underrepresented platforms, unique vulnerability categories, or real-world insecure patterns will help expand DakshSCRA’s effectiveness and coverage.

---

## 🚧 Current Development Priorities

Recent development efforts are focused on:

- Improving report structure and visual clarity (especially PDF)
- Enhancing auto-detection logic for filetypes and platform inference
- Refining effort estimation modules
- Increasing rule coverage for supported platforms

While expanding into new platforms is currently secondary, new rules for existing platforms are actively being added in upcoming releases.

---

## 📣 What’s Next

Planned enhancements in future versions include:

- A **rule writing assistant utility** for guided rule creation
- YAML-based rule support (optional)
- Centralized documentation of all rules with example matches

---

*Updated on: May 30, 2025*
