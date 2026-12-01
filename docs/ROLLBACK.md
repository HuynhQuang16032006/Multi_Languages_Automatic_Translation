# Chiến lược rollback

Tài liệu này hướng dẫn khôi phục ứng dụng và dữ liệu sau khi bản deploy mới gặp sự cố. Sao lưu database và `uploads/audio` trước khi deploy. Không xóa hoặc ghi đè dữ liệu hiện có khi rollback.

## 1. Quay lại phiên bản ứng dụng

### Chạy JAR đã lưu

Giữ lại JAR đang chạy trước mỗi lần deploy. Khi bản mới gặp sự cố, dừng tiến trình Java mới và đặt `PREVIOUS_JAR` thành đường dẫn đến JAR cũ. Chạy JAR đó với cùng cấu hình production:

```bash
java -jar "$PREVIOUS_JAR"
```

Kiểm tra `GET /actuator/health` trả HTTP 200 và `status: UP`, sau đó kiểm tra đăng nhập qua `POST /api/auth/login`.

### Dùng `git revert`

Nếu lỗi nằm trong source, tạo commit đảo ngược rồi build lại JAR. Đặt `COMMIT_SHA` thành mã commit cần đảo ngược:

```bash
git log --oneline -10
git revert "$COMMIT_SHA"
(cd frontend && npm ci && npm run build)
./mvnw package
```

Trên Windows, chạy `git revert <COMMIT_SHA>`, sau đó từ thư mục gốc:

```powershell
Push-Location frontend
npm ci
npm run build
Pop-Location
.\mvnw.cmd package
```

Không push commit rollback nếu chưa được cho phép.

## 2. Sao lưu và khôi phục dữ liệu

Flyway không tự rollback migration đã chạy. Trước khi deploy migration, sao lưu database và toàn bộ `uploads/audio`. Giữ cả hai bản sao cùng nhau để `narrations.audio_url` tiếp tục trỏ tới các file âm thanh hiện có.

Sao lưu database:
```bash
backup_file="backup_audiotour_$(date +%Y%m%d_%H%M%S).sql"
mysqldump -u "$DB_USERNAME" -p --single-transaction --routines --triggers \
  audiotour_db > "$backup_file"
```
Sao lưu thư mục audio bằng công cụ phù hợp với hệ điều hành của máy chủ. Không xóa, ghi đè hoặc di chuyển `uploads/audio` trong khi ứng dụng còn chạy.

### Phục hồi

1. Dừng ứng dụng và mọi tiến trình ghi. Xác định thời điểm backup và các giao dịch phát sinh sau đó. Phục hồi backup có thể làm mất giao dịch mới hơn.
2. Phục hồi database vào một database trống, cách ly. Không ghi đè database đang chạy. Đối chiếu schema, dữ liệu và `flyway_schema_history` với backup.
3. Phục hồi bản sao tương ứng của `uploads/audio` vào vị trí lưu trữ đã cấu hình. Không xóa hoặc sửa các file khác trong thư mục.
4. Trên bản sao đã phục hồi, kiểm tra JAR cũ có tương thích với schema và lịch sử migration hay không. Không khởi động JAR mới trước khi kiểm tra vì Flyway có thể chạy migration.
5. Chỉ chuyển ứng dụng sang bản phục hồi sau khi đã xác minh và được người có trách nhiệm phê duyệt. Giữ database cũ để điều tra và đối chiếu.

Không xóa hoặc chỉnh thủ công dòng trong `flyway_schema_history` để giả lập rollback. Thao tác đó không đảo schema hoặc dữ liệu. Nếu lịch sử và schema không khớp, dừng triển khai và xác định cách phục hồi trên bản sao.

Kiểm tra lịch sử trên bản sao:

```sql
SELECT installed_rank, version, description, success, installed_on
FROM flyway_schema_history ORDER BY installed_rank;
```

## 3. Checklist

- [ ] Sao lưu database và `uploads/audio` trước khi deploy.
- [ ] Giữ lại JAR hiện hành trước khi thay bản chạy.
- [ ] Sau deploy, kiểm tra `/actuator/health`, `/api/auth/login` và API đọc cần thiết.
- [ ] Nếu ứng dụng lỗi, chạy JAR cũ hoặc dùng `git revert` rồi build lại.
- [ ] Nếu migration sai, phục hồi DB vào database trống cách ly và xác minh JAR cũ trước khi chuyển đổi.
- [ ] Ghi lại nguyên nhân và thời điểm rollback.
