# Figma

How to design IKHLAS screens in Figma with the IKHLAS design system library. This file gives the **IKHLAS values and names**. For the Plugin API mechanics, load the Figma skills first:

| Task | Load first | Then |
|------|-----------|------|
| Build or edit a screen, modal, flow | `figma-use` + `figma-generate-design` | this file + [layout.md](layout.md) screen recipe |
| Read a frame to implement it in code | `figma-design-to-code` | this file + [flutter.md](flutter.md) or [nextjs.md](nextjs.md) |
| Audit a frame or library | `figma-use` (read-only scripts) | [playbook.md](../playbook.md#figma-audit) |

## No links in this repo

The user pastes the Figma link into chat for each session. **Never write a Figma URL, file key, node ID, component key, component set key or library key into this repo** — not in references, examples, commit messages or notes. Refer to libraries, components, styles and variables **by name**, and find them with `search_design_system` and `get_libraries`.

## Libraries

| Library | Use for |
|---------|---------|
| **IKHLAS App UI Styles** | Foundations (text styles, colour styles, spacing variables) and core components. Always start here |
| **WIP - IKH Customer App 2.0** | `Dialog modal`, `card`, `grid_card`, `tabbar`, `chip - ayah`, `chip - quran`, `Media Player` |
| **WIP - IKH Qurban & Aqiqah** | `Booking summary`, `register` |
| **WIP - IKH Web** | Web-only parts such as `Countdown` |

WIP libraries are not final. Use their components when the main library has nothing, and say so in the handoff.

## Foundations

### Text styles (exact names)

`H1 - 32px` · `H2 - 24px` · `H3 - 20px` · `H4 - 18px` · `16px Body Text` · `16px Body Text Medium` · `14px Sub Body Text` · `14px Sub Body Text Medium` · `12px Caption Text` · `12px Caption Text Medium` · `Arabic Text`

All DM Sans except `Arabic Text` (Arabic Typesetting — may be missing on Mac; see [legacy-migration.md](legacy-migration.md#open-items-defaults-applied)). Values: [typography.md](typography.md). Map local styles such as "16px Title Medium" to these.

### Colour styles (exact names)

| Style | Hex | Note |
|-------|-----|------|
| `Primary Teal` | `#007F7C` | Filled CTA, links |
| `Darker Teal` | `#006260` | Pressed CTA |
| `Secondary Teal` | `#00B2A9` | Headers and navbars only — never a CTA fill |
| `Dark Gold` | `#D97F00` | |
| `Red` | `#DC3224` | |
| `Green` | `#067E41` | |
| `Black` | `#212124` | |
| `Grey 800` | `#424242` | |
| `Grey 700` | `#616161` | |
| `Grey 600` | `#75767A` | Also "Grey Dark" in the skill |
| `Activity Detail Subtitle` | `#4C4C50` | The skill's Grey 90 |
| `Grey 300` | `#E0E0E0` | |
| `Grey 200` | `#EAEAEA` | |
| `Border` | `#EAEAEA` | Same as `Grey 200` — prefer `Grey 200` |
| `Grey 50` | `#F9F9F9` | |
| `White` | `#FFFFFF` | |

There are **no colour variables** and no styles for these skill colours. Use the hex from [colors.md](colors.md) and list them in the handoff as "no style":

Teal Link Alt `#169D9A` · Teal Surface `#F0F9F9` · Teal Pressed Surface `#E1F3F2` · Gold Link `#956B00` · Gold Surface `#FAF8F2` · Gold Icon Background `#F4F0E5` · Grey Light `#D9DBE0` · Grey Notice `#F8F8F8` · Field Disabled Text `#C5C9D0` · Badge Red `#FB7268` · Focus Purple `#4B4FA6` · info blues `#2F73D2` / `#2765BD` / `#EAF1FB` · notice borders `#B4D0F4` / `#FCAAA3` / `#FFD199` · notice fills `#FEECEA` / `#FFF4E5` · Toast Grey `#E5E5E5` / `#636363` · Overlay black 50%

### Spacing variables

Collection **Tokens**, one mode: `Spacing/space2` … `Spacing/space80` (2, 4, 8, 12, 16, 24, 32, 40, 48, 60, 64, 80). Bind auto-layout **padding and gap** to these. There is no `space10` — use `space8` or `space12`. Rules: [spacing.md](spacing.md).

### Radius, grids, effects

- **Radius:** no variables. Type the value: 12 (buttons, cards, notices, dialogs, sheets), 4 (text fields), 24 (chips), full for avatars.
- **Layout grids:** no grid styles. Set them on the frame from [layout.md](layout.md#breakpoints-and-grid): mobile 4 col / 16 / 16, tablet 8 col / 16 / 16, desktop 12 col / 24 gutter / 1024 container.
- **Effects:** none — IKHLAS is flat. No drop shadows.

## Component map

Skill name → Figma component in **IKHLAS App UI Styles** unless the library column says otherwise.

| Skill component | Figma component (properties) | Use | Never use |
|-----------------|------------------------------|-----|-----------|
| button | `button` (type, state) | type `primary` / `secondary` / `tertiary` / `disabled`; state `default` / `pressed` / `icon` | state `old`, `old_2`, `old_3` |
| button_link | `button_link` (type) | `primary`, `secondary` | `old`, `old previous`, `primary previous` |
| action_card | `action_card` (type) | `primary`, `secondary`, `check_status` (still radius 4 in Figma — IDS target 12) | `old_teal`, `old_gold` |
| user_greeting_card | `user_greeting_card` (userType) | `guest`, `registered` | `old_guest`, `old_registered` |
| notice | `notice` (style) | `information`, `error`, `warning`, `general` | `[OLD] Error`, `[OLD] Information`, `[OLD] Warning`, `[OLD] General` |
| navbar | `navbar` (type) | `home guest`, `home login` (Secondary Teal), `end with text`, `end with icon`, `middle text`, `middle text with icon`, `logo only`, `all appear` | — |
| bottom bar menu | `bottom bar menu` (tab) | `home`, `umrah`, `travel`, `activity`, `services` | — |
| icon + label | `icon + label` (type) | `default`, `no label`, `with badge` | — |
| title_link | `title_link` (type) | `with icon`, `without icon` | — |
| prayer_time_heading | `prayer_time_heading` (state) | `located`, `locating`, `location_outdated` | — |
| secondary tabs | `tab_bar_activity`, `tab_bar_inbox` (tab) | | — |
| primary tabs, badges | `Primary tab - style 1`, `Primary tab - style 2` | red dot / badge variants | — |
| toast | `snackbar` style `grey` | Figma has no "toast" — search `snackbar` | — |
| snackbar | `snackbar` (style) | `text`, `text_action`, `text_action_icon` | — |
| "End of the section" footer | `footer` | Only variant is `type=old`; check it against [layout.md](layout.md#end-of-the-section-footer) | — |
| text field | Separate components `SingleLine/Primary/…` (`Activated`, `Focus`, `Hover`, `Disabled`, `Error Active`, `Error Inactive`, `WithIcon`, `WithAction`) and `MultiLine/Primary/…` (`Normal`, `Focus`) — not one component set | | — |
| events calendar | `calendar` | Two published components share this name — check which one the screen uses | — |
| logo | `IKHLAS Logo` (Property 1) | product logos, `colored IKHLAS logo`, `white IKHLAS logo` | — |
| status bar | `Status Bar iOS` (Mode, Type), `Bottom bar` | Device chrome for mockups | — |
| permission prompts | `Location Permission`, `General & Misc. Alerts` | | — |
| dialog | `Dialog modal` — **WIP - IKH Customer App 2.0** | | — |
| card, grid card, chips (Quran) | `card`, `grid_card`, `chip - ayah`, `chip - quran` — **WIP - IKH Customer App 2.0** | | — |
| booking summary | `Booking summary` — **WIP - IKH Qurban & Aqiqah** | | — |

Other names to watch: `bottom bar` (Dark / Light), `Bottom bar` (OS bars) and `bottom bar menu` are three different sets; `welcome section` has `new` and `old` — use `new`.

### Not in any library

Bottom sheet, product card, banner slider, USP grid, info chip, event card, checkbox, radio, stepper, phone field, password field, dropdown, skeleton UI, activity_detail sections, settings group.

Build these from the spec in [components/](components/) and [patterns/](patterns/) with auto-layout, the styles and variables above, and existing components inside them (for example a `button` instance in a sheet footer). Name the top frame with the skill name (`bottom_sheet`, `product_card`) so it can become a component later. Do not publish new components to the library unless the user asks.

## Build rules

1. **Frames:** mobile 390 × 844, web 1440 wide. Tablet checks at 768 and 1024 ([layout.md](layout.md#breakpoints-and-grid)).
2. **Auto-layout everywhere.** No absolute positioning inside a screen except overlays and the status bar. Bind padding and gap to `Spacing/space{N}`. Screen margin 16, between sections 40, before "End of the section" 60.
3. **Styles, not raw values:** fills use colour styles, text uses text styles. Raw hex only for the "no style" list above.
4. **Instances, not copies.** Never detach a library component. If an instance can't do what's needed, keep it and note the gap.
5. **One primary button per view.** Primary Teal fill, radius 12, height 48.
6. **States:** one frame per required state from [patterns/states.md](patterns/states.md), named `screen / state` (`checkout / default`, `checkout / loading`, `checkout / empty`, `checkout / offline`, `checkout / error`).
7. **Layer names** use the skill's names (`navbar`, `action_card`, `notice`), never `Frame 123` or `Group 4`.
8. **Copy:** realistic English or Malay from [sample-content.md](sample-content.md), never lorem ipsum.
9. **Legacy:** if an existing screen shows a legacy value, build the IDS value ([legacy-migration.md](legacy-migration.md)).
10. **Placement:** put new frames on the page the user names, to the right of existing content. Don't edit library components or other people's frames unless asked.

## Prototype connections

Translate [motion.md](motion.md) into Figma prototype settings:

| Interaction | Figma prototype setting |
|-------------|------------------------|
| Push to next screen (mobile) | Navigate to · Push · Left · 300ms · Ease in and out |
| Back | Back · Push · Right · 300ms · Ease in and out |
| Bottom sheet open | Open overlay · bottom center · Move in · From bottom · 250ms · Ease out · background black 50% · close on outside click |
| Bottom sheet close | Close overlay · Move out · To bottom · 200ms · Ease in |
| Dialog | Open overlay · center · Dissolve · 200ms · Ease out · background black 50% · no close on outside click |
| Toast / snackbar | Open overlay · top center or bottom center · Dissolve · 200ms · After delay 3000ms → Close overlay |
| Button pressed state | While pressing · Change to `state=pressed` · Instant |
| Expand / collapse | Change to · Smart animate · 200ms · Ease out |

Keep flows calm: no bounce or spring curves.

## Library gaps (as of 2026-12)

Known issues in **IKHLAS App UI Styles**. Agents should expect these and **report** them; don't fix the library unless the user asks.

- No colour or radius variables; only 16 colour styles (see "no style" list above). Spacing variables have no descriptions and are allowed in every number field.
- No layout grid styles.
- Legacy variants live inside the live sets (`button`, `button_link`, `notice`, `action_card`, `user_greeting_card`, `welcome section`, `footer`).
- No component has a description.
- Mixed naming: snake_case, spaces and Title Case; `Property 1` used as a property name; duplicate-looking sets (`bottom bar`, `Bottom bar`, `bottom bar menu`); two `calendar` components.
- Many components use raw hex instead of styles and fixed padding instead of spacing variables, including frequent off-token values such as `#DADADA`, `#4E4F50`, `#67C1BF`, `#EE3224` and three golds (`#BFAC73`, `#D7B250`, `#C8B273`). Don't copy these into new work — map them with [colors.md](colors.md) and [legacy-migration.md](legacy-migration.md).
- Components the skill documents are missing (see "Not in any library").
- The library file also holds campaign, exploration and screen pages. Use only foundations and published components as the source of truth.
