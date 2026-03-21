## 2024-03-24 - explicit Navigation and Accessibility on Error Pages
**Learning:** Error pages (403, 404) on dark themes can lead to dead-end user flows if explicit navigation links (like 'Return to Homepage') are missing. Also, standard button focus states are often invisible on dark backgrounds without an explicit outline.
**Action:** Always provide an explicit way out of error states. For interactive elements on dark backgrounds, use `outline: 2px solid #ffffff; outline-offset: 2px;` to ensure keyboard navigation is visible and accessible.
