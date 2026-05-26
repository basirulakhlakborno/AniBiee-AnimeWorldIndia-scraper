## 2025-05-26 - Prevent Dead-End Error Pages
**Learning:** Static error pages (like 403 and 404) without explicit navigation options create a dead-end user flow, reducing usability and accessibility.
**Action:** Always include a clearly styled, accessible "Return to Homepage" (or similar) interaction path in error states. For dark themes, glassmorphism (`rgba(255, 255, 255, 0.1)` with backdrop blur) and explicit `:focus-visible` outlines ensure consistent, accessible secondary UI actions.
