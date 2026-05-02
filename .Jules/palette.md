
## 2026-05-02 - [Clear Recovery Paths on Error Pages]
**Learning:** Dead-end error pages (like 404 and 403) significantly increase user frustration. Also, secondary UI actions on dark backgrounds require careful styling (like glassmorphism) and explicitly visible focus outlines for accessibility.
**Action:** Always provide an explicit 'Return to Homepage' interaction path on error pages. Use existing glassmorphism styles and explicit `outline: 2px solid #ffffff; outline-offset: 2px;` for `:focus-visible` states on dark backgrounds.
