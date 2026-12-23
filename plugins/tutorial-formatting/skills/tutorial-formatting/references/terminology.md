# Quyết định theo chức năng

1. Xác định đối tượng. Giữ nguyên tên sản phẩm, API, cờ lệnh, nhãn giao diện cần đối chiếu và định danh. Dùng đúng cách viết dbt, PyTorch, PostgreSQL, GitHub.
2. Dùng tiếng Việt cho từ phổ thông trong ngữ cảnh. Ví dụ yêu cầu, đặc tả, tiêu chuẩn, ngưỡng chấp nhận. Nếu Threshold là tên trường thật trên giao diện, giữ đúng nhãn ở bước thao tác.
3. Với khái niệm cần tra cứu, chọn tên Việt tự nhiên nếu giữ được nghĩa. Có thể dùng “Khảo sát dữ liệu” cho Data Profiling, “Truy vết dữ liệu” cho Data Lineage trong mục hướng dẫn truy vết. Khi nội dung nói về quan hệ nguồn và biến đổi, kiểm tra xem tên thao tác có mô tả đủ khái niệm không.
4. Giữ tiếng Anh nếu tên dịch khó nhận diện, dài hoặc lẫn khái niệm khác. Data Observability, Quality Gate và Write-Audit-Publish là ví dụ theo ngữ cảnh. Không biến ví dụ thành từ điển thay thế cố định.

## Giới thiệu lần đầu

Tìm trong phần trước của cùng đơn vị đọc. Mục lục, nhãn hình, output và code có thể nhắc tên trước khi người đọc được giải thích. Xác định vị trí giải thích thực sự.

- Có hộp định nghĩa gần đó thì dùng tên Anh ở hộp. Xem [infobox.md](infobox.md).
- Không có hộp thì dùng “chỉ số chất lượng (Data Quality Metrics)” khi người đọc cần đối chiếu tên Anh. Phân biệt phép đo (Measures) với chỉ số (Metrics).
- Nếu viết tắt sẽ dùng lại, giới thiệu một lần như “Root Cause Analysis (RCA)”. Giữ viết tắt đã được tác giả chọn. Không tự đặt viết tắt cho thuật ngữ chỉ xuất hiện một lần.
- Về sau dùng tên đã chọn theo chức năng. Có thể nhắc lại khi chương độc lập, khi phân biệt hai khái niệm hoặc khi cần tìm đúng nhãn công cụ.

Khi rà toàn bài, đối chiếu theo khái niệm, vị trí giới thiệu, tên Việt, tên Anh, viết tắt và định danh liên quan. Chỉ lập bảng thuật ngữ thành tệp nếu được yêu cầu.

## Chọn từ theo thao tác

Trong bài thực hành, “kiểm tra phiên bản mô hình” phù hợp khi thử đầu vào và đối chiếu dự đoán. Giữ “kiểm định” trong kiểm định giả thuyết thống kê. Với Model Promotion, mô tả hành động “đưa phiên bản vào sử dụng” nếu đúng với quy trình, tránh hàm ý phải tạo phiên bản mới.

Ưu tiên “làm việc nhóm” cho Team Collaboration và “truy vết nguồn gốc mô hình” khi hướng dẫn lần theo Model Lineage. Giữ cách gọi tác giả đã chọn như “MLflow Model Format và Model Flavors”. Rà cả đoạn dẫn, ví dụ và kết quả học tập sau khi đổi thuật ngữ.
