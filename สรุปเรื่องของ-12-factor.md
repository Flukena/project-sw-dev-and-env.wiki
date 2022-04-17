* Codebase
  * ในหนึ่งแอปควรมี แค่ 1 “Codebase” ไม่อย่างนั้นมันจะไม่ใช่ Application แต่เป็น System ที่มีหลาย Application แทน
* Dependencies
  * Application's Dependencies ต้องประกาศและแยกออกให้เด่นชัด
* Configuration
  * การตั้งค่าต่าง ๆ อย่างเช่นในส่วนของ Credentials, Database Connection Dtring ควรเก็บแยกไว้ในไฟล์ Environment (.env)
* External Services
  * การจัดการ Service ภายนอก ควรจัดการให้เป็น ทรัพยากรภายนอกของแอปพลิเคชัน
* Build / Release / Run
  * ขั้นตอนการ สร้าง ปล่อย และ สั่งทำงาน ควรแยกออกจากกันอย่างเด่นชัด
* Processes Application
  * ควรประกอบไปด้วยหลาย ๆ ขั้นตอน และ แต่ละขั้นตอนต้องเป็นแบบ Stateless และไม่ควรใช้ที่เก็บข้อมูลภายใน ข้อมูลที่จำเป็นควรจัดเก็บแบบ Stateful เช่น ฐานข้อมูล
* Port Binding
  * การแสดงผลของแอปพลิเคชันสู่ภายนอก ควรมีการเรียกใช้ Dependencies เฉพาะเจาะจง (เช่น HTTP Server) และให้บริการผ่าน Port
* Concurrency
  * สามารถปรับ Scale แบบ Horizontal พร้อมกับมี Processes Model
* Disposability
  * แต่ละขั้นตอนของ Application ต้องกำจัดทิ้งได้ (Disposable)
* Dev / Prod Parity
  * environments (ไฟล์ Config) ที่แตกต่างกันควรอยู่ให้ใกล้กันมากที่สุด
* Logs
  * ประวัติการทำงาน (Logs) ควรจัดการให้เป็นลำดับเวลาและอยู่ในรูปของตัวอักษร
* Admin processes
  * ขั้นตอนการทำงานของผู้ดูแล ควรเป็น One-Off (ทำครั้งเดียว) ไม่ควรมีขั้นตอนที่่ต้องทำต่อเนื่องยาว ๆ