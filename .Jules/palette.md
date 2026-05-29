## 2025-02-12 - Prevent Dead-End Error Pages
**Learning:** Static error pages (403, 404) lacked navigation paths back to the main application, creating dead-end user flows. Secondary UI actions on dark backgrounds require consistent styling (glassmorphism) and explicit focus states for accessibility.
**Action:** Always provide explicit return/escape paths on error states. Use `rgba(255, 255, 255, 0.1)` with backdrop blur and `outline: 2px solid #ffffff; outline-offset: 2px;` for `:focus-visible` on secondary interactive elements over dark backgrounds.
