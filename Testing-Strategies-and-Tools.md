# Tools
### Unit Testing

- Frontend : Cypress

- Backend : Jest

### Integration Testing

- Frontend : Cypress

- Backend : Jest

### Component Testing

- Frontend : Jest

### End-to-End Testing

- Frontend : Cypress

- Backend : Jest



# Frontend

<img src="https://file.fm/thumb_show.php?i=v8rnmcj45" width="400"/> <br/>
## Unit Testing <br/>
### Frontend
- ### Tasks.vue
  * ทดสอบว่าเมื่อดูส่วนของ Record จะเเสดง Task ทั้งหมดที่มีการบันทึกไว้เป็น Table
  * ทดสอบว่า Path ของ URL จะลงท้ายด้วย "/tasks"
  * ทดสอบว่าสามารถใช้งานฟังก์ชัน Show, Edit, Delete
- ### Show.vue
  * ทดสอบว่าเมื่อกด Show จะเเสดงข้อมูลทั้งหมดที่อยู่ใน Row ของ Task ที่เลือกเเละจะไม่สามารถเปลี่ยนเเปลงข้อมูลส่วนนี้ได้
  * ทดสอบว่ามีการเปลี่ยน Path ของ URL ที่มีตัวเลข ID + "/edit" เฉพาะของ Task นั้น
- ### Edit.vue
  * ทดสอบว่าเมื่อกด Edit จะเเสดงข้อมูลทั้งหมดที่อยู่ใน Row ของ Task ที่เลือกเเละสามารถเปลี่ยนเเปลงข้อมูลส่วนนี้เเล้วทำการบันทึกได้
  * ทดสอบว่ามีการเปลี่ยน Path ของ URL ที่ลงท้ายด้วยตัวเลข ID เฉพาะของ Task นั้น
  * ทดสอบว่าเมื่อกด Submit ข้อมูลที่เเสดงใน Row ของ Task ที่เลือกมีข้อมูลตรงกับ Input ทดสอบที่ป้อนเข้าไป
- ### New.vue
  * ทดสอบว่าเมื่อกด New จะเเสดง Form ที่ใช้ Input ทดสอบกรอกเข้าไปได้
  * ทดสอบว่ามีการเปลี่ยน Path ของ URL ที่ลงท้ายด้วย "/tasks/new"
  * ทดสอบว่าเมื่อกด Submit ข้อมูลของ Record ใหม่มีข้อมูลตรงกับ Input ทดสอบที่ป้อนเข้าไป
### Backend
   * เป็นการทดสอบการ query ของ mock up database ว่าสามารถ query แล้วได้ข้อมูลที่ถูกต้อง
## Components Testing <br/>
### Frontend
  * ทดสอบว่ามีการดึงข้อมูลจาก Database มาเเสดงหรือไม่
  * ทดสอบว่าสามารถเปลี่ยนหน้าเเสดงผลจากหน้า Record ไปหน้า New ได้
  * ทดสอบว่าเมื่อมีการกด Submit จากหน้า New หรือ Edit ข้อมูลนั้นจะได้รับการบันทึกลง Database
### Backend
  * เป็นการทดสอบการทำงานของ api โดยมีการเชื่อมต่อ mock up database
## End-to-End <br/>
  * ทดสอบการทำงานของระบบทั้งหมดว่าการทำงานติดขัดขั้นตอนใดหรือไม่ ทำงานได้ถูกต้องตามที่ออกเเบบไว้หรือไม่
  * เป็นการทดสอบการทำงานตลอดทั้ง flow 