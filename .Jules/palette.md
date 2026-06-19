## 2025-02-24 - Prevent dead-end user flows on error pages
**Learning:** Error pages should always include explicit fallback interaction paths (e.g., 'Return to Homepage') to prevent dead-end flows. The glassmorphism `.home-button` component paired with `:focus-visible` ensures accessibility without disrupting the aesthetic.
**Action:** Ensure all newly created static error pages provide an immediate call-to-action allowing users to safely navigate back.
