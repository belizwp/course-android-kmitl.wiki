# ความสำเร็จของการบ้าน
* สามารถวาด Dot ได้เหมือนกับ workshop
* สามารถวาด Dot ตามจำนวนการกดปุ่ม
* สามารถลบ Dot ทั้งหมดได้
* เพิ่ม Dot ด้วยการ touch/press ที่ DotView
* Extra - กด Dot ค้าง เพื่อเปลี่ยนสี/ลบ
  Thanks for https://github.com/QuadFlask/colorpicker

# รู้อะไรขึ้นมั้ง?
* การใช้ gesture detector ช่วยให้สุขภาพดีขึ้น
* วิธีเก็บค่าสีโดยไม่ต้องแยกเป็น ตัวแปร `int r, g, b`\
  คือใช้คลาส Color มาช่วยยัด ให้เหลือ ตัวแปร int ตัวเดียว\
  วิธีเก็บของเขาคือ int มันขนาด 32bit พอจะเก็บ argb ที่อย่างละ 8bit(ค่า 0 - 255) ได้\
  จึงเอา argb มา mask, shift bit แล้ว sum กัน

  โดยเรียกใช้ได้จาก `Color.argb(int alpha, int red, int green, int blue)`
  
  ตอนเอากลับมา เรียกใช้ได้จาก `Color.red(int color)` `Color.green(int color)` `Color.blue(int color)`

  รายละเอียด https://developer.android.com/reference/android/graphics/Color.html