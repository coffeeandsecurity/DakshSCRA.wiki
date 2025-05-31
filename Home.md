
# 🛡️ DakshSCRA - Source Code Review Assist

**DakshSCRA** (Source Code Review Assist) is an open-source tool designed to streamline manual source code reviews. It offers actionable insights, automated reconnaissance, and vulnerability detection guidance. Unlike traditional static analysis tools that rely solely on signature-based rule matching, DakshSCRA highlights **Areas of Interest** and presents rich contextual information across supported platforms and technologies.

---

## 🌟 What Sets DakshSCRA Apart

Traditional SAST tools often produce a flood of findings, many of which are false positives. These tools require time and expertise to filter. DakshSCRA takes a unique approach by focusing on codebase comprehension, technology detection and guidance-driven reviews. This gives reviewers the clarity to make faster and more precise decisions.

### 🔍 Key Areas Identified:
#### ✅ Code Scanning Functionality
- **Points of Interest (e.g., Potentially Vulnerable Patterns)**  
  Highlights suspicious or high-risk code constructs that require manual inspection based on platform-specific rule sets.

#### ✅ Reconnaissance Functionality
- **Technologies or Platforms Used**  
  Detects frameworks, languages, and platforms in the codebase to guide rule selection and scanning focus.

#### ✅ File Path Discovery Functionality
- **Functionalities Implemented**  
  Discovers and organizes code files that reflect key workflows or modules based on their paths and locations.

#### 🧩 In Progress / Upcoming Features
- **Use Cases and Business Logic Coverage**  
  Future capability to infer application logic flows and map associated security controls or gaps.

- **Third-party Libraries and Metadata**  
  Planned enhancement to extract library usage, versioning, and associated risks.

- **Other Relevant Contextual Information**  
  Will include indicators such as privilege boundaries, config files, authentication logic, or insecure integrations.

_Last updated: 31-May-2025_

While typical tools rely on broad vulnerability pattern matching, **DakshSCRA** enhances the code review process by delivering both architectural context and pointed patterns for manual validation.

---

## ✨ Key Features

🔍 **Automated Area of Interest Identification**  
Identifies code segments and file paths that warrant closer inspection. Enables reviewers to focus efforts on relevant sections of the codebase.

🧠 **Technology and Platform Detection**  
Detects platforms and technologies used in the project to apply the most appropriate rules automatically.

📦 **Multi-Platform Rule Support**  
Supports PHP, .NET, Java, JavaScript, Kotlin, Python, Go, C, C++, and Android.

📑 **Actionable Reports in Multiple Formats**  
Generates HTML, PDF, and Text reports. Includes rule hits, file tracebacks, developer tips, and reviewer notes.

📐 **Effort Estimation (Beta)**  
Estimates manual review efforts based on rule coverage, file counts, and platforms involved.

---

# ❓ Frequently Asked Questions (FAQs)

💬 **Q1: Does DakshSCRA rely solely on rule-based bug detection?**  
🟢 **A:** No. DakshSCRA highlights potential vulnerabilities as "Points of Interest" instead of raising strict rule violations. These are cues for deeper manual review.

💬 **Q2: How does it identify bugs or risky code?**  
🟢 **A:** Rules for each platform point to suspicious code patterns. These help reviewers quickly narrow down and validate possible security issues.

💬 **Q3: Can you give an example?**  
🟢 **A:** If DakshSCRA detects the use of `$_GET` in PHP, it flags it as a point of interest. Reviewers are prompted to check whether it's sanitized or misused.

💬 **Q4: How does this approach help reviewers?**  
🟢 **A:** It reduces noise and guides the reviewer toward real issues — speeding up the process and improving accuracy.

💬 **Q5: Where do I see these findings and notes?**  
🟢 **A:** In the reports. Findings are grouped by platform, each with developer and reviewer notes to assist validation.

---

📌 **Note:** DakshSCRA is under active development. More features and improved scanning logic are expected in future releases.
