# Rowa — báo lỗi

Kho này **chỉ để nhận báo lỗi và log** từ app Rowa (ứng dụng quản lý router
OpenWrt). **Không có mã nguồn ở đây** và sẽ không bao giờ có.

## Cách báo lỗi

Trong app: **Cài đặt → Báo lỗi**. App gom sẵn một bản chẩn đoán (phiên bản app,
máy, model router, firmware, tính năng nào có, và vài chục dòng nhật ký gần
nhất), cho bạn **xem toàn văn trước khi gửi**, rồi mở sẵn một issue ở đây.

Không có app thì mở issue tay: [Báo lỗi](../../issues/new?template=bug.yml).

## Log có gì trong đó

Kho này **công khai**, nên app che định danh mạng trước khi đưa vào báo cáo:

- Tên Wi-Fi (SSID) → `«ssid»`
- Tên thiết bị trong nhà → `«tên»`
- Địa chỉ MAC → chỉ giữ 2 byte cuối, ví dụ `··:··:··:··:EC:82`
- IP LAN → chỉ giữ dải, ví dụ `192.168.8.x`
- Số điện thoại → `«số»`
- **Nội dung tin nhắn SMS không bao giờ được đưa vào báo cáo.**

Vẫn nên đọc lại phần xem trước trước khi bấm gửi. Nếu vẫn thấy có gì riêng tư,
xoá thẳng trong ô nội dung issue.

## Không gửi vào đây

Mật khẩu router, mật khẩu Wi-Fi, khoá SSH riêng, mã OTP. App không bao giờ đưa
những thứ này vào báo cáo; nếu bạn tự dán vào thì nó sẽ công khai.
