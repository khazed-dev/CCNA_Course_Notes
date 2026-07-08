# 6. ETHERNET LAN SWITCHING : PART 2 (Chuyển mạch Ethernet LAN: Phần 2)

Một ETHERNET FRAME (khung Ethernet) trông như sau:

Ethernet Header --- DATA (Packet) --- Ethernet Trailer

![image](https://github.com/psaumur/CCNA/assets/106411237/27c1877f-57d7-44ea-8c64-b0ec2b308ad0)

Ethernet Header chứa 5 fields (trường):

Preamble -- SFD -- Destination -- Source -- Type/Length
7 bytes -- 1 byte -- 6 bytes -- 6 bytes -- 2 bytes

Ethernet Trailer chứa 1 field:

FCS (Frame Check Sequence - chuỗi kiểm tra frame) = 4 bytes

- PREAMBLE + SFD thường không được xem là một phần của ETHERNET HEADER.

VÌ VẬY kích thước của ETHERNET HEADER + TRAILER là 18 bytes.

(6 + 6 + 2 + 4 bytes cho FRAME CHECK SEQUENCE)

---

Kích thước TỐI THIỂU của một ETHERNET FRAME (Header + Payload [PACKET] + Trailer) là 64 BYTES.

64 BYTES - 18 BYTES (kích thước Header + Trailer) = 46 BYTES

VÌ VẬY kích thước MINIMUM DATA PAYLOAD (PACKET) (phần dữ liệu tối thiểu) là 46 BYTES!

NẾU PAYLOAD nhỏ hơn 46 BYTES, PADDING BYTES (byte đệm, là một chuỗi các số 0) sẽ được thêm vào cho đến khi đủ 46 BYTES.

---

Khi một PC muốn gửi packet (gói tin) đến một destination (đích), biết IP address nhưng chưa biết MAC address, trước tiên nó cần gửi ARP Request để học MAC address của destination đó.

![image](https://github.com/psaumur/CCNA/assets/106411237/e2d0e5d2-7c98-4671-b356-903132fd7525)

- ARP là viết tắt của 'Address Resolution Protocol' (giao thức phân giải địa chỉ).
- ARP được dùng để tìm Layer 2 address (địa chỉ lớp 2, MAC address) của một Layer 3 address đã biết (địa chỉ lớp 3, IP address).
- Gồm hai message (thông điệp):
    - ARP REQUEST (message từ nguồn)
    - ARP REPLY (message từ đích)
- ARP REQUEST là BROADCAST, tức được gửi đến tất cả hosts trên network, trừ host mà switch đã nhận request từ đó.

Một ARP REQUEST frame có:

- Source IP Address
- Destination IP Address
- Source MAC address
- BROADCAST MAC Address - FFFF.FFFF.FFFF

Một ARP REPLY frame có:

- Source IP Address
- Destination IP Address
- Source MAC address
- Destination MAC Address

ARP REPLY là known UNICAST frame (khung unicast đã biết), tức chỉ được gửi đến host đã gửi ARP REQUEST.

![image](https://github.com/psaumur/CCNA/assets/106411237/914cdf2a-c631-47e5-80f9-46e32ebed311)

---

PING

- Một network utility (tiện ích mạng) dùng để kiểm tra reachability (khả năng truy cập/kết nối tới đích).
- Đo round-trip time (thời gian đi và về).
- Sử dụng hai message:
    - ICMP Echo REQUEST
    - ICMP Echo REPLY
- Là UNICAST.
- Lệnh dùng ping:
    - ping <ip-address>

Theo mặc định, CISCO IOS gửi 5 ICMP requests/replies.
(Kích thước mặc định là 100 bytes)

- Dấu chấm (.) là ping thất bại.
- Dấu chấm than (!) là ping thành công.

---

USEFUL CISCO IOS COMMANDS (các lệnh Cisco IOS hữu ích, dùng từ Privileged EXEC mode)

PC1# show arp // hiển thị ARP table của host

![image](https://github.com/psaumur/CCNA/assets/106411237/da199d21-4f41-485e-8917-ca8e3d789617)

---

SW1#show mac address-table // hiển thị MAC table của switch

![image](https://github.com/psaumur/CCNA/assets/106411237/c1cd95dd-7742-4703-9487-946652c95485)

Sẽ hiển thị:

Vlan --- MAC Address --- Type --- Ports(interfaces)

(Vlan = Virtual Local Area Network - mạng LAN ảo)

---

![image](https://github.com/psaumur/CCNA/assets/106411237/657b054b-a90c-4e5f-8544-2a51082cb631)

SW1# clear mac address-table dynamic <optional MAC address>

// xóa toàn bộ MAC table động của switch.
// NẾU dùng optional MAC address, lệnh sẽ xóa MAC address CỤ THỂ đó.

SW1 #clear mac address-table dynamic interface <optional Interface>

// xóa entry trong MAC table của Switch theo **interface name**.
