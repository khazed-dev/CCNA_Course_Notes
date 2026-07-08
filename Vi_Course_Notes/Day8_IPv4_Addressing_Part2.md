# 8. IPv4 ADDRESSING : PART 2 (Địa chỉ IPv4: Phần 2)

MAXIMUM HOSTS PER NETWORK (số host tối đa trên mỗi network)

Hãy lấy một Class C Network:

192.168.1.0/24

(cho range từ 0 ---> 255)

Nói cách khác, HOST portion (phần host, phần .0) tương đương 8 bits, nên...

Host portion = 8 bits = 2^8 = 256

TUY NHIÊN, vì Network Address (Network ID)

192.168.1.0 được Reserved (dành riêng)

VÀ

192.168.1.255 (BROADCAST ADDRESS) CŨNG được dành riêng.

Số hosts TỐI ĐA trên mỗi Network = 2^8-2 = 254 hosts.

---

Vậy Class B Network thì sao?

172.16.0.0/16 ----> 172.16.255.255/16

Host portion = 16 bits = 2^16 = 65,536

Số hosts tối đa trên mỗi network = 2^16-2 = 65,534 hosts.

---

Vậy Class A Network thì sao?

10.0.0.0/8 -------------> 10.255.255.255/8

Host portion = 24 bits = 2^24 = 16,777,216

Số hosts tối đa trên mỗi network = 2^24-2 = 16,777,214 hosts.

---

VÌ VẬY:

Công thức tính số HOSTS trên một network là:

2 ^ N - 2 (2 lũy thừa N trừ 2)

trong đó N = số HOST bits.

---

FIRST / LAST USABLE ADDRESSES (địa chỉ dùng được đầu tiên/cuối cùng)

Class C Network

192.168.1.0/24 (NETWORK ADDRESS)

Cộng 1 để Host Portion = 00000001

192.168.1.1/24 = FIRST USABLE ADDRESS

---

192.168.1.255/24 (BROADCAST ADDRESS)

Trừ 1 từ BROADCAST ADDRESS = 11111110

192.168.1.254/24 = LAST USABLE ADDRESS

---

Class B Network

172.16.0.0/16 (NETWORK ADDRESS)

Cộng 1 vào Host portion, nên thành 0000 0000 0000 0001

172.16.0.1/16 là FIRST USABLE ADDRESS.

---

172.16.255.255/16 (BROADCAST ADDRESS)

Trừ 1 từ Broadcast Address, nên thành 1111 1111 1111 1110

172.16.255.254/16 là LAST USABLE ADDRESS.

---

Class A Network

10.0.0.0/8 (NETWORK ADDRESS)

Cộng 1 vào Host portion, nên thành 00000000 00000000 00000001

10.0.0.1/8 là FIRST USABLE ADDRESS.

---

10.255.255.255/8 (BROADCAST ADDRESS)

Trừ 1 từ Broadcast Address, nên thành 1111 1111 1111 1110

10.255.255.254/16 là LAST USABLE ADDRESS.

---

CISCO CLI DEVICE CONFIGURATION (cấu hình thiết bị bằng Cisco CLI)

R1> enable
R1# show ip interface brief

Liệt kê Interfaces, IP Addresses, Method, Status và Protocol.

Interfaces:

- Các port interfaces nào đang có/được kết nối.

IP Addresses:

- Dễ hiểu: IP Address nào đang được gán.

Method:

- IP address được gán bằng phương thức nào?

Status (Layer 1 Status):

- Trạng thái hiện tại của interface.
- 'administratively down' = Interface đã bị tắt bằng command 'shutdown'.

Administratively down là trạng thái DEFAULT của các Cisco Router interfaces.

Cisco Switch interfaces thì KHÔNG administratively down theo mặc định.

Protocol (Layer 2 Status):

- Không thể hoạt động nếu Status (Layer 1) đang down.

![image](https://github.com/psaumur/CCNA/assets/106411237/fa113ff0-a8ee-410b-ab3e-64684654cac6)

---

// configure terminal cmd

R1# conf t

// Lệnh này vào interface configuration mode

R1(config)# interface gigabitethernet 0/0

Có thể viết ngắn thành 'g0/0', giống cách được ghi trong physical network maps (sơ đồ mạng vật lý).

![image](https://github.com/psaumur/CCNA/assets/106411237/df83bf09-c391-45b7-b1b4-41db061b84f4)

// Lệnh này đặt IP ADDRESS và SUBNET MASK cho device

R1(config-if) #ip address 10.255.255.254 255.0.0.0

// Lệnh này bật device/interface

R1(config-if) #no shutdown

---

Sẽ xuất hiện hai messages cho biết state đã đổi thành 'up' (Status). Message thứ hai cho biết line protocol hiện cũng là 'up' (Protocol).

// 'do' cho phép chạy một Privileged EXEC command từ bên ngoài mode đó.

R1(config-if) #do show ip interface brief

Nên xác nhận rằng device/interface bạn vừa cấu hình đã up và đang chạy.

---

Một số 'show' CLI Commands khác

![image](https://github.com/psaumur/CCNA/assets/106411237/bdc1152e-1946-4ddb-ae72-1e23b9c9defa)

'show interfaces <interface name>'

- Hiển thị thông tin Layer 1 và Layer 2 về interface, cùng một số thông tin Layer 3.
- Hiển thị MAC Address (hoặc BIA address).
- IP Address.
- ... và nhiều thông tin khác.

'show interfaces description'

- Hiển thị description (mô tả) của interface.

Ví dụ:

// Configure mode cho interface Gigabyte Interface 0/0

R1(config) #int g0/0

R1(config) #description ## to SW1 ##

Lệnh này đặt cột 'Description' hiển thị:

Interface               Description

Gi0/0                   ## to SW1 ##
