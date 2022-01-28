## บัญชีผู้ใช้
## User Flow <br/>
<img src="https://scontent.xx.fbcdn.net/v/t1.15752-9/p206x206/271469550_351788189816725_1969535353212235547_n.png?_nc_cat=100&ccb=1-5&_nc_sid=aee45a&_nc_ohc=UZu3xFIaG2UAX8cxYXj&_nc_ad=z-m&_nc_cid=0&_nc_ht=scontent.xx&oh=03_AVK8DkkL5Ryh0A2hHPoCCYABXz9UGCgzxNHAdkxN5tImQw&oe=62109027" width="400"/> <br/> 

1. Customer เข้าใช้งานที่ Main Page ดูข้อมูลต่างๆของเหรียญ
2. Customer ไปที่หน้าข้อมูลผู้ใช้เพื่อตรวจสอบรายละเอียดของตนเองเช่น ชื่อ นามสกุล ยอดเงินภายในบัญชี
3. Customer สามารถแก้ไขข้อมูลส่วนตัวได้อีกทั้งยังสามารถเปลี่ยนรหัสผ่านโดยต้องทำการกรอกรายละเอียดให้ครบถ้วนและถูกต้อง
4. กดยืนยันการเปลี่ยนรหัสผ่าน เพื่อดำเนินการให้เสร็จสิ้น

## UI Flow <br/> 
1. Main Page : ในหน้า Main Page จะเป็นหน้าแรกที่ customer จะพบก่อนที่จะไปยังหน้าถัดไปอีกทั้งภายในหน้านี้ customer สามารถดู trend ของตลาดได้ <br/>
<img src="https://scontent.xx.fbcdn.net/v/t1.15752-9/s370x247/272464831_652704642524702_5002407129009229999_n.png?_nc_cat=109&ccb=1-5&_nc_sid=aee45a&_nc_ohc=Vz-0kD1XEZwAX9PVo6H&_nc_ad=z-m&_nc_cid=0&_nc_ht=scontent.xx&oh=03_AVJaFm7X9DRRKYtNE1WQuFMhHNp62U4yvIunV9XFBh4ZUQ&oe=62134E65" width="250"/> <br/>

2. User Account Page : ภายในหน้า User Account ทาง customer สามารถตรวจสอบข้อมูลของตนทั้ง ชื่อ นามสกุล รูปโปรไฟล์ และ account balance <br/>
<img src="https://scontent.xx.fbcdn.net/v/t1.15752-9/s370x247/271836914_474992927526862_328296489439885496_n.png?_nc_cat=107&ccb=1-5&_nc_sid=aee45a&_nc_ohc=yfspkffGLNQAX9FZ_Fm&_nc_ad=z-m&_nc_cid=0&_nc_ht=scontent.xx&oh=03_AVIW-7c7qjepmv6sUp1M_WUrLGRkFbwCdfiTsoTOA9LN-w&oe=62121FB2" width="400"/> <br/>

3. Edit User Information Page : หน้า Edit User Information คือหน้าที่ customer จะสามารถแก้ไขข้อมูลของตนได้ทั้งในส่วนของ ชื่อ นามสกุลและรูปโปรไฟล์ <br/>
<img src="https://scontent.xx.fbcdn.net/v/t1.15752-9/s370x247/272046257_335727761816988_7487156076306327305_n.png?_nc_cat=109&ccb=1-5&_nc_sid=aee45a&_nc_ohc=2XqZVvZyyHAAX-CzpWK&_nc_ad=z-m&_nc_cid=0&_nc_ht=scontent.xx&oh=03_AVI6Ru9wzK5Ea5owYqFeJ2VE7BWXVi2pFIHInB-970rnTg&oe=62130765" width="400"/> <br/>

4. Password Changer Page : ในหน้าเปลี่ยนรหัสผ่านนั้น customer สามารถจะสามารถเปลี่ยนรหัสผ่านได้แต่ต้องกรอกรายละเอียดให้ครบถ้วน ทั้งรหัสผ่านเก่าและรหัสผ่านใหม่จะต้องเหมือนกันทั้งสองช่อง เพื่อที่จะให้การเปลี่ยนรหัสผ่านนั้นเสร็จสิ้นไปด้วยดี <br/>
<img src="https://scontent.fbkk9-2.fna.fbcdn.net/v/t1.15752-9/271461664_330156515657690_4711775944972251534_n.png?_nc_cat=109&ccb=1-5&_nc_sid=ae9488&_nc_ohc=y1cw_Sm0i0QAX8jq_fc&_nc_ht=scontent.fbkk9-2.fna&oh=03_AVIe6yTz5_vd5qzbcyzrqeFMtaguV4q8mk64OME0ZYc4Tg&oe=6212CABA" width="400"/> <br/>

## Technical

## Frontend
1. Main Page : ในหน้า Main Page จะเป็นหน้าแรกที่ customer จะพบก่อนที่จะไปยังหน้าถัดไปอีกทั้งภายในหน้านี้ customer สามารถดู trend ของตลาดได้ <br/>
<img src="https://scontent.xx.fbcdn.net/v/t1.15752-9/s370x247/272464831_652704642524702_5002407129009229999_n.png?_nc_cat=109&ccb=1-5&_nc_sid=aee45a&_nc_ohc=Vz-0kD1XEZwAX9PVo6H&_nc_ad=z-m&_nc_cid=0&_nc_ht=scontent.xx&oh=03_AVJaFm7X9DRRKYtNE1WQuFMhHNp62U4yvIunV9XFBh4ZUQ&oe=62134E65" width="250"/> <br/>

2. User Account Page : ภายในหน้า User Account ทาง customer สามารถตรวจสอบข้อมูลของตนทั้ง ชื่อ นามสกุล รูปโปรไฟล์ และ account balance <br/>
<img src="https://scontent.xx.fbcdn.net/v/t1.15752-9/s370x247/271836914_474992927526862_328296489439885496_n.png?_nc_cat=107&ccb=1-5&_nc_sid=aee45a&_nc_ohc=yfspkffGLNQAX9FZ_Fm&_nc_ad=z-m&_nc_cid=0&_nc_ht=scontent.xx&oh=03_AVIW-7c7qjepmv6sUp1M_WUrLGRkFbwCdfiTsoTOA9LN-w&oe=62121FB2" width="400"/> <br/>

3. Edit User Information Page : หน้า Edit User Information คือหน้าที่ customer จะสามารถแก้ไขข้อมูลของตนได้ทั้งในส่วนของ ชื่อ นามสกุลและรูปโปรไฟล์ <br/>
<img src="https://scontent.xx.fbcdn.net/v/t1.15752-9/s370x247/272046257_335727761816988_7487156076306327305_n.png?_nc_cat=109&ccb=1-5&_nc_sid=aee45a&_nc_ohc=2XqZVvZyyHAAX-CzpWK&_nc_ad=z-m&_nc_cid=0&_nc_ht=scontent.xx&oh=03_AVI6Ru9wzK5Ea5owYqFeJ2VE7BWXVi2pFIHInB-970rnTg&oe=62130765" width="400"/> <br/>

4. Password Changer Page : ในหน้าเปลี่ยนรหัสผ่านนั้น customer สามารถจะสามารถเปลี่ยนรหัสผ่านได้แต่ต้องกรอกรายละเอียดให้ครบถ้วน ทั้งรหัสผ่านเก่าและรหัสผ่านใหม่จะต้องเหมือนกันทั้งสองช่อง เพื่อที่จะให้การเปลี่ยนรหัสผ่านนั้นเสร็จสิ้นไปด้วยดี <br/>
<img src="https://scontent.fbkk9-2.fna.fbcdn.net/v/t1.15752-9/271461664_330156515657690_4711775944972251534_n.png?_nc_cat=109&ccb=1-5&_nc_sid=ae9488&_nc_ohc=y1cw_Sm0i0QAX8jq_fc&_nc_ht=scontent.fbkk9-2.fna&oh=03_AVIe6yTz5_vd5qzbcyzrqeFMtaguV4q8mk64OME0ZYc4Tg&oe=6212CABA" width="400"/> <br/>

## Acceptance Test

| Test Topic  | Test Output |
| ------------- | ------------- |
| กดจากหน้า Main Page ไปหน้า User Account  | PASS  |
| ข้อมูลที่แสดงนั้นถูกต้องและครบถ้วน  | PASS  |
| แก้ไขข้อมูล ภายในหน้า Edit Account แบบกรอกข้อมูลครบถ้วน  | PASS  |
| แก้ไขข้อมูล ภายในหน้า Edit Account แบบกรอกข้อมูลไม่ครบ  | Failed Error Message : กรุณากรอกข้อมูลในครบก่อนกดยืนยัน  |
| เปลี่ยนรหัสผ่านโดยกรอกตรงเงื่อนไขทั้งหมด  | PASS  |
| เปลี่ยนรหัสผ่านโดยกรอกตรงเงื่อนไขทั้งหมด แต่รหัสผ่านใหม่ไม่ตรงกัน  | Failed Error Message : กรุณากรอกรหัสผ่านใหม่ให้ตรงกัน |
| เปลี่ยนรหัสผ่านโดยกรอกไม่ตรงเงื่อนไข แต่รหัสผ่านใหม่ตรงกัน  | Failed Error Message : กรุณากรอกตั้งค่ารหัสให้ตรงกับเงื่อนไขที่กำหนด |