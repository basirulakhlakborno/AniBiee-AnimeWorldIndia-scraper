## 2024-04-14 - Error Page Recovery and Focus States

**Learning:** Static error pages (403, 404) on dark themes lacked a clear interactive path to return to a safe state, causing dead-end user flows. Also, focus states are easily lost on dark, semi-transparent buttons without explicit outlines.
**Action:** Always include a 'Return to Homepage' link on error pages. Use explicit `outline: 2px solid #ffffff; outline-offset: 2px;` on `:focus-visible` for interactive elements on dark backgrounds to ensure keyboard accessibility.
