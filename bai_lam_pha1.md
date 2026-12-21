# BÀI LÀM PHA 1 – HACKATHON 02 (TECHCARE)

- **Mã đề:** H02
- **Họ tên: Nguyễn Đức Anh**
- **Lớp:CNTT4**
- **Link repository:** https://github.com/nducanhh0402/CNTT4_CTDL-GT_H02
- **Hệ điều hành (Windows/macOS):** Windows 10
- **Phiên bản Python (gõ `python --version`):** Python 3.14.4

## Câu 1. Phân tích độ phức tạp thuật toán


| Hàm              | Độ phức tạp thời gian (xấu nhất) | Lý do (một câu) |
| ----------------- | --------------------------------------- | ------------------ |
| tim_yeu_cau       | O(n)                                    | Trường hợp xấu nhất (mã nằm ở cuối danh sách hoặc không tồn tại), vòng lặp `for` phải duyệt qua toàn bộ `n` phần tử của danh sách. |
| dem_yeu_cau_trung | O(n^2)                                  | Hai vòng lặp `for` lồng nhau luôn thực hiện `n(n - 1) / 2` phép so sánh cho mọi cặp phần tử trong danh sách. |
| kiem_tra_tat_ca   | O(n)                                    | Trường hợp xấu nhất (tất cả yêu cầu đều có trạng thái `"completed"` hoặc chỉ phần tử cuối khác `"completed"`), vòng lặp `for` phải duyệt hết cả `n` phần tử. |

## Câu 2. Cài đặt hàng đợi bằng danh sách liên kết đơn

> Chấm trực tiếp trên file `techcare/hang_doi.py`. Đánh dấu `[x]` vào các mục đã hoàn thành.

- [x]  enqueue
- [x]  dequeue (gồm trường hợp hàng rỗng và lấy phần tử cuối cùng)
- [x]  size

## Câu 3. Quản lý yêu cầu với chức năng Hoàn tác

> Chấm trực tiếp trên file `techcare/quan_ly_yeu_cau.py`.

- [x]  them_yeu_cau
- [x]  xoa_yeu_cau
- [x]  hoan_tac

## Câu 4. Chức năng Làm lại

> Chấm trực tiếp trên file `techcare/quan_ly_yeu_cau.py`.

- [x]  hoan_tac đẩy thao tác vào _lam_lai
- [x]  lam_lai
- [x]  them_yeu_cau, xoa_yeu_cau xoá hết _lam_lai khi có thao tác mới

## Câu 5. Bài toán đệ quy

> Mục a và phần sửa hàm ở mục b chấm trực tiếp trên file `techcare/de_quy.py`.

- [x]  tong_chi_phi
- [x]  la_doi_xung (đã sửa trường hợp cơ sở)

### b) Chuỗi gây lỗi

```text
ABBA
```

### b) Tên lỗi Python báo

```text
IndexError: string index out of range
```

### b) Nguyên nhân

Trường hợp cơ sở ban đầu chỉ kiểm tra `len(ma) == 1` mà bỏ sót trường hợp chuỗi rỗng `len(ma) == 0`. Khi truyền chuỗi rỗng `""` hoặc chuỗi đối xứng độ dài chẵn như `"ABBA"` (gọi đệ quy giảm dần về `"BB"` rồi `""`), hàm chạy tiếp xuống lệnh `if ma[0] != ma[-1]:` trên chuỗi rỗng nên gây lỗi `IndexError`.
