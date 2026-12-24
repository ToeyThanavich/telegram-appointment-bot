# Telegram APM Scheduler (n8n)

ระบบนัดหมายผ่าน Telegram สร้างด้วย n8n บันทึกข้อมูลลง Google Sheets และแจ้งเตือนก่อนถึงเวลานัด 30 นาที

## ความสามารถ

- พิมพ์ `/apm` ในแชทเพื่อรับปุ่มเปิดฟอร์มนัดหมาย
- กรอกเรื่อง วัน เวลา (24 ชั่วโมง) ผู้แจ้ง ผู้เกี่ยวข้อง และรายละเอียด
- บันทึกลง Google Sheets และส่งข้อความแจ้งในแชท
- ส่งฟอร์มจากลิงก์เดิมซ้ำเป็นการเลื่อนนัด (อัปเดตแถวเดิมด้วย `apm_id`)
- ตรวจทุก 1 นาที และแจ้งเตือนล่วงหน้า 30 นาที

## ภาพหน้าฟอร์ม

| นัดหมายใหม่ | เลื่อนนัด (เปิดลิงก์เดิมหลังบันทึกแล้ว) |
|---|---|
| ![ฟอร์มนัดหมาย](docs/images/01-new-appointment.png) | ![ฟอร์มเลื่อนนัด](docs/images/02-reschedule.png) |

เมื่อบันทึกการเลื่อนนัดสำเร็จ

<img src="docs/images/03-reschedule-success.png" alt="บันทึกการเลื่อนนัดสำเร็จ" width="400">

## โครงสร้างไฟล์

```
├── README.md
├── .gitignore
├── workflow/workflow.json
├── examples/APM_workspace_sample.xlsx
└── docs/images/
```

## การทำงาน

```mermaid
flowchart LR
  A[/apm ใน Telegram/] --> B[ปุ่มเปิดฟอร์ม] --> C[HTML Form] --> D[Webhook apm-submit]
  D --> E[(Google Sheets)]
  D --> F[ข้อความแจ้งใน Telegram]
  G[ทุก 1 นาที] --> E --> H[เตือนก่อน 30 นาที]
```

## สิ่งที่ต้องมี

- n8n ที่เข้าถึงได้ผ่าน HTTPS
- Telegram Bot (สร้างจาก @BotFather)
- Google Sheet และ Google Service Account ที่เปิดใช้ Google Sheets API

## การติดตั้ง

1. สร้าง Google Sheet โดยให้แถวแรกเป็นหัวตารางดังนี้

   `apm_id, appointment_date, appointment_time, reason, tg_user_id, status, tg_username, tg_participants, description, chat_id, chat_name, is_notified`

   ดูข้อมูลสมมติได้ที่ `examples/APM_workspace_sample.xlsx`

2. แชร์ชีตให้อีเมลของ Service Account (สิทธิ์ Editor)
3. Import ไฟล์ `workflow/workflow.json` เข้า n8n
4. สร้าง credential ใน n8n (Telegram API และ Google Service Account) แล้วเลือกให้ทุกโหนดที่ต้องใช้
5. แทนค่าต่อไปนี้ในโหนดต่าง ๆ

   | ค่า | ความหมาย |
   |---|---|
   | `YOUR_N8N_DOMAIN` | โดเมนของ n8n |
   | `YOUR_SPREADSHEET_ID` | ID ของ Google Sheet |
   | `YOUR_CHAT_ID` | Chat ID สำรอง กรณีฟอร์มไม่ส่งค่ามา |

6. ตรวจว่าโหนด Google Sheets เลือกแท็บถูกต้อง แล้ว Activate workflow

## ข้อจำกัด

- ปุ่มปัจจุบันเป็นลิงก์ URL ธรรมดา ทุกคนที่กดปุ่มเดียวกันจึงได้ `apm_id` เดียวกัน และอาจเขียนทับนัดของกัน การแยกตามผู้ใช้ต้องตั้งค่าเป็น Telegram Mini App
- Webhook ยังไม่มีการยืนยันตัวตน ควรตรวจสอบ Telegram `initData` ฝั่ง server ก่อนใช้งานจริง
- เวลานัดอ้างอิงเขตเวลา Asia/Bangkok

## ความปลอดภัย

ห้าม commit bot token, ไฟล์ key ของ Service Account หรือข้อมูลนัดหมายจริงลง repository
