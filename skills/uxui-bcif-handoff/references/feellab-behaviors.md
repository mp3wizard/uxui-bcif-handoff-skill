# Feel Lab Behaviors — EN Annotation Catalog

Loaded in **Phase 4** to write `logic`-category annotations on interactive Figma nodes. For each interactive node, pick the applicable technique(s) below and instantiate its template — one annotation per behavior.

**Source:** The Feel Lab — https://toys.geppettostudio.co/feellab/ (29 techniques).

## Annotation format contract

Every annotation Claude writes MUST follow this shape:

```
TRIGGER → BEHAVIOR (values) | FALLBACK
(Feel Lab #NN)
```

- **English**, ≤ ~500 chars.
- Must carry **concrete numbers** (ms, %, px, stiffness/damping, hex). "Add a nice animation" is a failed annotation.
- Must end with `(Feel Lab #NN)` citing the source technique.
- `FALLBACK` = the failure/rollback path where one exists; otherwise the reduced-motion / low-power / accessibility note. Use `—` when there is genuinely nothing to add.
- A node with three behaviors gets three separate annotations.

## Quick lookup: node/situation → candidate techniques

| Node type / situation | Candidate # |
|---|---|
| Button / CTA / tappable control | #26 #02 |
| Text input / form field | #27 #07 |
| Search / filter / type-ahead input | #07 #27 |
| List / table / feed > 50 rows | #06 #12 |
| List row with hidden actions | #14 |
| Async feed / section / dashboard | #01 #05 #09 |
| Image card / thumbnail | #03 #11 |
| Avatar / network image | #03 |
| Link / nav item (desktop pointer) | #04 #08 #28 |
| Bottom sheet / draggable modal | #13 #10 #17 |
| Elevated card / popover / menu | #18 #17 |
| Item with context menu | #15 #16 |
| Global action entry point | #16 |
| Toggle / like / vote / follow | #02 #26 |
| Hero / display headline | #22 #20 #19 #24 |
| Background gradient surface | #19 #20 |
| Dark-theme surface | #21 #17 #18 |
| Feature grid / dashboard layout | #23 #18 |
| Section that reveals on scroll | #25 #24 |
| Any animated element (position/scale) | #10 #12 |
| Confirmation of save/copy/send | #29 #28 |
| Stat / metric number | #28 |
| Route / screen entry | #05 #08 #09 #01 |

---

## Cluster 1 — Perceived performance (#01–09)

### #01 Skeleton screens
- **When to annotate:** every screen/section/frame that loads async data (feeds, profile headers, dashboards, lists).
- **Template:** `Screen/section loads async data → render a grey skeleton ghost of the final layout with a shimmer sweep (~1.5s loop) REQUIRED, NOT a spinner; hold until data resolves (~[expected wait]) | If wait < 300ms, skip skeleton to avoid a flash` `(Feel Lab #01)`
- **Why:** static grey reads as frozen; moving grey reads as working.

### #02 Optimistic UI
- **When to annotate:** like / toggle / vote / follow buttons and quick actions that hit a server.
- **Template:** `Tap like/toggle/vote/follow → paint the success state instantly (0ms), send the request in the background, reconcile quietly | On failure: roll the UI back to the prior state + inform the user (toast)` `(Feel Lab #02)`
- **Why:** paint success before the server confirms; reconcile quietly.

### #03 Blur-up images
- **When to annotate:** image cards, thumbnails, hero images, avatars loading from network.
- **Template:** `Network image mounts → show a ~1KB inline thumbnail (~60×40) blurred hard, then cross-fade the real file over the top (~300ms) | Never show an empty rectangle; solid placeholder colour if no thumb exists` `(Feel Lab #03)`
- **Why:** the user never sees an empty rectangle.

### #04 Prefetch on hover
- **When to annotate:** links, nav items, cards on pointer (desktop) devices.
- **Template:** `Cursor hovers a link/card → prefetch the target during the ~200–300ms hover-to-click gap so the click resolves from memory (0ms perceived) | Touch / no-hover: prefetch on touchstart, or skip` `(Feel Lab #04)`
- **Why:** the hover-to-click gap is ~200–300ms of free time.

### #05 Streaming the page
- **When to annotate:** server-rendered routes/pages composed of independent data regions.
- **Template:** `Route requested → flush the page shell first, fill each hole as its query resolves; total time identical, order of arrival IS the experience | Flush above-the-fold regions first` `(Feel Lab #05)`
- **Why:** order of arrival is the experience, not total time.

### #06 Virtual lists
- **When to annotate:** lists / tables / feeds > ~50 rows.
- **Template:** `List > 50 rows → virtualize: keep ~13–20 rows in the DOM out of the full dataset (e.g. 10,000), a tall spacer keeps the scrollbar honest, recycle nodes on scroll (Gmail/Slack pattern) | Preserve scroll position + keyboard focus on recycle` `(Feel Lab #06)`
- **Why:** 10,000 rows in data, ~13–20 in DOM.

### #07 Debounce the search box
- **When to annotate:** search inputs, filter / type-ahead fields.
- **Template:** `User types in search/filter → wait for a 300ms typing pause, then send 1 request instead of one per keystroke (11 keystrokes = 1 request, not 11) | Enter fires immediately, bypassing the debounce; cancel stale in-flight requests` `(Feel Lab #07)`
- **Why:** "interfaces" = 11 requests, 10 of them stale, without a debounce.

### #08 Code splitting + quiet prefetch
- **When to annotate:** route entry points, multi-screen flows.
- **Template:** `Screen loads → ship only this screen's JS; during idle, quietly prefetch the statistically-next screen so the second navigation costs 0 | Respect Save-Data / slow connections: skip the idle prefetch` `(Feel Lab #08)`
- **Why:** the next navigation is free if you spend idle time now.

### #09 Keep it in memory (meta-trick)
- **When to annotate:** app shells, repeat-visit views, client-state-heavy tools (boards, editors, inboxes).
- **Template:** `Return visit to a data view → delete the loading state entirely: render from client-held state instantly (0ms), sync in the background | First visit pays the fetch; every return is free (why Linear/Figma feel unlike a website)` `(Feel Lab #09)`
- **Why:** the fastest loading state is no loading state.

---

## Cluster 2 — Motion (#10–12, #24–26)

### #10 Spring physics over easing curves
- **When to annotate:** any element that animates position or scale — modals, sheets, drag targets, toggles.
- **Template:** `Element animates position/scale → drive with a real spring (stiffness 170, damping 16, integrated per frame), let it overshoot slightly and settle so it reads as mass — NOT a cubic-bezier impersonation | prefers-reduced-motion: cross-fade, no travel` `(Feel Lab #10)`
- **Why:** a spring reads as an object with mass; a curve does not.

### #11 Shared element transitions
- **When to annotate:** thumbnail→detail, list-item→full page, grid image→lightbox.
- **Template:** `Thumbnail tapped → the same element BECOMES the detail view via FLIP (First, Last, Invert, Play — 4 steps, no library); the eye tracks one continuous object | prefers-reduced-motion: cross-fade both views instead` `(Feel Lab #11)`
- **Why:** the eye tracks one continuous object across the transition.

### #12 Stagger
- **When to annotate:** lists / grids / menus that appear as a group.
- **Template:** `Group of items enters → offset each item by 40ms so it reads as a composed sequence; keep the total under ~350ms | prefers-reduced-motion: all items appear at once, no stagger` `(Feel Lab #12)`
- **Why:** under ~350ms it's polish; over it, it's a queue.

### #24 Parallax depth
- **When to annotate:** layered hero sections, scrolling backgrounds behind foreground content.
- **Template:** `Layered section scrolls → move layers at a few % speed differential for atmosphere, driven by the element's own viewport position (NOT a window scroll listener) | A lot of differential = nausea; prefers-reduced-motion: lock all layers to one speed` `(Feel Lab #24)`
- **Why:** a few % is distance; a lot is nausea.

### #25 Scroll-triggered reveal
- **When to annotate:** content sections that fade / rise into view on scroll.
- **Template:** `Element crosses into the viewport → fade + rise into place, fired by ONE shared IntersectionObserver for the whole page (a scroll listener would fire hundreds of times/sec) | prefers-reduced-motion: appear at full opacity, no travel` `(Feel Lab #25)`
- **Why:** one observer, not a scroll listener firing hundreds of times a second.

### #26 Button feedback
- **When to annotate:** every button, tappable control, primary CTA.
- **Template:** `Press a button → compress 2–3% scale DOWN + brighten slightly, ripple from the touch point; release springs back | Never scale UP (the button "escapes" the press); keyboard activate: brief brighten only` `(Feel Lab #26)`
- **Why:** scaling up makes the button escape the press.

---

## Cluster 3 — Gestures (#13–16)

### #13 Drag to dismiss
- **When to annotate:** bottom sheets, draggable modals, cards with a drag handle.
- **Template:** `Sheet dragged by its handle → follow the finger, add resistance when pulled the wrong way; commit dismiss past 50% OR on a velocity flick, otherwise spring back | No pointer/keyboard path: provide an explicit close button` `(Feel Lab #13)`
- **Why:** commits past halfway or on a flick, else springs back.

### #14 Swipe actions
- **When to annotate:** list rows with hidden actions (delete, archive, pin).
- **Template:** `Row swiped → reveal the actions hidden under the row; past 40% drag it commits, short of that it springs back and nothing happened | Non-touch: expose the same actions via a visible affordance/menu` `(Feel Lab #14)`
- **Why:** 40% is the commit line; below it, nothing happened.

### #15 Long press
- **When to annotate:** items with a context menu or secondary action on hold.
- **Template:** `Press-and-hold ~500ms → show a visible progress fill during the hold, then open the menu | Without a visible progress fill it feels like a button that ignored you; provide a tap/… alternative to the same menu` `(Feel Lab #15)`
- **Why:** without visible progress it feels like a button that ignored you.

### #16 Command palette
- **When to annotate:** app-wide action entry, ⌘K trigger, global search.
- **Template:** `⌘K / Ctrl-K from anywhere (including inside other UI) → open the command palette reaching every action | That global reach is the whole point — it must work from every screen; provide a visible entry for discoverability` `(Feel Lab #16)`
- **Why:** the global-from-anywhere property is what makes it worth building.

---

## Cluster 4 — Surfaces (#17–23)

Mostly no failure path — the FALLBACK slot is the support/accessibility note, or `—`.

### #17 Glass
- **When to annotate:** overlays, nav bars, cards over content, translucent modals.
- **Template:** `Translucent surface over content → backdrop-filter: blur(11px) saturate(150%); the saturate is mandatory (blur alone goes grey and muddy — fog, not glass) | No backdrop-filter support: solid fill at ~90% opacity` `(Feel Lab #17)`
- **Why:** without saturate, blur reads as fog, not glass.

### #18 Layered shadows
- **When to annotate:** elevated cards, popovers, floating buttons, menus.
- **Template:** `Elevated surface → stack 3 shadows: tight+dark, medium, wide+faint | One shadow at one blur = a rectangle with a grey smudge` `(Feel Lab #18)`
- **Why:** one shadow at one blur reads as a smudge, not elevation.

### #19 Grain
- **When to annotate:** gradient backgrounds/surfaces that show banding.
- **Template:** `Gradient surface bands → overlay faint noise via inline SVG feTurbulence (no image request, a few hundred bytes, works at any size) | —` `(Feel Lab #19)`
- **Why:** faint noise breaks the banding for free.

### #20 Mesh gradients
- **When to annotate:** hero backgrounds, decorative fills, empty-state canvases.
- **Template:** `Rich gradient background → 4–5 colour points bleeding from different corners as 4 stacked radial-gradient layers over a base colour (no canvas / image / library) | —` `(Feel Lab #20)`
- **Why:** four radial layers over a base colour, pure CSS.

### #21 Dark mode that isn't just inverted
- **When to annotate:** dark-theme surfaces, cards, elevated layers, accent colours.
- **Template:** `Dark theme → base surface #121212 not #000000 (pure black is a hole); cards elevate by getting LIGHTER, not by shadow; desaturate accents so they stop vibrating | True-black OLED variant only if explicitly requested` `(Feel Lab #21)`
- **Why:** pure black is a hole; elevation in the dark is lightness, not shadow.

### #22 Editorial headline
- **When to annotate:** display / hero headlines at large sizes only.
- **Template:** `Display headline (large sizes only) → oversized, negative tracking ~-0.03em, mixed weights within one line, gradient fill last and sparingly | Tracking applies AT DISPLAY SIZES ONLY — unreadable at body sizes` `(Feel Lab #22)`
- **Why:** negative tracking is display-only; it destroys body text.

### #23 Bento grid
- **When to annotate:** feature grids, dashboards, marketing section layouts.
- **Template:** `Feature/overview grid → deliberately different cell sizes locked into one grid; size = hierarchy without headings | Reflow to a single column on narrow viewports` `(Feel Lab #23)`
- **Why:** cell size carries hierarchy so headings aren't needed.

---

## Cluster 5 — Feedback (#27–29)

### #27 Focus states + floating labels
- **When to annotate:** text inputs, form fields.
- **Template:** `Input focused → 3 simultaneous signals: label lifts/shrinks to a caption, border takes the accent, a soft ring appears | KEEP THE RING ALWAYS — it is the only orientation a keyboard user has` `(Feel Lab #27)`
- **Why:** three signals at once; the ring is a keyboard user's only orientation.

### #28 Hover cards + counting numbers
- **When to annotate:** nav items with previews; stat / metric numbers.
- **Template:** `Hover a link → show a preview card that replaces a whole navigation; stat numbers count up easing OUT and STOP at the real figure | prefers-reduced-motion: show the final number immediately; touch: tap to preview` `(Feel Lab #28)`
- **Why:** a counter still climbing when the eye arrives is noise.

### #29 Toast, not modal
- **When to annotate:** confirmations of non-blocking actions (save, copy, send).
- **Template:** `Non-destructive action succeeds ("Saved") → show a toast that leaves on its own (~3–4s); "Saved" is information, not a decision | Reserve blocking dialogs for genuinely destructive actions or genuine forks` `(Feel Lab #29)`
- **Why:** information gets a toast; only decisions get a modal.
