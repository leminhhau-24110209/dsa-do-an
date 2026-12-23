# Nhật ký debug – TV5

Thành viên: Nguyễn Phạm Phú Thiên Ân – MSSV 24110156. Các lỗi dưới đây đều là lỗi em gặp thật khi viết bộ kiểm thử, nối Engine và đo benchmark.

| # | Lỗi | Loại | Trạng thái |
|---|---|---|---|
| 1 | Test dùng `seq` bắt đầu từ 0 bị Engine từ chối | Giả định sai trong test | Đã sửa |
| 2 | Số đo Engine chậm hơn bản ngây thơ vì dùng heap giả (FakeHeap) | Lỗi phép đo | Đã sửa |
| 3 | Thư mục của TV5 nộp nhầm ra gốc repo, ngoài `do-an` | Lỗi cấu trúc thư mục | Đã sửa |

## Lỗi #1 – Test dùng `seq` bắt đầu từ 0 bị Engine từ chối

- **Ngày / commit:** 20/12/2026; bản test đã sửa nằm trong Pull request #4 (merge commit 6ff7d7e).
- **Triệu chứng:** sau khi nối Engine thật vào bộ kiểm thử, chạy `py -m pytest -q "do-an/An - 24110156/tests"` báo `15 failed, 27 passed`. Thông báo lỗi nói `seq` phải là số nguyên dương ("…must be a positive integer"). Bản ngây thơ vẫn đạt cả 21 bài; 15 bài lỗi đều là lượt chạy trên Engine thật.
- **Nguyên nhân gốc:** bộ test đầu tiên (bản nháp do AI soạn) giả định `seq` bắt đầu từ 0. Engine của TV3 kiểm tra trong `_validate_patient` rằng `seq` là số nguyên từ 1 trở lên và ném `ValueError` nếu không. Giả định này được đặt ra khi em chưa đọc code Engine.
- **Cách phát hiện:** chạy pytest trên cả hai cài đặt (naive và Engine); đọc thông báo lỗi, rồi đối chiếu với hàm `_validate_patient` trong `src/engine.py` của TV3. Đồng thời kiểm tra dữ liệu của TV4: nạp 10.000 và 100.000 bệnh nhân vào Engine không bị từ chối, nên cột `seq` trong file CSV đã bắt đầu từ 1 trở lên.
- **Cách sửa:** trong `tests/test_engine.py`, mọi giá trị `seq` được dịch lên 1 (các bài ghi trực tiếp và hai bài ngẫu nhiên dùng `i + 1`). Chạy lại: `42 passed` (21 bài × 2 cài đặt).
- **Test chống tái phát:** toàn bộ 21 bài trong `tests/test_engine.py` dùng `seq` từ 1 và chạy trên cả Engine thật nhờ fixture `q` tham số hóa theo danh sách cài đặt; nếu sau này có test dùng `seq` không hợp lệ, lượt chạy trên Engine sẽ lỗi ngay.
- **Điều rút ra:** phải đọc ràng buộc của hệ thống thật trước khi viết test; một bộ test chỉ đạt trên bản tham chiếu (naive) chưa chứng minh được Engine đúng.

## Lỗi #2 – Số đo Engine chậm hơn bản ngây thơ vì dùng heap giả (FakeHeap)

- **Ngày / commit:** 20/12/2026; phát hiện trước khi Heap của TV2 vào main; sửa ở commit 4f00b38 (`adapters.py`: `HEAP_MODE = "real"`) và commit 37adf92 (kết quả benchmark với heap thật).
- **Triệu chứng:** lần chạy thử (`--repeats 1 --ops 20`), `call_next` của Engine chậm hơn bản ngây thơ, và chậm hơn nhiều ở quy mô lớn:

  | Thao tác `call_next` | 10.000 | 100.000 |
  |---|---|---|
  | Bản ngây thơ | 941,9 µs | 7.191,1 µs |
  | Engine (lần chạy thử) | 1.201,4 µs | 18.932,3 µs |

  Điều này vô lý, vì Engine dùng heap nên phải nhanh hơn.
- **Nguyên nhân gốc:** lúc đó Heap thật của TV2 chưa vào main, nên `adapters.py` tạm dùng `FakeHeap` trong `tests/tv3_doubles.py` của TV3. `FakeHeap.pop` dùng `min()` trên cả danh sách rồi `list.remove`, tức O(n), thậm chí nặng hơn bản ngây thơ. Số đo đó không phản ánh Engine thật.
- **Cách phát hiện:** nhận thấy `call_next` của Engine ở 100.000 lớn hơn bản ngây thơ, rồi đọc `FakeHeap` trong `tv3_doubles.py`.
- **Cách sửa:** không dùng số đo đó. Chờ Heap của TV2 merge vào main (PR #3), sửa `bench/adapters.py`: thêm thư mục của TV2 vào `SRC_DIRS`, đặt `HEAP_MODE = "real"`, đổi sang `from heap import Heap`. Chạy lại `pytest` (42 passed) rồi đo lại với `--repeats 5 --ops 200`.
- **Kết quả sau khi sửa** (trung vị, µs): `call_next` của Engine là 71,8 ở 10.000 và 84,9 ở 100.000 (bản ngây thơ: 460,5 và 5.857,0). Thời gian của Engine tăng khoảng 1,2 lần khi n tăng 10 lần, khớp dự đoán O(log n) (khoảng 1,25 lần).
- **Test chống tái phát:** mặc định trong repo là `HEAP_MODE = "real"`; README của TV5 ghi rõ số đo chỉ có giá trị với heap thật; và kiểm tra bằng hình dạng tăng trưởng: `call_next` của Engine phải tăng gần 1,25 lần (không tăng theo n) khi quy mô tăng 10 lần.

## Lỗi #3 – Thư mục của TV5 nộp nhầm ra gốc repo, ngoài `do-an`

- **Ngày / commit:** 20/12/2026; Pull request #4 (đặt nhầm chỗ); sửa bằng commit fb59af5 (xóa bản ở gốc), Pull request #6 và #7 (đưa thư mục vào `do-an`).
- **Triệu chứng:** sau khi merge PR #4, thư mục `An - 24110156` nằm ở gốc repo, cạnh `bai-tap` và `do-an`, trong khi mọi thành viên khác nằm trong `do-an/<Tên - MSSV>`.
- **Hậu quả suy ra từ code:** `bench/adapters.py` tính đường dẫn tới `src` của Khang, Hậu, Duy từ thư mục `do-an` (`DOAN = HERE.parents[2]`). Nếu thư mục nằm ở gốc repo thì đường dẫn này sai và Engine không import được.
- **Nguyên nhân gốc:** khi upload file lên GitHub, em đang đứng ở trang gốc của repo thay vì bên trong thư mục `do-an`; GitHub đặt file vào đúng nơi đang đứng.
- **Cách phát hiện:** xem lại trang chính của nhánh `main` sau khi merge.
- **Cách sửa:** upload lại thư mục vào `do-an` qua Pull request, merge, rồi xóa bản nằm ở gốc repo.
- **Test chống tái phát:** trước khi merge, mở tab "Files changed" và kiểm tra mọi đường dẫn bắt đầu bằng `do-an/An - 24110156/`; sau khi merge, chạy `pytest "do-an/An - 24110156/tests"` từ thư mục gốc repo phải ra `42 passed`.
