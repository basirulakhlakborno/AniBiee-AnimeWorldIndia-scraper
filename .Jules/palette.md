## 2024-05-24 - explicit return paths on error pages
**Learning:** Added explicit return paths on error pages to prevent dead-end user flows, and discovered that ensuring keyboard accessibility with `:focus-visible` is crucial for navigation on dark themes.
**Action:** Always include an explicit return interaction (like a home button) on all terminal states (like 404, 403 pages) using a glassmorphism style where appropriate, ensuring `:focus-visible` outline is visibly distinguishable.
