## Commit message format
<img src="https://failiem.lv/thumb_show.php?i=yuqf2p7b2" width="800"><br>
<img src="https://failiem.lv/thumb_show.php?i=bm5natygp" width="800"><br>
<img src="https://failiem.lv/thumb_show.php?i=e4e9tp8rj" width="800"><br>
* [[Commit Message]]
## Collaboration with Branch strategy
(มีการใช่Branchผิดนิดหน่อยขอโทษครับ)
<img src="https://sv1.picz.in.th/images/2022/01/30/npDs2v.webp" width="800" height="400"/> <br/>

* Master 
  * Branch หลัก
* Develop
  * Branch ของแต่ละคนในทีม ที่แต่ละคนต้องทำการ test ก่อน 
* Feature
  * Branch ที่ถูกแตกออกจาก Develop Branch โดยมีการทำงานที่เกี่ยวกับ Feature ซึ่งถูกวางแผนไว้ในการ Release ครั้งถัดไป

## Pull Request
* ดูว่า Code มีสิ่งที่ไม่จำเป็นขึ้นไปหรือไม่
* เช็คความเรียบร้อยของงานว่ามีความถูกต้องหรือไม่
* แนะนำการเขียน Code แบบที่ถูกต้อง
* ยิงคำถามถึง Reviewers ในบางครั้งเราก็ไม่มั่นใจว่า Function ที่เราเขียนขึ้นมานั้นดีไหม เราสามารถสร้าง PR ให้เหล่าพี่ช่วยให้คำแนะนำได้
* ตรวจสอบทิศทางการเขียน Code ว่าถูกต้องตามมาตรฐานของทีมหรือไม่
* ช่วยการ Run test ที่อยู่บน CI