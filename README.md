# Local Wiki Source

This folder contains markdown pages prepared for the GitHub wiki.

## Publish to GitHub Wiki

```bash
git clone https://github.com/coffeeandsecurity/DakshSCRA.wiki.git /tmp/DakshSCRA.wiki
cp -r exclude/wiki/*.md /tmp/DakshSCRA.wiki/
cd /tmp/DakshSCRA.wiki
git add .
git commit -m "Update wiki content"
git push
```

## Included Pages

- Home.md
- Tool-Setup.md
- Tool-Usage.md
- Reports-and-Outputs.md
- Scanning-Rules.md
- Configuration-Reference.md
- _Sidebar.md

Last updated: March 5, 2026
