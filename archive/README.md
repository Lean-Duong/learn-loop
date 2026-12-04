# Archive — lab đã đóng

Không sửa, không dùng để học. Giữ nguyên nội dung để tra lại và để không lặp lại sai.

| Lab | Thời gian | Trạng thái khi đóng | Vì sao đóng |
| --- | --- | --- | --- |
| [`2026-12-q-first-lab/`](2026-12-q-first-lab/README.md) | 2026-11-25 → 2026-12-04 | Thiết kế + nội dung xong (2 chủ đề, hợp đồng chấm, protocol đo); **chưa đo** | Chủ dừng để chuyển sang phiên test khác; format chưa được kiểm chứng |

## Mở lại một lab

```powershell
git mv archive/2026-12-q-first-lab labs/q-first
```

Rồi mở lại các thư mục `topics/*/attempts/` (không commit — xem `.gitignore`), chạy vòng 1 theo
`PROTOCOL.md` trong lab. Khi đóng lại: `git mv` về `archive/<YYYY-MM>-<tên>/` và thêm dòng vào
bảng trên.
