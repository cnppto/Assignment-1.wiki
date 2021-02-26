### วิธีการPull code จากGitHub ไป Jenkins :relaxed:

- เลือก New Item ที่หน้า Dashboard

![](https://github.com/cnppto/Assignment-1/blob/master/image_jenkins/home%20jenkin.PNG)

- พิมพ์ชื่อ Job ที่ต้องการ แล้วเลือก Freestyle project แล้วกด OK เพื่อสร้าง

![](https://github.com/cnppto/Assignment-1/blob/master/image_jenkins/create%20pullcode.PNG)

- จะแสดงหน้า configure แล้วทำการกรอกข้อมูล
โดยในส่วนของ General จะทำการใส่ DEscription และเลือก github project แล้วทำการลิงค์ URL [GitHub](https://github.com/cnppto/Assignment-1)

![](https://github.com/cnppto/Assignment-1/blob/master/image_jenkins/general%20%E0%B8%81%E0%B8%A3%E0%B8%AD%E0%B8%81%E0%B8%82%E0%B9%89%E0%B8%AD%E0%B8%A1%E0%B8%B9%E0%B8%A5.PNG)

ในส่วนของ Source Code Management จะเลือก Git แล้วทำการใส่ข้อมูลที่เกี่ยวข้อง 

![](https://github.com/cnppto/Assignment-1/blob/master/image_jenkins/source%20code%20%E0%B8%81%E0%B8%A3%E0%B8%AD%E0%B8%81%E0%B8%82%E0%B9%89%E0%B8%AD%E0%B8%A1%E0%B8%B9%E0%B8%A5.PNG)

ในส่วนของ Build Triggers จะทำการเลือก GitHub Pull Request Builder แล้วเลือกที่ Use github hooks... และทำการใส่ข้อมูลใน Trigger phrase ตามภาพ 

![](https://github.com/cnppto/Assignment-1/blob/master/image_jenkins/Build%20Trigger%20%E0%B8%81%E0%B8%A3%E0%B8%AD%E0%B8%81%E0%B8%82%E0%B9%89%E0%B8%AD%E0%B8%A1%E0%B8%B9%E0%B8%A5.PNG)

เมื่อดำเนินการเสร็จ ทำการ Save ข้อมูล :grin:
- program จะมาที่หน้าproject ให้ทำการ Build Now เพื่อดูผลกรทำงาน

![](https://github.com/cnppto/Assignment-1/blob/master/image_jenkins/%E0%B9%80%E0%B8%8A%E0%B9%87%E0%B8%84%20pullcode.PNG)

- ผลการทำงานจะแสดงดังนี้ :kissing_closed_eyes:

![](https://github.com/cnppto/Assignment-1/blob/master/image_jenkins/%E0%B8%9C%E0%B8%A5pull%20code.PNG)