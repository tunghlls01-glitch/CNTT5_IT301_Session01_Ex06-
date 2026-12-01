# Phân tích lỗi: tra cứu đơn hàng theo mã

## 1. Các giá trị của i với danh sách 4 đơn; đơn không bao giờ được xét
- với điều kiện while i < len(orders) - 1 trở thành i < 3. khi i tăng lên 3 thì, không thỏa mãn điều kiện thoát vòng lặp. dẫn đến giá trị i là 0,1,2 còn đơn vị trí 3 sẽ không bao giờ được xét.
## 2. Bảng chạy tay lần tra DH0903

| Lượt | i | checked | Đơn đang xét | Ghi chú |
|---|---|---|---|---|
| 1 |1 | 1 | DH0901 | không phải trạng thái đã hủy, không thấy mã chạy tiếp |
| 2 |1 | 1 | DH0902 | Trạng thái đã hủy nên gặp continue i và check dữ nguyên |
| 3 |1 | 1 | DH0902 | lặp đi lặp lại không tới được DH0903    |

Vì sao vòng lặp không dừng:

## 3. Dòng lệnh bỏ qua i += 1 và cách viết lại thân vòng lặp
Dòng lệnh bỏ qua i += 1 là dòng continue khi gặp điều kiện đã hủy, thêm i+=1 vào trong điều kiện gặp đã hủy vẫn phải tăng i
đã sửa: 
while i < len(orders):
        checked += 1
        if orders[i]["status"] == "Đã hủy":
            i += 1
            continue
        if orders[i]["code"] == code:
            return i, checked
        i += 1
    return None, checked
## 4. Đơn đã hủy có được cộng vào checked không
code gốc đơn đã hủy không được cộng vào checked. Khi gặp đơn đã hủy, continue chuyển sang lượt lặp tiếp theo và bỏ qua dòng checked += 1 trong lượt hiện tại
## 5. Tra mã DH0902 phải trả về gì
mã DH0902 trả về (None, 3) vì DH0902 ở vị trí 1 nhưng đã hủy, nên hàm bỏ qua đơn đó khi tìm mã. Hàm vẫn xét đủ cả 3 đơn, kể cả đơn đã hủy.
## 6. Số đơn đã xét trong trường hợp tốt nhất và xấu nhất
Tốt nhất: Ngay đơn ở vị trí 0 đã đúng mã và chưa bị hủy. Hàm đọc 1 đơn rồi dừng.
Xấu nhất: Mã hợp lệ nằm ở đơn cuối, hoặc cả danh sách không có đơn hợp lệ nào khớp mã. Hàm phải đọc cả 4 đơn.
## 7. Ba bộ dữ liệu thử

| Bộ | Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|---|
| Mã có | find_order(today, "DH1004")| 	(3, 4)| (3, 4)|
| Mã không có |find_order(today, "DH9999") | (None, 4) | (None, 4)|
| Danh sách rỗng | 	find_order([], "DH1001")| (None, 0)| 	(None, 0)|
