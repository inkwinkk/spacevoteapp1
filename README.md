# E-Vote — Prototype แอป EduPass

Prototype แบบกดเล่นได้ ใช้ Mood Board **Blue 01** (ฟ้า #01568D · เหลือง #FFCC03 · Anuphan)
เป็นเว็บ static ไม่มีขั้นตอน build

## หน้าจอ
- `#home` — EduPass · หน้าแรก
- `#apps` — EduPass · e-Vote
- `#mlist` — รายการลงคะแนน
- `#mdetail` — รายละเอียดการเลือกตั้ง
- `#mcand` — รายชื่อผู้สมัคร
- `#mdoc` — เอกสารแนะนำตัว
- `#mselect` — เลือกผู้สมัคร
- `#mreview` — ตรวจทานบัตร
- `#mconfirm` — ยืนยันการส่งบัตร
- `#msuccess` — ส่งบัตรสำเร็จ
- `#mvoted` — รายการหลังลงคะแนน
- `#msec` — ข้อมูลความปลอดภัย

## ทดลองบนเครื่อง
```bash
npx serve .
```

## Deploy ขึ้น Vercel
1. สร้าง repo ว่างบน GitHub แล้ว push
   ```bash
   git remote add origin https://github.com/<บัญชี>/spacevote-app.git
   git push -u origin main
   ```
2. vercel.com → Add New… → Project → Import repo → Framework Preset: **Other**, Build Command: เว้นว่าง → Deploy
   (หรือรัน `npx vercel --prod` ในโฟลเดอร์นี้)

> ข้อมูลผู้สมัคร ผู้ใช้ และคะแนนเป็นข้อมูลตัวอย่าง (mockup)
