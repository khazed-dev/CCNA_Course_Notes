# 2. INTERFACES AND CABLES (Giao diện và cáp)

SWITCHES (bộ chuyển mạch) cung cấp nhiều PORTS (cổng) để kết nối, thường là 24 cổng.

Các PORTS (cổng) này thường là cổng RJ-45 (Registered Jack).

---

ETHERNET LÀ GÌ?

- Ethernet là một tập hợp các network protocols/standards (giao thức/tiêu chuẩn mạng).

Tại sao chúng ta cần network protocols (giao thức mạng) và standards (tiêu chuẩn)?

- Cung cấp các tiêu chuẩn giao tiếp chung trên network (mạng).
- Cung cấp các tiêu chuẩn hardware (phần cứng) chung để các device (thiết bị) có thể kết nối với nhau.

Kết nối giữa các device (thiết bị) hoạt động ở một tốc độ nhất định.

Những tốc độ này được đo bằng "bits per second" (bps - bit mỗi giây).

Một bit là giá trị "0" hoặc "1".
Một byte gồm 8 bits (các số 0 và 1).

| Kích thước | Số bit |
| --- | --- |
| 1 kilobit (Kb) | 1,000 |
| 1 megabit (Mb) | 1,000,000 |
| 1 gigabit (Gb) | 1,000,000,000 |
| 1 terabit (Tb) | 1,000,000,000,000 |

Ethernet standards (các tiêu chuẩn Ethernet):

- Được định nghĩa trong chuẩn IEEE 802.3 vào năm 1983.
- IEEE = Institute of Electrical and Electronics Engineers (Viện Kỹ sư Điện và Điện tử).

ETHERNET STANDARDS (COPPER) - CÁC TIÊU CHUẨN ETHERNET DÙNG CÁP ĐỒNG

| Speed (tốc độ) | Common Name (tên thông dụng) | Standard (tiêu chuẩn) | Cable Type (loại cáp) | Max Transmission Distance (khoảng cách truyền tối đa) |
| --- | --- | --- | --- | --- |
| 10 Mbps | Ethernet | 802.3i | 10BASE-T | Tối đa 100m |
| 100 Mbps | Fast Ethernet | 802.3u | 100BASE-T | Tối đa 100m |
| 1 Gbps | Gigabit Ethernet | 802.3ab | 1000BASE-T | Tối đa 100m |
| 10 Gbps | 10 Gigabit Ethernet | 802.3an | 10GBASE-T | Tối đa 100m |

BASE = chỉ Baseband Signaling (truyền tín hiệu băng cơ sở).

T = Twisted Pair (cáp xoắn đôi).

Phần lớn Ethernet sử dụng copper cables (cáp đồng).

UTP hay Unshielded Twisted Pair (cáp xoắn đôi không bọc chống nhiễu)
(không có lớp chắn kim loại).
Độ xoắn của cáp giúp bảo vệ khỏi EMI (Electromagnetic Interference - nhiễu điện từ).

Phần lớn sử dụng 8 dây (4 cặp dây), tuy nhiên ...

10/100BASE-T = 2 cặp dây (4 dây).

![image](https://github.com/psaumur/CCNA/assets/106411237/00b27997-a78a-4e81-a878-7f8ab7e3279e)

---

Devices (thiết bị) giao tiếp qua các connection (kết nối) như thế nào?

Mỗi ethernet cable (cáp Ethernet) có một RJ-45 plug (đầu cắm RJ-45) với 8 pins (chân) ở hai đầu.

![image](https://github.com/psaumur/CCNA/assets/106411237/323930c9-3387-4bf9-aae1-f61db0fd9c04)

- PCs (máy tính) Transmit (TX - truyền) dữ liệu trên pins #1-2.
- Switches (bộ chuyển mạch) Receive (RX - nhận) dữ liệu trên pins #1-2.
- PCs (máy tính) Receive (RX - nhận) dữ liệu trên pins #3,6.
- Switches (bộ chuyển mạch) Transmit (TX - truyền) dữ liệu trên pins #3,6.

Điều này cho phép truyền dữ liệu theo chế độ Full-Duplex (song công).

---

Nếu một Router / Switch kết nối với nhau thì sao?

![image](https://github.com/psaumur/CCNA/assets/106411237/907259d9-1837-4d53-8f45-a42934fb66f2)

- Routers (bộ định tuyến) Transmit (TX - truyền) dữ liệu trên pins #1-2.
- Routers (bộ định tuyến) Receive (RX - nhận) dữ liệu trên pins #3,6.
- Switches (bộ chuyển mạch) Transmit (TX - truyền) dữ liệu trên pins #3,6.
- Switches (bộ chuyển mạch) Receive (RX - nhận) dữ liệu trên pins #1-2.

Routers (bộ định tuyến) và PCs (máy tính) kết nối với Switches (bộ chuyển mạch) theo cùng một cách.

Loại cáp được dùng để kết nối gọi là "Straight-Through" cable (cáp thẳng).

---

Nếu chúng ta muốn kết nối các device (thiết bị) cùng loại với nhau thì sao?

Chúng ta KHÔNG THỂ dùng "Straight-Through" cable (cáp thẳng).
Chúng ta PHẢI dùng "Crossover" cable (cáp chéo).

Loại cáp này hoán đổi các pins (chân) ở một đầu để kết nối có thể hoạt động.

![image](https://github.com/psaumur/CCNA/assets/106411237/d98646ad-366f-4e96-8c6f-f6b5f32f9bdc)

PIN#1 -----> PIN#3
PIN#2 -----> PIN#6

PIN#3 -----> PIN#1
PIN#6 -----> PIN#2

---

| DEVICE TYPE (loại thiết bị) | TRANSMIT (TX) PINS (chân truyền) | RECEIVE (RX) PINS (chân nhận) |
| --- | --- | --- |
| ROUTER | 1 and 2 | 3 and 6 |
| FIREWALL | 1 and 2 | 3 and 6 |
| PC | 1 and 2 | 3 and 6 |
| SWITCH | 3 and 6 | 1 and 2 |

---

Phần lớn thiết bị hiện đại ngày nay có AUTO MDI-X. Tính năng này **tự động phát hiện** neighbour (thiết bị lân cận) đang truyền trên pins (chân) nào và điều chỉnh pins mà thiết bị dùng để nhận dữ liệu.

1000BASE-T/10GBASE-T = 4 cặp dây (8 dây).

Mỗi wire pair (cặp dây) là **bidirectional** (hai chiều), nên có thể transmit/receive (truyền/nhận) nhanh hơn nhiều so với 10/100BASE-T.

![image](https://github.com/psaumur/CCNA/assets/106411237/763c841a-d7b5-4e87-8500-b54d623af620)

---

Fiber-Optic Connections (kết nối cáp quang):

- Được định nghĩa trong chuẩn IEEE 802.3ae.

SFP Transceiver (Small Form-Factor Pluggable - bộ thu phát dạng cắm nhỏ gọn) cho phép fiber-optic cables (cáp quang) kết nối với switches/routers (bộ chuyển mạch/bộ định tuyến).

- Có các cable (cáp) riêng để transmit / receive (truyền / nhận).

Một fiber-optic cable (cáp quang) có 4 phần.

![image](https://github.com/psaumur/CCNA/assets/106411237/70b81cde-265f-413b-815b-3e7184ea0586)

Có HAI loại fiber-optic cable (cáp quang).

Single-Mode (cáp quang đơn mode):

![image](https://github.com/psaumur/CCNA/assets/106411237/d9a4b633-44c2-491d-92e4-329dd3b9074b)

- Hẹp hơn multimode.
- Ánh sáng đi vào theo một góc duy nhất, hay một mode (chế độ), từ transmitter (bộ phát) dùng laser.
- Cho phép chiều dài cable (cáp) lớn hơn cả UTP và multimode fiber (cáp quang đa mode).
- Đắt hơn multimode fiber (cáp quang đa mode), vì SFP transmitters (bộ phát SFP) dùng laser đắt hơn.

Multimode (cáp quang đa mode):

![image](https://github.com/psaumur/CCNA/assets/106411237/e73ec4d0-9aa1-4a75-848c-3af70e770dce)

- Core (lõi) rộng hơn Single-mode.
- Cho phép nhiều góc, hay nhiều modes (chế độ), của sóng ánh sáng đi vào core (lõi).
- Cho phép chiều dài cable (cáp) lớn hơn UTP nhưng ngắn hơn single-mode.
- Rẻ hơn single-mode fiber (cáp quang đơn mode), vì SFP transmitter (bộ phát SFP) dùng LED rẻ hơn.

---

Fiber Optic Standards (các tiêu chuẩn cáp quang):

| Speed (tốc độ) | Standard (tiêu chuẩn) | Connection Speed (tốc độ kết nối) | Mode Support (hỗ trợ mode) | Max Transmission Distance (khoảng cách truyền tối đa) |
| --- | --- | --- | --- | --- |
| 1000BASE-LX | 802.3z | 1 Gbps | Multimode / Single | 550 meters (Multi) / 5km (Single) |
| 10GBASE-SR | 802.3ae | 10 Gbps | Multimode | 400 meters |
| 10GBASE-LR | 802.3ae | 10 Gbps | Single | 10 kilometers |
| 10GBASE-ER | 802.3ae | 10 Gbps | Single | 30 kilometers |

---

UTP vs Fiber-Optic Cabling (cáp UTP so với cáp quang):

UTP:

- Có chi phí thấp hơn fiber-optic (cáp quang).
- Có khoảng cách tối đa ngắn hơn fiber-optic (cáp quang), khoảng 100m.
- Có thể bị ảnh hưởng bởi EMI (Electromagnetic Interference - nhiễu điện từ).
- RJ45 ports (cổng RJ45) dùng với UTP rẻ hơn SFP ports (cổng SFP).
- Phát ra, hay rò rỉ, một tín hiệu yếu ra bên ngoài cable (cáp). Tín hiệu này có thể bị sao chép lại, tạo thành security risk (rủi ro bảo mật).

Fiber-Optic (cáp quang):

- Có chi phí cao hơn UTP.
- Có khoảng cách tối đa dài hơn UTP.
- Không bị ảnh hưởng bởi EMI.
- SFP ports (cổng SFP) đắt hơn RJ45 ports (cổng RJ45); single-mode đắt hơn multimode.
- Không phát ra tín hiệu nào ra bên ngoài cable (cáp), nên không có security risk (rủi ro bảo mật) theo cách này.
