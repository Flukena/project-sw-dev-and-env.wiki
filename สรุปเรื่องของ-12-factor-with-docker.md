## สรุป 12-Factor with Docker
* Codebase
  * หนึ่ง Codebase ใช้สำหรับ Deployment หลายๆตัว
* Dependencies
  * ต้องมีการระบุversionและแยกออกจากกัน
* Configuration
  * ควรเก็บค่า config แยกไว้ในแต่ละ Environment
* External Services
  * ทำให้แน่ใจว่า application เชื่อมต่อกับ service แบบ loosely coupled หากเกิดความจำเป็นก็สามารถเปลี่ยนได้อย่างสะดวก
* Build / Release / Run
  * build, release, run ควรแแยกออกจากกัน
* Processes Application
  * ข้อมูลต้องมีการเก็บไว้ใน stateful resources อย่างปลอดภัย
* Port Binding
  * host มีหน้าที่รับผิดชอบในการกำหนดเส้นทางคำขอไปยังแอปพลิเคชั่นที่ถูกต้องผ่านการport mapping
* Concurrency
  * แต่ละกระบวนการต้องสามรถปรับขนาดได้ และมี internal multiplexing เป็นของตัวเอง
* Disposability
  * แต่ละ process ของแอปพลิเคชั่นควรจัดการได้
* Dev / Prod Parity
  * Environments ทั้งหมดควรมีความคล้ายคลึงกันมากที่สุด
* Logs
  * แอปพลิเคชั่นไม่ควรจัดการ log ลงเครื่องแต่ควรเขียนแบบ stdout / stderr
* Admin processes
  * admin processes ควรถูกมองว่าเป็นกระบวนการแบบ one -off process

## ตัวอย่างการนำไปใช้ 12-Factor with Docker