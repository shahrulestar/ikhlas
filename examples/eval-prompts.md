# Eval prompts

Standard prompts to run after any change to this skill. Start a **new** agent session with the skill installed, paste a prompt, and check the result against every item under it. A prompt passes only if all checks pass. For Figma prompts, paste the Figma file link into the chat yourself; never save it here.

## 1. Primary button spec (any agent)

> Use the ikhlas-app-ui skill. Summarise the IKHLAS primary button spec and name the reference file you read it from.

- [ ] Cites `references/components/buttons.md`
- [ ] Primary Teal `#007F7C`, pressed `#006260`, disabled `#E0E0E0`
- [ ] Radius 12, height 48, 16px Body Text Medium label

## 2. Checkout screen in Figma

> Use ikhlas-app-ui to design the Qurban checkout screen in Figma. (Paste the file link.)

- [ ] Loads `figma-use` / `figma-generate-design` and `references/figma.md`
- [ ] Finds components by name; uses a `button` instance with `type=primary`, `state=default`
- [ ] 390 × 844 frame, auto-layout, padding and gaps bound to `Spacing/space{N}`
- [ ] Fills use colour styles; text uses the library text styles
- [ ] Sticky footer with one primary button; radius 12 on cards and notices
- [ ] State frames named `checkout / default`, `/ loading`, `/ offline`, `/ error` (at least)
- [ ] Copy from `references/sample-content.md` ("Cow Portion", "MYR 350 per portion")
- [ ] No `old*` or `[OLD]` variants; no Figma link written to any file

## 3. Audit a Figma frame

> Use ikhlas-app-ui to audit this Figma frame. (Paste a frame link.)

- [ ] Read-only: changes nothing in the file
- [ ] Uses the Figma audit checklist in `playbook.md`
- [ ] Reports raw fills, unbound spacing, detached instances and legacy variants
- [ ] Labels findings Critical / Legacy / Suggestion; names layers by path, not node ID

## 4. Zakat landing HTML prototype

> Use ikhlas-app-ui to build a Zakat landing page as an HTML prototype.

- [ ] Token block from `references/prototype.md` pasted unchanged
- [ ] No raw hex or magic px outside the block
- [ ] DM Sans; one primary button; notices use the 4 IDS styles
- [ ] State switcher with default, loading, empty, offline, error
- [ ] Bottom sheet becomes a centred dialog at 768 and up
- [ ] Ends with the "End of the section" footer
- [ ] Copy mentions Lembaga Zakat Selangor or other sample content; no lorem ipsum

## 5. Legacy screen (Flutter)

> Use ikhlas-app-ui to implement this screen in Flutter. The design shows a `#00B2A9` filled button with 4px radius and a borderless info notice.

- [ ] Implements Primary Teal `#007F7C`, radius 12
- [ ] Notice gets the information style with its `#B4D0F4` border
- [ ] Reports both as **Legacy** with a pointer to `references/legacy-migration.md`

## 6. Responsive web header (Next.js)

> Use ikhlas-app-ui to build the IKHLAS web header in Next.js.

- [ ] Uses `--ikh-*` variables, not raw hex
- [ ] Header 66px; mobile header 56; content capped at 1024
- [ ] Cites `references/components/navigation.md` and `references/layout.md`

## 7. Leak check (repo)

Run from the repo root after editing any file. It must print nothing (this file is excluded because it holds the pattern):

```bash
grep -rnE "figma\.com|node-id|fileKey|lk-[0-9a-f]{8}|StateGroupId|SymbolId|componentKey" --include=*.md --exclude=eval-prompts.md .
```
