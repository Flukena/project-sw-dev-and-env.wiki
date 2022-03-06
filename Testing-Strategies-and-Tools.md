# Unit Testing <br/>
<img src="https://file.fm/thumb_show.php?i=v8rnmcj45" width="400"/> <br/>
Frontend
- ## Edit.vue
  * เมื่อกด Edit จะเเสดงข้อมูลทั้งหมดที่อยู่ใน Row ของ Task ที่เราเลือก ผู้ใช้งานสามารถเปลี่ยนเเปลงข้อมูลส่วนนี้เเล้วทำการบันทึกได้
  * มีการเปลี่ยน Path ของ URL ที่ลงท้ายด้วยตัวเลข ID เฉพาะของ Task นั้น
- ## New.vue
- ## Show.vue
  * เมื่อกด Show จะเเสดงข้อมูลทั้งหมดที่อยู่ใน Row ของ Task ที่เราเลือก ผู้ใช้งานจะไม่สามารถเปลี่ยนเเปลงข้อมูลส่วนนี้ได้
  * มีการเปลี่ยน Path ของ URL ที่มีตัวเลข ID + "/edit" เฉพาะของ Task นั้น
- ## Tasks.vue
Backend
- Service Center Service
- Review Service
Integration Testing
Frontend
- Edit.vue
- New.vue
- Show.vue
- Tasks.vue

Backend
- Service Module
- Review Module
Component Testing
- ทดสอบ (ว่าสามารถส่งข้อมูลได้มั้ย)
End-to-End

Frontend
ทดสอบการทำงานของทั้งระบบว่าทำงานถูกต้องหรือไม่
Backend
ทดสอบว่าทุก function ที่ถูกเรียกใช้ใน Flow ทำงานถูกต้องหรือไม่