## 2025-01-29 - Error Page Flow and Semantic Landmarks
**Learning:** Dead-end error pages without explicit return paths significantly disrupt user navigation, especially in custom UI patterns. Furthermore, missing `<main>` semantic landmarks reduce accessibility for screen readers.
**Action:** Always provide an explicit "Return to Homepage" action on error states and ensure primary content is wrapped in `<main>` tags for semantic structure.
