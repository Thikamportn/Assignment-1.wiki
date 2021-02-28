1. สร้าง Job ขึ้นมา โดยเลือกที่ New Item
![](https://github.com/Thikamportn/Assignment-1/blob/master/image_jenkins/jenkins/1.PNG)

2. ตั้งชื่อ Job และ เลือก Freestyle project
![](https://github.com/Thikamportn/Assignment-1/blob/master/image_jenkins/jenkins/2.PNG)

3. เมื่อกด OK เรียบร้อยแล้วให้กรอกรายละเอียดและเลือกหัวข้อ Source Code Management ให้เลือกช่อง Git
![](https://github.com/Thikamportn/Assignment-1/blob/master/image_jenkins/jenkins/3.PNG)
ให้เรานำ URL ของ Git ที่เรานำไฟล์ Java ไปอัพไว้มาใส่ในช่อง Repository URL

4. Build (Execute Windows batch command) และกด Save
![](https://github.com/Thikamportn/Assignment-1/blob/master/image_jenkins/jenkins/4.PNG)

5. มายังหน้า workspace จะมีไฟล์ Hello.java
![](https://github.com/Thikamportn/Assignment-1/blob/master/image_jenkins/jenkins/5.PNG)

6. กด Build Now และกดที่ #1 ใน Build History
![](https://github.com/Thikamportn/Assignment-1/blob/master/image_jenkins/jenkins/6.PNG)

7. ผลลัพธ์ที่ได้
![](https://github.com/Thikamportn/Assignment-1/blob/master/image_jenkins/jenkins/7.PNG)

8. สร้างอีก Job ชื่อว่า RobotTest เพื่อทดสอบ RobotFramework
![](https://github.com/Thikamportn/Assignment-1/blob/master/image_jenkins/jenkins/8.PNG)

9. ไปที่ Configure และในช่อง Source Code Management ทำตามเหมือนขั้นตอนที่ 3

10.  เพิ่ม Build (Execute Windows batch command)
![](https://github.com/Thikamportn/Assignment-1/blob/master/image_jenkins/jenkins/9.PNG)

11. เพิ่ม Build (Post-build Actions) เลิอก Publish Robot Framework test results กด Advanced
![](https://github.com/Thikamportn/Assignment-1/blob/master/image_jenkins/jenkins/10.PNG)

12. กรอกรายละเอียดให้ครบ

13. ผลลัพธ์ที่ได้
![](https://github.com/Thikamportn/Assignment-1/blob/master/image_jenkins/jenkins/11.PNG)