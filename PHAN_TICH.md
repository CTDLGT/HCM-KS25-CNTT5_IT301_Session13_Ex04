# Phân tích lỗi: bảng tài xế tự mở rộng

Lời giải luyện tập được xây dựng với sự hỗ trợ của AI. Để làm bài ở mức AI-0, sinh viên cần tự thực hiện và kiểm chứng lại.

## 1. Chạy tay kịch bản (mã hiện tại)

Bắt đầu với size 0, capacity 8. Bảng dưới ghi trạng thái sau từng lệnh và được đối chiếu bằng cách chạy mã gốc.

| Lệnh put | _size | _capacity | load_factor() | Gọi _resize? |
|---:|---:|---:|---:|---|
| 1 | 1 | 8 | 0 | Không |
| 2 | 2 | 8 | 0 | Không |
| 3 | 3 | 8 | 0 | Không |
| 4 | 4 | 8 | 0 | Không |
| 5 | 5 | 8 | 0 | Không |
| 6 | 6 | 8 | 0 | Không |
| 7 | 7 | 8 | 0 | Không |
| 8 | 24 | 32 | 0 | Có, hai lần lồng nhau |
| 9 | 25 | 32 | 0 | Không |
| 10 | 26 | 32 | 0 | Không |
| 11 | 27 | 32 | 0 | Không |
| 12 | 28 | 32 | 0 | Không |
| 13 | 29 | 32 | 0 | Không |

## 2. Phép chia trong load_factor và lần mở rộng đầu

`//` là phép chia lấy phần nguyên. Khi size nhỏ hơn capacity, kết quả luôn bằng 0. Khi size chạm capacity, kết quả tạm thời là 1 và điều kiện lớn hơn hoặc bằng 0,75 mới đúng. Vì vậy lần mở rộng đầu xảy ra ở tài xế thứ 8, dù ngưỡng thật đã bị vượt ở tài xế thứ 7. Sau khi sửa thành `/`, hệ số tải có phần thập phân, chẳng hạn 7/8 = 0,875.

## 3. put bên trong _resize

Mỗi `put` lại tăng size khi khóa được chèn vào bảng mới. Tám cặp cũ được đưa lại từ bảng 8 ô, khiến size từ 8 tăng thành 16. Mở rộng lồng nhau tiếp tục đếm tám cặp đó và size tăng lên 24 dù vẫn có tám tài xế thật.

```text
put tài xế 8 (size=8, capacity=8)
  _resize (capacity=16)
    put lại 8 cặp (size=16)
      _resize (capacity=32)
        put lại 8 cặp (size=24)
      kết thúc resize trong
  kết thúc resize ngoài (size=24, capacity=32)
```

Sửa bằng cách đưa mỗi cặp thẳng vào bucket theo chỉ số mới. Size giữ nguyên và không phát sinh lời gọi put.

## 4. Chỉ sửa phép chia thì còn lỗi gì

Chạy bản mã gốc với thay đổi duy nhất từ `//` sang `/` cho kết quả sau.

| Tài xế | Size thực tế | Capacity | Hệ số tải |
|---:|---:|---:|---:|
| 6 | 18 | 32 | 0.5625 |
| 7 | 19 | 32 | 0.59375 |
| 13 | 37 | 64 | 0.578125 |

Tra đủ 13/13 tên, nhưng size bị đếm lặp. Dấu `>=` còn gây mở rộng sớm ngay khi thêm tài xế thứ 6. Cả hai lỗi vẫn cần sửa.

## 5. > 0.75 hay >= 0.75

Với 8 ô, `>=` kích hoạt ở khóa thứ 6 (6/8 = 0,75), còn `>` kích hoạt ở khóa thứ 7. Chạy cả hai biến thể với phép đặt lại bucket đúng, 1.000 tài xế cho kết quả sau.

| Điều kiện | Số ô cuối | Số lần mở rộng | Tổng số cặp chuyển |
|---|---:|---:|---:|
| > 0.75 | 2048 | 8 | 1538 |
| >= 0.75 | 2048 | 8 | 1530 |

Sức chứa cuối giống nhau ở 1.000 tài xế, nhưng thời điểm mở rộng khác nhau. Đề yêu cầu dấu `>`.

## 6. Số lần mở rộng và số cặp băm lại với 100 tài xế

| Lần mở rộng | Tài xế thứ | Số ô mới | Số cặp băm lại |
|---:|---:|---:|---:|
| 1 | 7 | 16 | 7 |
| 2 | 13 | 32 | 13 |
| 3 | 25 | 64 | 25 |
| 4 | 49 | 128 | 49 |
| 5 | 97 | 256 | 97 |
| Tổng | | | 191 |

Sau 100 tài xế, chương trình cho size 100, capacity 256, hệ số tải 0.390625. Kiểm tra tất cả cặp đều nằm đúng chỉ số mới.

## 7. Gấp đôi hay cộng thêm 8 ô

Gấp đôi sức chứa giúp số lần mở rộng tăng theo log n và tổng chi phí băm lại tăng tuyến tính theo số khóa. Cộng 8 ô làm bảng phải chuyển dữ liệu ngày càng lớn sau mỗi vài lần thêm khóa, tổng chi phí có thể tăng theo O(n²).

Thực nghiệm 1.000 tài xế, cùng ngưỡng > 0.75.

| Cách tăng số ô | Số ô cuối | Số lần mở rộng | Số cặp băm lại |
|---|---:|---:|---:|
| Gấp đôi | 2048 | 8 | 1538 |
| Cộng 8 | 1336 | 166 | 83332 |

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| Thêm 6 tài xế | Size 6, 8 ô, tải 0.75 | 6, 8, 0.75 |
| Thêm 7 tài xế | Size 7, 16 ô, tải 0.4375 | 7, 16, 0.4375 |
| Cập nhật TX1001 20 lần sau khi thêm 6 tài xế | Size 6, 8 ô, tên cuối cùng moi 20 | 6, 8, moi 20, không mở rộng |
| 100 tài xế | Size 100, 256 ô, tất cả cặp đúng ô | 100, 256, mọi cặp đúng ô (True) |
| Tìm TX9999 không có | None hoặc giá trị mặc định | None; truyền "vang" thì trả "vang" |

## 9. Kết quả chạy chương trình

Lệnh `python -B -X utf8 bang_tai_xe_mo_rong.py`.

```text
Sau  6 tài xế:  8 ô, size  6, hệ số tải 0.75
Sau  7 tài xế: 16 ô, size  7, hệ số tải 0.4375
Sau 13 tài xế: 32 ô, size 13, hệ số tải 0.40625
Tra đúng: 13/13
```

Lệnh `python -B -m pytest -q -p no:cacheprovider` cho **5 passed in 0.02s**.
Các ca bổ sung ở mục 5–8 được chạy bằng Python, với lớp quan sát ghi lại số cặp tại từng lần mở rộng để thu số liệu thực nghiệm.
