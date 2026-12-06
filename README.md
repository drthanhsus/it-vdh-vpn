# IT-VDH VPN

Tiện ích cá nhân hỗ trợ kết nối VPN (tự động điền mã OTP Google Authenticator, hỗ trợ nhập mã QR và chia luồng theo ứng dụng) dành cho nhu cầu sử dụng nội bộ.

- Tải bản cài đặt mới nhất tại mục [Releases](https://github.com/drthanhsus/it-vdh-vpn/releases/latest).
- Ứng dụng tự động kiểm tra phiên bản mới từ kênh phát hành này.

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