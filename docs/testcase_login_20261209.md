# Test Cases – Module Login (https://anhtester.com/)

## Giả định (cần xác nhận với BA/PO)
- Thời gian khóa account, và cách mở khóa (tự động hay qua Admin/Email), chưa được nêu trong requirement.
- Nội dung message lỗi bên dưới là dự kiến. Cần đối chiếu với message thực tế trên UI hoặc SRS.
- Password < 8 ký tự bị validate ở phía client, nên không được tính vào 5 lần sai.
- Bộ đếm sai được reset khi đăng nhập thành công.
- Dữ liệu dùng chung:
  - `VALID_EMAIL` = `user01@example.com`
  - `VALID_PWD` = `Test@1234`
  - `LOCK_EMAIL` = `lock01@example.com`, account riêng để test khóa.

| ID | Test Scenario | Test Steps | Test Data | Expected Result | Priority |
|---|---|---|---|---|---|
| **A. Happy path** | | | | | |
| TC_LOGIN_001 | Đăng nhập thành công với Email và Password hợp lệ | 1. Mở trang Login<br>2. Nhập Email<br>3. Nhập Password<br>4. Click "Đăng nhập" | Email: `user01@example.com`<br>Pwd: `Test@1234` | Đăng nhập thành công, chuyển đến trang chủ/dashboard, hiển thị thông tin user đã đăng nhập | High |
| TC_LOGIN_002 | Đăng nhập bằng phím Enter | 1. Nhập Email và Password hợp lệ<br>2. Nhấn Enter tại ô Password | Như TC_LOGIN_001 | Đăng nhập thành công, giống khi click nút | Medium |
| TC_LOGIN_003 | Email hợp lệ viết hoa/thường khác nhau | 1. Nhập Email viết hoa một phần<br>2. Nhập Password đúng<br>3. Click "Đăng nhập" | Email: `User01@Example.com`<br>Pwd: `Test@1234` | Đăng nhập thành công (email không phân biệt hoa/thường) | Medium |
| TC_LOGIN_004 | Email có khoảng trắng đầu/cuối | 1. Nhập Email có space đầu và cuối<br>2. Nhập Password đúng<br>3. Click "Đăng nhập" | Email: `" user01@example.com "`<br>Pwd: `Test@1234` | Hệ thống tự trim và đăng nhập thành công, hoặc báo lỗi format rõ ràng (thống nhất theo SRS) | Low |
| TC_LOGIN_005 | Password đúng 8 ký tự (biên dưới hợp lệ) | 1. Nhập Email đúng<br>2. Nhập Password đúng 8 ký tự là mật khẩu thật của account<br>3. Click "Đăng nhập" | Email: `user8@example.com`<br>Pwd: `Abcd@123` | Đăng nhập thành công | High |
| TC_LOGIN_006 | Hiển thị/ẩn Password (icon con mắt) | 1. Nhập Password<br>2. Click icon "hiện mật khẩu"<br>3. Click lại icon | Pwd: `Test@1234` | Mặc định Password bị che (••••). Click lần 1 hiển thị plain text, click lần 2 che lại | Low |
| TC_LOGIN_007 | Đăng nhập thành công sau 4 lần sai (chưa bị khóa) | 1. Đăng nhập sai Password 4 lần liên tiếp<br>2. Đăng nhập lại với Password đúng | Email: `user01@example.com`<br>Sai: `Wrong@1234` x4<br>Đúng: `Test@1234` | 4 lần sai hiển thị message lỗi. Lần 5 (đúng) đăng nhập thành công, account không bị khóa | High |
| TC_LOGIN_008 | Bộ đếm sai được reset sau khi đăng nhập thành công | 1. Sai 3 lần<br>2. Đăng nhập đúng, rồi Logout<br>3. Sai tiếp 4 lần<br>4. Đăng nhập đúng | Email: `user01@example.com` | Ở bước 4 account vẫn đăng nhập được (counter đã reset về 0, không cộng dồn thành 7) | Medium |
| **B. Negative: Email** | | | | | |
| TC_LOGIN_009 | Để trống Email | 1. Để trống Email<br>2. Nhập Password hợp lệ<br>3. Click "Đăng nhập" | Email: (trống)<br>Pwd: `Test@1234` | Không đăng nhập. Hiển thị lỗi tại field Email: "Vui lòng nhập Email" | High |
| TC_LOGIN_010 | Email thiếu ký tự @ | 1. Nhập Email thiếu @<br>2. Nhập Password<br>3. Click "Đăng nhập" | Email: `user01example.com`<br>Pwd: `Test@1234` | Hiển thị lỗi: "Email không đúng định dạng", không gọi login | High |
| TC_LOGIN_011 | Email thiếu domain | Như trên | Email: `user01@`<br>Pwd: `Test@1234` | Lỗi: "Email không đúng định dạng" | High |
| TC_LOGIN_012 | Email thiếu phần tên (local part) | Như trên | Email: `@example.com` | Lỗi: "Email không đúng định dạng" | Medium |
| TC_LOGIN_013 | Email thiếu đuôi domain (TLD) | Như trên | Email: `user01@example` | Lỗi: "Email không đúng định dạng" | Medium |
| TC_LOGIN_014 | Email có 2 ký tự @ | Như trên | Email: `user@@example.com` | Lỗi: "Email không đúng định dạng" | Medium |
| TC_LOGIN_015 | Email chứa khoảng trắng ở giữa | Như trên | Email: `user 01@example.com` | Lỗi: "Email không đúng định dạng" | Medium |
| TC_LOGIN_016 | Email chứa ký tự đặc biệt không hợp lệ | Như trên | Email: `user#!$%@example.com` | Lỗi: "Email không đúng định dạng" | Low |
| TC_LOGIN_017 | Email hợp lệ format nhưng chưa đăng ký | 1. Nhập Email không tồn tại<br>2. Nhập Password hợp lệ<br>3. Click "Đăng nhập" | Email: `notexist@example.com`<br>Pwd: `Test@1234` | Không đăng nhập. Hiển thị: "Email hoặc mật khẩu không đúng" (không tiết lộ email có tồn tại hay không) | High |
| **C. Negative: Password** | | | | | |
| TC_LOGIN_018 | Để trống Password | 1. Nhập Email hợp lệ<br>2. Để trống Password<br>3. Click "Đăng nhập" | Email: `user01@example.com`<br>Pwd: (trống) | Lỗi tại field Password: "Vui lòng nhập mật khẩu" | High |
| TC_LOGIN_019 | Password 7 ký tự (biên dưới − 1) | 1. Nhập Email hợp lệ<br>2. Nhập Password 7 ký tự<br>3. Click "Đăng nhập" | Email: `user01@example.com`<br>Pwd: `Abc@123` | Lỗi: "Mật khẩu tối thiểu 8 ký tự". Không đăng nhập và không tính vào số lần sai | High |
| TC_LOGIN_020 | Password 1 ký tự | Như trên | Pwd: `a` | Lỗi: "Mật khẩu tối thiểu 8 ký tự" | Medium |
| TC_LOGIN_021 | Password sai (đủ 8 ký tự, đúng format) | 1. Nhập Email đúng<br>2. Nhập Password sai<br>3. Click "Đăng nhập" | Email: `user01@example.com`<br>Pwd: `Wrong@1234` | Không đăng nhập. Hiển thị: "Email hoặc mật khẩu không đúng" | High |
| TC_LOGIN_022 | Password đúng nhưng sai hoa/thường | 1. Nhập Email đúng<br>2. Nhập Password đổi hoa/thường<br>3. Click "Đăng nhập" | Email: `user01@example.com`<br>Pwd: `test@1234` | Đăng nhập thất bại (Password phân biệt hoa/thường), hiển thị message lỗi | High |
| TC_LOGIN_023 | Password chỉ gồm khoảng trắng (8 space) | Nhập Email đúng, Password toàn space, click "Đăng nhập" | Pwd: `"        "` | Không đăng nhập. Hiển thị lỗi (trống/không hợp lệ/sai mật khẩu) | Medium |
| TC_LOGIN_024 | Để trống cả Email và Password | Không nhập gì, click "Đăng nhập" | Email: (trống)<br>Pwd: (trống) | Hiển thị lỗi ở cả 2 field: "Vui lòng nhập Email" và "Vui lòng nhập mật khẩu" | High |
| **D. Khóa account (sai 5 lần)** | | | | | |
| TC_LOGIN_025 | Sai Password lần thứ 5 liên tiếp, account bị khóa | 1. Đăng nhập sai 5 lần liên tiếp với cùng Email | Email: `lock01@example.com`<br>Pwd: `Wrong@1234` x5 | Lần 1–4: message sai thông tin. Lần 5: account bị khóa, hiển thị: "Tài khoản đã bị khóa do nhập sai quá 5 lần" | High |
| TC_LOGIN_026 | Account bị khóa vẫn không đăng nhập được dù nhập đúng Password | 1. Thực hiện TC_LOGIN_025<br>2. Đăng nhập lại với Password đúng | Email: `lock01@example.com`<br>Pwd: `Test@1234` | Không đăng nhập. Hiển thị message tài khoản đang bị khóa | High |
| TC_LOGIN_027 | Hiển thị cảnh báo số lần còn lại (nếu hệ thống có) | 1. Sai lần 3 và lần 4<br>2. Quan sát message | Email: `lock02@example.com` | Message lỗi nhất quán và đúng. Nếu có cảnh báo "Còn X lần thử" thì X chính xác | Low |
| TC_LOGIN_028 | Khóa có hiệu lực trên trình duyệt/thiết bị khác | 1. Khóa account ở Chrome<br>2. Mở Firefox/Incognito, đăng nhập đúng | Email: `lock01@example.com`<br>Pwd: `Test@1234` | Vẫn bị khóa (trạng thái khóa lưu ở server, không phải ở client) | High |
| TC_LOGIN_029 | Sai Password 4 lần rồi đóng trình duyệt, mở lại sai tiếp lần thứ 5 | 1. Sai 4 lần<br>2. Đóng/mở lại browser<br>3. Sai thêm 1 lần | Email: `lock03@example.com` | Bộ đếm được lưu phía server: account bị khóa ở lần sai thứ 5 | Medium |
| TC_LOGIN_030 | Sai Email nhiều lần (email không tồn tại) không gây khóa account nào | 1. Nhập Email không tồn tại + Password sai 6 lần | Email: `notexist@example.com` | Luôn báo sai thông tin, không báo "bị khóa". Không ảnh hưởng account khác | Medium |
| TC_LOGIN_031 | Lần sai 1–4 không khóa, lần đăng nhập đúng ngay sau lần sai thứ 5 vẫn bị chặn | 1. Sai 5 lần<br>2. Đăng nhập Password đúng ngay lập tức | Email: `lock04@example.com` | Bị chặn do account đã khóa. Không có trường hợp "lần 5 sai nhưng chưa khóa" | High |
| TC_LOGIN_032 | Account được mở khóa theo cơ chế quy định (hết thời gian khóa/Admin mở/reset password) | 1. Khóa account<br>2. Thực hiện cơ chế mở khóa theo SRS<br>3. Đăng nhập đúng | Email: `lock01@example.com`<br>Pwd: `Test@1234` | Đăng nhập thành công, bộ đếm sai về 0 (**chờ BA xác nhận cơ chế**) | Medium |
| **E. Edge case** | | | | | |
| TC_LOGIN_033 | Email rất dài (> 254 ký tự) | Nhập Email dài hơn 254 ký tự, Password hợp lệ, click "Đăng nhập" | Email: 255+ ký tự dạng `aaaa…@example.com` | Hệ thống báo lỗi format/độ dài, không crash, không lỗi 500 | Medium |
| TC_LOGIN_034 | Password rất dài (vd 256–1000 ký tự) | Nhập Email đúng, Password 1000 ký tự, click "Đăng nhập" | Pwd: `A`*1000 | Hệ thống xử lý bình thường (báo sai hoặc giới hạn độ dài), không treo/lỗi 500 | Low |
| TC_LOGIN_035 | Password chứa ký tự Unicode/emoji | Nhập Email đúng, Password chứa emoji/tiếng Việt, click "Đăng nhập" | Pwd: `Mật😀khẩu1` | Không crash. Nếu không khớp thì báo sai thông tin | Low |
| TC_LOGIN_036 | SQL Injection tại ô Email | Nhập chuỗi SQLi vào Email, click "Đăng nhập" | Email: `' OR '1'='1`<br>Pwd: `Test@1234` | Không đăng nhập. Báo lỗi format Email, không lộ lỗi SQL/stacktrace | High |
| TC_LOGIN_037 | SQL Injection tại ô Password | Nhập Email đúng, Password là chuỗi SQLi | Pwd: `' OR 1=1 --` | Không đăng nhập, báo sai thông tin, không lộ lỗi hệ thống | High |
| TC_LOGIN_038 | XSS tại ô Email | Nhập script vào Email, click "Đăng nhập" | Email: `<script>alert(1)</script>@a.com` | Script không được thực thi. Input được escape hoặc báo lỗi format | High |
| TC_LOGIN_039 | Double-click / click liên tiếp nút "Đăng nhập" | Nhập thông tin hợp lệ và click nút 2–3 lần nhanh | Như TC_LOGIN_001 | Chỉ gửi 1 request, đăng nhập 1 lần, không lỗi. Với Password sai chỉ tính 1 lần sai | Medium |
| TC_LOGIN_040 | Copy/paste Password từ clipboard | Dán Password (có thể có khoảng trắng thừa) vào ô Password | Pwd: `Test@1234 ` (có space cuối) | Hành vi nhất quán theo SRS (trim hoặc coi là sai mật khẩu). Không crash | Low |
| TC_LOGIN_041 | Mất kết nối mạng khi đăng nhập | 1. Nhập thông tin hợp lệ<br>2. Ngắt mạng<br>3. Click "Đăng nhập" | Như TC_LOGIN_001 | Hiển thị lỗi kết nối thân thiện, không treo vô hạn. Không tính vào số lần sai | Medium |
| TC_LOGIN_042 | Nhấn Back sau khi đăng nhập thành công | 1. Đăng nhập thành công<br>2. Nhấn Back trên trình duyệt | Như TC_LOGIN_001 | Không quay lại form login với dữ liệu cũ. User vẫn ở trạng thái đã đăng nhập hoặc được redirect hợp lý | Low |
| TC_LOGIN_043 | Truy cập trang yêu cầu đăng nhập khi chưa login | Mở trực tiếp URL trang cần đăng nhập khi chưa login | URL trang profile/khóa học | Redirect về trang Login | Medium |
| TC_LOGIN_044 | Session sau logout | 1. Đăng nhập<br>2. Logout<br>3. Nhấn Back/mở lại URL trang bảo mật | Như TC_LOGIN_001 | Phiên bị hủy, yêu cầu đăng nhập lại | Medium |
| **F. UI/UX & tương thích** | | | | | |
| TC_LOGIN_045 | Kiểm tra giao diện form Login | Mở trang Login, quan sát | — | Có đủ field Email, Password, nút Đăng nhập. Label, placeholder, căn chỉnh đúng, Password được che | Low |
| TC_LOGIN_046 | Message lỗi biến mất khi sửa dữ liệu | 1. Gây lỗi (vd Email sai format)<br>2. Sửa thành Email đúng | Email: `abc` → `user01@example.com` | Message lỗi của field đó biến mất khi nhập đúng | Low |
| TC_LOGIN_047 | Tab order giữa các field | Nhấn Tab từ ô Email | — | Thứ tự focus theo SRS FR-11: Email → Mật khẩu → Hiện mật khẩu → Ghi nhớ → Quên mật khẩu → reCAPTCHA → Đăng nhập | Low |
| TC_LOGIN_048 | Tương thích trình duyệt/responsive | Thực hiện TC_LOGIN_001 trên Chrome, Firefox, Edge, Safari và mobile (375px) | Như TC_LOGIN_001 | Đăng nhập thành công, giao diện hiển thị đúng, không vỡ layout | Medium |

## Thống kê
- **Tổng:** 48 test case.
- **Happy path:** 8.
- **Negative:** Email 9, Password 7, Khóa account 8.
- **Edge/Security:** 12.
- **UI/Compat:** 4.
- **Priority:** High 19, Medium 18, Low 11.

## Câu hỏi cần làm rõ với BA
1. Account bị khóa trong bao lâu, và mở khóa bằng cách nào?
2. Lỗi sai Password có được hiển thị chung chung ("Email hoặc mật khẩu không đúng") hay tách riêng?
3. Password < 8 ký tự có tính vào 5 lần sai không?
4. Giới hạn độ dài tối đa của Email và Password là bao nhiêu?
5. Password có yêu cầu độ phức tạp (chữ hoa, số, ký tự đặc biệt) không?

---

# Ma trận truy vết (Traceability Matrix)

**Nguồn requirement:** UR-01 → UR-04 là 4 rule trong yêu cầu ban đầu (email đúng format, password ≥ 8 ký tự, sai 5 lần thì khóa, message lỗi tương ứng). FR, NFR, AC và UC lấy từ [SRS_Login.md](SRS_Login.md).

| Requirement | Test Case | Độ phủ |
|---|---|---|
| UR-01 Email đúng format; FR-02.2; AC-04 | TC_LOGIN_010 – 016, 033 | Covered |
| UR-02 Password ≥ 8 ký tự | TC_LOGIN_005, 019, 020, 023 | Covered |
| UR-03 Khóa sau 5 lần sai; NFR-05 | TC_LOGIN_007, 008, 025 – 032, 039 | Covered |
| UR-04 Message lỗi tương ứng | TC_LOGIN_009, 017, 018, 021, 024, 025, 027, 046 | Covered |
| FR-01 Hiển thị trang Login | TC_LOGIN_045 | Partial |
| FR-02.1, FR-03.1; AC-03 Trường bắt buộc | TC_LOGIN_009, 018, 024 | Covered |
| FR-02.3 Trim email; FR-02.4 Email không phân biệt hoa/thường | TC_LOGIN_004, 003 | Covered |
| FR-03.2 Password phân biệt hoa/thường; FR-03.3 không trim | TC_LOGIN_022, 023, 040 | Covered |
| FR-04 Ẩn/hiện mật khẩu; AC-06 | TC_LOGIN_006 | Covered |
| FR-05 reCAPTCHA; NFR-03; AC-05 | TC_LOGIN_001 (chỉ là điều kiện tiên quyết) | **Gap** |
| FR-06 Đăng nhập thành công; AC-01 | TC_LOGIN_001, 002, 005, 007, 042 | Covered |
| FR-07.1 – 07.3 Đăng nhập thất bại; AC-02; NFR-06 | TC_LOGIN_017, 021, 030 | Covered |
| FR-07.4 Sau thất bại: giữ Email, xóa Mật khẩu, reset reCAPTCHA | – | **Gap** |
| FR-07.5 Tài khoản bị khóa / chưa kích hoạt | TC_LOGIN_025, 026, 032 (thiếu "chưa kích hoạt") | Partial |
| FR-08 Ghi nhớ đăng nhập; AC-08 | – | **Gap** |
| FR-09 Điều hướng; AC-07 | – | **Gap** |
| FR-10 Truy cập `/login` khi đã đăng nhập | TC_LOGIN_042 (mới kiểm tra nút Back) | Partial |
| FR-11 Phím Enter, thứ tự Tab | TC_LOGIN_002, 047 | Covered |
| NFR-08 Responsive; NFR-10 Tương thích trình duyệt | TC_LOGIN_048 | Covered |
| NFR-11 Accessibility | TC_LOGIN_045 | Partial |
| NFR-01 HTTPS; NFR-02 CSRF; NFR-04 Password không lên URL; UC-LOGIN-01 (8c) CSRF hết hạn | – | **Gap** |
| NFR-07 Hiệu năng; NFR-09 Tiếng Việt | – | **Gap** |
| *Ngoài SRS:* bảo mật (injection, XSS), lỗi kết nối, kiểm soát truy cập, phiên | TC_LOGIN_036 – 038, 041, 043, 044 | – |

**Độ phủ (46 requirement):** Covered 26 · Partial 5 · Gap 15.

**Lưu ý**
- Requirement ban đầu không nhắc reCAPTCHA, nhưng SRS có reCAPTCHA v2 trên form. Mọi case đăng nhập phải tick reCAPTCHA trước.
- UR-02 và UR-03 chưa được SRS xác nhận (câu hỏi mở số 3 và 4), nên các case liên quan chỉ có hiệu lực sau khi PO/Dev xác nhận.
- Các Gap có thể lấp bằng TC_LOGIN_049 – 060 (reCAPTCHA, Ghi nhớ đăng nhập, điều hướng, CSRF/HTTPS, hiệu năng, Tiếng Việt, tài khoản chưa kích hoạt). Chưa viết chi tiết.
