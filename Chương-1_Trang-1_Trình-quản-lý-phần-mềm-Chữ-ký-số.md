# Sơ đồ tổ chức Trình quản lý YubiKey

- Trình quản lý YubiKey
  - Khả năng tương thích đa nền tảng
    - Windows
    - macOS
    - Linux
  - Cấu hình chức năng
    - FIDO2
      - Thiết lập chức năng FIDO2
      - Thay đổi hoặc đặt mã PIN FIDO2
      - Đặt lại mã PIN FIDO2
    - PIV
      - Định cấu hình chức năng PIV
      - Đặt mã PIN và mã PUK PIV
      - Đặt lại PIV về cài đặt gốc
    - YubiKey OTP
      - Định cấu hình hành vi OTP kích hoạt
  - Nhận dạng khóa đơn giản
    - Kiểu máy YubiKey
    - Phiên bản chương trình cơ sở
    - Số sê-ri
  - Bật/Tắt chức năng YubiKey
  - Cắm và chạy
- YubiKey Smart Card Minidriver
  - Đăng ký chứng chỉ Windows gốc
  - Quản lý mã PIN
  - Xác thực thẻ thông minh

**Giới thiệu đôi nét về Yubikey Manager:**

https://www.yubico.com/support/download/yubikey-manager/#h-downloads

Sử dụng Trình quản lý YubiKey để định cấu hình chức năng FIDO2, OTP và PIV trên YubiKey của bạn trên hệ điều hành Windows, macOS và Linux. 
Công cụ này hoạt động với mọi YubiKey hiện được hỗ trợ. 
Bạn cũng có thể sử dụng công cụ này để kiểm tra loại và chương trình cơ sở của YubiKey. 
Ngoài ra, bạn có thể sử dụng cài đặt mở rộng để chỉ định các tính năng khác, chẳng hạn như định cấu hình cảm ứng dài 3 giây.

[Linux – Ubuntu Download](https://support.yubico.com/hc/en-us/articles/360016649039-Enabling-the-Yubico-PPA-on-Ubuntu)
[Linux – AppImage Download](https://developers.yubico.com/yubikey-manager-qt/Releases/yubikey-manager-qt-latest-linux.AppImage) (May require installation of the pcscd package)
[Linux – Source Code Download](https://developers.yubico.com/yubikey-manager-qt/Releases/yubikey-manager-qt-latest.tar.gz)
[macOS Download](https://developers.yubico.com/yubikey-manager-qt/Releases/yubikey-manager-qt-latest-mac.pkg)
[Windows (x64) Download](https://developers.yubico.com/yubikey-manager-qt/Releases/yubikey-manager-qt-latest-win64.exe)
[Windows (x86) Download](https://developers.yubico.com/yubikey-manager-qt/Releases/yubikey-manager-qt-latest-win32.exe)

Technical documentation
[YubiKey Manager (ykman) CLI & GUI Guide](https://docs.yubico.com/ykman/)