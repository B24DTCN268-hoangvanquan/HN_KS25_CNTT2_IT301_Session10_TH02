# Phân tích và thiết kế: tổng đài Mobifone

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem hàng chờ | Không | Danh sách `<stt>. <CGxxx> | <SĐT>` và `Đang chờ: <n> cuộc gọi` | Hàng rỗng: chỉ in `Đang chờ: 0 cuộc gọi` |
| 2. Có cuộc gọi đến | Số điện thoại (`str`) | `Đã xếp <CGxxx> (<SĐT>), vị trí <pos>.` | Sai SĐT: `Lỗi: Số điện thoại phải gồm 10 chữ số, bắt đầu bằng 0`; đang chờ: `Lỗi: Số <SĐT> đang trong hàng chờ`; đã nghe xong thì gọi lại bình thường với mã mới |
| 3. Nhận cuộc gọi | Không | `Đang nghe <CGxxx> (<SĐT>).` | Hàng trống: `Lỗi: Không có cuộc gọi đang chờ` |
| 4. Xem cuộc gọi tiếp theo | Không | `Tiếp theo: <CGxxx> (<SĐT>)` | Hàng trống: `Không có cuộc gọi đang chờ.`; gọi nhiều lần không lấy ra, số đang chờ không đổi |
| 5. Thoát / Menu sai | `5` hoặc `1..5` | `Tổng đài kết thúc ca trực. Tạm biệt!` | Sai menu: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

1. Khởi tạo `queue = make_queue()` gồm 3 cuộc gọi mẫu (`CG001`, `CG002`, `CG003`).
2. Lặp menu `1-5`:
   - `1`: duyệt `waiting(queue)` để in từng cuộc gọi và in `Đang chờ: <size()> cuộc gọi`.
   - `2`: nhận số điện thoại, gọi `incoming(queue, phone_text)`; bắt `ValueError` và in `Lỗi: <err>`.
   - `3`: gọi `answer(queue)`; bắt `ValueError` và in `Lỗi: <err>`.
   - `4`: gọi `queue.peek()`; bắt `IndexError` và in `Không có cuộc gọi đang chờ.`.
   - `5`: in thông báo kết thúc ca và thoát vòng lặp.
   - Khác `1-5`: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`.

## 3. Sơ đồ head, tail

- Khởi tạo (`make_queue()`): `head -> CG001`, `tail -> CG003` (`CG001 -> CG002 -> CG003 -> None`).
- Sau `dequeue()` lần 1 (`CG001`): `head -> CG002`, `tail -> CG003`.
- Sau `dequeue()` lần 2 (`CG002`): `head -> CG003`, `tail -> CG003`.
- Sau `dequeue()` lần 3 (`CG003`, lấy nút cuối): `head -> None`, `tail -> None`.
- Khi có cuộc gọi mới `CG004`: `head -> CG004`, `tail -> CG004` (`CG004 -> None`).

## 4. Big-O và so với list

- `LinkedQueue.enqueue`: $O(1)$ (nối vào `tail` và cập nhật `tail`).
- `LinkedQueue.dequeue`: $O(1)$ (dời `head = head.next`, đưa `tail` về `None` nếu rỗng).
- `LinkedQueue.peek`: $O(1)$ (đọc `self.head.value`).
- `LinkedQueue.is_empty`, `LinkedQueue.size`: $O(1)$.
- Hàng đợi cần cả `head` và `tail` để thao tác thêm ở cuối (`enqueue`) và lấy ở đầu (`dequeue`) đều đạt $O(1)$.
- Dùng Python `list` với `pop(0)` tốn $O(n)$ mỗi lần nhận cuộc gọi vì phải dịch các phần tử phía sau sang trái, chậm khi hàng chờ dài; đồng thời nếu lấy hết phần tử mà không đồng bộ trạng thái rỗng dễ lỗi khi có cuộc gọi mới.