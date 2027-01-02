<div align="center">

<img src="logo.ico" alt="Auto Train Gold Logo" width="88" height="88" />

# Auto Train Gold — CODE BY TIGO

**Hệ thống quản lý đa tài khoản, giả lập nhẹ MicroEmulator Mod & tối ưu hóa úp vàng Ngọc Rồng Online (TeaMobi)**

![Version](https://img.shields.io/badge/Version-v0.0.1-0284C7?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11-0EA5E9?style=for-the-badge)
![.NET](https://img.shields.io/badge/.NET%20Framework-4.8.1-512BD4?style=for-the-badge)
![Java](https://img.shields.io/badge/Java-JRE%208%2B-ED8B00?style=for-the-badge)
![License](https://img.shields.io/badge/License-TIGO%20Ed25519%20%2B%20HWID-10B981?style=for-the-badge)

---

[📥 Tải Bộ Cài Đặt 1 File (`setup.exe`)](https://github.com/nhannguyen2005/ToolUpVang/raw/Tool-Ch%C3%ADnh/setup.exe) ·
[📦 Nhánh `Tool-Chính` (Installer)](https://github.com/nhannguyen2005/ToolUpVang/tree/Tool-Ch%C3%ADnh) ·
[📂 Nhánh `main` (Full Portable)](https://github.com/nhannguyen2005/ToolUpVang/tree/main)

</div>

---

## Tổng Quan

**Auto Train Gold (CODE BY TIGO)** là bộ công cụ desktop trọn gói gồm:
1. **Dashboard điều khiển WinForms (`AutoTrainGold.exe`)** — giao diện sáng hiện đại **Fresh Pastel Studio**, quản lý đồng thời nhiều tài khoản theo vai trò (**Nick Train**, **Nick Chứa**, **Nick Chứa Item**), theo dõi KPI vàng/thỏi/NRJ/năng suất theo thời gian thực.
2. **Giả lập siêu nhẹ `microemulator-mod.jar`** — cửa sổ gọn `280x300` (hỗ trợ tỷ lệ pixel `x1`/`x2`), tích hợp **chế độ ngủ tiết kiệm CPU/RAM (`F12`)** kèm màn hình thống kê trực tiếp, giới hạn FPS linh hoạt và **chạy nền ẩn cửa sổ game**.
3. **Bản game mod `DragonBoy250-mod.jar`** — đồng bộ hai chiều với Dashboard (telemetry thời gian thực, điều khiển từ xa, tối ưu đồ họa tối giản giảm CPU/RAM).
4. **Hệ thống khóa bản quyền TIGO License** — xác thực chữ ký số **Ed25519** kết hợp mã phần cứng **HWID** và lưu trữ mã hóa **Windows DPAPI**.

---

## Cấu Trúc Nhánh Repository

| Nhánh | Mục đích | Nội dung | Phù hợp cho |
| :--- | :--- | :--- | :--- |
| **[`Tool-Chính`](https://github.com/nhannguyen2005/ToolUpVang/tree/Tool-Ch%C3%ADnh)** | Bản cài đặt gọn 1 file | Duy nhất `setup.exe` (~16.9 MB, Inno Setup 6, biểu tượng `logo.ico`, tạo shortcut Desktop & Start Menu) | Người dùng cuối muốn tải nhanh và cài đặt ngay |
| **[`main`](https://github.com/nhannguyen2005/ToolUpVang/tree/main)** | Bản Portable đầy đủ (`FinalTool`) | Trọn bộ file thực thi, DLL, JAR giả lập + game mod, `ItemTemplates.json`, `Maps.json` và toàn bộ thư mục `TeaMobi/` (18 máy chủ & 17,289 icon) | Chạy trực tiếp không cần cài đặt hoặc dùng làm nguồn cập nhật |

---

## Tính Năng Chính

### 1. Quản Lý Tài Khoản & Theo Dõi Thời Gian Thực
- Hỗ trợ đầy đủ **18 máy chủ TeaMobi**: `Server1` → `Server15` và `Super1` → `Super3`.
- Phân tách rõ 3 nhóm tài khoản: **Nick Train**, **Nick Chứa** (vàng/thỏi), **Nick Chứa Item**.
- Thêm tài khoản **lẻ** hoặc **nhập hàng loạt** (hỗ trợ định dạng `tk|mk|server|proxy|ghichu` và `tk:mk:server:proxy`), tự động kiểm tra trùng lặp.
- Thẻ KPI trực quan: số acc Online/Lỗi, tổng thỏi đang chứa, tổng vàng đã úp, tốc độ vàng/giờ (`v/h`), tổng vàng tươi/thỏi/NRJ hiện có.
- Bảng giám sát chi tiết từng tài khoản: **Vàng**, **Thỏi Vàng**, **Thỏi NRJ**, **Time Online**, **Vàng Đã Up**, **Năng Suất**, **Time Vé** *(thời gian còn lại của Phiếu sao vàng may mắn)*, và **Chi Tiết** *(trạng thái hoạt động thực tế: đang chuyển map, đang train, đang giao dịch, tạm dừng...)*.
- Menu chuột phải nhanh trên từng tài khoản: **Xem thông tin nhân vật**, **Xem quái trong map**, **Ẩn/Hiện cửa sổ game**, **Đăng xuất**, **Sửa**, **Bật/Tắt**, **Xóa tiến trình**, **Sao chép tên tài khoản**, **Xóa tài khoản**.

### 2. Chế Độ Farm & Tự Động Hóa Đồng Bộ
- **Up Vàng Phiếu Sao Vàng May Mắn:** hỗ trợ cấu hình mua vé, fix lag sức đánh, đứng chờ vào map, thoát map khi đứng im, chế độ úp vàng nâng cao, cấu hình giao dịch vàng & bơm đồ.
- **Up Vàng Map Ngoài:** tự động di chuyển tới map & khu mục tiêu, chọn kiểu di chuyển đánh quái (7 chế độ từ chạy bộ, Fake TĐLT đến vượt địa hình), phạm vi & tọa độ khóa đánh quái, tự quay lại map/khu mục tiêu nếu bị lạc hoặc chết.
- **Train Giáp Luyện Tập (GLT):** hỗ trợ khung giờ đánh quái và tự tháo/mặc lại GLT theo ID giáp.
- **Quản Lý Vật Phẩm & Đồ Rác:** cấu hình danh sách vật phẩm cần mua/giữ/bơm, quy tắc bán hoặc vứt đồ rác theo điều kiện chỉ số/option, hỗ trợ chọn map nhanh từ `Maps.json`.
- **Tra Cứu Nội Bộ:** tích hợp tab **Tra Cứu Item** (kèm ảnh icon trực tiếp từ `TeaMobi/Icons`) và **Tra Cứu Option** ngoại tuyến.
- **An Toàn CAPTCHA:** khi game xuất hiện CAPTCHA, hệ thống tự động tạm dừng mọi thao tác farm và hiển thị cảnh báo nổi trên màn hình game + cột **Chi Tiết** trên Dashboard để người dùng nhập tay trực tiếp.

### 3. Xem Thông Tin Nhân Vật & Bản Đồ Quái
- **Thông Tin Nhân Vật (`FormCharacterInfo`):** hiển thị đầy đủ chỉ số HP/MP/SĐ/Chí mạng/Giáp/SM/TN/Nhiệm vụ, Vàng/Ngọc xanh/Hồng ngọc/% Vàng rơi, Buff timer đang hoạt động, túi đồ (**Đang mặc / Hành trang / Rương đồ** kèm nút **Sử dụng / Tháo ra**), và tab **Kỹ năng** cho phép gắn hoặc xóa từng ô kỹ năng trên thanh skill bar.
- **Xem Quái Trong Map (`FormMapMobs`):** theo dõi danh sách toàn bộ quái trong khu theo thời gian thực (ID, tên, tọa độ X/Y, HP hiện tại, thời gian đã chết, trạng thái mục tiêu).

### 4. Tối Ưu Hiệu Năng & Giả Lập Siêu Nhẹ
- Tùy chọn hiển thị tối giản (ẩn nền/vật thể/hiệu ứng, chế độ đồ họa **kẻ ô địa hình** giúp giảm mạnh mức chiếm CPU & RAM khi treo nhiều tài khoản).
- **Chế độ ngủ `F12`** trên `microemulator-mod.jar` giúp hạ tải đồ họa trong khi vẫn hiển thị bảng thống kê thông số acc.
- Hỗ trợ **Ẩn cửa sổ game (chạy nền)** hàng loạt hoặc riêng từng tài khoản.
- Hỗ trợ cấu hình **Proxy riêng cho từng tài khoản** hoặc **danh sách Proxy dùng chung** (`http:host:port` / `socks5:host:port:user:pass`).

### 5. Bảo Mật Bản Quyền (TIGO License)
- Xác thực bất đối xứng **Ed25519** kết hợp định danh thiết bị **HWID** đa nhân tố (CPU, Mainboard, BIOS, UUID, Disk).
- Lưu trữ cục bộ được mã hóa bằng **Windows DPAPI** (`Data\license.dat`, gắn với máy & tài khoản Windows hiện tại).
- Hiển thị trực tiếp tên khách hàng trên thanh tiêu đề chính sau khi kích hoạt:
  `Auto Train Gold - CODE BY TIGO [Client: <Tên khách> - v0.0.1]`
- Hỗ trợ **ngoại tuyến tối đa 72 giờ** kèm chống chỉnh lùi đồng hồ hệ thống; đồng bộ trạng thái online định kỳ (tự khóa ngay nếu Admin khóa/thu hồi/hết hạn).

---

## Yêu Cầu Hệ Thống

| Thành phần | Yêu cầu tối thiểu |
| :--- | :--- |
| **Hệ điều hành** | Windows 10 / Windows 11 (64-bit hoặc 32-bit) |
| **.NET Framework** | `.NET Framework 4.8.1` (đã tích hợp sẵn trên Windows 10 22H2 / Windows 11) |
| **Java Runtime** | **Java 8 trở lên** (`javaw.exe` / `java.exe` cài trong hệ thống hoặc đặt thư mục `jre/` cạnh `AutoTrainGold.exe`) |
| **RAM khuyến nghị** | 4 GB trở lên (tùy số lượng cửa sổ game mở đồng thời) |

---

## Hướng Dẫn Cài Đặt & Sử Dụng Nhanh

### Cách 1: Cài đặt nhanh bằng 1 file (Khuyên dùng)
1. Tải **`setup.exe`** từ nhánh **[`Tool-Chính`](https://github.com/nhannguyen2005/ToolUpVang/tree/Tool-Ch%C3%ADnh)** ([Tải trực tiếp tại đây](https://github.com/nhannguyen2005/ToolUpVang/raw/Tool-Ch%C3%ADnh/setup.exe)).
2. Chạy `setup.exe`, làm theo hướng dẫn cài đặt (mặc định cài vào `%LOCALAPPDATA%\AutoTrainGold` — không cần quyền Administrator).
3. Mở **Auto Train Gold** từ Desktop hoặc Start Menu.

### Cách 2: Chạy bản Portable đầy đủ (Nhánh `main`)
1. Clone hoặc tải ZIP nhánh **`main`**:
   ```bash
   git clone --depth 1 -b main https://github.com/nhannguyen2005/ToolUpVang.git
   ```
2. Đảm bảo máy đã cài Java 8+ (kiểm tra nhanh bằng `java -version`).
3. Chạy trực tiếp **`AutoTrainGold.exe`**.

---

## Kích Hoạt Bản Quyền

1. Khi mở `AutoTrainGold.exe` lần đầu, hộp thoại **Kích Hoạt Bản Quyền** sẽ xuất hiện.
2. Tại **Bước 1**, bấm **Lấy mã TGS** để tạo mã yêu cầu (`TGS-XXXXXXX`), sau đó bấm **Copy Zalo** gửi cho Admin TIGO để được cấp Key bản quyền.
3. Tại **Bước 2**, dán mã kích hoạt (`TIGO1....`) nhận từ Admin vào ô nhập và bấm **Kích Hoạt Ngay**.
4. Sau khi kích hoạt thành công, cửa sổ chính sẽ tự mở với tiêu đề hiển thị tên khách hàng và thẻ thời hạn ở góc dưới bên trái sidebar (bấm vào thẻ bất cứ lúc nào để xem thông tin, kiểm tra đồng bộ hoặc cập nhật Key mới).

### Cấu hình máy chủ bản quyền (`AutoTrainGold.exe.config`)
Khi triển khai backend `AdminKey-By Tigo` lên VPS/Hosting, mở file `AutoTrainGold.exe.config` cạnh `AutoTrainGold.exe` và cập nhật:

```xml
<appSettings>
    <add key="LicenseServerUrl" value="https://your-domain.com/tigo-license" />
    <add key="LicenseProductCode" value="AUTOTRAINGOLD" />
    <add key="LicensePublicKey" value="YOUR_ED25519_PUBLIC_KEY_BASE64" />
    <add key="AppVersion" value="v0.0.1" />
</appSettings>
```

---

## Phím Tắt Tiện Ích

| Khu vực | Phím tắt | Chức năng |
| :--- | :--- | :--- |
| **Dashboard WinForms** | `Ctrl + S` | Lưu nhanh cấu hình đang chỉnh sửa (Setting, Vật phẩm, Đồ rác, Proxy) |
| **Giả lập MicroEmulator** | `F12` | Bật / Tắt chế độ **Sleep** tiết kiệm CPU & RAM kèm bảng thống kê |
| **Trong game (`DragonBoyMod`)** | `A` | Bật / Tắt Tự đánh nhanh |
| **Trong game** | `N` | Bật / Tắt Tự nhặt nhanh |
| **Trong game** | `E` | Bật / Tắt Tự hồi sinh nhanh |
| **Trong game** | `C` / `F` | Dùng nhanh Capsule / Bông tai Porata |
| **Trong game** | `J` / `K` / `L` | Chuyển nhanh sang map Trái / Giữa / Phải |
| **Trong game** | `M` | Mở nhanh giao diện chọn khu |
| **Trong game** | `G` | Gửi giao dịch tới mục tiêu đang chọn |
| **Trong game** | `Q` + `W/A/S/D` | Bật / Tắt chế độ khinh công và dịch chuyển theo hướng |

---

## Cấu Trúc Thư Mục Bản Portable (`main`)

```text
ToolUpVang/
├── AutoTrainGold.exe          # Ứng dụng quản lý chính (WinForms .NET 4.8.1)
├── AutoTrainGold.exe.config   # Cấu hình License Server, Product Code, Public Key
├── Guna.UI2.dll               # Thư viện giao diện Guna.UI2
├── SunnyUI.dll                # Thư viện giao diện SunnyUI
├── SunnyUI.Common.dll         # Thành phần dùng chung SunnyUI
├── microemulator-mod.jar      # Giả lập J2ME tùy biến (280x300, F12 Sleep, ẩn cửa sổ)
├── DragonBoy250-mod.jar       # Bản game đã tích hợp mod & cầu nối telemetry
├── DragonBoy250.jar           # Bản game gốc dự phòng
├── ItemTemplates.json         # Dữ liệu danh mục vật phẩm
├── Maps.json                  # Dữ liệu danh mục bản đồ
├── logo.ico                   # Biểu tượng ứng dụng
├── TeaMobi/                   # Dữ liệu 18 máy chủ (Server1..15, Super1..3) & bộ icon
└── Data/                      # Thư mục lưu cấu hình & dữ liệu chạy máy cục bộ
    ├── profiles/              # Hồ sơ từng phiên giả lập (tự tạo khi chạy)
    └── runtime/               # Telemetry & IPC thời gian thực (tự tạo khi chạy)
```

---

## Xử Lý Sự Cố Thường Gặp

- **Báo "Không tìm thấy Java (`javaw.exe` / `java.exe`)":** Cài đặt Java 8+ (Adoptium Temurin / Oracle JRE) hoặc chép thư mục `jre` đặt cùng cấp với `AutoTrainGold.exe`.
- **Không kết nối được máy chủ bản quyền:** Kiểm tra kết nối mạng và giá trị `LicenseServerUrl` trong `AutoTrainGold.exe.config`. Nếu đã từng kích hoạt trước đó, tool vẫn cho phép dùng ngoại tuyến tối đa **72 giờ** kể từ lần xác thực online gần nhất.
- **Sai đồng hồ (`clock_tampered`):** Bật đồng bộ giờ tự động của Windows (*Set time automatically*) và kết nối Internet để xác thực lại.

---

## Lịch Sử Phiên Bản

### `v0.0.1`
- Hoàn thiện giao diện WinForms **Fresh Pastel Studio** đa tab, hỗ trợ 18 máy chủ TeaMobi.
- Tích hợp trọn bộ **MicroEmulator Mod (`280x300`, `F12` Sleep, chạy nền ẩn cửa sổ)** và **DragonBoy250 Mod** (Up vàng Phiếu sao vàng may mắn, Up vàng Map ngoài, Train GLT, đồ họa kẻ ô tối giản, quản lý kỹ năng, xem quái trong map).
- Tích hợp hệ thống khóa bản quyền **TIGO License (Ed25519 + HWID + DPAPI)** hiển thị tên khách hàng trực tiếp trên tiêu đề cửa sổ chính.
- Đóng gói hoàn chỉnh thành bộ cài đặt 1 file `setup.exe` (Inno Setup 6, biểu tượng `logo.ico`) trên nhánh `Tool-Chính` và bản Portable đầy đủ trên nhánh `main`.

---

<div align="center">
  <sub><strong>Auto Train Gold</strong> • Developed by <strong>TIGO</strong></sub>
</div>
