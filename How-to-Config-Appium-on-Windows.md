# Cách cài đặt Appium trên Windows

### Các thứ yêu cầu
1. Android SDK và nên tạo ANDROID_HOME luôn vì mỗi lần chạy sẽ tiện hơn.
2. Java JDK
3. Appium Desktop Apps
4. Phầm mềm giả lập Android hoặc một chiếc device chạy Android thật. Yêu cầu phải có API >= 17. Mình gợi ý dùng Genymotion vì khá là nhẹ với những bạn có PC cấu hình yếu.
5. Java IDE (IntelliJ, Eclipse, Netbeans ...). Tại bài hướng dẫn này thì mình sử dụng IntelliJ 14

### Các bước tiến hành
1. Clone git này về https://github.com/vietch2612/WhatsappAutomationJava.git
2. Import project vào IDE của bạn đang dùng.
3. Chạy **Appium.exe** đã download từ lúc trước.

Trong giao diện chính của Appium chúng ta sẽ chỉ quan tâm tới 3 mục: _Android Settings, General Settings_ và _Inspector_.

Trong Android Settings sẽ có nhiều config để chúng ta chọn, nhưng thường là khi sử sụng Inspector nên nếu không dùng Inspector thì không cần settings cũng được. Mục _Android SDK_ chỉ cần settings trong trường hợp bạn chưa thiết lập **ANDROID_HOME**.