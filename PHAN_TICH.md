# Phân tích lỗi: bộ nhớ đệm báo giá

## 1. Chạy tay kịch bản (mã hiện tại)

Với mã hiện tại (`key = int(distance_km)`), bốn lần hỏi giá đầu tiên trong kịch bản diễn ra như sau:

| Lần hỏi | Khóa | Gọi dịch vụ? | `_cache` sau lần hỏi | Giá trả về |
|---|---|---|---|---|
| 1. `quote(5.2, "Bike")` | `5` | **Có** (`calls = 1`) | `{5: 35400}` | `35400` |
| 2. `quote(5.2, "Car")` | `5` | **Không** (đã có khóa `5`) | `{5: 35400}` | `35400` *(sai, lấy giá Bike)* |
| 3. `quote(5.8, "Bike")` | `5` | **Không** (đã có khóa `5`) | `{5: 35400}` | `35400` *(sai, lấy giá 5.2 km)* |
| 4. `quote(5.24, "Bike")` | `5` | **Không** (đã có khóa `5`) | `{5: 35400}` | `35400` |

## 2. Khóa thiếu loại xe; vì sao không dùng list

- **Vì sao `Car` 5,2 km trả giá của `Bike`?** Khóa hiện tại chỉ có `int(distance_km)`, **thiếu thông tin loại xe (`vehicle`)**. Cả `"Bike"` và `"Car"` cùng quãng đường 5,2 km đều tạo chung khóa `5`, nên lần hỏi `"Car"` trúng khóa đã lưu từ lần hỏi `"Bike"` trước đó.
- **Vì sao không dùng `list` `[quãng đường, loại xe]` làm khóa?** Trong Python, `list` là kiểu khả biến (mutable), không có hàm băm (unhashable), nên dùng làm khóa `dict` sẽ báo **`TypeError: unhashable type: 'list'`**. Cần dùng `tuple` `(rounded_km, vehicle)` vì `tuple` chứa các phần tử bất biến (`float`, `str`) nên hashable.

## 3. int hay round

| Quãng đường (`km`) | `int(distance_km)` | `round(distance_km, 1)` |
|---|---|---|
| `5.2` | `5` | `5.2` |
| `5.24` | `5` | `5.2` |
| `5.8` | `5` | `5.8` |
| `5.25` | `5` | `5.2` |

- Với `int(distance_km)`: phần thập phân bị cắt bỏ hết nên **cả 4 quãng đường (`5.2`, `5.24`, `5.8`, `5.25`) đều trùng một khóa `5`**.
- Với `round(distance_km, 1)`: làm tròn tới `0,1 km`, do đó **`5.2`, `5.24`, `5.25` cùng khóa `5.2`**, còn **`5.8` tách riêng thành khóa `5.8`**. *(Với `5.25`, Python dùng làm tròn banker's rounding / biểu diễn nhị phân nên ra `5.2`)*.

## 4. Gọi dịch vụ với quãng đường nào

- Theo đặc tả, phải gọi `self._service.price(rounded_km, vehicle)` với quãng đường **đã làm tròn** (`rounded_km = round(distance_km, 1)`).
- Nếu gọi với quãng đường gốc `distance_km`, giá lưu trong `_cache` sẽ **phụ thuộc vào thứ tự yêu cầu nào đến trước**:
  - **Thứ tự 1:** Gọi `quote(5.2, "Car")` trước (`(20000 + 13600 * 5.2) = 90720 -> 90700`), sau đó gọi `quote(5.24, "Car")` $\to$ cả hai trả **`90700`**.
  - **Thứ tự 2:** Gọi `quote(5.24, "Car")` trước (`(20000 + 13600 * 5.24) = 91264 -> 91300`), sau đó gọi `quote(5.2, "Car")` $\to$ cả hai trả **`91300`**.
  Cùng một khóa `(5.2, "Car")` lại cho hai mức giá khác nhau (`90700` và `91300`) chỉ vì đổi thứ tự gọi.

## 5. clear và clear()

- Lệnh `self._cache.clear` thiếu cặp dấu ngoặc `()`, nên Python chỉ hiểu là **truy cập tham chiếu tới đối tượng phương thức `clear`** của `dict` rồi bỏ qua kết quả — hoàn toàn hợp lệ về cú pháp nên **không báo lỗi**, nhưng **không thực thi việc xóa** `_cache`.
- **Cách sửa:** thêm `()` để gọi phương thức: `self._cache.clear()`.

## 6. Số lần gọi dịch vụ, thời gian tiết kiệm

Xét toàn bộ kịch bản kiểm tra (`4` lần đầu + `1.000` lần lặp `Car 5.2` + `1` lần `Car 5.2` sau `reset()` = **1.005 lượt hỏi giá**):
- **Sau khi sửa (có bộ nhớ đệm):** chỉ gọi dịch vụ **`4` lần** (`3` lần trước `reset()` cho 3 khóa khác nhau, `1` lần sau `reset()`).
- **Nếu không có bộ nhớ đệm:** phải gọi dịch vụ **`1.005` lần**.
- **Thời gian tiết kiệm được (với 300 ms/lần gọi):**
  $$(1005 - 4) \times 300\text{ ms} = 1001 \times 300\text{ ms} = 300.300\text{ ms} = \mathbf{300,3\text{ giây}}$$

## 7. Kích thước bộ nhớ đệm

- **Bộ nhớ đệm có lớn mãi không?** Không, vì miền giá trị thực tế bị giới hạn theo các mức quãng đường đã làm tròn tới `0,1 km` và số loại xe cố định, lại được xóa sạch mỗi lần gọi `reset()` khi đổi `surge`.
- **Ước lượng số khóa tối đa** (quãng đường `0,1..50,0 km` với bước `0,1 km` $\implies 500$ mức, cùng `2` loại xe):
  $$500 \times 2 = \mathbf{1.000\text{ khóa}}$$
- **Khi nào bộ nhớ đệm không đáng dùng?** Khi các yêu cầu hầu như không lặp lại khóa (tỉ lệ trúng cache rất thấp, ví dụ tính theo tọa độ chính xác từng mét không làm tròn, hoặc hệ số `surge` biến động liên tục khiến phải `reset()` liên miên), hoặc khi phép tính gốc quá rẻ so với chi phí lưu trữ và quản lý bộ nhớ đệm.

## 8. Bộ dữ liệu thử

| STT | Trường hợp | Dữ liệu & thao tác | Kết quả mong đợi | Sau khi sửa |
|---|---|---|---|---|
| 1 | Cùng quãng đường hai loại xe | `quote(5.2, "Bike")`, `quote(5.2, "Car")` | `35400`, `90700` | `35400`, `90700` |
| 2 | Hai quãng đường làm tròn về cùng 0,1 km | `quote(5.2, "Bike")` rồi `quote(5.24, "Bike")` | Đều `35400`, chỉ gọi dịch vụ `1` lần cho 2 lượt này | `35400`, `35400` (`calls` tăng 1) |
| 3 | Đổi surge và gọi `reset()` | Đổi `surge = 1.5`, gọi `reset()`, rồi `quote(5.2, "Car")` | `136100`, `size() == 1` | `136100`, `size() == 1` |
| 4 | Đổi surge nhưng không `reset()` | Đã lưu `(5.2, "Car") = 90700`, đổi `surge = 1.5` (không `reset()`), hỏi lại `quote(5.2, "Car")` | Trả giá cũ trong cache `90700` (cho thấy bắt buộc phải `reset()` khi đổi `surge`) | `90700` |
| 5 | 1.000 lần hỏi cùng khóa | Lặp 1.000 lần `quote(3.0, "Bike")` | Chỉ gọi dịch vụ thêm `1` lần, giá `25900` | `calls` chỉ tăng `1`, `size()` tăng `1` |
