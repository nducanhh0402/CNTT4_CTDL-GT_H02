# BÀI LÀM PHA 2 – HACKATHON 02 (TECHCARE)

- **Mã đề:** H02
- **Họ tên:** Nguyễn Đức Anh
- **Lớp:** CNTT4
- **Link repository:** https://github.com/nducanhh0402/CNTT4_CTDL-GT_H02
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** Gemini
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**

## Câu 6. Hủy yêu cầu hỗ trợ khỏi hàng đợi

> Chấm trực tiếp trên file `techcare/hang_doi.py` (phương thức `huy_yeu_cau`).

- [x] huy_yeu_cau

## Câu 7. Kiểm thử bằng pytest

> Hai hàm test chấm trực tiếp trên file `techcare/test_huy_yeu_cau.py`.

### Kết quả chạy `python -m pytest -q test_huy_yeu_cau.py`

```text
..                                                                       [100%]
============================== warnings summary ===============================
..\..\..\AppData\Local\Programs\Python\Python314\Lib\site-packages\anyio\pytest_plugin.py:14
  C:\Users\bkt\AppData\Local\Programs\Python\Python314\Lib\site-packages\anyio\pytest_plugin.py:14: PytestRemovedIn10Warning: _pytest.python.CallSpec2 has been renamed to CallSpec.
  The CallSpec2 alias will be removed in pytest 10.
  Update imports to use CallSpec instead.
  See https://docs.pytest.org/en/stable/deprecations.html#callspec2-renamed
    from _pytest.python import CallSpec2

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
2 passed, 1 warning in 0.02s
```

## Câu 8. Kiểm chứng và phân tích

### a) Kết quả chạy `python kiem_chung.py`

```text
TH1. Hàng đợi rỗng, gọi huy_yeu_cau('TC001')
   huy_yeu_cau trả False; to_list() = []; size() = 0; head is None: True; tail is None: True
TH2. Hàng đợi chỉ có TC001, hủy TC001
   huy_yeu_cau trả True; to_list() = []; size() = 0; head is None: True; tail is None: True
TH3. Hàng TC001, TC002, TC003; hủy phần tử cuối rồi thêm TC004
   huy_yeu_cau trả True; to_list() = ['TC001', 'TC002']; size() = 2; head is None: False; tail is None: False
   Sau khi thêm TC004: to_list() = ['TC001', 'TC002', 'TC004']; size() = 3; head is None: False; tail is None: False
TH4. Hàng TC001, TC002; gọi huy_yeu_cau('TC999') (không có trong hàng)
   huy_yeu_cau trả False; to_list() = ['TC001', 'TC002']; size() = 2; head is None: False; tail is None: False
```

| Trường hợp | Đúng/Sai | Nếu Sai: giải thích nguyên nhân |
|---|---|---|
| TH1. Hàng đợi rỗng | Đúng | — |
| TH2. Hàng đợi chỉ có 1 phần tử và hủy phần tử đó | Đúng | — |
| TH3. Hủy phần tử cuối hàng rồi thêm phần tử mới | Đúng | — |
| TH4. Hủy mã không tồn tại | Đúng | — |

### b) Phân tích độ phức tạp của `huy_yeu_cau`

| Bước | Độ phức tạp (xấu nhất) | Lý do (một câu) |
|---|---|---|
| Tìm Node cần hủy | O(n) | Trường hợp xấu nhất (mã ở cuối hàng hoặc không tồn tại), phải duyệt tuần tự từ `head` qua toàn bộ `n` Node trong hàng đợi. |
| Gỡ Node khỏi danh sách liên kết (đã biết Node đứng trước) | O(1) | Chỉ thực hiện một số hằng số phép gán cập nhật con trỏ (`prev.next`, `head`, `tail`) và giảm biến `_size`. |
| Tổng thể `huy_yeu_cau()` | O(n) | Thời gian thực hiện tổng cộng là `O(n) + O(1)`, bị chi phối bởi bước tìm kiếm tuyến tính `O(n)`. |

Nếu sử dụng danh sách liên kết đôi thì độ phức tạp tổng thể có giảm không? Giải thích:

Không giảm, độ phức tạp tổng thể trong trường hợp xấu nhất vẫn là `O(n)`. Vì `huy_yeu_cau(ma)` chỉ biết giá trị mã `ma` chứ chưa có sẵn con trỏ trỏ trực tiếp tới `Node` cần hủy, nên dù danh sách liên kết đôi giúp gỡ một `Node` bất kỳ trong `O(1)`, bước tìm `Node` đầu tiên chứa `ma` vẫn phải duyệt tuần tự từ đầu hàng tốn `O(n)` trong trường hợp xấu nhất.
