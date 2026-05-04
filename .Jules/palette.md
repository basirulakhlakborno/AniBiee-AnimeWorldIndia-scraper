
## 2024-05-04 - Preventing Dead-End Error Pages
**Learning:** Error pages without clear navigation paths leave users stranded, especially when accessing APIs directly. Secondary UI actions on dark backgrounds benefit from glassmorphism for consistency.
**Action:** Always provide explicit "Return to Homepage" links on error pages. Use `rgba(255, 255, 255, 0.1)` with backdrop blur, vertical translate on hover, and clear `:focus-visible` outlines for interactive elements on dark themes.
