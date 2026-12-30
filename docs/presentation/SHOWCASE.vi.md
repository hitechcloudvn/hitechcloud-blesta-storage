<p align="center"><img src="images/banner-vi.png" alt="HiTechCloud Lưu trữ & Sao lưu cho Blesta"></p>

# Showcase: HiTechCloud Lưu trữ & Sao lưu cho Blesta

[English](SHOWCASE.md) · **Tiếng Việt** · [Về README](../../README.vi.md)

Gói Blesta dùng Lưu trữ & Sao lưu của HiTechCloud, tự đặt đơn và gia hạn.

Tải về: [PowerPoint](hitechcloud-blesta-storage-vi.pptx) · [PDF](hitechcloud-blesta-storage-vi.pdf)

## Lưu trữ đối tượng và sao lưu theo giá của bạn

| Trước đây | Với dự án này |
| --- | --- |
| Gói lưu trữ tạo bằng tay, khoá S3 gửi khách qua email | addService tự đặt đơn và trả bằng số dư của bạn |
| Thanh toán lỗi dễ thành đặt trùng đơn | Giữ mã dịch vụ; nút Pay upstream invoice trả hoá đơn còn mở |
| Khách phải nhờ hỗ trợ cấp khoá S3 và tạo bucket | Tab HiTechCloud hiện dịch vụ cho cả nhân viên và khách |

## Module Blesta làm được gì

<img src="images/features-vi.png" alt="Đặt đơn từ addService; Tab HiTechCloud; Gia hạn; Nhập sản phẩm; Tạm ngưng minh bạch; Nâng cấp và huỷ">

## Từ hoá đơn đã trả đến kho lưu trữ dùng được

<img src="images/flow-vi.png" alt="Kích hoạt dịch vụ → Gửi đơn → Trả bằng số dư → Kho lưu trữ sẵn sàng">

## Trong thư mục module có gì

| Thành phần | Nhiệm vụ |
| --- | --- |
| hitechcloud_storage.php | Lớp module của nhóm này, dựa trên BaseModule của lõi |
| config.json | Tên, phiên bản, mô tả module cho Blesta |
| views/default/ | Form tài khoản, trang quản lý có nhập sản phẩm, tab thao tác |
| language/en_us/ | Chuỗi giao diện |
| vendor/ (release zip) | hitechcloud-blesta-core và SDK PHP HiTechCloud |

## Cài lên Blesta

1. Giải nén zip phát hành vào components/modules/
2. Cài module, thêm tài khoản với OTE sandbox và token
3. Dùng Import products hoặc tự tạo gói
4. Soát giá rồi kích hoạt gói

```bash
cd /path/to/blesta
unzip hitechcloud-blesta-storage-vX.Y.Z.zip \
  -d components/modules/

# Settings > Company > Modules > Available
#   install HiTechCloud Storage & Backup
# add account: OTE sandbox, token hbuat_...
# manage page: Import products
```

## Cần kiểm tra trước khi bán

- **Chưa chạy trên Blesta thật.** Chưa có giấy phép Blesta. Lời gọi API đã chạy trên OTE; phần nối Blesta mới kiểm bằng stub. Hãy thử staging trước
- **Yêu cầu.** Blesta 5.x hoặc 6.x, PHP 8.2+, tài khoản HiTechCloud có token cá nhân và đủ số dư
- **Tính tiền từ lúc tạo.** HiTechCloud tính tiền tài khoản của bạn từ lúc tạo dịch vụ. API không cho rút lại yêu cầu huỷ
- **API không có tạm ngưng.** Dịch vụ HiTechCloud vẫn chạy và vẫn tính tiền cho bạn, kể cả khi Blesta báo đã tạm ngưng

## Xem trước bài giới thiệu

[<img src="images/deck-vi.png" alt="Xem trước bài giới thiệu">](hitechcloud-blesta-storage-vi.pdf)
