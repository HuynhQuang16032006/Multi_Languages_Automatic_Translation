# Checklist demo Audio Tour

Vòng 2: login, tạo POI/narration, phát audio seed, nhập QR, dashboard và tải ZIP đã kiểm tra một phần trên JAR/DB test; chi tiết và giới hạn tại [round2-runtime-report.md](round2-runtime-report.md). Chưa chứng minh demo đầy đủ hoặc camera/GPS thực địa.

## Chuẩn bị

1. Khởi động MySQL và xác nhận database cần dùng đã sẵn sàng.
2. Clone repository cùng thư mục `uploads/audio`. Cấu hình biến môi trường trên máy chạy ứng dụng. Không đưa secret vào báo cáo.
3. Build frontend riêng (`npm ci`, `npm run build` trong `frontend/`), rồi từ thư mục dự án chạy `.\mvnw.cmd package`; chạy JAR với profile `prod` và kiểm tra `GET /actuator/health` trả HTTP 200.
4. Mở `http://localhost:8080/next/` và `/next/admin/` trên máy chạy ứng dụng. Demo qua LAN cần mạng và HTTPS phù hợp; không phơi dịch vụ ngoài phạm vi.
5. Chuẩn bị tài khoản admin đã cấu hình, địa điểm có narration và MP3 thật cho ngôn ngữ muốn demo. Dịch/TTS cần cấu hình nhà cung cấp và chi phí được duyệt; không gọi dịch vụ có phí khi chưa được phép. Không dùng dữ liệu người dùng thật làm fixture.

## Các bước cần trình diễn và ghi kết quả

- Đăng nhập admin; kiểm tra từ chối mật khẩu sai và đăng xuất.
- Tạo địa điểm test, thêm nội dung theo ngôn ngữ; tạo audio bằng TTS nếu có cấu hình và được phép. Xác nhận dữ liệu hiển thị; xóa fixture qua API/UI nếu không còn phụ thuộc.
- Mở trang khám phá, tìm địa điểm, mở chi tiết, đổi ngôn ngữ, phát MP3 thật; quan sát thời gian phát tăng và xử lý lỗi khi thiếu audio.
- Quét QR trên điện thoại hoặc nhập mã trong `/next/qr`; mở địa điểm và phát; xác minh trigger `QR_CODE` trong dữ liệu thống kê. Kiểm tra camera trên HTTPS hoặc localhost.
- Tải ZIP; kiểm tra văn bản và audio thực bên trong. Mở dashboard đối chiếu lượt nghe; không coi request log thủ công là bằng chứng nghe thật.
- Kiểm tra gợi ý geofence tại thiết bị phù hợp; PRD yêu cầu tự phát nhưng kế hoạch chấp nhận gợi ý, cần xác nhận tiêu chí trước khi chấm.

**Trước khi demo:** xác nhận âm thanh khớp văn bản sau mỗi lần sửa narration; kiểm tra camera/GPS trên thiết bị thật; thống nhất yêu cầu GPS tự phát hay gợi ý. TTS thật chưa được kiểm chứng, không dùng fixture gắn audio seed làm bằng chứng TTS.

## Bảo vệ dữ liệu

Sao lưu database và `uploads/audio` cùng nhau trước thay đổi. Không xóa dữ liệu hoặc chỉnh secret/tài khoản hiện hữu để kiểm thử. Chỉ dừng ứng dụng nếu phù hợp với người đang dùng môi trường. Xem `README.md` và `docs/ROLLBACK.md` để biết cách cấu hình và phục hồi.
