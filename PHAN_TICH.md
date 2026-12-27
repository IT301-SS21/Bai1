# Phân tích lỗi `find_route` — IT301 Session 19 Ex05

## 1. Chạy tay `find_route(routes, "TD-11")` (mã cũ, giới hạn 5 vòng)
Danh sách: `routes = ["BT-02", "Q1-01", "Q1-07", "Q3-02", "TD-05", "TD-11"]` (`len = 6`).

| Vòng | `lo` | `hi` | `mid` | `routes[mid]` | Quyết định | Độ dài đoạn (`hi - lo + 1`) |
| :---: | :---: | :---: | :---: | :---: | :--- | :---: |
| 1 | 0 | 5 | 2 | `"Q1-07"` | `< "TD-11"` -> `lo = mid` (2) | 4 |
| 2 | 2 | 5 | 3 | `"Q3-02"` | `< "TD-11"` -> `lo = mid` (3) | 3 |
| 3 | 3 | 5 | 4 | `"TD-05"` | `< "TD-11"` -> `lo = mid` (4) | 2 |
| 4 | 4 | 5 | 4 | `"TD-05"` | `< "TD-11"` -> `lo = mid` (4) | 2 |
| 5 | 4 | 5 | 4 | `"TD-05"` | `< "TD-11"` -> `lo = mid` (4) | 2 |

Từ vòng 4 trở đi, đoạn kẹt ở `[4, 5]` và lặp vô hạn.

## 2. Câu hỏi soát lỗi, vòng bắt đầu treo và dòng gây ra
- **Câu hỏi soát lỗi trả lời "không":** Câu hỏi 3 (*"Đoạn có ngắn đi ít nhất một phần tử sau mỗi vòng không?"*).
- **Bắt đầu từ vòng:** Vòng 4 (độ dài giữ nguyên là 2).
- **Dòng lệnh gây ra:** `lo = mid` trong nhánh `elif routes[mid] < route:`.

## 3. Chỉ sửa `lo = mid + 1` và chạy tay `find_route(routes, "AA-00")`
- **Hàm có dừng không?** **Không**, vẫn treo vô hạn.
- **Các vòng:**
  - Vòng 1: `lo=0, hi=5, mid=2, routes[2]="Q1-07" > "AA-00"` -> `hi = mid` (2), độ dài = 3.
  - Vòng 2: `lo=0, hi=2, mid=1, routes[1]="Q1-01" > "AA-00"` -> `hi = mid` (1), độ dài = 2.
  - Vòng 3: `lo=0, hi=1, mid=0, routes[0]="BT-02" > "AA-00"` -> `hi = mid` (0), độ dài = 1.
  - Vòng 4: `lo=0, hi=0, mid=0, routes[0]="BT-02" > "AA-00"` -> `hi = mid` (0), độ dài = 1.
  - Vòng 5: `lo=0, hi=0, mid=0, routes[0]="BT-02" > "AA-00"` -> `hi = mid` (0), độ dài = 1.
- **Dòng lỗi thứ hai:** `hi = mid` trong nhánh `else:` (cần sửa thành `hi = mid - 1`).

## 4. Vì sao `Q1-07`, `BT-02`, `Q1-01` không bị treo ở mã cũ?
- `Q1-07`: khớp ngay ở `mid = 2` ngay vòng 1, trả về `2` trước khi thu hẹp đoạn.
- `BT-02`: `mid = 2` (`hi -> 2`), `mid = 1` (`hi -> 1`), `mid = 0` khớp `BT-02` và trả về `0`.
- `Q1-01`: `mid = 2` (`hi -> 2`), `mid = 1` khớp `Q1-01` và trả về `1`.
Cả ba đều trúng phần tử trước khi rơi vào trạng thái đoạn 1–2 phần tử lệch biên không khớp.

## 5. Chứng minh hàm luôn dừng sau khi sửa
Giả sử ở đầu vòng lặp `lo <= hi`, độ dài đoạn là `len_old = hi - lo + 1 >= 1`, và `mid = (lo + hi) // 2` thỏa `lo <= mid <= hi`. Nếu `routes[mid] != route`:
- Nhánh `routes[mid] < route`: cập nhật `lo' = mid + 1`, độ dài mới `hi - lo' + 1 = hi - mid <= hi - lo = len_old - 1`.
- Nhánh `routes[mid] > route`: cập nhật `hi' = mid - 1`, độ dài mới `hi' - lo + 1 = mid - lo <= hi - lo = len_old - 1`.

Mỗi vòng không tìm thấy đều giảm độ dài đoạn ít nhất 1, nên sau hữu hạn bước `lo > hi` (hoặc `hi < 0`) và vòng lặp kết thúc.

## 6. Số vòng tối đa với list 500 tuyến
- Cần tối đa **9 vòng**.
- Giải thích: mỗi vòng chia đôi không gian tìm kiếm; với $n = 500$, $\lceil \log_2(500 + 1) \rceil = 9$ vì $2^8 - 1 = 255 < 500 \le 511 = 2^9 - 1$.

## 7. Độ phức tạp
- **Thời gian:** $O(\log n)$
- **Bộ nhớ phụ:** $O(1)$

## 8. Sáu bộ dữ liệu kiểm thử

| STT | Nhóm bộ test | `routes` | `route` | Mong đợi | Kết quả thật (sau sửa) |
| :---: | :--- | :--- | :--- | :---: | :---: |
| 1 | List rỗng | `[]` | `"Q1-07"` | `None` | `None` |
| 2 | Một tuyến (nhỏ hơn / lớn hơn) | `["Q1-07"]` | `"AA-00"` / `"TD-11"` | `None` / `None` | `None` / `None` |
| 3 | Hai tuyến (tìm từng tuyến) | `["BT-02", "TD-11"]` | `"BT-02"` / `"TD-11"` | `0` / `1` | `0` / `1` |
| 4 | Tuyến đầu | `["BT-02", "Q1-01", "Q1-07", "Q3-02", "TD-05", "TD-11"]` | `"BT-02"` | `0` | `0` |
| 5 | Tuyến cuối | `["BT-02", "Q1-01", "Q1-07", "Q3-02", "TD-05", "TD-11"]` | `"TD-11"` | `5` | `5` |
| 6 | Mã không có | `["BT-02", "Q1-01", "Q1-07", "Q3-02", "TD-05", "TD-11"]` | `"Q2-04"` | `None` | `None` |
