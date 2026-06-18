# Tối Ưu Hóa Prompt Đặc Tả Yêu Cầu Chức Năng

## Prompt hoàn chỉnh theo cấu trúc 5 thành phần

### Vai trò (Role)

Bạn là một **Senior Business Analyst và System Analyst** có kinh nghiệm xây dựng tài liệu SRS cho các hệ thống thương mại điện tử áp dụng chuẩn bảo mật JWT (JSON Web Token) và RBAC (Role-Based Access Control).

### Mục tiêu (Goal)

Hãy xây dựng phần **Functional Requirements** cho module **Authentication - Đăng nhập (Login)** của dự án **Shop AI** với mức độ chi tiết đủ để đội Backend, Frontend, QA và Security có thể triển khai và kiểm thử trực tiếp.

### Ngữ cảnh (Context)

Hệ thống Shop AI sử dụng:

* JWT Access Token để xác thực người dùng.
* RBAC để phân quyền theo vai trò (Admin, Staff, Customer).
* Người dùng đăng nhập bằng Email và Password.
* Sau khi xác thực thành công, hệ thống cấp JWT Token cho người dùng.
* Các API nghiệp vụ yêu cầu JWT hợp lệ mới được truy cập.

### Ràng buộc (Constraints)

Bắt buộc mô tả đầy đủ:

1. Luồng đăng nhập thành công.
2. Điều kiện tiền đề (Pre-conditions).
3. Dữ liệu đầu vào và đầu ra.
4. Các quy tắc xác thực Email và Password.
5. Các thông báo lỗi tương ứng.

Đặc biệt phải đặc tả chi tiết cách hệ thống xử lý các trường hợp ngoại lệ sau:

### Edge Case 1: Sai mật khẩu quá 5 lần

* Hệ thống phải ghi nhận số lần đăng nhập thất bại.
* Sau 5 lần nhập sai liên tiếp, tài khoản bị khóa tạm thời.
* Mô tả thời gian khóa và thông báo trả về cho người dùng.
* Mô tả cách hệ thống reset bộ đếm khi đăng nhập thành công.

### Edge Case 2: JWT Token hết hạn trong khi phiên làm việc đang diễn ra

* Hệ thống phát hiện token hết hạn như thế nào.
* API phản hồi mã lỗi nào.
* Người dùng được xử lý ra sao.
* Có yêu cầu đăng nhập lại hay sử dụng Refresh Token hay không.

### Edge Case 3: Tài khoản Inactive vẫn cố gắng đăng nhập

* Hệ thống kiểm tra trạng thái tài khoản tại bước nào.
* Không cấp JWT Token cho tài khoản Inactive.
* Thông báo lỗi cụ thể trả về.
* Ghi log sự kiện phục vụ kiểm toán bảo mật.

Ngoài ra phải chỉ ra:

* Security Requirements.
* Audit Logging Requirements.
* Validation Rules.
* Error Handling Rules.

Không được bỏ sót bất kỳ trường hợp ngoại lệ nào ở trên.

### Định dạng đầu ra (Output Format)

Xuất kết quả dưới dạng tài liệu SRS chuyên nghiệp với cấu trúc:

1. Functional Overview
2. Actors
3. Preconditions
4. Main Success Flow
5. Business Rules
6. Validation Rules
7. Security Requirements
8. Exception Flows

    * Wrong Password > 5 Times
    * Expired JWT Token
    * Inactive Account Login
9. Post Conditions
10. Audit Logging Requirements
11. Error Codes Table

Sử dụng ngôn ngữ đặc tả nghiệp vụ chuẩn BA/SA, trình bày bằng Markdown.
