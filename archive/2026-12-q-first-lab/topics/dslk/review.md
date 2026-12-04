# B — Danh sách liên kết đơn: viết hàm — ★★ · 5–10 phút/hàm

> Nguồn: `On-thi-DSA.md` PHẦN 1 §B (dòng 721–752), đáp án PHẦN 2 §B (dòng 1539–1901).
> Đề cho sẵn 2 struct, không cần khai báo lại trừ khi đề nói khác:

```cpp
struct nut { int dulieu; nut *sau; };
struct danhsach { nut *dau, *cuoi; };
```

Mỗi hàm ≤ 10 phút. Làm trong `attempts/review-work.md`, xong thì nói “chấm”. Bí quá 2 phút: gõ `hint DSA-P2-01` trong chat.

## Nhóm khởi động — đã có đáp án trong lab

### DSA-P2-01 · ★★ · 5'
Đếm số phần tử **dương** trong DSLK đơn `L`.

### DSA-P2-05 · ★★ · 5'
Tính tổng các phần tử trong DSLK đơn `L`.

### DSA-P2-11 · ★★ · 5'
Tìm giá trị **lớn nhất** trong DSLK đơn `L`.

### DSA-P2-15 · ★★ · 5'
Xóa phần tử **đầu** danh sách `L`.

### DSA-P2-16 · ★★ · 7'
Xóa phần tử **cuối** danh sách `L`.

### DSA-P2-20 · ★★ · 8'
Đảo ngược danh sách `L` — **đảo liên kết**, không đổi dữ liệu.

## Nhóm còn lại — đáp án có trong nguồn, chưa chuyển sang format lab

- **DSA-P2-02** Đếm số phần tử **âm**
- **DSA-P2-03** Đếm số phần tử **chẵn dương**
- **DSA-P2-04** Đếm số phần tử **lẻ âm**
- **DSA-P2-06** Tính tổng các phần tử **chẵn**
- **DSA-P2-07** Tính tổng các phần tử **lẻ**
- **DSA-P2-08** Tính tổng các phần tử **chia hết cho 5**
- **DSA-P2-09** Tính tổng các phần tử **không chia hết cho 5**
- **DSA-P2-10** Trung bình cộng các phần tử **chia hết cho 3** (biến thể: không chia hết cho 4)
- **DSA-P2-12** Tìm giá trị **nhỏ nhất**
- **DSA-P2-13** In các phần tử **không chia hết cho 7**
- **DSA-P2-14** In các phần tử **lẻ âm**
- **DSA-P2-17** Xóa phần tử tại **vị trí thứ k** (tính từ 1)
- **DSA-P2-18** Chèn `x` vào **sau phần tử `y` đầu tiên** gặp
- **DSA-P2-19** Sắp xếp danh sách **tăng dần** (đổi dữ liệu giữa các nút)
- **DSA-P2-21** DSLK **đôi**: chèn nút `p` vào ngay **sau** nút `q`
- **DSA-P2-22** DSLK **đôi**: chèn nút `p` vào ngay **trước** nút `q`

> Muốn làm câu nào trong nhóm này, nói mã — agent chuyển đáp án sang format lab trước.
