# Phân tích lỗi: báo cáo số phép so sánh

## 1. Mỗi dòng dem += 1 đang đếm gì

| Hàm | Vị trí bộ đếm | Thực ra đếm |
|---|---|---|
| Selection | Sau vòng lặp trong | Đếm số lượt của vòng ngoài, không phải từng phép so sánh. |
| Bubble | Bên trong điều kiện if | Đếm số lần đổi chỗ, bỏ qua các lần so sánh không đổi chỗ. |
| Insertion | Bên trong while | Đếm số lần dịch phần tử, bỏ qua lần so sánh cuối làm vòng lặp dừng. |

## 2. Selection trên list đã xếp

Với 5 phần tử, vòng trong chạy lần lượt 4, 3, 2, 1 lần. Tổng số phép so sánh là 4 + 3 + 2 + 1 = 10. Mã cũ chỉ tăng biến đếm 4 lần vì đặt bộ đếm sau vòng trong.

## 3. Bubble trên list gần xếp xong

Dữ liệu ban đầu: [12, 25, 18, 31, 40].

- Lượt 1: so (12,25), (25,18), (25,31), (31,40). Cặp (25,18) đổi chỗ.
- Lượt 2: so (12,18), (18,25), (25,31). Không có cặp nào đổi chỗ nên dừng.

Có 4 + 3 = 7 phép so sánh thật. Mã cũ chỉ báo 1 vì chỉ đếm lần đổi chỗ.

## 4. Insertion trên list gần xếp xong

- Chèn 25: so 12 > 25, sai nên dừng.
- Chèn 18: so 25 > 18 đúng (dịch 25), sau đó so 12 > 18 sai và dừng.
- Chèn 31: so 25 > 31 sai và dừng.
- Chèn 40: so 31 > 40 sai và dừng.

Tổng 5 phép so sánh. Mã cũ đếm 1 lần dịch ở lượt chèn 18, không đếm các lần so sánh làm vòng dừng.

## 5. Vì sao dòng xếp ngược trùng số đúng

Khi list xếp ngược, Bubble luôn đổi chỗ ở mọi phép so sánh; Insertion cũng dịch phần tử ở mọi phép so sánh và thường kết thúc do j < 0. Vì vậy số lần đổi chỗ/dịch tình cờ bằng số phép so sánh dữ liệu.

## 6. Bảng sau khi sửa và thuật toán nên dùng

| Dữ liệu | Selection | Bubble | Insertion | Gợi ý |
|---|---:|---:|---:|---|
| Đã xếp | 10 | 4 | 4 | Không cần xếp |
| Gần xếp xong | 10 | 7 | 5 | Insertion sort |
| Xáo trộn | 10 | 9 | 8 | Dùng sorted() |
| Xếp ngược | 10 | 10 | 10 | Đảo list |

## 7. Đếm thêm j >= 0

Nếu tính cả kiểm tra j >= 0 thì bộ đếm tăng thêm một lần cho mỗi lần kiểm tra điều kiện while. Với list đã xếp 5 phần tử, có 4 phép so sánh dữ liệu và 4 lần kiểm tra j >= 0, tổng là 8. Bậc tăng trưởng không đổi: trường hợp tuyến tính khi gấp đôi n thì số đếm xấp xỉ gấp đôi; trường hợp bậc hai thì xấp xỉ gấp bốn.

## 8. Bộ dữ liệu thử

| Dữ liệu | Selection | Bubble | Insertion |
|---|---:|---:|---:|
| Rỗng | 0 | 0 | 0 |
| Một phần tử | 0 | 0 | 0 |
| 100 phần tử đã xếp | 4950 | 99 | 99 |
| 100 phần tử xếp ngược | 4950 | 4950 | 4950 |
