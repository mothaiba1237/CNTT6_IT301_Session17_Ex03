# PHÂN TÍCH BÀI 3 – LỖI BÁO CÁO SỐ PHÉP SO SÁNH MERGE SORT

## 1. Phân tích lỗi trong merge_dem()

Dữ liệu kiểm tra:

- `left = [10, 14, 29]`
- `right = [13, 37]`

Code cũ chỉ tăng `dem` trong nhánh `if`, nên lần so sánh đi vào `else` không được đếm.

| Vòng | Cặp so sánh | Nhánh chạy | dem sau vòng |
|---|---|---|---:|
| 1 | 10 <= 13 | if | 1 |
| 2 | 14 <= 13 | else | 1 |
| 3 | 14 <= 37 | if | 2 |
| 4 | 29 <= 37 | if | 3 |

Hàm cũ trả về `([10, 13, 14, 29, 37], 3)`, nhưng thực tế có 4 phép so sánh. Phép so sánh `14 <= 13` bị bỏ sót.

Cách sửa: đặt `dem += 1` ngay trước câu lệnh `if`. Khi đó mọi lần so sánh trong vòng `while`, bất kể chạy nhánh `if` hay `else`, đều được đếm đúng một lần.

## 2. Phân tích lỗi trong merge_sort_dem()

Dòng cũ:

```python
return merged, dem_left + dem_merge
```

Dòng đúng:

```python
return merged, dem_left + dem_right + dem_merge
```

Code cũ bỏ qua `dem_right`, tức bỏ toàn bộ số phép so sánh phát sinh trong quá trình sắp xếp nửa phải. Chỉ các lần trộn thuộc nhánh trái và lần trộn tại nút hiện tại mới được cộng vào tổng. Vì vậy số đếm bị thiếu nghiêm trọng và không phản ánh toàn bộ cây đệ quy.

## 3. Cây chia của 5 chuyến

Dữ liệu ban đầu: `[290, 250, 310, 250, 275]`.

```text
                         [290, 250, 310, 250, 275]
                         /                       \
                   [290, 250]                [310, 250, 275]
                   /       \                  /          \
                [290]     [250]             [310]       [250, 275]
                  \       /                  \          /      \
                   trộn: 1                   [310]    [250]    [275]
                                                   \      /
                                                    trộn: 1
                                      trộn [310] với [250, 275]: 2
                         trộn [250, 290] với [250, 275, 310]: 4
```

Các lần trộn và số phép so sánh đúng:

| Lần trộn | Số phép so sánh đúng | Bộ đếm merge_dem cũ |
|---|---:|---:|
| `[290]` với `[250]` | 1 | 0 |
| `[250]` với `[275]` | 1 | 1 |
| `[310]` với `[250, 275]` | 2 | 0 |
| `[250, 290]` với `[250, 275, 310]` | 4 | 2 |
| **Tổng** | **8** | **3** |

Trong `merge_sort_dem` cũ, số đếm của nhánh phải tiếp tục bị bỏ qua. Vì thế tổng cuối cùng chỉ là 2: bộ đếm của lần trộn `[290]` với `[250]` là 0, cộng với bộ đếm 2 của lần trộn cuối. Các lần trộn ở nhánh phải không được cộng.

Sau khi sửa cả hai lỗi: `1 + 1 + 2 + 4 = 8`, khớp kết quả yêu cầu.

## 4. Trần số phép so sánh với n = 4.000

Số lần chia đôi đến khi kích thước còn 1 là:

`ceil(log2(4000)) = 12` tầng.

Theo trần “số tầng × n”:

`12 × 4.000 = 48.000` phép so sánh.

Số đếm thực tế là 42.768, thấp hơn trần:

`48.000 - 42.768 = 5.232` phép so sánh.

## 5. Vì sao không đếm phần nối đuôi?

Sau khi một trong hai danh sách hết phần tử, các phần tử còn lại của danh sách kia được đưa thẳng vào kết quả bằng `extend`. Không còn phép so sánh giữa `left[i]` và `right[j]`, nên không tăng bộ đếm.

Với ví dụ 5 chuyến, có 8 phép so sánh thực tế và tổng cộng 4 phần tử được nối đuôi qua các lần trộn. Nếu đếm cả thao tác nối đuôi như phép so sánh thì số đếm sai sẽ là `8 + 4 = 12`.

## 6. Bốn bộ dữ liệu kiểm thử merge_dem

| Trường hợp | left | right | Kết quả mong đợi | Số phép so sánh |
|---|---|---|---|---:|
| Một bên rỗng | `[]` | `[1, 2]` | `[1, 2]` | 0 |
| Bên trái hết trước | `[1]` | `[2, 3]` | `[1, 2, 3]` | 1 |
| Bên phải hết trước | `[2, 3]` | `[1]` | `[1, 2, 3]` | 1 |
| Có phần tử bằng nhau | `[1, 2]` | `[1, 3]` | `[1, 1, 2, 3]` | 3 |

Kết quả chạy thử dự kiến:

```text
([1, 2], 0)
([1, 2, 3], 1)
([1, 2, 3], 1)
([1, 1, 2, 3], 3)
```

## 7. Kết quả sau khi sửa

Chạy `python dem_so_sanh.py`:

```text
5 chuyến: ([250, 250, 275, 290, 310], 8)
n = 1000 | so sánh: 8711 | gấp: -
n = 2000 | so sánh: 19406 | gấp: 2.23
n = 4000 | so sánh: 42768 | gấp: 2.2
```

Kết luận: Kết quả sắp xếp của code cũ vốn đúng, nhưng bộ đếm sai do không đếm nhánh `else` trong `merge_dem` và không cộng `dem_right` trong `merge_sort_dem`. Sau khi sửa hai vị trí này, số phép so sánh được tính đầy đủ ở mọi lần trộn.
