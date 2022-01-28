# User Flow <br/>
<img src="https://fv2-3.failiem.lv/thumb_show.php?i=v3ucd9us2&view" width="800"/> <br/>

1. Customer เข้ามาใช้งานในส่วนของตัวระบบโดยเข้ามาเจอในส่วนของหน้า Main เป็นส่วนแรก
2. Main Page โดยในส่วนของหน้า Main จะแสดงในส่วนของข้อมูลต่างๆเกี่ยวกับเหรียญที่เราได้มีการเลือกไว้ว่าเราต้องการดูเป็นพิเศษ โดยจะมีการแสดงชื่อ ชื่อย่อ ราคา มูลค่าตลาด ปริมาณ chg ในส่วนของเหรียญที่ผู้ใช้ได้มีการเลือกไว้
3. ผู้ใช้งานสามารถเข้าดูหน้าทำบัญชีเเบบง่ายเเละสามารถสร้างบัญชีเเบบง่ายของตัวเอง โดยข้อมูลสำคัญที่ต้องกรอกในหน้านี้คือ ชื่อเหรียญ, จำนวนเหรียญ ถึงจะสามารถดูบัญชีเเบบง่ายได้

# UI Flow <br/>
<img src="https://files.fm/thumb_show.php?i=bf69vsstt" width="800"/> <br/>

### โดยในแต่ละหน้าจะมีข้อมูลดังนี้

1. Main Page : 
เป็นหน้าเเรกที่ผู้ใช้งานเข้ามาเเล้วจะเห็นในส่วนของเหรียญต่างๆ โดยบอกทั้งหมดที่มี ไม่ได้เฉพาะเจาะจง <br/><br/>
<img src="https://files.fm/thumb_show.php?i=g2b5hu3u6" width="800"/> <br/>

2. Your Assets : 
เป็นหน้าในส่วนที่ผู้ใช้งานจะสามารถดูข้อมูลของเหรียญที่ตนเองได้มีการครอบครอง โดยบอกข้อมูลทำคัญต่างๆเช่น มูลค่า, จำนวนเหรียญ, สัดส่วนการถือเหรียญ, อัตราการกำไร/ขาดทุน, มูลค่า ณ ปัจจุบัน เเละอื่นๆ <br/><br/>
<img src="https://files.fm/thumb_show.php?i=farjwdwzf" width="800"/> <br/>

# Acceptance Test 

<img src="https://sv1.picz.in.th/images/2022/01/28/nVipF1.jpg" width="800"/>


# Technical

## Frontend

<img src="https://sv1.picz.in.th/images/2022/01/28/nVRzGu.jpg" width="800"/> <br/>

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
