# 10. THE IPv4 HEADER (Header IPv4)

INTERNET PROTOCOL version 4 HEADER hay IPv4 HEADER.

HEADER được dùng ở LAYER 3 để giúp gửi data giữa các devices trên các network riêng biệt, thậm chí ở hai phía khác nhau của thế giới qua Internet.

Quá trình này được gọi là ROUTING (định tuyến).

IPv4 HEADER được dùng để ENCAPSULATE (đóng gói) một TCP hoặc UDP Segment.

Ôn lại:

![image](https://github.com/psaumur/CCNA/assets/106411237/64906e3c-0bae-4c2c-96ca-4e6850f3844a)

---

FIELDS OF THE IPv4 HEADER (các trường của IPv4 header)

![image](https://github.com/psaumur/CCNA/assets/106411237/f2667488-2769-4e62-bee7-eddbf9e00058)

| FIELD | # OF BITS |
| --- | --- |
| VERSION | 4 |
| IHL | 4 |
| DSCP | 6 |
| ECN | 2 |
| TOTAL LENGTH | 16 |
| IDENTIFICATION | 16 |
| FLAGS | 3 |
| FRAGMENT OFFSET | 13 |
| TIME TO LIVE | 8 |
| PROTOCOL | 8 |
| HEADER CHECKSUM | 16 |
| SOURCE ADDRESS | 32 |
| DESTINATION ADDRESS | 32 |
| OPTIONS | 320 Max |

---

VERSION:

- LENGTH (độ dài) là 4 bits.
- Xác định version của IP được dùng (IPv4 hoặc IPv6).
    - IPv4 = 0100 ở Binary (Decimal 4)
    - IPv6 = 0110 ở Binary (Decimal 6)

---

INTERNET HEADER LENGTH (IHL):

- LENGTH là 4 bits.
- Field cuối của IPv4 Header (Options) có độ dài thay đổi, nên field này cần thiết để chỉ ra tổng độ dài của header.
- Xác định độ dài header theo từng 4-BYTE INCREMENTS (mỗi đơn vị tăng là 4 bytes).
- Giá trị MINIMUM là 5 (5 * 4 bytes = 20 bytes) - OPTIONS Field rỗng.
- Giá trị MAXIMUM là 15 (15 * 4 bytes = 60 bytes).

MINIMUM IPv4 HEADER LENGTH = 20 Bytes!
MAXIMUM IPv4 HEADER LENGTH = 60 Bytes!

---

DSCP (Differentiated Services Code Point):

- LENGTH là 6 bits.
- Dùng cho QoS (Quality of Service - chất lượng dịch vụ).
- Dùng để ưu tiên delay-sensitive data (dữ liệu nhạy cảm với độ trễ) như voice streaming, video, v.v.

---

ECN (Explicit Congestion Notification):

- LENGTH là 2 bits.
- Cung cấp thông báo congestion (tắc nghẽn mạng) end-to-end giữa hai endpoints mà KHÔNG cần drop packets.
- Đây là optional feature (tính năng tùy chọn), yêu cầu cả hai endpoints và underlying network infrastructure (hạ tầng mạng bên dưới) cùng hỗ trợ.

---

TOTAL LENGTH:

- LENGTH là 16 bits.
- Chỉ tổng độ dài của packet (L3 Header + L4 Segment).
- Được đo bằng bytes, không phải theo 4-byte increments như IHL.
- Giá trị tối thiểu là 20 Bytes (IPv4 Header không có encapsulated data).
- Giá trị tối đa là 65,535 (giá trị 16-bit TỐI ĐA) = 2^16.

---

IDENTIFICATION:

- LENGTH là 16 bits.
- Nếu packet bị fragmented (phân mảnh) vì quá lớn, field này được dùng để xác định fragment thuộc về packet nào.
- Tất cả fragments của cùng một packet sẽ có IPv4 header riêng nhưng cùng giá trị trong field này.
- Packets bị fragmented nếu lớn hơn MTU (Maximum Transmission Unit).
- MTU thường là 1500 bytes, tức kích thước tối đa của một Ethernet frame.
- Fragments được receiving host (host nhận) reassemble (ghép lại).

---

FLAGS:

- LENGTH là 3 bits.
- Dùng để kiểm soát/xác định fragments.
- Bit 0: Reserved, luôn đặt là 0.
- Bit 1: Don't Fragment (DF bit), dùng để chỉ packet không được phân mảnh.
- Bit 2: More Fragments (MF bit), đặt là 1 nếu packet còn fragments khác; đặt là 0 với fragment cuối cùng hoặc khi KHÔNG có fragments.

---

FRAGMENT OFFSET:

- LENGTH là 13 bits.
- Dùng để chỉ vị trí của fragment trong IP Packet gốc chưa bị phân mảnh.
- Cho phép fragmented packets được ghép lại ngay cả khi các fragments đến không đúng thứ tự.

---

TIME TO LIVE (TTL):

- LENGTH là 8 bits.
- Router sẽ drop packet nếu TTL bằng 0.
- Dùng để ngăn infinite loops (vòng lặp vô hạn).
- Ban đầu được thiết kế để chỉ maximum lifetime (thời gian sống tối đa) của packet tính bằng giây.
- Trên thực tế, nó biểu thị 'hop count': mỗi lần packet đến một router, router giảm TTL đi 1.
- Recommended default TTL là 64.

---

PROTOCOL:

- LENGTH là 8 bits.
- Cho biết protocol của encapsulated Layer 4 PDU.
- Value of 1: ICMP
- Value of 6: TCP
- Value of 17: UDP
- Value of 89: OSPF (Dynamic Routing Protocol)
- Danh sách protocol numbers có trên Wikipedia: List of IP Protocol Numbers.

HEADER CHECKSUM:

- LENGTH là 16 bits.
- Một checksum được tính toán để kiểm tra lỗi trong IPv4 header.
- Khi router nhận packet, nó tính checksum của header và so sánh với giá trị trong field này của header.
- Nếu không khớp, router sẽ drop packet.
- Chỉ dùng để kiểm tra ERRORS trong IPv4 Header.
- IP dựa vào encapsulated protocol để phát hiện lỗi trong encapsulated data.
- Cả TCP và UDP đều có checksum fields riêng để phát hiện lỗi trong encapsulated data.

---

SOURCE and DESTINATION:

- LENGTH là 32 bits mỗi field.
- SOURCE IP = IPv4 ADDRESS của Sender (bên gửi) Packet.
- DESTINATION IP = IPv4 ADDRESS của intended Receiver (bên nhận dự kiến) Packet.

---

OPTIONS:

- LENGTH là 0-320 bits.
- Optional / Rarely Used (tùy chọn / hiếm khi dùng).
- Nếu IHL field lớn hơn 5, nghĩa là có Options.
