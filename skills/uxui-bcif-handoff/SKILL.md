---
name: uxui-bcif-handoff
description: "Agentic designer hand-off auditor for Figma. Audits a Figma file against the must-follow BCIF hand-off checklist (file hygiene, layout, tokens, component states, assets, edge cases), prepares/verifies exportable assets, then writes English behavior annotations in the `logic` category onto interactive nodes so devs know exactly what to build — loading strategy, motion params, gesture thresholds, feedback patterns per The Feel Lab's 29 techniques. Reports pass/fail in Thai. Trigger on: hand-off, handoff, design handoff, prepare for dev, ready for dev, hand-off checklist, audit before handoff, write logic annotations, annotate behaviors, dev handoff prep — and Thai: เตรียมงานส่ง dev, ส่งมอบงานให้ dev, checklist ส่งมอบงาน, audit ก่อนส่งงาน, ตรวจไฟล์ก่อน handoff, ใส่ annotation, เขียน annotation ให้ dev, เตรียม asset ใน Figma. Also trigger when a designer shares a figma.com URL together with any hand-off/ส่งงาน intent."
---

<default_to_action>
Once the file URL and scope are confirmed, run the audit end-to-end without asking permission per section. Only stop for: scope confirmation (Phase 1), a missing `logic` annotation category (Phase 4), and the final designer review gate (Phase 5).
</default_to_action>

<use_parallel_tool_calls>
Make independent Figma MCP calls in parallel — e.g. fetch metadata, variable defs, and a screenshot of the same frame simultaneously.
</use_parallel_tool_calls>

# UXUI BCIF Hand-off Auditor

Turns a designer's "งานเสร็จแล้ว ส่ง dev ได้ยัง?" into a verified hand-off: audit the Figma file against the must-follow checklist, prepare assets, and write English `logic` annotations that specify *behavior* — not just appearance — on every interactive node.

**Reference files (load when the phase needs them, not all upfront):**

| File | Load when |
|------|-----------|
| [references/setup-figma-console-mcp.md](references/setup-figma-console-mcp.md) | Phase 0 — when the preflight finds Figma Console MCP missing/disconnected |
| [references/handoff-checklist.md](references/handoff-checklist.md) | Phase 2 — the must-follow checklist (Thai, 8 sections, [ต้องผ่าน]/[ควรทำ]) |
| [references/feellab-behaviors.md](references/feellab-behaviors.md) | Phase 4 — 29 Feel Lab techniques → EN annotation templates with concrete values |
| [references/annotation-playbook.md](references/annotation-playbook.md) | Phase 4 — Console MCP call sequence for writing/verifying annotations |

## MCP routing

Follow the routing codified in the `figma-mcp-router` skill (read it first if loaded in this session). Summary for this workflow:

| Need | Server | Tool |
|------|--------|------|
| File/page/frame map | **Official** | `get_metadata` |
| Component & token discovery | **Official** | `search_design_system`, `get_variable_defs`, `get_libraries` |
| Design context / visual check | **Official** | `get_design_context`, `get_screenshot` |
| Asset export verification | **Official** | `download_assets` |
| Bridge status | **Console** | `figma_get_status`, `figma_diagnose` |
| Lint / audit / a11y | **Console** | `figma_lint_design`, `figma_audit_design_system`, `figma_audit_component_accessibility` |
| Annotations (read/write) | **Console** | `figma_get_annotation_categories`, `figma_set_annotations`, `figma_get_annotations` |

**Fallback protocol** (same as figma-mcp-router): Official MCP timeout → retry once → switch to the Console equivalent → notify the designer `"⚠️ Official MCP timed out. Switched to Console MCP."` Never silent-fail. Console bridge down → wait ~15s (auto-reconnect), then `figma_diagnose` / `figma_reconnect`, then ask the designer to re-import the plugin manifest.

## Workflow

### Phase 0 — Preflight (Figma Console MCP required)

The `logic`-annotation pass (Phase 4) needs **Figma Console MCP** — the official Figma MCP cannot write native Dev Mode annotations yet. Verify it before anything else:

1. Call `figma_get_status` → expect `Local · ready`.
2. Only if that tool is missing and this is Claude Code: run `claude mcp list | grep -i figma-console`. The command does not read Claude Desktop's config, so in Desktop/Cowork an empty result does not mean the server is missing.

If `figma_get_status` is ready → go to Phase 1. Otherwise → load [references/setup-figma-console-mcp.md](references/setup-figma-console-mcp.md) and walk the user through setup, then re-verify with `figma_get_status`. The **plugin** bundles only the official `figma` server (OAuth sign-in on first use); the user registers Figma Console MCP once, separately, and then imports/runs the Desktop Bridge plugin in Figma Desktop. Do **not** start the audit until the bridge is green — the two credential/GUI steps (PAT entry, plugin import) are the user's; Claude prepares the commands and verifies. Audit-only phases (2–3) can run on Official alone, but a hand-off is never GO without annotations, so fix this first.

### Phase 1 — Connect & scope

1. Get the Figma file URL (or current selection) from the designer.
2. Verify Console bridge with `figma_get_status`; map the file with `get_metadata` (Official).
3. Propose the audit scope — which pages/frames count as "the hand-off" (usually the Ready-for-dev page; never Archive/WIP). **Confirm scope with the designer before auditing.** This is the one mandatory question.

### Phase 2 — Audit (checklist sections 1–6)

Load [references/handoff-checklist.md](references/handoff-checklist.md). Work section by section:

1. Run automated checks first: `figma_lint_design`, `figma_audit_design_system`, `figma_audit_component_accessibility` (Console).
2. Cross-check discovery data: `get_variable_defs` for token binding, `search_design_system` for library usage, `get_design_context` per frame for detached instances and hardcoded values.
3. Visual confirmation with `get_screenshot` where automated results are ambiguous.
4. Record every item as ✅ ผ่าน / ⚠️ ควรแก้ / ❌ ไม่ผ่าน with the node id and one-line evidence. A [ต้องผ่าน] item that fails blocks the hand-off — keep auditing, but the final verdict is NO-GO until fixed.

### Phase 3 — Asset prep (checklist section 5)

1. Enumerate exportable nodes (icons, images, illustrations) in scope.
2. Verify export settings: SVG for icons, 1x/2x/3x for raster, naming convention per the checklist.
3. **Dry-run the export**: call `download_assets` (Official) for the batch. A failed or misnamed download = ❌ on the corresponding checklist item. Delete downloaded files after verification — this is a validation pass, not a delivery.

### Phase 4 — Behavior annotation pass (checklist section 7)

Load [references/feellab-behaviors.md](references/feellab-behaviors.md) and [references/annotation-playbook.md](references/annotation-playbook.md).

1. `figma_get_annotation_categories` → find the **logic** category (case-insensitive match). If absent: **stop and instruct the designer** to create it in Dev Mode settings (the MCP can only read categories). Offer the fallback — write into the default category with a `[LOGIC]` prefix — and flag it in the report if used.
2. Walk every interactive node in scope (buttons, inputs, lists, cards, sheets, images, transitions between frames). For each, pick the applicable Feel Lab technique(s) and instantiate its annotation template.
3. Write with `figma_set_annotations` — one annotation per behavior; a node with three behaviors gets three annotations.
4. Verify every write by reading back with `figma_get_annotations`.

**Hard rules for annotation content:**
- English, ≤ ~500 chars, format `TRIGGER → BEHAVIOR (values) | FALLBACK`.
- Must carry **concrete numbers** (ms, %, px, stiffness/damping, hex). "Add a nice animation" is a failed annotation.
- Every annotation cites its source technique, e.g. `(Feel Lab #02)`.

### Phase 5 — Report (Thai, outcome-first)

Lead with the verdict: **GO** (ทุกข้อ [ต้องผ่าน] ผ่าน) or **NO-GO** (ระบุจำนวนข้อที่ค้าง). Then:

1. ตารางสรุปต่อ section: ✅/⚠️/❌ + จำนวนข้อ
2. รายการ annotation ที่เขียนไป: node → เทคนิค Feel Lab → สรุปหนึ่งบรรทัด
3. รายการ ❌ ที่เหลือเป็น to-do ของ designer พร้อม node id และวิธีแก้
4. ปิดท้ายด้วย gate สุดท้าย: **designer ต้องเปิด Dev Mode รีวิว annotation ที่ Claude เขียนก่อน** จึงจะถือว่า hand-off เสร็จสมบูรณ์ (checklist ข้อ 8)

The hand-off is complete only when the verdict is GO **and** the designer has reviewed the written annotations.
