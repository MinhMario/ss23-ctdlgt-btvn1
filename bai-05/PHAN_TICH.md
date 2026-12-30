# Phân tích lỗi: đối soát hai khoản đặt cọc

## 1. Chạy tay mã hiện tại (khoản chuyển 700)

Sổ `amounts = [900, 350, 1250, 600, 350, 800]`, `transfer = 700`:

| j | `amounts[j]` | `seen` lúc tra | `need` (`700 - amounts[j]`) | Có trong `seen`? |
|---:|---:|---|---:|---|
| 0 | 900 | `[900]` | -200 | Không |
| 1 | 350 | `[900, 350]` | 350 | **Có** (tại vị trí 1) → trả sai `((1, 1), 2)` |

## 2. Lỗi ghép một đơn với chính nó

- **Dòng gây lỗi:** dòng 8 (`seen.append(amounts[j])`) nằm **trước** bước tra `if need in seen:`.
- **Trái với giải thuật:** trái với quy tắc **tra trước (B4), ghi sau (B5)** — lúc tra, `seen` chỉ được chứa các đơn đứng **trước** `j`.
- **Vì sao khoản 1500 và 1600 không lộ lỗi?** Vì trong sổ không có đơn nào bằng một nửa khoản chuyển (`750` hoặc `800` đứng trước cặp khớp: `800` ở tận cuối sổ sau khi đã tìm ra cặp `350 + 1250 = 1600`), nên `need != amounts[j]` tại mọi bước đã xét, do đó đơn hiện tại không tự khớp với chính nó.

## 3. Vì sao một vòng lặp mà vẫn $O(n^2)$

- `seen` là một `list`, nên mỗi lần kiểm tra `need in seen` Python phải duyệt tuần tự qua toàn bộ các phần tử đang có trong `seen` (chi phí $O(j)$ ở bước thứ $j$).
- Với $n = 60.000$ đơn không có cặp nào khớp, tổng số phép so sánh trong `need in seen` là:
  $$1 + 2 + \dots + 60.000 = \frac{60.000 \times 60.001}{2} \approx 1{,}8 \times 10^9 \text{ phép so sánh}$$
- Dù code chỉ có một vòng `for`, thao tác `in` trên `list` bên trong bản chất là một vòng lặp ẩn, nên tổng độ phức tạp vẫn là **$O(n^2)$**.

## 4. Ghi gì vào từ điển

Cần ghi `seen[amounts[j]] = j` (ánh xạ **số tiền → vị trí trong sổ**) thay vì chỉ lưu số tiền (như `set`), vì khi tìm thấy `need in seen`, hàm phải trả về **đúng cặp chỉ số `(i, j)` trong sổ gốc** để kế toán đánh dấu hai đơn đã thu.

## 5. Chạy tay sau khi sửa (khoản chuyển 700)

| j | `amounts[j]` | `need` | `seen` lúc tra | Kết quả |
|---:|---:|---:|---|---|
| 0 | 900 | -200 | `{}` | Không có → ghi `900: 0` |
| 1 | 350 | 350 | `{900: 0}` | Không có → ghi `350: 1` |
| 2 | 1250 | -550 | `{900: 0, 350: 1}` | Không có → ghi `1250: 2` |
| 3 | 600 | 100 | `{900: 0, 350: 1, 1250: 2}` | Không có → ghi `600: 3` |
| 4 | 350 | 350 | `{900: 0, 350: 1, 1250: 2, 600: 3}` | **Có** (`seen[350] = 1`) → dừng ở `j = 4`, trả `((1, 4), 5)` |

## 6. Sổ có nhiều đơn cùng số tiền

- Với hai đơn cùng 350 ở vị trí 1 và 4: khi `j = 4`, `seen[350]` đang là **`1`** → hàm trả cặp `(1, 4)` và dừng ngay.
- Nếu sổ có **ba** đơn 350 (ví dụ ở vị trí 1, 4 và 5): hàm vẫn dừng ngay khi gặp đơn 350 thứ hai ở `j = 4`, trả về cặp **`(1, 4)`** (hai đơn đầu tiên) mà không cần xét tới đơn thứ ba.

## 7. Độ phức tạp, so với hai con trỏ

- **Sau khi sửa (bảng băm `dict`):**
  - Thời gian: **$O(n)$** trung bình (mỗi lần tra `need in seen` và gán `seen[amounts[j]] = j` là $O(1)$).
  - Bộ nhớ phụ: **$O(n)$** để lưu từ điển `seen`.
- **So với hai con trỏ:** hai con trỏ yêu cầu mảng **đã sắp xếp** ($O(n \log n)$). Nếu xếp lại `amounts` thì làm **mất vị trí gốc** trong sổ (muốn giữ phải lưu thêm cặp `(giá trị, chỉ số)` và vẫn chậm hơn $O(n)$ của bảng băm). Vì kế toán cần đúng vị trí gốc trên sổ chưa xếp, duyệt một lượt với `dict` vừa đơn giản hơn vừa nhanh hơn.

## 8. Bộ dữ liệu thử

| Dữ liệu `(amounts, transfer)` | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| `([], 1500)` (sổ rỗng) | `(None, 0)` | `(None, 0)` |
| `([900], 1800)` (một đơn) | `(None, 1)` | `(None, 1)` |
| `([900, 900], 1800)` (hai đơn cùng số tiền) | `((0, 1), 2)` | `((0, 1), 2)` |
| `(AMOUNTS, 1800)` (chuyển = 2 × đơn duy nhất `900`) | `(None, 6)` | `(None, 6)` |
| `([100, 200, 300], 999)` (không có cặp) | `(None, 3)` | `(None, 3)` |
