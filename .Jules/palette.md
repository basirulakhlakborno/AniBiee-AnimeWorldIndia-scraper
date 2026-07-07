## 2024-05-18 - Error Page Escape Hatches and Focus States
**Learning:** Error pages (like 404 or 403) without explicit navigation can trap users. Furthermore, glassmorphic elements using a semi-transparent background require explicit, high-contrast `:focus-visible` styles to ensure keyboard accessibility.
**Action:** Always provide an actionable return path (e.g., 'Return to Homepage') on empty/error states and verify focus visibility on low-contrast or semi-transparent custom buttons.
