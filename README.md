# course-ai-test-manual

Repo thực hành cho khoá học **AI Testing – Manual**: sử dụng AI (Claude) để hỗ trợ phân tích yêu cầu, viết tài liệu đặc tả (SRS) và thiết kế test case cho kiểm thử thủ công.

Hệ thống dùng để thực hành: **Anh Tester LMS** – https://anhtester.com

## Mục tiêu

- Thu thập và phân tích yêu cầu từ một website thực tế
- Sinh tài liệu SRS (Software Requirements Specification) với sự hỗ trợ của AI
- Thiết kế test case từ SRS và truy vết test case ngược về yêu cầu

## Cấu trúc thư mục

```
course-ai-test-manual/
├── docs/
│   ├── SRS_Login.md          # Tài liệu SRS cho module Đăng nhập
│   └── testcases/
│       └── TC_login.txt      # Danh sách test case module Đăng nhập
├── requirements/             # Tài liệu yêu cầu gốc / nháp (không đưa lên Git)
├── .env                      # Biến môi trường cục bộ (không đưa lên Git)
├── .gitignore
└── README.md
```

## Các module

| Module | SRS | Test case | Trạng thái |
|---|---|---|---|
| Đăng nhập (Login) | [docs/SRS_Login.md](docs/SRS_Login.md) | [docs/testcases/TC_login.txt](docs/testcases/TC_login.txt) | Đang thực hiện |

### Module Đăng nhập

- **SRS** gồm: đặc tả giao diện, yêu cầu chức năng (FR) và phi chức năng (NFR), use case, tiêu chí chấp nhận, ma trận truy vết và câu hỏi mở.
  - Mỗi yêu cầu được gắn nhãn **[Quan sát]** (đã xác nhận trên trang) hoặc **[Giả định]** (cần PO/Dev xác nhận).
- **Test case** hiện có:
  - `TC01`: Đăng nhập thành công
  - `TC02`: Đăng nhập thất bại

## Quy ước

- **Định dạng file test case:** `<Mã TC>|<Mô tả>`, mỗi test case một dòng.
- **Mã yêu cầu trong SRS:**
  - `UI-xx`: thành phần giao diện
  - `FR-xx`: yêu cầu chức năng
  - `NFR-xx`: yêu cầu phi chức năng
  - `AC-xx`: tiêu chí chấp nhận
- **Không commit** thông tin nhạy cảm như tài khoản, mật khẩu, token. Hãy để chúng trong `.env` (đã có trong `.gitignore`).

## Cách sử dụng

1. Clone repo:
   ```bash
   git clone https://github.com/ngnthanhhang2026-ctrl/course-ai-test-manual.git
   ```
2. Đọc SRS trong thư mục `docs/` để nắm yêu cầu của từng module.
3. Thiết kế hoặc bổ sung test case trong `docs/testcases/`, ghi rõ mã yêu cầu (FR/AC) mà test case đó kiểm tra.
4. Thực thi test thủ công trên https://anhtester.com và ghi nhận kết quả.

## Kế hoạch tiếp theo

- [ ] Bổ sung test case cho module Login theo ma trận truy vết trong SRS (validate trường, reCAPTCHA, ẩn/hiện mật khẩu, ghi nhớ đăng nhập, điều hướng)
- [ ] Xác nhận các yêu cầu **[Giả định]** trong SRS
- [ ] Mở rộng sang các module khác (Đăng ký, Quên mật khẩu, Khoá học…)
