# Phân tích lỗi: chồng phiếu xuất kho cài bằng chuỗi nút

## 1. Chuỗi nút sau ba lần push; head sau lần pop đầu
- Chuỗi nút sau ba lần push("PX01"), push("PX02"), push("PX03"):
  head -> [PX03 | next] -> [PX02 | next] -> [PX01 | None]
- Trạng thái head sau lần pop() đầu tiên ở mã cũ: Con trỏ head vẫn trỏ nguyên tại nút [PX03 | next] và _size vẫn giữ nguyên là 3.
- Nguyên nhân các lần pop() tiếp theo vẫn trả về PX03: Hàm pop() cũ chỉ đọc self.head.value rồi trả về mà không cập nhật lại self.head = self.head.next, khiến đỉnh ngăn xếp không bao giờ bị gỡ bỏ khỏi chuỗi nút.

## 2. Sửa pop; thứ tự các dòng
- Các dòng cần thêm vào pop() theo đúng thứ tự:
  1. value = self.head.value (lưu tạm mã phiếu của nút đỉnh hiện tại).
  2. self.head = self.head.next (chuyển đỉnh ngăn xếp xuống nút kế tiếp).
  3. self._size -= 1 (giảm số lượng phiếu hiện có đi 1).
  4. return value (trả về mã phiếu vừa lấy).
- Hệ quả nếu đảo thứ tự đọc giá trị và chuyển head:
  - Nếu chuyển self.head = self.head.next trước rồi mới đọc self.head.value, hàm sẽ trả về sai giá trị của nút thứ hai (PX02) thay vì nút đỉnh (PX03).
  - Nghiêm trọng hơn, khi chồng chỉ còn 1 nút duy nhất (self.head.next là None), việc chuyển self.head trước sẽ làm self.head trở thành None, dẫn đến lỗi AttributeError: 'NoneType' object has no attribute 'value' ngay ở câu lệnh đọc giá trị phía sau.

## 3. Nút PX03 cũ sau khi sửa
- Sau khi self.head được trỏ sang nút PX02 và hàm pop() kết thúc, không còn bất kỳ biến hay tham chiếu nào trong chương trình trỏ tới nút PX03 cũ nữa.
- Bộ thu gom rác tự động (Garbage Collector / cơ chế đếm tham chiếu Reference Counting) của Python nhận thấy số lượng tham chiếu tới nút PX03 giảm về 0 nên sẽ tự động giải phóng vùng nhớ của nút này.

## 4. peek trả None
- Vì sao sai đặc tả: Theo đặc tả của SlipStack, khi chồng rỗng thì peek() phải ném ngoại lệ IndexError("ngăn xếp rỗng") để báo hiệu trạng thái không có dữ liệu. Trả về None khiến hàm âm thầm coi None là một kết quả hợp lệ.
- Tình huống gây lỗi ở màn hình quầy: Giao diện quầy hiển thị thông báo hoặc thực hiện nối chuỗi trực tiếp như "Phiếu tiếp theo: " + slips.peek() (gây sập chương trình với lỗi TypeError: can only concatenate str (not "NoneType") to str), hoặc hệ thống in tem xuất kho nhận nhầm giá trị None là mã đơn hàng hợp lệ và in ra phiếu có mã "None" thay vì cảnh báo hết phiếu.

## 5. Big-O; vì sao cần _size
- Độ phức tạp thời gian (Big-O):
  - push(slip): O(1) — chỉ tạo một nút mới và gán lại con trỏ head.
  - pop(): O(1) — chỉ đọc giá trị tại head và dịch head sang nút kế tiếp.
  - peek(): O(1) — truy cập trực tiếp self.head.value.
  - size(): O(1) — trả về trực tiếp giá trị thuộc tính self._size.
- Vì sao cần thuộc tính _size thay vì đếm nút: Nếu không duy trì biến _size, mỗi lần màn hình quầy cập nhật số phiếu còn lại, hàm size() sẽ phải dùng vòng lặp duyệt từ head đến cuối chuỗi nút, làm độ phức tạp tăng từ O(1) lên O(n) (tốn thời gian tuyến tính khi kho có hàng nghìn phiếu).

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Chồng có 1 phiếu ["PX01"], gọi pop(), sau đó kiểm tra is_empty() và size() | pop() trả về "PX01", is_empty() là True, size() là 0 | Đạt ("PX01", True, 0) |
| Gọi pop() trên chồng rỗng [] | Ném ngoại lệ IndexError("ngăn xếp rỗng") | Đạt (IndexError: ngăn xếp rỗng) |
| push("PX01"), gọi pop() hết phiếu, sau đó push("PX02") và gọi peek() | peek() trả về "PX02", size() là 1, is_empty() là False | Đạt ("PX02", 1, False) |
| Chồng có ["PX01", "PX02"], gọi peek() hai lần liên tiếp | Cả hai lần đều trả về "PX02", size() vẫn giữ nguyên là 2 | Đạt ("PX02", "PX02", size() == 2) |