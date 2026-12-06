# 🍵 SOF309: KIỂM THỬ NÂNG CAO CÙNG AI
> **Master Template Assignment dành cho Sinh viên FPT Polytechnic**  
> Giảng viên hướng dẫn: **ThS. Trần Quang Bình (binhtq7 - Thầy Mười Giáo)**  
> 📖 [Xem Cẩm nang hướng dẫn chi tiết từng tuần (Tuần 1 đến Tuần 6)](./docs/HUONG_DAN_CHI_TIET_6_TUAN.md)

---

### 🏆 THÔNG TIN SINH VIÊN & HỌC PHẦN

| Thuộc tính | Chi tiết thông tin |
|:---|:---|
| 🏫 **Cơ sở đào tạo** | **FPT Polytechnic** |
| 📚 **Môn học** | **SOF309** — Kiểm Thử Nâng Cao Cùng AI |
| 👨‍🏫 **Giảng viên hướng dẫn** | **ThS. Trần Quang Bình** |
| 👨‍🎓 **Sinh viên thực hiện** | **Sơn Trần Phú Quý** |
| 🆔 **Mã số sinh viên (MSSV)** | **Tv00383** |
| 🏷️ **Lớp chuyên ngành** | **SD21307** |
| 🍵 **Tên dự án Web** | **TEA POS Enterprise & Portal O2O Click & Collect System** |
| 🌐 **URL chạy local (Y1)** | `http://localhost:8080/TEA_POS_PROJECT_war/home` (Tomcat 11 — ✅ **200 OK**) |
| 🔗 **Link GitHub Repo** | [https://github.com/quystptv00383-commits/SOF309_SD21307_Tv00383_SonTranPhuQuy](https://github.com/quystptv00383-commits/SOF309_SD21307_Tv00383_SonTranPhuQuy) |

---

### 🎓 TIẾN ĐỘ HỌC TẬP LEARNING PATH (POLY - FA2026)
> 📚 **Khóa học:** Poly - SOF309 - Kiểm thử nâng cao cùng AI (Java) - FA2026  
> ⏱️ **Thời lượng:** 10 giờ 49 phút | **Biên tập viên:** Tạ Thị Hồng Trâm  
> 📊 **Tiến độ học tập:** **100% hoàn thành (9/9 học phần)** 🏆

![Tiến độ học tập Learning Path SOF309](learning-path.png)
*Minh chứng hoàn thành tiến độ học tập môn SOF309 - Kiểm thử nâng cao cùng AI trên nền tảng đào tạo trực tuyến.*

---

### ⚡ ĐIỀU HƯỚNG NHANH TÀI LIỆU (QUICK NAVIGATION)
* 📋 [Đặc tả nghiệp vụ hệ thống (docs/SPECIFICATIONS.md)](./docs/SPECIFICATIONS.md)
* 📊 [Kế hoạch kiểm thử tổng thể (docs/TEST_PLAN.md)](./docs/TEST_PLAN.md)
* 🧪 [Ma trận 80 Kịch bản kiểm thử (docs/TEST_CASES.md)](./docs/TEST_CASES.md)
* 🤖 [Minh chứng AI RAG sinh Test Plan & Case - Y2 (docs/ai-logs/01_test_design_ai.md)](./docs/ai-logs/01_test_design_ai.md)
* ⚡ [Minh chứng AI sinh JUnit 5 Unit Test - Y3 (docs/ai-logs/02_junit_script_ai.md)](./docs/ai-logs/02_junit_script_ai.md)
* 🎭 [Minh chứng AI TestNG POM & Data-Driven - Y4 (docs/ai-logs/03_selenium_pom_ai.md)](./docs/ai-logs/03_selenium_pom_ai.md)
* 🐛 [Minh chứng AI Debug Stack Trace thực tế - Y6 (docs/ai-logs/04_debug_logs_ai.md)](./docs/ai-logs/04_debug_logs_ai.md)
* ⚙️ [Minh chứng AI Cấu hình CI/CD GitHub Actions - Y5 (docs/ai-logs/05_github_actions_ai.md)](./docs/ai-logs/05_github_actions_ai.md)
* 🧹 [Minh chứng AI Code Review & Refactoring - Y6 (docs/ai-logs/06_code_review_ai.md)](./docs/ai-logs/06_code_review_ai.md)
* 🎤 [Nội dung Slide Thuyết trình & Vấn đáp Bảo vệ (docs/SLIDE_THUYET_TRINH_BAO_VE.md)](./docs/SLIDE_THUYET_TRINH_BAO_VE.md)
* 📖 [Cẩm nang hướng dẫn 6 tuần (docs/HUONG_DAN_CHI_TIET_6_TUAN.md)](./docs/HUONG_DAN_CHI_TIET_6_TUAN.md)

---

### 🟢 KẾT QUẢ NGHIỆM THU KIỂM THỬ ĐƠN VỊ JUNIT 5 (Y3 — 100% PASS)
> 🚀 **Môi trường thực thi:** Apache Maven 3.9 + Java 17 (JDK) + JUnit 5 (Jupiter Platform)  
> 🎯 **Trạng thái Build:** ✅ **BUILD SUCCESS** | **Tổng số ca kiểm thử:** **34 / 34 Tests PASS (100%)** | **Failures: 0, Errors: 0**  
> 🍵 **Dữ liệu kiểm thử:** Dữ liệu thực tế phân hệ Tea POS (Món nước, Voucher chiết khấu, Phân quyền xác thực)

| STT | Test Class | Phân hệ nghiệp vụ kiểm thử | Kỹ thuật JUnit 5 áp dụng | Số ca Test | Kết quả |
|:---:|:---|:---|:---|:---:|:---:|
| 1 | `ProductControllerTest` | Quản lý Thực đơn Món nước (Trà sữa Oolong, Trà Đào Cam Sả, Cà phê Muối, Trân châu) | `@Test`, `@DisplayName`, `@BeforeEach`, `@ParameterizedTest`, `@CsvSource`, `assertThrows`, `@Timeout` | **13** | **13/13 PASS** ✅ |
| 2 | `VoucherControllerTest` | Quản lý Voucher & Khuyến mãi (Giảm tiền 15k, giảm 20% max 30k, chặn trần, đơn tối thiểu) | `@Test`, `@DisplayName`, `@BeforeEach`, `@ParameterizedTest`, `@CsvSource`, `assertThrows`, `@Timeout` | **10** | **10/10 PASS** ✅ |
| 3 | `SampleControllerTest` | Xác thực & Phân quyền (Đăng nhập Admin/Thu ngân, kiểm tra mật khẩu rỗng/sai) | `@Test`, `@DisplayName`, `@ParameterizedTest`, `@CsvSource`, `@Timeout` | **11** | **11/11 PASS** ✅ |
| **Σ** | **Toàn bộ Unit Test Suite (Y3)** | **3 Phân hệ trọng tâm Tea POS** | **JUnit 5 Advanced Automation** | **34 Tests** | **100% PASS** 🏆 |

---

### 🎭 KẾT QUẢ NGHIỆM THU TESTNG AUTOMATION FRAMEWORK (Y4 — HOÀN THÀNH)
> 🚀 **Framework:** Selenium WebDriver 4.20 + TestNG 7.9.0 + Page Object Model (POM)  
> 📁 **Quản lý Suite:** File [testng.xml](./testng.xml) tại thư mục gốc dự án  
> 📸 **Chụp ảnh tự động khi lỗi:** [TestListener.java](./src/test/java/com/poly/sof309/ui/listeners/TestListener.java) tự động lưu ảnh vào thư mục `screenshots/`

| STT | Thành phần Framework | File nguồn / Class | Kỹ thuật TestNG & POM áp dụng | Vai trò & Mục tiêu |
|:---:|:---|:---|:---|:---|
| 1 | **Base Page Object** | `BasePage.java` | `WebDriverWait` (10s), xử lý bất đồng bộ DOM | Loại bỏ hoàn toàn `Thread.sleep()`, quản lý click/type an toàn |
| 2 | **Login Page Object** | `LoginPage.java` | Kế thừa BasePage, quản lý Locator form đăng nhập | Tương tác form đăng nhập Admin/Thu ngân Tea POS |
| 3 | **Product Page Object** | `ProductPage.java` | Kế thừa BasePage, quản lý Locator thực đơn đồ uống | Tìm kiếm, thêm món mới và xóa món nước |
| 4 | **TestNG Listener** | `TestListener.java` | `ITestListener`, `TakesScreenshot`, chụp ảnh lỗi | Bắt sự kiện fail lưu ảnh vào `screenshots/{testName}_{time}.png` |
| 5 | **Login Test Suite** | `LoginTestNGTest.java` | `@DataProvider(name = "loginAccounts")`, Groups `smoke`, `regression` | Data-Driven Testing đăng nhập hàng loạt bộ tài khoản |
| 6 | **Product Test Suite** | `ProductTestNGTest.java` | Groups `smoke`, `regression`, `dependsOnMethods` | Luồng xóa món chỉ chạy khi thêm món thành công |

---

## 📌 PHẦN I. SƠ ĐỒ LUỒNG THỰC HIỆN (TIMELINE FLOW)

```mermaid
flowchart LR
    A["1. Use this template\n(Tạo Repo cá nhân)"] --> B["2. Clone & Copy Web cũ\n(Dán vào src/main)"]
    B --> C["3. Đặc tả & Sinh Test Case\n(Docs & AI RAG - Y2)"]
    C --> D["4. Lập trình Test\n(JUnit Y3 & Selenium Y4)"]
    D --> E["5. CI/CD & AI Logs\n(Actions Y5 & Minh chứng Y6)"]
```

---

## 📅 PHẦN II. LỘ TRÌNH 6 TUẦN THỰC HIỆN ASSIGNMENT & CHECKLIST NỘP BÀI
> *Định hướng Assignment-Centric: Kế thừa toàn bộ kỹ thuật kiểm thử cốt lõi (Parameterized, Exception, Groups, DataProvider, Screenshot on Failure) vào dự án Web thực tế.*

| Tuần & Buổi gặp GV | Trọng tâm kỹ thuật thực hiện | Sản phẩm nghiệm thu trên GitHub | Hạn nộp Google Classroom |
| :---: | :--- | :--- | :--- |
| **Tuần 1**<br>*(02/11 - 08/11)*<br>**Gặp Buổi 1** | • Khởi tạo Repo từ Template của Thầy.<br>• Đưa Web cá nhân vào `src/main/` và chạy mượt local (**Xong Y1**).<br>• Điền đặc tả `SPECIFICATIONS.md`, nạp AI RAG sinh **Test Plan** & **Test Case** (**Xong Y2**). | • Repo chuẩn tên `SOF309_<LỚP>_<MSSV>_<TÊN>`.<br>• Web chạy được local (`localhost:8080`).<br>• File `TEST_PLAN.md` & `TEST_CASES.md`.<br>✅ **ĐÃ HOÀN THÀNH (Y1 & Y2)** | **Chủ Nhật (08/11)**<br>Nộp link Repo cá nhân. |
| **Tuần 2**<br>*(09/11 - 15/11)*<br>**Gặp Buổi 2** | • Viết Unit Test cho Controller trong `controllers/` (**Xong Y3**).<br>• **`@ParameterizedTest`** + `@CsvSource` kiểm tra biên Form.<br>• **`assertThrows()`** kiểm thử ngoại lệ bắt lỗi nghiệp vụ. | • Thư mục `src/test/java/.../controllers/`.<br>• Lệnh `mvn test` đạt 100% Pass (34/34 Tests).<br>• File `docs/ai-logs/02_junit_script_ai.md`.<br>✅ **ĐÃ HOÀN THÀNH (Y3)** | **Chủ Nhật (15/11)**<br>Nộp link commit Unit Test. |
| **Tuần 3**<br>*(16/11 - 22/11)*<br>**Gặp Buổi 3** | • Thiết kế khung **Selenium Page Object Model (POM)** (**Y4 - P1**).<br>• Xây dựng các Page Classes (`LoginPage`, `RegisterPage`, `ProductPage`).<br>• Sử dụng `WebDriverWait` xử lý bất đồng bộ, tương tác DOM. | • Thư mục `src/test/java/.../ui/pages/`.<br>• Kịch bản Selenium mở Chrome chạy mượt mà ở local.<br>✅ **ĐÃ HOÀN THÀNH (Y4 - P1)** | **Chủ Nhật (22/11)**<br>Nộp link commit Selenium POM. |
| **Tuần 4**<br>*(23/11 - 29/11)*<br>**Gặp Buổi 4** | • Nâng cấp **TestNG Framework** chuyên nghiệp (**Y4 - P2**).<br>• Gắn nhãn **`groups = "smoke"`** và ràng buộc `dependsOnMethods`.<br>• **`@DataProvider`** tự động test lặp nhiều tài khoản.<br>• **`ITestListener`** tự động chụp ảnh màn hình khi test fail. | • File cấu hình `testng.xml`.<br>• Thư mục `screenshots/` chứa ảnh lỗi.<br>• File `docs/ai-logs/03_selenium_pom_ai.md`.<br>✅ **ĐÃ HOÀN THÀNH (Y4 - P2)** | **Chủ Nhật (29/11)**<br>Nộp link commit TestNG & Data-Driven. |
| **Tuần 5**<br>*(30/11 - 06/12)*<br>**Gặp Buổi 5** | • Cấu hình CI/CD với **GitHub Actions** (`.github/workflows/test.yml`) (**Xong Y5**).<br>• Chạy test chế độ Chrome Headless trên Ubuntu.<br>• Upload báo cáo kiểm thử & ảnh chụp lỗi lên tab **Artifacts**.<br>• Đưa stack trace lỗi cho AI phân tích debug (Y6). | • Tab **Actions** trên GitHub sáng đèn **Xanh (Pass)**.<br>• Tải được file zip báo cáo trong Artifacts (`test-execution-results`).<br>• File `docs/ai-logs/04_debug_logs_ai.md` & `05_github_actions_ai.md`.<br>✅ **ĐÃ HOÀN THÀNH (Y5)** | **Chủ Nhật (06/12)**<br>Nộp link tab GitHub Actions báo Xanh. |
| **Tuần 6**<br>*(07/12)*<br>**Gặp Buổi 6 (Tổng kết)** | • Nhờ AI code review và tối ưu mã nguồn test (Y6).<br>• Rà soát đủ 6 file trong thư mục `docs/ai-logs/` để **đạt điểm A**.<br>• Chuẩn bị Slide thuyết trình bảo vệ & gói nộp `.zip`. | • Đầy đủ 6/6 file trong `docs/ai-logs/`.<br>• File `docs/SLIDE_THUYET_TRINH_BAO_VE.md` & gói `.zip`.<br>✅ **ĐÃ HOÀN THÀNH (Y6 — Sẵn sàng Bảo vệ)** | **Thứ 4 (09/12)**<br>Nộp file zip và Slide bảo vệ. |
| **Tuần 7**<br>*(11/12, 14/12, 16/12)* | **BẢO VỆ ASSIGNMENT CHÍNH THỨC TRƯỚC GIẢNG VIÊN** | • Thuyết trình Slide (3 phút).<br>• Demo test chạy tự động (3 phút).<br>• Vấn đáp trực tiếp với Giảng viên. | **Bảo vệ tại lớp** |

---

## 🚀 PHẦN III. HƯỚNG DẪN 5 BƯỚC TÍCH HỢP WEB CÓ SẴN VÀO REPO

### 🔹 Bước 1: Khởi tạo Repo cá nhân từ Template
1. Tại **góc trên bên phải màn hình** trang này, nhấn nút xanh **Use this template** $\rightarrow$ chọn **Create a new repository**.
2. Điền thông tin biểu mẫu theo quy chuẩn:
   * **Repository name:** `SOF309_<MÃ_LỚP>_<MSSV>_<HọVàTên>` *(Ví dụ: `SOF309_SD21307_Tv00383_SonTranPhuQuy`)*
   * **Visibility:** Chọn **Public** (Bắt buộc để Giảng viên truy cập chấm bài).
3. Nhấn nút xanh **Create repository** ở đáy biểu mẫu.

![Hình 1: Nhấn 'Use this template' ở góc trên bên phải](image-1.png)  
*Hình 1: Nhấn nút xanh 'Use this template' ở góc trên bên phải trang GitHub của Thầy.*

---

### 🔹 Bước 2: Clone về máy tính & Chạy thử
1. Tại trang Repo cá nhân vừa tạo, nhấn nút xanh **Code** $\rightarrow$ chọn tab **HTTPS** hoặc **SSH** $\rightarrow$ bấm biểu tượng sao chép URL.

![Hình 2: Chọn tài khoản và đặt tên Repository chuẩn](image-2.png)  
*Hình 2: Chọn tài khoản cá nhân và đặt tên Repository đúng quy chuẩn.*

![Hình 3: Sao chép URL để clone về máy](image-3.png)  
*Hình 3: Nhấn nút 'Code' và sao chép đường dẫn Git clone.*

2. Mở Terminal / Git Bash trên máy tính, di chuyển đến thư mục học tập và gõ lệnh:
```bash
git clone https://github.com/quystptv00383-commits/SOF309_SD21307_Tv00383_SonTranPhuQuy.git
```
> 💡 **Repo mẫu thực tế của Thầy để tham khảo:** [https://github.com/tqbinh1268/SOF309_SD21301_PS12345_TranQuangBinh.git](https://github.com/tqbinh1268/SOF309_SD21301_PS12345_TranQuangBinh.git)

---

### 🔹 Bước 3: Đưa Source Web cũ vào dự án
1. Mở thư mục dự án vừa clone bằng IntelliJ IDEA hoặc VS Code.
2. **Copy toàn bộ mã nguồn Web cũ** của bạn (các package Controllers, Services, Models, HTML/JSP...) dán vào thư mục `src/main/java/` và `src/main/resources/`.
3. Mở file `pom.xml`, dán thêm các thư viện cần thiết của web cũ (Spring Boot, MySQL, Thymeleaf...) vào mục `<dependencies>`. File `pom.xml` của Thầy đã cấu hình sẵn **JUnit 5** và **Selenium WebDriver 4**.
4. Khởi động Web và kiểm tra tại `http://localhost:8080` để đảm bảo hệ thống chạy tốt (**Xong Y1**).

---

### 🔹 Bước 4: Viết Test Script & Tài liệu
1. **[Y2] Kế hoạch & Kịch bản Test:** Mở thư mục `docs/` để điền đặc tả `SPECIFICATIONS.md`, kế hoạch `TEST_PLAN.md` và bảng `TEST_CASES.md`.
2. **[Y3] Viết JUnit Test:** Viết các class test cho Controller trong `src/test/java/.../controllers/` (xem file mẫu `SampleControllerTest.java`).
3. **[Y4] Viết Selenium UI Test:** Viết các class Page Object trong `src/test/java/.../ui/pages/` và kịch bản test trong `src/test/java/.../ui/tests/` (xem file mẫu `LoginPage.java` và `LoginTest.java`).
4. **[Y6] Lưu minh chứng AI (Điểm A):** Ghi chép câu lệnh (prompt), code AI sinh và code bạn tự sửa vào các file trong thư mục `docs/ai-logs/`.

---

### 🔹 Bước 5: Đẩy bài lên GitHub & Nộp link
```bash
git add .
git commit -m "feat: complete assignment automation tests"
git push origin main
```
* **Kiểm tra kết quả:** Truy cập tab **Actions** trên GitHub. Workflow tự động chạy và hiển thị dấu tích **Xanh lá cây (Pass)** (**Xong Y5**).
* **Nộp bài:** Sao chép đường link GitHub Repo của bạn nộp vào **Google Classroom** của lớp.

---

## 📁 PHẦN IV. CẤU TRÚC THƯ MỤC QUY CHUẨN CỦA DỰ ÁN

```text
SOF309_SD21307_Tv00383_SonTranPhuQuy/
├── pom.xml                               # Đã tích hợp sẵn JUnit 5 & Selenium 4
├── .github/
│   └── workflows/
│       └── test.yml                     # [Y5] Tự động chạy test khi push code
├── docs/                                # [Y2 & Y6] Tài liệu & Minh chứng AI
│   ├── HUONG_DAN_CHI_TIET_6_TUAN.md     # Cẩm nang hướng dẫn chi tiết từng tuần
│   ├── SPECIFICATIONS.md                # [Y1] Đặc tả nghiệp vụ Web cá nhân
│   ├── TEST_PLAN.md                     # [Y2] Kế hoạch kiểm thử
│   ├── TEST_CASES.md                    # [Y2] Bộ kịch bản Test Case chi tiết (80 TCs)
│   └── ai-logs/                         # [Y6] Minh chứng tương tác AI (Điểm A)
│       ├── 01_test_design_ai.md         # Minh chứng AI RAG sinh Test Plan/Case
│       └── README.md
├── src/
│   ├── main/                            # [Y1] Mã nguồn Web Tea POS của sinh viên
│   │   ├── java/                        # 114 class Java (Controller, Filter, DAO, Model, Config)
│   │   ├── resources/                   # application.properties (SQL Server Connection)
│   │   └── webapp/                      # Toàn bộ JSP, CSS, JS, Dashboard, POS
│   └── test/java/com/poly/sof309/
│       ├── controllers/                 # [Y3] Unit Test cho Controller (Parameterized, Exception)
│       │   └── SampleControllerTest.java
│       └── ui/                          # [Y4] Selenium UI Test (Page Object Model)
│           ├── pages/                   # Các class Page Object (LoginPage.java...)
│           │   └── LoginPage.java
│           └── tests/                   # Kịch bản test chạy trên trình duyệt (Data-Driven, Groups)
│               └── LoginTest.java
├── .gitignore
└── README.md
```

---

## 🎯 PHẦN V. BẢNG TIÊU CHÍ ĐÁNH GIÁ (RUBRIC Y1 - Y6)

| Hạng điểm | Yêu cầu hoàn thành | Chi tiết nghiệm thu |
| :---: | :--- | :--- |
| **A (8.0 - 10.0)** | **Y1 đến Y6** | • Hoàn thành toàn bộ test JUnit và Selenium.<br>• Pipeline GitHub Actions báo xanh.<br>• **Bắt buộc:** Đầy đủ các file minh chứng trong `docs/ai-logs/` và vấn đáp bảo vệ tốt. |
| **B (7.0 - 7.9)** | **Y1 đến Y5** | • Web chạy tốt, có kịch bản test, JUnit, Selenium và CI/CD Actions chạy pass (thiếu hoặc chưa hoàn chỉnh minh chứng AI Y6). |
| **C (5.0 - 6.9)** | **Y1 đến Y3** | • Web chạy được, có Test Plan/Test Case và chạy được Unit test JUnit (chưa làm Selenium UI và CI/CD). |
| **D (< 5.0)** | **Dưới 3 yêu cầu** | • Không hoàn thành đủ các yêu cầu cơ bản $\rightarrow$ **Học lại**. |

---

## 🛠️ PHẦN VI. HƯỚNG DẪN KHỞI CHẠY WEB LOCAL (Y1)

### 1. Cấu hình CSDL trong `src/main/resources/application.properties`
```properties
db.url=jdbc:sqlserver://localhost:1433;databaseName=QuanLyQuanCafehetcuu;encrypt=true;trustServerCertificate=true
db.user=HAKAI
db.password=14112009
```

### 2. Triển khai ứng dụng trên IntelliJ IDEA
1. Mở dự án trong IntelliJ IDEA $\rightarrow$ chọn Run configuration: **Tomcat 11.0.211**.
2. Nhấn nút **Run** (phím tắt `Shift + F10`).
3. Truy cập trình duyệt kiểm tra:
   * **Cổng khách hàng:** `http://localhost:8080/TEA_POS_PROJECT_war/home`
   * **Đăng nhập quản trị & POS:** `http://localhost:8080/TEA_POS_PROJECT_war/login`
     * *Quản trị viên (Admin):* `admin` / `12345678`
     * *Thu ngân (Staff):* `staff` / `12345678`