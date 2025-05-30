DakshSCRA (Source Code Review Assist) is an open-source tool purpose-built to streamline manual source code reviews by offering actionable insights, automated reconnaissance, and vulnerability detection assistance. Unlike traditional static analysis tools that rely solely on signature-based rule matching, DakshSCRA empowers reviewers by highlighting areas of interest and providing contextual information across supported platforms and technologies.

# What Sets DakshSCRA Apart
Traditional SAST tools often generate a large volume of results, many of which can be false positives. Filtering through this noise requires deep expertise and time. DakshSCRA takes a different approach — it focuses on codebase understanding and intelligent guidance, giving reviewers the tools to make faster and more precise security decisions. 

Daksh SCRA attempts to identify following key areas to aid the code review process.

* Technology / Platforms Used
* Functionalities
* Use Cases
* Point of interests (vulnerable patterns)
* Libraries Used and many more useful information

A typical code review tool has a database of vulnerable patterns to scan for in the code, but often generates a high number of false positives depending on the tool’s maturity. Filtering out false positives requires an experienced code reviewer or security-aware developer. In contrast, DakshSCRA is a reconnaissance tool designed to provide useful insights to code reviewers about the target code base, including identifying vulnerable patterns. Although still in its early stages, Daksh SCRA supports multiple languages/platforms and will include additional features with future releases.

Key Features:
* **Automated Area of Interest Identification:**
Daksh SCRA automates the identification of areas of interest, both within source files and in file paths. This enables code reviewers to focus their investigation on relevant areas for a more efficient review.

* **Intelligent Technology Reconnaissance:**
By intelligently identifying the technologies utilized in the project, Daksh SCRA enables code reviewers to perform scans using appropriate rules. This ensures a targeted and effective review process.

* **Comprehensive Reporting with Guidance:**
Daksh SCRA generates reports that provide guidance for both developers and code reviewers. This comprehensive output aids in understanding and addressing potential vulnerabilities discovered during the review.

# Frequently Asked Questions (FAQs)

**Q: Does DakshSCRA rely solely on rule-based bug detection?**

A: No, Daksh SCRA stands out from traditional code review tools by employing a nuanced approach to identifying potential bugs. Instead of flagging everything that matches a specific rule pattern as a bug, the tool highlights points of interest that merit closer examination.

**Q: How does it identify bugs or security issues?**

A: The tool utilizes rules files for each supported platform to pinpoint areas requiring manual inspection. These rules files serve as guidelines for identifying potential bugs, rather than strict rules for flagging vulnerabilities.

**Q: Can you give an example?**

A: For instance, if the tool detects the use of $_GET in PHP code, it will flag it as a point of interest for manual inspection. This prompts reviewers to examine the code closely to confirm the presence of any bugs related to the use of $_GET.

**Q: How does this approach benefit code reviewers?**

A: It reduces noise and enhances focus. Instead of combing through the entire codebase, reviewers get a curated list of areas likely to contain bugs or security flaws.

**Q: Where can I find the findings and guidance?**

A: The generated reports include categorized findings, developer notes and reviewer checklists to assist in confirming or dismissing flagged patterns.