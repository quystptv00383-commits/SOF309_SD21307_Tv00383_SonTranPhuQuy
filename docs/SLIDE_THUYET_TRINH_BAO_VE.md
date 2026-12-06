# 🎤 NỘI DUNG SLIDE THUYẾT TRÌNH BẢO VỆ ASSIGNMENT (SOF309)
> **Sinh viên thực hiện:** Sơn Trần Phú Quý | **MSSV:** Tv00383 | **Lớp:** SD21307  
> **Giảng viên hướng dẫn:** ThS. Trần Quang Bình  
> **Đề tài:** Kiểm thử Tự động cùng AI cho Hệ thống Quản lý & Bán hàng Trà Sữa (**Tea POS**)  

---

## 📌 SLIDE 1: THÔNG TIN SINH VIÊN & ĐỀ TÀI WEB
* **Môn học:** SOF309 — Kiểm thử nâng cao cùng AI (FPT Polytechnic)
* **Sinh viên:** Sơn Trần Phú Quý (`Tv00383` - Lớp `SD21307`)
* **Hệ thống Web cá nhân:** **TEA POS Enterprise & Customer Portal O2O**
  * Công nghệ: Java 17, Jakarta Servlet/JSP, Tomcat 11, SQL Server (HikariCP), SePay Webhook.
  * Quy mô: 120 file mã nguồn Java, 19 bảng CSDL, 13 phân hệ nghiệp vụ.
* **Tiến độ Learning Path:** **100% Hoàn thành (9/9 học phần)** (`learning-path.png`).

---

## 📌 SLIDE 2: KIẾN TRÚC KIỂM THỬ TOÀN DIỆN
```text
[1. Đặc tả & Thiết kế AI RAG]  -->  SPECIFICATIONS.md, TEST_PLAN.md, 80 TEST_CASES.md
[2. Unit Test Controller (Y3)] -->  JUnit 5 (@ParameterizedTest, assertThrows, @Timeout 3s)
[3. UI Automation POM (Y4)]    -->  Selenium 4 + BasePage (WebDriverWait 3s) + WebDriverFactory
[4. TestNG Framework (Y4-P2)]  -->  testng.xml (Groups: smoke/regression, @DataProvider, ITestListener)
[5. CI/CD Automation (Y5)]     -->  GitHub Actions (.github/workflows/test.yml) + Artifacts
[6. Minh chứng AI (Y6)]        -->  Đầy đủ 6 nhật ký AI (docs/ai-logs/01 -> 06)
```

---

## 📌 SLIDE 3: KẾ HOẠCH KIỂM THỬ & BỘ 80 TEST CASES (Y2)
* Áp dụng kỹ thuật **Phân vùng tương đương** và **Phân tích giá trị biên** với AI RAG.
* Bao phủ 13 phân hệ nghiệp vụ Tea POS (Auth, Menu Sản phẩm, Topping, Voucher, Giỏ hàng, Quầy POS, SePay).
* Tổng hợp kết quả: **78 / 80 Test Cases PASS (97.5%)**, phát hiện 2 điểm cần cải thiện (ràng buộc xóa mềm `SP` và khóa tài khoản).

---

## 📌 SLIDE 4: UNIT TEST CONTROLLER VỚI JUNIT 5 (Y3)
* **Dữ liệu thực tế Tea POS** (không dùng dữ liệu mẫu): Trà sữa Oolong Sữa Dừa, Trà Đào Cam Sả, Voucher `GIAM15K`, `TEA20` (giảm 20% trần 30k).
* **3 Test Class chính (`mvn test`):**
  1. `ProductControllerTest`: **13/13 PASS** (CRUD món nước, `@CsvSource` biên giá $\le 0$, tên rỗng, `@Timeout(3s)`).
  2. `VoucherControllerTest`: **10/10 PASS** (Chặn trần giảm giá, đơn tối thiểu, voucher hết hạn).
  3. `SampleControllerTest`: **11/11 PASS** (Xác thực Admin/Thu ngân, mật khẩu sai/trống).
* **Tổng kết Unit Test Controller:** **34 / 34 PASS (100%)**.

---

## 📌 SLIDE 5: SELENIUM POM & TESTNG DATA-DRIVEN (Y4)
* **Page Object Model (POM):** Tách biệt hoàn toàn Locator (`BasePage`, `LoginPage`, `ProductPage`) khỏi kịch bản test; áp dụng `WebDriverWait(3s)` thay thế `Thread.sleep()`.
* **TestNG Nâng cao (`testng.xml`):**
  * **Groups:** Phân tách `smoke` (4 ca then chốt) và `regression` (8 ca mở rộng).
  * **Data-Driven (`@DataProvider`):** Tự động test lặp 6 bộ tài khoản (`admin`, `staff`, sai mật khẩu, trống user/pass).
  * **`dependsOnMethods`:** Luồng kiểm tra nút xóa phụ thuộc vào luồng mở form thêm sản phẩm.
  * **`ITestListener` (`TestListener.java`):** Tự động chụp ảnh màn hình lưu vào `screenshots/` khi có lỗi.
* **Kết quả chạy thực tế trên Tomcat `/teapos`:** **12 / 12 PASS (100%)**.

---

## 📌 SLIDE 6: CI/CD GITHUB ACTIONS & AI CODE REVIEW (Y5 & Y6)
* **GitHub Actions (`.github/workflows/test.yml`):** Tự động chạy mỗi khi `push` lên `main`/`master`, biên dịch toàn bộ code + chạy 34 Controller Unit Tests, upload báo cáo `test-execution-results`.
* **Refactor Clean Code (`WebDriverFactory.java`):** Loại bỏ trùng lặp khởi tạo `ChromeDriver` ở 3 file UI Test.

---

## 📌 SLIDE 7: TRẢ LỜI VẤN ĐÁP DỰ KIẾN (Q&A)
1. **Cách phân tích giá trị biên trong Test Case:**
   * Với giá món nước: kiểm tra giá âm (`-15000`), giá bằng `0`, và giá dương hợp lệ (`35000`) qua `@ParameterizedTest` + `@CsvSource`.
   * Với Voucher `TEA20` (giảm 20%, tối đa 30k, đơn tối thiểu 50k): kiểm tra dưới ngưỡng (`35k` $\rightarrow$ ném lỗi), trong ngưỡng (`60k`, `100k`), và vượt trần (`150k`, `250k` $\rightarrow$ chặn trần đúng `30k`).
2. **Cấu trúc POM và cách tổ chức Locator:**
   * `BasePage` chứa `WebDriverWait(3s)` và các hàm thao tác DOM chung (`click`, `type`, `isElementDisplayed`).
   * `LoginPage`, `ProductPage` kế thừa `BasePage`, đóng gói toàn bộ `By` locator ở dạng `private final` và chỉ expose các hàm hành động nghiệp vụ.
3. **Điểm AI từng làm sai mà sinh viên đã tự tay chỉnh sửa:**
   * AI ban đầu tạo test dùng URL `/login` thay vì `/teapos/login` và mật khẩu `123456` thay vì `12345678` (salted SHA-256) khiến test không đăng nhập được.
   * AI viết ký tự `&` trực tiếp trong `testng.xml` gây lỗi `SAXParseException`.
   * AI dùng `@BeforeClass` cho `ProductTestNGTest` gây lỗi `NoSuchSessionException` khi chạy đa suite; sinh viên đã tự sửa sang `@BeforeMethod` + `WebDriverFactory`.