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

## 2. Phân loại chữ ký điện tử ```text Giao dịch điện tử └── Chữ ký điện tử ├── Chữ ký điện tử đơn giản ├── Chữ ký điện tử chuyên dùng └── Chữ ký số ├── Chữ ký số công cộng ├── Chữ ký số chuyên dùng └── Chữ ký số chuyên dùng công vụ ``` Có thể ghi nhớ ngắn gọn: ```text Chữ ký điện tử └── Chữ ký số ``` **Chữ ký điện tử** là khái niệm tổng quát. **Chữ ký số** là một loại chữ ký điện tử sử dụng mật mã khóa bất đối xứng. ---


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
