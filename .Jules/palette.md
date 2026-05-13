## 2024-05-24 - Explicit Return Paths on Error Pages
**Learning:** Static error pages (like 404/403) without explicit return links create dead-end user flows, particularly for users navigating via keyboard or screen readers who may not immediately think to use browser back buttons or modify the URL.
**Action:** Always provide an explicit "Return to Homepage" interaction path on error pages, styled with accessible focus states (`:focus-visible` with a high contrast outline) and appropriate interactive cues (hover transitions).
