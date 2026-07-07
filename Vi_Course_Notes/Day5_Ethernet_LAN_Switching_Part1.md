# 5. ETHERNET LAN SWITCHING : PART 1 (Chuyển mạch Ethernet LAN: Phần 1)

![image](https://github.com/psaumur/CCNA/assets/106411237/a40e81d9-c008-4fb4-8580-2eaf63003e63)

![image](https://github.com/psaumur/CCNA/assets/106411237/2db46525-98b8-4211-aeb3-efc34bd84222)

LAN's

- LAN là một network (mạng) nằm trong một khu vực tương đối nhỏ.
- Routers (bộ định tuyến) được dùng để kết nối các LAN riêng biệt.

![image](https://github.com/psaumur/CCNA/assets/106411237/2a4de9d4-3408-49b9-9492-42b7eb56fe27)

Một ETHERNET FRAME (khung Ethernet) trông như sau:

![image](https://github.com/psaumur/CCNA/assets/106411237/ad579917-f9a0-4cd8-be25-351ecbfc87af)

Ethernet Trailer --- PACKET --- Ethernet Header

Ethernet Header chứa 5 fields (trường):

Preamble -- SFD -- Destination -- Source -- Type
7 bytes -- 1 byte -- 6 bytes -- 6 bytes -- 2 bytes

---

PREAMBLE:

- Length (độ dài): 7 bytes (56 bits).
- Các số 1 và 0 xen kẽ nhau.
- 10101010 * 7 lần.
- Cho phép devices (thiết bị) đồng bộ receiver clocks (đồng hồ của bộ nhận).

SFD: 'Start Frame Delimiter' (dấu phân cách bắt đầu frame)

- Length (độ dài): 1 byte (8 bits).
- 10101011.
- Đánh dấu điểm kết thúc của PREAMBLE và điểm bắt đầu của phần còn lại trong frame.

---

DESTINATION AND SOURCE

- Layer 2 Address (địa chỉ lớp 2).
- Cho biết các devices (thiết bị) đang gửi / nhận frame (khung).
- MAC = 'Media Access Control' (điều khiển truy cập môi trường truyền).
- Là địa chỉ 6 byte (48-bit) của physical device (thiết bị vật lý).

---

TYPE / LENGTH

- Field (trường) dài 2 bytes (16-bit).
- Giá trị **1500 hoặc nhỏ hơn** trong field này cho biết LENGTH (độ dài) của encapsulated packet (gói tin được đóng gói), tính bằng bytes.
- Giá trị **1536 hoặc lớn hơn** trong field này cho biết TYPE (loại) của encapsulated packet; khi đó length (độ dài) được xác định bằng phương pháp khác.
- IPv4 = 0x0800 (hexadecimal - hệ thập lục phân) = 2048 trong decimal (hệ thập phân).
- IPv6 = 0x86DD (hexadecimal - hệ thập lục phân) = 34525 trong decimal (hệ thập phân).
- Layer 3 protocol (giao thức lớp 3) được dùng trong encapsulated Packet, gần như luôn là Internet Protocol (IP) version 4 hoặc version 6.

---

ETHERNET TRAILER chứa:

FCS

- 'FRAME CHECK SEQUENCE' (chuỗi kiểm tra frame).
- Dài 4 bytes (32 bits).
- Phát hiện corrupted data (dữ liệu bị lỗi) bằng cách chạy thuật toán 'CRC' trên data nhận được.
- CRC = "Cyclic Redundancy Check" (kiểm tra dư thừa vòng).

---

Tổng cộng ETHERNET FRAME = 26 bytes (header + trailer).

![image](https://github.com/psaumur/CCNA/assets/106411237/c8c1a143-0675-4aa4-83bc-6031d10cc0b8)

---

MAC ADDRESS (địa chỉ MAC, dài 48 bits)

- Physical address (địa chỉ vật lý) 6 bytes (48-bits), được gán cho device khi nó được sản xuất.
- Còn gọi là 'Burned-In Address' (BIA - địa chỉ được ghi sẵn).
- Là globally unique (duy nhất toàn cầu).
- 3 bytes đầu là OUI (Organizationally Unique Identifier), được gán cho công ty sản xuất device.
- 3 bytes cuối là duy nhất cho chính device đó.
- Được viết bằng 12 ký tự hexadecimal (hệ thập lục phân).

Ví dụ:

E8:BA:70 // 11:28:74
OUI    // Unique Device ID

HEXADECIMAL

![image](https://github.com/psaumur/CCNA/assets/106411237/65a5e84a-b8db-46f5-b288-518139e99453)

INTERFACE NAMES (tên interface)

F0/1, F0/2, F0/3... F là viết tắt của "Fast Ethernet", tức các interfaces tốc độ 100 Mbps.

---

MAC ADDRESS TABLE (bảng địa chỉ MAC)

Mỗi Switch (bộ chuyển mạch) lưu một DYNAMICALLY LEARNED MAC ADDRESS TABLE (bảng địa chỉ MAC học động), bằng cách dùng SOURCE MAC ADDRESS (địa chỉ MAC nguồn) của các frames (khung) mà nó nhận được.

![image](https://github.com/psaumur/CCNA/assets/106411237/582421a9-6351-48b7-bfe1-c2153520920c)

Khi một Switch không biết DESTINATION MAC ADDRESS (địa chỉ MAC đích) của một frame, tức UNKNOWN UNICAST FRAME (khung unicast chưa biết), nó buộc phải FLOOD frame đó, nghĩa là forward (chuyển tiếp) frame ra TẤT CẢ interfaces của nó, ngoại trừ interface mà nó đã nhận packet từ đó.

Khi một KNOWN Unicast Frame đã được biết, tức MAC Address được nhận diện nhờ entry (mục) trong MAC ADDRESS TABLE, frame sẽ được FORWARDED (chuyển tiếp) như bình thường.

![image](https://github.com/psaumur/CCNA/assets/106411237/ff731ab3-fad2-4e10-9fa7-ce583a6a0bb2)

- Lưu ý: Dynamic MAC Addresses (địa chỉ MAC động) sẽ bị xóa khỏi MAC ADDRESS TABLE sau mỗi 5 phút không hoạt động.
