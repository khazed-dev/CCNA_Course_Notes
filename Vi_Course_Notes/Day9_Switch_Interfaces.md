# 9. SWITCH INTERFACES (Interface của switch)

![image](https://github.com/psaumur/CCNA/assets/106411237/5d0d80dc-74d1-4656-841c-fcaa2b89c760)

CISCO CLI for SWITCHES (Cisco CLI cho switch)

![image](https://github.com/psaumur/CCNA/assets/106411237/e3947ef5-9100-426f-8d62-fd4ce5224351)

// vào Privileged EXEC mode

SW1>enable

// Hiển thị tất cả interfaces của Switch 1.

SW# show ip interface brief

Lệnh này sẽ hiển thị các interfaces hiện có trên Switch 1. Nó có cùng cấu trúc thông tin như Cisco Routers.

Chú ý các cột Status (Layer 2) và Protocol (Layer 1) đang hiển thị "up/up".

Khác với ROUTERS, SWITCHES không mặc định ở trạng thái 'administrative down/down' (shutdown).

Các devices chưa kết nối sẽ hiển thị là "down" và "down" (không kết nối với device khác).

![image](https://github.com/psaumur/CCNA/assets/106411237/e0fdc339-21d9-4313-b7d8-78303a7ba1ea)

// Hiển thị trạng thái của tất cả interfaces trên SW1

SW1#show interfaces status

Lệnh này sẽ liệt kê:

- Ports (cổng)
- Name (tên, chính là description)
- Status (trạng thái kết nối)
- Vlan (có thể dùng để chia LAN) - Vlan 1 là mặc định.
- Duplex (kết nối có thể gửi/nhận cùng lúc không?) - Auto là mặc định.
- Speed (tốc độ, tính bằng bps) - Auto là mặc định.
- Type (loại medium đang dùng, tốc độ của interface)

---

![image](https://github.com/psaumur/CCNA/assets/106411237/12a33be7-795f-467a-87a4-42c5b218960b)

![image](https://github.com/psaumur/CCNA/assets/106411237/7b5953f7-77d3-4826-8efc-072498a7f9c0)

---

INTERFACE RANGE

Unused Interfaces (interface không dùng) có thể tạo security risk (rủi ro bảo mật), nên tắt chúng là một việc nên làm.

Tuy nhiên, nếu bạn có hơn 28 interfaces không sử dụng, có cần cấu hình từng cái một không?

Trả lời: Không! Có một command để áp dụng cấu hình cho một range of interfaces (dải interface).

Trong Global Config Mode (config t):

![image](https://github.com/psaumur/CCNA/assets/106411237/06e2e267-1e07-48a1-8c8c-8edbd5bd48ae)

SW1(config)#interface range f0/5 - 12   // Chọn tất cả interfaces từ 0/5 đến 0/12

SW1(config-if-range)#description ## not in use ##

SW1(config-if-range)#shutdown

<< lệnh này sẽ liệt kê tất cả interfaces đang được đặt thành administratively down >>

Xác nhận bằng 'show interface status' trong Privileged EXEC mode, hoặc nếu đang ở CONFIG mode thì dùng 'do show interface status'.

![image](https://github.com/psaumur/CCNA/assets/106411237/8d1d49d3-e000-4570-ab7e-b994b959ebd5)

---

FULL / HALF DUPLEX

HALF DUPLEX:

- Device không thể gửi / nhận data cùng lúc. Nếu đang nhận một frame, nó phải chờ trước khi gửi frame.

FULL DUPLEX:

- Device CÓ THỂ gửi / nhận data cùng lúc. Nó KHÔNG cần chờ.

PHẦN LỚN SWITCHES hiện đại hỗ trợ FULL DUPLEX.

---

HALF DUPLEX được dùng ở ĐÂU? Gần như không còn dùng.

Trước đây, LAN HUBS dùng HALF DUPLEX.

Khi HUB nhận nhiều packets, HUB chỉ đơn giản FLOOD các connections bằng frame data, gây ra COLLISION (va chạm) trên interface, và hosts sẽ không nhận được frame nguyên vẹn.

Tất cả devices kết nối vào một HUB được gọi là một COLLISION DOMAIN (miền va chạm).

Để XỬ LÝ COLLISIONS, Ethernet devices dùng một cơ chế gọi là CSMA/CD.

CSMA/CD = CARRIER SENSE MULTIPLE ACCESS with COLLISION DETECTION.

- Trước khi gửi frames, devices 'listen' (lắng nghe) collision domain cho đến khi phát hiện rằng các devices khác không gửi.
- NẾU collision xảy ra, device gửi jamming signal (tín hiệu gây nhiễu/báo va chạm) để thông báo cho các devices khác rằng đã có collision.
- Mỗi device sẽ chờ một khoảng thời gian ngẫu nhiên trước khi gửi frames lại.
- Quá trình này lặp lại.

---

SWITCHES phức tạp hơn HUBS.

HUBS là Layer 1 Devices - Collisions thường xảy ra và dùng CSMA/CD.
SWITCHES là Layer 2 Devices - Collisions HIẾM khi xảy ra.

---

![image](https://github.com/psaumur/CCNA/assets/106411237/feff3816-1449-4282-bc44-71575333a1e0)

SPEED / DUPLEX AUTONEGOTIATION (tự thương lượng tốc độ/duplex)

- Interfaces có thể chạy ở nhiều tốc độ khác nhau (10/100 hoặc 10/100/1000) có default setting là SPEED AUTO và DUPLEX AUTO.
- Interfaces 'advertise' (quảng bá) khả năng của mình cho neighbouring device (thiết bị lân cận), rồi hai bên negotiate (thương lượng) SPEED và DUPLEX tốt nhất mà cả hai cùng hỗ trợ.

Nếu AUTONEGOTIATION bị DISABLED trên device kết nối với SWITCH thì sao?

![image](https://github.com/psaumur/CCNA/assets/106411237/30519cf7-0a79-4996-a8d8-dfac689f4005)

- SPEED: SWITCH sẽ cố gửi ở tốc độ mà device bên kia đang hoạt động.
Nếu không xác định được tốc độ, nó sẽ dùng tốc độ thấp nhất được hỗ trợ, ví dụ 10 Mbps trên interface 10/100/1000.
- DUPLEX: Nếu speed là 10 hoặc 100 Mbps, SWITCH sẽ dùng HALF DUPLEX.
Nếu speed là 1000 Mbps hoặc lớn hơn, nó sẽ dùng FULL DUPLEX.

---

INTERFACE COUNTERS AND ERRORS (bộ đếm và lỗi interface)

Hiển thị bằng lệnh:

// Privileged EXEC mode

SW1#show interfaces <interface name>

Error stats (thống kê lỗi) sẽ nằm ở cuối.

![image](https://github.com/psaumur/CCNA/assets/106411237/20d6affd-6014-427d-9ad9-c638ace358f8)

**Packets Received / Total bytes received**: packets nhận được / tổng số bytes nhận được.

**Runts**: Frames nhỏ hơn minimum frame size (64 bytes).

**Giants**: Frames lớn hơn maximum frame size (1518 bytes).

**CRC**: Frames không vượt qua CRC check trong Ethernet FCS trailer.

**Frame**: Frames có format không đúng do lỗi.

**Input errors**: Tổng của nhiều counters khác nhau, ví dụ bốn loại ở trên.

**Output errors**: Frames mà SWITCH đã cố gửi nhưng thất bại do lỗi.
