## 2024-05-15 - Return to Homepage Button on Error Pages
**Learning:** Static error pages (like 403 and 404) in this application lack obvious fallback navigation out of the box, leading to dead-end flows. Utilizing the existing glassmorphism styling creates consistent secondary actions that blend well with the dark theme.
**Action:** Always ensure that static error pages have at least one explicit interaction path (like a return home button) with a clear `:focus-visible` outline for keyboard users.
