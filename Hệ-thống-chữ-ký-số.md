# Chữ ký số là một loại chữ ký điện tử được tạo bằng mật mã khóa bất đối xứng, gồm khóa bí mật để ký và khóa công khai để kiểm tra chữ ký. Nó bảo đảm ba thuộc tính chính: xác thực người ký, toàn vẹn dữ liệu và chống chối bỏ; nó không có chức năng mặc định là giữ bí mật nội dung.

```
Giao dịch điện tử
└── Chữ ký điện tử
    ├── Chữ ký điện tử đơn giản
    ├── Chữ ký điện tử chuyên dùng
    └── Chữ ký số
        ├── Chữ ký số công cộng
        ├── Chữ ký số chuyên dùng
        └── Chữ ký số chuyên dùng công vụ

CHỮ KÝ ĐIỆN TỬ
└── CHỮ KÝ SỐ
    ├── Private Key → dùng để ký
    ├── Public Key → dùng để kiểm tra
    ├── Chứng thư số → gắn danh tính với Public Key
    └── PKI
        ├── RA → xác minh và phê duyệt hồ sơ
        ├── CA → phát hành chứng thư số
        ├── HSM → sinh, giữ và sử dụng Private Key
        ├── CRL/OCSP → kiểm tra trạng thái chứng thư
        └── Gateway/Ứng dụng ký → tiếp nhận yêu cầu ký

RA duyệt người
CA cấp chứng thư
HSM giữ khóa
Private Key để ký
Public Key để kiểm tra
Chứng thư số xác nhận khóa thuộc về ai
```
# Luồng cấp chứng thư

flowchart LR
    A[Nhân viên đăng ký] --> B[Portal tiếp nhận]
    B --> C[RA xác minh và phê duyệt]
    C --> D[HSM sinh cặp khóa]
    D --> E[Private Key lưu trong HSM]
    D --> F[Public Key gửi sang CA]
    F --> G[CA phát hành chứng thư số]
    G --> H[Gắn chứng thư với tài khoản người dùng]

# Luồng ký tài liệu

flowchart LR
    A[Người dùng chọn tài liệu] --> B[Xác thực người dùng]
    B --> C[Kiểm tra quyền ký]
    C --> D[Tạo Hash tài liệu]
    D --> E[HSM dùng Private Key để ký]
    E --> F[Tạo chữ ký số]
    F --> G[Gắn chữ ký và chứng thư vào tài liệu]
    G --> H[Lưu kết quả và Audit Log]

# Điểm quan trọng nhất: “Hệ thống chữ ký số” là tên gọi tổng thể của giải pháp; còn “chữ ký số” là kết quả mật mã được tạo ra khi Private Key ký lên dữ liệu.