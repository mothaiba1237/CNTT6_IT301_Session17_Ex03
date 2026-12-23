
# PHÂN TÍCH BÀI 3 – LỖI BÁO CÁO SỐ PHÉP SO SÁNH MERGE SORT

## 1. Phân tích lỗi trong merge_dem()

Dữ liệu kiểm tra:

```python
left = [10, 14, 29]
right = [13, 37]
```

Trong code cũ, `dem += 1` được đặt bên trong nhánh `if`. Vì vậy, những lần so sánh đi vào nhánh `else` không được tính.

| Vòng | Cặp được so sánh | Nhánh chạy | dem sau vòng |
|---|---|---|---:|
| 1 | 10 <= 13 | if | 1 |
| 2 | 14 <= 13 | else | 1 |
| 3 | 14 <= 37 | if | 2 |
| 4 | 29 <= 37 | if | 3 |

Hàm cũ trả về:

```python
([10, 13, 14, 29, 37], 3)
```

Nhưng thực tế có 4 phép so sánh. Phép so sánh `14 <= 13` bị bỏ sót vì chạy vào nhánh `else`.

**Cách sửa:** Đặt `dem += 1` ngay trước câu lệnh `if` trong vòng `while`. Như vậy, mỗi lần so sánh `left[i]` với `right[j]` đều được đếm đúng một lần, bất kể chạy nhánh `if` hay `else`.

Sau khi sửa, kết quả là:

```python
([10, 13, 14, 29, 37], 4)
```

## 2. Phân tích lỗi trong merge_sort_dem()

Dòng code cũ:

```python
return merged, dem_left + dem_merge
```

Dòng code đúng:

```python
return merged, dem_left + dem_right + dem_merge
```

Ý nghĩa ba bộ đếm:

- `dem_left`: Số phép so sánh trong quá trình sắp xếp nửa trái.
- `dem_right`: Số phép so sánh trong quá trình sắp xếp nửa phải.
- `dem_merge`: Số phép so sánh của lần trộn hai nửa hiện tại.

Code cũ bỏ qua `dem_right`, tức bỏ toàn bộ số phép so sánh phát sinh trong cây đệ quy của nửa phải. Vì vậy, kết quả sắp xếp vẫn đúng nhưng tổng số phép so sánh bị thiếu.

## 3. Cây chia của 5 chuyến và số phép so sánh từng lần trộn

Dữ liệu ban đầu:

```python
[290, 250, 310, 250, 275]
```

Cây chia và trộn:

```text
                         [290, 250, 310, 250, 275]
                           /                   \
                    [290, 250]             [310, 250, 275]
                     /      \                /          \
                  [290]    [250]           [310]      [250, 275]
                    \      /                 \          /    \
                  Trộn: 1                    [310]   [250]  [275]
                                               \       /
                                            Trộn: 1
                                                |
                                    Trộn [310] với [250, 275]: 2
                           \                   /
                    Trộn [250, 290] với [250, 275, 310]: 4
                                      |
                         [250, 250, 275, 290, 310]
```

Các lần trộn và số phép so sánh:

| Lần trộn | Số phép so sánh đúng | Số đếm riêng của merge_dem() cũ |
|---|---:|---:|
| [290] với [250] | 1 | 0 |
| [250] với [275] | 1 | 1 |
| [310] với [250, 275] | 2 | 0 |
| [250, 290] với [250, 275, 310] | 4 | 2 |
| **Tổng** | **8** | **3** |

Lưu ý: Cột cuối là tổng các số đếm riêng do `merge_dem()` cũ trả về ở bốn lần trộn. Đây không phải kết quả cuối của `merge_sort_dem()` cũ.

Trong `merge_sort_dem()` cũ, số đếm của nửa phải tiếp tục bị bỏ qua ở mỗi nút đệ quy. Cụ thể:

- Lần trộn `[290]` với `[250]` trả về 0 do lỗi đếm nhánh `else`.
- Nhánh phải `[310, 250, 275]` có các lần trộn trả về 1 và 0, nhưng bộ đếm của nhánh này không được cộng lên nút cha.
- Lần trộn cuối trả về 2.

Do đó, kết quả cuối của `merge_sort_dem()` cũ là `0 + 2 = 2`, đúng với kết quả lỗi trong đề bài.

Sau khi sửa cả hai lỗi, tổng đúng là:

```text
1 + 1 + 2 + 4 = 8
```

Kết quả:

```python
([250, 250, 275, 290, 310], 8)
```

## 4. Trần số phép so sánh với n = 4.000

Số lần chia đôi đến khi kích thước còn 1:

```text
ceil(log2(4000)) = 12 tầng
```

Theo cách tính trần trong đề bài:

```text
12 × 4.000 = 48.000 phép so sánh
```

Số đếm thực tế của Merge Sort với dữ liệu kiểm tra là `42.768`.

Số phép so sánh thấp hơn trần:

```text
48.000 - 42.768 = 5.232 phép so sánh
```

## 5. Vì sao không đếm phần nối đuôi?

Sau khi một trong hai danh sách hết phần tử, các phần tử còn lại của danh sách kia được đưa thẳng vào kết quả bằng `extend()`.

Ví dụ:

```python
result.extend(left[i:])
result.extend(right[j:])
```

Đây chỉ là thao tác nối các phần tử còn lại, không thực hiện phép so sánh giữa `left[i]` và `right[j]`. Vì vậy, theo quy ước của đề bài, không được tăng bộ đếm ở phần này.

Với dữ liệu 5 chuyến, tổng số phần tử được nối đuôi qua các lần trộn là 4:

- Trộn `[290]` với `[250]`: nối đuôi 1 phần tử.
- Trộn `[250]` với `[275]`: nối đuôi 1 phần tử.
- Trộn `[310]` với `[250, 275]`: nối đuôi 1 phần tử.
- Trộn `[250, 290]` với `[250, 275, 310]`: nối đuôi 1 phần tử.

Nếu cộng nhầm số phần tử nối đuôi vào số phép so sánh thì kết quả sai sẽ là:

```text
8 + 4 = 12
```

## 6. Bốn bộ dữ liệu kiểm thử merge_dem()

| Trường hợp | left | right | Kết quả mong đợi | Số phép so sánh |
|---|---|---|---|---:|
| Một bên rỗng | [] | [1, 2] | [1, 2] | 0 |
| Bên trái hết trước | [1] | [2, 3] | [1, 2, 3] | 1 |
| Bên phải hết trước | [2, 3] | [1] | [1, 2, 3] | 1 |
| Có phần tử bằng nhau | [1, 2] | [1, 3] | [1, 1, 2, 3] | 3 |

Đoạn code tự kiểm tra:

```python
tests = [
    ([], [1, 2]),
    ([1], [2, 3]),
    ([2, 3], [1]),
    ([1, 2], [1, 3])
]

for left, right in tests:
    print(merge_dem(left, right))
```

**Kết quả chạy kiểm tra:**

```text
([1, 2], 0)
([1, 2, 3], 1)
([1, 2, 3], 1)
([1, 1, 2, 3], 3)
```

Cả bốn kết quả đều khớp với kết quả mong đợi.

## 7. Kết quả sau khi sửa chương trình

Chạy lệnh:

```bash
python dem_so_sanh.py
```

Kết quả:

```text
5 chuyến: ([250, 250, 275, 290, 310], 8)
n = 1000 | so sánh: 8711 | gấp: -
n = 2000 | so sánh: 19406 | gấp: 2.23
n = 4000 | so sánh: 42768 | gấp: 2.2
```

Khi `n` tăng gấp đôi, số phép so sánh tăng khoảng 2,2 lần, phù hợp với phân tích độ phức tạp `O(n log n)` của Merge Sort.

## Kết luận

Chương trình cũ có hai lỗi ở bộ đếm:

1. Trong `merge_dem()`, đặt `dem += 1` bên trong nhánh `if` làm bỏ sót các phép so sánh đi vào nhánh `else`.
2. Trong `merge_sort_dem()`, không cộng `dem_right` làm bỏ qua số phép so sánh của toàn bộ nửa phải.

Sau khi sửa hai vị trí trên, chương trình vẫn giữ nguyên kết quả sắp xếp, đồng thời đếm đầy đủ số phép so sánh ở mọi lần trộn theo đúng quy ước của đề bài.
