## 2025-02-14 - Prevent Dead-End User Flows on Error Pages
**Learning:** The 403 and 404 error pages were missing an explicit call-to-action to navigate back to the main application, potentially trapping users in dead-end flows. The pages had a `.home-button` class defined but it was completely unused in the HTML structure.
**Action:** Ensure error pages always provide an accessible "Return to Homepage" button with proper focus-visible states and clear interaction paths.
