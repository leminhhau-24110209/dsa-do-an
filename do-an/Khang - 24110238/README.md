# ClinicQueue – TV3 · Bùi Sĩ Khang (24110238)

Em phụ trách Engine, phần kết nối các cấu trúc dữ liệu của nhóm để quản lý hàng chờ khám bệnh. Với TC2 (hủy lượt chờ), Engine phải bảo đảm bệnh nhân đã hủy sẽ không được gọi, không còn tra được trong danh sách chờ và không xuất hiện thêm trong lịch sử gọi khám.

## Các tệp trong thư mục

| Tệp | Chức năng |
| --- | --- |
| [src/patient.py](src/patient.py) | Định nghĩa bản ghi Patient gồm id, name, urgency và seq. |
| [src/engine.py](src/engine.py) | Điều phối các thao tác trên hàng chờ và kiểm tra sự đồng bộ giữa bảng băm và Heap. |
| [tests/test_engine.py](tests/test_engine.py) | 17 bài kiểm thử chức năng, dữ liệu đầu vào và xử lý lỗi. |
| [tests/test_engine_sequence.py](tests/test_engine_sequence.py) | 1 bài kiểm thử đối chiếu chuỗi thao tác ngẫu nhiên với mô hình tham chiếu. |
| [tests/check_integration.py](tests/check_integration.py) | Kiểm tra tích hợp trên hai bộ dữ liệu 10.000 và 100.000 bệnh nhân. |

## Cách Engine phối hợp với các phần của nhóm

- **TV1 – HashTable** lưu các bệnh nhân đang chờ để Engine tra cứu theo mã.
- **TV2 – Heap** xác định người được gọi tiếp theo. Mức khẩn cấp (`urgency`) là số nguyên từ 1 đến 5, mức 5 cao nhất. Nếu cùng mức, người có số thứ tự đến (`seq`) nhỏ hơn được gọi trước.
- **TV4 – RecentBuffer, CLI và storage** lưu lịch sử gọi khám, tiếp nhận thao tác từ người dùng và đọc, ghi dữ liệu CSV.

Khi thêm bệnh nhân, Engine lưu cùng một bản ghi nội bộ vào bảng băm và Heap. Vì vậy, khi Heap cập nhật mức khẩn cấp và điều chỉnh vị trí, bảng băm cũng trả về mức mới. Engine trả bản sao cho bên gọi để tránh việc sửa trực tiếp dữ liệu nội bộ.

| Hàm | Kết quả |
| --- | --- |
| `add(patient)` | Trả về `True` khi thêm thành công, `False` nếu mã đã có trong hàng chờ. |
| `find(key)` | Trả về bệnh nhân đang chờ hoặc `None` nếu không tìm thấy. |
| `update_urgency(key, urgency)` | Cập nhật mức khẩn, giữ nguyên thứ tự đến và trả về bản ghi mới. Nếu không tìm thấy mã, trả về `None`. |
| `leave(key)` | Trả về lượt vừa hủy hoặc `None` nếu mã không còn trong hàng chờ. |
| `call_next()` | Gọi người có ưu tiên cao nhất, xóa khỏi bảng băm và ghi vào lịch sử. Trả về `None` nếu hàng chờ trống. |
| `latest(n=10)` | Lấy các lượt đã gọi, mới nhất trước. Bộ đệm của nhóm lưu tối đa 10 lượt. |
| `waiting_records()` | Lấy các bản ghi đang chờ để lưu CSV. Danh sách này lấy từ bảng băm nên không bảo đảm thứ tự gọi khám. |

Engine từ chối mã rỗng hoặc có khoảng trắng ở đầu hay cuối, tên trống, mức khẩn không hợp lệ và số thứ tự đến không phải số nguyên dương. Nếu thao tác ghi bị lỗi giữa chừng, Engine chặn các thao tác tiếp theo để tránh sử dụng dữ liệu có thể đã mất đồng bộ.

## TC2 – Hủy lượt chờ theo mã

Ví dụ, A có mức khẩn 5, B có mức khẩn 3 và cả hai đang chờ. Nếu A yêu cầu hủy, Engine thực hiện `leave("A")` theo các bước sau.

1. Tra `index.get("A")`. Nếu không có A, trả về `None`.
2. Gọi `heap.remove("A")` để loại A khỏi thứ tự gọi khám. Heap tự điều chỉnh lại vị trí các lượt còn lại.
3. Gọi `index.remove("A")` để mã A không còn trong bảng tra cứu.
4. Kiểm tra mỗi thao tác xóa có trả về đúng bản ghi đã tra và trả bản sao của lượt vừa hủy. Lượt hủy không được ghi vào lịch sử.

Nếu lịch sử ban đầu trống, sau khi hủy A, cả `find("A")` và lần gọi lại `leave("A")` đều trả về `None`. Lúc này `latest()` vẫn trả về `[]`. Khi gọi `call_next()`, B được gọi và xuất hiện trong lịch sử.

## Chạy kiểm thử

Giải nén đầy đủ mã nguồn nhóm và giữ nguyên các thư mục thành viên trong `do-an`. Bộ kiểm thử sử dụng trực tiếp các mô-đun của TV1, TV2 và TV4. Hai tệp CSV nằm trong `Lê Quang Duy - 24110181/data/`.

Mở PowerShell tại thư mục chứa README này (`source_code/do-an/Khang - 24110238`) rồi chạy lần lượt bằng Python 3.

```powershell
python -m unittest discover -s tests -v
python tests/check_integration.py
```

### Kết quả chạy trên bản nộp cuối

Lệnh đầu chạy **18/18 bài kiểm thử đạt** (17 bài trong `test_engine.py` và 1 bài trong `test_engine_sequence.py`). Lệnh thứ hai kiểm tra riêng hai bộ CSV.

```text
patients_10k.csv: PASS (10,000 loaded, 9,988 saved and reloaded)
patients_100k.csv: PASS (100,000 loaded, 99,988 saved and reloaded)
```

Với mỗi tệp, chương trình thêm 1 lượt mới, hủy 1 lượt và gọi 12 lượt. Vì vậy, số lượt còn chờ giảm đúng 12. Chương trình đối chiếu thứ tự gọi, kiểm tra 10 lượt gần nhất, sau đó lưu danh sách chờ vào tệp tạm và đọc lại để so sánh với dữ liệu trước khi lưu. Hai tệp CSV gốc được giữ nguyên.

## Sử dụng AI

Em sử dụng ChatGPT để hỗ trợ viết và rà soát mã Python, giải thích thuật toán và xây dựng kịch bản kiểm thử. Em trình bày cụ thể quá trình sử dụng AI và tự kiểm chứng trong phần D7 của báo cáo nhóm.
