## Luồng cấp chứng thư số

```text
[Nhân viên đăng ký]
        ↓
[Portal tiếp nhận yêu cầu]
        ↓
[RA xác minh và phê duyệt]
        ↓
[HSM sinh cặp khóa]
        ├── Private Key → Lưu trong HSM
        └── Public Key → Gửi đến CA
                              ↓
                    [CA phát hành chứng thư số]
                              ↓
          [Gắn chứng thư với tài khoản người dùng]
```

## Luồng ký tài liệu

```text
[Người dùng chọn tài liệu]
        ↓
[Xác thực người dùng]
        ↓
[Kiểm tra quyền ký]
        ↓
[Tạo Hash của tài liệu]
        ↓
[HSM dùng Private Key để ký lên Hash]
        ↓
[Tạo chữ ký số]
        ↓
[Gắn chữ ký số và chứng thư vào tài liệu]
        ↓
[Lưu kết quả và Audit Log]
```
