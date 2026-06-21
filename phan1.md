# Phần 1 - Phân tích logic: Session-based Authentication vs JWT

## Session-based Authentication

| Ưu điểm | Nhược điểm |
|---------|-----------|
| **Dễ triển khai & quen thuộc**: Cơ chế session truyền thống, nhiều framework hỗ trợ sẵn (Spring Session, Express-session), giúp đội ngũ nhanh chóng đưa hệ thống vào vận hành. | **Khả năng mở rộng hạn chế**: Session lưu trên server gây tốn bộ nhớ. Với hàng triệu người dùng đồng thời, cần giải pháp session store tập trung (Redis/DB), tạo độ trễ và điểm nghẽn. |
| **Thu hồi chủ động**: Server có thể hủy session bất kỳ lúc nào — phù hợp với tính năng quản lý phiên đăng nhập của người dùng Blockchain Explorer (vd: khóa tài khoản khi phát hiện bất thường). | **Không phù hợp với kiến trúc phân tán**: Session gắn với server cụ thể (sticky session) hoặc cần shared store, gây phức tạp cho microservices. Mobile app phải gửi cookie — không tự nhiên và khó quản lý. |

## JSON Web Token (JWT)

| Ưu điểm | Nhược điểm |
|---------|-----------|
| **Scalability vượt trội**: JWT là stateless, không cần lưu trên server. Mọi thông tin xác thực nằm trong token. Hệ thống có thể scale ngang (horizontal scaling) mà không cần shared session store — phù hợp với triệu người dùng. | **Không thể thu hồi chủ động**: Một JWT hợp lệ vẫn được chấp nhận đến khi hết hạn. Nếu token bị lộ, cần thêm blacklist (làm mất stateless) hoặc dùng access/refresh token ngắn hạn. |
| **Tối ưu cho microservices & cross-platform**: JWT hoạt động qua HTTP Header, dễ dùng với REST API, mobile app, và giữa các microservices. Không cần cookie hay session store — mỗi service tự verify token độc lập. | **Kích thước token lớn**: Payload chứa thông tin người dùng làm token nặng hơn session ID, ảnh hưởng băng thông khi gửi kèm mỗi request. |

## Đề xuất: **JWT + Refresh Token mechanism**

Blockchain Explorer là hệ thống public, phân tán, phục vụ toàn cầu. JWT giải quyết triệt để scalability, cross-platform, và microservices. Kết hợp với refresh token ngắn hạn (15-30 phút) và refresh token dài hạn (7 ngày) để vừa đảm bảo an toàn, vừa giữ được ưu điểm stateless.
