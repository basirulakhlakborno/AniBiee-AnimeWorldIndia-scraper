## 2026-04-13 - Error Pages UX
**Learning:** Static error pages (like 403 and 404) previously lacked explicit interactive escape routes, creating dead-end flows. The existing styling classes meant for buttons were unused.
**Action:** When inspecting statically served error pages, ensure they contain primary "Return to Homepage" calls to action. Leverage the glassmorphism design pattern (`backdrop-filter`) and explicit `:focus-visible` styling for consistency and keyboard accessibility across dark-themed secondary pages.
