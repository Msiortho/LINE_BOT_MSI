# MSI Ortho Academy LINE Bot

บอท LINE ที่ใช้ Gemini ตอบคำถามผู้สนใจคอร์สจาก Google Sheet FAQ (หัวคอลัมน์ คำถาม / คำตอบ)
และแจ้งเตือนในกลุ่ม LINE ของแอดมินเมื่อตอบไม่ได้ หรือมีคนต้องการสมัครเรียน

## Environment variables (Vercel)

| ชื่อ | เอามาจากไหน |
|---|---|
| `LINE_CHANNEL_ACCESS_TOKEN` | LINE Developers → channel → แท็บ Messaging API → Channel access token (long-lived) → Issue |
| `LINE_CHANNEL_SECRET` | LINE Developers → channel → แท็บ Basic settings → Channel secret |
| `GEMINI_API_KEY` | Google AI Studio |
| `SHEET_CSV_URL` | Google Sheet → File → Share → Publish to web → CSV |
| `STAFF_GROUP_ID` | (ไม่บังคับ) เชิญบอทเข้ากลุ่มแอดมิน แล้วพิมพ์ "รหัสกลุ่ม" |

Webhook URL: `https://<โดเมน>.vercel.app/api/line-webhook`
