# Scanning Rules

This page explains how to add new rule families and maintain existing rules.

## Rule Registry

Primary registry file:

- `rules/scanning/rulesconfig.xml`

Each `<rule>` entry in this file points to a platform or framework rule file.

## Rule File Locations

Rule files live under:

- `rules/scanning/platform/`

Examples:

- `rules/scanning/platform/php/php.xml`
- `rules/scanning/platform/java/java.xml`
- `rules/scanning/platform/python/python.xml`

## Add a New Platform Rule Family

1. Create folder under `rules/scanning/platform/<platform>/`
2. Add `<platform>.xml` rule file
3. Register this file in `rules/scanning/rulesconfig.xml`
4. Validate by running `dakshscra.py -l R`
5. Run test scan with `dakshscra.py -r <platform> -t <target>`

## Rule Entry Components

Typical XML rule entries include:

- Category
- Pattern (`regex`)
- Rule description
- Vulnerability context
- Developer guidance
- Reviewer guidance
- File type targeting

## RDL Support

DakshSCRA supports optional `<rdl>` in rules for conditional checks beyond direct regex matches.

Minimal example:

```xml
<rule>
  <name>Conditional SQLi Check</name>
  <regex><![CDATA[(?i)\\b(?:mysql_query|mysqli_query|->query)\\s*\\(]]></regex>
  <rdl><![CDATA[[FLAG:\$_(GET|POST|REQUEST|COOKIE)][IF(MISSING:\b(?:prepare|bindParam|bindValue|PDO::prepare)\b)]]></rdl>
  <rule_desc>Potential SQL query execution with direct input sources.</rule_desc>
</rule>
```

## Rule Development Recommendations

- Keep rule intent narrow and testable
- Add clear reviewer notes that indicate validation steps
- Avoid high-noise patterns unless they deliver clear triage value
- Reuse category naming across platforms for consistency

## Contribution Guidelines

- Validate rules on sample vulnerable and non-vulnerable snippets
- Keep regex performance in mind for large codebases
- Submit incremental updates for easier review

More rule-writing examples and detailed articles are available at https://dakshlabs.com/#docs.
