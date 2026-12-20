# NXT Installer

[Hướng dẫn cài qua Wi-Fi](https://nxt-retro-website.vercel.app/#app/launcher/wifi) · [NXT Retro Launcher](https://github.com/SpringThong/NXT-Retro-Launcher/releases/latest)

**Cài lần đầu** trên TrimUI Brick Pro (TG4040) và Smart Pro S (TG5050) chạy ROM stock. Giữ thẻ microSD trong máy. Chọn một trong hai bộ cài theo thiết bị bạn dùng để kết nối với TrimUI.

| Thiết bị | Tải NXT Installer 0.1.2 | Cách mở |
| --- | --- | --- |
| PC Windows x64 | [Tải ZIP · 29,1 MB](https://github.com/SpringThong/NXT-Installer/releases/download/v0.1.2/NXT-Installer-0.1.2-Windows-x64.zip) | Giải nén toàn bộ, mở **NXT Installer.exe**. Giữ thư mục `app` và `runtime` bên cạnh. |
| Điện thoại Android 8 trở lên | [Tải APK · 374 kB](https://github.com/SpringThong/NXT-Installer/releases/download/v0.1.2/NXT-Installer-0.1.2-Android-test.apk) | Mở APK trên điện thoại, cài rồi mở **NXT Installer**. |

Video hướng dẫn chi tiết cho Windows và Android được cập nhật trên [trang hướng dẫn cài qua Wi-Fi](https://nxt-retro-website.vercel.app/#app/launcher/wifi).

Đây là bản thử. Tệp EXE chưa ký số, APK dùng khóa thử nghiệm. Chỉ tải từ dự án này. Nếu đã có launcher, vào **Cài đặt → Cập nhật qua Wi-Fi** ngay trên TrimUI. Bộ cài không ghi đè bản cũ và không dành cho NX-Redux.

## Cài trong 4 bước

1. **Chuẩn bị TrimUI.** Sao lưu dữ liệu quan trọng. Kiểm tra thẻ ghi được và còn khoảng 150 MB trống. Thoát game và USB Storage. Kết nối cả hai thiết bị vào cùng mạng Wi-Fi riêng có Internet.
2. **Bật SSH trên TrimUI.** Vào **Settings → System → Developer → Enable SSH**. Mở **Settings → Wi-Fi** để xem địa chỉ IP. Vị trí công tắc có thể khác theo firmware.
3. **Chọn đúng máy.** Mở NXT Installer, bấm **Tìm máy** rồi chọn IP trùng với TrimUI. Nếu chưa thấy, nhập IP bằng tay. Bấm **Brick Pro** hoặc **Smart Pro S** để điền thông tin SSH mặc định (`root` / `tina` cho Brick Pro, `root` / để trống mật khẩu cho Smart Pro S, cổng `22`). Nếu đã đổi mật khẩu, dùng mật khẩu hiện tại. Chọn **Kiểm tra máy**, đối chiếu dấu vân tay SSH và tên máy trước khi xác nhận.
4. **Cài launcher.** Kiểm tra model và phiên bản, bấm **Tiếp tục**. Giữ màn hình sáng, ứng dụng mở và Wi-Fi kết nối đến khi xong. Vào **Ứng dụng → NXT Retro Launcher** trên TrimUI. Khởi động lại một lần nếu chưa thấy biểu tượng. Tắt SSH khi dùng xong.

## Khi không kết nối được

- Kiểm tra IP và đảm bảo hai thiết bị không ở mạng khách hoặc mạng đang cách ly thiết bị. Với Brick Pro, thử Wi-Fi 2,4 GHz rồi tắt bật lại SSH sau khi Wi-Fi đã kết nối.
- Nếu thẻ chỉ đọc hoặc chưa gắn, thoát USB Storage rồi kiểm tra thẻ trong giao diện gốc. Sao lưu trước khi sửa thẻ.
- Khi cần hỗ trợ, ghi rõ model, firmware, Windows hay Android và dòng báo lỗi. Không đăng mật khẩu hoặc thông tin cá nhân.

## Bộ cài tải gì?

NXT Installer 0.1.2 là công cụ cài đặt. Phiên bản launcher được lấy từ [bản phát hành mới nhất](https://github.com/SpringThong/NXT-Retro-Launcher/releases/latest) theo model. Bộ cài kiểm tra chữ ký và mã SHA-256, sau đó cài vào `Apps/LauncherStudio` và thêm `System/starts/92-launcher-studio.sh` trên thẻ. Firmware gốc được giữ nguyên.

## English

Use the Windows ZIP or Android APK above for a first installation on a stock Brick Pro or Smart Pro S. Keep the card in the handheld, exit USB Storage and connect both devices to the same private Wi-Fi network. Enable SSH on the handheld (`root` / `tina` on Brick Pro, `root` / blank password on Smart Pro S, port `22`). Match the IP and model in NXT Installer, verify the SSH fingerprint and confirm installation. Turn SSH off when done. For an existing installation, use the launcher's Wi-Fi update menu.

## SHA-256

```text
ceea0e18e7e9566ab78e82a0138e266f467d656193ceb955967cc9d3d58edd9f  NXT-Installer-0.1.2-Windows-x64.zip
90c20afcb0fe87fdede25bd63b6e23acbd10906222eb5d933fe04e9f8add3596  NXT-Installer-0.1.2-Android-test.apk
```
