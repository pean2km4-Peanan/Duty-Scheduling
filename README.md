# PEA NAN – Duty Scheduling System

ระบบต้นแบบสำหรับลงทะเบียนความประสงค์เข้าเวร 5 วันภายในสัปดาห์เดียวกัน และจัดตารางเวรโดยผู้ดูแล

## เว็บไซต์
- `index.html` คือหน้าเว็บไซต์สำหรับเปิดผ่าน GitHub Pages
- พนักงานกรอกชื่อ นามสกุล รหัสพนักงาน และเลือกสังกัดการไฟฟ้า
- เลือกวันที่ 5 วันในสัปดาห์จันทร์–อาทิตย์ พร้อมกะในแต่ละวัน
- ผู้จัดเวรดูคำขอ จัดหรือสลับพนักงาน และบันทึกเหตุผล

## สถานะการเชื่อมต่อ
การเปิด `index.html` ผ่าน GitHub Pages เป็น **โหมดสาธิต** และเก็บข้อมูลทดลองใน localStorage ของเบราว์เซอร์เท่านั้น ไม่ได้ส่งข้อมูลลง Google Sheets

ไฟล์ต้นฉบับใช้งานกับ Google Apps Script ได้โดยอาศัย `google.script.run` ภายใน Apps Script HTML Service แต่การนำไฟล์ไปวางบน GitHub Pages **ไม่ทำให้ Apps Script ทำงานโดยอัตโนมัติ** ต้องติดตั้ง backend และออกแบบการพิสูจน์ตัวตน/สิทธิ์ก่อนใช้งานจริง ห้ามเปิดเผยข้อมูลพนักงานผ่าน public static hosting

## เปิด GitHub Pages
ไปที่ Repository → Settings → Pages → Build and deployment → Deploy from a branch → `main` → `/(root)` → Save

เมื่อเปิดใช้งานแล้ว เว็บไซต์โดยทั่วไปจะอยู่ที่ `https://pean2km4-peanan.github.io/Duty-Scheduling/` (ตรวจสอบลิงก์จริงจากหน้า Pages)
