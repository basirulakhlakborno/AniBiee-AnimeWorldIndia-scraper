## 2024-05-24 - Dead-end User Flows on Error Pages
**Learning:** Error pages (403, 404) without explicit navigation options create dead-end user flows, causing frustration and forcing users to rely on browser navigation to escape.
**Action:** Always provide an explicit "Return to Homepage" (or similar) interaction path on error pages. Apply consistent secondary action styling (like glassmorphism on dark backgrounds) and ensure proper accessibility constraints (like `aria-hidden` on icons and `:focus-visible` outlines).
