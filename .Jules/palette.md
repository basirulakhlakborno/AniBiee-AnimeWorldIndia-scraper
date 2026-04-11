## 2024-11-13 - Add return to homepage link on error pages
**Learning:** Error pages without explicit navigation paths create dead-end user flows, leading to poor user experience. Icons used purely for decoration must have `aria-hidden="true"` to prevent screen readers from announcing unnecessary or confusing information.
**Action:** Always ensure error states and empty states have actionable recovery paths (like returning to home). Ensure decorative icons have appropriate accessibility attributes.
