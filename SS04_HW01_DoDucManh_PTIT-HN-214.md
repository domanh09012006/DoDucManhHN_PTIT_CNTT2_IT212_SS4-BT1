# BÀI 1: Phân tích & Lựa chọn (Thực hành thiết kế prompt tối ưu hóa mã nguồn)

## Đáp án

**Chọn phương án B.**

---

## Phân tích tại sao phương án B là tối ưu

Phương án B đáp ứng đầy đủ 5 thành phần của một Prompt hiệu quả: **Role, Goal, Context, Constraint, Format**, giúp AI tạo ra kết quả chính xác ngay từ lần đầu.

### 1. Role (Vai trò)

> "Hãy đóng vai trò là một Java Senior Developer."

AI được định hướng đóng vai một lập trình viên nhiều kinh nghiệm nên sẽ ưu tiên các nguyên tắc Clean Code và kỹ thuật refactor phù hợp.

### 2. Goal (Mục tiêu)

> "Tái cấu trúc logic rẽ nhánh lồng nhau của class DiscountService thành guard clauses."

Mục tiêu được mô tả rõ ràng, giúp AI biết chính xác cần chuyển từ if-else lồng nhau sang điều kiện bảo vệ (return sớm).

### 3. Context (Ngữ cảnh)

> "Refactor class DiscountService sử dụng Java 11."

Prompt đã cung cấp ngữ cảnh về lớp cần chỉnh sửa và phiên bản Java sử dụng, giúp AI sinh mã nguồn phù hợp.

### 4. Constraint (Ràng buộc)

Prompt quy định rõ:

- Giữ nguyên logic tính chiết khấu.
- Không thay đổi kiểu dữ liệu đầu vào và đầu ra.
- Chỉ thay đổi cách tổ chức mã nguồn.

Điều này giúp tránh làm sai nghiệp vụ khi refactor.

### 5. Format (Định dạng)

Prompt yêu cầu:

- Trả về mã nguồn Java hoàn chỉnh.
- Có giải thích ngắn bằng tiếng Việt.

Đầu ra rõ ràng, dễ đọc và dễ kiểm tra.

---

## Nhược điểm của phương án A

Prompt:

> "Tái cấu trúc code Java trên để nó đẹp hơn."

### Hạn chế

- Không có Role.
- Không nêu rõ mục tiêu là sử dụng Guard Clauses.
- Không có ràng buộc giữ nguyên nghiệp vụ.
- Không yêu cầu định dạng đầu ra.

### Nguy cơ

- AI có thể đổi tên biến, chia hàm hoặc viết lại hoàn toàn theo cách khác.
- Có khả năng làm thay đổi logic tính chiết khấu.

---

## Nhược điểm của phương án C

Prompt:

> "Bỏ bớt if-else và sử dụng Java Stream API."

### Hạn chế

- Không có Role.
- Không có Context đầy đủ.
- Không có ràng buộc giữ nguyên nghiệp vụ.
- Không yêu cầu giải thích.

### Nguy cơ

- Stream API không phù hợp với bài toán điều kiện rẽ nhánh.
- AI có thể cố sử dụng Stream chỉ để làm mã ngắn hơn, khiến code khó hiểu và không đúng mục tiêu Clean Code.
- Có thể phát sinh lỗi logic khi chuyển đổi.

---

## Kết luận

Phương án **B** là lựa chọn tối ưu nhất vì đáp ứng đầy đủ 5 thành phần của một Prompt chất lượng:

| Thành phần | Có trong B |
|------------|------------|
| Role | Có |
| Goal | Có |
| Context | Có |
| Constraint | Có |
| Format | Có |

Nhờ đó AI hiểu đúng yêu cầu, giữ nguyên nghiệp vụ, áp dụng Guard Clauses đúng mục đích và tạo ra mã nguồn sạch, dễ đọc, dễ bảo trì.