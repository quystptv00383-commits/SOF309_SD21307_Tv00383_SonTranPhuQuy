# MINH CHỨNG SỬ DỤNG AI: PHÂN TÍCH STACK TRACE & DEBUG LỖI AUTOMATION TEST (Y6)
> **Môn học:** SOF309 - Kiểm thử nâng cao cùng AI (FPT Polytechnic)  
> **Sinh viên thực hiện:** Sơn Trần Phú Quý | **MSSV:** Tv00383 | **Lớp:** SD21307  
> **Giảng viên hướng dẫn:** ThS. Trần Quang Bình  
> **Dự án:** TEA POS SYSTEM - HỆ THỐNG QUẢN LÝ VÀ BÁN HÀNG TRÀ SỮA  
> **Thời gian thực hiện:** Tuần 5 (30/11/2026)  

---

## 1. Mục tiêu
Ghi lại các lỗi thực tế (Exceptions) phát sinh trong quá trình xây dựng và chạy Automation Test (JUnit 5, Selenium WebDriver, TestNG) trên IntelliJ IDEA & Maven, cùng quy trình gửi log lỗi cho AI phân tích nguyên nhân gốc rễ (Root Cause Analysis) và khắc phục triệt để.

---

## 2. Nhật ký các lỗi thực tế đã Debug cùng AI

### 🔴 Lỗi 1: `org.openqa.selenium.TimeoutException` khi chạy `LoginTest`
* **Log lỗi thu được:**
  ```text
  org.openqa.selenium.TimeoutException:
  Expected condition failed: waiting for visibility of element located by By.name: username (tried for 10 second(s) with 500 milliseconds interval)
  at com.poly.sof309.ui.tests.LoginTest.testLoginSuccessUI(LoginTest.java:49)
  ```
* **Prompt gửi AI:**
  > *"Tôi chạy LoginTest bằng Selenium thì bị TimeoutException chờ By.name('username') trong khi Tomcat đã bật. Hãy kiểm tra giúp nguyên nhân."*
* **Phân tích nguyên nhân & Cách sửa:**
  * Server Tomcat trên IntelliJ được cấu hình deploy tại Context Path `/teapos` (`http://localhost:8080/teapos/login`), nhưng file test cũ lại trỏ tới `http://localhost:8080/login` nên gặp trang **404 Not Found**.
  * **Khắc phục:** Cập nhật đúng URL `http://localhost:8080/teapos/login`, đồng bộ timeout chờ về **3 giây (`Duration.ofSeconds(3)`)**, và gỡ bỏ `@Disabled`. Kết quả: **PASS 100% (3/3)**.

---

### 🔴 Lỗi 2: `org.xml.sax.SAXParseException` khi chạy `testng.xml`
* **Log lỗi thu được:**
  ```text
  org.xml.sax.SAXParseException; lineNumber: 25; columnNumber: 49;
  The entity name must immediately follow the '&' in the entity reference.
  ```
* **Phân tích nguyên nhân & Cách sửa:**
  * Trong file `testng.xml`, tên `<test name="Regression Tests - Data Driven & Boundary">` chứa ký tự `&` không hợp lệ trong chuẩn XML.
  * **Khắc phục:** Đổi thành `Data Driven and Boundary` và bổ sung profile `<id>testng</id>` trong `pom.xml` để chạy qua `mvn test -Ptestng`.

---

### 🔴 Lỗi 3: `org.openqa.selenium.NoSuchSessionException: invalid session id` ở `ProductTestNGTest`
* **Log lỗi thu được:**
  ```text
  org.openqa.selenium.NoSuchSessionException: invalid session id
  Command: [2503b47385f3782129b2a92cef0cc594, get {url=http://localhost:8080/teapos/admin/sanpham}]
  at com.poly.sof309.ui.tests.ProductTestNGTest.testDeleteProductSuccess(ProductTestNGTest.java:106)
  ```
* **Phân tích nguyên nhân & Cách sửa:**
  * Trước đó class dùng `@BeforeClass` / `@AfterClass` tạo 1 phiên Chrome dùng chung, khi chuyển giữa các `<test>` trong `testng.xml` thì `driver` đã bị đóng (`quit()`) nhưng chưa gán về `null`.
  * **Khắc phục:** Chuyển sang `@BeforeMethod(alwaysRun = true)` và `@AfterMethod(alwaysRun = true)`, đảm bảo mỗi ca test có phiên Chrome độc lập và đóng sạch (`driver = null` trong `finally`).

---

### 🔴 Lỗi 4: Đăng nhập `admin` thất bại dù đúng mật khẩu `12345678`
* **Log lỗi thu được:**
  ```text
  AssertionFailedError: Đăng nhập Admin hợp lệ phải chuyển hướng thành công tới /admin/dashboard,
  URL thực tế: http://localhost:8080/teapos/login
  ```
* **Phân tích nguyên nhân & Cách sửa:**
  * `NhanVienServiceImpl.java` kiểm tra mật khẩu bằng `SecurityUtil.hashWithSalt(password, username)` (SHA-256 kèm muối `[$tea_pos_salt_key$]`), nhưng dữ liệu seed cũ trong SQL Server `QuanLyQuanCafehetcuu` lại lưu hash SHA-256 không muối.
  * **Khắc phục:** Cập nhật lại hash salted SHA-256 chuẩn trong bảng `NHAN_VIEN` khớp với `schema.sql`. Kết quả: `admin` / `12345678` đăng nhập thẳng vào `/admin/dashboard`, `staff` / `12345678` vào `/pos`.

---

## 3. Kết luận
Toàn bộ 4 lỗi nghiêm trọng trên đều đã được phát hiện, giải quyết tận gốc và kiểm chứng chạy **PASS 100%** trên cả JUnit 5 (`37/37`) và TestNG (`12/12`).