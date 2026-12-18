# ระบบบริหารกิจการนักเรียน — PWA

แอปติดตั้งได้ (PWA) ที่ห่อหน้าเว็บ Apps Script ไว้ โฮสต์ฟรีบน GitHub Pages

## ขั้นตอน
1. สร้าง repository ใหม่บน GitHub (เช่น `student-affairs-hub`) แล้วอัปโหลดไฟล์ทั้งหมดในโฟลเดอร์นี้ (รวม `.nojekyll`)
2. แก้ `config.js` ใส่ URL ของ Web App (ลงท้าย `/exec`)
3. GitHub → Settings → Pages → Source: **Deploy from a branch** → Branch: `main` / `(root)` → Save
4. รอ 1–2 นาที เปิด `https://<ชื่อผู้ใช้>.github.io/<ชื่อ repo>/`
5. ติดตั้ง: Android/Chrome กด "ติดตั้ง" · iPhone/Safari กดแชร์ → เพิ่มลงในหน้าจอโฮม

## ข้อควรรู้
- Apps Script ต้อง Deploy แบบ **Execute as: Me** และ **Who has access: Anyone** มิฉะนั้นจะแสดงในเฟรมไม่ได้
- แก้โค้ดใน Apps Script แล้วต้อง Deploy เป็น New version (URL `/exec` เดิมใช้ต่อได้)
- เปลี่ยนไฟล์ในแอปนี้แล้ว ให้แก้ `VERSION` ใน `sw.js` เพื่อให้เครื่องผู้ใช้รีเฟรชแคช
- ไอคอนแอปอยู่ที่โฟลเดอร์ `icons/` (192, 512 และ maskable 512) ใช้ตราระบบบริหารกิจการนักเรียนแล้ว
