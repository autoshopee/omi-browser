<div align="center">

<img src="https://omibrowser.com/assets/logo.svg" alt="OmiBrowser" width="96" height="96" />

# OmiBrowser

**Một trình duyệt. Hàng nghìn danh tính riêng biệt.**

Trình duyệt anti-detect cho Windows & macOS — mỗi profile một vân tay, một proxy, một kho dữ liệu Chromium độc lập. Không Docker. Không cấu hình phức tạp. Mở là chạy.

[![Tải về](https://img.shields.io/badge/T%E1%BA%A3i%20mi%E1%BB%85n%20ph%C3%AD-omibrowser.com-1ed760?style=for-the-badge)](https://omibrowser.com)
![Nền tảng](https://img.shields.io/badge/Windows%2010%2F11%20%C2%B7%20macOS-2b2b2b?style=for-the-badge)
![Phiên bản](https://img.shields.io/badge/version-1.0.1-blue?style=for-the-badge)

</div>

---

## OmiBrowser là gì?

OmiBrowser tạo cho **mỗi profile** một vân tay trình duyệt cố định, một proxy và một thư mục dữ liệu Chromium riêng — các tài khoản của bạn không bao giờ "dính" nhau. Nhân Chromium stealth được **vá ở tầng nguồn** (không chỉ tiêm script), nên Canvas, WebGL, font, độ phân giải, múi giờ và ngôn ngữ đều khớp như một thiết bị thật.

Sinh ra cho người vận hành **đa tài khoản quy mô lớn** — hàng nghìn profile vẫn gọn trong một bảng điều khiển.

## Tải về

| Nền tảng | Yêu cầu | Tải |
|---|---|---|
| 🪟 **Windows** | Windows 10/11 (64-bit) | [omibrowser-1.0.1.exe](https://cdn.omibrowser.com/omibrowser/release/omibrowser-win.exe) |
| 🍎 **macOS (Intel)** | macOS 11+ | [omibrowser-mac.dmg](https://cdn.omibrowser.com/omibrowser/release/omibrowser-mac.dmg) |
| 🍎 **macOS (Apple Silicon)** | macOS 11+ · M1/M2/M3 | [omibrowser-m1.dmg](https://cdn.omibrowser.com/omibrowser/release/omibrowser-m1.dmg) |

> 💡 Bạn cũng có thể tải bộ cài đính kèm ngay trong phần **Assets** của bản release này.
> Trang chủ: **[omibrowser.com](https://omibrowser.com)**

### Cài đặt

1. Tải file cài tương ứng với hệ điều hành.
2. **Windows:** chạy `.exe` → làm theo trình cài đặt. **macOS:** mở `.dmg` → kéo OmiBrowser vào thư mục Applications.
3. Mở app và tạo profile đầu tiên — chỉ mất chưa đầy một phút.

> ⚙️ Lần mở profile đầu tiên, OmiBrowser sẽ **tự tải nhân Chromium stealth** về máy (cần kết nối mạng). Các lần sau chạy ngay không tải lại.

## Tính năng chính

- 🪪 **Vân tay trình duyệt thật, ổn định** — fingerprint cố định theo seed riêng từng profile, nhân stealth vá ở tầng nguồn.
- 🌐 **Proxy riêng từng profile** — gán HTTP/SOCKS5 độc lập; IP, vị trí và múi giờ luôn đồng bộ với nhau.
- 💾 **Dữ liệu lưu bền vững** — mỗi profile một thư mục Chromium riêng; cookie, phiên đăng nhập, lịch sử giữ nguyên qua mỗi lần mở.
- 🗂️ **Quản lý theo nhóm & nền tảng** — tạo nhóm, gắn nền tảng (Shopee, Facebook, TikTok, Google…), lọc và mở hàng loạt.
- 🔐 **Mật khẩu & 2FA mã hoá** — lưu mật khẩu, mã TOTP và cookie dưới dạng mã hoá bằng `safeStorage` của hệ điều hành.
- ☁️ **Chuyển & nhập profile qua đám mây** — sao lưu, chia sẻ profile giữa các máy qua dịch vụ AutoShopee; chỉ cần một mã là khôi phục đầy đủ danh tính.

### Bộ công cụ vận hành quy mô lớn

- **Quản lý proxy tập trung** — dán proxy hàng loạt, kiểm tra sống/chết ngay trong app, gán proxy kèm múi giờ tự động theo IP.
- **Quản lý extension** — thư viện dùng chung, thêm bằng `.zip`, `.crx` hoặc ID Chrome Web Store, gắn cho từng profile hay cả nhóm.
- **Sắp xếp cửa sổ tự động** — xếp mọi cửa sổ profile đang mở thành lưới gọn gàng chỉ với một nút.
- **Import / Export profile** — xuất ra file `.omiprofile` mã hoá để sao lưu, nhập lại trên máy khác giữ nguyên vân tay, proxy và phiên đăng nhập.
- **Mở hàng loạt** — chọn nhiều profile, mở cùng lúc, theo dõi trạng thái đang chạy/đã dừng theo thời gian thực.
- **Thùng rác an toàn** — lỡ xoá vẫn khôi phục được; tự dọn sạch sau 30 ngày.

## Dành cho ai

- 🛒 **Nhà bán hàng Shopee & sàn TMĐT** — quản lý nhiều gian hàng, tài khoản quảng cáo ở các khu vực khác nhau mà không lo bị liên kết hay khoá chéo.
- 📈 **Marketing & Agency** — vận hành tài khoản khách hàng, chiến dịch ads và mạng xã hội đa quốc gia trong một không gian thống nhất.
- 💼 **MMO & Affiliate** — mở rộng số lượng tài khoản nhanh, mỗi tài khoản một danh tính sạch.

## Có gì mới trong 1.0.1

- 🆕 Sắp xếp thủ công profile bằng **kéo-thả**, có cột chỉ số thứ tự.
- 🛠️ Cải thiện độ ổn định khi vận hành hàng nghìn profile.
- 🐞 Sửa lỗi và tinh chỉnh giao diện.

> Lần đầu dùng OmiBrowser? Xem [toàn bộ tính năng tại omibrowser.com](https://omibrowser.com).

## Hỗ trợ

- 🌍 Website: **[omibrowser.com](https://omibrowser.com)**
- ✉️ Email: **<autoshopeevn@gmail.com>**

---

<div align="center">

Một sản phẩm thuộc **[AutoShopee](https://autoshopee.com)** · © 2026 OmiBrowser

</div>
