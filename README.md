# Multi Languages Automatic Translation (Hệ thống Thuyết minh Audio Tour Tự Động Đa Ngôn Ngữ)

> **Đồ án môn học:** Công nghệ Phần mềm  
> **Trường:** Đại học Sài Gòn (SGU) - Khoa Công nghệ Thông tin  
> **Phần đảm nhiệm:** Phần 2 - Backend Developer theo kiến trúc 3 lớp (3-Tier Architecture) bao gồm CI/CD  

---

## 📌 1. Giới thiệu Đề tài

Hệ thống Backend cung cấp toàn bộ RESTful API cho Ứng dụng Di động (Mobile App) du lịch thuyết minh tự động tại TP. Hồ Chí Minh. Hệ thống hỗ trợ chế độ kép (**Hybrid Triggers**):
1. **Quét mã QR (QR Code Trigger):** Dán tại các trạm dừng xe buýt (Khánh Hội, Vĩnh Hội, Xóm Chiếu - Quận 4) và các phòng ban di tích (Dinh Độc Lập - Quận 1). Du khách quét QR để **tải trọn gói âm thanh MP3 và văn bản dạng ZIP về máy để nghe Offline**, không cần kết nối Internet.
2. **Định vị ngoài trời (GPS Geofencing):** Xác định tọa độ du khách và tự động kích hoạt bài thuyết minh khi tiến vào bán kính định sẵn (`radiusInMeters`).
3. **Phân tích dữ liệu (Analytics & Dashboard):** Ghi nhận lịch sử nghe ẩn danh, phân tích Top địa điểm được nghe nhiều nhất, tỷ lệ QR vs Geofence và dữ liệu bản đồ nhiệt (Heatmap).

---

## 🏗️ 2. Kiến trúc Hệ thống (3-Tier Architecture)

Dự án được xây dựng theo chuẩn mực 3 tầng:

```mermaid
graph TD
    Client[Mobile App / Web CMS] -->|HTTP RESTful API| ControllerLayer[Presentation Tier: Controllers]
    ControllerLayer -->|DTO / Business Logic| ServiceLayer[Application Tier: Services]
    ServiceLayer -->|Data Access / Entities| RepositoryLayer[Data Tier: Spring Data JPA]
    RepositoryLayer -->|JDBC Connection| MySQL[(MySQL Database 8.0+)]
    ServiceLayer -->|I/O Zip Packaging| FileStorage[(Local Audio Storage: uploads/audio)]
```

- **Tầng 1 - Controller (Presentation Tier):** `LocationController`, `NarrationController`, `AudioPackageController`, `AnalyticsController`, `TourController`, `LanguageController`, `AuthController`.
- **Tầng 2 - Service (Business Logic Tier):** `LocationService`, `NarrationService` (thuyết minh, phát audio trực tiếp & ZIP offline), `AnalyticsService`, `TourService`, `LanguageService`, `AuthService`, cùng `LiveAudience` (giữ các phiên đang nghe) và `ServerAddress` (dò IP LAN cho mã QR).
- **Tầng 3 - Repository & Data (Data Access Tier):** `LocationRepository`, `LanguageRepository`, `NarrationRepository`, `PlaybackLogRepository`, `TourRepository`.

---

## 🛠️ 3. Công nghệ Sử dụng (Tech Stack)

- **Ngôn ngữ:** Java 21 (LTS)
- **Framework:** Spring Boot 4.1.1
- **Database:** MySQL 8.0+ (InnoDB, UTF-8mb4)
- **ORM:** Spring Data JPA / Hibernate
- **Bảo mật:** Spring Security + JWT (jjwt 0.12.6, HS256)
- **Migration:** Flyway (`ddl-auto: validate`)
- **Tiện ích:** Project Lombok (Constructor Injection với `@RequiredArgsConstructor`)
- **Tài liệu API:** Springdoc OpenAPI 3 / Swagger UI
- **Kiểm thử tự động:** JUnit 5, Mockito
- **Giao diện:** React + React Router + Vite trong `frontend/`; build riêng bằng npm trước khi Maven đóng gói asset vào JAR. `/` chuyển tới React `/next/explore`. HTML tĩnh + vanilla JavaScript + Leaflet được giữ tại các URL cũ.
- **CI/CD:** GitHub Actions tự động kiểm thử và đóng gói khi có Commit/PR

---

## 🚀 4. Hướng dẫn Khởi chạy Dự án

### Yêu cầu môi trường
- JDK 21 trở lên
- Node.js và npm (để build frontend React)
- Git

### Các bước khởi chạy

1. **Clone repository:**
   ```bash
   git clone https://github.com/HuynhQuang16032006/Multi_Languages_Automatic_Translation.git
   cd Multi_Languages_Automatic_Translation
   ```

2. **Cấu hình Database:**
   Tạo cơ sở dữ liệu MySQL:
   ```sql
   CREATE DATABASE audiotour_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
   ```
   Cấu hình database bằng biến môi trường phù hợp. Không ghi giá trị thật vào README hoặc kho mã nguồn.

3. **Chạy ứng dụng:** Để phục vụ giao diện React, build frontend trước: vào `frontend/`, chạy `npm ci` rồi `npm run build`. Maven không tự build Vite.
   - **Windows:**
     ```powershell
     .\mvnw.cmd spring-boot:run
     ```
   - **Linux / macOS:**
     ```bash
     ./mvnw spring-boot:run
     ```

4. **Chạy toàn bộ Test tự động:**
   ```powershell
   .\mvnw.cmd clean test
   ```

5. **Build frontend và chạy JAR:** Tạo frontend production trước, rồi mới đóng gói backend:
   ```powershell
   Push-Location frontend
   npm ci
   npm run build
   Pop-Location
   .\mvnw.cmd package
   java -jar target\audiotour-0.0.1-SNAPSHOT.jar
   ```
   Cấu hình database trước khi chạy. App chạy tại `http://localhost:8080`, Swagger UI tại `http://localhost:8080/swagger-ui.html`, trang chủ du khách tại `http://localhost:8080/`.

---

## 📖 5. Danh mục RESTful API & Swagger UI

Sau khi server chạy, truy cập tài liệu tương tác Swagger UI tại:  
👉 **[http://localhost:8080/swagger-ui.html](http://localhost:8080/swagger-ui.html)**

### Danh sách API chính bàn giao cho Team Mobile:

> 🔓 **Xác thực:** du khách dùng hệ thống **ẩn danh**, không cần đăng nhập. Các API **đọc** (`GET` trên `/api/locations/**`, `/api/languages/**`, `/api/narrations/**` và các đường dẫn `/api/v1/...` tương ứng), `/api/packages/stream`, `/api/packages/offline`, `/api/analytics/heartbeat` và `/api/analytics/logs` mở **public**. Các API tour, dashboard analytics và API ghi quản trị, bao gồm dịch ngôn ngữ, yêu cầu header `Authorization: Bearer <token>` do admin đăng nhập ở `POST /api/auth/login`. Thiếu token hoặc token sai trả về **401**. Cột "Xác thực" trong bảng dưới ghi rõ từng endpoint (theo `SecurityConfig`).

| Nhóm | Method | Đường dẫn API | Mô tả chức năng | Xác thực |
| :--- | :---: | :--- | :--- | :---: |
| **Xác thực** | `POST` | `/api/auth/login`, `/api/v1/auth/login` | Đăng nhập, trả về `{ "token": "...", "tokenType": "Bearer" }` (401 nếu sai thông tin) | Public |
| **POI & Vị trí** | `GET` | `/api/locations` | Lấy danh sách các địa điểm gốc (mảng phẳng, kèm các phòng ban con) | Public |
| | `GET` | `/api/v1/locations` | Bản phân trang của `/api/locations` (`page`, `size`, `sort`) | Public |
| | `GET` | `/api/locations/pois` | Đồng bộ toàn bộ điểm POI (tọa độ, bán kính geofence, ưu tiên) về SQLite | Public |
| | `GET` | `/api/locations/{id}` | Lấy chi tiết thông tin 1 địa điểm | Public |
| | `GET` | `/api/locations/{id}/sub-locations` | Lấy các khu vực con bên trong 1 địa điểm (VD: các phòng trong Dinh Độc Lập) | Public |
| | `GET` | `/api/locations/by-qr/{qrCode}` | Quét mã QR nhận thông tin địa điểm (không cần GPS) | Public |
| **Thuyết minh** | `GET` | `/api/narrations?locationId={id}&languageCode={vi\|en}` | Lấy nội dung văn bản thuyết minh + tên file MP3 (404 nếu POI chưa có bản thuyết minh cho ngôn ngữ đó) | Public |
| | `POST` | `/api/narrations/{id}/audio?force=false` | Sinh file MP3 từ `textContent` bằng ElevenLabs TTS rồi lưu vào `uploads/audio`; file đã có thì dùng lại, `force=true` để sinh lại (503 nếu thiếu API key) | Token admin |
| **Gói Offline** | `GET` | `/api/packages/stream?locationId={id}&languageCode={code}` | Phát trực tiếp file MP3 (dùng cho trang thuyết minh) | Public |
| | `GET` | `/api/packages/offline?locationId={id}&languageCode={code}` | Tải file ZIP `tour-offline.zip` gồm `content.txt` và file MP3 thật | Public |
| **Phân tích** | `POST` | `/api/analytics/heartbeat` | Nhịp tim ẩn danh mỗi 3s khi du khách đang nghe (`deviceId` tự sinh ở client) | Public |
| | `POST` | `/api/analytics/logs` | Mobile App gửi log sau khi phát xong audio (tránh lặp & lưu vết) | Public |
| | `GET` | `/api/analytics/dashboard` | Cung cấp dữ liệu thống kê tổng quan (Top POI, Heatmap, tỷ lệ QR vs GPS) | Token admin |
| **Tuyến Tour** | `GET` | `/api/tours` | Lấy danh sách các tuyến tour tham quan | Token admin |
| | `GET` | `/api/v1/tours` | Bản phân trang của `/api/tours` (`page`, `size`, `sort`) | Token admin |
| | `GET` | `/api/tours/{id}` | Lấy chi tiết lộ trình 1 tour | Token admin |
| **Ngôn ngữ** | `GET` | `/api/languages`, `/api/v1/languages` | Danh sách ngôn ngữ (`/api/v1` có phân trang) | Public |
| | `GET` | `/api/languages/supported` | Danh sách ngôn ngữ admin được phép thêm (giao của TTS và DeepL, đọc từ `app.languages.supported`) | Public |
| | `GET` | `/api/languages/{id}`, `/api/v1/languages/{id}` | Lấy chi tiết 1 ngôn ngữ | Public |
| | `POST` | `/api/languages`, `/api/v1/languages` | Thêm ngôn ngữ mới (201 Created; 409 Conflict nếu trùng `code`) | Token admin |
| | `POST` | `/api/languages/{code}/translate` | Dịch toàn bộ thuyết minh `vi` sang `code` bằng DeepL, lưu narration mới rồi sinh audio (201 kèm `translations`, `audioGenerated`) | Token admin |
| | `PUT` | `/api/languages/{id}`, `/api/v1/languages/{id}` | Cập nhật ngôn ngữ theo ID | Token admin |
| | `DELETE` | `/api/languages/{id}`, `/api/v1/languages/{id}` | Xoá ngôn ngữ (204 No Content) | Token admin |

> 📄 **Phân trang chỉ có trên `/api/v1`:** các endpoint `/api/...` giữ nguyên định dạng mảng JSON như trước để client cũ không bị ảnh hưởng. Chỉ `/api/v1/...` trả về `{ content, totalElements, totalPages, size, number, ... }`.

> 🎙️ **Sinh audio tự động (TTS):** `POST /api/narrations/{id}/audio` đọc `textContent` bằng ElevenLabs, ghi MP3 vào `uploads/audio` và lưu tên file vào `audioUrl`. File đã có thì dùng lại (không tốn credit); thêm `?force=true` để sinh lại. Cần `ELEVENLABS_API_KEY` — thiếu key thì endpoint trả **503**, app vẫn chạy bình thường. Tiếng Việt chỉ có ở model `eleven_flash_v2_5`/`eleven_v3`, **không** có ở `eleven_multilingual_v2`. Free tier 10.000 ký tự/tháng, không có giấy phép thương mại và phải ghi công `elevenlabs.io` khi công bố audio. Thử nhanh: `curl -X POST "http://localhost:8080/api/narrations/1/audio" -H "Authorization: Bearer <token>"` (thêm `?force=true` nếu file đã tồn tại và bạn muốn nghe giọng mới — lệnh này ghi đè file seed, lấy lại bằng `git checkout uploads/audio`). Chi tiết: [`docs/adr/0004-tts-elevenlabs.md`](docs/adr/0004-tts-elevenlabs.md).

---

## 🗺️ 6. Trang chủ du khách (Giao diện Web)

Sau khi chạy app, mở **[http://localhost:8080/](http://localhost:8080/)**: máy chủ chuyển tới `/next/explore`, giao diện React chính thức. Quản trị tại `/next/admin`. Các trang HTML cũ trong `src/main/resources/static/` được giữ để tương thích, không phải giao diện chính.

React cung cấp khám phá, tìm kiếm, bản đồ, chi tiết và lựa chọn ngôn ngữ, trình phát audio, tải ZIP, quét/nhập QR và các trang quản trị. Build frontend bằng npm trước; Maven chỉ đóng gói asset có sẵn trong `frontend/dist` vào JAR.

**Giới hạn:**
- Tile bản đồ tải từ Internet → mất mạng thì bản đồ không có nền (danh sách POI vẫn hiện nhờ cache).
- Nút "Gần tôi" chỉ chạy khi trang được mở bằng **HTTPS hoặc `http://localhost`**, vì trình duyệt chỉ cấp API định vị trong *secure context* (mở bằng IP mạng LAN thì nút này bị ẩn).
- Âm thanh phát qua máy chủ nên **cần mạng**. Muốn nghe offline thì tải gói ZIP tại `GET /api/packages/offline?locationId={id}&languageCode={vi}` (hoặc `{en}`).

> 📌 Quyết định vòng 3: React là frontend chính thức; ADR 0007 mô tả giai đoạn chạy song song trước đây. Đường dẫn HTML cũ vẫn được giữ cho liên kết đã phát hành.

---

## 🔄 7. Đường ống tự động hóa CI/CD (GitHub Actions)

Dự án tích hợp workflow tại `.github/workflows/ci.yml`. Workflow chạy kiểm thử và đóng gói ứng dụng thành JAR khi có commit hoặc pull request.

1. GitHub Actions khởi chạy Ubuntu Runner và dịch vụ MySQL dùng riêng cho kiểm thử.
2. Workflow thiết lập Java 21 và chạy kiểm thử.
3. Workflow đóng gói JAR và lưu vào GitHub Artifacts.

---

## 👥 8. Phân công nhiệm vụ & thành viên

- **Thực hiện:** Nhóm sinh viên ngành CNTT - Trường Đại học Sài Gòn (SGU).
- **Phạm vi đồ án:** Hoàn thiện Backend 3 lớp, thiết kế CSDL, nghiệp vụ nén ZIP Offline, OpenAPI Docs và thiết lập CI/CD.

## ⚙️ 9. Cấu hình và chạy ứng dụng

### Build và chạy JAR

Từ thư mục gốc, build frontend riêng trước khi Maven đóng gói:

```powershell
Push-Location frontend
npm ci
npm run build
Pop-Location
.\mvnw.cmd package
```

Cấu hình kết nối MySQL và các biến bắt buộc trong profile `prod`, rồi chạy JAR:

```powershell
$env:SPRING_PROFILES_ACTIVE = 'prod'
$env:DB_USERNAME = '<database-username>'
$env:DB_PASSWORD = '<database-password>'
$env:JWT_SECRET = '<secret-at-least-32-bytes>'
$env:APP_ADMIN_USERNAME = '<admin-username>'
$env:APP_ADMIN_PASSWORD = '<admin-password>'
java -jar target\audiotour-0.0.1-SNAPSHOT.jar
```

Đặt biến môi trường trong tiến trình trước khi chạy JAR. Spring Boot không đọc file `.env`. Không ghi thông tin đăng nhập hoặc khóa API vào tài liệu, lệnh đã lưu hoặc kho mã nguồn.

Kiểm tra health endpoint:

```powershell
curl.exe --fail --show-error --write-out "\nHTTP %{http_code}\n" http://localhost:8080/actuator/health
```

Health endpoint trả HTTP 200 và `status: UP` khi ứng dụng sẵn sàng.

Maven không cài Node/npm hoặc build Vite; lệnh này chỉ đóng gói asset đã tạo trong `frontend/dist`. Nếu `npm ci` gặp `EPERM` trên Windows, dừng Vite dev server rồi thử lại. Để dùng cache npm riêng, chạy từ thư mục gốc trước khi cài dependency:

```powershell
$env:npm_config_cache = Join-Path $PWD 'target/npm-cache'
```

Không cần cấu hình khóa ElevenLabs hoặc DeepL để khởi động app. Nếu chưa cấu hình, chức năng tạo audio và dịch máy trả 503.

### Chạy production

Profile `prod` (`src/main/resources/application-prod.yml`) không có giá trị mặc định cho DB, JWT hoặc tài khoản admin. Hãy cung cấp `DB_USERNAME`, `DB_PASSWORD`, `JWT_SECRET`, `APP_ADMIN_USERNAME` và `APP_ADMIN_PASSWORD` trước khi chạy JAR. `JWT_SECRET` phải có ít nhất 32 byte.

Không chạy ứng dụng production nếu chưa đặt `SPRING_PROFILES_ACTIVE=prod` và các biến bắt buộc. Cấu hình dev trong `application.yml` chứa thông tin mặc định chỉ dành cho môi trường phát triển.

Profile `prod` từ chối secret JWT, mật khẩu admin và mật khẩu DB mặc định của dev. Rate limit dùng địa chỉ kết nối và bỏ qua `X-Forwarded-For`. Sau reverse proxy, mọi client dùng chung hạn mức. Nếu cần hạn mức theo IP gốc, cấu hình rate limit tại proxy tin cậy và chặn truy cập trực tiếp backend. Bộ đếm trong bộ nhớ không được chia sẻ giữa các instance.

JWT phát hành trước thay đổi mật khẩu hết hiệu lực và cần đăng nhập lại. Mỗi yêu cầu có JWT đọc tài khoản admin từ DB.

### Biến môi trường

| Biến | Yêu cầu | Ghi chú |
| :--- | :--- | :--- |
| `SPRING_PROFILES_ACTIVE` | `prod` khi triển khai | Bật cấu hình production |
| `DB_USERNAME` / `DB_PASSWORD` | Bắt buộc ở profile `prod` | Tài khoản MySQL |
| `JWT_SECRET` | Bắt buộc ở profile `prod` | Tối thiểu 32 byte, dùng HS256 |
| `JWT_EXPIRATION_MS` | Không bắt buộc | Thời hạn token tính bằng mili giây |
| `APP_ADMIN_USERNAME` / `APP_ADMIN_PASSWORD` | Bắt buộc ở profile `prod` | Username tối thiểu 3 ký tự |
| `ELEVENLABS_API_KEY` | Không bắt buộc để khởi động | Thiếu key, API tạo audio trả 503 |
| `TTS_VOICE` | Cần cho TTS | Voice ID dùng chung cho các ngôn ngữ |
| `TTS_MODEL_ID` | Không bắt buộc | Chọn model hỗ trợ tiếng Việt |
| `DEEPL_API_KEY` | Không bắt buộc để khởi động | Thiếu key, API dịch trả 503 |
| `DEEPL_BASE_URL` | Không bắt buộc | Địa chỉ API theo gói DeepL |

Quy trình rollback xem tại [`docs/ROLLBACK.md`](docs/ROLLBACK.md). Tạo bản sao lưu database và thư mục `uploads/audio` trước khi deploy.

Để chạy local, dùng `.\mvnw.cmd spring-boot:run` sau khi cấu hình MySQL. Lệnh này không đọc file `.env`.
