**1. Dòng `dem += 1` trong mã cũ đếm gì?**

- Selection Sort: Đếm số lượt vòng ngoài, bằng n - 1.
- Bubble Sort: Đếm số lần đổi chỗ.
- Insertion Sort: Đếm số lần dịch phần tử, bỏ sót lần so sánh cuối khi vòng lặp dừng.

**2. Chạy Selection Sort trên [12, 18, 25, 31, 40]**

Số phép so sánh mỗi lượt: 4 + 3 + 2 + 1 = 10.

**3. Chạy Bubble Sort trên [12, 25, 18, 31, 40]**

- Lượt 1: 4 phép so sánh, 1 lần đổi chỗ.
- Lượt 2: 3 phép so sánh, không đổi chỗ nên dừng.
- Tổng phép so sánh: 7. Mã cũ báo 1.

**4. Chạy Insertion Sort trên [12, 25, 18, 31, 40]**

- Có 5 phép so sánh, gồm cả lần so sánh khiến vòng lặp dừng.
- Mã cũ chỉ báo 1 vì chỉ đếm lần dịch phần tử.

**5. Vì sao Bubble và Insertion trên list ngược cho kết quả đúng?**

Vì mọi phép so sánh đều dẫn đến đổi chỗ hoặc dịch phần tử, nên số lần đếm trùng với số phép so sánh, đều bằng 10.

**6. So sánh các thuật toán**

- Đã xếp: Selection 10, Bubble 4, Insertion 4.
- Gần xếp xong: Selection 10, Bubble 7, Insertion 5.
- Xáo trộn: Selection 10, Bubble 9, Insertion 8.
- Xếp ngược: Cả ba đều 10.

Insertion phù hợp với dữ liệu gần xếp xong; Selection ít đổi chỗ hơn khi dữ liệu ngược.

**7. Đếm thêm điều kiện `j >= 0` trong Insertion Sort**

- Đã xếp: Số đếm tăng lên 2n - 2, khoảng gấp 2 khi tăng gấp đôi n.
- Xếp ngược: Số đếm là n² - 1, khoảng gấp 4 khi tăng gấp đôi n.

Tốc độ tăng không thay đổi khi tăng kích thước dữ liệu.

**8. Bộ dữ liệu thử và kết quả mong đợi**

- `[]`: Cả ba bằng 0.
- `[7]`: Cả ba bằng 0.
- 100 phần tử tăng dần: Selection 4950, Bubble 99, Insertion 99.
- 100 phần tử giảm dần: Cả ba đều 4950.
