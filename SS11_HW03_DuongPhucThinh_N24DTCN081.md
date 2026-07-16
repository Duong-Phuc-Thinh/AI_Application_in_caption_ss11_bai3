# Bài 3: Đọc Hiểu, Dò Lỗi & Tái Cấu Trúc Mã Nguồn

## 1. Giải thích vì sao prompt cũ thất bại

Prompt cũ:

> "Tìm lỗi và sửa code giúp tôi."

Cách tiếp cận này dễ thất bại vì các lý do sau:

- **Không có ngữ cảnh nghiệp vụ:** AI chỉ nhìn thấy cú pháp và cấu trúc code, nhưng không biết điều kiện freeship chính xác của TechShop là đơn hàng có tổng tiền từ 500.000 VNĐ trở lên.

- **Lỗi logic vẫn hợp lệ về cú pháp:** Điều kiện `order.getTotalAmount() > 500000` không gây lỗi biên dịch và vẫn chạy bình thường. Vì vậy, nếu không có Business Rule để đối chiếu, AI khó xác định đây là lỗi.

- **AI có xu hướng ưu tiên lỗi dễ thấy:** AI thường tập trung vào việc rút gọn `if-else`, đổi sang toán tử ba ngôi hoặc cải thiện cách trình bày thay vì kiểm tra tính đúng đắn của quy tắc nghiệp vụ.

- **Không có tiêu chí kiểm tra:** Prompt không yêu cầu AI so sánh từng điều kiện trong code với yêu cầu nghiệp vụ cụ thể.

- **Không kiểm soát phạm vi refactor:** AI có thể chỉ sửa hình thức, thay đổi tên biến hoặc viết lại code nhưng vẫn giữ nguyên toán tử sai.

- **Nguy cơ tạo cảm giác đúng giả:** Code sau khi được AI làm ngắn hơn có thể trông sạch hơn nhưng vẫn sai chức năng. Đây là một dạng lỗi nguy hiểm vì khó phát hiện nếu chỉ review hình thức.

Kết luận: AI không thể tự suy ra chính xác Business Rule nếu người dùng không cung cấp. Muốn AI tìm được lỗi logic ẩn, prompt phải đưa ra luật nghiệp vụ rõ ràng để AI đối chiếu trực tiếp với mã nguồn.

## 2. Đoạn code trước khi sửa

```java
public boolean isEligibleForFreeShipping(Order order) {
    if (order.getTotalAmount() > 500000) {
        return true;
    } else {
        return false;
    }
}
```

## 3. Prompt nâng cao

```text
Vai trò:
Bạn là Senior Java Developer và Code Reviewer có kinh nghiệm phát hiện lỗi logic nghiệp vụ trong hệ thống E-commerce và refactor mã nguồn theo Clean Code.

Mục tiêu:
Phân tích hàm Java bên dưới, đối chiếu từng điều kiện với Business Rule được cung cấp, chỉ ra chính xác lỗi logic và refactor hàm sao cho ngắn gọn, dễ đọc nhưng không làm thay đổi yêu cầu nghiệp vụ.

Ngữ cảnh:
Đây là hàm kiểm tra điều kiện miễn phí vận chuyển của hệ thống TechShop. Khách hàng đang khiếu nại rằng đơn hàng có tổng tiền đúng 500.000 VNĐ vẫn bị tính phí vận chuyển.

Business Rule bắt buộc:
- Đơn hàng có tổng tiền từ 500.000 VNĐ trở lên được freeship.
- Điều kiện chính xác phải bao gồm cả trường hợp tổng tiền bằng 500.000 VNĐ.
- Đơn hàng dưới 500.000 VNĐ không được freeship.

Ràng buộc:
1. Phải so sánh Business Rule với điều kiện hiện tại trong code.
2. Phải chỉ rõ toán tử nào đang sai và vì sao.
3. Phải sửa toán tử logic để trường hợp đúng 500.000 VNĐ được freeship.
4. Phải loại bỏ khối if-else thừa và trả về trực tiếp biểu thức boolean.
5. Không sử dụng toán tử ba ngôi vì biểu thức so sánh đã trả về boolean.
6. Không thay đổi tên phương thức, kiểu trả về hoặc đối tượng Order.
7. Không bổ sung logic ngoài yêu cầu.
8. Giữ code tương thích với Java 17.
9. Nếu phát hiện rủi ro null hoặc vấn đề khác, chỉ nêu ở phần lưu ý, không tự ý thay đổi hành vi của hàm.

Định dạng đầu ra:
Trả lời theo đúng ba phần:
1. "Lỗi logic phát hiện được": giải thích ngắn gọn.
2. "Mã nguồn sau khi refactor": chỉ chứa đoạn code Java hoàn chỉnh trong code block.
3. "Giải thích refactor": nêu ngắn gọn vì sao cách viết mới đúng và sạch hơn.

Đoạn code cần phân tích:

public boolean isEligibleForFreeShipping(Order order) {
    if (order.getTotalAmount() > 500000) {
        return true;
    } else {
        return false;
    }
}
```

## 4. Kết quả AI trả về

### 4.1. Lỗi logic phát hiện được

- Business Rule quy định đơn hàng có tổng tiền **từ 500.000 VNĐ trở lên** được miễn phí vận chuyển.

- Cụm từ “từ 500.000 VNĐ trở lên” tương ứng với toán tử `>=`.

- Code hiện tại sử dụng toán tử `>` nên chỉ chấp nhận các đơn hàng có tổng tiền lớn hơn 500.000 VNĐ.

- Vì vậy, đơn hàng có tổng tiền đúng bằng 500.000 VNĐ bị trả về `false` và vẫn bị tính phí vận chuyển.

- Đây là lỗi logic nghiệp vụ, không phải lỗi cú pháp hay lỗi biên dịch.

### 4.2. Mã nguồn sau khi refactor

```java
public boolean isEligibleForFreeShipping(Order order) {
    return order.getTotalAmount() >= 500000;
}
```

### 4.3. Giải thích refactor

- Toán tử `>=` bảo đảm đơn hàng có tổng tiền đúng 500.000 VNĐ cũng được freeship.

- Biểu thức `order.getTotalAmount() >= 500000` đã tự trả về giá trị `boolean`, vì vậy không cần dùng khối `if-else`.

- Việc trả về trực tiếp biểu thức giúp mã nguồn ngắn gọn, dễ đọc và giảm số nhánh xử lý.

- Không cần dùng toán tử ba ngôi vì cách viết sau là dư thừa:

```java
return order.getTotalAmount() >= 500000 ? true : false;
```

- Phiên bản refactor giữ nguyên chức năng của phương thức, chỉ sửa đúng toán tử nghiệp vụ và loại bỏ cấu trúc điều kiện không cần thiết.

## 5. Một số trường hợp kiểm tra nên có

- Tổng tiền `499999` phải trả về `false`.

- Tổng tiền `500000` phải trả về `true`.

- Tổng tiền `500001` phải trả về `true`.

- Tổng tiền `0` phải trả về `false`.

Các trường hợp trên giúp xác nhận lỗi biên tại đúng ngưỡng 500.000 VNĐ đã được sửa.

## 6. Kết luận

- Prompt cũ thất bại vì không cung cấp Business Rule để AI đối chiếu với mã nguồn.

- Điều kiện `>` vẫn hợp lệ về cú pháp nên AI không thể chắc chắn đó là lỗi nếu không biết yêu cầu nghiệp vụ.

- Prompt nâng cao đã cung cấp đầy đủ vai trò, mục tiêu, ngữ cảnh, Business Rule, ràng buộc và định dạng đầu ra.

- Kết quả refactor đúng là thay `>` bằng `>=` và trả về trực tiếp biểu thức boolean:

```java
return order.getTotalAmount() >= 500000;
```

- Cách viết mới vừa sửa đúng lỗi nghiệp vụ, vừa tuân thủ nguyên tắc Clean Code.
