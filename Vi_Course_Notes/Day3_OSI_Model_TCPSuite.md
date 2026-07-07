# 3. OSI MODEL & TCP/IP SUITE (Mô hình OSI và bộ giao thức TCP/IP)

## Networking model (mô hình mạng) là gì?

Networking models (mô hình mạng) phân loại và cung cấp cấu trúc cho các networking protocols (giao thức mạng) và standards (tiêu chuẩn).

(Protocols (giao thức) là một tập hợp các quy tắc logic định nghĩa cách network devices (thiết bị mạng) và software (phần mềm) nên hoạt động.)

## OSI MODEL

- Open Systems Interconnection Model (Mô hình kết nối các hệ thống mở).
- Đây là conceptual model (mô hình khái niệm), dùng để phân loại và chuẩn hóa các chức năng khác nhau trong network (mạng).
- Được tạo bởi "International Organization for Standardization" (ISO).
- Các chức năng được chia thành 7 "Layers" (lớp).
- Các layer (lớp) này phối hợp với nhau để network (mạng) hoạt động.

![image](https://github.com/psaumur/CCNA/assets/106411237/bbf46de2-e025-4ddd-b52b-614b280598da)

Khi data (dữ liệu) đi từ layer (lớp) trên xuống layer dưới, quá trình này gọi là "encapsulation" (đóng gói).

Khi data (dữ liệu) đi từ layer (lớp) dưới lên layer trên, quá trình này gọi là "de-encapsulation" (gỡ đóng gói).

Khi tương tác xảy ra ở cùng một layer (lớp), nó được gọi là "same-layer interaction" (tương tác cùng lớp).

![image](https://github.com/psaumur/CCNA/assets/106411237/b7cf4900-993c-49f0-b6ea-70f4f0719633)

Mnemonic (câu ghi nhớ) để giúp nhớ tên/thứ tự các data layers (lớp dữ liệu).

![image](https://github.com/psaumur/CCNA/assets/106411237/01f532f6-b636-4b7c-99d0-a67f7e483a99)

### Các layer (lớp) là:

### 7 - APPLICATION

- Layer (lớp) này gần end user (người dùng cuối) nhất.
- Tương tác với software applications (ứng dụng phần mềm).
- HTTP và HTTPS là các Layer 7 protocols (giao thức lớp 7).

Các chức năng của Layer 7 bao gồm:

- Xác định communication partners (các bên giao tiếp).
- Đồng bộ hóa communication (giao tiếp).

---

### 6 - PRESENTATION

- Chuyển đổi data (dữ liệu) sang format (định dạng) phù hợp để gửi qua network (mạng), giữa Application format (định dạng ứng dụng) và Network format (định dạng mạng).

---

### 5 - SESSION

- Điều khiển dialogues (sessions - phiên giao tiếp) giữa các hosts (máy chủ/thiết bị đầu cuối) đang giao tiếp.
- Thiết lập, quản lý và kết thúc connections (kết nối) giữa local application (ứng dụng cục bộ) và remote application (ứng dụng từ xa).

---

Network engineers (kỹ sư mạng) thường không làm việc nhiều với 3 layer trên cùng.
Application developers (lập trình viên ứng dụng) làm việc với các layer trên cùng của OSI model (mô hình OSI) để kết nối ứng dụng của họ qua network (mạng).

---

### 4 - TRANSPORT

- Chia nhỏ và ghép lại data (dữ liệu) để giao tiếp giữa các end hosts (thiết bị đầu cuối).
- Chia các phần data lớn thành các segments (đoạn) nhỏ hơn, giúp gửi qua network (mạng) dễ hơn và ít gây vấn đề truyền tải hơn nếu có lỗi xảy ra.
- Cung cấp giao tiếp HOST-TO-HOST (end to end - đầu cuối đến đầu cuối).

Khi Data từ Layer 7-5 đi xuống, nó nhận thêm một Layer 4 Header tại Transport layer (lớp vận chuyển).

<< DATA + L4 Header >>

Phần này được gọi là SEGMENT (đoạn).

---

### 3 - NETWORK

- Cung cấp connectivity (khả năng kết nối) giữa các end hosts trên các network (mạng) khác nhau, ví dụ bên ngoài LAN.
- Cung cấp logical addressing (địa chỉ logic), tức IP Addresses (địa chỉ IP).
- Cung cấp path selection (chọn đường đi) giữa source (nguồn) và destination (đích).
- **ROUTERS** (bộ định tuyến) hoạt động ở Layer 3.

Khi Data và Layer 4 Header đi đến Network Layer (lớp mạng), nó nhận thêm một Layer 3 Header.

<< DATA + L4 Header + L3 Header >>

Phần này được gọi là **PACKET** (gói tin).

---

### 2 - DATA LINK

- Cung cấp NODE-TO-NODE connectivity (kết nối nút đến nút) và truyền data, ví dụ PC đến Switch, Switch đến Router, Router đến Router.
- Định nghĩa cách data (dữ liệu) được định dạng để truyền qua physical medium (môi trường vật lý), ví dụ copper UTP cables (cáp đồng UTP).
- Phát hiện và có thể sửa các lỗi Physical (Layer 1) (lỗi vật lý lớp 1).
- Sử dụng Layer 2 addressing (địa chỉ lớp 2), tách biệt với Layer 3 addressing (địa chỉ lớp 3).
- **SWITCHES** (bộ chuyển mạch) hoạt động ở Layer 2.

Khi Layer 3 Packet đi xuống, Layer 2 Trailer và Header sẽ được thêm vào.

<< L2 Trailer + DATA + L4 Header + L3 Header + L2 Header >>

Phần này được gọi là FRAME (khung).

Toàn bộ các bước chuẩn bị trước khi truyền được gọi là ENCAPSULATION (đóng gói).
Khi frame (khung) được gửi đến receiver (bên nhận), nó sẽ đi qua quá trình ngược lại, DE-ENCAPSULATION (gỡ đóng gói), tức gỡ bỏ từng layer khi đi từ OSI Layer 1 lên Layer 7.

---

### 1 - PHYSICAL

- Định nghĩa các đặc điểm vật lý của medium (môi trường truyền dẫn) dùng để truyền data giữa các devices (thiết bị). Ví dụ: voltage levels (mức điện áp), maximum transmission distances (khoảng cách truyền tối đa), physical connectors (đầu nối vật lý), cable specs (thông số cáp).
- Digital bits (bit số) được chuyển thành electrical signals (tín hiệu điện) đối với kết nối có dây, hoặc radio signals (tín hiệu vô tuyến) đối với kết nối không dây.
- Tất cả thông tin trong SECTION 2 (NETWORKING DEVICES) đều liên quan đến Physical Layer (lớp vật lý).

---

### OSI MODEL - PDU's

![image](https://github.com/psaumur/CCNA/assets/106411237/9b885a51-91cd-4fe6-b1be-e7fa7aa220b5)

PDU là Protocol Data Unit (đơn vị dữ liệu giao thức). Mỗi bước trong quá trình đều là một PDU.

| OSI LAYER # | PDU NAME (tên PDU) | PROTOCOL DATA ADDED (dữ liệu giao thức được thêm) |
| --- | --- | --- |
| 7-5 | DATA | Data |
| 4 | SEGMENT | Thêm Layer 4 Header |
| 3 | PACKET | Thêm Layer 3 Header |
| 2 | FRAME | Thêm Layer 2 Trailer và Header |
| 1 | BIT | Truyền các số 0 và 1 |

<< L2 Trailer + DATA + L4 Header + L3 Header + L2 Header >>

---

### TCP/IP Suite

- Conceptual model (mô hình khái niệm) và tập hợp communications protocols (giao thức truyền thông) được dùng trong Internet và các network (mạng) khác.
- Được gọi là TCP/IP vì TCP và IP là hai foundational protocols (giao thức nền tảng) trong bộ giao thức này.
- Được phát triển bởi US Dept. of Defense (Bộ Quốc phòng Hoa Kỳ) thông qua DARPA (Defense Advanced Research Projects Agency).
- Có cấu trúc tương tự OSI Model, nhưng ít layer hơn.
- ĐÂY là mô hình thật sự được sử dụng trong các network hiện đại.
- * Lưu ý: OSI Model vẫn ảnh hưởng đến cách network engineers (kỹ sư mạng) suy nghĩ và nói về network (mạng).

![image](https://github.com/psaumur/CCNA/assets/106411237/e9593c06-46a3-4ff9-aa01-863e0aeb5df3)

---

### Layer Interactions (tương tác giữa các lớp)

![image](https://github.com/psaumur/CCNA/assets/106411237/372c45a0-bb3e-4342-af2b-79d3606384ec)

Adjacent-Layer Interactions (tương tác giữa các lớp liền kề):

- Tương tác giữa các layer khác nhau của OSI Model trên cùng một host (máy).

Ví dụ:

Layers 5-7 gửi Data xuống Layer 4, sau đó Layer 4 thêm Layer 4 header để tạo thành SEGMENT.

Same-Layer Interactions (tương tác cùng lớp):

- Tương tác giữa cùng một Layer trên các hosts khác nhau.
- Khái niệm Same-Layer interaction cho phép bạn bỏ qua các layer khác có liên quan và tập trung vào tương tác giữa một layer cụ thể trên các devices (thiết bị) khác nhau.

Ví dụ:

Application Layer của web server YouTube và browser (trình duyệt) trên PC của bạn.
