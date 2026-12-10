# CultureMap VN — Đặc tả sản phẩm

CultureMap VN giúp người dùng khám phá văn hóa và bản sắc địa phương Việt Nam
qua bản đồ, tìm kiếm và các bài viết có nguồn tham khảo. Nhóm chuẩn bị dữ liệu
cho khoảng 3–5 tỉnh/thành đại diện ba miền Bắc, Trung và Nam.

| Vai trò | Chức năng |
|---|---|
| Khách vãng lai | Chọn hoặc tìm địa phương, duyệt theo danh mục, tìm kiếm tri thức, đọc bài và mở nguồn tham khảo. |
| Thành viên | Khám phá nội dung, đề xuất bài mới, báo cáo sai lệch kèm minh chứng và theo dõi kết quả xử lý. |
| Quản trị viên | Biên soạn nội dung, kiểm chứng nguồn, xử lý đóng góp và báo cáo, công bố bài, quản lý lịch sử phiên bản và trạng thái tài khoản thành viên. |

Chương 3 đặc tả 10 use case. Đăng ký, đăng nhập và đăng xuất nằm trong FR-10.

## Khám phá và kiểm chứng nội dung

Các tỉnh/thành có dữ liệu được bật tương tác trên bản đồ. Người dùng chọn địa
phương và danh mục để duyệt các bài công khai. Mỗi bài hiển thị nguồn tham
khảo và thông tin phù hợp với loại nội dung.

Thành viên có thể gửi bài mới hoặc báo cáo thông tin sai hay đã lỗi thời.
Quản trị viên đối chiếu tư liệu trước khi quyết định. Khi chỉnh sửa một bài
đã công bố, hệ thống tạo phiên bản mới và giữ nội dung cùng nguồn của các bản
đã xuất bản.

## Lưu tri thức

UC-15 đặc tả phần mở rộng cho thành viên lưu hoặc bỏ lưu bài và xem danh
sách cá nhân. Khi mở lại bài,
hệ thống hiển thị phiên bản công khai hiện hành hoặc thông báo bài không còn
khả dụng. Xem UC-15, FR-35–FR-37 và BR-24–BR-27 trong báo cáo.

## Phạm vi AI

RAG hỗ trợ hỏi đáp trên trang bài đọc bằng tư liệu đã kiểm chứng
của phiên bản công khai. Câu trả lời đi kèm căn cứ hoặc thông báo khi tư liệu
chưa đủ. Nhóm cũng thực hiện thử nghiệm fine-tuning quy mô nhỏ trên một nhiệm
vụ liên quan đến sản phẩm. Phạm vi AI được trình bày ở Chương 5.

Xem yêu cầu chức năng, quy tắc nghiệp vụ và sơ đồ tại Chương 3 của
[báo cáo](report/culturemap-vn-report-outline.pdf).
