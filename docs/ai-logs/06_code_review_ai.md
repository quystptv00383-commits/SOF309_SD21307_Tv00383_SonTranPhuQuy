# MINH CHỨNG SỬ DỤNG AI: CODE REVIEW & TỐI ƯU MÃ NGUỒN TEST (Y6 - ĐIỂM A)
> **Môn học:** SOF309 - Kiểm thử nâng cao cùng AI (FPT Polytechnic)  
> **Sinh viên thực hiện:** Sơn Trần Phú Quý | **MSSV:** Tv00383 | **Lớp:** SD21307  
> **Giảng viên hướng dẫn:** ThS. Trần Quang Bình  
> **Dự án:** TEA POS SYSTEM - HỆ THỐNG QUẢN LÝ VÀ BÁN HÀNG TRÀ SỮA  
> **Thời gian thực hiện:** Tuần 6 (06/12/2026)  

---

## 1. Ngữ cảnh & Mục tiêu (Code Review & Refactoring)
* **Mục tiêu:** Rà soát toàn bộ 10 file mã nguồn kiểm thử (JUnit 5 + Selenium POM + TestNG) trước khi đóng gói bảo vệ, phát hiện code trùng lặp (code duplication), locator dư thừa và tối ưu hiệu năng chạy test.

---

## 2. Câu lệnh đã gửi cho AI (Prompt)

```text
Bạn là Senior QA Automation Architect. Hãy review toàn bộ mã nguồn trong thư mục src/test/java/com/poly/sof309/ của dự án Tea POS:
1. Kiểm tra xem có đoạn code khởi tạo ChromeDriver / tearDown bị lặp lại giữa LoginTest, LoginTestNGTest và ProductTestNGTest không.
2. Kiểm tra các Locator dư thừa trong Page Object (LoginPage, ProductPage).
3. Đề xuất phương án Refactor sạch đẹp theo chuẩn Clean Code (DRY - Don't Repeat Yourself) mà vẫn giữ nguyên 100% tỷ lệ Pass trên JUnit 5 và TestNG.
```

---

## 3. Các vấn đề AI phát hiện & Đã tối ưu hóa (Before vs After)

### 3.1. Loại bỏ trùng lặp khởi tạo WebDriver (DRY Refactoring)
* **Vấn đề trước khi Review:** Cả 3 class `LoginTest.java`, `LoginTestNGTest.java` và `ProductTestNGTest.java` đều tự viết lặp lại logic cấu hình `ChromeOptions` (`--headless=new`, `--no-sandbox`), `implicitlyWait(3s)`, `maximize()` và `try/catch driver.quit()`.
* **Giải pháp áp dụng:** Tách thành lớp tiện ích dùng chung **`WebDriverFactory.java`** (`createChromeDriver()` và `quitDriver()`), giúp code trong 3 file test ngắn gọn, dễ bảo trì và đồng nhất timeout **3 giây (`3s`)**.

### 3.2. Loại bỏ Locator dư thừa & Siết chặt Assertion
* **Vấn đề trước khi Review:**
  * `LoginPage.java` có khai báo biến `alertSuccess` nhưng không được sử dụng.
  * Một số ca kiểm thử UI trước đó dùng điều kiện fallback lỏng (`|| currentUrl.contains("/login")`).
* **Giải pháp áp dụng:**
  * Xóa bỏ trường `alertSuccess` dư thừa trong `LoginPage.java`.
  * Siết chặt toàn bộ Assertion khớp 100% với tên ca test (`testLoginAdminSuccess` bắt buộc chuyển về `/admin/dashboard`; `testViewProductMenu` bắt buộc bảng sản phẩm có dữ liệu thật từ SQL Server).

### 3.3. Tối ưu `ProductPage.isPageLoaded()`
* Kiểm tra nhanh `currentUrl.contains("/sanpham")` trước khi kích hoạt `WebDriverWait`, giảm thời gian xử lý khi kiểm tra điều hướng từ **20 giây** xuống còn **~50 ms**.

---

## 4. Kết quả kiểm chứng sau khi Refactor (100% Pass)
* **JUnit 5 (`mvn clean test`):** **37 / 37 Tests PASS** (34 Controller Unit Tests + 3 Selenium Login Tests).
* **TestNG (`mvn test -Ptestng`):** **12 / 12 Tests PASS** (4 Smoke Tests + 8 Regression Data-Driven Tests).
* **Hồ sơ `docs/ai-logs/`:** Đã hoàn thiện đủ 6/6 file (`01` $\rightarrow$ `06`) đạt chuẩn điểm A.