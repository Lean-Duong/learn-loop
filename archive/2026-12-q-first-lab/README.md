> **ĐÃ LƯU TRỮ — 2026-12-04.** Lab dừng ở giai đoạn *thiết kế + nội dung*; **chưa chạy buổi đo
> nào** (`progress.md` toàn `todo`, `results.md` chỉ có 1 dòng quan sát, `attempts/` rỗng).
> Không dùng để mở buổi học mới. Muốn dựng lại: xem `archive/README.md`.

# Lab: format học

Nhánh `lead/lab-q-first` — thử nghiệm 2 chế độ học: **learn** (vào chủ đề mới) và
**review** (ôn nhanh khi đã có nền). Main không bị chạm; xoá nhánh này là dọn sạch lab.

## Giả thuyết

- **Review (Q-first):** người đã có nền, tự trả lời trước khi xem đáp án giữ kiến thức lâu
  hơn kiểu đọc lý thuyết → ví dụ → bài tập, và tiết kiệm thời gian vì không phải đọc lại
  phần đã biết. Đo theo `PROTOCOL.md`, không theo cảm giác.
- **Learn (thử nghiệm 2026-11-25):** người mới cần hook → nền tảng → ví dụ mẫu → bài tập
  phân tầng, có cổng kiểm tra để skip phần đã biết. Chưa đo.

**Quan sát 2026-11-25:** Q-first không dùng được để học chủ đề mới (không có điểm tựa để bắt
đầu). Vì vậy tách 2 chế độ — xem `PROTOCOL.md § Phạm vi` và `results.md`.

## Hai chế độ, một chủ đề

| | `learn.md` | `review.md` |
| --- | --- | --- |
| Dùng khi | chủ đề mới, chưa có nền | đã có nền, cần ôn nhanh |
| Nội dung | bản đồ → cổng skip → hook → nền tảng → ví dụ mẫu → bài tập 3 tầng → cổng ra | câu hỏi kiểu đề; đáp án tách riêng; bí thì hỏi `hint <mã>` trong chat |
| Ví dụ | `topics/dslk/learn.md` (con trỏ, nút) | `topics/dslk/review.md` (6 bài viết hàm) |

Một chủ đề có thể có **cả hai** — `learn` để bước vào, `review` để ôn đề. Gom vào cùng thư
mục chủ đề để không có hai nơi cùng nói về một thứ.

## Cấu trúc

```
labs/q-first/
├── README.md                     # file này — luật chơi
├── CHAM-BAI.md                   # hợp đồng chấm — agent đọc trước mọi lần chấm
├── PROTOCOL.md                   # thiết kế đo + tiêu chí quyết định
├── results.md                    # log kết quả từng buổi
├── mistakes.md                   # sổ lỗi — agent cập nhật
├── progress.md                   # trạng thái — agent cập nhật
├── style/
│   └── dsa.md                    # phong cách cô Hồng — quy tắc code, đặt tên, khung từng dạng
└── topics/
    ├── dslk/                     # Danh sách liên kết đơn
    │   ├── learn.md              # học mới: con trỏ, nút (DSLK-01)
    │   ├── learn.answers.md      # đáp án + hint thang bậc
    │   ├── review.md             # ôn: 6 bài viết hàm (DSA-P2-01…20)
    │   ├── review.answers.md
    │   └── attempts/             # NGƯỜI HỌC làm việc ở đây — KHÔNG commit
    │       ├── learn-work.md
    │       ├── review-work.md
    │       └── photos/
    └── balan/                    # Ký pháp Ba Lan (infix → postfix)
        ├── review.md             # 10 câu DSA-IP-01…10
        ├── review.answers.md
        └── attempts/
            └── review-work.md
```

> Cây trên giữ đường dẫn lúc còn ở `labs/`; bản lưu trữ nằm ở `archive/2026-12-q-first-lab/`.

Nguồn nội dung: `On-thi-DSA.md` (bản in ôn thi DSA, 68 đề + đáp án) — file đính kèm phiên
làm việc, chỉ đọc, không sửa. Mỗi câu giữ nguyên mã gốc: `DSA-IP-01…` và `DSA-P2-01…`.

## Ai sửa file nào

| File / thư mục | Người sửa |
| --- | --- |
| `topics/**/learn.md`, `topics/**/review.md` | agent |
| `topics/**/*.answers.md` | agent |
| `topics/**/attempts/**` | **bạn** (agent chỉ đọc) |
| `mistakes.md`, `progress.md`, `results.md` | agent |
| `CHAM-BAI.md`, `style/**` | agent |

Tách quyền sở hữu để agent không ghi đè bài đang làm, và bạn không phải sửa file máy móc.

## Luật

1. **Khi làm bài, chỉ mở file trong `topics/<chủ đề>/attempts/`.** Đó là file duy nhất bạn
   tương tác khi học.
2. **Đáp án tách riêng.** Chỉ mở `*.answers.md` sau khi đã trả lời, hoặc khi bí quá 2 phút.
3. **Không commit bài làm.** `topics/*/attempts/` nằm trong `.gitignore`.
4. **Agent chấm ngắn.** Chat chỉ có 1 số /10 + 2 dòng (hiểu gì, mất điểm gì). Không giảng full.
   Chi tiết chỉ hiện khi bạn gõ "chi tiết". Luật chấm ở `CHAM-BAI.md`.
5. **Sai hoặc không chắc → `mistakes.md`.** Kể cả đúng nhưng đoán mò (tag `[chưa chắc]`).
6. **Tiến trình ở `progress.md`**, agent cập nhật sau mỗi lần chấm.
7. **Câu trả lời là code** → viết trong khung ` ```cpp ` có sẵn (MarkText giữ syntax
   highlight). Câu trả lời bằng lời → viết sau `> TL:`.

## Một lượt học

```
bạn:   mở topics/dslk/attempts/learn-work.md (hoặc review-work.md)
       code viết trong khung ```cpp, lời viết sau `> TL:`
       (hoặc gõ trong chat: "L01-3.3: ...", hoặc gửi ảnh + mã câu)

agent: đọc câu trả lời → chấm theo CHAM-BAI.md + style/dsa.md + *.answers.md
       └ sai  → thêm entry mistakes.md (tag + lỗi + luật nhớ), progress: wrong, Sai +1
       └ đúng → progress: ok; nếu bạn nói "chắc" hoặc đúng lại sau ≥ 1 ngày → solid
       → trả lời: `8.5/10 · ...` + 1 dòng sửa
```

**Lệnh `check`:** gõ “check” (hoặc “cập nhật”) → agent quét mọi `attempts/*-work.md`, câu nào
có bài làm mà `progress.md` còn `todo`/`wrong` thì chấm và cập nhật; mâu thuẫn thì báo lại,
không tự sửa bài.

## Chấm bài

Agent chấm theo chuỗi file sau — **không dựa vào trí nhớ phiên**:

1. `attempts/*-work.md` — đầu file có dòng trỏ tới `CHAM-BAI.md`.
2. `CHAM-BAI.md` — thang 10, 3 phần điểm (Hiểu 4 / Đúng 4 / Trình bày 2), luật công tâm.
3. `style/dsa.md` — phong cách cô: code, đặt tên, khung từng dạng P1/P2/P3.
4. `topics/<chủ đề>/*.answers.md` — chỉ lấy bước bắt buộc, không so nguyên văn.

Kết quả bạn thấy: `X/10` + 1 dòng "hiểu gì / mất điểm gì" + 1 dòng sửa. Gõ "chi tiết" để xem
bảng 3 phần và từng bước.

- **Review:** chấm ngay `X/10` + 2 dòng.
- **Learn:** từng câu ✅/❌ + 1 dòng; cuối phiên mới có 1 điểm tổng /10.
- Lệch phong cách cô **≥ 2 chỗ** (hoặc bạn gõ "theo cô") → agent kèm bản viết lại ngắn.
- `progress.md` chỉ giữ `todo/ok/wrong/solid/skip` — không thêm cột điểm.

**Quên edge case ≠ không hiểu** — trừ ở phần Đúng, không đụng phần Hiểu. Chi tiết ở
`CHAM-BAI.md § 1`.

Môn khác DSA: thêm `style/<môn>.md` cùng cấu trúc, `CHAM-BAI.md` không phải sửa.

## Trạng thái

| Mã | Nghĩa |
| --- | --- |
| `todo` | chưa làm |
| `ok` | đã làm, đúng lần đầu |
| `wrong` | đã làm sai — có entry trong `mistakes.md` |
| `solid` | đã chắc: đúng lại sau ≥ 1 ngày, hoặc tự đánh giá chắc |
| `skip` | cổng learn đúng cả 2 → bỏ qua phần đó (chưa từng luyện) |

## Cách trả lời

**Kênh chính — file:** mở `topics/<chủ đề>/attempts/*-work.md`. Xong một câu hoặc cả loạt
thì nói “chấm”.

**Kênh chat:** `DSA-P2-15: <code>` hoặc `L01-3.3: <lời>`.

**Kênh ảnh:** gửi ảnh + mã câu → agent lưu `topics/<chủ đề>/attempts/photos/<mã>_YYYYMMDD_01.jpg`,
đọc ảnh, chấm; nếu sai thì link ảnh trong entry `mistakes.md`.

## Một entry lỗi (đủ để thành card Anki sau này)

```md
## 2026-11-25 · DSA-P2-15 · [kiến thức]
- **Câu:** xóa phần tử đầu DSLK đơn
- **Tôi làm:** ...
- **Đúng:** ...
- **Vì sao sai:** ...
- **Luật nhớ:** ...
- **Ảnh:** `topics/dslk/attempts/photos/...` (nếu có)
```

Tag: `[kiến thức]` `[trình bày]` `[bất cẩn]` `[chưa chắc]`.
`Câu` + `Luật nhớ` là nguyên liệu card. Khi có ≥ 20 entry mới viết script xuất Anki theo
`data/deck-schema.md` — chưa làm bây giờ.

## Sau này

Nếu format này thắng và muốn đưa nội dung vào `docs/`, phải theo `AGENTS.md`: tiếng Anh,
tag `[strong]/[moderate]/[practice]`, thêm nguồn vào `docs/10-sources.md`. Lab thì miễn.
