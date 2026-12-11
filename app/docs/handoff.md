# Bàn giao: đổi giờ lịch đặt phòng

## Đã xong
- UI đổi giờ ở màn "Lịch của tôi": form hiển thị, validate giờ bắt đầu/kết thúc phía client.

## Chưa xong — phát hiện khi kiểm thực tế

| STT | Điều cần kiểm | Đang thấy | Phải là | Bằng chứng |
|-----|--------------|-----------|---------|------------|
| 1 | Đổi giờ lưu vào DB | Chỉ cập nhật UI state, reload mất ngay | Giờ mới còn sau reload | `npm run show:bookings` + tải lại trang |
| 2 | Lịch cũ bị đánh `cancelled_at`, lịch mới được tạo | Không có API call nào | Dòng cũ có `cancelled_at`, dòng mới có `id` lớn hơn | `npm run show:bookings` |
| 3 | Trùng giờ cùng phòng báo lỗi | Không kiểm tra (không gọi server) | Server trả 409, UI hiển thị lỗi | Thử đổi vào khung giờ đã có người |

> **Nguyên nhân**: `saveTimeChange` trong `MyBookings.jsx` chỉ gọi `setBookings` (cập nhật state local),
> không gọi API. Server không có endpoint đổi giờ.

## Quyết định đã chốt
- Đổi giờ không sửa dòng cũ: đánh dấu hủy lịch cũ (`cancelled_at`) và tạo lịch mới.
- API đổi giờ: `PATCH /api/bookings/:id/edit` với body `{ startTime, endTime }`.
- Conflict check bỏ qua dòng đã hủy.

## Việc tiếp theo
1. **Hoàn thiện đổi giờ** (đang dở):
   - Thêm `PATCH /api/bookings/:id/edit` ở server: soft-delete dòng cũ, kiểm conflict, INSERT dòng mới.
   - `MyBookings.jsx`: gọi API thay vì chỉ cập nhật state.
2. Thêm ô tìm kiếm cho danh sách ở màn "Lịch của tôi".
