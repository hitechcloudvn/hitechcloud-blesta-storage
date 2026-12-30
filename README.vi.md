<p align="center"><img src="docs/presentation/images/banner-vi.png" alt="HiTechCloud Lưu trữ & Sao lưu cho Blesta: Gói Blesta dùng Lưu trữ & Sao lưu của HiTechCloud, tự đặt đơn và gia hạn"></p>

# HiTechCloud Lưu trữ & Sao lưu cho Blesta

[English](README.md) · **Tiếng Việt**

Module Blesta `hitechcloud_storage` dành cho đơn vị bán lại HiTechCloud: vStorage, Cloud Object Storage (S3), Enterprise File Storage, HA-NAS và Cloud Backup. Khách đặt mua và trả tiền trên Blesta; module đặt dịch vụ trên tài khoản [my.hitechcloud.vn](https://my.hitechcloud.vn) của bạn qua User API công khai và trả bằng số dư. Mã dùng chung lấy từ [hitechcloud-blesta-core](https://github.com/hitechcloudvn/hitechcloud-blesta-core), đã nằm sẵn trong zip phát hành.

**Showcase**: [tính năng, luồng xử lý, thành phần](docs/presentation/SHOWCASE.vi.md) · **Bài giới thiệu**: [PowerPoint](docs/presentation/hitechcloud-blesta-storage-vi.pptx), [PDF](docs/presentation/hitechcloud-blesta-storage-vi.pdf)

<p align="center"><img src="docs/presentation/images/features-vi.png" alt="Module Blesta làm được gì: Đặt đơn từ addService; Tab HiTechCloud; Gia hạn; Nhập sản phẩm; Tạm ngưng minh bạch; Nâng cấp và huỷ"></p>

## Cách hoạt động

<p align="center"><img src="docs/presentation/images/flow-vi.png" alt="Kích hoạt dịch vụ → Gửi đơn → Trả bằng số dư → Kho lưu trữ sẵn sàng"></p>

## Yêu cầu

Blesta 5.x / 6.x, PHP 8.2+, tài khoản my.hitechcloud.vn có token cá nhân (`hbuat_…`) và đủ số dư.

## Cài đặt

1. Tải `hitechcloud-blesta-storage-vX.Y.Z.zip` ở [Releases](https://github.com/hitechcloudvn/hitechcloud-blesta-storage/releases), giải nén vào `components/modules/` (được `components/modules/hitechcloud_storage/`, thư viện trong `vendor/`).
2. Settings → Company → Modules → Available → cài **HiTechCloud Storage & Backup**, thêm tài khoản: môi trường **OTE sandbox** trước, token, *trả hoá đơn gốc bằng số dư*.
3. Ở trang quản lý module dùng **Import products** (markup, làm tròn, tiền tệ/tỷ giá); gói được tạo ở trạng thái inactive; soát rồi kích hoạt. Hoặc tự tạo gói và chọn sản phẩm HiTechCloud.

## Ánh xạ chức năng

| Blesta | HiTechCloud User API |
|---|---|
| Module row (tài khoản) | Môi trường (OTE / production), token (lưu mã hoá), trả bằng số dư; kết nối được kiểm bằng `GET /details` khi lưu |
| Gói | Sản phẩm HiTechCloud (chọn từ danh mục), JSON tuỳ chọn cấu hình, chế độ tạm ngưng, chế độ huỷ |
| `addService` (use_module) | `POST /order/{id}` với chu kỳ theo kỳ hạn gói, hostname và tuỳ chọn, rồi `POST /invoice/{id}/credit`. Nếu trả số dư lỗi, mã dịch vụ gốc vẫn được giữ (không đặt lần hai), admin thấy thông báo lỗi và nút *Pay upstream invoice* ở tab HiTechCloud. |
| `renewService` | `POST /service/{id}/renew` + trả số dư; chưa trả được → báo lỗi |
| `suspendService` / `unsuspendService` | User API không hỗ trợ: module **báo lỗi**, trừ khi sản phẩm đặt chế độ tạm ngưng "chỉ cục bộ" (dịch vụ gốc vẫn chạy và vẫn tính tiền). |
| `cancelService` | `POST /service/{id}/cancel`, ngay (mặc định) hoặc cuối kỳ |
| `uncancelService` | User API không có → báo lỗi |
| `changeServicePackage` | `POST /service/{id}/upgrade` + trả số dư |
| Thông tin dịch vụ, tab HiTechCloud | Chi tiết dịch vụ gốc |
| Nhập sản phẩm | Trang quản lý module: tạo gói ở trạng thái inactive, giá đã cộng markup, mỗi chu kỳ HiTechCloud một mức giá (1/3/6 tháng, 1-5 năm) |

## Giới hạn

- Thao tác User API không có sẽ **báo lỗi rõ ràng**, không giả thành công.
- Dịch vụ gốc tính tiền vào tài khoản HiTechCloud của bạn từ lúc tạo.
- Trên OTE, thao tác ghi được mô phỏng và vài endpoint trả `501 ote_not_simulated`.

## Đã kiểm thử

Module này **chưa** chạy trong một bản Blesta thật: Blesta là phần mềm thương mại và không có giấy phép để thử. Đã kiểm: các lời gọi HiTechCloud mà module dùng, chạy trên OTE (27/12/2026, tài khoản sandbox): đặt mua sản phẩm 1589 + trả số dư, xem chi tiết, gia hạn + trả số dư, tạm ngưng theo nhóm, huỷ; phần nối với Blesta (tài khoản module, meta gói, addService/gia hạn/tạm ngưng/huỷ/đổi gói, xử lý lỗi) được kiểm bằng kiểm thử đơn vị với Blesta giả lập và HTTP giả lập, chạy trong CI. Hãy thử trên Blesta staging với môi trường OTE trước và báo lỗi nếu có.

## Giấy phép

MIT

## Tài liệu dự án

[Giấy phép](LICENSE) · [Chính sách bảo mật](SECURITY.md) · [Đóng góp](CONTRIBUTING.md) · [Quy tắc ứng xử](CODE_OF_CONDUCT.md) · [Hỗ trợ](SUPPORT.md) · [Nhật ký thay đổi](CHANGELOG.vi.md)
