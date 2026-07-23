````markdown
## 2. Phân loại chữ ký điện tử

```text
Giao dịch điện tử
└── Chữ ký điện tử
    ├── Chữ ký điện tử đơn giản
    ├── Chữ ký điện tử chuyên dùng
    └── Chữ ký số
        ├── Chữ ký số công cộng
        ├── Chữ ký số chuyên dùng
        └── Chữ ký số chuyên dùng công vụ
```

### Ghi nhớ ngắn gọn

```text
Chữ ký điện tử
└── Chữ ký số
```

- **Chữ ký điện tử** là khái niệm tổng quát.
- **Chữ ký số** là một loại chữ ký điện tử sử dụng kỹ thuật mật mã khóa bất đối xứng.

---

## 3. Các thành phần của hệ thống chữ ký số

```text
HỆ THỐNG CHỮ KÝ SỐ
├── Private Key
│   └── Dùng để tạo chữ ký số
├── Public Key
│   └── Dùng để kiểm tra chữ ký số
├── Chứng thư số
│   └── Gắn danh tính của chủ thể với Public Key
└── Hạ tầng khóa công khai — PKI
    ├── RA
    │   └── Tiếp nhận, xác minh và phê duyệt hồ sơ
    ├── CA
    │   └── Phát hành và quản lý chứng thư số
    ├── HSM
    │   └── Sinh, lưu giữ và sử dụng Private Key
    ├── CRL/OCSP
    │   └── Kiểm tra trạng thái chứng thư số
    └── Gateway/Ứng dụng ký
        └── Tiếp nhận và xử lý yêu cầu ký
```

### Quan hệ giữa các thành phần

```text
Danh tính người dùng
        +
Public Key
        ↓
Chứng thư số
```

```text
Dữ liệu cần ký
        ↓
Tạo giá trị Hash
        +
Private Key
        ↓
Chữ ký số
```

---

## 4. Vai trò của từng thành phần

| Thành phần | Vai trò |
|---|---|
| **RA** | Tiếp nhận, xác minh và phê duyệt hồ sơ đăng ký |
| **CA** | Phát hành, quản lý và thu hồi chứng thư số |
| **HSM** | Sinh, lưu giữ và sử dụng khóa bí mật trong môi trường an toàn |
| **Private Key** | Dùng để tạo chữ ký số |
| **Public Key** | Dùng để kiểm tra chữ ký số |
| **Chứng thư số** | Xác nhận Public Key thuộc về cá nhân hoặc tổ chức nào |
| **CRL** | Cung cấp danh sách các chứng thư số đã bị thu hồi |
| **OCSP** | Kiểm tra trực tuyến trạng thái của chứng thư số |
| **Portal** | Tiếp nhận yêu cầu đăng ký và yêu cầu nghiệp vụ từ người dùng |
| **Panel** | Quản trị người dùng, hồ sơ, chứng thư và quy trình nghiệp vụ |
| **Gateway/Ứng dụng ký** | Tiếp nhận, xác thực và điều phối yêu cầu ký |
| **Audit Log** | Lưu vết các thao tác và sự kiện xảy ra trong hệ thống |

---

## 5. Cách ghi nhớ nhanh

> **RA duyệt hồ sơ — CA cấp chứng thư — HSM giữ khóa — Private Key dùng để ký — Public Key dùng để kiểm tra — Chứng thư số xác nhận khóa thuộc về ai.**

```text
RA
└── Duyệt người và hồ sơ

CA
└── Cấp và quản lý chứng thư số

HSM
└── Sinh, giữ và sử dụng khóa bí mật

Private Key
└── Dùng để tạo chữ ký số

Public Key
└── Dùng để kiểm tra chữ ký số

Chứng thư số
└── Xác nhận Public Key thuộc về ai

CRL/OCSP
└── Kiểm tra trạng thái chứng thư số

Gateway/Ứng dụng ký
└── Tiếp nhận và điều phối yêu cầu ký

Audit Log
└── Lưu lại lịch sử hoạt động
```

### Câu ghi nhớ ngắn nhất

```text
RA duyệt người
CA cấp chứng thư
HSM giữ khóa
Private Key để ký
Public Key để kiểm tra
Chứng thư số xác nhận khóa thuộc về ai
```
````
