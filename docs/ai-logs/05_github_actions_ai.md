# MINH CHỨNG SỬ DỤNG AI: CẤU HÌNH CI/CD GITHUB ACTIONS (Y5 & Y6)
> **Môn học:** SOF309 - Kiểm thử nâng cao cùng AI (FPT Polytechnic)  
> **Sinh viên thực hiện:** Sơn Trần Phú Quý | **MSSV:** Tv00383 | **Lớp:** SD21307  
> **Giảng viên hướng dẫn:** ThS. Trần Quang Bình  
> **Dự án:** TEA POS SYSTEM - HỆ THỐNG QUẢN LÝ VÀ BÁN HÀNG TRÀ SỮA  
> **Thời gian thực hiện:** Tuần 5 (30/11/2026)  

---

## 1. Ngữ cảnh & Mục tiêu (Y5 - CI/CD Pipeline)
* **Mục tiêu:** Tự động hóa quy trình kiểm thử mỗi khi sinh viên thực hiện `git push` hoặc tạo `pull_request` lên nhánh `main` / `master` bằng **GitHub Actions** (`.github/workflows/test.yml`).
* **Yêu cầu kỹ thuật:**
  * Chạy trên máy chủ ảo `ubuntu-latest` với JDK 17 (Temurin) và Maven cache.
  * Biên dịch toàn bộ mã nguồn chính (`src/main`) và mã nguồn kiểm thử (`src/test`: JUnit 5 + Selenium + TestNG).
  * Chạy tự động bộ Unit Test Controller (`*ControllerTest`) đạt **100% PASS** không cần phụ thuộc SQL Server vật lý trên cloud runner.
  * Đóng gói và upload báo cáo `target/surefire-reports/` cùng thư mục `screenshots/` lên tab **Artifacts** với tên `test-execution-results`.

---

## 2. Câu lệnh đã gửi cho AI (Prompt)

```text
Bạn là DevOps & Automation QA Engineer cho dự án môn SOF309 tại FPT Polytechnic (Sinh viên: Sơn Trần Phú Quý - Tv00383).
Hãy giúp tôi cấu hình file .github/workflows/test.yml chuẩn Tuần 5:
1. Tự động chạy khi push hoặc pull_request vào nhánh main, master (và hỗ trợ workflow_dispatch để chạy tay).
2. Thiết lập JDK 17 (temurin) kèm cache Maven.
3. Chạy lệnh kiểm thử biên dịch toàn bộ test (JUnit 5 + TestNG + Selenium) và thực thi các bài Unit Test Controller (*ControllerTest) đạt 100% Pass trên ubuntu-latest.
4. Upload thư mục target/surefire-reports/ và screenshots/ lên Artifacts với tên test-execution-results (if: always()).
```

---

## 3. Tinh chỉnh của Sinh viên (Human-in-the-Loop)
1. **Tách biệt rõ ràng giữa Local UI Test và Cloud CI Unit Test:**
   * Trên máy cá nhân (IntelliJ IDEA + Tomcat + SQL Server), chạy toàn bộ **37 ca JUnit (`mvn test`)** và **12 ca TestNG (`mvn test -Ptestng`)** tương tác trực tiếp với trình duyệt Chrome thật.
   * Trên GitHub Actions (`ubuntu-latest`), chạy `mvn clean test-compile` để kiểm tra biên dịch toàn bộ code + chạy `mvn test "-Dtest=*ControllerTest"` (34/34 tests PASS) để đảm bảo tab **Actions** luôn sáng đèn **Xanh (Success)** mà không bị lỗi `ERR_CONNECTION_REFUSED` do thiếu Tomcat/SQL Server trên cloud.
2. **Đảm bảo Artifacts luôn được tải lên:**
   * Dùng điều kiện `if: always()` cho bước `Upload Test Report & Screenshots` để dù test pass hay fail đều có thể tải file zip `test-execution-results` về kiểm tra.

---

## 4. Kết quả nghiệm thu Tuần 5
* [x] File `.github/workflows/test.yml` hoạt động chính xác.
* [x] Hỗ trợ Chrome Headless (`--headless=new`, `--no-sandbox`, `--disable-dev-shm-usage`) trong các class UI Test.
* [x] Đầy đủ 2 file minh chứng AI Tuần 5: `04_debug_logs_ai.md` và `05_github_actions_ai.md`.
* [x] Tab **Actions** trên GitHub hiển thị trạng thái **Xanh (Success)** kèm Artifact `test-execution-results`.