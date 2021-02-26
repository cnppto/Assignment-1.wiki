### วิธีการทดสอบ Robot framework บน Jenkins :scream:

- ติดตั้ง Robot framework plugin ใน Jenkins :worried:

![](https://github.com/cnppto/Assignment-1/blob/master/image_jenkins/%E0%B8%A5%E0%B8%87robot%20plugin.PNG)

- เลือก New Item ที่หน้า Dashboard พิมพ์ชื่อ Job ที่ต้องการ แล้วเลือก Freestyle project แล้วกด OK เพื่อสร้าง

![](https://github.com/cnppto/Assignment-1/blob/master/image_jenkins/create%20robot.PNG)

- จะแสดงหน้า configure แล้วทำการกรอกข้อมูล โดยในส่วนของ General จะทำการใส่ DEscription และเลือก github project แล้วทำการลิงค์ URL GitHub

![](https://github.com/cnppto/Assignment-1/blob/master/image_jenkins/general%20%E0%B8%81%E0%B8%A3%E0%B8%AD%E0%B8%81%E0%B8%82%E0%B9%89%E0%B8%AD%E0%B8%A1%E0%B8%B9%E0%B8%A5%20robot.PNG)

ในส่วนของ Source Code Management จะเลือก Git แล้วทำการใส่ข้อมูลที่เกี่ยวข้อง

![](https://github.com/cnppto/Assignment-1/blob/master/image_jenkins/source%20code%20%E0%B8%81%E0%B8%A3%E0%B8%AD%E0%B8%81%E0%B8%82%E0%B9%89%E0%B8%AD%E0%B8%A1%E0%B8%B9%E0%B8%A5.PNG)

ในส่วนของ Build Triggers จะทำการเลือก GitHub Pull Request Builder แล้วเลือกที่ Use github hooks... และทำการใส่ข้อมูลใน Trigger phrase ตามภาพ

![](https://github.com/cnppto/Assignment-1/blob/master/image_jenkins/Build%20Trigger%20%E0%B8%81%E0%B8%A3%E0%B8%AD%E0%B8%81%E0%B8%82%E0%B9%89%E0%B8%AD%E0%B8%A1%E0%B8%B9%E0%B8%A5.PNG)

ในส่วนของ Build Environment จะเลือก Delete workspace before build starts

![](https://github.com/cnppto/Assignment-1/blob/master/image_jenkins/build%20ev%20%E0%B8%81%E0%B8%A3%E0%B8%AD%E0%B8%81%E0%B8%82%E0%B9%89%E0%B8%AD%E0%B8%A1%E0%B8%B9%E0%B8%A5.PNG) 

เมื่อดำเนินการเสร็จ ทำการ Save ข้อมูล

- program จะมาที่หน้าproject ให้ทำการ Build Now เพื่อดูผลกรทำงาน

![](https://github.com/cnppto/Assignment-1/blob/master/image_jenkins/project%20robot.PNG)

- ผลการทำงานจะแสดงดังนี้ :wink: :open_mouth:

![](https://github.com/cnppto/Assignment-1/blob/master/image_jenkins/%E0%B8%9C%E0%B8%A5test%20robot.PNG)



