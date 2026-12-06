# IT-VDH VPN

Tiện ích gọn nhẹ hỗ trợ kết nối OpenVPN trên Windows với khả năng **tự động sinh & điền mã OTP Google Authenticator**, **nhập mã bằng QR Code offline** và **chia luồng VPN theo từng ứng dụng**.

- **Tải bản cài đặt mới nhất (Windows 64-bit)**: [Releases — IT-VDH VPN](https://github.com/drthanhsus/it-vdh-vpn/releases/latest)
- Hỗ trợ Windows 10 / Windows 11 (x64).

---

## Tính năng nổi bật

- **Kết nối 1 chạm — Tự động điền mã OTP (Google Authenticator)**:
  - Tự sinh mã TOTP 6 số chuẩn RFC 6238 (SHA-1, chu kỳ 30 giây) ngay trên máy, tự động nối/điền mã OTP khi xác thực (hỗ trợ cả Dynamic Challenge, Static Challenge và chế độ nối `Password + OTP`).
  - Có cơ chế chống trùng mã OTP (anti-replay) khi kết nối lại sát mốc đổi 30 giây.
- **2 cách nhập mã Google Authenticator linh hoạt (100% offline)**:
  - **Nhập mã Secret (Base32)** thủ công kèm xem trước mã 6 số trực tiếp.
  - **Nhập mã QR không cần trích Secret**: hỗ trợ **Quét QR trực tiếp trên màn hình (1 bấm)**, **Chọn ảnh QR từ máy** (PNG/JPG/WEBP), hoặc **Dán ảnh chụp màn hình (`Ctrl+V`)** sau khi chụp bằng `Win+Shift+S`. Hỗ trợ cả mã QR chuẩn `otpauth://totp/...` lẫn mã QR xuất nhiều tài khoản từ điện thoại Google Authenticator (`otpauth-migration://`).
- **Chọn ứng dụng chạy VPN (Per-App Split Tunneling)**:
  - Chọn linh hoạt giữa **Toàn hệ thống** hoặc **Chỉ các ứng dụng đã chọn** (hỗ trợ chọn nhiều ứng dụng cùng lúc: Microsoft Edge, Google Chrome, Cốc Cốc, Brave, Firefox hoặc thêm `.exe` bất kỳ).
  - Ở chế độ **Chỉ app đã chọn**, các ứng dụng khác trên Windows vẫn chạy mạng Wi-Fi/LAN bình thường; trình duyệt được chọn chạy trong cửa sổ tách biệt đi thẳng qua IP VPN mà không cần driver kernel bên thứ ba.
- **Quản lý nhiều hồ sơ `.ovpn` tiện lợi**:
  - Hỗ trợ import nhiều file `.ovpn`, kéo thả trực tiếp vào cửa sổ app để cập nhật khi hồ sơ hết hạn, chuyển đổi nhanh giữa các hồ sơ bằng nút **Switch Profile**.
- **Tự kết nối lại & chống vòng lặp định tuyến**:
  - Tự động chừa tuyến máy chủ VPN (`/32 net_gateway`) giúp duyệt web bằng IP VPN ổn định, tự kết nối lại khi mất mạng hoặc hết phiên, tự dọn tiến trình `openvpn.exe` khi thoát.
- **Cài đặt All-in-One & Tự cập nhật an toàn**:
  - Một file cài đặt duy nhất đã tích hợp sẵn **OpenVPN 2.7.10** (kèm driver TAP/DCO) và **WebView2 Runtime** (cài đặt tự động nếu máy chưa có).
  - Tự động thông báo khi có bản cập nhật mới (có tùy chọn nhắc lại sau 1 tuần). **Cài đè / cập nhật giữ nguyên toàn bộ hồ sơ `.ovpn`, tài khoản và Google Secret đã lưu.**
- **Giao diện gọn nhẹ & bảo mật dữ liệu cục bộ**:
  - Khởi động siêu nhẹ, giao diện Sáng / Tối / Theo hệ thống sắc nét, ẩn xuống **System Tray** chạy nền kèm hiển thị trực tiếp trạng thái kết nối (`Đã kết nối` / `Đang kết nối` / `Ngắt kết nối`).
  - Mật khẩu và Google Secret được mã hóa cục bộ bằng **Windows DPAPI** gắn riêng theo tài khoản Windows trên máy.

---

## Hướng dẫn sử dụng nhanh

1. **Cài đặt**: Tải file `IT-VDH-VPN-Setup-x.y.z.exe` mới nhất tại [Releases](https://github.com/drthanhsus/it-vdh-vpn/releases/latest) và chạy cài đặt (bộ cài tự động cài OpenVPN + Driver mạng nếu máy chưa có).
2. **Thiết lập lần đầu** (bấm biểu tượng **☰** góc trên trái):
   - **Hồ sơ `.ovpn`**: Chọn hoặc kéo thả file `.ovpn` vào cửa sổ app.
   - **Tài khoản VPN**: Nhập Username, Password và bật tùy chọn nối `Password + OTP` nếu máy chủ yêu cầu.
   - **Mã OTP Google**: Chọn **Nhập mã Secret** hoặc chuyển sang tab **Nhập mã QR** để quét/chọn ảnh QR.
   - *(Tùy chọn)* **Ứng dụng chạy VPN**: Giữ mặc định **Toàn hệ thống** hoặc chuyển sang **Chỉ app đã chọn** nếu chỉ muốn Edge/Chrome chạy VPN.
3. **Kết nối**: Bấm **Connect** trên màn hình chính. Bấm dấu **`_`** để thu gọn chạy nền dưới khay hệ thống (System Tray).

---

## Tuyên bố miễn trừ trách nhiệm (Disclaimer)

1. **Nguồn gốc phát triển cá nhân — Không phải sản phẩm của doanh nghiệp**:
   Công cụ này do **một nhân viên IT tự phát triển với tư cách cá nhân** nhằm hỗ trợ thao tác kết nối nhanh và thuận tiện hơn cho một nhóm kỹ thuật nội bộ, hoàn toàn **phi thương mại**. Đây **không phải là sản phẩm chính thức**, không đại diện, không chịu sự bảo trợ hay xác nhận của bất kỳ doanh nghiệp / tập đoàn nào.
2. **Phạm vi sử dụng & trách nhiệm người dùng**:
   Phần mềm được cung cấp theo nguyên trạng (**"AS IS"**), không kèm bất kỳ cam kết hay bảo đảm pháp lý nào. Người dùng tự chịu trách nhiệm về việc cài đặt, bảo mật thông tin đăng nhập cá nhân và tuân thủ quy định An toàn thông tin của tổ chức khi sử dụng.
3. **Quyền riêng tư & dữ liệu cục bộ**:
   Ứng dụng hoạt động hoàn toàn trên máy người dùng. Toàn bộ hồ sơ `.ovpn`, tài khoản VPN và mã Google Authenticator được lưu cục bộ trên máy (mã hóa bằng Windows DPAPI) và **không gửi ra bất kỳ máy chủ bên thứ ba nào**. Kết nối mạng duy nhất của ứng dụng (ngoài phiên VPN do người dùng tự cấu hình) là truy vấn GitHub Releases để kiểm tra bản cập nhật.

---

## Thành phần bên thứ ba & Bản quyền (Third-Party Notices)

- **OpenVPN® Community**:
  Ứng dụng này là phần mềm độc lập, **không phải** OpenVPN Connect và không có quan hệ liên kết hay đại diện cho OpenVPN Inc. ("OpenVPN" là nhãn hiệu đã đăng ký của OpenVPN Inc.).
  Bộ cài đặt chỉ tích hợp nguyên bản trình cài đặt chính thức **OpenVPN Community** (có chữ ký số của OpenVPN Inc., phát hành theo giấy phép **GNU GPLv2**) và giao tiếp với tiến trình `openvpn.exe` độc lập qua cổng quản trị cục bộ (`127.0.0.1`).
  - Mã nguồn gốc OpenVPN Community: https://github.com/OpenVPN/openvpn
  - Trang tải chính thức: https://openvpn.net/community-downloads/
- **Microsoft Edge WebView2 Runtime**:
  Được cài đặt khi cần thông qua trình cài đặt chính thức (Bootstrapper có chữ ký số) của Microsoft Corporation.

---

## Liên hệ tác giả (Contact)

Nếu tổ chức hoặc chủ sở hữu nhãn hiệu có yêu cầu điều chỉnh tên gọi, biểu tượng hoặc gỡ bỏ nội dung trên kho lưu trữ này, hoặc cần góp ý / báo lỗi, vui lòng liên hệ trực tiếp tác giả:

- **Tác giả**: Mr Thanh — Lương Quang Thanh
- **Email**: `drthanh.sus@gmail.com`
- **Báo lỗi & Phản hồi**: [GitHub Issues](https://github.com/drthanhsus/it-vdh-vpn/issues)