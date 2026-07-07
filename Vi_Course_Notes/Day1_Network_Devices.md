# 1. THIẾT BỊ MẠNG

## Mạng máy tính là gì?

Mạng máy tính là hệ thống viễn thông kỹ thuật số cho phép các **nút mạng (nodes)** kết nối, trao đổi và chia sẻ tài nguyên với nhau.

**Client** là thiết bị truy cập và sử dụng dịch vụ do **server** cung cấp.

**Server** là thiết bị cung cấp chức năng hoặc dịch vụ cho các client.

* Lưu ý: Một thiết bị có thể vừa là client trong một số trường hợp, vừa là server trong những trường hợp khác. Ví dụ: trong mạng ngang hàng (Peer-to-Peer).

## Switch – Thiết bị chuyển mạch (Tầng 2)

* Dùng để kết nối các thiết bị trong cùng một mạng LAN (mạng cục bộ).
* Có nhiều cổng mạng để các thiết bị đầu cuối như máy tính, máy in hoặc camera có thể kết nối vào.
* Không có chức năng kết nối giữa các mạng LAN khác nhau hoặc truyền dữ liệu trực tiếp ra Internet.

## Router – Bộ định tuyến (Tầng 3)

* Thường có ít cổng mạng hơn switch.
* Dùng để kết nối và truyền dữ liệu giữa các mạng LAN khác nhau.
* Có vai trò đưa dữ liệu từ mạng nội bộ ra Internet hoặc nhận dữ liệu từ Internet về mạng nội bộ.

## Firewall – Tường lửa

*(Có thể hoạt động ở tầng 3, tầng 4 hoặc tầng 7)*

* Firewall là thiết bị bảo mật mạng chuyên dụng, giúp kiểm soát lưu lượng dữ liệu đi vào và đi ra khỏi hệ thống mạng.
* Có thể được đặt ở bên trong hoặc bên ngoài mạng, tùy theo mô hình triển khai.
* Hoạt động bằng cách giám sát và cho phép hoặc chặn lưu lượng mạng dựa trên các quy tắc đã được cấu hình.
* Những firewall có khả năng lọc và bảo mật nâng cao hơn được gọi là **Next-Generation Firewall (NGFW)**, hay tường lửa thế hệ mới.
* Ngoài firewall dạng thiết bị, còn có firewall cài trực tiếp trên máy tính. Đây là phần mềm giúp kiểm soát lưu lượng ra vào của một thiết bị cụ thể, chẳng hạn như PC hoặc máy chủ.
