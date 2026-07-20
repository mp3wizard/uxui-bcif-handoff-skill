# BCIF Hand-off Checklist (ต้องผ่านก่อนส่ง dev)

Checklist ที่ต้อง follow ก่อนถือว่าไฟล์ Figma พร้อม hand-off ให้ dev

โหลดไฟล์นี้ใน **Phase 2 (Audit)** และ **Phase 3 (Asset prep)** ทุกข้อบันทึกผลเป็น
✅ ผ่าน / ⚠️ ควรแก้ / ❌ ไม่ผ่าน พร้อม node id และหลักฐานหนึ่งบรรทัด

**การตีความ tag:**
- **[ต้องผ่าน]** — blocking ถ้าไม่ผ่านแม้ข้อเดียว verdict = **NO-GO** (ยัง audit ข้ออื่นต่อ แต่ตัดสิน NO-GO ไว้ก่อน)
- **[ควรทำ]** — advisory บันทึกเป็น ⚠️ ได้ ไม่ทำให้ verdict ตก แต่แจ้ง designer ใน report

"วิธีตรวจ" ในแต่ละข้อระบุ MCP tool ที่ Claude ใช้ verify (ตาม routing table ใน SKILL.md)

---

## 1. File hygiene

- [ ] **[ต้องผ่าน]** โครงสร้าง page ชัดเจนตามลำดับ: `Cover` → `✅ Ready for dev` → `WIP` → `Archive` — งานที่ส่งต้องอยู่ใน page `✅ Ready for dev` เท่านั้น
  วิธีตรวจ: `get_metadata` (Official) map page ทั้งไฟล์ แล้วเทียบชื่อ page กับ scope ที่ confirm ไว้ใน Phase 1
- [ ] **[ต้องผ่าน]** ตั้งชื่อ frame สื่อความหมาย (`Home / Empty`, `Checkout / Error`) ไม่ใช่ `Frame 42` และเรียงตาม flow ซ้าย→ขวา / บน→ล่าง
  วิธีตรวจ: `get_metadata` อ่านชื่อ + พิกัด frame ตรวจ default name ที่หลุดมา
- [ ] **[ควรทำ]** mark section/frame ที่ ready-for-dev ให้ชัด (สี section, prefix `✅`, หรือ status badge)
  วิธีตรวจ: `get_screenshot` (Official) ดูภาพรวม page + `figma_lint_design` (Console) หา section ที่ไม่มี status
- [ ] **[ควรทำ]** ไม่มี layer ขยะ / hidden layer ค้าง / group ซ้อนไร้ประโยชน์ใน frame ที่ส่ง
  วิธีตรวจ: `figma_lint_design` (Console) รายงาน hidden node + empty group; cross-check ด้วย `get_metadata`
- [ ] **[ควรทำ]** ไม่มี frame หลุด scope (WIP/Archive) ปนอยู่ใน page ที่ส่ง
  วิธีตรวจ: `get_metadata` เทียบ frame list กับ scope

---

## 2. Layout

- [ ] **[ต้องผ่าน]** ทุก frame และ container ใช้ auto-layout ไม่มีการวาง element แบบ absolute ที่ควรเป็น flow
  วิธีตรวจ: `figma_lint_design` (Console) flag frame ที่ไม่มี auto-layout; ยืนยันด้วย `get_design_context` (Official) per frame
- [ ] **[ต้องผ่าน]** ไม่มี detached instance — component ทุกตัวยัง link กับ main/library
  วิธีตรวจ: `figma_audit_design_system` (Console) รายงาน detached instance; cross-check `get_design_context`
- [ ] **[ควรทำ]** constraints / responsive resize ถูกต้อง (fill vs hug vs fixed ตรงตาม intent) ยืด frame แล้วไม่แตก
  วิธีตรวจ: `get_design_context` (Official) อ่าน layout sizing; `get_screenshot` ที่ 2 ขนาดถ้าคลุมเครือ
- [ ] **[ควรทำ]** spacing / padding ใช้ค่าจาก spacing scale ไม่ใช่ค่ามั่ว (เช่น 13px, 7px)
  วิธีตรวจ: `figma_lint_design` (Console) flag off-scale spacing; `get_variable_defs` เทียบ spacing token
- [ ] **[ควรทำ]** ไม่มี element ซ้อนทับผิดพลาด / overflow ออกนอก frame
  วิธีตรวจ: `get_screenshot` (Official) ตรวจสายตา + `figma_lint_design` (Console)

---

## 3. Tokens & styles

- [ ] **[ต้องผ่าน]** สี / typography / effects ผูก variable หรือ style ทั้งหมด — **ห้าม hardcode hex** หรือ raw font-size ลอย ๆ
  วิธีตรวจ: `get_variable_defs` (Official) ตรวจ binding ต่อ node; `figma_lint_design` (Console) flag hardcoded fill / detached style
- [ ] **[ต้องผ่าน]** typography ใช้ text style ที่ประกาศไว้ ไม่มี override size/weight/line-height นอก style
  วิธีตรวจ: `figma_audit_design_system` (Console) รายงาน text override; cross-check `get_variable_defs`
- [ ] **[ต้องผ่าน]** **dark mode ครบทุกจอ** และทำถูกหลัก (อ้าง Feel Lab #21):
  - dark surface base = `#121212` **ไม่ใช่ pure black** `#000000`
  - ยก elevation ด้วย **ความสว่างที่เพิ่มขึ้น** (lighter overlay) ไม่ใช่เงา/shadow
  - accent color **ลด saturation** ลงเมื่ออยู่บนพื้นมืด เพื่อไม่ให้สีจ้าเกิน
  วิธีตรวจ: `get_variable_defs` (Official) อ่านค่าใน dark mode collection เทียบ #121212 + saturation; `get_screenshot` ดู dark mode จริงต่อจอ
- [ ] **[ควรทำ]** ทุก variable มีค่าครบทุก mode (light / dark) ไม่มี mode ที่เว้นว่าง
  วิธีตรวจ: `get_variable_defs` (Official) ตรวจ mode coverage; `figma_audit_design_system` (Console)
- [ ] **[ควรทำ]** ชื่อ token สื่อความหมายเชิง semantic (`surface/elevated`, `text/muted`) ไม่ใช่ค่าดิบ (`gray-900`)
  วิธีตรวจ: `search_design_system` (Official) + `get_variable_defs` อ่านชื่อ token

---

## 4. Components & states

- [ ] **[ต้องผ่าน]** ใช้ library component ทุกที่ที่มี — ไม่ลอก/วาดใหม่เองทับของที่มีใน design system
  วิธีตรวจ: `search_design_system` (Official) หา component ที่ควรใช้; `figma_audit_design_system` (Console) flag local copy ที่ซ้ำกับ library
- [ ] **[ต้องผ่าน]** variants ครบทุก interactive state: **default / hover / pressed / focus / disabled** + **loading / empty / error** ตามบริบท
  วิธีตรวจ: `figma_audit_component_accessibility` (Console) รายงาน state ที่ขาด (โดยเฉพาะ focus); `get_design_context` (Official) อ่าน variant property ของ component set
- [ ] **[ต้องผ่าน]** ทุกจอ/component ที่ดึง async data ต้องระบุ **loading strategy** ชัดเจน — skeleton (แบบมี shimmer, Feel Lab #01) vs spinner — และมี design ของ state นั้นจริง
  วิธีตรวจ: `get_design_context` (Official) ตรวจว่ามี loading frame; `get_screenshot` ดู skeleton/spinner; บันทึกไว้ผูกกับ annotation Phase 4
- [ ] **[ควรทำ]** focus state ผ่านเกณฑ์ a11y (มี visible focus ring, contrast พอ)
  วิธีตรวจ: `figma_audit_component_accessibility` (Console) ตรวจ focus indicator + contrast
- [ ] **[ควรทำ]** interactive target มีขนาดแตะได้ ≥ 44×44px
  วิธีตรวจ: `figma_audit_component_accessibility` (Console) รายงาน touch target เล็กเกิน; `get_metadata` อ่านขนาด node

---

## 5. Assets

- [ ] **[ต้องผ่าน]** ผ่าน dry-run export จริง — export ทุก asset ใน scope สำเร็จและได้ชื่อไฟล์ถูกต้อง (validation pass ลบไฟล์ทิ้งหลังตรวจ)
  วิธีตรวจ: `download_assets` (Official) dry-run ทั้ง batch; download ล้มเหลว/ผิดชื่อ = ❌ ที่ข้อ asset นั้น
- [ ] **[ต้องผ่าน]** icon ทุกตัว flatten แล้ว และตั้ง export setting เป็น **SVG**
  วิธีตรวจ: `download_assets` (Official) ตรวจ output เป็น .svg; `get_metadata` ตรวจ node เป็น vector flatten แล้ว
- [ ] **[ควรทำ]** รูปภาพ raster ตั้ง export **1x / 2x / 3x** ครบ
  วิธีตรวจ: `download_assets` (Official) ตรวจว่ามี 3 scale ต่อ image node
- [ ] **[ควรทำ]** naming convention: **kebab-case** ชื่อสื่อความหมาย (`icon-cart-filled`, `hero-onboarding@2x`) ไม่ใช่ `image-3`
  วิธีตรวจ: `download_assets` (Official) อ่านชื่อไฟล์ที่ได้; `get_metadata` อ่าน export name ที่ตั้งบน node
- [ ] **[ควรทำ]** ไม่มี asset ซ้ำซ้อน / placeholder ที่ยังไม่แทนด้วยของจริง
  วิธีตรวจ: `get_screenshot` (Official) + `download_assets` เทียบ asset list

---

## 6. Content & edge cases

- [ ] **[ต้องผ่าน]** มี design ของ **empty / error / offline state** สำหรับทุกจอที่มี data หรือ network dependency
  วิธีตรวจ: `get_metadata` (Official) ตรวจว่ามี frame ของ state เหล่านี้; `get_screenshot` ยืนยันเนื้อหา
- [ ] **[ควรทำ]** ใช้ข้อความจริง (realistic content) ไม่ใช่ lorem ipsum หรือ placeholder ค้าง
  วิธีตรวจ: `get_design_context` (Official) อ่าน text content; `get_screenshot` ตรวจสายตา
- [ ] **[ควรทำ]** ครอบกรณีข้อความยาว / overflow — ชื่อยาว, ตัวเลขหลักเยอะ, truncation หรือ wrap ถูกต้อง
  วิธีตรวจ: `get_screenshot` (Official) ที่ frame มี long-content variant; `get_design_context` อ่าน truncation setting
- [ ] **[ควรทำ]** เผื่อความยาวภาษาอื่น (i18n) — เช่น เยอรมันยาวกว่า, ไทยสูงกว่า, RTL ถ้ารองรับ
  วิธีตรวจ: `get_screenshot` (Official) เทียบ frame หลายภาษาถ้ามี; `get_design_context` ตรวจ layout ยืดหยุ่น
- [ ] **[ควรทำ]** ตัวเลข / วันที่ / สกุลเงิน มี format ชัดเจนและตัวอย่าง edge (ค่า 0, ค่าติดลบ, ค่ามหาศาล)
  วิธีตรวจ: `get_design_context` (Official) อ่านตัวอย่างค่า; `get_screenshot` ยืนยัน

---

## 7. Logic annotations

- [ ] **[ต้องผ่าน]** ทุก interactive node มี annotation category `logic` เป็น**ภาษาอังกฤษ** ตาม `references/feellab-behaviors.md`
  วิธีตรวจ: `figma_get_annotations` (Console) อ่าน annotation ต่อ node เทียบกับรายการ interactive node จาก `get_metadata`
- [ ] **[ต้องผ่าน]** annotation ครอบอย่างน้อย **4 มิติ**: loading strategy, motion, gesture, feedback (ตามที่ applicable กับ node นั้น)
  วิธีตรวจ: `figma_get_annotations` (Console) ตรวจว่าแต่ละ node ที่เข้าเกณฑ์มีครบมิติที่เกี่ยวข้อง
- [ ] **[ต้องผ่าน]** ทุก annotation มี **ตัวเลขจริง** (ms / % / px / stiffness-damping / hex) — ห้ามเขียนลอย ๆ อย่าง "add a nice animation"
  วิธีตรวจ: `figma_get_annotations` (Console) อ่าน text ตรวจว่ามี concrete value + cite `(Feel Lab #NN)`
- [ ] **[ควรทำ]** หนึ่ง behavior หนึ่ง annotation — node ที่มี 3 พฤติกรรมมี 3 annotation ไม่ยัดรวมเป็นก้อนเดียว
  วิธีตรวจ: `figma_get_annotations` (Console) นับ annotation ต่อ node เทียบจำนวนพฤติกรรม
- [ ] **[ควรทำ]** ถ้าใช้ fallback (`[LOGIC]` prefix ใน default category เพราะไม่มี category `logic`) ต้อง flag ครบทุกอันใน report
  วิธีตรวจ: `figma_get_annotation_categories` + `figma_get_annotations` (Console) หา annotation ที่ขึ้นต้น `[LOGIC]`

---

## 8. Final QA

- [ ] **[ต้องผ่าน]** **designer เปิด Dev Mode รีวิว annotation ที่ Claude เขียนทั้งหมด** ก่อนถือว่า hand-off เสร็จ — นี่คือ gate สุดท้ายที่ปิดไม่ได้
  วิธีตรวจ: `figma_get_annotations` (Console) แสดงรายการ annotation ทั้งหมดให้ designer review; รอ designer ยืนยันใน Phase 5
- [ ] **[ควรทำ]** มี version note / changelog ในไฟล์ระบุว่ารอบนี้เปลี่ยนอะไร
  วิธีตรวจ: `get_metadata` (Official) + `get_screenshot` ตรวจ Cover/changelog frame
- [ ] **[ควรทำ]** ลิงก์ที่เกี่ยวข้อง (PRD, flow diagram, research) อยู่ใน description ของไฟล์หรือ frame
  วิธีตรวจ: `get_metadata` (Official) อ่าน description; `get_screenshot` ตรวจ Cover
- [ ] **[ควรทำ]** ผ่านการ lint / audit รอบสุดท้ายไม่มี ❌ ตกค้างที่ยังไม่ถูกบันทึกใน report
  วิธีตรวจ: `figma_lint_design` + `figma_audit_design_system` (Console) รันซ้ำปิดท้าย

---

## เกณฑ์ตัดสิน

- **GO** — ทุกข้อ **[ต้องผ่าน]** ผ่านครบทุกข้อ (✅) รวมถึง gate designer review ใน section 8
- **NO-GO** — มีข้อ **[ต้องผ่าน]** ค้างแม้เพียงข้อเดียว (❌) → รายงานจำนวนข้อที่ค้าง + node id + วิธีแก้เป็น to-do ของ designer

ข้อ **[ควรทำ]** ที่ยังไม่ผ่านไม่ทำให้ verdict ตก แต่ต้องแจ้งเป็น ⚠️ ใน report เพื่อให้ designer ตัดสินใจ
