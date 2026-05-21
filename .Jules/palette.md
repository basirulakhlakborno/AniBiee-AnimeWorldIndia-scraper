## 2024-05-21 - Accessible Actions on Static Error Pages
**Learning:** Static error pages (like 403/404) often lack interactive escape routes and semantic landmarks. Without clear return paths and appropriate focus indicators, users may encounter dead-ends, confusing keyboard navigation.
**Action:** Always wrap primary page content in a `<main>` landmark and ensure error pages include an explicit return path (like a "Return to Homepage" link) styled with clear, accessible `:focus-visible` states to support keyboard users.
