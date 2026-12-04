# DSLK-01 — đáp án & hint

> Chỉ mở sau khi đã trả lời (hoặc kẹt quá 3 phút và đã thử hint 1).

## Đáp án nền tảng (§3)

**L01-3.1** Nút cuối trỏ `NULL` nghĩa là **không còn nút kế** — hết danh sách. `NULL` đủ để
kết thúc vì mỗi nút chỉ nối tới đúng một nút kế; gặp `NULL` là không còn gì để đi tiếp, nên
vòng duyệt dừng an toàn.

**L01-3.2** Rỗng: `L.dau == NULL` **và** `L.cuoi == NULL`. Phân biệt với "1 nút":
`L.dau == L.cuoi` nhưng **khác** `NULL` (và nút đó có `sau == NULL`).

**L01-3.3** `p->dulieu` = `25`. Nút `12` **không** bị xóa — chỉ là `p` không còn trỏ tới nó
nữa. Muốn xóa thật phải gọi `delete` và nối lại dây (xem `DSA-P2-15`).

**L01-3.4** Đặt `p = p->sau` ngoài `while`: `p` không bao giờ đổi trong lúc lặp → nếu điều
kiện còn đúng thì **lặp vô hạn**; nếu không, chỉ xử lý được nút đầu.

**L01-3.5** DSLK đơn chỉ có liên kết **một chiều**. Muốn xóa nút cuối, phải sửa mũi nối
`sau` của nút **áp chót**; nhưng không có con trỏ nào trỏ tới nút áp chót, nên phải duyệt từ
`L.dau` tới đó → **O(n)**. Xóa đầu chỉ cần đổi `L.dau` (và `L.cuoi` nếu còn đúng 1 nút) → **O(1)**.

## Đáp án bản điền khuyết (§4)

```cpp
long long tong(danhsach L) {
    long long s = 0;         // (a)
    nut *p = L.dau;          // (b)
    while (p != NULL) {
        s = s + p->dulieu;   // (c)
        p = p->sau;          // (d)
    }
    return s;
}
```

## Tầng 1 — nhớ

**L01-5.1**
```cpp
struct nut { int dulieu; nut *sau; };
struct danhsach { nut *dau, *cuoi; };
```

**L01-5.2**
```cpp
void inTatCa(danhsach L) {
    nut *p = L.dau;
    while (p != NULL) {
        cout << p->dulieu << " ";
        p = p->sau;
    }
    cout << endl;
}
```

**L01-5.3** `L.dau = NULL; L.cuoi = NULL;`

## Tầng 2 — áp dụng

**L01-5.4** `DSA-P2-01` — xem `review.answers.md § DSA-P2-01` (đã có code + lỗi thường gặp).

**L01-5.5** `DSA-P2-05` — xem `review.answers.md § DSA-P2-05`.

> Tầng này chính là 2 bài review-work. Làm đúng ở đây thì sang đó chỉ để **ôn**, không học lại.

## Tầng 3 — chuyển giao

**L01-5.6** — hint 1: giống hệt "đếm dương", chỉ đổi điều kiện so sánh. hint 2:
`if (p->dulieu > x) dem++;`

```cpp
int demLonHon(danhsach L, int x) {
    int dem = 0;
    nut *p = L.dau;
    while (p != NULL) {
        if (p->dulieu > x) dem++;
        p = p->sau;
    }
    return dem;
}
```

**L01-5.7** — hint 1: xóa cuối phải sửa mũi nối nào? hint 2: mũi nối `sau` của nút **áp chót**;
không có con trỏ nào trỏ tới nút áp chót.

> Muốn xóa nút cuối phải cho nút áp chót trỏ `NULL`, tức là phải **tìm** nút áp chót. DSLK
> đơn không lùi được nên phải duyệt từ `L.dau` → O(n). Xóa đầu chỉ đổi `L.dau` → O(1).

## Cổng ra (§6)

**L01-6.1** — hint: đi tới khi nút hiện tại **không còn nút kế** (`p->sau == NULL`).

```cpp
void inCuoi(danhsach L) {
    if (L.dau == NULL) return;          // rỗng thì không in gì
    nut *p = L.dau;
    while (p->sau != NULL) p = p->sau;
    cout << p->dulieu;
}
```

**L01-6.2**
- `p = p->sau`: đổi **bản thân con trỏ `p`** sang nút kế — đúng, chỉ là "đi tiếp".
- `p->sau = p`: sửa **mũi nối của nút** — cho nút kế của `p` trỏ ngược lại chính `p` → tạo vòng
  tự trỏ, mất toàn bộ phần sau danh sách, duyệt sẽ lặp vô hạn.
- Quy tắc vàng khi chèn: **nối dây mới trước, cắt dây cũ sau** (nguồn: `On-thi-DSA.md` dòng 271).

---

## Chấm tự động

Gõ `L01-3.3`, `L01-5.6`… trong chat kèm câu trả lời. Mình chấm ngắn + ghi lỗi vào `mistakes.md`
nếu sai, cập nhật `progress.md` mục **Learn** (chưa có trong bảng — thêm khi bắt đầu chấm).
