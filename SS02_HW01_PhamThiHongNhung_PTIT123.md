Đáp án: C
Phân tích vì sao phương án C là tối ưu nhất

Phương án C lựa chọn đúng công cụ cho đúng loại công việc, giúp tận dụng tối đa khả năng của từng công cụ và giảm thiểu việc chuyển đổi ngữ cảnh (Context Switching).

1. Viết tài liệu API Guide → Web Chat

Web Chat (ChatGPT, Claude...) có thế mạnh về:

Diễn đạt ngôn ngữ tự nhiên.
Tổ chức tài liệu Markdown rõ ràng.
Giải thích nghiệp vụ và ví dụ sử dụng API.

Đây là tác vụ thiên về viết tài liệu nên không cần truy cập toàn bộ mã nguồn dự án.

2. Refactor đối tượng Book trên nhiều file → Agentic/Repository-wide Assistant

Tác vụ này liên quan đến nhiều tệp phụ thuộc lẫn nhau:

Book.java
BookService.java
BookController.java
BookRepository.java

Một Agentic Assistant có thể:

Đọc và hiểu toàn bộ repository.
Phân tích mối quan hệ giữa các file.
Cập nhật đồng bộ các thay đổi.
Hạn chế bỏ sót dependency hoặc lỗi phát sinh.

Đây chính là tình huống cần context window lớn ở cấp dự án.

3. Quick Fix lỗi cú pháp → Inline Code Assistant

Các lỗi như:

Thiếu dấu ;
Sai kiểu dữ liệu
Thiếu import

thường chỉ cần ngữ cảnh của vài dòng code xung quanh. Inline Assistant xử lý ngay trong IDE rất nhanh, không cần mở công cụ khác hay sao chép mã nguồn.

Vì sao phương án A chưa tốt?

A: Dùng Web Chat cho cả 3 tác vụ

Nhược điểm:

Phải liên tục copy/paste code giữa IDE và trình duyệt.
Tăng mạnh chi phí chuyển đổi ngữ cảnh.
Dễ bỏ sót file khi refactor nhiều thành phần liên quan.
Web Chat không nhìn thấy toàn bộ repository nếu người dùng không cung cấp đầy đủ mã nguồn.
Năng suất giảm do thao tác thủ công nhiều.

Đặc biệt với việc sửa đổi đồng thời Book.java, BookService.java, BookController.java và BookRepository.java, Web Chat rất dễ tạo ra các thay đổi không đồng bộ.

Vì sao phương án B chưa tốt?

B: Dùng Inline Code Assistant cho cả 3 tác vụ

Nhược điểm:

Inline Assistant rất mạnh ở mức dòng code hoặc hàm nhỏ.
Không phải công cụ tối ưu để viết tài liệu API dài và có cấu trúc.
Khả năng nhìn toàn bộ dự án thường hạn chế hơn Agentic Assistant.
Refactor xuyên nhiều file phụ thuộc có thể không chính xác hoặc cần người dùng thực hiện nhiều thao tác thủ công.

Nói cách khác, Inline Assistant phù hợp cho micro-task, nhưng không phải lựa chọn tốt nhất cho các tác vụ cần hiểu ngữ cảnh toàn bộ repository.

Kết luận

Chọn phương án C

Vì phương án này:

Sử dụng đúng công cụ cho từng loại công việc.
Tận dụng được ngữ cảnh phù hợp ở từng cấp độ (tài liệu → file → toàn bộ repository).
Giảm tối đa việc chuyển đổi ngữ cảnh.
Tăng năng suất và độ chính xác khi phát triển phần mềm.

Đây là cách làm thể hiện tư duy của một Augmented Developer hiện đại, biết kết hợp nhiều công cụ AI theo đúng thế mạnh của từng công cụ thay vì cố dùng một công cụ cho mọi tình huống.