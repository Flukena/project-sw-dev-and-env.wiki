<img src="https://files.fm/thumb_show.php?i=ufnz76u8z" width="800"/>

## HTML

เป็นส่วนที่ Render ออกมาเป็น UI ที่แสดงผลให้กับ User และเป็นส่วนหลักที่ User จะใช้ติดต่อกับ Pages และ Components ต่างๆ
## App.js

มีหน้าที่ที่จะแสดงผล Components ในทุกครั้งที่มีการเปลี่ยนหน้า

## TaskFrom.vue

เป็นส่วนที่แสดงผลหน้า From ในการใส่ข้อมูลต่างๆเพื่อนำข้อมุลส่งต่อไปยังDatabase

## Edit.vue

เป็นส่วนแสดงผลที่จะนำขอมูลใน Database นำมาแก้ไขข้อมูลและบำทึกลงDatabase

## New.vue

เป็นส่วนแสดงผลที่จะทำการแสดงTaskFromให้กับผู้ใช้กรอกข้อมูลเพื่อเพื่มข้อมูลลงในDatabase

## Show.vue

เป็นส่วนแสดงผลข้อมูลต่างๆในDatabaseให้กับผู้ใช้

## Tasks.vue

เป็นส่วนแสดงผลข้อมูลในDatabaseออกมาเป็นในส่วนของตาราง


# Backend

<img src="https://files.fm/thumb_show.php?i=ys4d2xkq8" width="800"/>

## API Get Read Table
* Controller Layer
 * เป็นส่วนควบคุมการเข้าของ API ในเพื่อเรียก Service และ route path /tasks หากได้ Method get จะแสดงข้อมูล log ทั้งหมด ส่วน /tasks/:taskId จะแสดงเฉพาะ taskID ที่ต้องการ
* Service Layer
 * เป็นส่วนทำหน้าที่ตาม Request ของ Frontend เพื่อทำคำสั่งเรียกดู Table read_a_task และ list_all_tasks
  * Json Read read_a_task and list_all_tasks
  * <img src="https://files.fm/thumb_show.php?i=8jgfy3yb4" width="400"/>
* Repository
 * เป็นติดต่อกับ DataBase MongoDB

## API POST PUT DELETE
 * Controller Layer
  * เป็นส่วนควบคุมการเข้าของ API ในเพื่อเรียก Service และ 
   * route path /task Method post จำทำการบันทึกข้อมูลที่ส่งมาจาก frontend ลง Database
   * route path /tasks/:taskId Method 
     * put update_a_task ทำหน้าที่ในการแก้ไข Table ตาม taskId
     * delete delete_a_task ทำหน้าที่การลบ ข้อมูลตาม taskId

 



