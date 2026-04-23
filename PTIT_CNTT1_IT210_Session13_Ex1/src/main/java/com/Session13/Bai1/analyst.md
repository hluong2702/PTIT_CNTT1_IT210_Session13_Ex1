1. Tại sao thiếu hibernate.dialect lại khiến Hibernate không thể khởi động?
   Mỗi hệ quản trị cơ sở dữ liệu (MySQL, PostgreSQL, Oracle, SQL Server...) có "ngôn ngữ" SQL riêng biệt (cú pháp phân trang, kiểu dữ liệu, các hàm đặc thù).

Dialect (Phương ngữ) đóng vai trò như một "phiên dịch viên". Nó giúp Hibernate biết cách chuyển đổi các câu lệnh HQL (Hibernate Query Language) hoặc các thao tác trên Object thành các câu lệnh SQL chuẩn xác cho loại Database mà bạn đang dùng.

Nếu không có Dialect, Hibernate sẽ không biết phải giao tiếp với Database như thế nào, dẫn đến việc dừng quá trình khởi động để tránh sai sót dữ liệu.

2. Thuộc tính nào giúp Hibernate tự động tạo bảng?
   Thuộc tính giúp Hibernate tự động đồng bộ hóa cấu trúc Class Java với Database là hibernate.hbm2ddl.auto. Các giá trị phổ biến bao gồm:

update: Tự động cập nhật cấu trúc bảng (thêm cột mới) mà không xóa dữ liệu cũ.

create: Luôn tạo mới bảng khi khởi động (xóa bảng cũ nếu đã tồn tại).

create-drop: Tạo bảng khi khởi động và xóa bảng khi tắt ứng dụng.