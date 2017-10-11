# กฎของ android
* ห้ามเรียก Network จาก MainThread(Ui Thread) ไม่งั้น NetworkOnMainThreadException
* ห้ามยุ่งกับ View จาก Thread อื่น นอกจาก MainThread(Ui Thread) ไม่งั้น CallFromWrongThreadException

# Retrofit + OkHttp
* OkHttp ช่วยติดต่อ network 
* Retrofit ช่วยแปลง http api เป็น java interface
* รองรับ RESTful api
* ทำงานใน background thread ได้
* ทำงานได้กับ gson, jackson, scalars, rxjava

# RecyclerView
* ทำหน้าที่เป็น list view, scrollได้
* ต้องใช้ร่วมกับ Adapter และ ViewHolder
* การทำงานของมันจะ render เฉพาะ view-item(holder) ที่อยู่บนหน้าจอ
  ส่วน view-item ที่หลุดออกจากจอไปแล้ว ถ้ายังไม่ตายและเป็นจะถูกนำกลับมาใช้ใหม่ และยัดข้อมูลใหม่ให้มัน

# Glide
* ช่วยโหลดรูปจาก network
* จัดการ memory/cache ให้เสร็จสรรพ สบาย
