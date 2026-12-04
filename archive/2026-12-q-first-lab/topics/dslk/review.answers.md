# B — Danh sách liên kết đơn — đáp án

> Chỉ mở sau khi đã trả lời (hoặc bí quá 2 phút). Nguồn: `On-thi-DSA.md` §B, dòng 1539–1901.
> Đề dùng chung: `struct nut { int dulieu; nut *sau; };` và `struct danhsach { nut *dau, *cuoi; };`

## DSA-P2-01 — Đếm phần tử dương · O(n)

```cpp
int demDuong(danhsach L) {
    int dem = 0;
    nut *p = L.dau;
    while (p != NULL) {
        if (p->dulieu > 0) dem++;
        p = p->sau;
    }
    return dem;
}
```

**Vì sao đúng:** chỉ đọc danh sách nên truyền tham trị `danhsach L`; một lượt duyệt, mỗi nút
kiểm tra O(1), không cấp phát gì.

**Lỗi thường gặp:**
- Để `p = p->sau` ngoài `while` → lặp vô hạn ở nút đầu.
- `return dem++;` → trả về giá trị **trước khi** cộng.
- Quên `int dem = 0;`.

## DSA-P2-05 — Tổng các phần tử · O(n)

```cpp
long long tong(danhsach L) {
    long long s = 0;
    nut *p = L.dau;
    while (p != NULL) {
        s = s + p->dulieu;
        p = p->sau;
    }
    return s;
}
```

**Vì sao đúng:** một lượt duyệt, mỗi nút một phép cộng; `long long` tránh tràn khi cộng
nhiều số `int`; danh sách rỗng trả về `0` mà không cần `if` riêng.

**Lỗi thường gặp:**
- Dùng `int s` → tràn khi tổng vượt `2^31-1`.
- Quên khởi tạo `s = 0` → cộng vào rác.

## DSA-P2-11 — Giá trị lớn nhất · O(n)

```cpp
int timMax(danhsach L) {
    if (L.dau == NULL) return 0;         // danh sách rỗng
    int max = L.dau->dulieu;
    nut *p = L.dau->sau;
    while (p != NULL) {
        if (p->dulieu > max) max = p->dulieu;
        p = p->sau;
    }
    return max;
}
```

**Vì sao đúng:** `max` khởi tạo bằng dữ liệu nút đầu nên đúng cả khi mọi phần tử âm; kiểm
tra rỗng trước khi đọc `L.dau->dulieu` để không truy cập con trỏ NULL.

**Lỗi thường gặp:**
- `int max = 0;` → dãy toàn số âm cho kết quả sai (ra `0`).
- Bỏ `if (L.dau == NULL)` → sập khi danh sách rỗng.
- Cho `p` bắt đầu từ `L.dau` rồi so sánh với chính `max` — không sai kết quả nhưng thừa 1 bước.

## DSA-P2-15 — Xóa phần tử đầu · O(1)

```cpp
void xoaDau(danhsach &L) {
    if (L.dau == NULL) return;               // 1. rỗng thì thôi
    nut *q = L.dau;                          // 2. giữ nút sẽ xóa
    L.dau = q->sau;                          // 3. nối dây mới
    if (L.dau == NULL) L.cuoi = NULL;        //    xóa nút duy nhất
    delete q;                                // 4. giải phóng
}
```

**Vì sao đúng:** chỉ đổi con trỏ `dau`, không duyệt → O(1); truyền `danhsach &L` vì có sửa
cấu trúc; nút duy nhất bị xóa thì `cuoi` cũng phải về `NULL`.

**Lỗi thường gặp:**
- `delete q` **trước** khi nối `L.dau = q->sau` → dùng bộ nhớ đã giải phóng.
- Quên nhánh `L.cuoi = NULL` → `cuoi` trỏ vào nút đã xóa, lần sau sập.
- Truyền tham trị `danhsach L` → sửa trên bản sao, danh sách gốc không đổi.

## DSA-P2-16 — Xóa phần tử cuối · O(n)

```cpp
void xoaCuoi(danhsach &L) {
    if (L.dau == NULL) return;               // danh sách rỗng
    if (L.dau == L.cuoi) {                   // chỉ có 1 nút
        delete L.dau;
        L.dau = L.cuoi = NULL;
        return;
    }
    nut *p = L.dau;
    while (p->sau != L.cuoi) p = p->sau;     // dừng ở nút áp cuối
    nut *q = L.cuoi;                         // giữ nút sẽ xóa
    p->sau = NULL;                           // nối dây mới
    L.cuoi = p;
    delete q;                                // giải phóng
}
```

**Vì sao đúng:** DSLK đơn không lùi được nên phải duyệt tới nút áp cuối → O(n); trường hợp
1 nút tách riêng vì khi đó không có nút áp cuối.

**Lỗi thường gặp:**
- Không tách trường hợp 1 nút → vòng `while` không chạy, xử lý sai.
- Điều kiện dừng viết `p->sau != NULL` → dừng ở nút cuối, mất nút áp cuối.
- `delete q` rồi mới gán `L.cuoi = p` (không sai thứ tự bộ nhớ nhưng dễ quên cập nhật).

## DSA-P2-20 — Đảo ngược danh sách · O(n)

```cpp
void daoNguoc(danhsach &L) {
    nut *truoc = NULL, *p = L.dau, *sau;
    L.cuoi = L.dau;                          // nút đầu cũ thành cuối mới
    while (p != NULL) {
        sau = p->sau;                        // giữ nút kế
        p->sau = truoc;                      // quay mũi nối
        truoc = p;                           // tiến 2 con trỏ
        p = sau;
    }
    L.dau = truoc;                           // đầu mới là nút cuối cũ
}
```

**Vì sao đúng:** mỗi nút đổi đúng một mũi nối, một lượt duyệt → O(n); `L.cuoi = L.dau` phải
làm **trước** khi `L.dau` bị đổi; `sau` giữ phần còn lại của danh sách trước khi ghi đè.

**Lỗi thường gặp:**
- Ghi `p->sau = truoc` trước khi lưu `sau = p->sau` → mất phần sau danh sách.
- Chỉ cập nhật `L.dau`, quên `L.cuoi` → lỗi nặng, in/xóa cuối sai.
- Truyền tham trị `danhsach L` → `L.dau` mới không thoát ra ngoài.

---

## Chưa chuyển sang format lab

| ID | Đề | Dòng nguồn |
| --- | --- | --- |
| DSA-P2-02 | Đếm phần tử âm | 1557–1570 |
| DSA-P2-03 | Đếm chẵn dương | 1573–1586 |
| DSA-P2-04 | Đếm lẻ âm | 1589–1602 |
| DSA-P2-06 | Tổng phần tử chẵn | 1621–1634 |
| DSA-P2-07 | Tổng phần tử lẻ | 1637–1650 |
| DSA-P2-08 | Tổng chia hết 5 | 1653–1666 |
| DSA-P2-09 | Tổng không chia hết 5 | 1669–1682 |
| DSA-P2-10 | Trung bình cộng chia hết 3 | 1685–1700 |
| DSA-P2-12 | Giá trị nhỏ nhất | 1720–1734 |
| DSA-P2-13 | In phần tử không chia hết 7 | 1737–1749 |
| DSA-P2-14 | In phần tử lẻ âm | 1752–1764 |
| DSA-P2-17 | Xóa tại vị trí k | 1802–1818 |
| DSA-P2-18 | Chèn x sau y đầu tiên | 1821–1835 |
| DSA-P2-19 | Sắp xếp tăng dần (đổi dữ liệu) | 1838–1851 |
| DSA-P2-21 | DSLK đôi — chèn sau q | 1872–1886 |
| DSA-P2-22 | DSLK đôi — chèn trước q | 1889–1900 |
