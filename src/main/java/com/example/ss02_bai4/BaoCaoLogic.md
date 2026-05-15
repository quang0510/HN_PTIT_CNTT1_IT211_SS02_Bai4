Phần 1: Phân tích logic - SOAP vs REST trong bối cảnh Tài chính
Để đưa ra đề xuất, chúng ta cần so sánh dựa trên các tiêu chí kỹ thuật khắt khe của ngành ngân hàng:

1. Đối với hệ thống Legacy Core Banking (Hệ thống cũ)
   Hệ thống này đòi hỏi tính toàn vẹn dữ liệu tuyệt đối (ACID) và các giao dịch phân tán phức tạp.
   Lựa chọn tối ưu: SOAP.
   Lý do:
   Bảo mật: SOAP hỗ trợ WS-Security, một tiêu chuẩn bảo mật cấp doanh nghiệp cực kỳ mạnh mẽ,
cho phép mã hóa và chữ ký số ở mức tin nhắn (message-level). Điều này vượt xa tính bảo mật của lớp truyền tải (SSL/TLS) thông thường.
   Tính toàn vẹn (ACID): SOAP hỗ trợ các giao dịch phân tán thông qua WS-AtomicTransaction, đảm bảo rằng một giao dịch tài chính phức tạp
đi qua nhiều dịch vụ hoặc DB khác nhau phải "tất cả thành công hoặc tất cả thất bại".
   Giao thức truyền tải: SOAP không chỉ chạy trên HTTP mà còn hỗ trợ SMTP, FTP, JMS... phù hợp với các hệ thống legacy lâu đời của ngân hàng.
   Chặt chẽ (Strict Contract): Với WSDL (Web Services Description Language), SOAP buộc client và server phải tuân 
thủ nghiêm ngặt cấu trúc dữ liệu, giảm thiểu sai sót trong các giao dịch chuyển tiền.

2. Đối với hệ thống Microservices (Hệ thống mới)
   Hệ thống này đòi hỏi tốc độ phát triển, hiệu suất cao trên thiết bị di động và khả năng mở rộng.
   Lựa chọn tối ưu: REST.
   Lý do:
   Hiệu suất: REST sử dụng JSON – định dạng dữ liệu cực kỳ nhẹ so với XML của SOAP. Việc phân tích cú pháp (parsing) JSON tốn ít CPU và RAM hơn,
điều này tối quan trọng cho ứng dụng di động và các microservices chạy trong container.
   Khả năng mở rộng (Stateless): Bản chất không lưu trạng thái (stateless) giúp REST dễ dàng scale ngang. 
Bạn có thể thêm hàng trăm server để đáp ứng lượng truy cập lớn mà không gặp khó khăn trong việc quản lý session.
   Phát triển nhanh: REST dễ học, dễ triển khai và có cộng đồng hỗ trợ khổng lồ. Việc tích hợp với các ứng dụng Web/Mobile hiện đại là "bản năng" của REST.
   Caching: REST hỗ trợ cơ chế cache của HTTP (Etag, Cache-Control), giúp giảm tải cho server và tăng tốc độ phản hồi cho người dùng cuối.