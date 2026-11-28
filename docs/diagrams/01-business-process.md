# 01 — Business process (As-Is / To-Be)

ai-translation-web (Translation) คือเดโมฝั่ง client สำหรับแปลอังกฤษ/ไทยด้วยพจนานุกรมฝังในโค้ด 8 คำ ใช้โดยผู้เยี่ยมชม portfolio ไม่ใช่ระบบแปลภาษาจริง

Last reviewed: 2026-11-28 · commit `01fd5d1`

## As-Is (จากโค้ดวันนี้)

```mermaid
flowchart TD
  OPEN["เปิดหน้าเว็บ: ตัวอย่าง EN to TH แปลและแสดงผลทันที"] --> TR
  DIR["ผู้ใช้เลือกทิศทาง (โหลดวลีตัวอย่าง) / พิมพ์แก้ข้อความ (จำกัด 5000 ตัวอักษร) / กดปุ่มคำศัพท์ / Swap → คำนวณใหม่"] --> TR["translate: ตัดที่ 5000, แยกตามช่องว่าง, ตัดเครื่องหมายวรรคตอนรอบคำ"]
  TR --> LOOK{"คำอยู่ในพจนานุกรม 8 คำ?"}
  LOOK -->|"ใช่"| REP["แทนคำ (ไม่สนตัวพิมพ์ใหญ่เล็กฝั่งอังกฤษ) คงวรรคตอนและช่องว่าง"]
  LOOK -->|"ไม่"| KEEP["คงคำเดิม + ใส่ในรายการ unknown words (live region)"]
  REP --> OUT["แสดงในช่องเป้าหมาย"]
  KEEP --> OUT
  OUT --> SWAP["Swap: สลับทิศทาง และย้ายคำแปลมาเป็นต้นฉบับ"]
  MCP["POST /api/mcp: tools/call + params.name"] --> CHK{"name = translate: text เป็น string และ <= 5000 และ direction ถูก?"}
  CHK -->|"ไม่"| E400["JSON-RPC error -32602 (HTTP 400)"]
  CHK -->|"ใช่"| RES["ใช้ translate เดียวกัน แล้วคืนคำแปลเป็น JSON-RPC result ให้ผู้เรียก (ไม่ผ่านหน้าเว็บ)"]
  MCP -->|"name = get_dictionary (ไม่ตรวจ text)"| DICT["คืน entries และ reverse"]
```

Sources: `app/page.tsx`, `lib/translation.ts`, `app/api/mcp/route.ts`, `PRODUCT.md`

ข้อเท็จจริงจากโค้ด/เอกสาร:

- ไม่มี API แปลภาษา การจัดการไวยากรณ์/ลำดับคำ หรือการเก็บข้อมูล; reload แล้วหาย
- error ฝั่งเว็บและ server ไป Sentry เมื่อมี `NEXT_PUBLIC_SENTRY_DSN` (`lib/sentry.ts`); `PRODUCT.md` ว่าตั้งบน Vercel แล้ว [ต้องยืนยัน]
- deploy: Vercel project `bookchaowalit-translation-frontend` มี Git link ไป GitHub repo นี้ production branch `main` จึง push เข้า `main` แล้ว deploy (ตรวจผ่าน Vercel API 2026-11-28, ดู G1) แยกจาก CI; production ตอนนี้ = `main` HEAD ddaf5c8 ซึ่ง deploy ล่าสุดทำผ่าน Vercel CLI
- ข้อจำกัดใน `PRODUCT.md` §Known limits: layout 375x667 และ live region ที่ประกาศซ้ำทุกการพิมพ์

## To-Be

ไม่มี To-Be ที่เขียนไว้

## Gap

| ID | As-Is → To-Be | Status | Owner | Evidence |
|---|---|---|---|---|
| G1 | Vercel Git link ชี้ repo ชื่อเก่า push `main` จึงไม่ deploy (deploy ด้วย CLI เท่านั้น) → owner เชื่อม Vercel Git กับ repo นี้ | done | owner | `PRODUCT.md` §Live URL and deploy state (owner action D9); Vercel API 2026-11-28: project `bookchaowalit-translation-frontend` Git link → `bookchaowalit-website/ai-translation-web`, production branch `main` |
| G2 | ไม่มี To-Be ของกระบวนการ → owner กำหนด (หรือยืนยันว่าแอปนี้คงขอบเขตปัจจุบัน) | decide | owner | ไม่มีใน `PRODUCT.md` / `docs/` |

## Open questions

- ไม่มีคำถามค้างเรื่อง production ตามหลัง `main`: production = `main` HEAD ddaf5c8 (ตรวจ 2026-11-28)
