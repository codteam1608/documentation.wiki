# Yêu cầu bắt buộc dự án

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