# Worklog

## 2026-05-26 — Mobile responsiveness pass on `Homepage.html`

Added a consolidated mobile/touch CSS block at the end of the `<style>` section (`Homepage.html:497-573`). No existing rules were modified; all changes are additive overrides.

### Fixes

- **Dynamic viewport units** — switched `.app` and `.panel` to `100dvh` so iOS Safari's collapsing address bar no longer crops the sticky identity panel.
- **Touch / coarse-pointer devices** — gated the custom cursor behind `@media (hover: none), (pointer: coarse)`:
  - Restored the native cursor on `body`, `.theme-btn`, `.ls-row`.
  - Hid `.cursor-block` and `.cursor-ring` from page load (previously only hidden after the first `touchstart`, which caused a brief invisible-cursor state).
- **≤720px breakpoint**:
  - Bumped base font from 13.5px → 14px for legibility.
  - Topbar tightened: hid uptime + net indicators, truncated the shell path with ellipsis, left only the clock on the right.
  - `.section-head` allowed to wrap; the right-aligned `.section-meta` (e.g. "8 items · sorted by recency") hidden as decorative.
  - **Projects table reflow**: hid the header row, dropped the `perms` column, reorganized each row into a 2-column grid with named areas — name + status on row 1, description spanning row 2, updated-date on row 3. No more horizontal overflow.
- **≤600px breakpoint**:
  - Reduced panel and stream padding.
  - `.name` 44px → 36px, `.ascii` 9.5px → 8.5px, `.tagline` 18px → 16px.
  - `.post` rows reflowed: date + read-time on top row, title spans below.
  - Tightened `.book` and `.stack-row` column widths.
  - Footer allowed to wrap.
- **≤420px breakpoint**:
  - `.name` → 30px, `.ascii` → 7.5px.
  - Topbar font shrunk; traffic-light dots hidden.
  - `.meta-row` label column narrowed (78px → 70px).
  - Further reduced panel + stream padding for very narrow phones.

### Files changed

- `Homepage.html` — added ~77 lines of responsive CSS before `</style>`.
