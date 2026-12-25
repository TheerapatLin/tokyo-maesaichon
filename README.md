# tokyo-maesaichon

โปรเจกต์เกมที่พัฒนาด้วยแนวทางของ [BMad Method](https://github.com/bmad-code-org/BMAD-METHOD) และโมดูล [Game Dev Studio](https://github.com/bmad-code-org/bmad-module-game-dev-studio)

สถานะ: เพิ่งเริ่มต้น ยังไม่มีโค้ดเกม

## สิ่งที่ต้องมี

- [Claude Code](https://claude.com/claude-code)
- [Node.js](https://nodejs.org) 22 ขึ้นไป
- [Git](https://git-scm.com)
- [uv](https://docs.astral.sh/uv/) สำหรับรันสคริปต์ Python ของ BMad

## เริ่มใช้งาน

เปิด Claude Code ในโฟลเดอร์โปรเจกต์ แล้วใช้คำสั่งใดคำสั่งหนึ่ง

| คำสั่ง | ใช้ทำอะไร |
|---|---|
| `/bmad-help` | แนะนำว่าควรทำอะไรต่อ |
| `/gds-brainstorm-game` | ระดมไอเดียเกม |
| `/gds-gdd` | เขียนเอกสารออกแบบเกม |
| `/gds-quick-dev` | ลงมือทำต้นแบบ |

## โครงสร้างโฟลเดอร์

| โฟลเดอร์ | เนื้อหา |
|---|---|
| `_bmad/` | ระบบและค่าตั้งค่าของ BMad |
| `_bmad-output/` | เอกสารที่ BMad สร้าง |
| `docs/` | ความรู้และเอกสารอ้างอิงของโปรเจกต์ |
| `.claude/skills/` | สกิลสำหรับ Claude Code |

## หมายเหตุเรื่องเวอร์ชัน

โปรเจกต์นี้ใช้ BMad v6 เพราะ Game Dev Studio ยังไม่รองรับ v7 หากต้องติดตั้งใหม่ให้ใช้ `npx bmad-method@6 install`
