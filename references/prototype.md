# HTML prototype

How to build an IKHLAS HTML prototype or Claude artifact: a clickable mockup in plain HTML and CSS. Use it to show a flow or a screen idea fast. Production code follows [nextjs.md](nextjs.md) or [flutter.md](flutter.md) instead.

## Rules

1. **Paste the token block below as-is** at the top of the page's `<style>`. Don't retype or rename variables.
2. **Variables only.** Every colour, space and radius comes from a `--ikh-*` variable. No raw hex, no magic px outside the block.
3. **Plain CSS and HTML.** No Tailwind, no build step, no framework. A small inline `<script>` is fine for state switching and opening sheets.
4. **DM Sans** from Google Fonts, Regular 400 and Medium 500 only.
5. **Flat:** no shadows, 1px Grey 200 borders, 50% black overlay behind sheets and dialogs.
6. **Real copy** from [sample-content.md](sample-content.md). Never lorem ipsum.
7. **States:** add a state switcher for default, loading, empty, offline and error ([patterns/states.md](patterns/states.md)).
8. **Motion** from [motion.md](motion.md): sheet in 250ms ease-out, out 200ms ease-in, overlay fade 200ms.
9. **Responsive:** check at 390, 768, 1024 and 1440. From 768 a bottom sheet becomes a centred dialog ([layout.md](layout.md#overlays-per-breakpoint)).
10. **No links to design files** in the page or its comments.

## Token block

```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500&display=swap" rel="stylesheet">
<style>
:root {
  /* Colour — keep in sync with colors.md "Next.js CSS variables" */
  --ikh-primary-teal: #007f7c;
  --ikh-darker-teal: #006260;
  --ikh-secondary-teal: #00b2a9;
  --ikh-teal-link-alt: #169d9a;
  --ikh-teal-surface: #f0f9f9;
  --ikh-teal-pressed-surface: #e1f3f2;
  --ikh-dark-gold: #d97f00;
  --ikh-gold-link: #956b00;
  --ikh-gold-surface: #faf8f2;
  --ikh-gold-icon-bg: #f4f0e5;
  --ikh-black: #212124;
  --ikh-white: #ffffff;
  --ikh-grey-800: #424242;
  --ikh-grey-700: #616161;
  --ikh-grey-600: #75767a;
  --ikh-grey-dark: #75767a;
  --ikh-grey-90: #4c4c50;
  --ikh-grey-light: #d9dbe0;
  --ikh-grey-300: #e0e0e0;
  --ikh-grey-200: #eaeaea;
  --ikh-grey-50: #f9f9f9;
  --ikh-grey-notice: #f8f8f8;
  --ikh-field-disabled-text: #c5c9d0;
  --ikh-red: #dc3224;
  --ikh-green: #067e41;
  --ikh-badge-red: #fb7268;
  --ikh-focus-purple: #4b4fa6;
  --ikh-info-blue: #2f73d2;
  --ikh-info-blue-text: #2765bd;
  --ikh-info-blue-bg: #eaf1fb;
  --ikh-notice-info-border: #b4d0f4;
  --ikh-notice-error-bg: #feecea;
  --ikh-notice-error-border: #fcaaa3;
  --ikh-notice-warning-bg: #fff4e5;
  --ikh-notice-warning-border: #ffd199;
  --ikh-overlay: rgba(0, 0, 0, 0.5);
  --ikh-snackbar-bg: #212124;
  --ikh-snackbar-action: #67c1bf;
  --ikh-toast-bg: #e5e5e5;
  --ikh-toast-text: #636363;

  /* Spacing — no space10 */
  --ikh-space-2: 2px;   --ikh-space-4: 4px;   --ikh-space-8: 8px;
  --ikh-space-12: 12px; --ikh-space-16: 16px; --ikh-space-24: 24px;
  --ikh-space-32: 32px; --ikh-space-40: 40px; --ikh-space-48: 48px;
  --ikh-space-60: 60px; --ikh-space-64: 64px; --ikh-space-80: 80px;

  /* Radius */
  --ikh-radius-sm: 4px;
  --ikh-radius-md: 12px;
  --ikh-radius-pill: 24px;
  --ikh-radius-full: 9999px;

  /* Font and motion */
  --ikh-font: "DM Sans", system-ui, sans-serif;
  --ikh-ease-out: cubic-bezier(0, 0, 0.2, 1);
  --ikh-ease-in: cubic-bezier(0.4, 0, 1, 1);
}

*, *::before, *::after { box-sizing: border-box; }
body { margin: 0; font-family: var(--ikh-font); color: var(--ikh-black); background: var(--ikh-grey-50); }
h1, h2, h3, h4, p { margin: 0; }
button { font-family: inherit; }

/* Type scale — typography.md */
.ikh-h1 { font: 500 32px/42px var(--ikh-font); }
.ikh-h2 { font: 500 24px/32px var(--ikh-font); }
.ikh-h3 { font: 500 20px/28px var(--ikh-font); }
.ikh-h4 { font: 500 18px/25px var(--ikh-font); }
.ikh-body { font: 400 16px/24px var(--ikh-font); }
.ikh-body-medium { font: 500 16px/24px var(--ikh-font); }
.ikh-sub { font: 400 14px/21px var(--ikh-font); }
.ikh-sub-medium { font: 500 14px/21px var(--ikh-font); }
.ikh-caption { font: 400 12px/18px var(--ikh-font); }
.ikh-caption-medium { font: 500 12px/18px var(--ikh-font); }
.ikh-arabic { font: 400 32px/42px "Arabic Typesetting", serif; direction: rtl; } /* web font not settled: legacy-migration.md open item 7 */
.ikh-clamp-2 { display: -webkit-box; -webkit-line-clamp: 2; -webkit-box-orient: vertical; overflow: hidden; }

/* Button — components/buttons.md */
.ikh-btn { display: inline-flex; align-items: center; justify-content: center; gap: var(--ikh-space-8);
  height: 48px; padding: var(--ikh-space-12) var(--ikh-space-24); border: 1px solid transparent;
  border-radius: var(--ikh-radius-md); font: 500 16px/24px var(--ikh-font); cursor: pointer;
  transition: background-color 150ms var(--ikh-ease-out); }
.ikh-btn--block { width: 100%; }
.ikh-btn--primary { background: var(--ikh-primary-teal); color: var(--ikh-white); }
.ikh-btn--primary:hover, .ikh-btn--primary:active { background: var(--ikh-darker-teal); }
.ikh-btn--secondary { background: var(--ikh-white); color: var(--ikh-primary-teal); border-color: var(--ikh-primary-teal); }
.ikh-btn--secondary:hover, .ikh-btn--secondary:active { background: var(--ikh-teal-pressed-surface); }
.ikh-btn--tertiary { background: none; color: var(--ikh-red); }
.ikh-btn:disabled { background: var(--ikh-grey-300); color: var(--ikh-white); border-color: transparent; cursor: not-allowed; }
.ikh-btn:focus-visible { outline: 2px solid var(--ikh-focus-purple); outline-offset: 2px; }

/* Card and action_card — components/cards.md */
.ikh-card { background: var(--ikh-white); border: 1px solid var(--ikh-grey-200); border-radius: var(--ikh-radius-md); padding: var(--ikh-space-16); }
.ikh-card--teal { background: var(--ikh-teal-surface); border-color: transparent; }
.ikh-card--gold { background: var(--ikh-gold-surface); border-color: transparent; }

/* Notice — components/feedback.md */
.ikh-notice { display: flex; gap: var(--ikh-space-8); align-items: flex-start; padding: var(--ikh-space-8) var(--ikh-space-16);
  border: 1px solid; border-radius: var(--ikh-radius-md); font: 400 12px/18px var(--ikh-font); }
.ikh-notice--info { background: var(--ikh-info-blue-bg); border-color: var(--ikh-notice-info-border); color: var(--ikh-info-blue-text); }
.ikh-notice--error { background: var(--ikh-notice-error-bg); border-color: var(--ikh-notice-error-border); color: var(--ikh-red); }
.ikh-notice--warning { background: var(--ikh-notice-warning-bg); border-color: var(--ikh-notice-warning-border); color: var(--ikh-dark-gold); }
.ikh-notice--general { background: var(--ikh-grey-notice); border-color: var(--ikh-grey-300); color: var(--ikh-black); }

/* Info chip — components/product-card.md */
.ikh-chip { display: inline-flex; align-items: center; gap: var(--ikh-space-4); padding: var(--ikh-space-4) var(--ikh-space-12);
  background: var(--ikh-white); border: 1px solid var(--ikh-grey-200); border-radius: var(--ikh-radius-pill); font: 500 12px/18px var(--ikh-font); color: var(--ikh-black); }
button.ikh-chip { cursor: pointer; }
.ikh-icon-btn { display: inline-flex; padding: var(--ikh-space-4); background: none; border: 0; color: var(--ikh-grey-600); font-size: 20px; line-height: 1; cursor: pointer; }

/* Bottom sheet + overlay — components/overlays.md */
.ikh-overlay { position: fixed; inset: 0; background: var(--ikh-overlay); opacity: 0; pointer-events: none; transition: opacity 200ms linear; }
.ikh-overlay.is-open { opacity: 1; pointer-events: auto; }
.ikh-sheet { position: fixed; left: 0; right: 0; bottom: 0; background: var(--ikh-white);
  border-radius: var(--ikh-radius-md) var(--ikh-radius-md) 0 0; padding-bottom: 34px;
  transform: translateY(100%); transition: transform 200ms var(--ikh-ease-in); }
.ikh-sheet.is-open { transform: translateY(0); transition: transform 250ms var(--ikh-ease-out); }
.ikh-sheet__title { display: flex; justify-content: space-between; align-items: center; height: 56px;
  padding: 0 var(--ikh-space-16); border-bottom: 1px solid var(--ikh-grey-light); font: 500 16px/24px var(--ikh-font); }
@media (min-width: 768px) {
  .ikh-sheet { left: 50%; right: auto; bottom: auto; top: 50%; width: min(480px, calc(100% - 32px));
    border-radius: var(--ikh-radius-md); padding-bottom: 0; opacity: 0; pointer-events: none;
    transform: translate(-50%, -50%); transition: opacity 200ms var(--ikh-ease-out); }
  .ikh-sheet.is-open { opacity: 1; pointer-events: auto; transform: translate(-50%, -50%); }
}

/* "End of the section" footer — layout.md */
.ikh-footer-end { display: flex; flex-direction: column; align-items: center; gap: var(--ikh-space-4);
  padding: var(--ikh-space-60) 0 var(--ikh-space-40); font: 400 12px/18px var(--ikh-font); color: var(--ikh-grey-300); }

/* Page frame: 390 × 844 phone on desktop, full width on a phone */
.ikh-frame { width: 100%; min-height: 100vh; background: var(--ikh-grey-50); }
@media (min-width: 768px) {
  .ikh-stage { display: flex; justify-content: center; padding: var(--ikh-space-40) var(--ikh-space-16); }
  .ikh-frame { width: 390px; min-height: 0; height: 844px; overflow-y: auto; position: relative;
    border: 1px solid var(--ikh-grey-200); border-radius: var(--ikh-radius-md); }
}
.ikh-body-pad { padding: var(--ikh-space-40) var(--ikh-space-16); display: flex; flex-direction: column; gap: var(--ikh-space-40); }

/* State switcher */
.ikh-states { position: fixed; top: var(--ikh-space-16); right: var(--ikh-space-16); display: flex; gap: var(--ikh-space-4); flex-wrap: wrap; }
[hidden] { display: none !important; }

@media (prefers-reduced-motion: reduce) { * { transition: none !important; } }
</style>
```

To show the frame as a phone on desktop, wrap the screen in `<div class="ikh-stage"><main class="ikh-frame">…</main></div>`. Inside the frame, `position: fixed` sheets cover the whole browser window. That's fine for a prototype; for a contained sheet, use `position: absolute` within `.ikh-frame`.

## Page skeleton

```html
<body data-state="default">
  <nav class="ikh-states" aria-label="Prototype state">
    <button class="ikh-chip" data-set-state="default">Default</button>
    <button class="ikh-chip" data-set-state="loading">Loading</button>
    <button class="ikh-chip" data-set-state="empty">Empty</button>
    <button class="ikh-chip" data-set-state="offline">Offline</button>
    <button class="ikh-chip" data-set-state="error">Error</button>
  </nav>

  <div class="ikh-stage"><main class="ikh-frame">
    <section data-state-view="default" class="ikh-body-pad">
      <div class="ikh-notice ikh-notice--info">Please enter participant's name exactly as it appears on the IC.</div>
      <button class="ikh-btn ikh-btn--primary ikh-btn--block" data-open-sheet="help">Pay now</button>
    </section>
    <section data-state-view="loading" class="ikh-body-pad"><!-- skeleton blocks: components/skeleton-ui.md --></section>
    <section data-state-view="empty" class="ikh-body-pad"><!-- patterns/empty-states.md --></section>
    <section data-state-view="offline" class="ikh-body-pad"><!-- patterns/states.md#offline --></section>
    <section data-state-view="error" class="ikh-body-pad"><!-- patterns/states.md#error --></section>
    <footer class="ikh-footer-end">End of the section</footer>
  </main></div>

  <div class="ikh-overlay" data-close-sheet></div>
  <div class="ikh-sheet" id="help" role="dialog" aria-modal="true" aria-labelledby="help-title">
    <div class="ikh-sheet__title"><span id="help-title">Help?</span><button class="ikh-icon-btn" data-close-sheet aria-label="Close">✕</button></div>
    <div class="ikh-body-pad">Frequently asked questions · Contact IKHLAS</div>
  </div>

  <script>
    const showState = (state) => document.querySelectorAll('[data-state-view]')
      .forEach((el) => { el.hidden = el.dataset.stateView !== state; });
    showState(document.body.dataset.state);
    document.addEventListener('click', (e) => {
      const set = e.target.closest('[data-set-state]');
      if (set) { document.body.dataset.state = set.dataset.setState; showState(set.dataset.setState); }
      const open = e.target.closest('[data-open-sheet]');
      if (open) { document.getElementById(open.dataset.openSheet).classList.add('is-open'); document.querySelector('.ikh-overlay').classList.add('is-open'); }
      if (e.target.closest('[data-close-sheet]')) document.querySelectorAll('.is-open').forEach((el) => el.classList.remove('is-open'));
    });
  </script>
</body>
```

Replace the footer text with the muted IKHLAS logo (64 × 20) above the caption when the logo asset is available.

## Checklist before sharing

- [ ] Token block pasted unchanged; no raw hex or px outside it
- [ ] One primary button per view; radius 12; text fields radius 4
- [ ] All five states reachable from the switcher
- [ ] Copy from [sample-content.md](sample-content.md); Malay strings clamp at 2 lines
- [ ] Checked at 390, 768, 1024 and 1440
- [ ] No design-file links anywhere in the page

## Keeping it in sync

The colour list mirrors [colors.md](colors.md#nextjs-css-variables). When colours change there, update this block in the same edit. Older prototypes on the `prototypes` branch each copied their own `:root` block; replace those with this one when you next touch them.
