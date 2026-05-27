# BÁO CÁO THIẾT KẾ API TẠO ĐƠN HÀNG

## Phần 1 – Lý thuyết: So sánh POST và PUT

### 1. Bảng so sánh tiêu chí tuyển chọn

| Tiêu chí | HTTP POST | HTTP PUT |
| :--- | :--- | :--- |
| **Mục đích** | Tạo mới một tài nguyên cấp dưới bên trong một tập hợp. | Ghi đè/Thay thế hoàn toàn một tài nguyên tại một địa chỉ chính xác, hoặc tạo mới nếu chưa tồn tại. |
| **Tính Idempotent** (Lặp lại kết quả) | **Không (No):** Gửi nhiều request giống nhau sẽ tạo ra nhiều tài nguyên khác nhau trong hệ thống. | **Có (Yes):** Gửi nhiều request giống nhau thì trạng thái hệ thống vẫn không đổi sau lần đầu tiên. |
| **Khi nào dùng** | Khi client không biết trước ID của tài nguyên và việc sinh ID do server quyết định. | Khi client đã biết chính xác ID của tài nguyên để cập nhật hoặc tự định nghĩa ID khi tạo mới. |

### 2. Đánh giá ý kiến đồng nghiệp

* **Đồng nghiệp B đúng.**
* **Giải thích:** Nghiệp vụ yêu cầu hệ thống phải tự sinh `orderId` bằng UUID, nghĩa là client hoàn toàn không biết trước ID của đơn hàng khi nhấn nút "Đặt hàng". Theo chuẩn RESTful API, khi tạo mới tài nguyên mà ID do server quyết định, bắt buộc phải dùng phương thức POST. Nếu dùng PUT, client sẽ phải gửi request lên một endpoint cụ thể dạng `/api/v1/orders/{orderId}`, điều này không khả thi vì lúc đó đơn hàng chưa tồn tại và chưa có ID. 

Ngoài ra, việc đặt hàng không mang tính Idempotent. Nếu người dùng vô tình bấm nút đặt hàng nhiều lần, hệ thống phải tạo ra nhiều đơn hàng riêng biệt với các ID khác nhau chứ không được ghi đè đơn hàng cũ.