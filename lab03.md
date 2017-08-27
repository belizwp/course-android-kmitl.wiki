# ความสำเร็จของการบ้าน
* สามารถวาด Dot ได้เหมือนกับ workshop
* สามารถวาด Dot ตามจำนวนการกดปุ่ม
* สามารถลบ Dot ทั้งหมดได้
* เพิ่ม Dot ด้วยการ touch/press ที่ DotView
* Extra - กด Dot ค้าง เพื่อเปลี่ยนสี/ลบ

# รู้อะไรขึ้นมั้ง?
* การใช้ gesture detector ช่วยให้สุขภาพดีขึ้น
* วิธีเก็บค่าสีโดยไม่ต้องแยกเป็น ตัวแปร `int r, g, b`\
  คือใช้คลาส Color มาช่วยยัด ให้เหลือ ตัวแปร int ตัวเดียว\
  วิธีเก็บของเขาคือ int มันขนาด 32bit พอจะเก็บ argb ที่อย่างละ 8bit(ค่า 0 - 255) ได้
  
  จึงเอา argb มา mask, shift bit แล้ว sum กัน จะได้แบบนี้\
  `int color = (A & 0xff) << 24 | (R & 0xff) << 16 | (G & 0xff) << 16 | (B & 0xff);`\
  โดยเรียกใช้ได้จาก `Color.argb(int alpha, int red, int green, int blue)`
  
  ตอนเอากลับมา
  ```
  int A = (color >> 24) & 0xff; // or color >>> 24
  int R = (color >> 16) & 0xff;
  int G = (color >>  8) & 0xff;
  int B = (color      ) & 0xff;
  ```
  โดยเรียกใช้ได้จาก `Color.red(int color)` `Color.green(int color)` `Color.blue(int color)`

  จาก https://developer.android.com/reference/android/graphics/Color.html