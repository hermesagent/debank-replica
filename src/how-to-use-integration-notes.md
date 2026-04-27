# How to Use Modal — Integration Notes for Developer

## What this file is
`how-to-use-modal.html` is a self-contained HTML/CSS/JS block that provides
the complete "How to Use" in-page help system.  It has zero external
dependencies and is ready to paste directly into `index.html`.

---

## How to integrate into index.html

### Step 1 — Copy the `<style>` block
Paste everything between `<style>` and `</style>` into your main
`<style>` section (or keep it as a second `<style>` tag in `<head>`).

### Step 2 — Copy the HTML (button + modal)
Paste everything from `<!-- HELP TRIGGER BUTTON -->` down to
`<!-- /help-modal -->` just before the closing `</body>` tag.

### Step 3 — Copy the `<script>` block
Paste everything between `<script>` and `</script>` into your main script
section.  It wraps itself in an IIFE so there are no global-name conflicts.

---

## Hook up the persistent footer / info icon

The script listens for any element with a `data-open-help` attribute and
opens the modal when clicked.  Add this anywhere in the page:

```html
<a href="#" data-open-help>How to Use</a>
<!-- or -->
<button data-open-help aria-label="Open help guide">ⓘ</button>
```

Recommended placement: the sticky tab bar footer on mobile and the top-nav
on desktop.

---

## First-run hero section (above search bar)

For first-time visitors (no `localStorage` history), show this inline blurb
above the search bar — it keeps the onboarding requirement without forcing
the modal open:

```html
<section class="hero-help" aria-label="About this tool" id="heroHelp">
  <h2 class="hero-help__title">Your DeFi Portfolio, at a Glance</h2>
  <p class="hero-help__body">
    Paste any wallet address or <code>.eth</code> name below to see net worth,
    DeFi positions, risk scores, and recent transactions — across 6 chains,
    instantly.  No sign-in.  No signature required.
    <button data-open-help class="hero-help__link">Learn how it works →</button>
  </p>
</section>
```

Hide `#heroHelp` after a wallet is successfully loaded:
```js
document.getElementById('heroHelp')?.remove();
```

---

## Inline tooltips for jargon terms

The UX spec requires `?` tooltip icons next to terms like "Health Factor",
"Liquidation Distance", "Unlimited Approval", and "Oracle Risk".
Wire them to the relevant accordion section by opening the modal with the
correct section pre-expanded:

```js
// Example: open modal with section 3 (Risk Scores) already open
function openHelpAtSection(sectionId) {
  const modal = document.getElementById('helpModal');
  const btn   = document.getElementById(sectionId + '-btn');
  const body  = document.getElementById(sectionId);
  modal.hidden = false;
  document.body.style.overflow = 'hidden';
  if (btn && body) {
    btn.setAttribute('aria-expanded', 'true');
    body.classList.remove('help-item-body--collapsed');
    btn.scrollIntoView({ block: 'nearest' });
  }
}

// Usage on a tooltip ? button:
// <button onclick="openHelpAtSection('help-s3')" aria-label="Learn about Risk Scores">?</button>
```

Section IDs:
| Section | ID |
|---|---|
| 1 — Entering an address | `help-s1` |
| 2 — What each panel shows | `help-s2` |
| 3 — Risk Surface scores | `help-s3` |
| 4 — Approval scanner | `help-s4` |
| 5 — Spam filtering | `help-s5` |

---

## Mobile tab bar position

The floating `?` FAB is positioned `bottom: 80px` to sit above a typical
48px mobile tab bar.  Adjust `--help-fab-bottom` if your tab bar height
differs:

```css
.help-fab { bottom: var(--help-fab-bottom, 80px); }
```

---

## Accessibility checklist (already implemented)

- [x] `role="dialog"`, `aria-modal="true"`, `aria-labelledby` on modal
- [x] Focus trapped inside modal while open
- [x] Focus returns to trigger button on close
- [x] Escape key closes modal
- [x] All accordion buttons have `aria-expanded` + `aria-controls`
- [x] Backdrop click closes modal
- [x] All interactive elements ≥ 44×44px touch target
- [x] Colour never sole indicator — all badges include text labels
- [x] WCAG AA contrast on dark surface (#1e293b background)
