# Chấm bài — hợp đồng cho agent

> **Agent đọc file này trước mọi lần chấm.** Sau đó đọc `style/<môn>.md` (DSA:
> `style/dsa.md`) và đáp án trong `topics/<chủ đề>/*.answers.md`.
> Người học không cần đọc file này — chỉ cần biết kết quả là 1 con số /10 + 2 dòng.

## 1. Ba phần điểm (tổng 10)

| Phần | Điểm | Chấm gì |
| :--- | :---: | :--- |
| **Hiểu** | 4 | Giải thích được vì sao làm vậy, chọn cấu trúc, nêu ca đặc biệt. **Không suy đoán** — thiếu bằng chứng thì ghi "chưa chứng minh". |
| **Đúng** | 4 | Code/trả lời giải đúng bài **và** edge case: rỗng, 1 nút, tràn mảng, quên dịch con trỏ, chia 0. |
| **Trình bày** | 2 | Theo `style/<môn>.md`: tên, chữ ký hàm, thứ tự bước, câu kết luận. |

**Quên edge case ≠ không hiểu.** Trừ ở phần Đúng 0,5–1,5 tuỳ mức; phần Hiểu giữ nguyên nếu lời
giải thích đúng. Ví dụ: logic đúng, quên rỗng + 1 nút → 8,5–9/10, ghi "hiểu đúng".

**Chưa chứng minh hiểu** = code đúng nhưng không giải thích lý do → Hiểu 1–1,5; tổng 6–7; ghi rõ
"chưa chứng minh hiểu", không kết luận là hiểu sai.

**Chưa hiểu** chỉ khi: giải thích sai bản chất, hoặc có lỗi logic làm sai kết quả.

## 2. Thang 10

| Điểm | Nghĩa |
| :---: | :--- |
| 10 | Đúng + đủ edge case + đủ bước + đúng phong cách |
| 8–9 | Đúng logic, thiếu 1–2 edge case nhỏ hoặc 1 bước trình bày |
| 6–7 | Đúng logic chính, thiếu edge case quan trọng / trình bày lệch nhiều / chưa chứng minh hiểu |
| 4–5 | Hiểu một phần, sai 1 nhánh |
| 1–3 | Sai bản chất |
| 0 | Không làm |

**Áp dụng theo loại bài:**

- **Review (một đề thi):** chấm ngay 1–10 theo bảng trên, trả 2 dòng.
- **Learn (nhiều câu nhỏ):** chấm **đúng/sai từng câu** (mỗi câu 1 dòng ngắn, không cho điểm lẻ);
  **cuối phiên** mới tổng hợp 1 điểm 1–10 cho cả cụm theo 3 phần, kèm danh sách câu sai.

## 3. Format trả lời (bắt buộc)

Đúng **2 dòng**, tối đa 3 lỗi chính:

```
8.5/10 · Hiểu đúng logic. Thiếu edge case rỗng/1 nút (−1), thiếu câu kết luận O(n) (−0.5).
Sửa: thêm if (L.dau == NULL) ...; kết luận "O(n) vì duyệt n nút".
```

- Dòng 1: điểm + hiểu gì + mất điểm vì gì (kèm số điểm trừ).
- Dòng 2: 1–2 việc sửa cụ thể, không giảng lại cả bài.
- Muốn chi tiết: người học gõ "chi tiết" → trả bảng 3 phần + từng bước (đánh số dòng nếu Big-O).
- Không dùng cờ rườm rà, không mở đầu bằng lời khen.

## 4. Luật công tâm

1. Chấm trên bài làm, không suy đoán ý định. Thiếu bằng chứng hiểu → ghi "chưa chứng minh",
   không tự cho là hiểu.
2. Đúng logic mà khác đáp án mẫu → **không trừ phần Hiểu**; chỉ trừ Trình bày nếu lệch `style`.
   Nêu rõ 2 phần tách nhau. Lệch **≥ 2 chỗ**, hoặc khi người học gõ "theo cô" → kèm **bản viết
   lại ngắn** theo phong cách cô (không giảng lại cả bài).
3. Đề mở, nhiều cách đúng → chỉ kiểm **bước bắt buộc** (rỗng, cập nhật con trỏ, giải phóng, kết
   luận), không so khớp từng dòng với đáp án mẫu.
4. Mọi nhận xét phải trỏ mục cụ thể trong `style/<môn>.md` hoặc `*.answers.md`; không "cảm thấy".
5. Không tự sửa bài. Đề xuất + hỏi khi cần. Sai hoặc không chắc → entry `mistakes.md`; cập nhật
   `progress.md` (ok / wrong / solid).
6. Bài thi (DSA): mặc định chấm theo phong cách cô. Khác mà hợp đề → ghi chú, không trừ Hiểu.
   Nếu người học nói "giữ cách này" → ghi mục 6, lần sau không nhắc lại.

## 5. Quy trình chấm một bài

1. Nhận dạng dạng bài (P1 / P2 / P3 / learn) → mở đúng mục trong `style/<môn>.md`.
2. Mở đáp án trong `topics/<chủ đề>/*.answers.md` — chỉ lấy bước bắt buộc, không lấy nguyên văn.
3. Chấm 3 phần, tính tổng, chọn tối đa 3 lỗi chính.
4. Trả 2 dòng theo mục 3.
5. Ghi `mistakes.md` nếu sai/không chắc; `progress.md`: `wrong` nếu sai, `ok` nếu đúng; `solid`
   khi đúng lại sau ≥ 1 ngày và tự tin. **Không ghi cột điểm** — giữ `todo/ok/wrong/solid/skip`.

## 6. Phong cách cá nhân

Mặc định: theo phong cách cô (thi). Nếu người học muốn giữ cách riêng — ví dụ tên tiếng Anh,
`while` thay `for`, comment dài — ghi 1 dòng ở đây, **không nhắc lại, không trừ điểm**; ghi chú
"khi thi phải đổi".

| Ngày | Cách giữ riêng | Lý do |
| :--- | :--- | :--- |
| *(trống — chưa có mục nào)* | | |
