# IMAGINE CITY — Ready to Run

## เปิดใช้งานใน VS Code
1. แตกไฟล์ ZIP นี้ลงในโฟลเดอร์ใหม่
2. เปิด VS Code แล้วเลือก **File → Open Folder...**
3. เลือกโฟลเดอร์ `imagine-city-vscode`
4. เปิด `index.html` แล้วกด **Go Live** (ต้องติดตั้งส่วนเสริม Live Server)
5. หากหน้าเว็บยังเป็นเวอร์ชันเก่า ให้กด `Ctrl + Shift + R` ในเบราว์เซอร์

## ไฟล์สำคัญ
- `index.html` — โครงสร้างหน้าเว็บไซต์
- `style.css` — รูปแบบและการจัดวาง
- `script.js` — ระบบคำถาม คะแนน และผลลัพธ์
- `city-radial-panel.png` — ภาพกราฟิกพื้นหลังใหม่สำหรับส่วนแนะนำเมือง พร้อมป้าย DGA, DGD, AFX, IGD และ DEN
- `characters-lineup.png` — ภาพต้นฉบับตัวละครทั้ง 5 ตัวตามที่ผู้ใช้ส่งมา
- `ending-dga.png`, `ending-dgd.png`, `ending-igd.png`, `ending-afx.png`, `ending-den.png` — ภาพครอปแยกจากต้นฉบับสำหรับหน้าผลลัพธ์ โดยไม่ได้วาดใหม่หรือเปลี่ยนดีไซน์

ภาพตัวละครจะแสดงตามสาขาที่ได้ในหน้าผลลัพธ์ และแสดงคู่กันเมื่อได้ผลลัพธ์แบบผสมสองสาขา

หมายเหตุ: โปรเจกต์นี้เป็นเว็บไซต์ Front-end แบบไม่ต้องติดตั้งแพ็กเกจเพิ่มเติม และข้อมูลฟอร์มยังไม่ได้เชื่อมต่อฐานข้อมูล


## Background update
The quiz uses the new pastel cyan/lavender Imagine City cityscape as its full-screen background. The background gradually gains color as the player progresses through the 11 scenes. The question and answer panel remains centered for easier selection.

## Chapter transition screens
The journey now includes dedicated interstitial screens for Chapters 1–5, plus a final reveal screen before the result. The flow follows the assignment structure: Chapter 1 (3 scenes), Chapter 2 (3 scenes), Chapter 3 (district selection and skill gate), Chapter 4 (2 scenes), and Chapter 5 (2 scenes). Each transition has a short story introduction, chapter progress markers, and a clear continue button. The district selection now appears after Chapter 2, in the Chapter 3 position.

## Opening intro page
A new opening message page now appears before the original Imagine City title screen. The flow is: welcome message → original title screen → Chapter 1. Restarting the journey returns to the welcome message.
