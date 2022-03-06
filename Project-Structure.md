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


## Backend

<img src="https://files.fm/thumb_show.php?i=ys4d2xkq8" />

* Controller Layer
 * เป็นส่วนควบคุมการเข้า API ใน Service และ route path ที่ frontend ส่งมา และจะทำตามคำสั่งของแต่ละ route ที่เตรียมไว้
* Service Layer
 * เป็นส่วนทำหน้าที่ตาม Request ของ Frontend เพื่อทำคำสั่ง TaskBuiler.create_a_task เพื่อสร้าง log เก็บข้อมูลการเทรด หรือ เรียกดู Log read_a_task
 Json Read 
 [
  {
    "_id": "62246a44cbac3fc0c0577078",
    "task1": "2022-02-28T17:00:00.000Z",
    "task2": "BTC",
    "task3": "40000",
    "task4": "15",
    "task5": "TEST",
    "__v": 0
  }
]

