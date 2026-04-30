
## 2024-06-13 - [Truncated File Reads in HTML]
**Learning:** Exceptionally long lines (e.g. minified CSS or long SVG strings) can cause file reads to be truncated before the actual HTML body is loaded, leading to inaccurate assumptions during planning.
**Action:** Use targeted commands like `sed -n '/<body>/,/<\/body>/p' file.html` to specifically pull out relevant HTML blocks and confirm the structure rather than relying strictly on `read_file`.
