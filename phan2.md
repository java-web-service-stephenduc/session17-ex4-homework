# Phần 2 - Báo cáo đề xuất

## Đánh giá & Lựa chọn chiến lược xác thực cho Blockchain Explorer

Blockchain Explorer yêu cầu xác thực đáp ứng ba tiêu chí then chốt: **khả năng mở rộng** phục vụ triệu người dùng, **hoạt động mượt mà trên đa nền tảng** (web, mobile), và **tích hợp dễ dàng trong kiến trúc microservices phân tán**.

### Session-based Authentication

**Ưu điểm:**
- Dễ triển khai, framework hỗ trợ sẵn, quen thuộc với đội ngũ phát triển.
- Thu hồi chủ động: server hủy session ngay lập tức khi cần (khóa tài khoản, phát hiện xâm nhập).

**Nhược điểm:**
- Khả năng mở rộng kém: session lưu server, cần shared store (Redis/DB) khi scale ngang, tạo độ trễ và điểm nghẽn với triệu người dùng.
- Không phù hợp kiến trúc phân tán: phụ thuộc cookie, khó tích hợp mobile app và microservices.

### JSON Web Token (JWT)

**Ưu điểm:**
- Scalability vượt trội: stateless, không lưu server, scale ngang không giới hạn — mỗi request tự xác thực.
- Tối ưu cho microservices & cross-platform: dùng HTTP Header, tích hợp REST API, mobile, và mọi service trong hệ thống phân tán.

**Nhược điểm:**
- Không thu hồi token ngay lập tức; cần blacklist hoặc access token ngắn hạn để giảm rủi ro.
- Kích thước token lớn hơn session ID do chứa payload, ảnh hưởng băng thông mỗi request.

### Kết luận

Tôi đề xuất **JWT kết hợp Refresh Token** cho Blockchain Explorer. Giải pháp này đáp ứng đầy đủ ba quy tắc nghiệp vụ: scalability vô hạn nhờ stateless, hoạt động nhất quán trên mọi nền tảng, và tích hợp tự nhiên với microservices mà không cần shared state. Đi kèm là chiến lược token ngắn hạn (access token 15-30 phút) + refresh token dài hạn, kết hợp blacklist cho các trường hợp thu hồi khẩn cấp, cân bằng giữa hiệu năng và bảo mật cho hệ thống tầm cỡ toàn cầu.
