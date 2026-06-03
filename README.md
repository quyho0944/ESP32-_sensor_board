# ESP32-C3 Smart IoT Sensor Node with Intelligent Power-Path Management

Một nền tảng phần cứng IoT thu thập dữ liệu môi trường năng lượng thấp (Low-power), hoạt động linh hoạt bằng pin LiPo và nguồn sạc USB-C thông minh. Dự án tích hợp vi điều khiển **ESP32-C3**, hệ thống quản lý nguồn **Power-Path**, và cảm biến áp suất/nhiệt độ chuẩn công nghiệp.

---

## 🚀 Tính năng nổi bật (Key Features)

### 1. Khối xử lý trung tâm (Core MCU)
* **Vi điều khiển:** Sử dụng module **ESP32-C3-WROOM-02 / 02U** (Kiến trúc RISC-V 32-bit đơn nhân).
* **Kết nối không dây:** Hỗ trợ Wi-Fi chuẩn 802.11b/g/n (băng tần 2.4 GHz) và Bluetooth LE.
* Tích hợp Ăng-ten PCB onboard (bản 02) hoặc đầu nối IPEX cho ăng-ten ngoài (bản 02U) giúp tối ưu khoảng cách truyền thông.

### 2. Quản lý nguồn thông minh (Intelligent Power Management)
* **IC Sạc & Power-Path:** **MCP73871** cho phép hệ thống vừa chạy trực tiếp từ nguồn USB-C, vừa sạc pin LiPo song song.
* **Chuyển mạch không ngắt quãng (Seamless Switchover):** Khi rút nguồn USB-C, mạch tự động chuyển sang xả pin nuôi tải mà không làm reset vi điều khiển.
* **An toàn phần cứng:** * Giới hạn dòng sạc đầu vào nghiêm ngặt ở mức tối đa 500 mA để bảo vệ cổng USB máy tính.
  * Tích hợp bộ đếm thời gian an toàn (Safety Timer Enable - TE) chống chai/cháy nổ pin.
  * Cầu chì tự phục hồi (Resettable Fuse F1) bảo vệ chống ngắn mạch từ cổng USB-C.
* **Hệ thống đèn LED báo trạng thái:** Gồm 3 LED chuyên dụng: Nguồn đầu vào tốt (Power Good), Đang sạc (Charging), và Đã sạc đầy (Charged).

### 3. Ổn áp tuyến tính hạ áp (LDO Regulator)
* Dùng IC hạ áp tuyến tính **LM1117MPX-3.3** hiệu suất cao (gói SOT-223) hạ nguồn 5V xuống 3.3V ổn định.
* Hệ thống tụ lọc nhiễu kết hợp (Tụ hóa 10uF + Tụ gốm 0.1uF) ở cả đầu vào và đầu ra giúp triệt tiêu nhiễu gợn sóng từ sóng RF phát ra khi ESP32-C3 truyền dữ liệu.

### 4. Giao tiếp ngoại vi & Cảm biến (Sensors & Interface)
* **Cổng kết nối:** USB Type-C Receptacle hiện đại, cấu hình 2 điện trở pull-down 5.1k Ohm trên chân CC1/CC2 đảm bảo tương thích hoàn toàn với các củ sạc nhanh Type-C to Type-C đời mới.
* **Đường truyền dữ liệu:** Cặp tín hiệu vi sai D+/D- hỗ trợ nạp code và giao tiếp USB-to-UART tốc độ cao.
* **Cảm biến Onboard:** Tích hợp cảm biến môi trường dạng LGA 8 chân (tương thích các dòng Bosch BMP280 / BME280) hỗ trợ cả hai chuẩn giao tiếp I2C và SPI để đo đạc chính xác nhiệt độ, áp suất khí quyển và độ ẩm.

---

## 🗺️ Sơ đồ kiến trúc phần cứng (Hardware Architecture)
