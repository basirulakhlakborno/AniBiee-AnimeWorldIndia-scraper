## 2025-05-25 - Dead-end Recovery Paths on Static Error Pages
**Learning:** Error pages without explicit navigation (like 403/404) trap users and disrupt their flow. Relying purely on browser back buttons is poor UX. Additionally, interactive elements on dark backgrounds must have high-contrast `:focus-visible` outlines (e.g., `outline: 2px solid #ffffff; outline-offset: 2px;`) to ensure keyboard accessibility.
**Action:** Always verify error pages have a clear, interactive return path to the application's root or previous logical step, employing distinct focus states on dark mode themes.
