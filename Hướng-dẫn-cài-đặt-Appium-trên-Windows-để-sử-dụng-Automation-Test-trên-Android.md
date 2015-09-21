### Các phần mềm yêu cầu. (Dành cho Windows)
1. Java JDK [http://www.oracle.com/technetwork/java/javase/downloads/index.html](http://www.oracle.com/technetwork/java/javase/downloads/index.html)
2. Android SDK [https://developer.android.com/sdk/index.html](https://developer.android.com/sdk/index.html)
3. Appium Desktop Apps [http://appium.io/downloads.html](http://appium.io/downloads.html)
4. Phầm mềm giả lập Android hoặc một chiếc device chạy Android thật. Yêu cầu phải có API >= 17 (4.2). Mình gợi ý dùng Genymotion vì khá là nhẹ với những bạn có PC cấu hình yếu. [https://www.genymotion.com/](https://www.genymotion.com/)
5. Java IDE (IntelliJ, Eclipse, Netbeans ...). Tại bài hướng dẫn này thì mình sử dụng IntelliJ 14 https://www.jetbrains.com/idea/download/

### Các bước tiến hành
##### Chạy **Appium.exe** đã download từ lúc trước.

> Trong giao diện chính của Appium chúng ta sẽ chỉ quan tâm tới 3 mục: _Android Settings, General Settings_ và _Inspector_.

[**Android Settings**]

> Trong Android Settings sẽ có nhiều config để chúng ta chọn, nhưng thường là khi sử sụng Inspector nên nếu không dùng Inspector thì không cần settings cũng được. Mục _Android SDK_ chỉ cần settings trong trường hợp bạn chưa thiết lập **ANDROID_HOME**.

[**General Settings**]

> * Server Address: Là địa chỉ mà chúng ta sẽ dùng để Remote trong code. Nếu dùng để test tại local thì để mặc định cũng được.
> * Pre-Launch Application:
> * Override Existing Session:
> * Use Remote Server:
> * Selenium Grid Configuration file:

##### Clone git này về https://github.com/vietch2612/WhatsappAutomationJava.git
##### Import project vào IDE của bạn đang dùng. 
##### Đợi IDE import các libraries rồi Run Register.java và xem kết quả thôi