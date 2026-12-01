# Đặc tả Flyway và CI/CD cho backend 3 lớp

---

## 🗄️ 1. QUẢN LÝ PHIÊN BẢN CSDL VỚI FLYWAY MIGRATION (`V1` – `V5`)

Hệ thống sử dụng **Flyway Migration** kết hợp cấu hình `spring.jpa.hibernate.ddl-auto: validate` trong `application.yml` để đảm bảo toàn vẹn cấu trúc dữ liệu giữa tầng Entity (Java) và MySQL 8.0+.

| Phiên bản | File Migration (`src/main/resources/db/migration/`) | Bảng / Ràng buộc tác động | Mục đích Kỹ thuật |
| :---: | :--- | :--- | :--- |
| **V1** | `V1__initial_schema.sql` | `languages`, `locations`, `narrations`, `playback_logs` | Khởi tạo 4 bảng cốt lõi của hệ thống thuyết minh đa ngôn ngữ với bộ mã `utf8mb4_unicode_ci`. |
| **V2** | `V2__package_downloads.sql` | `package_downloads` | Ghi nhận lịch sử tải gói âm thanh ngoại tuyến (`tour-offline.zip`) gắn với `location_id`, `language_code`, `device_id`. |
| **V3** | `V3__admin_auth.sql` | `admin_auth` | Lưu trữ tài khoản và mật khẩu băm BCrypt (`password_hash`) của quản trị viên phục vụ xác thực JWT và đổi mật khẩu. |
| **V4** | `V4__location_visibility.sql` | `locations.visible`, `location_hierarchy_lock` | Bổ sung cờ ẩn/hiện địa điểm (`visible`) và bảng khóa đồng bộ (`SELECT ... FOR UPDATE`) khi thay đổi cây phân cấp cha–con. |
| **V5** | `V5__narration_location_language_unique.sql` | `uk_narrations_location_language` | Ràng buộc duy nhất `UNIQUE (location_id, language_id)` đảm bảo mỗi địa điểm chỉ có tối đa 1 bài thuyết minh cho mỗi ngôn ngữ. |

---

## ⚙️ 2. CI build và kiểm thử (`.github/workflows/ci.yml`)

GitHub Actions chạy workflow khi có `push` hoặc `pull_request` vào nhánh `main`.

```mermaid
flowchart LR
    A["Git Push / PR<br/>(main)"] --> B["GitHub Actions: Ubuntu + JDK 21 + Node 24"]
    B --> C["MySQL 8.0 dùng riêng cho kiểm thử<br/>(Port 33316 + Flyway V1-V5)"]
    C --> D["Chạy 53 Frontend Tests<br/>& 195+ Backend JUnit Tests"]
    D --> E["Đóng gói và lưu JAR<br/>GitHub Artifacts"]
```

1. Workflow khởi chạy MySQL 8.0 trên cổng `33316`.
2. Workflow chạy `npm ci`, `npm test` và `npm run build` trong job frontend trước Maven.
3. Workflow tạo hai schema kiểm thử cách ly: `audiotour_test` và `audiotour_prod_profile_test`.
4. Workflow chạy `./mvnw clean verify` để thực thi Unit Test, Controller MockMvc Test, Architecture 3-Tier Test và Database Integration Test.
5. Workflow đóng gói JAR và lưu artifact.
