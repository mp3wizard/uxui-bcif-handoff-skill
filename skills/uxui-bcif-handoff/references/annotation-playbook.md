# Annotation Playbook

How Claude writes `logic`-category annotations via **Figma Console MCP** during **Phase 4** of the hand-off audit.

This playbook covers the call sequence, the text contract, the missing-category protocol, and re-run safety. Pair it with `references/feellab-behaviors.md` (the technique → template source) and `references/handoff-checklist.md` section 7 (the pass/fail criteria).

---

## Call sequence

Annotations live in Dev Mode annotation **categories**. The MCP can READ categories but cannot CREATE them (see Missing-category protocol below). The write loop:

1. **Discover the category.**
   `figma_get_annotation_categories` → find a category whose name matches **`logic`** with a **case-insensitive** compare (`"Logic"`, `"LOGIC"`, `"logic"` all match). Capture its `categoryId`.
2. **Batch the reads first.** For every interactive node in scope, call `figma_get_annotations` to see what already exists **before** writing anything. Parallelize these reads — they are independent.
3. **Write one annotation per behavior.** For each node, for each applicable Feel Lab behavior, call `figma_set_annotations` with the captured `categoryId` and the annotation text.
4. **Verify every write.** After writing, read the node back with `figma_get_annotations` and confirm the annotation landed with the right text and category. A write you did not read back is an unverified write — treat it as ❌ until confirmed.

**Parallelism rule:** independent reads (step 2) and independent read-backs (step 4) go in parallel. Writes to the *same* node are sequential; writes to *different* nodes may parallelize.

---

## Annotation text contract

Every annotation is:

- **English**, ≤ ~500 characters.
- Format: **`TRIGGER → BEHAVIOR (values) | FALLBACK`**
- Carries **concrete numbers** — ms, %, px, spring stiffness/damping, hex. An annotation without a real value is a failed annotation.
- Ends with a source cite: **`(Feel Lab #NN)`**

### Worked examples

**Feedback / optimistic update:**
```
On submit: optimistic update — increment count immediately, POST in background | On failure: roll back + toast "Couldn't save" (Feel Lab #02)
```

**Gesture / swipe-to-action with threshold:**
```
On horizontal drag of row: reveal action underlay 1:1 with finger; release past 40% width commits the action, release below 40% springs back (stiffness 210, damping 20) | If drag < 8px treat as tap (Feel Lab #14)
```

**Motion / spring entrance:**
```
On mount: sheet springs up from +24px with spring (stiffness 170, damping 16); backdrop fades 0→60% opacity over 200ms ease-out | Honor prefers-reduced-motion: cross-fade only, no translate (Feel Lab #10)
```

**Loading / skeleton with shimmer:**
```
On async fetch: show skeleton with shimmer sweep (1200ms loop, 15% highlight) instead of spinner; swap to content on resolve, cross-fade 150ms | If fetch > 10s show inline retry (Feel Lab #01)
```

---

## One annotation per behavior

A node with three behaviors gets **three separate annotations** — never one merged blob.

Example: a "Save" button that (a) shows a spinner while saving, (b) does an optimistic count bump, and (c) animates a success checkmark → **3 annotations**, one each for loading, feedback, and motion. Merging them into a single paragraph fails checklist section 7's per-behavior rule and makes the dev parse intent out of prose.

---

## Missing-category protocol

Annotation categories are **Dev Mode file/org settings**. The MCP can only **READ** them via `figma_get_annotation_categories` — it cannot create a category.

If no category matches `logic` (case-insensitive):

1. **Stop and instruct the designer** to create it: **Dev Mode → annotation settings → add a category named `logic`**. This is the preferred path — do not silently work around it.
2. **If the designer wants to proceed anyway**, use the fallback:
   - Write into the **default** annotation category.
   - Prefix every annotation text with **`[LOGIC]`** so it is greppable and visually distinct.
3. **Flag every fallback annotation in the final report** (Phase 5). List each `[LOGIC]`-prefixed annotation as a follow-up so the designer can migrate them to a real `logic` category later. This maps to the `[ควรทำ]` fallback item in checklist section 7.

---

## Re-run safety

The audit may run more than once on the same file. Do not duplicate annotations.

- **Read before write, always.** Step 2 of the call sequence exists for this — inspect existing annotations on the node with `figma_get_annotations` first.
- **Update / replace, don't append.** If the node already carries an annotation for the same behavior — recognizable by its `(Feel Lab #NN)` cite or its `TRIGGER →` prefix — **replace the stale one** rather than adding a second. Two annotations citing the same technique on one node is a re-run bug.
- **Preserve human edits.** If the designer hand-edited an annotation between runs, surface the difference in the report instead of blindly overwriting — let the designer decide which text wins.
