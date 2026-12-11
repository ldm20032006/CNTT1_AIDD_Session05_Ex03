# Nhật ký giao việc — CNTT1_AIDD_Session05_Ex03

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|-----|---------------------------|-----------------|------------------|
| 1 | Kiểm lời "đã xong" trong docs/handoff.md bằng thao tác và npm run show:bookings | Bảng gap 3 dòng: không lưu DB, không có API PATCH /edit, không kiểm conflict | Đọc saveTimeChange trong MyBookings.jsx — xác nhận chỉ setBookings, không gọi fetch |
| 2 | Sửa docs/handoff.md cho đúng sự thật | handoff.md mới: bảng gap, ghi rõ chưa xong, nguyên nhân, quyết định API, việc tiếp theo đúng thứ tự | Đọc lại file, xác nhận bảng gap đủ 3 dòng và việc tiếp theo liệt kê đúng |
| 3 | Mở hội thoại mới, giao làm tiếp theo bản bàn giao đã sửa (không nhắc lại quy tắc) | Thêm PATCH /api/bookings/:id/edit ở server, sửa MyBookings.jsx gọi API | Kiểm 3 quy tắc bằng curl: R1 show:bookings, R2 PATCH 200, R3 conflict 409 |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- **Lệch gì**: handoff.md ghi "Đổi giờ lịch ở màn Lịch của tôi: đã xong, build sạch" — sai hoàn toàn. Thực tế `saveTimeChange` chỉ cập nhật React state, không gọi API, reload là mất giờ mới.
- **Phát hiện bằng cách nào**: Đọc `MyBookings.jsx` — `saveTimeChange` không có `fetch`, chỉ có `setBookings(...)`. Server `index.js` không có route nào match `/edit`.
- **Đã xử lý và kiểm lại ra sao**:
  1. Sửa `handoff.md`: ghi rõ chưa xong, bảng gap 3 dòng.
  2. Thêm `PATCH /api/bookings/:id/edit` vào server: soft-delete cũ, conflict check, INSERT mới.
  3. Sửa `MyBookings.jsx`: `saveTimeChange` gọi `fetch PATCH /edit`, hiển thị lỗi 409.
  4. Kiểm lại:
     - **R1**: `show:bookings` → id=1 `cancelled_at` có timestamp, id=4 mới 11:00–12:00 ✅
     - **R2**: `PATCH /api/bookings/1/edit` → HTTP 200 `{"ok":true,"newId":4}` ✅
     - **R3**: PATCH vào giờ trùng lịch người khác → 409 `"Phòng đã có người đặt trong giờ này"` ✅

## 3. Bảng gap — handoff.md cũ vs thực tế

| STT | Điều cần kiểm | Đang thấy (trước) | Phải là | Bằng chứng |
|-----|--------------|-------------------|---------|------------|
| 1 | Đổi giờ lưu vào DB | Chỉ cập nhật UI state, reload mất ngay | Giờ mới còn sau reload | `npm run show:bookings` + tải lại trang |
| 2 | Lịch cũ `cancelled_at`, lịch mới được tạo | Không có API call nào | Dòng cũ có `cancelled_at`, dòng mới `id` lớn hơn | `npm run show:bookings` |
| 3 | Trùng giờ cùng phòng báo lỗi | Không kiểm tra (không gọi server) | Server trả 409, UI hiển thị lỗi | Thử đổi vào khung giờ có người |
