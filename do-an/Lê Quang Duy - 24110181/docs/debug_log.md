# Nhật ký debug và bộ test – TV4 (Lê Quang Duy)

Chỉ ghi lỗi đã thật sự xảy ra và tái hiện được. Lỗi 4–9 do AI (Claude) tìm ra khi rà lại phần TV4 ngày 22/12/2026: viết test trước, chạy thấy hỏng, rồi mới sửa.

## 1. Lỗi đã gặp

### Lỗi 1 – CLI không tìm thấy engine, heap
- **Ngày / commit:** 20/12/2026, `569270f`
- **Triệu chứng:** chạy `python src/cli.py` trong repo nhóm thì báo không tìm thấy module.
- **Nguyên nhân gốc:** `cli.py` giả định mọi file nằm chung một thư mục `src/`, trong khi repo để mỗi người một thư mục.
- **Cách phát hiện:** chạy ghép với code thật. Test riêng không lộ ra vì dùng engine giả.
- **Cách sửa:** thêm `src/` của TV1, TV2, TV3 vào `sys.path` ở đầu `cli.py`.
- **Test chống tái phát:** `test_tich_hop.py` (gọi `tao_engine()` thật).

### Lỗi 2 – Nhập mã rỗng thì CLI văng
- **Ngày:** 21/12/2026, commit "huong dan chay CLI, CSV demo..."
- **Triệu chứng:** chọn 3 hoặc 5 rồi Enter với mã rỗng, Engine ném `ValueError`, CLI không bắt.
- **Cách phát hiện:** TV3 (Khang) báo trong `integration_log.md`.
- **Cách sửa:** thêm `nhap_ma()`, hỏi lại đến khi mã không rỗng.
- **Test chống tái phát:** `test_ma_rong_thi_hoi_lai`.

### Lỗi 3 – `tests/patient.py` che mất lớp Patient thật
- **Ngày:** Khang gặp khi tích hợp và ghi trong `integration_log.md`; sửa ở phần TV4 ngày 22/12/2026
- **Triệu chứng:** test CLI với Engine thật báo `TypeError: replace() should be called on dataclass instances` (3 test hỏng).
- **Nguyên nhân gốc:** `tests/` đứng trước trong `sys.path`, nên Python nạp bản Patient tạm (class thường) thay cho dataclass của TV3.
- **Cách sửa:** xóa `tests/patient.py`, vì đã có `patient.py` thật của TV3.
- **Test chống tái phát:** cả 3 test trong `test_tich_hop.py`.

### Lỗi 4 – Không đọc được CSV lưu từ Excel
- **Triệu chứng:** file đủ cột nhưng báo `File thiếu cột: id`.
- **Nguyên nhân gốc:** Excel lưu "CSV UTF-8" thêm BOM ở đầu file, tên cột đầu thành `\ufeffid`.
- **Cách sửa:** `storage.load` mở file bằng `utf-8-sig`.
- **Test chống tái phát:** `test_file_luu_tu_excel_co_bom`.

### Lỗi 5 – Dòng CSV thiếu ô báo lỗi khó hiểu
- **Triệu chứng:** dòng `BN000002,Binh` gây `TypeError: int() argument must be... not 'NoneType'`, không biết dòng nào.
- **Nguyên nhân gốc:** `csv.DictReader` điền `None` vào ô thiếu, rồi code gọi `int(None)`.
- **Cách sửa:** bắt lỗi trong `storage.load`, ném `ValueError` kèm số dòng.
- **Test chống tái phát:** `test_dong_hong_bao_dung_so_dong`.

### Lỗi 6 – Dấu cách thừa làm không tìm thấy mã
- **Triệu chứng:** file có mã `"BN1 "`, nạp xong tìm `BN1` thì không thấy.
- **Nguyên nhân gốc:** CLI cắt dấu cách ở mã người dùng gõ, còn `storage.load` thì không cắt.
- **Cách sửa:** thêm `.strip()` cho `id` và `name` khi nạp.
- **Test chống tái phát:** `test_cat_dau_cach_thua`.
- **Ghi chú:** Hậu (TV1) cũng đã sửa lỗi này trên main ở commit `7679cd6`; khi gộp giữ test `test_cat_dau_cach_o_ma` của Hậu.

### Lỗi 7 – Gõ `²` ở ô mức khẩn thì CLI văng
- **Triệu chứng:** `ValueError: invalid literal for int() with base 10: '²'`.
- **Nguyên nhân gốc:** `"²".isdigit()` là `True` nhưng `int("²")` lại lỗi.
- **Cách sửa:** so sánh thẳng với `"1"` đến `"5"`.
- **Test chống tái phát:** `test_urgency_ky_tu_so_la`.

### Lỗi 8 – Một dòng xấu làm hỏng cả lần nạp
- **Triệu chứng:** file có một dòng urgency 9 thì chương trình dừng với traceback; nạp file không tồn tại cũng vậy.
- **Nguyên nhân gốc:** `nap_du_lieu` và `main` không bắt lỗi do Engine và storage ném ra.
- **Cách sửa:** dòng Engine từ chối thì báo mã và bỏ qua; không mở được file thì in thông báo rồi dừng.
- **Test chống tái phát:** `test_nap_file_co_dong_engine_tu_choi`, `test_file_nap_khong_ton_tai`.

### Lỗi 9 – Lưu lỗi thì mất cả phiên làm việc
- **Triệu chứng:** chọn 0 mà không ghi được file thì chương trình văng, mất mọi thay đổi.
- **Nguyên nhân gốc:** `chay()` không bắt `OSError` từ `storage.save` (trên Windows, file đang mở trong Excel sẽ gây `PermissionError`).
- **Cách phát hiện:** thử lưu vào thư mục không tồn tại; test giả lập `PermissionError`.
- **Cách sửa:** báo lỗi rồi quay lại menu để lưu lại.
- **Test chống tái phát:** `test_luu_loi_thi_khong_mat_phien`.

## 2. Bộ test của TV4 (42 test)

Chạy trong thư mục TV4: `python -m unittest discover -s tests -v`

| File | Số test | Kiểm tra gì |
|---|---|---|
| `test_recent.py` | 10 | TC3: rỗng, chưa đầy, vừa đầy, ghi đè, đối chiếu ngẫu nhiên với list, chi phí `push`/`latest` |
| `test_storage.py` | 12 | Lưu rồi nạp không đổi, file rỗng, thiếu cột, dòng hỏng, BOM, dấu cách, không tự sắp xếp |
| `test_gen_data.py` | 2 | Mã không trùng, đủ mức 1–5, hai file CSV đúng 10.000 và 100.000 dòng, đúng seed 42 |
| `test_cli.py` | 15 | Từng mục menu, nhập sai, nạp lỗi, lưu lỗi (dùng Engine thật) |
| `test_tich_hop.py` | 3 | Một phiên đủ 6 chức năng với Engine thật (MC1, MC2, TC1, TC2, TC3), lưu rồi nạp lại |

## 3. Bằng chứng hiệu năng

- MC1, MC2, TC1: số liệu do TV5 (Ân) đo ở 10.000 và 100.000 bệnh nhân, xem `docs/benchmark/README.md`. TV4 chỉ vẽ biểu đồ.
- TC3: không đo giờ mà đếm số ô được chạm. `test_chi_phi_push_O1_latest_On` cho thấy `push` luôn ghi đúng 1 ô với buffer 10 ô lẫn 1000 ô, còn `latest(5)` đọc đúng 5 ô. Kết quả khớp O(1) và O(n) đã phân tích trong D3.

## 4. Phản tư của Duy

- **Khó nhất:** em chưa hiểu được tường tận code.
- **Em đã kiểm tra thế nào:** em có tự chạy test trên web. Riêng bản 42 test ở trên là do AI chạy, em chưa tự chạy lại.
- **Nếu làm lại:** em sẽ đọc hiểu từng phần code ngay khi làm, không để dồn tới cuối.
