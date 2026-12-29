# Phân tích lỗi: bộ đối chiếu ghép hai dịch vụ

## 1. Lỗi của brute với bộ 2

Bộ 2 là `prices = [480]`, `budget = 960`.

Trong mã cũ, vòng ngoài chạy với `i = 0`. Vòng trong được viết `range(i, len(prices))), nên cũng chạy với `j = 0`. Khi đó:

- `prices[0] + prices[0] = 480 + 480 = 960`.
- Hàm trả về `(0, 0)`.

Kết quả này sai vì phải chọn hai dịch vụ ở hai vị trí khác nhau, tức là `i < j`. Dòng sai là:

```python
for j in range(i, len(prices)):
```

Sửa thành:

```python
for j in range(i + 1, len(prices)):
```

Bản đối chiếu sai nguy hiểm hơn hàm đang được kiểm tra sai vì nó là “trọng tài” để đánh giá các hàm khác. Nếu trọng tài sai, hàm đúng có thể bị loại và hàm sai có thể được chấp nhận. Khi đó nhóm tối ưu dựa trên kết quả kiểm thử không đáng tin cậy.

## 2. Bộ 5 có hai cặp đúng

Với `prices = [400, 100, 500, 200]`, `budget = 600`:

- `brute` duyệt theo thứ tự và gặp cặp đầu tiên là `(0, 3)`: 400 + 200 = 600.
- `find_hash` có thể trả `(1, 2)`: 100 + 500 = 600.

Cả hai đều đúng. Dòng gây lỗi trong `is_valid` cũ là:

```python
return result == brute(prices, budget)
```

Dòng này đòi kết quả phải giống hệt cặp đầu tiên của `brute`, trong khi đặc tả cho phép bất kỳ cặp hợp lệ nào. Cần kiểm tra chỉ số và tổng, không so sánh hai kết quả bằng `==`.

## 3. Các điều kiện của một cặp hợp lệ

Một kết quả phải thỏa mãn:

1. **Hai chỉ số nằm trong phạm vi danh sách:** `0 <= i` và `j < len(prices)`. Ví dụ `(-1, 1)` có chỉ số âm; `(1, 4)` không hợp lệ với danh sách có 4 phần tử.
2. **Chỉ số đầu nhỏ hơn chỉ số sau:** `i < j`. Ví dụ `(3, 0)` bị đảo thứ tự; `(0, 0)` dùng cùng một dịch vụ hai lần.
3. **Tổng hai giá bằng voucher:** `prices[i] + prices[j] == budget`. Ví dụ với bộ 5, `(0, 1)` có tổng 400 + 100 = 500, không phải 600.

Trong mã, ba điều kiện được kết hợp thành biểu thức:
`0 <= i < j < len(prices) and prices[i] + prices[j] == budget`.

## 4. Trường hợp không có cặp đúng

`is_valid` vẫn phải gọi `brute` để xác định bài toán có tồn tại cặp đúng hay không. Nếu `brute` trả `None`, đáp án hợp lệ duy nhất cũng là `None`. Nếu hàm cần kiểm tra trả `(0, 1)` cho danh sách rỗng, nó bị bắt ngay ở nhánh `expected is None`: phép kiểm tra `result is None` cho kết quả `False`.

Không thể chỉ kiểm tra cấu trúc cặp khi chưa biết có lời giải hay không, vì trong trường hợp không có lời giải, mọi cặp đều phải bị từ chối.

## 5. Vì sao adjacent_only qua bộ 4 và bộ 5?

- **Bộ 4:** `[150, 320, 480, 250, 600, 410]`, voucher 730. Hai giá kề nhau 480 và 250 ở vị trí 2 và 3 có tổng 730, nên `adjacent_only` tìm được cặp hợp lệ.
- **Bộ 5:** `[400, 100, 500, 200]`, voucher 600. Hai giá kề nhau 100 và 500 ở vị trí 1 và 2 có tổng 600, nên hàm cũng trả lời đúng.

**Bộ 6** có cặp đúng 100 + 400 ở vị trí 0 và 3, nhưng hai vị trí không kề nhau. `adjacent_only` chỉ xét các cặp kề nhau nên trả `None` và bị đánh dấu sai.

Nếu bỏ bộ 6, `adjacent_only` sẽ qua cả năm bộ còn lại. Bộ kiểm thử khi đó không phát hiện được hạn chế quan trọng của hàm, khiến một thuật toán sai có thể bị tưởng nhầm là đúng.

## 6. Hai bộ dữ liệu nhỏ nên bổ sung

- **Bắt lỗi trả vị trí ngược `(j, i)`:** `prices = [100, 400]`, `budget = 500`. Cặp đúng phải là `(0, 1)`; kết quả `(1, 0)` phải bị từ chối vì không thỏa `i < j`.
- **Bắt lỗi ghép một giá với chính nó:** `prices = [300]`, `budget = 600`. Không có hai vị trí khác nhau nên đáp án phải là `None`; kết quả `(0, 0)` phải bị từ chối.

## 7. Chi phí của cross_check

Với `m` bộ dữ liệu, mỗi bộ có tối đa `n` giá:

- Mỗi lần gọi `brute` cần tối đa (O(n^2)) thời gian do hai vòng lặp.
- `is_valid` sau khi có kết quả vét cạn chỉ kiểm tra một số điều kiện, tốn (O(1)).
- Vì vậy, nếu các bộ có kích thước tương đương, tổng chi phí của `cross_check` là (O(mn^2)). Bộ nhớ phụ của mỗi lần vét cạn là (O(1)), không tính bộ dữ liệu đầu vào.

Bộ đối chiếu chỉ dùng dữ liệu nhỏ vì mục tiêu là kiểm tra tính đúng đắn trên nhiều tình huống biên và tình huống đại diện. Vét cạn có chi phí bậc hai, nên dùng nó trên dữ liệu lớn sẽ chậm. Sau khi xác nhận thuật toán mới đúng bằng các bộ nhỏ, mới đánh giá hiệu năng trên dữ liệu lớn bằng cách phù hợp hơn.

## 8. Kết quả cross_check sau khi sửa

Với sáu bộ dữ liệu của đề:

| Hàm | Các bộ sai |
|---|---|
| `find_hash` | Không có, `[]` |
| `adjacent_only` | Bộ 6, `[6]` |
| Hàm luôn trả `None` | Bộ 3, 4, 5, 6, `[3, 4, 5, 6]` |

Hàm luôn trả `None` qua bộ 1 và bộ 2 vì hai bộ này thực sự không có cặp hợp lệ. Nó sai ở bộ 3 đến bộ 6 vì các bộ đó đều có ít nhất một cặp đúng.

Khi chạy `python doi_chieu_ghep.py`, kết quả cần là:

```text
find_hash: đạt mọi bộ
adjacent_only: sai ở bộ 6
```
