# Protocol — kiểm thử format Q-first

## Câu hỏi

Format Q-first (tự trả lời trước, đáp án tách rời) có giữ kiến thức tốt hơn format gốc
(lý thuyết trước → làm đề → xem đáp án) với chính người học này không?

## Thiết kế (n = 1, đối chứng trong cùng người)

- Hai nhánh tương đương: **A (Big-O, 7 câu, ★★)** và **E (postfix, 10 câu, ★★)**.
- Vòng 1: random nhánh nào dùng Q-first; vòng 2 đảo (ABBA), cách ≥ 1 ngày.
- Mỗi buổi: bấm giờ toàn bộ, không mở đáp án, ghi kết quả ngay vào `results.md`.

## Đo

| Biến | Cách đo |
| --- | --- |
| Thời gian | đồng hồ, phút |
| First-try | số câu tự làm đúng trước khi xem đáp án (`progress.md`) |
| Delayed | 3–7 ngày sau, làm lại 3 câu đại diện, không xem đáp án |
| Transfer | 1 câu mới cùng dạng, chưa có trong đề |

## Tiêu chí quyết định (chốt trước, không sửa sau khi thấy kết quả)

Q-first thắng nếu **delayed đúng nhiều hơn ≥ 1/3 câu** so với đối chứng, và **không chậm hơn 20%**.
Bằng nhau → giữ Q-first làm chế độ ôn tập, không làm format chính.
Thua → ghi lý do (thiếu nền? hint kém? câu quá khó?) rồi sửa format và chạy lại.

## Chống bias

- Người học biết mình đang test → chấm bằng đáp án viết trước, không tự chấm cảm tính.
- Ghi cảm giác "mệt/bực" vào `results.md` — đó là dữ liệu về dropout, không phải để bỏ qua.
- Không đổi tiêu chí sau khi đã thấy kết quả.

## Phạm vi (cập nhật 2026-11-25)

Finding từ phiên thử đầu: Q-first đo ở trên là **ôn tập sau khi đã có nền**, không phải học
mới. Khớp với lý thuyết: người mới cần ví dụ mẫu có hướng dẫn (worked-example effect
`[strong]`), người đã có nền mới hưởng lợi từ tự giải trước (expertise reversal `[strong]`).

Giả thuyết tiếp (chưa chạy, đo riêng — không trộn với phép đo Q-first):

- Chế độ **learn** cho chủ đề mới: hook → nền tảng → ví dụ mẫu → bài tập phân tầng
  (dễ → áp dụng → chuyển giao).
- Mỗi phần có **cổng kiểm tra 2 câu** (~30 giây) thay cho tự đánh giá; đúng cả 2 thì được
  skip, sai thì học phần đó. Ghi `skip` vào `progress.md` để biết cái gì chưa từng luyện.
- Đo: delayed test trên chủ đề mới, so với đọc tài liệu thường (không hook, không cổng).
