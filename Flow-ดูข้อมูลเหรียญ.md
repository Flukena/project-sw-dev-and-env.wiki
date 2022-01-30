
# User Flow <br/>

<img src="https://files.fm/thumb_show.php?i=8bmevthwy" width="800"/> <br/>

1. Customer เข้ามาใช้งานในส่วนของตัวระบบโดยเข้ามาเจอในส่วนของหน้า Main เป็นส่วนแรก
2. Main Page โดยในส่วนของหน้า Main จะแสดงในส่วนของข้อมูลต่างๆเกี่ยวกับเหรียญที่เราได้มีการเลือกไว้ว่าเราต้องการดูเป็นพิเศษ โดยจะมีการแสดงชื่อ ชื่อย่อ ราคา มูลค่าตลาด ปริมาณ chg ในส่วนของเหรียญที่ผู้ใช้ได้มีการเลือกไว้
3. ต่อมาหากผู้ใช้เลือกในส่วนหน้าดูเหรียญ ก็จะมีการเปิดหน้าข้อมูลของเหรียญนั้นๆโดยระเอียดเช่นข้อมูลราคาเหรียญใน 7 วันที่ผ่านมา เป็นต้น โดยจะสามารถหาข้อมูลเหรียญอื่นๆได้จากการ Search ชื่อเหรียญด้านบนก็จะสามารถดูข้ออมูลของเหรียญอื่นๆได้
4. หากผู้ใช้ต้องการจะดูความคิดเห็นของผู้ใช่รายอื่นก็สามารถกดดู Comment ด้านล่างได้โดยผู้ใช้ก็สามารถเขียน Comment ให้กับเหรียญนั้นๆได้อีกด้วย




# UI Flow <br/>
<img src="https://files.fm/thumb_show.php?i=28wnxbg98" width="800"/> <br/>


### โดยในแต่ละหน้าจะมีข้อมูลดังนี้

1.  Main Page : ในหน้า Main Page จะเป็นหน้าแรกที่ customer จะพบโดยในส่วนของหน้านี้จะมีไว้ใช้แสดงในส่วนของหน้า Main จะมีการแสดงข้อมูลข้อมูลของเหรียญที่ผู้ใช้มีการเลือกไว้ดูก่อน <br/>
<img src="https://files.fm/thumb_show.php?i=29dyc9zny" width="800"/> <br/>


2. Coin Page : ในหน้า Coin Page โดยในส่งนของหน้านี้จะเป็นหน้าที่มีการแสดงในส่วนของข้อมูลของเหรียญนั้นๆ โดยเราจะสามารถหาข้อมูลของเหรียญได้จากการหาชื่อของเหรียญนั้นๆ โดยจะมีการแสดงมูลค่าของเหรียญในแต่ละวันที่ผ่านมา และค่าเหรียญในปัจจุบัน <br/>
<img src="https://files.fm/thumb_show.php?i=kekw6ergy" width="800"/> <br/>
<img src="https://files.fm/thumb_show.php?i=5u82kpqnr" width="800"/> <br/>



3. Comment Coin Page : โดยในส่วนของหน้านี้จะเป็นส่วนของ Comment ที่ผู้ที่เข้ามาดูได้มีการ Comment เหรียญนั้นๆไว้ว่าดีหรือไม่ดี ยัง  <br/> 
<img src="https://files.fm/thumb_show.php?i=c87pw3jpn" width="800"/> <br/>


# Acceptance Test
<img src="https://files.fm/thumb_show.php?i=wzhc46xwr" width="800"/> <br/>


# Technical

## Frontend

<img src="https://files.fm/thumb_show.php?i=xk28g7xxt" width="800"/> <br/>

### Main Page
1. Design การออกแบบหน้า Main Page จะมีการออกแบบที่เข้าใจงานโดยเมื่อผู้ใช้เข้ามาดูข้อมูลเหรียญในส่วนหน้า Main ก็จะมีการแสดงข้อมูลโดยรวมที่ผู้ใช้ต้องการรวมไว้ในที่เดียว
2. Test โดยการ Test ของหน้า Main Page ก็จะใช้ในส่วนของ Acceptance Test มาเช็กและทำการแก้ไข
3. Deploy การ Deploy ในส่วนของหน้า Main Page จะใช้ Docker ในการ Deploy 
### Coin Page
1. Design การออกแบบหน้า Coin Page มีการออกแบบโดยจะมีในส่วนของกราฟแสดงข้อมูลการเพิ่มลดของค่าเหรียญและจะมีการแสดงในส่วนของข้อมูลค่าเหรียญในแต่ละวันที่ผ่านมาให้กับตัวผู้ใช้
2. Test โดยการ Test ของหน้า Main Page ก็จะใช้ในส่วนของ Acceptance Test มาเช็กและทำการแก้ไข
3. Deploy การ Deploy ในส่วนของหน้า Coin Page จะใช้ Docker ในการ Deploy 
### Comment Coin Page
1. Design การออกแบบหน้า Comment Coin Page โดยการออกแบบให้ผู้ใช้สามารถนำความรู้ที่มีหรือคำถามมาใส่ไว้ได้โดยมีการออกแบบให้ผู้ใช่สามารถดู Commentของผู้ใช้รายอื่นได้
2. Test โดยการ Test ของหน้า Main Page ก็จะใช้ในส่วนของ Acceptance Test มาเช็กและทำการแก้ไข
3. Deploy การ Deploy ในส่วนของหน้า Comment Coin Page จะใช้ Docker ในการ Deploy 

## Backend

<img src="https://files.fm/thumb_show.php?i=q2xh3w7ny" width="800"/> <br/>

## Database 

<img src="https://files.fm/thumb_show.php?i=9e9xt8cf7" width="800"/> <br/>

### Review Collection
Field | คำอธิบาย
:---: | :---:
id | id สำหรับ
date | วันที่แสดงความคิดเห็น
symbol | สัญลักษณ์
id_coin | ไอดี
comment | ความคิดเห็น
email | อีเมล์
username | username
date_modifire | วันที่แก้ไขความคิดเห็น

### Coin Collection
Field | คำอธิบาย
:---: | :---:
id | id สำหรับเหรียญ
date | วันที่ซื้อ
symbol | สัญลักษณ์

