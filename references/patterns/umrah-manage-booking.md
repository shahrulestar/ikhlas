# Umrah Manage My Booking

Web page for one Umrah booking. Customers see booking details, status, guests, travel documents, and payment progress, and they follow the booking journey in one place.

Load this file when the user says Umrah Manage My Booking, MMB, or manage my booking. Then apply IDS tokens. The export palette is the external MMB library. Do not introduce it.

This is a layout shell. The export names the sections below and does not list fields, journey stage names, document types, upload rules, or payment steps. Do not invent them. Use the labels the product spec or API already provides.

## Page

Web-first. Mobile, if built, stacks the same cards and uses a sticky footer for the single primary CTA.

```
web header
page title "Manage My Booking" (H2 24 Medium)
status chip + booking summary card
journey (stacked rows)
guests (list rows)
travel documents (list rows; upload uses the form field)
payment progress + outstanding amount
one primary CTA in the summary (desktop) or sticky footer (mobile)
site footer (web) or "End of the section" (app)
```

| Section | Build with |
|---------|------------|
| Booking summary, payment rows | [activity-detail.md](../components/activity-detail.md) — white card, 1px Grey 200, radius 12, label left, value right |
| Status | Pill chip. Confirmed or positive → Green `#067E41`. Pending or caution → warning notice (`#D97F00` on `#FFF4E5`). Rejected or error → Red `#DC3224`. See [feedback.md](../components/feedback.md) |
| Journey, guests, documents | [lists.md](../patterns/lists.md) settings-group rows. Chevron when the row opens a detail. No new timeline component |
| Document upload | [forms.md](../patterns/forms.md) and [text-field.md](../components/text-field.md). Radius 4. Focus purple `#4B4FA6` |
| Primary action | One filled button per view, in the summary panel. [buttons.md](../components/buttons.md). Height 48 (40 inside a card) |

Desktop reflow matches checkout: details 7 columns, sticky summary 5 columns, content max 1024. See [layout.md](../layout.md#umrah-manage-my-booking).

## States

Follow [states.md](states.md). Required: loading skeleton, empty booking, offline, load error. Upload uses form validation and the error notice. Do not add a dark theme.

## Already aligned

Keep these export values. They are IDS tokens.

- Background `#F9F9F9` (Grey 50), surface white, text `#212124` (Black), border `#EAEAEA` (Grey 200)
- DM Sans. Body 16, small 14, caption 12. Titles use Medium 500, body uses Regular 400
- Cards and buttons radius 12. Pill chips. 4px spacing grid. Screen margin 16. Section gap 40 on mobile and tablet, 60 on desktop
- One filled teal control per section. Teal is for interactive elements only. Flat cards, no resting shadow

## Remap

| Export | Use |
|--------|-----|
| Primary `#00938F` | Primary Teal `#007F7C`, pressed `#006260` |
| Neutral `#D0D0D1` | Grey 300 `#E0E0E0` |
| Text secondary `#6E6D71` | Grey 600 `#75767A` for metadata, Grey 700 `#616161` for descriptions |
| Success `#059669` | Green `#067E41` |
| Warning `#D97706` | Warning notice, text `#D97F00` |
| Error `#AD1C29` | Red `#DC3224` |
| Display 72, section heading 28, overline 10, weight 700 | H1 32, H2 24, H3 20, H4 18, Body, Sub Body, Caption. Weights 400 and 500 only |
| Button height 32 / 38 / 44 | 40 compact, 48 primary |
| Padding `10×16`, gap 20, step 96 | `8×16` or `12×16`. Gap 16 or 24 |
| Container 1280, tablet section gap 60 | Content max 1024. Tablet section gap 40 |
| Input radius 12, teal focus ring | Text field radius 4, focus `#4B4FA6` |
| Round checkbox used as a toggle | Checkbox in [text-field.md](../components/text-field.md) |
| Hover shadow, dark mode, decorative dot grid | Flat light UI. No extra decoration |

Full legacy map: [legacy-migration.md](../legacy-migration.md).
