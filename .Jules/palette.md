## 2025-05-28 - Add explicit return path with glassmorphism to error pages
**Learning:** Error pages (403, 404) lacked an explicit return path, which is a key usability issue creating dead ends. Additionally, adding interactive elements requires attention to accessibility states like focus outlines.
**Action:** Always add an explicit return path on error pages. Apply consistent glassmorphism styles matching the dark background context. Use `outline: 2px solid #ffffff; outline-offset: 2px;` for `:focus-visible` to ensure keyboard accessibility.
