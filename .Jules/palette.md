## 2024-06-11 - Add interaction paths and focus states to error pages
**Learning:** Error pages without clear navigation options create dead-end user flows, and elements on dark backgrounds require explicit `:focus-visible` styling (`outline: 2px solid #ffffff; outline-offset: 2px;`) to ensure keyboard accessibility.
**Action:** Always include a 'Return to Homepage' link on 404/403 pages and explicitly define `:focus-visible` states for interactive elements on dark themes.
