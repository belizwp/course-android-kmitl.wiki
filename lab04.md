# Workshop
* ส่ง object ข้าม activity ทำได้ 2 แบบ\
  โดย implements Serializable หรือ Parcelable\
  แต่ android เราจะใช้ Parcelable เพราะเกิดมาเพื่อ android และเร็วกว่า
* object ทีี่ reseal ออกมาจาก intent จะเป็นคนละตัวกันกับที่ส่งมา\
  ดังนั้่น เวลาแก้ไขข้อมูลอะไรแล้วต้นฉบับจะไม่เปลี่ยน \
  จึงต้องส่งอันที่แก้แล้วกลับคืนไปด้วย

# SimpleMyDot - Share รูป DotView
1. เก็บรูป DotView จาก drawingCache ที่มีอยู่ในคลาส View
2. เซฟรูปไว้ที่ internal cache directory ของแอพเรา
3. ส่ง intent แบบ ACTION_SEND และตั้ง type เป็น image/*\
   โดยแนบ filepath ของรูปเราไปด้วย เพื่อให้แอพอิ่นที่รองรับเรียกไปใช้ได้\
   แต่แอพอิ่นไม่สามารถเข้ามาอ่านไฟล์ของแอพเราได้ เนื่องจากเราเก็บไว้ใน internal จึงจำเป็นต้องใช้ FileProvider\
   ช่วยสร้าง path(contentUri) ที่อนุญาติให้แอพอื่นเข้ามาใช้ได้\
   วิธี share file https://developer.android.com/training/secure-file-sharing/index.html 👍 



