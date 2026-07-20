# UXUI BCIF Hand-off Auditor

ผู้ช่วย **audit งานออกแบบก่อน hand-off** และ **เขียน logic annotation ให้ dev อัตโนมัติ**

Skill นี้เปลี่ยนคำถาม "งานเสร็จแล้ว ส่ง dev ได้ยัง?" ให้กลายเป็นการส่งมอบที่ตรวจสอบได้จริง — Claude จะไล่ audit ไฟล์ Figma ทีละ section ตาม checklist ที่ต้อง follow, เตรียมและ verify asset ที่ export ได้, แล้วเขียน annotation category `logic` เป็นภาษาอังกฤษบน interactive node ทุกตัว เพื่อบอก dev ว่าต้อง build **พฤติกรรม** อะไร ไม่ใช่แค่หน้าตา — loading strategy, motion parameter, gesture threshold, feedback pattern — พร้อมตัวเลขจริงทุกอัน

รายงานผลออกมาเป็น **ภาษาไทย** สรุปเป็น verdict **GO / NO-GO**

---

## ติดตั้ง

Plugin นี้ลงได้ทั้ง **Claude Code** และ **Claude Cowork** — layout เดียวกัน มี MCP bundle มาให้ในตัว (`.mcp.json` ประกาศทั้ง `figma-console` + official `figma`) ตอน install client จะ auto-register ทั้งคู่ **ไม่ต้องรัน `claude mcp add` เอง**

**Claude Code (ทุกเครื่อง sync จาก GitHub):**
```bash
claude plugin marketplace add mp3wizard/uxui-bcif-handoff-skill
claude plugin install uxui-bcif-handoff@uxui-bcif-handoff-skill
```

**Claude Cowork:** เพิ่ม marketplace `mp3wizard/uxui-bcif-handoff-skill` แล้วติดตั้ง plugin `uxui-bcif-handoff` — MCP ทั้งสองตัวถูก config ให้อัตโนมัติจาก bundle

หลังติดตั้งต้องทำเพิ่ม 2 อย่าง (ครั้งเดียว):
- ตั้ง env var **`FIGMA_PERSONAL_ACCESS_TOKEN`** (`figd_…`) ให้ Console server auth ได้ — Cowork/Claude Desktop ตั้งใน MCP/environment settings ของแอป
- ตัว official `figma` จะ **OAuth** ให้ sign-in ครั้งแรก + import Desktop Bridge plugin ใน Figma Desktop (ดู setup ref)

---

## Prerequisites

ต้องมี MCP สองตัวรันอยู่พร้อมกันในเซสชัน (plugin bundle มาให้แล้ว — auto-register ตอน install):

1. **Figma Console MCP bridge** — ต้องเชื่อมต่ออยู่ (ตรวจด้วย `figma_get_status`) ใช้สำหรับ lint, audit, a11y และการอ่าน/เขียน annotation **จำเป็นบังคับ** เพราะ official Figma MCP ยังเขียน native annotation ไม่ได้
2. **Official Figma MCP** — ใช้สำหรับ map ไฟล์, discovery token/component, design context, screenshot และ dry-run export asset

**ยังไม่ได้ติดตั้ง Console MCP?** ถ้าลงเป็น plugin มันมาให้อัตโนมัติแล้ว (แค่ตั้ง PAT env + import Desktop Bridge plugin) ถ้าเป็น manual setup — skill มี **Phase 0 preflight** ตรวจให้อัตโนมัติ ถ้าไม่พบจะพา setup ทีละ step (ดู [setup-figma-console-mcp.md](skills/uxui-bcif-handoff/references/setup-figma-console-mcp.md))

ถ้า bridge หลุด: รอ ~15 วินาที (auto-reconnect) → `figma_diagnose` / `figma_reconnect` → ถ้ายังไม่ติดให้ designer re-import plugin manifest

---

## วิธีเรียกใช้

บอก Claude ว่าจะ **"เตรียมงานส่ง dev"** พร้อมแปะลิงก์ไฟล์ figma.com เช่น:

> เตรียมงานส่ง dev ให้หน่อย https://www.figma.com/design/xxxx/checkout-flow

Claude จะทำงานเป็น 6 phase:

0. **Preflight** — ตรวจว่า Figma Console MCP เชื่อมต่ออยู่ ถ้าไม่มีพา setup ก่อน (ดูด้านบน)
1. **Connect & scope** — เชื่อม bridge, map ไฟล์, เสนอ scope (page ไหนคือ "งานที่ส่ง") แล้ว**ถาม confirm ก่อนเริ่ม** (คำถามบังคับข้อเดียว)
2. **Audit** — ไล่ checklist section 1–6 บันทึก ✅ / ⚠️ / ❌ ต่อข้อ
3. **Asset prep** — verify export setting + dry-run `download_assets` จริง
4. **Behavior annotation pass** — เขียน `logic` annotation ภาษาอังกฤษบน interactive node ทุกตัว
5. **Report** — สรุป verdict ภาษาไทย + gate ให้ designer review annotation

หลัง confirm scope แล้ว Claude จะ run ต่อเนื่องจนจบ หยุดถามเฉพาะตอน: ไม่มี category `logic` (Phase 4) และ gate review สุดท้าย (Phase 5)

---

## ผลลัพธ์ที่ได้

- **รายงาน GO / NO-GO ภาษาไทย** — ตารางสรุปต่อ section, รายการ annotation ที่เขียน, และ to-do ของข้อ ❌ ที่เหลือพร้อม node id + วิธีแก้
- **annotation ภาษาอังกฤษใน Dev Mode** — category `logic` บน interactive node ทุกตัว รูปแบบ `TRIGGER → BEHAVIOR (values) | FALLBACK` มีตัวเลขจริงและอ้างอิงเทคนิค Feel Lab ทุกอัน

Hand-off จะถือว่าเสร็จสมบูรณ์ก็ต่อเมื่อ verdict = **GO** **และ** designer เปิด Dev Mode review annotation ที่ Claude เขียนครบแล้ว

---

## Reference files

- [references/setup-figma-console-mcp.md](skills/uxui-bcif-handoff/references/setup-figma-console-mcp.md) — วิธีติดตั้ง Figma Console MCP (Phase 0) เมื่อยังไม่มี bridge
- [references/handoff-checklist.md](skills/uxui-bcif-handoff/references/handoff-checklist.md) — checklist ที่ต้อง follow (ภาษาไทย, 8 section, tag `[ต้องผ่าน]` / `[ควรทำ]`)
- [references/feellab-behaviors.md](skills/uxui-bcif-handoff/references/feellab-behaviors.md) — 29 เทคนิค Feel Lab → template annotation ภาษาอังกฤษพร้อมค่าจริง
- [references/annotation-playbook.md](skills/uxui-bcif-handoff/references/annotation-playbook.md) — call sequence ของ Console MCP สำหรับเขียน/verify annotation

---

## เครดิตแหล่งอ้างอิง

Behavior vocabulary อ้างอิงจาก **The Feel Lab** — https://toys.geppettostudio.co/feellab/
รวม 29 เทคนิคด้าน perceived-performance และ UI craft ที่ใช้เป็นภาษากลางในการเขียน annotation บอก dev
