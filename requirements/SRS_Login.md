# SRS – Module Đăng nhập (Login) – anhtester.com

| Thuộc tính | Giá trị |
|---|---|
| Hệ thống | Anh Tester LMS – https://anhtester.com |
| Module | Login (Đăng nhập tài khoản) |
| URL | `https://anhtester.com/login` |
| Phiên bản tài liệu | 1.0 |
| Ngày | 09/12/2026 |
| Phương pháp thu thập | Khảo sát giao diện và mã HTML của trang Login (reverse engineering). **Không** đăng nhập thực tế. |

> **Quy ước:** Các yêu cầu có nhãn **[Quan sát]** đã được xác nhận trực tiếp trên trang. Các yêu cầu có nhãn **[Giả định]** là hành vi chuẩn được suy ra, **cần PO/Dev xác nhận** trước khi dùng làm expected result cho test case (xem mục 9).

---

## 1. Giới thiệu

### 1.1 Mục đích
Tài liệu mô tả yêu cầu chức năng và phi chức năng của module Đăng nhập trên nền tảng Anh Tester LMS. Tài liệu dùng làm cơ sở để thiết kế test case kiểm thử thủ công (manual testing).

### 1.2 Phạm vi
**Trong phạm vi:**
- Đăng nhập bằng Email + Mật khẩu
- Ẩn/hiện mật khẩu
- Ghi nhớ đăng nhập (Remember me)
- reCAPTCHA
- Điều hướng: Quên mật khẩu, Đăng ký, Về trang chủ
- Đăng nhập bằng Google / GitHub (chỉ ở mức điều hướng)

**Ngoài phạm vi:** chi tiết luồng Quên mật khẩu, Đăng ký, OAuth phía Google/GitHub, Đăng xuất.

### 1.3 Thuật ngữ
| Thuật ngữ | Giải thích |
|---|---|
| User | Học viên đã có tài khoản trên anhtester.com |
| Guest | Người dùng chưa đăng nhập |
| reCAPTCHA | Dịch vụ chống bot của Google ("Tôi không phải là người máy") |
| CSRF token | Mã chống giả mạo request, trường ẩn `_token` trong form |
| OAuth | Đăng nhập qua tài khoản bên thứ ba (Google, GitHub) |

---

## 2. Mô tả tổng quan

### 2.1 Tác nhân
| Tác nhân | Mô tả |
|---|---|
| Guest | Truy cập trang Login và thực hiện đăng nhập |
| Hệ thống LMS | Xác thực thông tin, tạo phiên đăng nhập |
| Google reCAPTCHA | Xác minh người dùng không phải bot |
| Google / GitHub | Nhà cung cấp OAuth |

### 2.2 Điều kiện tiên quyết
- User đã có tài khoản đăng ký bằng email trên anhtester.com
- Trình duyệt bật JavaScript (bắt buộc để reCAPTCHA hoạt động)
- Có kết nối Internet tới `google.com` / `gstatic.com` (để tải reCAPTCHA)

### 2.3 Điểm truy cập [Quan sát]
- Nút **"Đăng nhập"** trên header của mọi trang
- Truy cập trực tiếp URL `https://anhtester.com/login`

---

## 3. Đặc tả giao diện (UI) [Quan sát]

### 3.1 Bố cục
- **Bên trái:** hình minh hoạ, tiêu đề "Welcome to ANHTESTER LMS Courses." và mô tả "Nền tảng học Test Automation chuyên nghiệp, ứng dụng AI trong Testing."
- **Bên phải:** logo, nút "Về trang chủ", tiêu đề **"Đăng nhập tài khoản"** và form đăng nhập.

### 3.2 Danh sách thành phần

| # | Thành phần | Loại | Thuộc tính kỹ thuật | Bắt buộc | Mô tả |
|---|---|---|---|---|---|
| UI-01 | Logo | Image | – | – | Logo ANHTESTER |
| UI-02 | Về trang chủ | Link | `href=/index` | – | Quay về trang chủ |
| UI-03 | Email | Textbox | `type=email`, `name=email`, `required` | ✅ (có dấu *) | Nhập địa chỉ email. Không có placeholder, không giới hạn maxlength phía client |
| UI-04 | Mật khẩu | Textbox | `type=password`, `name=password`, `required` | ✅ (có dấu *) | Ký tự nhập bị che. Không giới hạn maxlength phía client |
| UI-05 | Hiện mật khẩu | Button (icon con mắt) | `type=button` | – | Bật/tắt hiển thị mật khẩu |
| UI-06 | Ghi nhớ đăng nhập | Checkbox | `name=remember`, mặc định **không tick** | – | Duy trì phiên đăng nhập lâu dài |
| UI-07 | Quên mật khẩu? | Link | `href=/forgot-password` | – | Chuyển sang trang khôi phục mật khẩu |
| UI-08 | reCAPTCHA | Widget Google reCAPTCHA v2 (checkbox), ngôn ngữ `vi` | `name=g-recaptcha-response` | ✅ [Giả định] | "Tôi không phải là người máy" |
| UI-09 | Đăng nhập | Button | `type=submit`, màu cam, rộng full form | – | Gửi form |
| UI-10 | Google | Link | `href=/auth/google/redirect` | – | Đăng nhập bằng Google |
| UI-11 | GitHub | Link | `href=/auth/github/redirect` | – | Đăng nhập bằng GitHub |
| UI-12 | Đăng ký | Link | `href=/register` | – | Văn bản đi kèm: "Bạn chưa có tài khoản?" |
| UI-13 | CSRF token | Hidden input | `name=_token` | ✅ | Tự sinh, người dùng không nhìn thấy |

### 3.3 Thông tin kỹ thuật của form [Quan sát]
- `method="POST"`, `action="https://anhtester.com/custom-login"`
- Form **bật** HTML5 validation (không có `novalidate`)
- Trang dùng giao thức HTTPS
- Ngôn ngữ trang: Tiếng Việt (`lang="vi"`)

---

## 4. Yêu cầu chức năng

### FR-01 – Hiển thị trang Đăng nhập [Quan sát]
- Khi Guest truy cập `/login`, hệ thống hiển thị đầy đủ các thành phần UI-01 → UI-12.
- Ô Email và Mật khẩu để trống, checkbox "Ghi nhớ đăng nhập" không được tick.

### FR-02 – Validate trường Email
| Mã | Quy tắc | Nguồn |
|---|---|---|
| FR-02.1 | Email là trường bắt buộc. Để trống và bấm "Đăng nhập" → trình duyệt chặn submit và hiện thông báo validation tại ô Email | [Quan sát] (thuộc tính `required`) |
| FR-02.2 | Email phải đúng định dạng `local@domain` (theo chuẩn HTML5 `type=email`). Sai định dạng (ví dụ `abc`, `abc@`) → trình duyệt chặn submit | [Quan sát] |
| FR-02.3 | Hệ thống tự cắt khoảng trắng đầu/cuối email trước khi xác thực | [Giả định] |
| FR-02.4 | Email không phân biệt chữ hoa/thường | [Giả định] |

### FR-03 – Validate trường Mật khẩu
| Mã | Quy tắc | Nguồn |
|---|---|---|
| FR-03.1 | Mật khẩu là trường bắt buộc. Để trống → trình duyệt chặn submit | [Quan sát] |
| FR-03.2 | Mật khẩu phân biệt chữ hoa/thường | [Giả định] |
| FR-03.3 | Mật khẩu **không** bị cắt khoảng trắng | [Giả định] |

### FR-04 – Ẩn/Hiện mật khẩu [Quan sát]
- Mặc định mật khẩu hiển thị dạng ký tự che.
- Bấm icon con mắt → hiển thị mật khẩu dạng văn bản thường. Bấm lần nữa → che lại.
- Thao tác này không làm mất giá trị đã nhập và không submit form.

### FR-05 – Xác minh reCAPTCHA
- FR-05.1: User phải tick "Tôi không phải là người máy" (và hoàn thành thử thách hình ảnh nếu Google yêu cầu) trước khi đăng nhập. [Quan sát: widget có mặt trên form]
- FR-05.2: Nếu submit khi chưa xác minh reCAPTCHA → hệ thống từ chối đăng nhập và hiện thông báo lỗi yêu cầu xác minh. [Giả định – cần xác nhận nội dung thông báo]
- FR-05.3: Nếu token reCAPTCHA hết hạn (khoảng 2 phút sau khi tick) → widget yêu cầu xác minh lại. [Hành vi chuẩn của reCAPTCHA v2]

### FR-06 – Đăng nhập thành công
- **Điều kiện:** Email tồn tại, mật khẩu đúng, reCAPTCHA hợp lệ, CSRF token hợp lệ.
- **Kết quả:**
  - Hệ thống tạo phiên đăng nhập.
  - Điều hướng tới trang sau đăng nhập (dashboard / trang người dùng đang truy cập trước đó). [Giả định – cần xác nhận trang đích]
  - Header không còn nút "Đăng nhập"/"Đăng ký", thay bằng thông tin tài khoản. [Giả định]

### FR-07 – Đăng nhập thất bại
| Mã | Trường hợp | Kết quả mong đợi |
|---|---|---|
| FR-07.1 | Email chưa đăng ký | Không đăng nhập được, ở lại trang Login, hiện thông báo lỗi [Giả định] |
| FR-07.2 | Email đúng, mật khẩu sai | Như FR-07.1 |
| FR-07.3 | Nội dung thông báo lỗi | Dùng thông báo chung (ví dụ "Email hoặc mật khẩu không đúng"), **không** tiết lộ trường nào sai [Giả định – khuyến nghị bảo mật] |
| FR-07.4 | Sau khi thất bại | Giữ lại giá trị Email đã nhập, xoá ô Mật khẩu, reset reCAPTCHA [Giả định] |
| FR-07.5 | Tài khoản bị khoá / chưa kích hoạt (nếu hệ thống có trạng thái này) | Hiện thông báo phù hợp, không đăng nhập [Giả định] |

### FR-08 – Ghi nhớ đăng nhập
- Có tick: phiên đăng nhập được duy trì sau khi đóng và mở lại trình duyệt (cookie "remember"). [Giả định]
- Không tick: phiên kết thúc khi đóng trình duyệt hoặc khi hết thời gian session. [Giả định]

### FR-09 – Điều hướng [Quan sát]
| Thao tác | Kết quả |
|---|---|
| Bấm "Quên mật khẩu?" | Chuyển tới `/forgot-password` |
| Bấm "Đăng ký" | Chuyển tới `/register` |
| Bấm "Về trang chủ" | Chuyển tới `/index` |
| Bấm "Google" | Chuyển tới `/auth/google/redirect`, sau đó tới trang đăng nhập của Google |
| Bấm "GitHub" | Chuyển tới `/auth/github/redirect`, sau đó tới trang uỷ quyền của GitHub |

### FR-10 – Truy cập `/login` khi đã đăng nhập
- User đã đăng nhập truy cập `/login` → được chuyển hướng về trang sau đăng nhập, không hiện lại form. [Giả định]

### FR-11 – Phím tắt
- Nhấn **Enter** trong ô Email hoặc Mật khẩu sẽ submit form (tương đương bấm "Đăng nhập"). [Quan sát: nút có `type=submit`]
- Thứ tự phím Tab: Email → Mật khẩu → Hiện mật khẩu → Ghi nhớ → Quên mật khẩu → reCAPTCHA → Đăng nhập. [Giả định theo thứ tự DOM]

---

## 5. Luồng nghiệp vụ (Use Case)

**UC-LOGIN-01: Đăng nhập bằng Email/Mật khẩu**

| Bước | Tác nhân | Hành động |
|---|---|---|
| 1 | Guest | Mở trang `/login` |
| 2 | Hệ thống | Hiển thị form đăng nhập |
| 3 | Guest | Nhập Email, Mật khẩu |
| 4 | Guest | (Tuỳ chọn) Tick "Ghi nhớ đăng nhập" |
| 5 | Guest | Tick reCAPTCHA |
| 6 | Guest | Bấm "Đăng nhập" |
| 7 | Hệ thống | Validate dữ liệu phía client (HTML5) |
| 8 | Hệ thống | Gửi POST `/custom-login` → kiểm tra CSRF token, reCAPTCHA, thông tin đăng nhập |
| 9 | Hệ thống | Tạo phiên đăng nhập, chuyển tới trang đích |

**Luồng thay thế / ngoại lệ:**
- **7a.** Trường bắt buộc trống hoặc email sai định dạng → trình duyệt hiện tooltip lỗi, không gửi request.
- **8a.** reCAPTCHA chưa xác minh hoặc không hợp lệ → quay lại trang Login kèm thông báo lỗi.
- **8b.** Sai email/mật khẩu → quay lại trang Login kèm thông báo lỗi (FR-07).
- **8c.** CSRF token hết hạn (để trang mở quá lâu) → lỗi 419 "Page Expired" hoặc tự làm mới trang. [Giả định – nền tảng có dấu hiệu dùng Laravel do có trường `_token`]

---

## 6. Yêu cầu phi chức năng

| Mã | Loại | Yêu cầu | Nguồn |
|---|---|---|---|
| NFR-01 | Bảo mật | Toàn bộ trang và request dùng HTTPS | [Quan sát] |
| NFR-02 | Bảo mật | Form có CSRF token | [Quan sát] |
| NFR-03 | Bảo mật | Có reCAPTCHA chống brute-force/bot | [Quan sát] |
| NFR-04 | Bảo mật | Mật khẩu được che khi nhập và không xuất hiện trên URL | [Quan sát] (method POST) |
| NFR-05 | Bảo mật | Giới hạn số lần đăng nhập sai (rate limiting / khoá tạm thời) | [Giả định] |
| NFR-06 | Bảo mật | Thông báo lỗi không tiết lộ email có tồn tại hay không | [Giả định] |
| NFR-07 | Hiệu năng | Trang Login tải xong trong ≤ 3 giây, phản hồi đăng nhập trong ≤ 2 giây (mạng ổn định) | [Giả định] |
| NFR-08 | Khả dụng | Giao diện responsive trên desktop / tablet / mobile | [Giả định] |
| NFR-09 | Khả dụng | Toàn bộ nhãn và thông báo bằng Tiếng Việt | [Quan sát] |
| NFR-10 | Tương thích | Hoạt động trên các bản mới nhất của Chrome, Edge, Firefox, Safari | [Giả định] |
| NFR-11 | Truy cập | Nhãn "Email" và "Mật khẩu" gắn đúng với ô nhập (accessibility) | [Quan sát] |

---

## 7. Tiêu chí chấp nhận (Acceptance Criteria)

- **AC-01:** Với email/mật khẩu hợp lệ và reCAPTCHA đã xác minh, user đăng nhập thành công và được chuyển hướng khỏi trang `/login`.
- **AC-02:** Với email hoặc mật khẩu sai, user ở lại trang Login và thấy thông báo lỗi.
- **AC-03:** Không thể submit khi Email hoặc Mật khẩu trống.
- **AC-04:** Không thể submit khi Email sai định dạng.
- **AC-05:** Không thể đăng nhập khi chưa xác minh reCAPTCHA.
- **AC-06:** Icon con mắt chuyển đổi được giữa chế độ ẩn và hiện mật khẩu.
- **AC-07:** Các link Quên mật khẩu, Đăng ký, Về trang chủ, Google, GitHub điều hướng đúng URL.
- **AC-08:** Tick "Ghi nhớ đăng nhập" giúp duy trì phiên sau khi khởi động lại trình duyệt.

---

## 8. Ma trận truy vết (Traceability)

Liên kết với file test case hiện có `requirements/login_test_case.xlsx`:

| Test Case | Mô tả | Requirement |
|---|---|---|
| TC01 | Đăng nhập thành công | FR-05, FR-06, AC-01 |
| TC02 | Đăng nhập thất bại | FR-07, AC-02 |
| *(đề xuất bổ sung)* | Email/Mật khẩu trống | FR-02.1, FR-03.1, AC-03 |
| *(đề xuất bổ sung)* | Email sai định dạng | FR-02.2, AC-04 |
| *(đề xuất bổ sung)* | Chưa tick reCAPTCHA | FR-05.2, AC-05 |
| *(đề xuất bổ sung)* | Ẩn/hiện mật khẩu | FR-04, AC-06 |
| *(đề xuất bổ sung)* | Các link điều hướng | FR-09, AC-07 |
| *(đề xuất bổ sung)* | Ghi nhớ đăng nhập | FR-08, AC-08 |
| *(đề xuất bổ sung)* | Truy cập `/login` khi đã đăng nhập | FR-10 |

---

## 9. Câu hỏi mở cần xác nhận với PO/Dev

1. Nội dung **chính xác** của các thông báo lỗi: sai thông tin đăng nhập, thiếu reCAPTCHA, tài khoản bị khoá?
2. Trang đích sau khi đăng nhập thành công là trang nào?
3. Có giới hạn số lần đăng nhập sai không? Nếu có, là bao nhiêu lần và khoá trong bao lâu?
4. Mật khẩu có độ dài tối thiểu/tối đa không? Phía client hiện chưa có ràng buộc.
5. Thời gian sống của session và của cookie "Ghi nhớ đăng nhập" là bao lâu?
6. Tài khoản đăng ký qua Google/GitHub (không có mật khẩu) đăng nhập bằng form Email/Mật khẩu thì hệ thống xử lý thế nào?
7. Có trạng thái "chưa xác thực email" hoặc "bị khoá" cho tài khoản không?
