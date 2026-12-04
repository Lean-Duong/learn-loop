# Phong cách chấm DSA — cô Hồng (HDU K28B)

> Trích quy tắc từ `E:\GitHub\hdu\kho-tai-lieu-CNTT-HDU\_On-thi\DSA\03-Tong-hop\00-Trong-tam\02-Phong-cach-lam-bai-cua-co.md` và `03-Mau-bai-khung-trinh-bay.md` (chỉ đọc, không sửa).
> Dùng mỗi lần chấm bài DSA. Nguyên tắc gốc: **có bước → có điểm**; chỉ ghi đáp số không lập luận mất 70–100% điểm câu b.

## 1. Quy ước code (bắt buộc khi thi)

| Quy tắc | Đúng | Cấm |
| :--- | :--- | :--- |
| Header | `#include <bits/stdc++.h>` | tách `iostream` riêng |
| Struct | `struct nut { int dulieu; nut *sau; };` — không cần `typedef` | `class`, `std::list`, `vector` |
| Danh sách | `struct danhsach { nut *dau, *cuoi; };` — quản lý **cả 2 con trỏ** | chỉ 1 con trỏ `head` |
| Con trỏ rỗng | `NULL` | `nullptr` |
| Xóa nút | lưu `q` → nối dây mới → `delete q` | `delete` sau khi đã gán `NULL` |
| Duyệt | `while (p != NULL) { ...; p = p->sau; }` — `p = p->sau` trong while | for lồng con trỏ, quên dịch con trỏ |
| Tham số | hàm đổi cấu trúc → `danhsach &L`; hàm chỉ đọc → `danhsach L` | dùng lộn ngược |
| Hoán vị | biến `temp` | `swap()` STL |
| Chỉ số | **1-based**: `for (int i = 1; i <= n; i++)` | 0-based khi đề nói vị trí |

## 2. Đặt tên (chỗ hay mất điểm nhất)

| Thành phần | Đúng khi thi | Cấm |
| :--- | :--- | :--- |
| Hàm | tiếng Việt không dấu, thường, liền: `taodanhsach`, `taonut`, `themvaodau`, `themvaocuoi`, `xoadau`, `xoacuoi`, `xoavtk`, `nhap`, `xuat` | `insert_at`, `pushFront`, `countNodes` |
| Struct | `nut`, `danhsach` | `Node`, `List` |
| Trường | `dulieu`, `sau`, `dau`, `cuoi` | `data`, `next`, `head`, `tail` |
| Biến tạm | chấp nhận ngắn: `p`, `q`, `temp`, `s`, `dem`, `max` | `_` trong tên, camelCase |

> **Vở ghi trong lớp dùng tiếng Anh** (`Node/next/head`, `insertNode`) — chỉ để hiểu ý tưởng và thứ tự nối dây. **Thi theo bảng trên.** Nếu bài làm dùng tên tiếng Anh: trừ Trình bày, không trừ Hiểu; nhắc 1 lần "khi thi đổi tên".

## 3. Khung từng dạng

### P1 — phân tích đoạn chương trình (câu a 3–4 đ, câu b 6–7 đ)

**a)** Đúng 1 câu:
> "Đoạn chương trình trên thực hiện công việc: **[Hành động] [Đối tượng] [Điều kiện lọc]** trong **[cấu trúc dữ liệu]**, kết quả lưu vào biến `…`."

Đủ ý: đúng thuật ngữ, có nơi lưu kết quả, có kích thước (`m×n`). Viết lan man bị gạch.

**b)** Đủ 4 bước, không bỏ bước:
1. Chép lại code + **đánh số dòng** `(1), (2), (3)…`.
2. Chi phí từng dòng: khởi tạo `O(1)`; vòng ngoài `O(m)`; vòng trong `O(n)`; thân `if` `O(1)`.
3. Lập biểu thức `T(m, n) = 1 + m·n·1 = 1 + m·n` (giữ cả số 1 của lệnh khởi tạo).
4. **Quy về một biến**: với `m×n`, lập luận `m` và `n` cùng bậc, coi `m ≈ n` ⇒ `m·n = n²`.
5. Kết luận đúng 1 dòng: **"Vậy độ phức tạp tính toán của đoạn chương trình là: O(n²)."**

Best/worst: **chỉ** khi có dừng sớm (`while`, `break`, `return` giữa vòng, tìm kiếm). Vòng `for` duyệt đủ `n` lần thì chỉ có một trường hợp — viết best/worst là sai.

### P2 — viết hàm trên DSLK đơn

1. Chữ ký đúng: đổi cấu trúc → `danhsach &L`; chỉ đọc → `danhsach L`.
2. **Luôn** có `if (L.dau == NULL) return …;` — quên mất 0.25 đ.
3. Duyệt: `nut *p = L.dau; while (p != NULL) { …; p = p->sau; }`.
4. Xóa: lưu `q` → nối dây → `delete q`; xóa nút duy nhất thì `L.cuoi = NULL`.
5. Kết luận 1 câu: "Độ phức tạp của hàm là **O(n)** vì duyệt qua `n` nút." (hoặc `O(1)` nếu chỉ đổi con trỏ).

### P3 — mô phỏng Stack / Queue trên mảng

- Mảng **10 ô `0 → 9`**, luôn vẽ đủ 10 ô kể cả ô trống.
- Chữ cái = PUSH; `*` = POP (lấy ra + in).
- Bảng **"Nội dung"**, mỗi **cụm thao tác** là 1 ô (gộp thao tác liên tiếp cùng loại → chuỗi 7 thao tác chỉ tốn 3 ô, không phải 7).
- Mỗi ô 3 phần đúng thứ tự: (1) tiêu đề cụm kiểu cô "– Đẩy lần lượt các chữ cái Đ, A, I vào"; (2) hình mảng 10 ô + mũi tên `Top` (stack) hoặc `front`/`back` (queue); (3) `Output:` **cộng dồn** từ đầu đến cụm đó.
- Stack: `Top`. Queue: `front` + `back`, **không nối vòng** — `back` chạm ô 9 là đầy.
- Tràn: **không nhận, dữ liệu mất**, `Top`/`back` giữ nguyên, không báo lỗi; ghi rõ trong ô bảng.
- Đề không in sẵn bảng → tự kẻ.

## 4. Cạm bẫy trừ điểm

| Bẫy | Xử lý đúng |
| :--- | :--- |
| Best/worst cho vòng duyệt đủ `n` lần | Chỉ 1 trường hợp; viết best/worst là sai |
| Kết luận còn `m`, `Max(m,n)` mà không lập luận `m ≈ n` | Trừ bước lập luận |
| Quên cập nhật `Top` / `front` / `back` sau cụm | Mỗi ô bắt buộc có mũi tên đúng ô hiện tại |
| `Output` ghi riêng từng cụm | Luôn cộng dồn |
| Xóa nút bằng `delete p` sau `p = NULL` | Lưu `q` trước, nối dây, rồi `delete q` |
| Phép `^` | Có trong chương trình; mức 3 (cao nhất); **kết hợp trái** → `a^b^c` = `a b ^ c ^` |
| Phép `/` | Chia nguyên, đề chọn số chia hết; không viết số thập phân |
| Số âm | Viết liền `-2`, không tách `0 2 -` |

## 5. Nguồn

- `E:\GitHub\hdu\kho-tai-lieu-CNTT-HDU\_On-thi\DSA\03-Tong-hop\00-Trong-tam\02-Phong-cach-lam-bai-cua-co.md`
- `…\00-Trong-tam\03-Mau-bai-khung-trinh-bay.md`
- `…\00-Trong-tam\01-Ngan-hang-de.md` (mã đề), `04-Dap-an-full.md` (đáp án đầy đủ)
