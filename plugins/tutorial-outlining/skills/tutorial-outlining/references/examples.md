# Ví dụ ra quyết định

- MLflow. So sánh logging thủ công và tự động trong một chủ đề. Trong bài tích hợp, ghi tham số, chỉ số và artifacts của cùng Run. Ghi phiên bản mã nguồn và dữ liệu ngay tại đây để bài tái lập có đủ đầu vào.
- Model Registry. Giữ đăng ký phiên bản và chuyển phiên bản đang sử dụng thành hai mục nếu mỗi mục có tiêu chí kiểm tra riêng. Chuẩn bị hai phiên bản trước bài rollback.
- Docker Compose. Với cấu hình có sẵn, dẫn từ hạn chế của môi trường cá nhân sang kiến trúc dùng chung rồi triển khai và kiểm tra. Nếu người học phải tự thiết kế mạng và lưu trữ, cân nhắc tách bài cấu hình.
- dbt. Gộp khai báo kiểm tra và chạy kiểm tra vào bài xác minh chất lượng. Giữ quyết định cho phép xuất bản dữ liệu thành mục riêng khi người học phải xử lý cả trường hợp thất bại.
