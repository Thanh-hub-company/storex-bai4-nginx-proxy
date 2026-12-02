# Bài tập 4: Xây dựng hệ thống Reverse Proxy với Nginx

## 1. Nguyên nhân gây lỗi `502 Bad Gateway`
- Container `nginx_proxy` có địa chỉ `localhost` độc lập. Việc cấu hình `proxy_pass http://localhost:8081/` khiến Nginx tìm dịch vụ bên trong chính container của nó thay vì sang container khác, dẫn đến từ chối kết nối và trả về lỗi `502 Bad Gateway`.

## 2. Cách khắc phục
- Thay thế `localhost` bằng tên service được khai báo trong `docker-compose.yml` (`http://user_service:8081/` và `http://product_service:8082/`) để tận dụng DNS nội bộ của Docker Compose.
- Sử dụng dấu `/` ở cuối địa chỉ `proxy_pass` để Nginx tự động rewrite đường dẫn (cắt bỏ tiền tố `/users/` và `/products/` trước khi gửi request tới từng microservice).
- Thêm `depends_on` trong `docker-compose.yml` để đảm bảo các service backend khởi động trước Nginx.
