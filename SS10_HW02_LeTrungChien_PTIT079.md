# BÀI 2: TỐI ƯU HÓA PROMPT ĐẶC TẢ YÊU CẦU CHỨC NĂNG

## 1. Prompt tối ưu

```text
Role:
Bạn là một Senior Business Analyst kiêm System Analyst với hơn 10 năm kinh nghiệm viết tài liệu SRS và Functional Requirements cho các hệ thống thương mại điện tử.

Objective:
Hãy xây dựng tài liệu Functional Requirements cho module Authentication của hệ thống Shop AI.

Context:
- Hệ thống Shop AI sử dụng JWT Authentication.
- Hệ thống áp dụng mô hình phân quyền RBAC.
- Người dùng đăng nhập bằng email và mật khẩu.
- Sau khi xác thực thành công hệ thống cấp JWT Token.
- Token được sử dụng để truy cập các API được phân quyền.
- Mỗi người dùng thuộc một Role như ADMIN, STAFF hoặc CUSTOMER.

Constraints:
- Mô tả đầy đủ luồng đăng nhập.
- Xác định rõ Input, Output, Business Rules.
- Liệt kê điều kiện thành công và thất bại.
- Bắt buộc đặc tả các trường hợp ngoại lệ:
    1. Người dùng nhập sai mật khẩu quá 5 lần.
    2. JWT Token hết hạn trong lúc phiên làm việc đang diễn ra.
    3. Tài khoản ở trạng thái Inactive nhưng cố gắng đăng nhập.
- Mô tả cách hệ thống phản hồi.
- Mô tả mã lỗi nếu có.
- Không viết code.
- Viết theo góc nhìn tài liệu SRS.

Format:
Trình bày theo cấu trúc:
1. Functional Overview
2. Actors
3. Preconditions
4. Functional Requirements
5. Main Flow
6. Business Rules
7. Exception Handling
8. Post Conditions
9. Non-functional Security Requirements
```

---

# 2. Functional Requirements do AI sinh ra

```text
FUNCTIONAL REQUIREMENTS
MODULE: AUTHENTICATION – SHOP AI

1. Functional Overview

Module Authentication cho phép người dùng xác thực danh tính và truy cập hệ thống Shop AI thông qua JWT và RBAC.

2. Actors

- Customer
- Staff
- Admin
- Authentication Service

3. Preconditions

- Người dùng đã được tạo tài khoản.
- Tài khoản tồn tại trong hệ thống.
- Người dùng có Role hợp lệ.
- Hệ thống Authentication hoạt động bình thường.

4. Functional Requirements

FR-01: Đăng nhập hệ thống
- Người dùng nhập email và mật khẩu.
- Hệ thống kiểm tra thông tin.
- Nếu hợp lệ, hệ thống tạo JWT Token.

FR-02: Phân quyền người dùng
- Hệ thống xác định Role.
- Chỉ cho phép truy cập các tài nguyên tương ứng.

FR-03: Sinh JWT Token
- Token chứa thông tin User ID.
- Token chứa Role.
- Token có thời gian hết hạn.

FR-04: Xác thực Token
- Các API yêu cầu Token hợp lệ.
- Token không hợp lệ sẽ bị từ chối.

5. Main Flow

Bước 1: Người dùng nhập email và mật khẩu.

Bước 2: Hệ thống kiểm tra tài khoản.

Bước 3: Hệ thống kiểm tra trạng thái tài khoản.

Bước 4: Hệ thống xác thực mật khẩu.

Bước 5: Hệ thống xác định Role.

Bước 6: Hệ thống tạo JWT Token.

Bước 7: Hệ thống trả về Access Token.

6. Business Rules

BR-01:
Email phải tồn tại.

BR-02:
Mật khẩu phải chính xác.

BR-03:
Tài khoản phải ở trạng thái Active.

BR-04:
Người dùng chỉ được truy cập tài nguyên thuộc Role của mình.

BR-05:
JWT Token phải còn hiệu lực.

7. Exception Handling

EX-01: Sai mật khẩu quá 5 lần
- Hệ thống tăng bộ đếm số lần đăng nhập thất bại.
- Khi vượt quá 5 lần:
    + Khóa tạm thời tài khoản.
    + Từ chối đăng nhập.
    + Ghi log bảo mật.
- Thông báo:
    "Tài khoản đã bị khóa do đăng nhập sai quá số lần cho phép."

EX-02: JWT Token hết hạn
- Hệ thống từ chối yêu cầu API.
- Trả về mã lỗi 401 Unauthorized.
- Yêu cầu người dùng đăng nhập lại.
- Xóa phiên đăng nhập hiện tại.

EX-03: Tài khoản Inactive
- Hệ thống không cho phép đăng nhập.
- Không cấp JWT Token.
- Trả về thông báo:
    "Tài khoản đã bị khóa hoặc vô hiệu hóa."

8. Post Conditions

- Người dùng nhận JWT Token nếu đăng nhập thành công.
- Hệ thống ghi nhận lịch sử đăng nhập.
- Thông tin Role được lưu trong Token.

9. Non-functional Security Requirements

- Mật khẩu phải được mã hóa.
- JWT phải có thời gian hết hạn.
- Hệ thống ghi log các sự kiện bảo mật.
- Các API phải xác thực Token.
- Phân quyền phải được kiểm tra ở mọi request.
```
