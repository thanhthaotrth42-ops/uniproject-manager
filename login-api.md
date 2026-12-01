# API đăng nhập và phân quyền

## 1. Thông tin công việc
- Dự án: UniProject Manager
- Issue: #3
- Giai đoạn: Sprint 1
- Phân loại: Backend

## 2. Mục đích
Cho phép người dùng đăng nhập vào hệ thống
và sử dụng chức năng theo quyền được cấp.

## 3. Thiết kế API dự kiến
- Endpoint: /api/login
- Method: POST
- Đầu vào: Tên đăng nhập và mật khẩu.
- Đầu ra: Kết quả xác thực và JWT Token.

## 4. Phân quyền người dùng
- Sinh viên: Đăng ký đề tài và nộp báo cáo.
- Giảng viên: Quản lý đề tài và đánh giá.
- Admin: Quản lý tài khoản và hệ thống.

## 5. Quy trình xử lý
1. Tiếp nhận thông tin đăng nhập.
2. Kiểm tra tài khoản và mật khẩu.
3. Xác định quyền của người dùng.
4. Tạo JWT Token nếu xác thực thành công.
5. Trả về kết quả đăng nhập.

## 6. Ghi chú
Tài liệu thiết kế minh họa phục vụ demo
quy trình quản lý dự án trên GitHub Projects.
Chưa triển khai API thực tế.
