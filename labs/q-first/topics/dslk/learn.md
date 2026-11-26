# DSLK-01 — Con trỏ, nút, và vì sao `p = p->sau` đi được

> **Chế độ learn** — khác `review.md` (chế độ ôn/review).
> Nguồn: `On-thi-DSA.md` §3–§4 (dòng 189–271). Đây là bản demo cấu trúc, chưa phải nội dung chính thức.

## 0. Bản đồ note

| Mục | Nội dung | Có thể skip? |
| --- | --- | --- |
| §1 | Cổng vào — 2 câu, 30 giây | không (dùng để quyết định skip) |
| §2 | Hook — một mâu thuẫn | không |
| §3 | Nền tảng — 5 khối, mỗi khối 1 câu hỏi | nếu cổng đúng cả 2 |
| §4 | Ví dụ mẫu + bản điền khuyết | không (mẫu là điểm tựa) |
| §5 | Bài tập 3 tầng: nhớ → áp dụng → chuyển giao | tầng 1 nếu đã chắc |
| §6 | Cổng ra — 2 câu, không nhìn đáp án | không |

**Cần biết trước:** mảng là gì, truy cập `a[i]` là gì. **Không** cần biết con trỏ.
**Thời gian:** ~30 phút nếu làm hết; ~10 phút nếu cổng đúng cả 2 (skip §3, làm §4–§6).
**Cách dùng:** trả lời trong chat, gõ mã câu (`L01-1.1`, `L01-3.2`…). Sai thì mình chỉ chỗ, không giảng lại cả note.

---

## 1. Cổng vào (30 giây, không tra cứu)

**L01-1.1** Trong C++, biến `nut *p` lưu cái gì — cả nút, hay cái gì khác?

**L01-1.2** Trong DSLK đơn, muốn tới nút thứ 1000 thì phải làm gì? Tốn bao nhiêu bước?

> Đáp án cổng — chỉ xem sau khi đã trả lời:
> `1.1` địa chỉ của một nút (không phải cả nút). `1.2` đi tuần tự từ `L.dau`, qua `p->sau` từng nút một — O(n) bước.
>
> Đúng cả 2 → skip §3, xuống §4. Sai 1 câu → học §3 (nó chính là chỗ bạn thiếu).

---

## 2. Hook

Mảng chèn đầu tốn **O(n)** vì phải dồn toàn bộ phần tử. DSLK đơn chèn đầu chỉ **O(1)**.
Vậy tại sao người ta vẫn dùng mảng, và tại sao không thay hết bằng DSLK?

Viết 1–2 dòng dự đoán của bạn trước khi đọc §3. Không cần đúng — câu trả lời sẽ chốt ở §4.

---

## 3. Nền tảng

### 3.1 Nút (node): dữ liệu + một mũi nối

```cpp
struct nut {
    int dulieu;   // dữ liệu
    nut *sau;     // địa chỉ của nút kế tiếp
};
```

Một nút **không** chứa nút kế bên trong nó — nó chỉ chứa **địa chỉ** của nút kế. Đó là lý do
không viết được `nut sau;` (struct chứa chính nó sẽ có kích thước vô hạn), nhưng viết được
`nut *sau` (con trỏ chỉ là một con số địa chỉ, kích thước cố định).

**L01-3.1** Nếu nút cuối cùng trỏ `NULL`, điều đó nói gì? Và vì sao `NULL` là đủ để kết thúc?

### 3.2 Danh sách: hai con trỏ, một quy ước

```cpp
struct danhsach {
    nut *dau, *cuoi;   // con trỏ kép: đầu và cuối
};
```

```
L.dau ──► [12|●] ──► [25|●] ──► [38|NULL]
                                  ▲
L.cuoi ───────────────────────────┘
```

- **Rỗng:** `L.dau = NULL`, `L.cuoi = NULL`.
- **1 nút:** `L.dau == L.cuoi`, nút đó có `sau = NULL`.
- Có `cuoi` để thêm cuối đạt **O(1)** thay vì duyệt O(n).

**L01-3.2** Danh sách rỗng: `L.dau` và `L.cuoi` bằng gì? Làm sao phân biệt rỗng với "1 nút"?

### 3.3 Con trỏ: `p->sau` nghĩa là gì

`nut *p` giữ **địa chỉ** một nút. Toán tử `->` nghĩa là: *"đi tới địa chỉ đó, lấy trường này"*.

- `p->dulieu` → giá trị nằm ở nút `p` đang trỏ.
- `p->sau` → **địa chỉ** của nút kế.
- `p = p->sau` → gán địa chỉ đó ngược lại vào `p`: `p` **trỏ sang** nút kế. Không phải cộng
  địa chỉ, không phải copy nút — chỉ là đổi chỗ `p` đang nhìn.

**L01-3.3** `p` đang trỏ nút `12`. Sau `p = p->sau`, `p->dulieu` là gì? Nút `12` có bị xóa không?

### 3.4 Duyệt: mẫu duy nhất cần thuộc

```cpp
nut *p = L.dau;              // bắt đầu từ nút đầu
while (p != NULL) {          // còn nút thì còn làm
    // xử lý p->dulieu ở đây
    p = p->sau;              // sang nút kế — PHẢI nằm trong vòng lặp
}
```

**L01-3.4** Vì sao `p = p->sau` phải nằm **trong** `while`? Nếu đặt ngoài thì chuyện gì xảy ra?

### 3.5 Cái giá phải trả

| Thao tác | Mảng | DSLK đơn |
| --- | --- | --- |
| Truy cập phần tử thứ `i` | **O(1)** | **O(n)** |
| Chèn / xóa đầu | O(n) | **O(1)** |
| Xóa cuối | O(1) | **O(n)** |
| Bộ nhớ | liền khối, không phụ trội | phân tán trên heap, thêm 1 con trỏ/nút |

**L01-3.5** Vì sao **xóa cuối** DSLK đơn là O(n), trong khi **xóa đầu** chỉ O(1)?

---

## 4. Ví dụ mẫu — đếm phần tử dương

```cpp
int demDuong(danhsach L) {
    int dem = 0;                 // 1. biến đếm, khởi tạo 0
    nut *p = L.dau;              // 2. p bắt đầu ở nút đầu
    while (p != NULL) {          // 3. còn nút thì lặp
        if (p->dulieu > 0) dem++; // 4. xử lý dữ liệu của nút đang xét
        p = p->sau;              // 5. sang nút kế (trong vòng lặp)
    }
    return dem;                  // 6. trả kết quả
}
```

Đọc lại 6 dòng và tự trả lời: chỗ nào là "khởi tạo", chỗ nào là "điều kiện dừng", chỗ nào là
"bước tiến"? Ba thứ đó là toàn bộ mẫu duyệt.

**Trả lời hook:** mảng giữ được truy cập `O(1)` và bộ nhớ liền khối; DSLK đổi lấy chèn/xóa
đầu `O(1)` nhưng mất truy cập trực tiếp và tốn thêm con trỏ mỗi nút. Không cái nào "tốt hơn" —
chọn theo thao tác nào chiếm nhiều thời gian nhất.

**Bản điền khuyết** — tính tổng, điền 4 chỗ trống:

```cpp
long long tong(danhsach L) {
    long long s = ____;          // (a)
    nut *p = ____;               // (b)
    while (p != NULL) {
        s = s + ____;            // (c)
        p = ____;                // (d)
    }
    return s;
}
```

---

## 5. Bài tập 3 tầng

### Tầng 1 — nhớ (2 phút)

**L01-5.1** Viết lại `struct nut` và `struct danhsach` từ trí nhớ.
**L01-5.2** Viết vòng duyệt in toàn bộ phần tử.
**L01-5.3** Danh sách rỗng thì `dau`, `cuoi` bằng gì?

### Tầng 2 — áp dụng (không nhìn mẫu)

**L01-5.4** Viết hàm đếm phần tử **dương** (`DSA-P2-01`).
**L01-5.5** Viết hàm tính **tổng** các phần tử (`DSA-P2-05`).

### Tầng 3 — chuyển giao

**L01-5.6** Viết hàm đếm các phần tử **lớn hơn `x`** (x truyền vào) — chưa có trong đề gốc.
**L01-5.7** Bằng lời, 2–3 câu: vì sao xóa đầu `O(1)` còn xóa cuối `O(n)`?

Kẹt quá 3 phút: gõ `hint L01-5.6` trong chat (hint 1 = khái niệm, hint 2 = dòng code).

---

## 6. Cổng ra (2 phút, không nhìn đáp án)

**L01-6.1** Viết hàm in **phần tử cuối cùng** mà **không dùng** `L.cuoi`.
**L01-6.2** `p = p->sau` và `p->sau = p` khác nhau thế nào? Câu nào làm hỏng danh sách?

Xong §6 rồi mới mở `learn.answers.md`.

---

## 7. Sau note này

- Làm được tầng 2 → sang `attempts/review-work.md` làm 6 bài B như bài **ôn**, không cần học lại.
- Vẫn sai tầng 2 → quay lại §4, đừng nhảy sang bài khó.
- Note này là demo của chế độ learn; nếu cấu trúc ổn, mình nhân ra cho các chủ đề khác (stack/queue, BST, Big-O).
