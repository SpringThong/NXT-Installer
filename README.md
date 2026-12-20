# NXT Installer

[Trang cài qua Wi-Fi & Video hướng dẫn](https://nxt-retro-website.vercel.app/#app/installer) · [NXT Retro Launcher](https://github.com/SpringThong/NXT-Retro-Launcher/releases/latest)

Công cụ cài đặt và chép dữ liệu **không cần tháo thẻ microSD** qua Wi-Fi (SSH) cho **TrimUI Brick Pro (TG4040)** và **Smart Pro S (TG5050)** chạy ROM stock:

- **Cài NXT Retro Launcher** (bản mới nhất đã ký ECDSA, hiện là `2.4.2`) cho cả hai máy.
- **Cài thẳng ứng dụng:** **NXT Retro Tube 2.8.6** (cả hai máy) và **NXT Retro Music 2.5.3** (Brick Pro Stock; Smart Pro S đang phát triển).
- **Chép nhạc (`Music/`):** chọn từng bài hát hoặc cả thư mục nhạc từ PC/điện thoại gửi thẳng lên thẻ.
- **Chép game (`Roms/` & `Ports/`):** tự đọc danh sách hệ máy trên thẻ hoặc chọn sẵn (`GBA`, `PSP`, `PS1`, `NDS`, `SNES`, `NES`, `Ports`...) để chép ROM hay giải nén Game Port ZIP.

| Thiết bị | Tải NXT Installer 0.2.0 | Video hướng dẫn | Cách mở |
| --- | --- | --- | --- |
| PC Windows x64 | [Tải ZIP · 29,2 MB](https://github.com/SpringThong/NXT-Installer/releases/download/v0.2.0/NXT-Installer-0.2.0-Windows-x64.zip) | [Xem video PC](https://www.youtube.com/watch?v=KYN7vkn5N1w) | Giải nén toàn bộ, mở **NXT Installer.exe**. Giữ thư mục `app` và `runtime` bên cạnh. |
| Điện thoại Android 8 trở lên | [Tải APK · 390 kB](https://github.com/SpringThong/NXT-Installer/releases/download/v0.2.0/NXT-Installer-0.2.0-Android-test.apk) | [Xem video Android](https://www.youtube.com/watch?v=Jh9IpBNLzTA) | Cài APK bản thử trên điện thoại rồi mở **NXT Installer**. |

Đây là bản thử. Tệp EXE chưa ký số, APK dùng khóa thử nghiệm. Chỉ tải từ dự án này. Nếu thẻ đã cài sẵn Launcher/Tube/Music, bộ cài sẽ không ghi đè để giữ dữ liệu của bạn (riêng Launcher hãy cập nhật bằng **Cài đặt → Cập nhật qua Wi-Fi** trên máy). Không dùng cho NX-Redux.

## Cách dùng trong 4 bước

1. **Chuẩn bị TrimUI.** Sao lưu dữ liệu quan trọng. Thoát game và thoát USB Storage. Chừa ít nhất 150 MB trống (hoặc đủ dung lượng cho app/nhạc/game muốn chép) và nối TrimUI cùng PC/điện thoại vào chung Wi-Fi riêng có Internet.
2. **Bật SSH trên TrimUI.** Vào **Settings → System → Developer → Enable SSH**. Mở **Settings → Wi-Fi** để xem IP của máy (vị trí công tắc có thể khác tùy firmware).
3. **Kết nối & chọn việc cần làm.** Mở NXT Installer, bấm **Tìm máy** rồi chọn IP trùng TrimUI (hoặc nhập tay IP). Bấm **Brick Pro** (`root` / `tina`, cổng `22`) hoặc **Smart Pro S** (`root` / để trống mật khẩu, cổng `22`) để điền mặc định SSH. Chọn thẻ tác vụ: **Launcher**, **Tube 2.8.6**, **Music 2.5.3**, **Chép nhạc** hoặc **Chép game**.
4. **Xác nhận & hoàn tất.** Bấm nút kiểm tra, đối chiếu dấu vân tay SSH và thông tin xác nhận rồi chọn **Tiếp tục**. Giữ màn hình sáng đến khi hoàn tất. Sau khi chép game/nhạc mới, chọn **Quét lại game và ứng dụng** (hoặc quét nhạc trong Music/Cassette). Tắt SSH sau khi dùng xong.

## Khi không kết nối được

- Kiểm tra IP và đảm bảo hai thiết bị không ở mạng khách hoặc mạng đang cách ly thiết bị. Với Brick Pro, thử Wi-Fi 2,4 GHz rồi tắt bật lại SSH sau khi Wi-Fi đã kết nối.
- Nếu thẻ chỉ đọc hoặc chưa gắn, thoát USB Storage rồi kiểm tra thẻ trong giao diện gốc. Sao lưu trước khi sửa thẻ.
- Khi cần hỗ trợ, ghi rõ model, firmware, Windows hay Android và dòng báo lỗi. Không đăng mật khẩu hoặc thông tin cá nhân.

## English

NXT Installer 0.2.0 installs **NXT Retro Launcher** (ECDSA-signed), **NXT Retro Tube 2.8.6** (Brick Pro & Smart Pro S), **NXT Retro Music 2.5.3** (Brick Pro stock only), and transfers **music** (`Music/`) or **ROMs / Game Ports** (`Roms/` & `Ports/`) over Wi-Fi (SSH) without removing the microSD card on stock Brick Pro (`TG4040`) and Smart Pro S (`TG5050`).

- Video guides: [PC Windows](https://www.youtube.com/watch?v=KYN7vkn5N1w) · [Android](https://www.youtube.com/watch?v=Jh9IpBNLzTA)
- Stock SSH defaults: Brick Pro `root` / `tina`, Smart Pro S `root` / blank password, port `22`.

## SHA-256

```text
7dc3d03d0a97605d274ca4bbaace70e90c4c881c47607de3063ffd262cf63fb0  NXT-Installer-0.2.0-Windows-x64.zip
de8a5da745368ae0fe9d596dbbc568887e74793b33c5a4080d626e4499149b2f  NXT-Installer-0.2.0-Android-test.apk
```
