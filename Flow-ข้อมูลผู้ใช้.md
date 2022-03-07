## User Flow <br/>
<img src="https://scontent.xx.fbcdn.net/v/t1.15752-9/p206x206/271469550_351788189816725_1969535353212235547_n.png?_nc_cat=100&ccb=1-5&_nc_sid=aee45a&_nc_ohc=UZu3xFIaG2UAX8cxYXj&_nc_ad=z-m&_nc_cid=0&_nc_ht=scontent.xx&oh=03_AVK8DkkL5Ryh0A2hHPoCCYABXz9UGCgzxNHAdkxN5tImQw&oe=62109027" width="800"/> <br/> 

1. Customer เข้าใช้งานที่ Main Page เพื่อทำการดูข้อมูลต่างๆของเหรียญ
2. Customer ไปที่หน้าข้อมูลผู้ใช้เพื่อทำการตรวจสอบรายละเอียดของบัญชี อาทิเช่น ชื่อ นามสกุล และยอดเงินภายในบัญชี เป็นต้น
3. Customer สามารถแก้ไขข้อมูลส่วนตัวได้ ทั้งการเพิ่ม ลบ หรือ เปลี่ยนแปลง และอีกทั้งยังสามารถเปลี่ยนรหัสผ่านโดยต้องทำการกรอกรายละเอียดให้ครบถ้วนและถูกต้องตามเงื่อนไขที่ได้กำหนดไว้ เพื่อความปลอดภัยของผู้ใช้สูงสุด
4. กดยืนยันการเปลี่ยนรหัสผ่าน เพื่อดำเนินการให้เสร็จสิ้นและครบถ้วน

## UI Flow <br/> 

<img src="https://scontent.xx.fbcdn.net/v/t1.15752-9/272173622_365313168295129_5796492933825489676_n.png?_nc_cat=103&ccb=1-5&_nc_sid=aee45a&_nc_ohc=vSjcJk8o_lAAX_8BNoJ&_nc_ad=z-m&_nc_cid=0&_nc_ht=scontent.xx&oh=03_AVK-FxmynAjGJJn8lUVmlx7-N_074O6hzDD_qmsql82EaA&oe=621C8256" width="800"/> <br/> 

1. Main Page : ในหน้า Main Page จะเป็นหน้าแรกของเว็บแอพพลิเคชั่นที่ customer จะพบก่อนที่จะไปยังหน้าถัดไปอีกทั้งภายในหน้านี้ customer สามารถดู trend ของตลาดได้ว่าเหรียญได้ราคามีการเปลี่ยนแปลง ขึ้นหรือลง <br/>
<img src="https://sv1.picz.in.th/images/2022/01/29/nXL2aq.png" width="800" height="400"/> <br/>


2. User Account Page : ภายในหน้า User Account ทาง customer สามารถตรวจสอบข้อมูลของตนทั้ง ชื่อ นามสกุล รูปโปรไฟล์ และ account balance หรือ ยอดเงินภายในบัญชีได้ <br/>
<img src="https://sv1.picz.in.th/images/2022/01/29/nXLsOa.png" width="800"/> <br/>


3. Edit User Information Page : หน้า Edit User Information คือหน้าที่ customer จะสามารถแก้ไขข้อมูลของตนได้ทั้งในส่วนของ ชื่อ นามสกุล เพศ และ รูปโปรไฟล์เป็นต้น <br/>
<img src="https://sv1.picz.in.th/images/2022/01/29/nXLu4z.png" width="800"/> <br/>


4. Password Changer Page : ในหน้าเปลี่ยนรหัสผ่านนั้น customer สามารถจะสามารถเปลี่ยนรหัสผ่านได้แต่ต้องกรอกรายละเอียดให้ครบถ้วน ทั้งรหัสผ่านเก่าและรหัสผ่านใหม่จะต้องเหมือนกันทั้งสองช่อง เพื่อที่จะให้การเปลี่ยนรหัสผ่านนั้นเสร็จสิ้นไปด้วยดี <br/>
<img src="https://sv1.picz.in.th/images/2022/01/29/nXL6x8.png" width="800"/> <br/>

# Acceptance Test

<img src="https://sv1.picz.in.th/images/2022/01/29/nXJi5z.png" alt="nXJi5z.png"  width="800"/> <br/>

# Technical
## Frontend

<img src="https://sv1.picz.in.th/images/2022/01/29/nXJtFJ.md.png" width="800"/> <br/>

### Main Page <br/>
1. Design การออกแบบหน้า Main Page จะมีการออกแบบที่เข้าใจงานโดยเมื่อผู้ใช้เข้ามาดูข้อมูลเหรียญในส่วนหน้า Main ก็จะมีการแสดงข้อมูลโดยรวมที่ผู้ใช้ต้องการรวมไว้ในที่เดียว ทั้งชื่อ ราคา และ เปอร์เซ็นต์การเปลี่ยนแปลงของราคาเหรียญ
2. Test โดยการ Test ของหน้า Main Page ก็จะใช้ในส่วนของ Acceptance Test มาเช็กและทำการแก้ไข
3. Deploy การ Deploy ในส่วนของหน้า Main Page จะใช้ Docker ในการ Deploy

### User Account Page <br/>
1. Design การออกแบบหน้า User Account Page จะมีการออกแบบที่เอื้อต่อการตรวจสอบข้อมูลของผู้ใช้ได้ง่าย รายละเอียดต่างๆต้องชัดเจน ทั้งชื่อ นามสกุล เพศ อีเมลล์ และ รูปโปรไฟล์
2. Test โดยการ Test ของหน้า User Account Page ก็จะใช้ในส่วนของ Acceptance Test มาเช็กและทำการแก้ไข
3. Deploy การ Deploy ในส่วนของหน้า User Account Page จะใช้ Docker ในการ Deploy

### Edit User Information Page <br/>
1. Design การออกแบบหน้า Edit User Information Page จะมีการออกแบบที่ให้ Customer สามารถแก้ไขข้อมูลต่างๆได้ง่าย
2. Test โดยการ Test ของหน้า Edit User Information Page ก็จะใช้ในส่วนของ Acceptance Test มาเช็กและทำการแก้ไข
3. Deploy การ Deploy ในส่วนของหน้า Edit User Information Page จะใช้ Docker ในการ Deploy

### Password Changer Page <br/>
1. Design การออกแบบหน้า Password Changer Page จะมีการออกแบบที่ให้ Customer สามารถแก้ไขรหัสผ่านโดยต้องทำตามเงื่อนไขจึงจะสามารถเปลี่ยนรหัสผ่านได้
2. Test โดยการ Test ของหน้า Password Changer Page ก็จะใช้ในส่วนของ Acceptance Test มาเช็กและทำการแก้ไข
3. Deploy การ Deploy ในส่วนของหน้า Password Changer Page จะใช้ Docker ในการ Deploy

## Backend


<img src="https://scontent.fbkk9-3.fna.fbcdn.net/v/t1.15752-9/272117622_319842343413314_2856923100444504228_n.png?_nc_cat=106&ccb=1-5&_nc_sid=ae9488&_nc_ohc=p1DuIpuQxj0AX-JIrhi&_nc_ht=scontent.fbkk9-3.fna&oh=03_AVKOhytpwYi_EzhAUFAV2264xtZZyFoB16oYzzT3yCBOUw&oe=621AC689" alt="nXLUaW.png" width="800"/> <br/>

## Database
<img src="https://sv1.picz.in.th/images/2022/01/29/nXLUaW.png" width="800"/> <br/>
### Account Collection
Field | คำอธิบาย
:---: | :---:
id | id สำหรับสมาชิก
name | ชื่อสมาชิก
age | อายุของสมาชิก
birthday | วันเกิดของสมาชิก
email | อีเมลของสมาชิก
username | ชื่อบัญชีของสมาชิก
password | รหัสผ่านของสมาชิก
currency | สกุลเงิน
date | วันที่สมัคร
















