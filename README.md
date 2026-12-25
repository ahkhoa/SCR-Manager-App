# SCR01 Manager — All-in-One Launcher & Management Suite

> **🇻🇳 Ứng dụng quản trị All-in-One dành riêng cho bộ phát Samsung Galaxy 5G Mobile Wi-Fi (SCR01)**  
> **🇬🇧 All-in-One Custom Launcher & Management Suite for Samsung Galaxy 5G Mobile Wi-Fi (SCR01)**

[![Latest Release](https://img.shields.io/github/v/release/ahkhoa/SCR-Manager-App?label=Release&color=0ea5e9)](https://github.com/ahkhoa/SCR-Manager-App/releases/latest)
[![Platform](https://img.shields.io/badge/Device-Samsung%20SCR01%20(Android%2011)-22c55e)](#)
[![Mode](https://img.shields.io/badge/Mode-Root%20%26%20Non--Root-a855f7)](#)

- **📥 Tải file APK mới nhất / Download Latest APK:** **[GitHub Releases](https://github.com/ahkhoa/SCR-Manager-App/releases/latest)** (`SCR01-Manager-latest.apk`)
- **⚡ All-in-One:** Đóng gói sẵn toàn bộ script tự động ngay bên trong APK — chỉ cần cài đặt và sử dụng, không cần chép file thủ công từ máy tính.
- **🌐 Song ngữ / Bilingual:** Chuyển đổi trực tiếp giữa **Tiếng Việt** và **English** trong ứng dụng.

---

## 📸 Ảnh chụp thực tế từ thiết bị SCR01 / Real Device Screenshots

| Tổng quan / Dashboard | Tweaks — Giao diện & Chặn QC | Tweaks — VPN/V2Ray & Công cụ Mạng |
| :---: | :---: | :---: |
| <img src="docs/screenshots/01_dashboard.png" alt="Dashboard" width="230" /> | <img src="docs/screenshots/02_tweaks_top.png" alt="Tweaks Theme & AdBlock" width="230" /> | <img src="docs/screenshots/03_tweaks_network.png" alt="Tweaks VPN & Network Tools" width="230" /> |

| Tweaks — Auto 5GHz, APN & USB | Tin nhắn / Messages | Tiện ích / Utilities |
| :---: | :---: | :---: |
| <img src="docs/screenshots/04_tweaks_ttl_scripts.png" alt="Tweaks APN & System" width="230" /> | <img src="docs/screenshots/05_sms.png" alt="Messages" width="230" /> | <img src="docs/screenshots/06_tools.png" alt="Tools & Utilities" width="230" /> |

---

## 🇻🇳 PHẦN 1: TIẾNG VIỆT — HƯỚNG DẪN CÀI ĐẶT & SỬ DỤNG

### 1. Tính năng nổi bật trên 4 Tab

#### 🏠 Tab 1 — Tổng quan (Dashboard & Launcher)
* **Biểu đồ tốc độ 60 giây & 2 Vòng Data:** Theo dõi trực tiếp tốc độ Tải xuống / Tải lên theo thời gian thực và dung lượng Data (khớp 100% với giao diện gốc, tự lưu bền vững qua các lần khởi động lại; chạm vào vòng Data để chỉnh hạn mức `GB / Unlimited` và chu kỳ **Tháng / Tuần / 3 ngày / Ngày**).
* **Thông tin Sóng 5G/4G & Pin:** Hiển thị nhà mạng, sóng thực tế (`5G SA / 5G NSA / 4G+ / 4G LTE`), % pin, nhiệt độ (`°C`), điện áp (`mV`), ngày **Âm lịch + Uptime**, và bật/tắt nhanh **Ngắt sạc bảo vệ pin** khi cắm nguồn 24/7.
* **Wi-Fi Hotspot & Mã QR trực tiếp:** Bật/tắt phát Wi-Fi, đổi nhanh `2.4 GHz ⇄ 5 GHz`, mã **QR Wi-Fi tự động cập nhật** khi đổi tên/mật khẩu (chạm để phóng to), xem thiết bị đang kết nối & khóa máy lạ.
* **Kiểm soát thiết bị Wi-Fi *(ngay dưới thanh Độ sáng)*:** Giới hạn tốc độ Download/Upload từng thiết bị (`1 / 3 / 5 / 10 / 20 Mbps`), hẹn giờ tự ngắt Wi-Fi (`30p / 1h / 2h` có đếm ngược trực tiếp), chế độ **Chỉ cho máy quen (Whitelist)** và cảnh báo máy lạ qua Telegram.
* **Khóa nút Home về SCR01 Manager & Phím tắt tùy chỉnh:** Chuyển đổi Launcher mặc định (`SCR01` ⇄ `MHSHome`), 5 phím tắt ứng dụng tự chọn và giữ nút Home tròn ở giữa luôn quay về thẳng SCR01 Manager an toàn.

#### 🔧 Tab 2 — Tweaks & Mạng
* **6 Giao diện phẳng hiện đại:** Đổi 1 chạm giữa `Tối`, `Sáng`, `❄️ Băng`, `🏮 Đỏ Tết`, `🌿 Lục Bảo`, `Custom`, chọn 7 màu nhấn và chuyển đổi ngôn ngữ **Tiếng Việt ⇄ English**.
* **Chặn quảng cáo tích hợp:** Không cần cài ứng dụng ngoài, hỗ trợ ép lọc quảng cáo cho toàn bộ thiết bị kết nối Wi-Fi, tùy chỉnh bộ lọc, Blacklist / Whitelist, Private DNS và công tắc **`Tắt IPv6`** (chỉ cấp IPv4 giúp chặn quảng cáo đồng đều trên iPhone/Android & bóp tốc độ chính xác).
* **Khóa Band & Chế độ mạng:** Mở nhanh Samsung Band Selection, `*#2263#` và chuyển nhanh `Auto / 5G+4G / Chỉ 4G / Chỉ 5G`, `Standard (ST) / Plus Area (+A)`.
* **VPN, V2Ray / Shadowrocket & Mẫu nhanh:**
  * **Mẫu nhanh 1 chạm:** Cloudflare `1.1.1.1`, Google DNS, AdGuard DNS, Quad9, Mullvad, ControlD, Mặc định nhà mạng.
  * **VPN tùy chỉnh:** Nhập link `vless://`, `vmess://`, `trojan://`, `ss://`, `hy2://` hoặc **URL Subscription**, đo Ping (ms), chia sẻ VPN cho toàn bộ máy bắt Wi-Fi, tự kết nối khi khởi động và hỗ trợ **Tailscale** truy cập quản trị từ xa.
* **7 Công cụ Mạng & Chẩn đoán:** `Proxy & Đổi IP`, `Radar dò sóng 5G/4G`, `Tự cứu mạng & Chống nóng`, `Đo tốc độ mạng`, `Ping Game VN`, `Tính tốc độ tải`, và `Truyền File LAN (AirDrop 5 GHz)`.
* **Cấu hình hệ thống chuyên sâu:** TTL Changer (`64 / 65 / 128` hoặc tự nhập), Auto 5 GHz, Auto SIM Rollback, Bảo vệ Pin, cài nhanh **APN 6 nhà mạng VN**, USB Tethering & Debugging, ServiceMode, Terminal gõ lệnh, tự động sửa lỗi bắt Wi-Fi sau Root và Quản lý Script khởi động *(7 script lõi đóng gói sẵn, bảo vệ không thể xóa nhầm)*.

#### 💬 Tab 3 — Tin nhắn & Telegram
* Mở nhanh **Fossify Messages** 1 chạm, cấu hình tự động chuyển tiếp SMS / mã OTP và cảnh báo **Pin yếu / Quá nhiệt** về **Telegram Bot**, kèm nhật ký 30 tin gần nhất.
* **🇻🇳 Tự sửa lỗi SMS Việt Nam (4 nhà mạng):** Hỗ trợ đầy đủ **VinaPhone (`45202`)**, **Viettel (`45204`)**, **MobiFone (`45201`)** và **Vietnamobile (`45205`)** — tích hợp sẵn bản vá **IMS SMS (`smsip`)** hoàn toàn không ghi đè `/prism` (tự động kích hoạt theo đúng SIM đang gắn, giữ nguyên bản gốc cho VinaPhone), tự động phát hiện đổi SIM cần Rollback, cài nhanh module nền `SCR01-SMS-Receive` 1 chạm và kiểm tra trạng thái đăng ký IMS trực tiếp *(Ghi nhận đóng góp cộng đồng: DUY NGUYỄN — SCR01-SMS-Vietnam & 27Aaron/SCR01-SMS-Receive)*.

#### 🧰 Tab 4 — Tiện ích & Cập nhật
* **Hệ thống:** **`⬇ Cập nhật`** trực tiếp trong ứng dụng, **`⇄ Chia sẻ Config`** (mã ngắn hiệu lực 7 ngày, đóng gói kèm script), **`🌐 Web Quản trị`** (`http://192.168.1.2` đồng bộ 2 chiều, quét QR vào thẳng không cần mật khẩu, hỗ trợ cài `.APK / .XAPK` không dây), **`🖼 Khung ảnh`** để bàn, **`📖 HDSD`**, **`☕ Cafe`** và **`⚠ Pháp lý`**.
* **16 Tiện ích đời sống & Để bàn:** Tra giá vàng, Giá xăng dầu, Kết quả & Dò vé số 3 miền, Tỷ giá ngoại tệ, Lịch Âm – Dương, Thời tiết theo tỉnh/thành, Pomodoro & Bấm giờ, Tạo mã QR nhanh, Ghi chú & Tạo mật khẩu, LED chạy chữ & Quầy QR, Tính tiền điện EVN, Biển số & Đầu số VN, Quay số may mắn, Tính Lãi suất & Chia bill, Tính BMI & Nước uống, Giờ Thế giới.
* **Chế độ để bàn (xoay ngang):** 8 giao diện toàn màn hình (`Flip Clock`, `Digital`, `Analog`, `Tech HUD`, `Khung ảnh`, `Bảng LED Neon`, `Quầy QR`, `Bể cá Cyber tương tác`).

---

### 2. Hướng dẫn cài đặt từng bước

#### Bước 1: Tải file APK
Tải file **`SCR01-Manager-latest.apk`** tại mục **[Releases](https://github.com/ahkhoa/SCR-Manager-App/releases/latest)**.

#### Bước 2: Bật USB Debugging trên SCR01
1. Trên màn hình `MHSHome` gốc, vào **Menu (☰) → Status**.
2. Chạm liên tiếp **10 lần vào dòng IMEI** để mở **Developer Options**.
3. Vào **Developer Options** → bật **USB Debugging**, cắm cáp vào máy tính và bấm **Allow**.

#### Bước 3: Cài đặt & cấp đủ quyền bằng ADB
```bash
adb install -r SCR01-Manager-latest.apk
adb shell pm grant com.scr01.manager android.permission.READ_PHONE_STATE
adb shell pm grant com.scr01.manager android.permission.ACCESS_FINE_LOCATION
adb shell pm grant com.scr01.manager android.permission.ACCESS_COARSE_LOCATION
adb shell pm grant com.scr01.manager android.permission.READ_SMS
adb shell pm grant com.scr01.manager android.permission.RECEIVE_SMS
adb shell pm grant com.scr01.manager android.permission.SEND_SMS
adb shell appops set com.scr01.manager GET_USAGE_STATS allow
adb shell appops set com.scr01.manager WRITE_SETTINGS allow
```

#### Bước 4: Kích hoạt & sử dụng
1. Mở **SCR01 Manager**, xác nhận miễn trừ trách nhiệm (chỉ hiện lần đầu) và cấp quyền Root nếu máy đã Root.
2. Tại **Tab Tổng quan → Launcher mặc định**, bấm **`SCR01`** để đặt làm màn hình chính *(có thể bấm **`MHSHome`** bất cứ lúc nào để quay lại giao diện gốc)*.
3. **Lưu ý quan trọng:** **KHÔNG** tắt hay gỡ `MHSHome`, vì ứng dụng gốc quản lý dịch vụ nền modem 5G của SCR01.

#### Bước 5: Dùng Web Quản trị trên điện thoại / máy tính
1. Vào **Tab Tiện ích → `🌐 Web Quản trị`** và bật công tắc.
2. Quét mã QR trên SCR01 để vào thẳng không cần mật khẩu, hoặc mở trình duyệt gõ **`http://192.168.1.2`** (tài khoản mặc định `admin` / `scr01@2026`, nên đổi mật khẩu sau khi đăng nhập).

### 3. Quy ước màu sắc mức độ an toàn
| Nhãn màu | Ý nghĩa |
| :---: | --- |
| 🟢 **`• An toàn`** | Giao diện, hiển thị, pin, Wi-Fi, Chặn QC, VPN mẫu nhanh, Công cụ mạng, Khung ảnh — chỉnh thoải mái. |
| 🟡 **`• Cẩn thận`** | Khóa Band 4G/5G, TTL, APN nhà mạng, SIM Rollback, cài gói APK/XAPK — kiểm tra kỹ trước khi áp dụng. |
| 🔴 **`• Nâng cao`** | ServiceMode, Terminal gõ lệnh, Script khởi động — chỉ dùng khi nắm rõ thao tác. |

### 4. Tuyên bố miễn trừ trách nhiệm
Ứng dụng được phát triển và chia sẻ **miễn phí theo nguyên trạng (AS-IS)**. Tác giả **không có nghĩa vụ hỗ trợ kỹ thuật** và **không chịu trách nhiệm** đối với bất kỳ rủi ro phần cứng, phần mềm, mất dữ liệu hay treo/brick thiết bị nào trong quá trình sử dụng.

---

## 🇬🇧 PART 2: ENGLISH — INSTALLATION & USER GUIDE

### 1. Key Highlights Across 4 Tabs

* **🏠 Dashboard & Custom Launcher:**
  * Live **60-second dual-wave speed chart** (Download/Upload) + accurate dual Data Usage rings (custom `GB / Unlimited` caps and Month / Week / 3-Day / Day cycles).
  * Real-time 5G/4G signal info, battery level/temperature/voltage, 1-tap **Battery Charge Bypass** for 24/7 plug-in use, and Lunar Date + Uptime header.
  * Hotspot switch (`2.4 GHz ⇄ 5 GHz`), live auto-updating **Wi-Fi QR code**, device lock, and a dedicated **Wi-Fi Client Control** section (per-device bandwidth caps `1–20 Mbps`, auto-disconnect countdown timers, Whitelist mode, Telegram intruder alerts).
  * Safe default launcher switcher (`SCR01` ⇄ `MHSHome`), Home button redirect back to SCR01 Manager (zero `/system` modifications), and 5 customizable quick app shortcuts.
* **🔧 Tweaks & Network:**
  * **6 Modern Flat Themes** (`Dark`, `Light`, `Frost`, `Crimson`, `Emerald`, `Custom`), 7 accent colors, and instant **Vietnamese ⇄ English** switching.
  * **Built-in AdBlocker:** Systemless ad filtering with Wi-Fi client DNS enforcement, custom filters, Blacklist/Whitelist, Private DNS, and an **IPv4-Only (`Disable IPv6`)** toggle for uniform iPhone/Android filtering.
  * **VPN, V2Ray / Shadowrocket & Quick Templates:** 1-tap encrypted DNS templates (`1.1.1.1`, `Google`, `AdGuard`, `Quad9`, `Mullvad`, `ControlD`) plus full custom node support (`vless://`, `vmess://`, `trojan://`, `ss://`, `hy2://` & Subscription URLs), live TCP Ping, VPN Hotspot Sharing, Auto-Start on boot, and **Tailscale** remote access.
  * **7 Built-in Network Tools:** LAN Proxy & 1-Tap 5G IP Rotate, Live Signal Radar, Auto Network Watchdog & Thermal Guard, Speedtest, Ping Monitor, Download Time Calculator, and 5 GHz LAN File Transfer (Mini AirDrop).
  * **System Tweaks:** Band Lock (`5G / 4G / Auto`), Communication Mode (`ST / +A`), TTL Changer, Auto 5 GHz, Carrier APN presets, USB Tethering/ADB, Shell Terminal, automatic post-root Wi-Fi Client repair, and **6 consolidated All-in-One boot scripts** (protected against accidental deletion).
* **💬 Messages & Telegram:** Quick **Fossify Messages** launcher, automated SMS/OTP forwarding, Low Battery / Overheat Telegram alerts, plus built-in **Vietnam SMS Auto-Fix (4 carriers)** — native IMS for **VinaPhone (`45202`)**, systemless `smsip` bind-mount patches for **Viettel (`45204`)**, **MobiFone (`45201`)**, and **Vietnamobile (`45205`)**, automatic SIM-swap rollback detection & 1-tap `SCR01-SMS-Receive` module installer (credit: DUY NGUYEN & 27Aaron).
* **🧰 Utilities & Web Admin:**
  * Direct in-app **Update**, 7-day **Config & Script Sharing**, independent **Web Dashboard (`http://192.168.1.2`)** with QR auto-login & wireless `.APK / .XAPK` installer, **8 Landscape Desk Modes** (Flip/Digital/Analog/HUD clocks, Photo Frame, Neon LED Marquee, QR Counter, Interactive Cyber Aquarium), plus **16 daily utilities**.

### 2. Quick Installation (ADB)

1. Download **`SCR01-Manager-latest.apk`** from **[GitHub Releases](https://github.com/ahkhoa/SCR-Manager-App/releases/latest)**.
2. Enable **USB Debugging** on SCR01 (`MHSHome → Menu → Status → tap IMEI 10 times → Developer Options → USB Debugging`).
3. Install and grant permissions:
```bash
adb install -r SCR01-Manager-latest.apk
adb shell pm grant com.scr01.manager android.permission.READ_PHONE_STATE
adb shell pm grant com.scr01.manager android.permission.ACCESS_FINE_LOCATION
adb shell pm grant com.scr01.manager android.permission.ACCESS_COARSE_LOCATION
adb shell pm grant com.scr01.manager android.permission.READ_SMS
adb shell pm grant com.scr01.manager android.permission.RECEIVE_SMS
adb shell pm grant com.scr01.manager android.permission.SEND_SMS
adb shell appops set com.scr01.manager GET_USAGE_STATS allow
adb shell appops set com.scr01.manager WRITE_SETTINGS allow
```
4. Launch **SCR01 Manager**, accept the one-time disclaimer, grant Root access if rooted, and tap **`SCR01`** under *Default Launcher* on the Dashboard.
   * **Important:** Never disable or uninstall the stock `MHSHome` app, as it manages SCR01's 5G modem background services.
5. **Web Dashboard:** Go to **Tools → Web Admin**, switch it ON, and either scan the QR code for instant login or visit `http://192.168.1.2` (`admin` / `scr01@2026`).

### 3. Disclaimer
SCR01 Manager is shared **100% free and AS-IS** with no warranty or support obligation. The author assumes **zero liability** for any hardware/software issues, data loss, or device bricking resulting from using Root or system modification features.
