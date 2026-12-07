# Phân tích và thiết kế: đơn giao trong ngày GHTK

## 1\. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
| --- | --- | --- | --- |
| 1 | không nhập j | danh sách đơn , mỗi đơn 1 dòng | danh sách đang trống |
| 2 | str,float | thêm thành công | **Dữ liệu thêm đơn sai** |
| 3 | string | đơn được tìm kiếm | **Mã tra cứu gõ không chuẩn hoặc không có** |
| 4 | string | quận có .. đơn | ko dc để trống , ko có đơn nào |
| Menu | number | in ra menu | **Lựa chọn menu không hợp lệ** |

## 2\. Luồng chương trình

 in danh sách 

 nhập 4 ô, add\_order (sai thì in "Lỗi: ...", danh sách giữ nguyên)

 nhập mã, find\_order, in kết quả + số lần so sánh

 nhập quận, in số đơn của quận

in lời chào, thoát

khác: in "Lựa chọn không hợp lệ...", hỏi lại

## 3\. Số lần so sánh của tra cứu

| Trường hợp | 5 đơn mẫu | n đơn |
| --- | --- | --- |
| Mã ở đầu | 1 lần | 1 lần |
| Mã ở cuối | 5 lần | 5 lần |
| Mã không có | 5 lần | 5 lần |

## 4\. Big-O

| Chức năng | Big-O thời gian | Lý do |
| --- | --- | --- |
| 1 | O(n) | vì phải duyệt qua tất cả n đơn để in |
| 2 | O(n) | phải kiểm tra tuần tự qua tất cả n đơn để check trùng |
| 3 | O(n) | phải tìm kiếm tuần tự , xấu nhất là n lần nếu đơn ở cuối |
| 4 | O(n) | phải duyệt qua qtoanf bộ phần t |