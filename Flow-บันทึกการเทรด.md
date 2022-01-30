## บันทึกการเทรด
### User Flow
<img src="https://fv9-3.failiem.lv/thumb_show.php?i=jjv35cmrc&download_checksum=f4da91a894c0b9e46ff41ffff996d90d9638fbe2&download_timestamp=1643471178" width="800"><br>
1. Customer เข้ามาใช้งานในส่วนของตัวระบบโดยเข้ามาเจอในส่วนของหน้า Main เป็นส่วนแรก
2. Main Page โดยในส่วนของหน้า Main จะแสดงในส่วนของข้อมูลต่างๆเกี่ยวกับเหรียญที่เราได้มีการเลือกไว้ว่าเราต้องการดูเป็นพิเศษ โดยจะมีการแสดงชื่อ ชื่อย่อ ราคา มูลค่าตลาด ปริมาณ chg ในส่วนของเหรียญที่ผู้ใช้ได้มีการเลือกไว้
3. เลือกบันทึกการเทรด/ประวัติ
4. บันทึกการเทรดโดยใส่ date, symbol, entry, profit_loss, note และกดบันทึก
5. กดเลือกดูวันที่ต้องการเพื่อดูประวัติ

### UI Flow
1. หน้าต่างเข้าสู่หน้าต่างบันทึกการเทรด<Br>
Main Page หน้าต่างเลือกว่าจะไปบันทึกการเทรด หรือ ดูประวัติที่เคยบันทึก
<img src="https://file.fm/thumb_show.php?i=frtk2886t" width="800"><br>
2. หน้าต่างใส่ข้อมูลการเทรด<Br>
เริ่มบันทึกการเทรด ใส่ข้อมูลการเทรดตามที่ระบุ และสามารถบันทึกหรือยกเลิกก็ได้<BR>
<img src="https://file.fm/thumb_show.php?i=t5mdnq89p" width="800"><br>
3. หน้าต่างแสดงประวัติการบันการเทรด<Br>
หน้าต่างแสดงข้อมูลการเทรดของแต่วัน<BR>
<img src="https://file.fm/thumb_show.php?i=4cttn7k65" width="800"><br>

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

# Technical
## Frontend
<img src="https://file.fm/thumb_show.php?i=94gezhzdr" width="800"/> <br/>
### Main Page
1. Design การออกแบบหน้า Main Page เพื่อให้ผู้ใช้เลือกว่าต้องการบันทึกการเทรดหรือดูประวัติก่อนหน้า
2. Test โดยการ Test ของหน้า Main Page ก็จะใช้ในส่วนของ Acceptance Test มาเช็กและทำการแก้ไข
3. Deploy การ Deploy ในส่วนของหน้า Main Page จะใช้ Docker ในการ Deploy 
### User Record Page
1. Design การออกแบบหน้าต่างเพื่อให้ผู้กรอกข้อมูลการเทรดลงไป และกด save เพื่อบันทึกการเทรด
2. Test โดยการ Test ของหน้า Main Page ก็จะใช้ในส่วนของ Acceptance Test มาเช็กและทำการแก้ไข
3. Deploy การ Deploy ในส่วนของหน้า Coin Page จะใช้ Docker ในการ Deploy 
### Record Details
1. Design การออกแบบหน้า Record Details พวกดูประวัติที่เคยบันทึกเอาไว้
2. Test โดยการ Test ของหน้า Main Page ก็จะใช้ในส่วนของ Acceptance Test มาเช็กและทำการแก้ไข
3. Deploy การ Deploy ในส่วนของหน้า Comment Coin Page จะใช้ Docker ในการ Deploy 

## Backend

<img src="https://file.fm/thumb_show.php?i=wv6p5r2rz" width="800"/> <br/>

## Database 

<img src="https://file.fm/thumb_show.php?i=yb8zcudkv" width="800"/> <br/>

### Record Collection
Field | คำอธิบาย
:---: | :---:
id | id สำหรับ record
symbol | สัญลักษณ์
username | USERNAME
email | EMAIL
dates | วันที่

### Dates Collection
Field | คำอธิบาย
:---: | :---:
id | id สำหรับ
date | วันที่
tradelogs | บันทึกการเทรด


### Tradelogs Collection
Field | คำอธิบาย
:---: | :---:
id | id สำหรับ tradelogs
symbol | สัญลักษณ์
position_size | มูลค่าเทรด
entry_point | ราคาที่เข้า
tp | จุดทำกำไร
sl | จุดตัดกำไร
p_l | กำไรสุทธิ
comment | ความเห็นคิดถึง
time | เวลาเทรด



