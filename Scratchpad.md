### Regex instructions for dealing with display sidebar issue

**Find:** `^(---\s*\nTitle:\s*.*\n)`
**Replace:** `$1displayed_sidebar: docSidebar\n`

---

### Netlify .toml for MKDocs Insiders
```
[build]
    command = "pip install git+https://${GH_TOKEN}@github.com/squidfunk/mkdocs-material-insiders.git && mkdocs build"
    publish = "site"
```