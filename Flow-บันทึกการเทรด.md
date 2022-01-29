## บันทึกการเทรด
### User Flow
<img src="https://fv9-3.failiem.lv/thumb_show.php?i=jjv35cmrc&download_checksum=f4da91a894c0b9e46ff41ffff996d90d9638fbe2&download_timestamp=1643471178" width="400"><br>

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



