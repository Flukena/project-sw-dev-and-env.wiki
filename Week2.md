# # All Feature
* [[Flow ดูข้อมูลเหรียญ]]
* [[Flow บัญชีแบบง่าย]]
* [[Flow ข้อมูลผู้ใช้]]
* [[Flow บันทึกการเทรด]]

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
