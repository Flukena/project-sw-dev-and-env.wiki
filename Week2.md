# # All Feature
## บัญชีแบบง่าย
### User Flow <br/>
<img src="https://fv2-3.failiem.lv/thumb_show.php?i=v3ucd9us2&view" width="400"/> <br/>

### UI Flow <br/>
<img src="https://files.fm/thumb_show.php?i=bf69vsstt" width="400"/> <br/>

1. Main Page : 
เป็นหน้าเเรกที่ผู้ใช้งานเข้ามาเเล้วจะเห็นในส่วนของเหรียญต่างๆ โดยบอกทั้งหมดที่มี ไม่ได้เฉพาะเจาะจง <br/>
<img src="https://files.fm/thumb_show.php?i=g2b5hu3u6" width="400"/> <br/>

2. Your Assets : 
เป็นหน้าในส่วนที่ผู้ใช้งานจะสามารถดูข้อมูลของเหรียญที่ตนเองได้มีการครอบครอง โดยบอกข้อมูลทำคัญต่างๆเช่น มูลค่า, จำนวนเหรียญ, สัดส่วนการถือเหรียญ, อัตราการกำไร/ขาดทุน, มูลค่า ณ ปัจจุบัน เเละอื่นๆ <br/>
<img src="https://files.fm/thumb_show.php?i=farjwdwzf" width="400"/> <br/>

### Acceptance Test 

| Test Topic  | Test Output |
| ------------- | ------------- |
| กดจากหน้า Main Page ไปหน้า Portfolio  | PASS  |
| เพิ่มเหรียญตัวใหม่โดยใส่ชื่อของเหรียญถูกต้อง  | PASS  |
| เพิ่มเหรียญตัวใหม่โดยใส่ชื่อของเหรียญไม่ถูกต้อง  | Failed Error Message : ไม่มีข้อมูลของเหรียญนี้  |
| เเก้ไขเหรียญที่ตนเองกำลังครอบครองโดยใส่จำนวนเลขถูกต้อง ไม่ใช่อักขระเเบบอื่น  | PASS  |
| เเก้ไขเหรียญที่ตนเองกำลังครอบครองโดยใส่จำนวนเลขไม่ถูกต้อง ผู้ใช้งานใส่เป็นอักขระอื่นที่ไม่ใช่ตัวเลข  | Failed Error Message : กรุณาระบุจำนวนเหรียญเป็นตัวเลขเท่านั้น |
| ทำการลบข้อมูลของเหรียญที่ไม่ต้องการเเล้ว โดยมีการยืนยัน | PASS |

## ดูข้อมูลของเหรียญ
### User Flow <br/>
<img src="https://files.fm/thumb_show.php?i=49nr6ewyh" width="400"/> <br/>



### UI Flow <br/>
<img src="https://files.fm/thumb_show.php?i=72gwc53yh" width="400"/> <br/>

1. Main Page : ในหน้า Main Page จะเป็นหน้าแรกที่ customer จะพบโดยในส่วนของหน้านี้จะมีไว้ใช้แสดงในส่วนของหน้า Main จะมีการแสดงข้อมูลข้อมูลของเหรียญที่ผู้ใช้มีการเลือกไว้ดูก่อน <br/>
<img src="https://files.fm/thumb_show.php?i=29dyc9zny" width="400"/> <br/>

2. Coin Page : ในหน้า Coin Page โดยในส่งนของหน้านี้จะเป็นหน้าที่มีการแสดงในส่วนของข้อมูลของเหรียญนั้นๆ <br/>
<img src="https://files.fm/thumb_show.php?i=kekw6ergy" width="400"/> <br/>

3. Search Coin Page : โดยเราจะสามารถหาข้อมูลของเหรียญได้จากการหาชื่อ <br/> 
<img src="https://files.fm/thumb_show.php?i=ktyawdrus" width="400"/> <br/>

### Acceptance Test

| Test Topic  | Test Output |
| ------------- | ------------- |
| กดจากหน้า Main Page ไปหน้า Coin Page  | PASS  |
| ค้นหาข้อมูลเหรียญ โดยมีข้อมูลเหรียญนั้น  | PASS  |
| ค้นหาข้อมูลเหรียญ โดยไม่มีข้อมูลเหรียญนั้น  | Failed Error Message : ไม่มีข้อมูลของเหรียญนี้  |
| เเสดงข้อมูลของเหรียญที่ค้นหา  | PASS  |

## บัญชีผู้ใช้
### User Flow <br/> 
<img src="https://scontent.xx.fbcdn.net/v/t1.15752-9/p206x206/271469550_351788189816725_1969535353212235547_n.png?_nc_cat=100&ccb=1-5&_nc_sid=aee45a&_nc_ohc=UZu3xFIaG2UAX8cxYXj&_nc_ad=z-m&_nc_cid=0&_nc_ht=scontent.xx&oh=03_AVK8DkkL5Ryh0A2hHPoCCYABXz9UGCgzxNHAdkxN5tImQw&oe=62109027" width="400"/> <br/> 

### UI Flow <br/> 
1. Main Page : ในหน้า Main Page จะเป็นหน้าแรกที่ customer จะพบก่อนที่จะไปยังหน้าถัดไปอีกทั้งภายในหน้านี้ customer สามารถดู trend ของตลาดได้ <br/>
<img src="https://scontent.xx.fbcdn.net/v/t1.15752-9/s370x247/272464831_652704642524702_5002407129009229999_n.png?_nc_cat=109&ccb=1-5&_nc_sid=aee45a&_nc_ohc=Vz-0kD1XEZwAX9PVo6H&_nc_ad=z-m&_nc_cid=0&_nc_ht=scontent.xx&oh=03_AVJaFm7X9DRRKYtNE1WQuFMhHNp62U4yvIunV9XFBh4ZUQ&oe=62134E65" width="250"/> <br/>

2. User Account Page : ภายในหน้า User Account ทาง customer สามารถตรวจสอบข้อมูลของตนทั้ง ชื่อ นามสกุล รูปโปรไฟล์ และ account balance <br/>
<img src="https://scontent.xx.fbcdn.net/v/t1.15752-9/s370x247/271836914_474992927526862_328296489439885496_n.png?_nc_cat=107&ccb=1-5&_nc_sid=aee45a&_nc_ohc=yfspkffGLNQAX9FZ_Fm&_nc_ad=z-m&_nc_cid=0&_nc_ht=scontent.xx&oh=03_AVIW-7c7qjepmv6sUp1M_WUrLGRkFbwCdfiTsoTOA9LN-w&oe=62121FB2" width="400"/> <br/>

3. Edit User Information Page : หน้า Edit User Information คือหน้าที่ customer จะสามารถแก้ไขข้อมูลของตนได้ทั้งในส่วนของ ชื่อ นามสกุลและรูปโปรไฟล์ <br/>
<img src="https://scontent.xx.fbcdn.net/v/t1.15752-9/s370x247/272046257_335727761816988_7487156076306327305_n.png?_nc_cat=109&ccb=1-5&_nc_sid=aee45a&_nc_ohc=2XqZVvZyyHAAX-CzpWK&_nc_ad=z-m&_nc_cid=0&_nc_ht=scontent.xx&oh=03_AVI6Ru9wzK5Ea5owYqFeJ2VE7BWXVi2pFIHInB-970rnTg&oe=62130765" width="400"/> <br/>

4. Password Changer Page : ในหน้าเปลี่ยนรหัสผ่านนั้น customer สามารถจะสามารถเปลี่ยนรหัสผ่านได้แต่ต้องกรอกรายละเอียดให้ครบถ้วน ทั้งรหัสผ่านเก่าและรหัสผ่านใหม่จะต้องเหมือนกันทั้งสองช่อง เพื่อที่จะให้การเปลี่ยนรหัสผ่านนั้นเสร็จสิ้นไปด้วยดี <br/>
<img src="https://scontent.fbkk9-2.fna.fbcdn.net/v/t1.15752-9/271461664_330156515657690_4711775944972251534_n.png?_nc_cat=109&ccb=1-5&_nc_sid=ae9488&_nc_ohc=y1cw_Sm0i0QAX8jq_fc&_nc_ht=scontent.fbkk9-2.fna&oh=03_AVIe6yTz5_vd5qzbcyzrqeFMtaguV4q8mk64OME0ZYc4Tg&oe=6212CABA" width="400"/> <br/>

### Acceptance Test

| Test Topic  | Test Output |
| ------------- | ------------- |
| กดจากหน้า Main Page ไปหน้า User Account  | PASS  |
| ข้อมูลที่แสดงนั้นถูกต้องและครบถ้วน  | PASS  |
| แก้ไขข้อมูล ภายในหน้า Edit Account แบบกรอกข้อมูลครบถ้วน  | PASS  |
| แก้ไขข้อมูล ภายในหน้า Edit Account แบบกรอกข้อมูลไม่ครบ  | Failed Error Message : กรุณากรอกข้อมูลในครบก่อนกดยืนยัน  |
| เปลี่ยนรหัสผ่านโดยกรอกตรงเงื่อนไขทั้งหมด  | PASS  |
| เปลี่ยนรหัสผ่านโดยกรอกตรงเงื่อนไขทั้งหมด แต่รหัสผ่านใหม่ไม่ตรงกัน  | Failed Error Message : กรุณากรอกรหัสผ่านใหม่ให้ตรงกัน |
| เปลี่ยนรหัสผ่านโดยกรอกไม่ตรงเงื่อนไข แต่รหัสผ่านใหม่ตรงกัน  | Failed Error Message : กรุณากรอกตั้งค่ารหัสให้ตรงกับเงื่อนไขที่กำหนด |

## บันทึกการเทรด
### User Flow
<img src="https://file.fm/thumb_show.php?i=uvw3np2x2" width="400"><br>

### UI Flow
1. หน้าต่างเข้าสู่หน้าต่างบันทึกการเทรด<Br>
<img src="https://file.fm/thumb_show.php?i=jgz373434" width="400"><br>

2. หน้าต่างใส่ข้อมูลการเทรด<Br>
<img src="https://file.fm/thumb_show.php?i=t5mdnq89p" width="400"><br>
3. หน้าต่างแสดงประวัติการบันการเทรด<Br>
<img src="https://file.fm/thumb_show.php?i=4cttn7k65" width="400"><br>
### Acceptance Test<Br>
| Test Topic  | Test Output |
| ------------- | ------------- |
|Date 20/12/2022|Pass|
|Date 20/13|Failed Error กรอกวันที่ไม่ถูกต้อง|
|Symbol BTCUSDT|Pass|
|Symbol -%|Failed Error กรอกชื่อสินทรัพย์ ไม่ถูกต้อง|
|Entry 15 |Pass|
|Entry %4|Failed Errorกรอกราคาต่ำกว่า 0|
|Profit/loss 5|Pass|
|Profit/loss dsa432|Failed Error กรุณากรอกเป็นตัวเลข|
|Note เข้าด้วยเหตุผล|Pass|
