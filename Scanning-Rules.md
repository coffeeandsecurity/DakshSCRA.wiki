## Extending Scanning Rules for New Programming Platforms
DakshSCRA is designed to be easily extended to support any programming language without requiring changes to the source code. To add support for new languages, you simply need to create rules for the desired programming language.

**Steps to Extend and Write New Rules**
Add the Rule Configuration Path:

### Edit the rules/scanning/rulesconfig.xml file.
Include the path to your new rule file in this configuration file.
Create the Scanning Rule File:

### Navigate to rules/scanning/platform/.
Create a new directory for your platform, named after the platform (e.g., go for Go language).
Inside the new directory, create an XML file named after the platform (e.g., go.xml for Go rules).
Define your scanning rules within this XML file.

Example Directory Structure
* rules/scanning/rulesconfig.xml - Include the path to the rule file
* rules/scanning/platform/[platform-name]/[platform-name].xml - The scanning rule file specific to a platform

### Running DakshSCRA with new scanning rules
To use the tool with your new rules, run the following command:
`python dakshscra.py -r [platform] -t [target-dir]`

For example, to scan using Go rules:
`python dakshscra.py -r go -t [target-dir]`

### Current Development Focus
Currently, design changes are underway to make DakshSCRA more versatile. Adding support for new languages is temporarily deprioritized, but more rules for various platforms will be included soon.

### Contributing Rules
Feel free to extend DakshSCRA with new rules and check back for updates. If difficulties arise when writing specific rules or if there are requests for certain areas to be covered, propose them via Github issues. Efforts will be made to allocate time to write or update those rules.

Stay tuned for future updates and enhancements!



