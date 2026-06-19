# BÀI 2: Tối ưu Prompt giải nghĩa Stack Trace và gỡ lỗi

## 1. Phân tích prompt thô

Prompt thô: "Tôi bị lỗi NullPointerException ở UserManager, sửa hộ tôi."

Prompt này chưa cung cấp mã nguồn, số dòng xảy ra lỗi, Stack Trace, trạng thái của biến `users` và yêu cầu cụ thể về cách sửa. `NullPointerException` có thể xuất hiện từ nhiều nguyên nhân khác nhau, nên AI dễ phải suy đoán và có thể đề xuất giải pháp không phù hợp, chẳng hạn công khai trường dữ liệu, thêm kiểm tra `null` tạm thời hoặc bỏ qua thao tác thêm người dùng.

## 2. Cấu trúc 5 thành phần của prompt tối ưu

- **Vai trò:** Chuyên gia gỡ lỗi Java, tức Java Debugger.
- **Mục tiêu:** Xác định nguyên nhân gốc rễ và sửa lỗi `NullPointerException`.
- **Ngữ cảnh:** Cung cấp đầy đủ lớp `UserManager` và Stack Trace thực tế.
- **Ràng buộc:** Khởi tạo danh sách bằng `ArrayList`, giữ trường dữ liệu ở phạm vi `private`, không phá vỡ tính đóng gói và không đổi mục đích của phương thức `addUser`.
- **Định dạng:** Trả lời bằng tiếng Việt, gồm phần phân tích Root Cause và một khối mã Java hoàn chỉnh.

## 3. Nội dung Prompt tối ưu và log chat thực tế

````text
Người dùng:
Bạn hãy đóng vai trò là một chuyên gia gỡ lỗi Java (Java Debugger).

Mục tiêu: Phân tích lỗi NullPointerException trong lớp UserManager dưới đây, xác định chính xác nguyên nhân gốc rễ (Root Cause) dựa trên mã nguồn và Stack Trace, sau đó đề xuất cách sửa an toàn nhất.

Mã nguồn hiện tại:

```java
import java.util.List;

public class UserManager {
    private List<String> users;

    public void addUser(String user) {
        users.add(user);
    }
}
```

Stack Trace thực tế:

```text
Exception in thread "main" java.lang.NullPointerException: Cannot invoke "java.util.List.add(Object)" because "this.users" is null
    at UserManager.addUser(UserManager.java:7)
    at Main.main(Main.java:6)
```

Ràng buộc:
1. Phải giải thích nguyên nhân gốc rễ, không chỉ mô tả tên lỗi.
2. Khởi tạo danh sách bằng ArrayList trong constructor.
3. Giữ trường users là private và không phá vỡ tính đóng gói của OOP.
4. Không thay đổi chức năng của phương thức addUser.
5. Sử dụng mã Java rõ ràng, an toàn và có thể biên dịch.

Định dạng đầu ra:
- Phần 1: Giải thích Root Cause bằng tiếng Việt.
- Phần 2: Cách sửa và lý do cách sửa bảo đảm Encapsulation.
- Phần 3: Một khối mã nguồn Java hoàn chỉnh.

AI:
Phần 1 - Root Cause:

Trường users mới chỉ được khai báo với kiểu List<String> nhưng chưa được gán một đối tượng danh sách cụ thể. Vì trường tham chiếu của đối tượng có giá trị mặc định là null, lệnh users.add(user) trong phương thức addUser đã gọi phương thức add trên một tham chiếu null. Stack Trace xác nhận this.users là null và lỗi phát sinh tại UserManager.java:7.

Phần 2 - Cách sửa:

Khởi tạo users bằng new ArrayList<>() trong constructor của UserManager. Trường users vẫn được khai báo private để mã bên ngoài không thể thay thế hoặc sửa trực tiếp danh sách nội bộ. Có thể khai báo thêm final vì tham chiếu danh sách chỉ cần được gán một lần trong constructor. Cách làm này bảo đảm mọi đối tượng UserManager đều có danh sách hợp lệ ngay sau khi được tạo.

Phần 3 - Mã nguồn hoàn chỉnh:

```java
import java.util.ArrayList;
import java.util.List;

public class UserManager {
    private final List<String> users;

    public UserManager() {
        this.users = new ArrayList<>();
    }

    public void addUser(String user) {
        users.add(user);
    }
}
```
````

## 4. Mã nguồn Java hoàn chỉnh và an toàn

```java
import java.util.ArrayList;
import java.util.List;

public class UserManager {
    private final List<String> users;

    public UserManager() {
        this.users = new ArrayList<>();
    }

    public void addUser(String user) {
        users.add(user);
    }
}
```

## 5. Giải thích tính an toàn của giải pháp

Constructor bảo đảm `users` luôn được khởi tạo trước khi bất kỳ phương thức nào của đối tượng được gọi. Từ khóa `private` ngăn mã bên ngoài truy cập trực tiếp vào danh sách, còn `final` ngăn tham chiếu `users` bị gán lại sau khi khởi tạo. Vì vậy, giải pháp xử lý đúng nguyên nhân gốc rễ mà vẫn duy trì tính đóng gói của lớp.
