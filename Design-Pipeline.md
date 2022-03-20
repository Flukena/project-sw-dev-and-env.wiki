Design-pipeline ทำการออกแบบ pipeline สำหรับทำ CI/CD เพื่อให้สามารถทำการพัฒนาและส่งมอบ software ให้กับผู้ใช้เพื่อให้เกิดความต่อเนื่องและความราบรื่นสูงสุด อีกทั้งยังสามารถลดต้นทุนด้านเวลาที่อยู่ระหว่างการพัฒนา software อีกด้วย โดยที่กล่าวมานั้นอาศัยหลักการทำ AUTOMATION คือ การสามารถรันทุกอย่างได้อย่างอัตโนมัติ โดยมี pipeline สำหรับทำการทดสอบโปรเจคดังนี้

* Pull Code
* Download Dependency
* Unit Testing
* Component Testing
* Code Coverage Report

Software Tool ที่ได้นำมาใช้สำหรับสร้าง Pipeline คือตัว Jenkins ที่ <port> โดยมี 2 Pipelines ดังนี้

* Frontend Pipeline
* Backend Pipeline