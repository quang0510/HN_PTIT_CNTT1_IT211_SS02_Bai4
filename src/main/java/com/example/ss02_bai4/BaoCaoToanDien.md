Phần 2: Báo cáo phân tích kiến trúc đề xuất
Dưới đây là báo cáo tổng hợp dành cho Ban Quản trị và Đội ngũ Kỹ thuật:

1. Đề xuất kiến trúc cụ thể
   Legacy Core Banking: Sử dụng SOAP Web Service.
   Microservices (Mobile/Web): Sử dụng RESTful API.
   Tích hợp: Sử dụng một lớp API Gateway hoặc Middleware (ESB) để chuyển đổi giữa hai giao thức
khi hệ thống Microservices cần truy xuất dữ liệu từ Core Banking.

2. Lý giải chi tiết các quyết định
   Về Bảo mật: Chọn SOAP cho Core vì cần tiêu chuẩn WS-Security để đảm bảo thông tin tài khoản không thể bị can thiệp ngay cả khi đi qua các proxy trung gian. Chọn REST cho Microservices vì có thể tận dụng OAuth2/JWT – tiêu chuẩn bảo mật hiện đại, gọn nhẹ và tối ưu cho Web/Mobile.
   Về Độ phức tạp: Chấp nhận độ phức tạp cao của SOAP ở hệ thống cũ để đổi lấy sự an toàn tuyệt đối. Ưu tiên sự đơn giản của REST ở hệ thống mới để tăng tốc độ ra mắt tính năng (Time-to-market).
   Về Khả năng tích hợp: SOAP cung cấp WSDL như một bản "hợp đồng" pháp lý giữa các dịch vụ legacy. REST cung cấp sự linh hoạt để tích hợp nhanh chóng với các bên thứ ba (ví dụ: ví điện tử, cổng thanh toán).

3. Khuyến nghị cho Công ty
   Giai đoạn chuyển đổi: Không nên cố gắng thay thế toàn bộ SOAP ở hệ thống cũ vì rủi ro mất mát dữ liệu là quá cao.
   Chuẩn hóa: Xây dựng tài liệu API rõ ràng (như Swagger/OpenAPI cho REST và WSDL cho SOAP) để các đội ngũ làm việc nhịp nhàng.
   Lớp đệm: Đầu tư vào một hệ thống API Gateway mạnh mẽ để quản lý tập trung luồng dữ liệu giữa hai thế giới SOAP và REST.

4. Glossary:
   SOAP (Simple Object Access Protocol):
   Là một giao thức (protocol) dựa trên XML để trao đổi thông tin giữa các hệ thống. Nó có quy tắc cực kỳ chặt chẽ, hoạt động dựa trên các tiêu chuẩn có sẵn và thường được dùng trong các môi trường doanh nghiệp yêu cầu độ an toàn dữ liệu cao.

REST (Representational State Transfer):
Không phải là giao thức, mà là một phong cách kiến trúc (architectural style). REST tận dụng các phương thức có sẵn của HTTP như GET, POST, PUT, DELETE để thao tác với dữ liệu. Nó tập trung vào sự đơn giản, hiệu suất và khả năng mở rộng.

WSDL (Web Services Description Language):
Một tệp tin định dạng XML đi kèm với SOAP. Nó đóng vai trò như một bản "hợp đồng" hoặc "hướng dẫn sử dụng", mô tả chi tiết các hàm mà dịch vụ cung cấp, tham số đầu vào và kiểu dữ liệu trả về. Client dựa vào đây để biết cách giao tiếp với Server.

JSON (JavaScript Object Notation):
Định dạng dữ liệu dạng văn bản cực kỳ nhẹ, dễ đọc đối với cả con người và máy tính. Đây là định dạng "thống trị" trong kiến trúc REST vì giúp tiết kiệm băng thông và tăng tốc độ xử lý cho ứng dụng Web/Mobile.

XML (Extensible Markup Language):
Ngôn ngữ đánh dấu dùng để cấu trúc dữ liệu dưới dạng các thẻ (tags). XML là định dạng duy nhất mà SOAP hỗ trợ. Mặc dù nó rất chi tiết và hỗ trợ các kiểu dữ liệu phức tạp, nhưng lại khá nặng nề (verbose) so với JSON.

Stateless (Tính không lưu trạng thái):
Một đặc điểm quan trọng của REST. Mỗi yêu cầu từ Client gửi lên Server phải chứa đầy đủ thông tin để Server hiểu và xử lý ngay lập tức. Server không lưu giữ bất kỳ dữ liệu nào về "phiên làm việc" (session) trước đó, giúp hệ thống dễ dàng mở rộng (Scale-out).

WS-Security (Web Services Security):
Một tập hợp các tiêu chuẩn bảo mật dành riêng cho SOAP. Nó cho phép mã hóa từng phần của tin nhắn XML và đính kèm chữ ký số để đảm bảo rằng thông tin không bị thay đổi trong suốt quá trình truyền tải qua nhiều lớp trung gian.

Idempotent (Tính lặp lại):
Một tính chất mà các phương thức như PUT và DELETE trong REST phải tuân thủ. Nghĩa là dù bạn thực hiện một yêu cầu nhiều lần thì kết quả cuối cùng trên hệ thống vẫn không thay đổi (khác với POST, mỗi lần gửi là một lần tạo mới).

Content Negotiation (Thương lượng nội dung):
Cơ chế trong REST cho phép Client yêu cầu định dạng dữ liệu mong muốn (ví dụ JSON hoặc XML) thông qua HTTP Header Accept. Server sẽ dựa vào đó để trả về định dạng tương ứng.