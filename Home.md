**Daksh SCRA (Source Code Review Assist)** is an open source tool to assist with the source code review. Unlike a traditional code review tool, this tool aims to provide necessary help to a manual code reviewer in gathering various information about the code base and identifying the areas of interests to review and confirm a potential vulnerability. Regardless of whether a code reviewer uses automated code review tools, there are still several tedious tasks a code reviewer would perform, mostly manual to confirm findings and be precise with the code review. 

While there are several automated code review tools available but none of them have a provision to perform a reconnaissance of the code base and provide the code reviewer with relevant useful insights. A vast majority of the cases, a code reviewer still has to dig for relevant information to confirm findings or to be precise with the code review. 
* Technology / Platforms Used
* Functionalities
* Use Cases
* Point of interests (vulnerable patterns)
* Libraries Used and many more useful information

A typical code review tool looks for vulnerable patterns and has a database of vulnerable patterns to look for in the code. However, depending upon the maturity of the tool, most of these tools have reports relatively high percentage of false positives. Which requires a seasoned code reviewer or a security aware developer to filter out false positives.

While DakshSCRA can identify vulnerable patterns but it is designed to be a reconnaissance tool for code reviewers to gain maximum useful insights about the target code base, which would help with precise code review.

Daksh SCRA is currently at its infancy stage but still in a usable form to assist with code review. It supports a wide range of languages/platforms. As the tool development is in progress, relevant features will be included with every new release. 