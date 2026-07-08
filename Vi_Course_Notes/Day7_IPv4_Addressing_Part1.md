# 7. IPv4 ADDRESSING : PART 1 (Địa chỉ IPv4: Phần 1)

OSI MODEL - NETWORK LAYER (Layer 3)

- Cung cấp connectivity (khả năng kết nối) giữa các end hosts trên các network KHÁC NHAU, ví dụ bên ngoài LAN.
- Cung cấp logical addressing (địa chỉ logic), tức IP addresses.
- Cung cấp path selection (chọn đường đi) giữa SOURCE (nguồn) và DESTINATION (đích).
- ROUTERS (bộ định tuyến) hoạt động ở LAYER 3.

ROUTING (định tuyến)

SWITCHES (Layer 2 Devices - thiết bị lớp 2) không tách các network khác nhau. Chúng kết nối và MỞ RỘNG network trong cùng một LAN.

Tuy nhiên, khi thêm một ROUTER giữa hai SWITCHES, bạn tạo ra một điểm CHIA TÁCH trong network; mỗi phần có network IP address riêng.

Ví dụ:
192.168.1.0/24 (255.255.255.0)
192.168.2.0/24 (255.255.255.0)

![image](https://github.com/psaumur/CCNA/assets/106411237/3d414956-cb53-46f6-b386-3fc9bba11802)

ROUTERS có IP Addresses riêng cho MỖI interface connection, tùy theo vị trí của interface đó.

IP Address cho interface G0/0 của ROUTER là:
192.168.1.254/24

IP Address cho interface G0/1 của ROUTER là:
192.168.2.254/24

![image](https://github.com/psaumur/CCNA/assets/106411237/6e593774-4113-4493-89bb-4d394cb29e1d)

IP Address phụ thuộc vào network address của LAN mà nó kết nối tới.

NETWORK portion (phần mạng) của một IP Address sẽ giống nhau đối với tất cả HOSTS trong cùng một LAN.

Ví dụ:

192.168.1.100
192.168.1.105
192.168.1.205

Tất cả các address này nằm trên CÙNG một Network, vì NETWORK PORTION của IP Address giống nhau (192.168.1), còn HOST part (100,105,205) là DUY NHẤT!

Khi một BROADCAST message đến ROUTER, nó KHÔNG tiếp tục đi tiếp. Nó chỉ ở trong LOCAL LAN (Switch/Hosts).

---

IPv4 HEADER

![image](https://github.com/psaumur/CCNA/assets/106411237/4f4bd7da-1876-4000-8229-be4b8792a86d)

IP (Internet Protocol) là Layer 3 protocol chính đang được dùng hiện nay. Version 4 là phiên bản được dùng trong phần lớn network.

IPv4 Headers chứa NHIỀU fields hơn Ethernet header.

IPv4 Headers chứa field SOURCE IP Address và DESTINATION IP Address.

FIELD này dài 32 bits (4 bytes), từ bit 0 đến 31.

192.168.1.254 (mỗi số thập phân đại diện cho 8 bits)

Chuyển sang Binary:

11000000 . 10101000 . 00000001 . 11111110

MỖI nhóm 8 bit này được gọi là một OCTET.

Vì Binary khó đọc đối với con người, chúng ta dùng định dạng Dotted Decimal (thập phân có dấu chấm).

---

ÔN LẠI DECIMAL và HEXADECIMAL

![image](https://github.com/psaumur/CCNA/assets/106411237/e45f0ea9-a705-463b-bb9b-d81034cf130d)

Decimal (hệ thập phân, base 10)

Ví dụ: 3294 = (3 * 1000) + (2 * 100) + (9 * 10) + (4 * 1)

Hexadecimal (hệ thập lục phân, base 16)

Ví dụ: 3294 sẽ là CDE
```
C (C * 256 / 12 * 256 = 3072) // vị trí 256
D (D * 16 / D=13 nên 16*13 = 208) // vị trí 16
E (E * 1 / E = 14)    // vị trí 1
```
Cộng lại, ta được 3294.

---

Vậy, làm sao chuyển một BINARY NUMBER (số nhị phân) sang DECIMAL NUMBER (số thập phân)?
Cùng cách với khi chuyển sang Hexadecimal.

10001111

Ta có:
```
1 * 128 = 128
1 * 8 = 8
1 * 4 = 4
1 * 2 = 2
1 * 1 = 1
```
Cộng tất cả lại: 128 + 8 + 4 + 2 + 1 = 143

Đáp án là 143.

---

Ví dụ khác:

01110110
```
1 * 64 = 64
1 * 32 = 32
1 * 16 = 16
1 * 4 = 4
1 * 2 = 2
```
Cộng lại: 64 + 32 + 16 + 4 + 2 = 118

Đáp án là 118.

---

Ví dụ khác:

11101100
```
1 * 128 = 128
1 * 64 = 64
1 * 32 = 32
1 * 8 = 8
1 * 4 = 4
```
Cộng lại: 128 + 64 + 32 + 8 + 4 = 236

Đáp án là 236.

---

Vậy, làm sao chuyển một DECIMAL NUMBER sang BINARY NUMBER?

Lấy số 221.

Ta lấy số đó và bắt đầu trừ từ TRÁI sang PHẢI theo các vị trí Binary.

221
```
221 - 128 = 93 nên đặt 1 vào vị trí "128"
```
10000000
```
93 - 64 = 29 nên đặt thêm 1 vào vị trí "64"

29 - 32 không thể, nên đặt 0 vào vị trí "32"

29 - 16 = 13 nên đặt 1 vào vị trí "16"

13 - 8 = 5 nên đặt 1 vào vị trí "8"

5 - 4 = 1 nên đặt 1 vào vị trí "4"

1 - 2 không thể, nên đặt 0 vào vị trí "2"

1 - 1 có thể, nên đặt 1 vào vị trí "1"
```
Như vậy, ta viết được số BINARY của 221.

Đó là: 11011101

---

Ví dụ khác: 127
```
127 - 128 không thể nên đặt 0 ở "128"
127 - 64 có thể nên đặt 1 ở "64"
63 - 32 có thể nên đặt 1 ở "32"
31 - 16 có thể nên đặt 1 ở "16"
15 - 8 có thể nên đặt 1 ở "8"
7 - 4 có thể nên đặt 1 ở "4"
3 - 2 có thể nên đặt 1 ở "2"
1 có thể nên đặt 1 ở "1"
```
Vậy 127, ở dạng BINARY, là 0111 1111.

---

Ví dụ khác: 207

Một cách khác là lấy số đó trừ từ '255' (11111111).
Phần còn lại có thể dùng để "tìm" vị trí các số 0 trong binary number.

255 - 207 = 48 nên ...

1 1 0 0 1 1 1 1 (32 + 16 = 48)

11001111 là đáp án đúng.

---

IPv4 ADDRESSES

Bây giờ ta biết IP Addresses là dạng Dotted Decimal được chuyển đổi từ một chuỗi BINARY NUMBERS, chia thành 4 OCTETS, như sau:

192.168.1.254/24

Nhưng /24 nghĩa là gì?

![image](https://github.com/psaumur/CCNA/assets/106411237/808fa7fa-0239-42fa-9706-79db87ea167e)

Nó nghĩa là 24 BITS ĐẦU TIÊN của address này đại diện cho NETWORK portion (phần mạng).

192.168.1 là NETWORK PORTION (3 OCTETS đầu tiên).

.254 là HOST PORTION (OCTET cuối cùng).

![image](https://github.com/psaumur/CCNA/assets/106411237/2e7c64e1-5689-486a-bba0-9623f5e8de7d)

---

CHUYỂN binary number này thành IPv4 Address:

10011010010011100110111100100000

10011010 . 01001110 . 01101111 . 00100000

Octets:

1. 128 + 16 + 8 + 2 = 154
2. 64 + 8 + 4 + 2 = 78
3. 64 + 32 + 8 + 4 + 2 + 1 = 111
4. 32

IPv4 address là: 154.78.111.32/16

154.78 là NETWORK PORTION.
111.32 là HOST PORTION.

Ví dụ khác:

00001100100000001111101100010111

00001100 . 10000000 . 11111011 . 00010111

Octets:

1. 8 + 4 = 12
2. 128
3. 255 - 4 = 251
4. 16 + 4 + 2 + 1 = 23

IPv4 address là: 12.128.251.23/8

12 là NETWORK PORTION.
128.251.23 là HOST PORTION.

---

IPv4 ADDRESS CLASSES

IPv4 ADDRESSES được chia thành 5 'classes' (lớp) khác nhau.
Class của một IPv4 được xác định bởi FIRST OCTET (octet đầu tiên) của address.

CLASS        FIRST OCTET        FIRST OCTET NUMERIC RANGE

A            0xxxxxxx            0-126 + 127 'loopback'
B            10xxxxxx            128-191
C            110xxxxx            192-223
D            1110xxxx            224-239
E            1111xxxx            240-255

Từ bảng trên, nếu FIRST OCTET bắt đầu bằng 0, numeric RANGE của first DOTTED DECIMAL có thể nằm giữa 0-127.

Các CLASSES chúng ta sẽ tập trung là CLASS A đến CLASS C.

![image](https://github.com/psaumur/CCNA/assets/106411237/7cc286bf-ce76-4eee-af52-062a63dac2b4)

D CLASS được dành riêng cho 'MULTICAST' ADDRESSES.

E CLASS được dành riêng cho 'EXPERIMENTAL' ADDRESSES.

---

CLASS A THƯỜNG có range 1-126? TẠI SAO?

Vì 127 thường được dành riêng cho 'loopback addresses'.

127.0.0.0 đến 127.255.255.255 được dùng để kiểm tra network.

- Dùng để kiểm tra 'Network stack' (OSI & TCP/IP model) trên local device (thiết bị cục bộ).

---

![image](https://github.com/psaumur/CCNA/assets/106411237/25f7db1a-f934-4c73-9926-66bb207fd292)

PREFIX LENGTH là độ dài của NETWORK PORTION trong Address.

Từ các ví dụ trên:

12.128.251.23/8 là CLASS A Address
154.78.111.32/16 là CLASS B Address
192.168.1.254/24 là CLASS C Address

Vì NETWORK portion của CLASS A rất ngắn, nên có RẤT nhiều hosts tiềm năng hơn.

Vì NETWORK portion của CLASS C rất dài, nên có ít hosts tiềm năng hơn.

---

NETMASK

![image](https://github.com/psaumur/CCNA/assets/106411237/874c022f-9b8c-4862-a495-597682b014a4)

NETMASK được viết giống một Dotted Decimal IP Address.

CLASS A: /8 = 255.0.0.0

CLASS B: /16 = 255.255.0.0

CLASS C: /24 = 255.255.255.0

---

NETWORK ADDRESSES

![image](https://github.com/psaumur/CCNA/assets/106411237/12178b46-2604-468b-a11c-2a94087b023d)

Nếu HOST PORTION của một IP ADDRESS toàn là số 0, nghĩa là đó là NETWORK ADDRESS, tức identifier (định danh) của chính network đó.

Ví dụ: 192.168.1.0/24 = ĐÂY là NETWORK ADDRESS.

NETWORK ADDRESS không thể được gán cho HOST.
NETWORK ADDRESS là FIRST ADDRESS.

![image](https://github.com/psaumur/CCNA/assets/106411237/53eafb43-2a6f-422c-af19-866946d78efa)

Nếu HOST PORTION của một IP ADDRESS toàn là số 1, nghĩa là đó là BROADCAST ADDRESS của network.

BROADCAST ADDRESS không thể được gán cho HOST.

DESTINATION IP : 192.168.1.255 (Broadcast IP address)
DESTINATION MAC : FFFF.FFFF.FFFF (Broadcast MAC address)

Vì có hai address được 'reserved' (dành riêng), range của USABLE HOST ADDRESSES là từ 1 đến 254.
