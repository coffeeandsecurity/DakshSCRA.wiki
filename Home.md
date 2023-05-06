Daksh SCRA (Source Code Review Assist) is an open source tool designed to help with manual source code reviews by providing various information about the code base and identifying potential vulnerabilities. Unlike traditional code review tools, Daksh SCRA aims to assist a code reviewer in tedious manual tasks to confirm findings and be precise with the review. Although there are automated code review tools available, none of them offer a code base reconnaissance or provide useful insights to a code reviewer. 

Daksh SCRA attempts to identify following key areas to aid the code review process.

* Technology / Platforms Used
* Functionalities
* Use Cases
* Point of interests (vulnerable patterns)
* Libraries Used and many more useful information

A typical code review tool has a database of vulnerable patterns to scan for in the code, but often generates a high number of false positives depending on the tool’s maturity. Filtering out false positives requires an experienced code reviewer or security-aware developer. In contrast, DakshSCRA is a reconnaissance tool designed to provide useful insights to code reviewers about the target code base, including identifying vulnerable patterns. Although still in its early stages, Daksh SCRA supports multiple languages/platforms and will include additional features with future releases.