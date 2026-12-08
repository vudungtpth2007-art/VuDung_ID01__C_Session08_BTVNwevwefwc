# PHÂN TÍCH VÀ THIẾT KẾ: ĐƠN GIAO TRONG NGÀY GHTK

## 1. Chương trình nhận dữ liệu gì và trả về kết quả gì?

Chương trình quản lý danh sách các đơn giao hàng. Mỗi đơn gồm 4 thông tin: mã đơn, tên người nhận, quận và số tiền thu hộ
Chương trình có 5 chức năng chính:

**Chức năng 1: Xem danh sách đơn hàng**

Không cần nhập thêm dữ liệu.
Chương trình sẽ hiển thị tất cả đơn hàng đang có, bao gồm mã đơn, người nhận, quận và tiền thu hộ.
Cuối danh sách sẽ tính tổng số đơn và tổng tiền thu hộ.
Nếu chưa có đơn hàng nào thì thông báo danh sách đang trống.

**Chức năng 2: Thêm đơn hàng mới**

Người dùng cần nhập 4 thông tin của đơn hàng.

Trước khi thêm, chương trình sẽ kiểm tra:
Mã đơn có bị bỏ trống không.
Mã đơn đã tồn tại chưa.
Tên người nhận có bị bỏ trống không.
Tên quận có bị bỏ trống không.
Tiền thu hộ có phải số nguyên không âm hay không.

Nếu tất cả đều hợp lệ thì chương trình thêm đơn vào cuối danh sách

Nếu có thông tin sai thì thông báo lỗi và không thêm đơn mới vào danh sách

Ngoài ra, mã đơn sẽ được chuyển thành chữ in hoa và bỏ khoảng trắng thừa để tránh trường hợp nhập cùng một mã nhưng khác cách viết

**Chức năng 3: Tìm đơn hàng theo mã**

Người dùng nhập mã đơn muốn tìm
Chương trình sẽ kiểm tra lần lượt từng đơn từ đầu danh sách
Khi tìm thấy mã phù hợp thì hiển thị thông tin đơn hàng
Nếu không tìm thấy thì thông báo mã đơn không tồn tại

Chương trình cũng đếm số mã đã kiểm tra để biết phải tìm qua bao nhiêu đơn mới có kết quả

**Chức năng 4: Đếm đơn hàng theo quận**

Người dùng nhập tên quận
Chương trình sẽ kiểm tra tất cả đơn hàng và đếm xem có bao nhiêu đơn thuộc quận đó
Không phân biệt chữ hoa hay chữ thường
Nếu không có đơn nào thuộc quận đó thì kết quả bằng 0
Nếu bỏ trống tên quận thì thông báo lỗi

**Chức năng 5: Thoát chương trình**

Khi người dùng chọn số 5, chương trình thông báo đã lưu ca làm việc và kết thúc

## 2. Cách chương trình hoạt động

Khi bắt đầu, chương trình sẽ tạo một danh sách đơn hàng ban đầu
Sau đó, chương trình liên tục hiển thị menu để người dùng lựa chọn chức năng
Tùy theo số được nhập, chương trình sẽ thực hiện công việc tương ứng:

Chọn 1: Hiển thị danh sách đơn hàng và tính tổng tiền thu hộ
Chọn 2: Nhập thông tin và thêm đơn hàng mới
Chọn 3: Nhập mã và tìm đơn hàng
Chọn 4: Nhập tên quận và đếm số đơn thuộc quận đó
Chọn 5: Thông báo kết thúc và thoát chương trình

Nếu nhập sai lựa chọn, ví dụ nhập chữ, nhập số 7 hoặc bỏ trống, chương trình sẽ thông báo lựa chọn không hợp lệ và yêu cầu nhập lại

Điểm quan trọng là menu sẽ lặp đi lặp lại, người dùng có thể sử dụng nhiều chức năng liên tiếp mà không cần chạy lại chương trình. Chỉ khi chọn số 5 thì chương trình mới kết thúc

## 3. Số lần kiểm tra khi tìm đơn hàng

Ở chức năng tìm kiếm, chương trình sử dụng cách tìm lần lượt từ đầu danh sách đến cuối danh sách

Ví dụ có 5 đơn hàng:

 Nếu mã cần tìm nằm ở đơn đầu tiên thì chỉ cần kiểm tra 1 lần
 Nếu mã nằm ở đơn cuối cùng thì phải kiểm tra cả 5 đơn
 Nếu mã không tồn tại thì cũng phải kiểm tra hết 5 đơn mới biết được kết quả


## 4. Phân tích Big O của các chức năng

Big O có thể hiểu đơn giản là cách đánh giá xem chương trình phải làm nhiều hay ít khi số lượng đơn hàng tăng lên.
Trong bài này, mình sử dụng O(n) cho các chức năng phải kiểm tra hoặc duyệt qua danh sách đơn hàng.

| Chức năng | Big O | Giải thích đơn giản |
|---|--- |---|
|  Xem danh sách và tính tổng tiền | O(n) | Phải đi qua từng đơn hàng để hiển thị và cộng tiền |
| Thêm đơn hàng|O(n)|Trước khi thêm phải kiểm tra xem mã đơn đã tồn tại chưa. Nếu danh sách có nhiều đơn thì phải kiểm tra nhiều hơn. |
| Tìm đơn hàng theo mã | O(n) | Chương trình tìm lần lượt từng đơn cho đến khi tìm thấy hoặc hết danh sách |
| Đếm đơn theo quận | O(n) | Phải kiểm tra tất cả đơn hàng để biết có bao nhiêu đơn thuộc quận cần tìm |

