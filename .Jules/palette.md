
## 2026-04-10 - Clear Navigation on Error Pages
**Learning:** Dead-end error pages (like 403 or 404) without explicit return links cause user frustration. Interactive elements on dark backgrounds should use glassmorphism (rgba backgrounds with backdrop-filter) to match styling, and explicitly define `:focus-visible` outlines for accessibility.
**Action:** Always provide an explicit "Return to Homepage" link on static error pages. Follow the glassmorphism design pattern for buttons on dark backgrounds and ensure keyboard navigability with proper focus states.
