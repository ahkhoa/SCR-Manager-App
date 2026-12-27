# SCR01 Manager — All-in-One Launcher & Management Suite

> **🇻🇳 Ứng dụng quản trị All-in-One dành riêng cho bộ phát Samsung Galaxy 5G Mobile Wi-Fi (SCR01)**  
> **🇬🇧 All-in-One Custom Launcher & Management Suite for Samsung Galaxy 5G Mobile Wi-Fi (SCR01)**

[![Online Installer](https://img.shields.io/badge/🌐%20Web%20Installer-Cài%20qua%20cáp%20USB-38bdf8?style=for-the-badge)](https://ahkhoa.github.io/scr-manager/)
[![Latest Release](https://img.shields.io/github/v/release/ahkhoa/scr-manager?label=Release&color=22c55e&style=for-the-badge)](https://github.com/ahkhoa/scr-manager/releases/latest)
[![Device](https://img.shields.io/badge/Device-Samsung%20SCR01%20(Android%2011)-818cf8?style=for-the-badge)](#)

- **🌐 Cài đặt Online 1 chạm (khuyên dùng / recommended):** **[https://ahkhoa.github.io/scr-manager/](https://ahkhoa.github.io/scr-manager/)** *(chỉ cần bật USB Debugging, cắm cáp và bấm cài ngay trên Chrome/Edge/Brave — không cần cài ADB)*
- **📥 Tải file APK trực tiếp / Direct APK:** **[GitHub Releases](https://github.com/ahkhoa/scr-manager/releases/latest)** (`SCR01-Manager-latest.apk`)
- **⚡ All-in-One:** Đóng gói sẵn toàn bộ **6 script lõi**, cầu nối tự chạy khi khởi động, **lõi Root `SCRoot Lite`** *(© 2026 hackintoanetwork • PolyForm Noncommercial 1.0.0)*, **module nền `SCR01-SMS-Receive v0.1.2` (MIT)** và bản vá IMS cho **4 nhà mạng Việt Nam** ngay bên trong APK.
- **🌐 Song ngữ / Bilingual:** Chuyển đổi trực tiếp giữa **Tiếng Việt** và **English** trong ứng dụng và ngay trên trang cài Online.

---

## 📸 Ảnh chụp thực tế từ thiết bị SCR01 / Real Device Screenshots

| Tổng quan / Dashboard | Tweaks — Giao diện & Chặn QC | Tweaks — VPN/V2Ray & Công cụ Mạng |
| :---: | :---: | :---: |
| <img src="docs/screenshots/01_dashboard.png" alt="Dashboard" width="230" /> | <img src="docs/screenshots/02_tweaks_top.png" alt="Tweaks Theme & AdBlock" width="230" /> | <img src="docs/screenshots/03_tweaks_network.png" alt="Tweaks VPN & Network Tools" width="230" /> |

| Tweaks — TTL, Auto 5GHz & Scripts | Tin nhắn / Messages | Tiện ích / Utilities |
| :---: | :---: | :---: |
| <img src="docs/screenshots/04_tweaks_ttl_scripts.png" alt="Tweaks TTL & System" width="230" /> | <img src="docs/screenshots/05_sms.png" alt="Messages" width="230" /> | <img src="docs/screenshots/06_tools.png" alt="Tools & Utilities" width="230" /> |

---

## 🇻🇳 PHẦN 1: TIẾNG VIỆT — HƯỚNG DẪN CHI TIẾT

### 1. Tổng hợp All-in-One: Cái gì đã có sẵn & cái gì cần cài ngoài?

#### ✅ Đã tích hợp sẵn 100% bên trong `SCR01-Manager-latest.apk`
Chỉ cần cài **1 file APK duy nhất** là có đủ:
* **6 script hệ thống lõi** (tự bảo vệ chống xóa nhầm, có nút khôi phục mặc định):
  1. `scr01_system_boot.sh` — Tự sửa lỗi bắt Wi-Fi client (`wpa_supplicant`) + chờ module khởi động + daemon khóa nút Home 0% CPU.
  2. `scr01_sms_vn.sh` — Tự vá IMS SMS 4 nhà mạng VN + phát hiện lệch SIM tự rollback.
  3. `set_ttl.sh` — Đổi TTL IPv4/IPv6 (Kernel + `iptables`/`ip6tables mangle`).
  4. `auto_5ghz.sh` — Tự chuyển phát Wi-Fi 5 GHz sau khi khởi động.
  5. `adblock_hosts.sh` — Chặn quảng cáo dual-stack IPv4/IPv6.
  6. `auto_vpn.sh` — Tự khởi động lại VPN / Proxy sau reboot.
* **Cầu nối `scr01_manager_boot`** — Tự sinh khi có Root để chạy toàn bộ script trong `/data/adb/service.d/` sau mỗi lần kích hoạt Root.
* **Lõi Root `SCRoot Lite` tích hợp All-in-One** *(dựa trên [hackintoanetwork/SCRoot](https://github.com/hackintoanetwork/SCRoot), PolyForm Noncommercial 1.0.0 + KernelSU-Next GPL)* — **Miễn phí 100%, phi thương mại**. Chạy Root ngay trong `SCR01 Manager`, tự bật `Run at boot`, tự thử lại khi bị chặn preflight an toàn, tự khởi động lại nếu Root lỗi một phần, và bỏ vá UI `MHSHome`/Recents giúp boot nhanh & giữ 2 nút điều hướng căn đều gốc.
* **Module `SCR01-SMS-Receive v0.1.2`** *(MIT License © 2026 Aaron / Earrmouth)* — Đã đóng gói sẵn (~40 KB) và tự cài offline vào `/data/adb/modules/scr01_sms_receive/` ngay khi máy có Root, không cần tải rời hay flash thủ công.
* **Lớp vá IMS SMS cho cả 4 nhà mạng Việt Nam:**
  * **VinaPhone (`45202`)** — Dùng IMS gốc của máy + đảm bảo bật `volte` & `smsip`.
  * **Viettel (`45204`)** — Bind-mount `imsupdate.json` (không ghi đè `/prism`).
  * **MobiFone (`45201`)** — Bind-mount `mnomap_update` + `imsprofile_update` + `imsswitch_update`.
  * **Vietnamobile (`45205`)** — Bind-mount `imsprofile_update` + `imsswitch_update`.

#### 📦 1 ứng dụng phụ trợ tự động cài kèm qua WebUSB
| Ứng dụng | Vai trò | Link tải chính thức | Cách cài nhanh |
| --- | --- | --- | --- |
| **Fossify Messages (v1.10.3)** | **Khuyến nghị** để đọc/nhắn tin SMS giao diện đầy đủ, nhẹ và sạch quảng cáo | [FossifyOrg/Messages Releases](https://github.com/FossifyOrg/Messages/releases) | Tự động cài kèm khi bấm **`⚡ Cài App`** trên [Trang cài Online](https://ahkhoa.github.io/scr-manager/) |

*(Ghi chú: **`scr01_overview_bridge`** không cần cho SCR01 Manager. Nếu bạn muốn giữ 2 nút Home/Back căn đều y hệt zin SCR01, hãy để module này ở trạng thái tắt.)*

---

### 2. Ba cách cài đặt SCR01 Manager

#### 🌟 Cách 1 — Cài Online qua cáp USB (nhanh nhất, không cần cài ADB)
1. **Bật Gỡ lỗi USB (USB Debugging) trên SCR01:**
   * Trên màn hình `MHSHome` gốc, vào **Menu (☰) → Status**.
   * Chạm liên tiếp **10 lần vào dòng IMEI** để mở khóa **Developer Options**.
   * Vào **Developer Options** → bật **USB Debugging**.
2. Cắm cáp USB truyền dữ liệu từ SCR01 vào máy tính *(hoặc điện thoại Android qua OTG)*.
3. Mở **[https://ahkhoa.github.io/scr-manager/](https://ahkhoa.github.io/scr-manager/)** bằng **Chrome, Edge hoặc Brave**.
4. Bấm **🔌 Kết nối SCR01** → chọn thiết bị → bấm **Allow / Cho phép** trên màn hình SCR01.
5. **Chọn chế độ cài đặt** ngay trên trang Web (`🟢 Non-Root (ADB+)` an toàn hoặc `⚡ Full Root (SCRoot Lite)`), xem bảng so sánh tính năng rồi bấm **`⚡ Cài App`**. Hệ thống tự động tải và cài/cập nhật bản Release mới nhất (tự giữ nguyên config cũ nếu đã cài bản Release; tự chuyển chữ ký nếu nâng từ bản Debug), cấp đủ quyền gồm cả `WRITE_SECURE_SETTINGS` (ADB+ bền sau reboot), tự cài kèm **`Fossify Messages v1.10.3`** và tự gỡ **`SCRoot` rời cũ** (nếu chọn Full Root), chung 1 thanh tiến trình `%`.

| Nhóm tính năng | 🟢 Non-Root (ADB+) | ⚡ Full Root (`SCRoot Lite`) |
| --- | :---: | :---: |
| 6 theme, VI/EN, 14 kiểu Để bàn ngang (full-screen ẩn Status Bar) | ✅ Đầy đủ | ✅ Đầy đủ |
| 16 Tiện ích, Web Quản trị LAN, Khung ảnh, SMS & Telegram | ✅ Đầy đủ | ✅ Đầy đủ |
| Private DNS, Mẫu DNS nhanh, Ẩn thanh điều hướng, Tắt màn hình, USB Debugging | ✅ Qua ADB+ | ✅ Đầy đủ |
| Chế độ mạng ST/+A, Hiệu năng mạng, Tự tắt Wi-Fi, Khóa 4G/5G | ✅ Qua ADB+ | ✅ Đầy đủ |
| Chặn QC `/etc/hosts` V3 (650k+ domain, chống DoT/DoH/HTTP-DNS) & Tắt IPv6 | ❌ Ẩn | ✅ Đầy đủ |
| Bóp tốc độ / Chặn máy Wi-Fi, TTL, Ngắt sạc bảo vệ pin | ❌ Ẩn | ✅ Đầy đủ |
| Vá SMS 4 nhà mạng VN, V2Ray Hotspot, Script, Terminal | ❌ Ẩn | ✅ Đầy đủ |
| Nâng cấp Non-Root → Full Root ngay trong app (đếm ngược cảnh báo 5s) | ✅ Có sẵn | — |
6. Khi cần gỡ bỏ hoàn toàn về zin, chỉ cần bấm **`🗑 Gỡ cài đặt`** để khôi phục `MHSHome` gốc, dọn tweak/module và gỡ app *(có tùy chọn gỡ luôn Fossify)*.

#### 💻 Cách 2 — Cài thủ công bằng ADB
Tải **`SCR01-Manager-latest.apk`** từ **[Releases](https://github.com/ahkhoa/scr-manager/releases/latest)** rồi chạy:
```bash
adb install -r -d -g SCR01-Manager-latest.apk
adb shell pm grant com.scr01.manager android.permission.READ_PHONE_STATE
adb shell pm grant com.scr01.manager android.permission.ACCESS_FINE_LOCATION
adb shell pm grant com.scr01.manager android.permission.ACCESS_COARSE_LOCATION
adb shell pm grant com.scr01.manager android.permission.READ_SMS
adb shell pm grant com.scr01.manager android.permission.RECEIVE_SMS
adb shell pm grant com.scr01.manager android.permission.SEND_SMS
adb shell appops set com.scr01.manager GET_USAGE_STATS allow
adb shell appops set com.scr01.manager WRITE_SETTINGS allow
adb shell appops set com.scr01.manager SYSTEM_ALERT_WINDOW allow
adb shell am start -n com.scr01.manager/.MainActivity
```

#### 📶 Cách 3 — Cập nhật / Cài app phụ trợ không dây qua Web Quản trị
1. Trên SCR01 Manager, vào **Tab Tiện ích → `🌐 Web Quản trị`** và bật công tắc.
2. Quét mã QR trên SCR01 bằng điện thoại để vào thẳng không cần mật khẩu, hoặc mở **`http://192.168.1.2`** *(tài khoản mặc định: `admin` / `scr01@2026`, nên đổi mật khẩu sau khi đăng nhập)*.
3. Vào mục **Cài đặt ứng dụng (`.APK / .XAPK`)** để cài hoặc cập nhật ứng dụng không cần cáp USB.

---

### 3. Thiết lập lần đầu sau khi cài
1. Mở **SCR01 Manager**, xác nhận tuyên bố miễn trừ trách nhiệm (chỉ hiện 1 lần).
2. Chạm huy hiệu **Root** ở góc trên màn hình chính → bấm **⚡ Kích hoạt / Tự sửa Root ngay** *(lõi `SCRoot Lite` tích hợp sẵn All-in-One trong APK, có thanh tiến trình trực tiếp, tự bật `Run at boot` và bỏ vá UI `MHSHome` để boot nhanh)*. Sau đó mở **KernelSU Next → Siêu người dùng (Superuser) → bật công tắc cho `SCR01 Manager`** đúng 1 lần duy nhất.
3. Tại **Tab Tổng quan → Launcher mặc định**, bấm **`SCR01`** để đặt làm màn hình chính *(giữ nút Home tròn luôn quay về SCR01 Manager; vẫn có thể bấm **`MHSHome`** khi cần về giao diện gốc)*.
4. **CẢNH BÁO:** **KHÔNG** tắt hoặc gỡ `MHSHome`, vì ứng dụng gốc điều khiển dịch vụ nền modem 5G của SCR01.

---

### 4. Tính năng chi tiết trên 4 Tab

* **🏠 Tab 1 — Tổng quan (Dashboard & Launcher):**
  * Biểu đồ tốc độ mạng realtime 60 giây (`↓ / ↑`), 2 vòng Data (tự chống cộng dồn khi đổi SIM; chạm vòng để chỉnh hạn mức `GB / Unlimited` & chu kỳ Tháng / Tuần / 3 ngày / Ngày).
  * Thông tin sóng 5G/4G & nhà mạng, Pin / Nhiệt độ / Điện áp, **Ngắt sạc bảo vệ pin**, Âm lịch & Uptime.
  * Wi-Fi Hotspot (`2.4 GHz ⇄ 5 GHz`), **mã QR Wi-Fi tự cập nhật**, khóa máy lạ.
  * **Kiểm soát thiết bị Wi-Fi** *(ngay dưới thanh Độ sáng)*: giới hạn tốc độ `1 / 3 / 5 / 10 / 20 Mbps`, hẹn giờ ngắt tự động có đếm ngược, Whitelist và báo máy lạ qua Telegram.
  * 5 phím tắt nhanh tùy chỉnh, nút **`Gửi Báo Cáo`** & chế độ **Để bàn ngang (14 kiểu)**: `Flip Clock`, `Digital`, `Analog`, `Tech HUD`, `Khung ảnh`, `Bảng LED Neon`, `Quầy QR`, `Bể cá Cyber`, `Router Live Monitor`, `Focus Desk Pomodoro`, `Thời tiết & Lịch Âm`, `Lịch & Đếm ngược sự kiện`, `Bảng Vàng/Tỉ giá`, `Mưa đêm / Ma trận Neon`.
* **🔧 Tab 2 — Tweaks & Mạng:**
  * Nút **`📖 HDSD`** ngay trên thanh tiêu đề (kèm popup gợi ý đọc lần đầu), chuyển đổi 2 chiều **`Non-Root ↔ Full Root`** (có đếm ngược xác nhận 5s & tự khởi động lại khi chuyển ngược về Non-Root), nút làm mới gọn `↻`, và thẻ **`🗑 Gỡ cài đặt SCR01 Manager`** ở cuối tab (có thanh tiến trình `%`, khôi phục tweak/script và `MHSHome` gốc trước khi gỡ).
  * 6 giao diện phẳng (`Tối`, `Sáng`, `❄️ Băng`, `🏮 Đỏ Tết`, `🌿 Lục Bảo`, `Custom`), 7 màu nhấn, đổi nhanh VI/EN.
  * **Chặn quảng cáo tích hợp (AdBlock V3):** **650.000+ tên miền** dual-stack (`0.0.0.0` + `::`) từ 4 nguồn cập nhật 2026 (`hostsVN + ABPVN`, `HaGeZi Multi Pro`, `AdGuard DNS`, `StevenBlack` + danh sách lõi chống HTTP-DNS của TikTok/Facebook/YouTube/VN), tự động nâng cấp bộ lọc cũ, ép lọc DNS mọi máy Wi-Fi, chặn lách DNS-over-TLS (`853`) / Google DoH (`8.8.8.8:443`) / rò rỉ bản ghi `HTTPS` Type 65 trên cả IPv4 lẫn SIM 5G IPv6, Blacklist/Whitelist, Private DNS, công tắc **`Tắt IPv6`**.
  * **Khóa Band & Chế độ mạng (CA / 5G EN-DC):** Hiển thị trực tiếp gộp băng tần & tổng MHz (`B3 + 5G n78 • 120 MHz`), nút **`⚡ Test CA (3s)`** & **`📖 Giải thích CA`**, **5 chip gộp nhanh band VN** (`VN 5G Tối ưu`, `5G Full VN`, `4G+ 2CA`, `5G Neo B3`, `Mặc định Auto`), **popup `🎛 Gộp Custom`** khóa tổ hợp 4G/5G trực tiếp qua Samsung OEM RIL, Samsung Band Selection, `*#2263#`, `Auto / 5G+4G / Chỉ 4G / Chỉ 5G`, `ST / +A`.
  * **VPN, V2Ray / Shadowrocket & Tailscale:** Mẫu nhanh 1 chạm (`1.1.1.1`, `Google`, `AdGuard`, `Quad9`, `Mullvad`, `ControlD`) + nhập node `vless://`, `vmess://`, `trojan://`, `ss://`, `hy2://`, Subscription URL, đo Ping và chia sẻ VPN cho Wi-Fi Hotspot.
  * **7 công cụ mạng:** Proxy & Đổi IP 5G, Radar dò sóng, Tự cứu mạng & Chống nóng, Đo tốc độ, Ping Game VN, Tính thời gian tải file, Truyền File LAN (Mini AirDrop 5 GHz).
  * **Hệ thống:** Set TTL (`64 / 65 / 128` hoặc tự nhập), Auto 5 GHz, cài nhanh APN 6 nhà mạng VN, USB Tethering/Debugging, ServiceMode, Terminal, tự sửa Wi-Fi sau Root và Quản lý Script.
* **💬 Tab 3 — Tin nhắn & SMS Việt Nam:**
  * **Tự sửa lỗi SMS 4 nhà mạng VN** (VinaPhone, Viettel, MobiFone, Vietnamobile) với màn hình `%` tiến trình riêng trên tab Tin nhắn khi đổi SIM (các tab khác vẫn dùng bình thường).
  * Nút mở nhanh **Fossify Messages** *(nếu chưa cài sẽ hiện hướng dẫn & link tải GitHub)*.
  * Nút **`Lịch sử gửi`** & nút **`📖 Hướng dẫn`** mở popup tức thì (không chặn giao diện chờ Root).
  * Tự động chuyển tiếp SMS/OTP và cảnh báo Pin yếu / Quá nhiệt về **Telegram Bot**.
* **🧰 Tab 4 — Tiện ích & Quản trị:**
  * Nút **`Góp Ý`** ngay trên header (góp ý 2 chiều & tự hiện chấm đỏ khi Admin trả lời).
  * **`⬇ Cập nhật`** trong app, **`⇄ Chia sẻ Config`** (mã 7 ngày kèm script), **`🌐 Web Quản trị`** (`http://192.168.1.2`), **`🖼 Khung ảnh`**, **`☕ Cafe`**, **`⚠ Pháp lý`**.
  * **16 tiện ích đời sống:** Giá vàng, Giá xăng, **Kết quả & Dò vé số 3 miền (1 tuần / 7 ngày liên tục + chọn lịch `🗓️ Lịch`)**, Tỷ giá ngoại tệ, Lịch Âm – Dương, Thời tiết theo vị trí, Pomodoro nổi (tự sáng màn hình khi hết giờ), Tạo QR, Ghi chú & Mật khẩu, LED chạy chữ / Quầy QR, Tiền điện EVN, Biển số & Đầu số VN, Quay số may mắn, Lãi suất & Chia bill, BMI & Nước uống, Giờ thế giới.

---

### 5. Quy ước màu mức độ an toàn
| Nhãn màu | Ý nghĩa |
| :---: | --- |
| 🟢 **`• An toàn`** | Giao diện, pin, Wi-Fi, Chặn QC, VPN mẫu nhanh, Công cụ mạng, Khung ảnh — bật/tắt thoải mái. |
| 🟡 **`• Cẩn thận`** | Khóa Band 4G/5G, TTL, APN, SIM Rollback, cài gói APK/XAPK — kiểm tra kỹ trước khi áp dụng. |
| 🔴 **`• Nâng cao`** | ServiceMode, Terminal, Script khởi động — chỉ dùng khi nắm rõ thao tác. |

---

### 6. Giải đáp lỗi thường gặp (FAQ / Troubleshooting)
* **WebUSB báo `Unable to claim interface` trên Windows:** Tiến trình `adb.exe` hoặc Android Studio / scrcpy đang giữ cổng USB. Chạy `adb kill-server` trong Command Prompt / PowerShell rồi bấm **Kết nối SCR01** lại.
* **Trang cài Online không hiện thiết bị:** Kiểm tra đã bật **USB Debugging** chưa, thử **cáp USB khác** (có dây truyền dữ liệu, không phải cáp chỉ sạc), và mở bằng **Chrome / Edge / Brave**. Nếu driver Samsung cũ vẫn chặn, hãy dùng **Cách 2 (cài thủ công bằng `.bat` / ADB)**.
* **Mới khởi động lại máy chưa thấy Root OK:** Lõi `SCRoot Lite` tích hợp sẵn cần ~15–25 giây sau khi boot để kích hoạt Root. Chờ một chút hoặc chạm huy hiệu **Root** ngay trong `SCR01 Manager` để xem tiến trình / bấm **⚡ Kích hoạt / Tự sửa Root ngay**.
* **Đổi SIM khác nhà mạng bị lỗi gửi/nhận SMS:** Vào **Tab Tin nhắn**, app tự phát hiện lệch SIM và chạy cập nhật cấu hình SMS kèm thanh `%` tiến trình. Nếu máy yêu cầu khởi động lại 1 lần để làm mới bộ đệm IMS, hãy khởi động lại rồi chờ 1–2 phút.
* **iPhone chặn quảng cáo kém hơn Android:** Bật công tắc **`Tắt IPv6`** trong mục Chặn quảng cáo (Tab Tweaks) để chỉ cấp IPv4 qua bộ phát.
* **2 nút điều hướng dưới đáy bị lệch sang phải:** Do module `scr01_overview_bridge` của SCRoot đổi layout thành 3 nút rồi ẩn nút đa nhiệm. Để về **2 nút Home/Back căn đều y như zin SCR01**, tạo file `/data/adb/modules/scr01_overview_bridge/disable` và chạy `/data/adb/modules/scr01_overview_bridge/uninstall.sh` (hoặc tắt module đó trong KernelSU-Next rồi reboot).
* **Không được tắt/gỡ `MHSHome`:** `MHSHome` quản lý dịch vụ nền 5G/Hotspot của SCR01; gỡ nhầm có thể mất Wi-Fi/sóng.

---

### 7. Bảng quyền ứng dụng cần thiết
| Quyền | Mục đích |
| --- | --- |
| `READ_PHONE_STATE` | Đọc trạng thái SIM, nhà mạng, sóng 4G/5G |
| `ACCESS_FINE_LOCATION` / `COARSE_LOCATION` | Thời tiết theo vị trí, thông tin trạm sóng / Wi-Fi |
| `READ_SMS` / `RECEIVE_SMS` / `SEND_SMS` | Chuyển tiếp SMS/OTP sang Telegram và chẩn đoán SMS |
| `GET_USAGE_STATS` | Thống kê dung lượng Data chính xác theo chu kỳ |
| `WRITE_SETTINGS` | Điều chỉnh độ sáng màn hình & chế độ hệ thống |
| `SYSTEM_ALERT_WINDOW` | Hiện đồng hồ đếm ngược Pomodoro nổi |

---

## 🇬🇧 PART 2: ENGLISH — DETAILED GUIDE

### 1. All-in-One Checklist: Bundled vs External Companion Apps

#### ✅ Bundled Inside `SCR01-Manager-latest.apk`
* **6 protected core scripts** (`scr01_system_boot.sh`, `scr01_sms_vn.sh`, `set_ttl.sh`, `auto_5ghz.sh`, `adblock_hosts.sh`, `auto_vpn.sh`).
* **Integrated `SCRoot Lite`** *(based on [hackintoanetwork/SCRoot](https://github.com/hackintoanetwork/SCRoot), PolyForm Noncommercial 1.0.0 + KernelSU-Next GPL — 100% free & noncommercial)* with auto-retry on safe preflight blocks, auto-reboot recovery on partial root, auto-enabled `Run at boot`, and stock 2-button nav kept intact.
* **`scr01_manager_boot` runner** — auto-created when Root is available so `/data/adb/service.d/*.sh` runs after every boot.
* **`SCR01-SMS-Receive v0.1.2`** *(MIT License © 2026 Aaron / Earrmouth)* — bundled inside APK assets (~40 KB) and auto-extracted to `/data/adb/modules/scr01_sms_receive/` offline when Root is active.
* **4-carrier Vietnam IMS Auto-Fix** (VinaPhone `45202`, Viettel `45204`, MobiFone `45201`, Vietnamobile `45205`) using systemless bind-mounts (zero `/prism` or `/system` permanent edits).

#### 📦 Auto-Installed Companion App
| App | Role | Official Download |
| --- | --- | --- |
| **Fossify Messages (v1.10.3)** | Recommended clean SMS client for SCR01 | [FossifyOrg/Messages Releases](https://github.com/FossifyOrg/Messages/releases) |

---

### 2. Three Ways to Install

1. **🌐 Online USB Installer (Recommended — Zero ADB setup):**
   * Enable **USB Debugging** on SCR01: `MHSHome → Menu (☰) → Status → tap IMEI 10 times → Developer Options → USB Debugging`.
   * Connect SCR01 with a data USB cable to your PC *(or Android phone via OTG)*.
   * Open **[https://ahkhoa.github.io/scr-manager/](https://ahkhoa.github.io/scr-manager/)** in **Chrome, Edge, or Brave**.
   * Click **Connect SCR01** → tap **Allow** on SCR01 → choose **`🟢 Non-Root (ADB+)`** or **`⚡ Full Root (SCRoot Lite)`** → click **`⚡ Install App`**. The installer grants `WRITE_SECURE_SETTINGS` (persistent ADB+ tweaks without Root), saves `scr01_app_mode`, auto-removes legacy standalone `SCRoot` (in Full Root mode), and auto-installs `Fossify Messages v1.10.3` with one unified `%` progress bar (preserving old config).
   * In **Non-Root (ADB+)** mode, Root-only cards are hidden cleanly while themes, 14 fullscreen landscape desk modes, 16 utilities, Private DNS, DNS presets, nav bar toggle, network perf, auto Wi-Fi off, and Web Admin stay active. You can still upgrade to Full Root anytime inside the app (5-second red warning countdown).
   * Click **`🗑 Uninstall`** anytime to cleanly restore stock `MHSHome`, remove tweaks/modules, and uninstall the suite (optional checkbox for Fossify).
2. **💻 Manual ADB:** Download `SCR01-Manager-latest.apk` from **[Releases](https://github.com/ahkhoa/scr-manager/releases/latest)** and run the commands shown in Section 2 of the Vietnamese guide (or download `install_scr_manager.bat` from the Online Installer — it auto-downloads both APKs: All-in-One `SCR01 Manager` + `Fossify Messages`, and auto-removes legacy standalone `SCRoot`).
3. **📶 Wireless Web Admin (`http://192.168.1.2`):** Open **Tools → Web Admin**, turn it ON, scan the QR code for instant access (or sign in with `admin` / `scr01@2026`), and upload `.APK / .XAPK` packages wirelessly.

### 3. Highlights (Release v1.0.0)
* **14 Landscape Desk Modes:** `Flip Clock`, `Digital`, `Analog`, `Tech HUD`, `Photo Frame`, `LED Neon`, `QR Counter`, `Cyber Aquarium`, `Router Live Monitor`, `Focus Desk Pomodoro`, `Weather & Lunar`, `Calendar & Event Countdown`, `Gold/FX Ticker`, and `Ambient Rain / Matrix Neon`.
* **In-App Self-Uninstall (`Tweaks` bottom card):** Double confirmation + live `%` progress bar restoring tweaks, scripts, SMS carrier mounts, and stock `MHSHome` before uninstalling.
* **Header Polish & Fast Popups:** `Send Report` (Dashboard), `Send History` + instant `Guide` popup (SMS), `Guide` button + compact `↻` refresh (Tweaks), `Feedback` button with reply dot (Tools), and **7-day (1 week) lottery history + calendar picker**.
* **Live CA / 5G EN-DC & Hardware Band Lock:** Real-time LTE EARFCN + bandwidth aggregation display (e.g. `B3 + 5G n78 • 120 MHz`) on Dashboard/Radar, 1-tap **CA Trigger Probe (3s)**, built-in **Band Aggregation Guide**, **Vietnam Band-Combo quick chips** (`VN 5G Optimal`, `5G Full VN`, `4G+ 2CA`, `5G Anchor B3`, `Auto`), and **Custom Multi-Band Lock** dialog via Samsung OEM RIL (with pinned action footer).
* **AdBlock V3 (650,000+ Dual-Stack Domains):** Auto-migrates dead filter mirrors to verified 2026 expanded subdomain lists (`HaGeZi Multi Pro`, `hostsVN + ABPVN`, `AdGuard DNS`, `StevenBlack` + built-in HTTP-DNS/DoH canary blocklist), enforces LAN DNS redirect on `swlan0`, blocks unfiltered DoT (`853`) & Google IP-literal DoH (`8.8.8.8:443`) bypasses, and blocks `HTTPS/SVCB` Type 65/64 upstream leaks across both IPv4 and 5G IPv6 while keeping Apple iOS, Cloudflare `1.1.1.1` app, and AdGuard Private DNS intact.
* **Bidirectional Mode Switch (`Non-Root ↔ Full Root`):** Upgrade to Full Root with 5s red warning countdown, or switch back to safe Non-Root (ADB+) with 5s confirmation countdown, automatic permission preservation, `SCRoot Lite` Run-at-Boot disable, and device reboot to unload temp-root.

---

### 4. Quick FAQ
* **Windows `Unable to claim interface`:** Run `adb kill-server` and close Android Studio / scrcpy, then reconnect.
* **Never uninstall/disable `MHSHome`:** It powers SCR01's stock 5G modem background services.
* **Waiting for Root after reboot:** Integrated `SCRoot Lite` takes ~15–25 seconds after boot to activate Root. Tap the **Root** badge inside `SCR01 Manager` to check live progress or trigger **Activate / Repair Root**.
* **Restoring symmetrical stock 2-button nav bar:** Disable `scr01_overview_bridge` (`/data/adb/modules/scr01_overview_bridge/disable` + run its `uninstall.sh`).

---

## 🙏 Credits & Licenses
* **SCR01-SMS-Receive v0.1.2** — MIT License © 2026 Aaron / Earrmouth.
* **SCR01-SMS-Vietnam (Nguồn module Fix SMS VN / Vietnam SMS Fix module source)** — [DUY NGUYỄN](https://www.facebook.com/share/1ACSpCZwwE/).
* **Integrated SCRoot Lite (All-in-One)** — Noncommercial Lite build derived from [hackintoanetwork/SCRoot](https://github.com/hackintoanetwork/SCRoot) (`Copyright 2026 hackintoanetwork`, PolyForm Noncommercial License 1.0.0).
* **Fossify Messages** — [FossifyOrg/Messages](https://github.com/FossifyOrg/Messages).
* **Tango ADB (WebUSB)** — [yume-chan/ya-webadb](https://github.com/yume-chan/ya-webadb).

## ⚠ Disclaimer / Miễn trừ trách nhiệm
SCR01 Manager is developed and shared **100% free and AS-IS**. The author has **no obligation to provide technical support** and assumes **zero liability** for any hardware, software, data loss, or device bricking caused by using Root or system modification features.
