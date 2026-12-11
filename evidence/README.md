# Evidence

| File | Nội dung |
|------|----------|
| `r1-show-bookings.png` | `show:bookings` sau đổi giờ — id cũ có `cancelled_at`, id mới giờ mới |
| `r2-patch-edit.png` | PATCH /api/bookings/:id/edit → 200 `{"ok":true,"newId":...}` |
| `r3-conflict.png` | PATCH vào giờ trùng → 409 "Phòng đã có người đặt trong giờ này" |
