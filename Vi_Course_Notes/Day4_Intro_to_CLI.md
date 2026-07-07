# 4. INTRO TO THE CLI (Giới thiệu về CLI)

### CLI là gì?

- CLI là "Command-line Interface" (giao diện dòng lệnh).
- Đây là interface (giao diện) bạn dùng để cấu hình Cisco devices (thiết bị Cisco).

GUI là "Graphical User Interface" (giao diện đồ họa người dùng).

### Làm thế nào để kết nối đến Cisco Device (thiết bị Cisco)?

- Console Port (cổng console): Khi cấu hình một device (thiết bị) lần đầu, bạn phải kết nối thông qua Console Port.

Bạn có thể dùng "Rollover cable" (cáp rollover): đầu nối DB9 serial sang RJ45, hoặc DB9 Serial sang USB.

![image](https://github.com/psaumur/CCNA/assets/106411237/0527c007-d607-4bef-8ce1-7b18a177614d)

### Làm thế nào để thật sự truy cập CLI?

- Bạn cần dùng TERMINAL EMULATOR (trình giả lập terminal), ví dụ PuTTy là một lựa chọn phổ biến, và kết nối qua "Serial" với default settings (cài đặt mặc định).

### Cisco Default Settings (cài đặt mặc định của Cisco):

Speed (baud): 9600 bits/second
Data bits: 8 data bits
Stop bits: 1 stop bit (được gửi sau khi 8 data bits đã được gửi)
Parity: None
Flow Control: None

---

Khi lần đầu vào CLI, mặc định bạn sẽ ở chế độ gọi là 'User EXEC' mode.

USER EXEC MODE:

(Hostname) >        // Prompt (dấu nhắc lệnh) trông như THẾ NÀY //

- User EXEC mode rất hạn chế.
- User (người dùng) có thể xem một số thứ nhưng không thể thay đổi BẤT KỲ cấu hình nào.
- Còn được gọi là 'User Mode'.

Dùng lệnh 'enable' trong User EXEC mode sẽ chuyển bạn sang 'Privileged EXEC' mode.

---

PRIVILEGED EXEC MODE:

- Cung cấp toàn quyền để xem configuration (cấu hình) của device, restart (khởi động lại) device, v.v.
- Không thể thay đổi configuration, nhưng có thể thay đổi thời gian trên device, lưu configuration file (file cấu hình), v.v.

(Hostname)#        // Prompt (dấu nhắc lệnh) trông như THẾ NÀY //

---

DÙNG dấu hỏi (?) để xem các commands (lệnh) có sẵn trong BẤT KỲ mode (chế độ) nào. Kết hợp ? với một chữ cái hoặc một phần command sẽ liệt kê tất cả commands có các chữ đó.

![image](https://github.com/psaumur/CCNA/assets/106411237/52454e6f-d5b1-45f0-9a50-e412d356f6d2)

DÙNG phím TAB để hoàn thành command đang nhập dở, NẾU command đó tồn tại.

---

### GLOBAL CONFIGURATION MODE:

Để vào Global Configuration Mode, hãy nhập command sau trong Privileged EXEC mode:

'configure terminal' (hoặc 'conf t')

Router# configure terminal

Lưu ý prompt thay đổi:

Router(config) #

Gõ 'exit' để quay lại 'Privileged EXEC' mode.

---

### Bật password cho User EXEC mode:

Router(config)# enable password (password)

- Passwords (mật khẩu) CÓ phân biệt chữ hoa/chữ thường.

// Lệnh này mã hóa plain-text passwords (mật khẩu dạng văn bản thuần) hiển thị trong config files (file cấu hình), bằng kiểu mã hóa đơn giản.

Router(config)# service password-encryption

Nếu bạn bật 'service password-encryption':

- Current passwords (mật khẩu hiện tại) SẼ được mã hóa.
- Future passwords (mật khẩu trong tương lai) SẼ được mã hóa.
- 'enable secret' SẼ KHÔNG bị ảnh hưởng.

Nếu bạn tắt 'service password-encryption':

- Current passwords (mật khẩu hiện tại) SẼ KHÔNG được giải mã.
- Future passwords (mật khẩu trong tương lai) SẼ KHÔNG được mã hóa.
- 'enable secret' SẼ KHÔNG bị ảnh hưởng.

// Lệnh này bật password cho Privileged EXEC mode.

Router(config)# enable secret (password)

// enable secret sẽ LUÔN được mã hóa ở level 5.

---

Có HAI configuration files (file cấu hình) riêng biệt được lưu trên device cùng lúc.

Running-config:

- Configuration file (file cấu hình) hiện tại, đang ACTIVE (hoạt động) trên device. Khi bạn nhập commands trong CLI, bạn đang chỉnh sửa cấu hình đang hoạt động.

Startup-config:

- Configuration file (file cấu hình) sẽ được tải khi device RESTART (khởi động lại).

Để xem configuration files trong 'Privileged EXEC' mode:

Router# show running-config // xem running config //

HOẶC

Router# show startup-config // xem startup config //

---

Để LƯU Running configuration file, bạn có thể dùng:

Router# write
Building configuration...
[OK]

Router# write memory
Building configuration...
[OK]

Router# copy running-config startup-config

Destination filename [startup-config]?

Building configuration...
[OK]

---

Để mã hóa passwords:

Router# conf t

Router(config)# service password-encryption

Lệnh này làm cho tất cả current passwords (mật khẩu hiện tại) được *encrypted* (mã hóa).

Future passwords (mật khẩu sau này) CŨNG sẽ được *encrypted* (mã hóa).

"Enable secret" sẽ không bị ảnh hưởng, vì nó LUÔN được mã hóa.

![image](https://github.com/psaumur/CCNA/assets/106411237/09c841fe-b5c0-4683-9082-baf060e24c03)

Bây giờ bạn sẽ thấy password không còn ở dạng plaintext (văn bản thuần).

"7" chỉ type of encryption (loại mã hóa) được dùng để mã hóa password. Trong trường hợp này, "7" dùng kiểu mã hóa độc quyền của Cisco.

"7" khá dễ bị crack (bẻ khóa), vì kiểu mã hóa này yếu.

Để có mã hóa TỐT HƠN / MẠNH HƠN, hãy dùng "enable secret".

![image](https://github.com/psaumur/CCNA/assets/106411237/346f3015-9211-47a9-888f-4e02a013a728)

"5" chỉ MD5 encryption (mã hóa MD5).

Vẫn có thể bị crack, nhưng mạnh hơn rất nhiều.

Sau khi bạn dùng command "enable secret", nó sẽ override (ghi đè) "enable password".

---

Để HỦY hoặc xóa một command bạn đã nhập, hãy dùng keyword (từ khóa) "no".

![image](https://github.com/psaumur/CCNA/assets/106411237/2978d101-08d4-4ee3-8995-f36aa1c47d15)

Trong ví dụ này, khi tắt "service password-encryption":

- current passwords sẽ KHÔNG được giải mã, tức vẫn giữ nguyên.
- future passwords sẽ KHÔNG được mã hóa.
- "enable secret" sẽ không bị ảnh hưởng.

---

![image](https://github.com/psaumur/CCNA/assets/106411237/e16966a3-674a-4376-bdab-2c06e3659e5f)

![image](https://github.com/psaumur/CCNA/assets/106411237/e449e074-bf4c-40f1-a61e-0442ad83f284)

![image](https://github.com/psaumur/CCNA/assets/106411237/4c1bdf58-7de6-4074-8189-1573a174474c)

![image](https://github.com/psaumur/CCNA/assets/106411237/e7771e65-5ed5-406d-9751-76520713210c)

![image](https://github.com/psaumur/CCNA/assets/106411237/5f7357d4-f44b-4a61-a24c-86f3368f30f7)
