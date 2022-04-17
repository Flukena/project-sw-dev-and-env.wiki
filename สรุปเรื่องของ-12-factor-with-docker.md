## ตัวอย่างการนำไปใช้ 12-Factor with Docker
* Codebase
  * ใช้กำหนด Git Versioning
* Dependencies
  * ประกาศ Dependencies ใน package.json
* Configuration
  * Frontend มีการกำหนด Config ใน vue.config.js
  * Backend มีการกำหนด Config ใน .env
* External Services
  * การบริการภายนอกที่แอปพลิเคชันใช้คือฐานข้อมูล Firebase Firestore
* Build / Release / Run
  * มีไฟล์ Dockerfile ในการกำหนดขั้นตอนการสร้าง
  * มีไฟล Docker-Compose เพื่อกำหนดค่าการปล่อย
  * หลังจาก Build Image ด้วย Docker-Compose เสร็จจะสั่ง Run Container ให้พร้อมใช้งานได้เลย
* Processes Application
  * --
* Port Binding
  * มีการกำหนด Port ภายในไฟล์ Docker-Compose
  * มีการกำหนด Port ภายในของ Backend ด้วย Express.js
* Concurrency
  * มี Process Model แบบเดียวคือ Http Server
* Disposability
  * --
* Dev / Prod Parity
  * ไฟล์ Docker-Compose รันบน Docker Host
* Logs
  * --
* Admin processes
  * --