# E — Đáp án

> Chỉ mở sau khi đã trả lời. Nguồn: `On-thi-DSA.md`, mục E / PHẦN 2.

## DSA-IP-01 — `A + B * C` → hậu tố

Quy ước: `^` = 3 > `* /` = 2 > `+ -` = 1; gặp `)` thì lấy ra đến `(`.

| Bước | Token | Stack | Output | Giải thích |
| :-: | :--- | :--- | :--- | :--- |
| 1 | `A` | (rỗng) | `A` | toán hạng → ra Output |
| 2 | `+` | `+` | `A` | stack rỗng → đẩy `+` |
| 3 | `B` | `+` | `A B` | toán hạng → ra Output |
| 4 | `*` | `+ *` | `A B` | `*` (2) > `+` (1) → đẩy `*` |
| 5 | `C` | `+ *` | `A B C` | toán hạng → ra Output |
| 6 | hết | `+` | `A B C *` | hết biểu thức → lấy `*` ra |
| 7 | hết | (rỗng) | **`A B C * +`** | lấy nốt `+` → kết quả |

**Kết quả:** `A B C * +`

**Vì sao:** `*` ưu tiên cao hơn `+` nên `B * C` phải ra Output trước; `+` nằm dưới `*` trong
stack nên ra sau cùng.

**Lỗi thường gặp:**
- Hết biểu thức mà quên lấy nốt phần còn lại trong stack → thiếu `+`.
- Đẩy toán tử có ưu tiên thấp hơn lên trên (không pop trước) → sai thứ tự.

## DSA-IP-02 — tính giá trị `2 3 * 4 9 5 - 1 + * 2 / +`

Quét trái → phải: toán hạng đẩy vào stack; toán tử lấy 2 phần tử đỉnh, tính, đẩy kết quả.
Phần tử lấy ra **trước** là số bị trừ / bị chia.

| Bước | Token | Stack (đáy→đỉnh) | Việc làm |
| :-: | :--- | :--- | :--- |
| 1 | `2` | `2` | đẩy 2 |
| 2 | `3` | `2 3` | đẩy 3 |
| 3 | `*` | `6` | lấy 3, 2 → `2 * 3 = 6`, đẩy 6 |
| 4 | `4` | `6 4` | đẩy 4 |
| 5 | `9` | `6 4 9` | đẩy 9 |
| 6 | `5` | `6 4 9 5` | đẩy 5 |
| 7 | `-` | `6 4 4` | lấy 5, 9 → `9 - 5 = 4`, đẩy 4 |
| 8 | `1` | `6 4 4 1` | đẩy 1 |
| 9 | `+` | `6 4 5` | lấy 1, 4 → `4 + 1 = 5`, đẩy 5 |
| 10 | `*` | `6 20` | lấy 5, 4 → `4 * 5 = 20`, đẩy 20 |
| 11 | `2` | `6 20 2` | đẩy 2 |
| 12 | `/` | `6 10` | lấy 2, 20 → `20 / 2 = 10`, đẩy 10 |
| 13 | `+` | `16` | lấy 10, 6 → `6 + 10 = 16` |
| — | hết | — | **Giá trị = 16** |

**Kết quả:** `16`

**Lỗi thường gặp:**
- Đảo thứ tự hai toán hạng ở `-` và `/` (lấy sai số bị trừ / bị chia).
- Quên đẩy kết quả trở lại stack sau mỗi phép.

## DSA-IP-03 — chưa chuyển

Nguồn: `On-thi-DSA.md`, mục DSA-IP-03 (đáp án gốc). Chuyển khi tới câu này.

## DSA-IP-04 — chưa chuyển

Nguồn: `On-thi-DSA.md`, mục DSA-IP-04.

## DSA-IP-05 — chưa chuyển

Nguồn: `On-thi-DSA.md`, mục DSA-IP-05.

## DSA-IP-06 — chưa chuyển

Nguồn: `On-thi-DSA.md`, mục DSA-IP-06.

## DSA-IP-07 — chưa chuyển

Nguồn: `On-thi-DSA.md`, mục DSA-IP-07. Dạng 2 bước: chuyển hậu tố rồi tính giá trị.

## DSA-IP-08 — chưa chuyển

Nguồn: `On-thi-DSA.md`, mục DSA-IP-08.

## DSA-IP-09 — chưa chuyển

Nguồn: `On-thi-DSA.md`, mục DSA-IP-09.

## DSA-IP-10 — chưa chuyển

Nguồn: `On-thi-DSA.md`, mục DSA-IP-10.
