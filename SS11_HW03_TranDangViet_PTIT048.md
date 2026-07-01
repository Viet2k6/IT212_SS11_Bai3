# Bài 3: Đọc Hiểu, Dò Lỗi & Tái Cấu Trúc Mã Nguồn

## 1. Giải thích lý do thất bại của cách tiếp cận "giao phó hoàn toàn cho AI tìm lỗi"

Khi chúng ta dùng một prompt quá chung chung như _"Tìm lỗi và sửa code giúp tôi"_ cho đoạn mã có chứa `order.getTotalAmount() > 500000`, AI sẽ thất bại trong việc phát hiện lỗi vì:

- **Lỗi này thuộc về nghiệp vụ (Business Logic Bug), không phải lỗi cú pháp (Syntax Bug).** Về mặt lập trình thuần túy, câu lệnh điều kiện `> 500000` hoàn toàn hợp lệ và có thể biên dịch, chạy bình thường mà không văng lỗi (Exception/Crash).
- **Thiếu "Hệ quy chiếu" (Context):** Nếu không được cung cấp luật nghiệp vụ (Business Rule) của khách hàng, AI sẽ mặc định giả định rằng lập trình viên viết code `> 500000` là có chủ ý đúng như vậy.
- Vì không có hệ quy chiếu để bắt lỗi logic, AI sẽ tự động chuyển trọng tâm sang **lỗi phong cách (Style Code / Smell Code)**, tức là sẽ tập trung vào việc rút gọn cấu trúc mã nguồn (chẳng hạn thay thế khối `if-else` dài dòng bằng toán tử 3 ngôi hoặc trả thẳng về boolean) mà vẫn giữ nguyên điều kiện sai là `>`.

---

## 2. Thiết kế Prompt nâng cao

Dưới đây là Prompt được thiết kế để áp đặt Luật nghiệp vụ và yêu cầu AI rà soát lỗi logic, sau đó tiến hành Refactor:

```text
[Vai trò]
Đóng vai một Tech Lead dày dặn kinh nghiệm, chuyên về kiểm định chất lượng phần mềm (QA/Review Code) của hệ thống e-commerce TechShop.

[Mục tiêu]
Dò tìm lỗi ẩn về nghiệp vụ trong đoạn mã nguồn kiểm tra Freeship và tiến hành tái cấu trúc (Refactoring) lại mã nguồn sao cho gọn gàng, tuân thủ tiêu chuẩn Clean Code.

[Ngữ cảnh]
- Luật nghiệp vụ (Business Rule) bắt buộc: Đơn hàng từ 500.000 VNĐ trở lên (nghĩa là giá trị đơn hàng lớn hơn hoặc BẰNG 500.000) thì sẽ được tính là hợp lệ để Freeship.
- Mã nguồn hiện tại của chức năng đang bị khách hàng phản ánh lỗi (thu phí cả đơn tròn 500k):

public boolean checkFreeship(Order order) {
    if (order.getTotalAmount() > 500000) {
        return true;
    } else {
        return false;
    }
}

[Ràng buộc]
1. Đối chiếu trực tiếp Luật nghiệp vụ với code hiện tại để chỉ ra chính xác sai sót ở toán tử so sánh nào.
2. Tái cấu trúc lại toàn bộ hàm `checkFreeship`: Loại bỏ hoàn toàn khối lệnh `if-else` thừa thãi (anti-pattern khi trả về kiểu boolean). Áp dụng quy tắc Clean Code để tối ưu hàm này về một dòng lệnh (1-liner) duy nhất và sửa lại toán tử cho chuẩn.

[Định dạng]
Hãy trình bày kết quả thành 2 phần:
- Phần 1: Phân tích lỗi sai toán tử và đề xuất hướng sửa.
- Phần 2: Cung cấp đoạn code sau khi đã Refactor trong một code block định dạng Java.
```

---

## 3. Kết quả mô phỏng trả về của AI sau khi áp dụng Prompt nâng cao

# Phần 1: Phân tích lỗi sai toán tử và đề xuất hướng sửa

## 1. Đối chiếu Business Rule với mã nguồn

**Luật nghiệp vụ:**

- Đơn hàng có giá trị **lớn hơn hoặc bằng 500.000 VNĐ (`>= 500000`)** sẽ được **Freeship**.

**Code hiện tại:**

```java
public boolean checkFreeship(Order order) {
    if (order.getTotalAmount() > 500000) {
        return true;
    } else {
        return false;
    }
}
```

## 2. Sai sót nghiệp vụ

- **Toán tử đang sử dụng:** `>`
- **Toán tử đúng theo yêu cầu:** `>=`

Điều này dẫn đến lỗi:

| Giá trị đơn hàng | Kết quả mong muốn |  Kết quả hiện tại  | Trạng thái |
| ---------------: | :---------------: | :----------------: | :--------: |
|          499.999 |  Không Freeship   |   Không Freeship   |    Đúng    |
|      **500.000** |   **Freeship**    | **Không Freeship** |  **Sai**   |
|          500.001 |     Freeship      |      Freeship      |    Đúng    |

Nguyên nhân là điều kiện `> 500000` **loại trừ trường hợp bằng đúng 500.000**, trong khi luật nghiệp vụ yêu cầu **"từ 500.000 trở lên"**.

## 3. Đề xuất hướng sửa

Cần thực hiện đồng thời hai thay đổi:

- **Sửa toán tử so sánh** từ:

  ```java
  >
  ```

  thành:

  ```java
  >=
  ```

- **Refactor theo Clean Code**:
  - Loại bỏ hoàn toàn `if-else` vì hàm chỉ trả về giá trị boolean.
  - Trả về trực tiếp kết quả của biểu thức điều kiện để mã ngắn gọn, rõ ràng và dễ bảo trì.

---

# Phần 2: Code sau khi Refactor

```java
public boolean checkFreeship(Order order) {
    return order.getTotalAmount() >= 500000;
}
```

## Lợi ích của phiên bản Refactor

- Đúng với **Business Rule** (`>= 500000`).
- Loại bỏ **if-else** dư thừa (anti-pattern đối với hàm trả về `boolean`).
- Mã nguồn ngắn gọn, dễ đọc và tuân thủ nguyên tắc **Clean Code**.
- Giảm số nhánh điều kiện, giúp việc bảo trì và kiểm thử dễ dàng hơn.
