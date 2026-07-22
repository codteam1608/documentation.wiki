# Yêu cầu dự án
```
| Mã | Yêu cầu | Mức độ |
|---|---|---|
| REQ-01 | Quét lỗ hổng mạng | Bắt buộc |
| REQ-02 | Quét lỗ hổng máy chủ | Bắt buộc |
| REQ-03 | Quét ứng dụng web theo OWASP | Bắt buộc |
| REQ-04 | Cập nhật cơ sở dữ liệu lỗ hổng | Bắt buộc |
| REQ-05 | Mapping CVE, CVSS, NVD | Bắt buộc |
| REQ-06 | Xuất báo cáo PDF và Excel | Bắt buộc |
| REQ-07 | Cài đặt trên hạ tầng của Trung tâm | Bắt buộc |
| REQ-08 | Bản quyền tối thiểu 50 máy chủ trong 2 năm | Bắt buộc |
| REQ-09 | Đào tạo, hỗ trợ và cập nhật | Bắt buộc |
```
# Kiến trúc hạ tầng
```
Hạ tầng của khách hàng
│
├── Máy chủ vật lý
│     ├── Có thể chạy trực tiếp hệ điều hành
│     └── Hoặc chạy nhiều máy ảo
│
├── Máy ảo
│     ├── Windows/Linux
│     ├── Database
│     ├── Web server
│     └── Các phần mềm, dịch vụ
│
└── Website/API
      ├── Trang đăng nhập
      ├── Chức năng nghiệp vụ
      └── Dữ liệu người dùng

                    ↓ QUÉT

Công cụ rà quét
├── Quét hạ tầng: InsightVM/Nexpose hoặc sản phẩm tương đương
└── Quét ứng dụng web: InsightAppSec hoặc DAST tương đương

                    ↓ KẾT QUẢ

Danh sách lỗ hổng
├── Lỗ hổng nào?
├── Nằm trên máy nào?
├── Nguy hiểm đến đâu?
├── Nguyên nhân là gì?
└── Cần vá hoặc cấu hình lại thế nào?

                    ↓ XỬ LÝ

Đội kỹ thuật sửa lỗi → quét lại → xác nhận đã hết → xuất báo cáo
```