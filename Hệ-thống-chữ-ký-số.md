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

CHỮ KÝ ĐIỆN TỬ
│
├── Chữ ký điện tử thông thường/đơn giản
│   └── Click đồng ý, ký bằng chuột, ảnh chữ ký, nhập tên...
│
├── Chữ ký điện tử chuyên dùng
│   └── Do một tổ chức tạo lập và sử dụng cho hoạt động riêng
│
└── Chữ ký số
    └── Dùng Private Key + Public Key + Chứng thư số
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

> **RA duyệt người — CA cấp chứng thư — HSM giữ khóa — Private Key để ký — Public Key để kiểm tra — Chứng thư số xác nhận khóa thuộc về ai.**

```text
RA              → Duyệt người và hồ sơ
CA              → Cấp chứng thư số
HSM             → Giữ và sử dụng khóa bí mật
Private Key     → Dùng để ký
Public Key      → Dùng để kiểm tra
Chứng thư số    → Xác nhận Public Key thuộc về ai
CRL/OCSP        → Kiểm tra trạng thái chứng thư
Gateway         → Tiếp nhận và điều phối yêu cầu ký
```

---
## 6.1. Luồng cấp chứng thư số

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

### 6.2. Các bước thực hiện

1. Nhân viên gửi yêu cầu đăng ký trên Portal.
2. Portal tiếp nhận yêu cầu.
3. RA kiểm tra danh tính, hồ sơ và quyền đăng ký.
4. RA phê duyệt yêu cầu.
5. HSM sinh cặp khóa gồm Private Key và Public Key.
6. Private Key được lưu giữ trong HSM.
7. Public Key cùng thông tin định danh được gửi đến CA.
8. CA phát hành chứng thư số.
9. Chứng thư số được gắn với tài khoản người dùng.

### 6.3. Dạng ghi nhớ

```text
Nhân viên đăng ký
        ↓
Portal tiếp nhận
        ↓
RA xác minh và phê duyệt
        ↓
HSM sinh cặp khóa
        ↓
Private Key lưu trong HSM
        ↓
Public Key gửi đến CA
        ↓
CA phát hành chứng thư số
        ↓
Gắn chứng thư với tài khoản người dùng
```

> **Lưu ý:** Trình tự thực tế có thể thay đổi tùy theo kiến trúc và cách triển khai của từng hệ thống.

---
## 7.1. Luồng ký tài liệu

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
### 7.2. Các bước thực hiện

1. Người dùng chọn tài liệu cần ký.
2. Hệ thống xác thực người dùng.
3. Hệ thống kiểm tra quyền và thẩm quyền ký.
4. Hệ thống tạo giá trị Hash của tài liệu.
5. HSM sử dụng Private Key của người dùng để ký lên giá trị Hash.
6. Kết quả mật mã được tạo ra chính là chữ ký số.
7. Chữ ký số và chứng thư số được gắn vào tài liệu.
8. Hệ thống lưu tài liệu đã ký.
9. Hệ thống ghi nhận thông tin vào Audit Log.

### 7.3. Dạng ghi nhớ

```text
Tài liệu
   ↓
Tạo Hash
   ↓
Private Key ký lên Hash
   ↓
Tạo chữ ký số
   ↓
Gắn chữ ký và chứng thư vào tài liệu
   ↓
Lưu kết quả và Audit Log
```

---

## 8. Phân biệt chữ ký số và hệ thống chữ ký số

### 8.1. Chữ ký số

**Chữ ký số** là kết quả mật mã được tạo ra khi Private Key ký lên dữ liệu hoặc giá trị Hash của dữ liệu.

```text
Tài liệu
   ↓
Tạo Hash
   ↓
Private Key ký lên Hash
   ↓
Chữ ký số
```

Có thể biểu diễn đơn giản:

```text
Chữ ký số = Sign(Private Key, Hash của dữ liệu)
```

### 8.2. Hệ thống chữ ký số

**Hệ thống chữ ký số** là toàn bộ giải pháp kỹ thuật và nghiệp vụ phục vụ việc:

- Đăng ký sử dụng chữ ký số.
- Xác minh người dùng.
- Phê duyệt hồ sơ.
- Sinh và quản lý cặp khóa.
- Phát hành chứng thư số.
- Tạo chữ ký số.
- Kiểm tra chữ ký số.
- Kiểm tra trạng thái chứng thư.
- Quản lý người dùng và phân quyền.
- Lưu lịch sử hoạt động.

Một hệ thống chữ ký số có thể bao gồm:

```text
HỆ THỐNG CHỮ KÝ SỐ
├── Portal
├── Panel quản trị
├── RA
├── CA
├── HSM
├── Gateway ký số
├── Ứng dụng ký
├── CRL/OCSP
├── Quản lý người dùng và phân quyền
└── Audit Log
```

### 8.3. Bảng so sánh

| Tiêu chí | Chữ ký số | Hệ thống chữ ký số |
|---|---|---|
| Bản chất | Kết quả mật mã | Giải pháp tổng thể |
| Phạm vi | Được tạo ra trong một lần ký | Bao gồm nhiều thành phần và quy trình |
| Thành phần | Dữ liệu chữ ký được tạo bằng Private Key | Portal, RA, CA, HSM, Gateway, ứng dụng ký |
| Mục đích | Xác thực và bảo vệ tính toàn vẹn của dữ liệu | Quản lý toàn bộ việc cấp và sử dụng chữ ký số |
| Ví dụ | Chữ ký được gắn trong tài liệu PDF | LotusCA, Portal, Panel, HSM, Gateway |

---

## 9. Quan hệ giữa danh tính, khóa và chứng thư số

```text
Danh tính người dùng
        +
Public Key
        ↓
Chứng thư số
```

Chứng thư số giúp trả lời câu hỏi:

> **Public Key này thuộc về ai?**

---

## 10. Quan hệ giữa tài liệu, Private Key và chữ ký số

```text
Tài liệu
   ↓
Tạo Hash
   ↓
Hash của tài liệu
        +
Private Key
        ↓
Chữ ký số
```

---

## 11. Nội dung quan trọng nhất

> **Hệ thống chữ ký số** là tên gọi tổng thể của giải pháp kỹ thuật và nghiệp vụ phục vụ việc cấp, quản lý, sử dụng và kiểm tra chữ ký số.

> **Chữ ký số** là kết quả mật mã được tạo ra khi Private Key ký lên dữ liệu hoặc giá trị Hash của dữ liệu.

```text
RA duyệt người
CA cấp chứng thư
HSM giữ khóa
Private Key để ký
Public Key để kiểm tra
Chứng thư số xác nhận khóa thuộc về ai
```

```
## PVcomBank - Hệ thống chữ ký điện tử chuyên dùng sử dụng công nghệ chữ ký số và hạ tầng PKI tập trung.
```
