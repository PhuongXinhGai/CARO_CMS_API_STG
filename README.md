# 🧪 CARO CMS API STG – Automation Project

## 📌 Mục tiêu
Tự động hóa kiểm thử các API CMS trong hệ thống golf CARO – môi trường **Staging**.

---

## 🛠 Công nghệ sử dụng
| Công cụ         | Phiên bản / Mô tả                       |
|------------------|------------------------------------------|
| Java             | 17                                       |
| Rest Assured     | 5.4.0 (gồm cả JSONPath)                  |
| Maven            | Quản lý build & dependency               |
| TestNG           | 7.10.2 – Framework test                  |
| ExtentReports    | 5.0.9 – Báo cáo test dạng HTML           |
| Gson             | 2.10.1 – Chuyển đổi JSON                 |
| Lombok           | 1.18.30 – Giảm boilerplate code          |
| Logback          | 1.4.12 – Ghi log                         |
| IntelliJ IDEA    | IDE phát triển chính                     |

---

## 📁 Cấu trúc project

src
├── main
│ └── java
│ ├── models # DTO/POJO cho response
│ ├── report # Cấu hình ExtentReport
│ └── utilities # Hàm xử lý chung (read file, token...)
├── test
│ └── java
│ └── api
│ ├── base # BaseApiTest cho các test
│ ├── tests # Test theo module (booking, cico, user...)
│ └── listener # TestNG listener báo cáo
│ └── ui (dự phòng)
│
├── resources
│ ├── config.properties # Base URL, token...
│ └── data # Test data JSON (login, quote-fee...)
![img.png](img.png)

---

## 🧪 Test case hiện tại
- ✅ `LoginTest`: Thành công, sai username, sai password, sai cả hai
- 🛠 `QuoteFeeTest`: đang triển khai
- 📦 Các module khác: đang tách testcase theo folder `booking`, `cico`, `study`, `user`

---

## 📊 Báo cáo kết quả test
- Sử dụng ExtentReports (5.0.9) với custom config tại `ExtentReportManager`
- File HTML báo cáo lưu tại thư mục `/report-output` (hoặc cấu hình khác)
- Đã tích hợp `TestListener` để log kết quả testcase tự động

---

## 🔄 Kế hoạch tiếp theo
- [ ] Tích hợp CI/CD trên GitLab với `.gitlab-ci.yml`
- [ ] Gán tag `@Smoke`, `@Regression` theo từng test suite
- [ ] Chuyển các endpoint, param, header thành file tái sử dụng
- [ ] Tối ưu ExtentReport + Screenshot (nếu dùng test UI sau này)

---

## 👩‍💻 Người phụ trách
- **Họ tên:** Phương Trần Thị
- **Email công ty:** phuongtt@caro.vn
- **Vị trí:** QA – API Automation Tester

---

## 🔗 Tham khảo
- [Rest Assured Docs](https://rest-assured.io/)
- [ExtentReports Docs](https://extentreports.com/docs/versions/5/java/)
- [GitLab CI/CD](https://docs.gitlab.com/ee/ci/)
