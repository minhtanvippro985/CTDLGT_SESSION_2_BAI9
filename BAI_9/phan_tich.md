# Phân tích và thiết kế: khung giờ cao điểm

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `parse_hour(text)` | STR| INT| None|
| `count_by_hour(times)` | List| tuple| []|
| `peak_hour_message(times)` | List| STR,int| List|

## 2. Vì sao 24 ô đếm là đủ; các ô khác 0 sau kịch bản chạy thử

| Giờ | Số đơn |
|--- |---|
| 9  | 1 |
| 13 | 2 |
| 20 | 3 |
| 21 | 2 |

## 3. Các bước kiểm tra trong parse_hour
+ Kiểm tra dữ liệu chuỗi  , Nếu không phải chuỗi thì trả về None ngay
+ Cắt khoảng trắng ở hai đầu 
+ Kiểm tra độ dài và vị trí dấu :
+ Kiểm tra phần giờ và phút = isdigit
+ Đổi sang int và kiểm tra khoảng phút giờ hợp lệ
## 4. Mã giả của peak_hour_message
HÀM peak_hour_message(times):
    counts, invalid <- count_by_hour(times)

    best_hour <- None
    best_count <- 0

    VỚI h TỪ 0 ĐẾN 23 (tăng dần):
        # Dùng '>' nghiêm ngặt (không dùng '>='): nếu giờ h có số đơn bằng best_count,
        # giữ nguyên best_hour đã tìm thấy trước đó -> luôn chọn khung giờ sớm hơn.
        NẾU counts[h] > best_count THÌ:
            best_count <- counts[h]
            best_hour <- h

    NẾU best_hour LÀ None HOẶC best_count == 0 THÌ:
        TRẢ VỀ "Chưa có đơn hàng hợp lệ. Bỏ qua " + invalid + " dòng lỗi."

    hh <- định dạng best_hour thành chuỗi 2 chữ số (ví dụ 0 -> "00", 8 -> "08", 20 -> "20")
    TRẢ VỀ "Giờ cao điểm: " + hh + ":00 - " + hh + ":59 (" + best_count + " đơn). Bỏ qua " + invalid + " dòng lỗi."


## 5. Độ phức tạp

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `parse_hour` | O(1)| O(1)|
| `count_by_hour` | O(n)| O(1)|
| `peak_hour_message` | O(n)| O(1)|

So với cách lưu tất cả các giờ rồi sắp xếp:

## 6. Thêm khung giờ vắng nhất
+ Chỉ xét những giờ có ít nhất 1 đơn  
+ Giờ duyệt từ 0 - 23
+ Độ phức tạp không thay đổi 