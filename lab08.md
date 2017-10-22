# Espresso
* เป็นกาแฟ..
* เป็น UI testing framework ของ android จาก google เอง
* ใช้กับ emulator หรือ มือถือจริงได้ เหมือนกับมีคนกดจริง
* ไม่มีฟังชันแคปหน้าจอมาให้
* ตัวเลือก ui test ตัวอื่นๆ -> Robotium, Appium

# Basic
```java
onView(withId(R.id.my_view))        // withId(R.id.my_view) is a ViewMatcher
    .perform(click())               // click() is a ViewAction
    .check(matches(isDisplayed())); // matches(isDisplayed()) is a ViewAssertion
```


# Cheat sheet
https://developer.android.com/training/testing/espresso/cheat-sheet.html