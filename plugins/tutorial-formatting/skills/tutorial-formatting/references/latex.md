# LaTeX

Đọc preamble, macro và một ví dụ gần đó. Dùng lại môi trường infobox, listing, caption và kiểu đánh số đã cấu hình. Không thay class hay thêm gói để giải quyết một lỗi cục bộ khi đã có lệnh phù hợp.

- Giữ cấp \section, \subsection, biến thể có dấu sao và tiêu đề ngắn nếu có. Đối chiếu cả mục lục và bookmark.
- Dùng \textbf, \emph, \texttt theo chức năng. Escape ký tự đặc biệt trong văn bản như \texttt{station\_id}, giữ nguyên trong verbatim. Không escape toàn tệp.
- Bảo toàn \label, \ref, \cite và khóa thư mục tài liệu. Đặt nhãn hình hoặc bảng sau \caption khi tạo mới. Dùng Hình~\ref{fig:example} với khóa thực tế.
- Giữ tỷ lệ khi giới hạn cả chiều rộng và cao. Xem các dòng tràn, hộp bị tách, chữ Việt trong code và vị trí float.
- Khi được phép dựng, dùng toolchain dự án và kiểm tra tham chiếu chưa giải quyết, cảnh báo tràn cùng trang thực tế. Không coi PDF cũ là kết quả của lần sửa mới.
