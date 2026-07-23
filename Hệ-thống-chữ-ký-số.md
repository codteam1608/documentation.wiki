# 1. Khái niệm chữ ký số

**Chữ ký số** là một loại **chữ ký điện tử** được tạo bằng kỹ thuật mật mã khóa bất đối xứng, bao gồm:

- **Khóa bí mật — Private Key:** dùng để tạo chữ ký.
- **Khóa công khai — Public Key:** dùng để kiểm tra chữ ký.

## Các thuộc tính chính

Chữ ký số bảo đảm ba thuộc tính chính:

| Thuộc tính | Ý nghĩa |
|---|---|
| **Xác thực người ký** | Xác định cá nhân hoặc tổ chức thực hiện ký |
| **Toàn vẹn dữ liệu** | Phát hiện nội dung bị thay đổi sau khi ký |
| **Chống chối bỏ** | Người ký khó phủ nhận việc đã thực hiện ký |

> **Lưu ý**
>
> Chữ ký số không có chức năng mặc định là giữ bí mật nội dung.  
> Việc bảo mật nội dung cần sử dụng thêm cơ chế mã hóa.


## Luồng cấp chứng thư số

```text
┌──────────────────────┐
│ Nhân viên đăng ký    │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│ Portal tiếp nhận     │
│ yêu cầu              │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│ RA xác minh hồ sơ    │
│ và phê duyệt         │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│ HSM sinh cặp khóa    │
└───────┬────────┬─────┘
        │        │
        │        └─────────────────────┐
        ▼                              ▼
┌───────────────────┐        ┌───────────────────┐
│ Private Key       │        │ Public Key        │
│ lưu trong HSM     │        │ gửi đến CA        │
└───────────────────┘        └─────────┬─────────┘
                                      │
                                      ▼
                            ┌──────────────────────┐
                            │ CA phát hành         │
                            │ chứng thư số         │
                            └──────────┬───────────┘
                                       │
                                       ▼
                            ┌──────────────────────┐
                            │ Gắn chứng thư với    │
                            │ tài khoản người dùng │
                            └──────────────────────┘
```

---

## Luồng ký tài liệu

```text
┌──────────────────────────┐
│ Người dùng chọn tài liệu │
└────────────┬─────────────┘
             │
             ▼
┌──────────────────────────┐
│ Xác thực người dùng      │
└────────────┬─────────────┘
             │
             ▼
┌──────────────────────────┐
│ Kiểm tra quyền ký        │
└────────────┬─────────────┘
             │
             ▼
┌──────────────────────────┐
│ Tạo Hash của tài liệu    │
└────────────┬─────────────┘
             │
             ▼
┌──────────────────────────┐
│ HSM dùng Private Key     │
│ để ký lên Hash           │
└────────────┬─────────────┘
             │
             ▼
┌──────────────────────────┐
│ Tạo chữ ký số            │
└────────────┬─────────────┘
             │
             ▼
┌──────────────────────────┐
│ Gắn chữ ký số và         │
│ chứng thư vào tài liệu   │
└────────────┬─────────────┘
             │
             ▼
┌──────────────────────────┐
│ Lưu kết quả              │
│ và Audit Log             │
└──────────────────────────┘
```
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
