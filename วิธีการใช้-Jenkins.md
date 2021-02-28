1. สร้าง Job ขึ้นมา โดยเลือกที่ New Item


2. ตั้งชื่อ Job และ เลือก Freestyle project


3. เมื่อกด OK เรียบร้อยแล้วให้กรอกรายละเอียดและเลือกหัวข้อ Source Code Management ให้เลือกช่อง Git

ให้เรานำ URL ของ Git ที่เรานำไฟล์ Java ไปอัพไว้มาใส่ในช่อง Repository URL

4. Build (Execute Windows batch command) และกด Save


5. มายังหน้า workspace จะมีไฟล์ Hello.java

6. กด Build Now และกดที่ #1 ใน Build History


7. ผลลัพธ์ที่ได้


8. สร้างอีก Job ชื่อว่า RobotTest


9. ในช่อง Source Code Management ทำตามเหมือนขั้นตอนที่ 3


10.  เพิ่ม Build (Execute Windows batch command)


11. เพิ่ม Build (Post-build Actions) เลิอก Publish Robot Framework test results กด Advanced


12. กรอกรายละเอียดให้ครบ


13. ผลลัพธ์ที่ได้
