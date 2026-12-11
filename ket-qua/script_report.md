# Báo cáo scripts kiểm tra chất lượng · Day 24

- **Nhóm:** Nhỏ Nhỏ
- **Ngày tổng hợp:** 11/12/2026
- **Phạm vi:** Các luật QC cuboid và số liệu đối chiếu audit vòng 1, vòng 2 đang có trong hồ sơ.
- **Nguồn chính:** `scripts/checks.py`, `scripts/script_eval.py`, các JSON đánh giá và nhật ký trong `ket-qua/`.

## 1. Mục tiêu

Scripts hỗ trợ rà soát snapshot cuboid bằng tọa độ, kích thước, yaw và điểm LiDAR. Cờ chỉ là **ứng viên cần người xem lại**, không tự kết luận nhãn sai và không tự sửa snapshot. `script_eval.py` so cờ với lỗi ghi trong audit trên đúng snapshot trước khi lỗi được sửa.

## 2. Các luật và công cụ

| Luật / công cụ | Nội dung kiểm tra | Mã lỗi gợi ý | Lưu ý |
|---|---|---|---|
| `R_DAY` | Đáy cuboid cách mặt đất ước lượng quá 0,3 m | E2 | Cần xác minh mặt đường, nhất là khi địa hình hoặc điểm nền không rõ. |
| `R_SIZE` | Kích thước nằm ngoài khoảng theo lớp, với dung sai ±15% | E3 | Kích thước nằm ngoài ngưỡng là cảnh báo để đối chiếu ảnh/LiDAR. |
| `R_PTS` | Có dưới 5 điểm LiDAR trong hộp | E6 | Vật bị che khuất hoặc ít điểm vẫn có thể là vật thật. |
| `R_DUP` | Hai hộp cùng frame có BEV-IoU lớn hơn 0,3 | E6 | Cờ cặp hộp nghi trùng; reviewer cần xác minh cả hai hộp. |
| `R_CENTER` | Tâm hộp lệch phân bố điểm đủ hỗ trợ | E7 | Chỉ chạy với phương tiện không bị che khuất và đủ điểm; phân bố LiDAR lệch không đồng nghĩa tâm hộp sai. |
| `R_AXIS` | Trục chính của điểm LiDAR lệch hướng hộp hơn 30° | E1 | So hướng theo modulo 180° nên không phân biệt được đầu và đuôi xe quay ngược 180°. |
| `R_RANGE` | Tâm hộp vượt bán kính kiểm tra 50 m | R_RANGE | Cổng phạm vi độc lập, không gộp vào các metric E1–E8. |

`checks.py` chỉ đánh giá các hộp trong 50 m. `check_range_B.py` quét phạm vi độc lập và không sửa CSV. `script_eval.py` chạy luật trên snapshot T và K1; không dùng K2 để đo recall vì nhiều lỗi đã được sửa trước khi tạo K2.

## 3. Kết quả đối chiếu audit

### Vòng 1

Theo `ket-qua/script_eval_r1.json`, script chạy trên 8 snapshot T/K1 của L1–L4:

| Chỉ số | Kết quả |
|---|---:|
| Lỗi audit so được | 44 |
| Cờ duy nhất | 364 |
| Cờ khớp audit | 34 |
| Recall theo audit | 34/44 = **77,3%** |
| Precision tối thiểu theo audit | 34/364 = **9,3%** |
| Audit ngoài mẫu | E6: 1; E5: 2 |

| Mã lỗi | Audit so được | Cờ | Khớp | Recall | Precision tối thiểu |
|---|---:|---:|---:|---:|---:|
| E1 | 1 | 8 | 0 | 0,0% | 0,0% |
| E2 | 30 | 105 | 28 | 93,3% | 26,7% |
| E3 | 7 | 12 | 5 | 71,4% | 41,7% |
| E6 | 6 | 3 | 1 | 16,7% | 33,3% |
| E7 | 0 | 236 | 0 | N/A | 0,0% |

E5 thường là vật bị bỏ sót nên không có `box_id` để so trực tiếp với cờ trên hộp; vì vậy hai trường hợp E5 được ghi ngoài mẫu. E7 chưa có lỗi audit so được, nhưng có 236 cờ R_CENTER. Không thể kết luận các cờ đó là báo nhầm nếu chưa rà lại ảnh/CVAT.

### Vòng 2

Theo `ket-qua/script_eval_r2.json`, script chạy trên 8 snapshot T/K1 của L1–L4:

| Chỉ số | Kết quả |
|---|---:|
| Lỗi audit so được | 13 |
| Cờ duy nhất | 339 |
| Cờ khớp audit | 0 |
| Recall theo phép đối chiếu hiện tại | 0/13 = **0,0%** |
| Precision tối thiểu theo phép đối chiếu hiện tại | 0/339 = **0,0%** |

| Mã lỗi | Audit so được | Cờ | Khớp |
|---|---:|---:|---:|
| E1 | 0 | 8 | 0 |
| E2 | 0 | 86 | 0 |
| E3 | 9 | 10 | 0 |
| E6 | 4 | 2 | 0 |
| E7 | 0 | 233 | 0 |

Kết quả 0 khớp **không phải do thiếu snapshot hoặc không tìm thấy ID**: cả 13 dòng audit đều được ghép với snapshot theo lượt (`luot=2` → T, `luot=3` → K1), nhưng không có bộ khóa chính xác `snapshot + frame + box_id + ma_loi` trùng với cờ.

Đối chiếu từng dòng trong `ket-qua/flags_eval_r2.csv` cho thấy nguyên nhân chính là khác biệt giữa định nghĩa audit và ngưỡng script:

- **9 lỗi E3:** audit ghi kích thước chưa đạt ngưỡng chặt hơn (ví dụ Car rộng 1,59–1,68 m so với mốc 1,70 m; Bus rộng 3,24 m so với mốc 3,10 m). `R_SIZE` cho phép dung sai ±15%, nên các kích thước này chưa vượt ngưỡng của script. Cùng 7/9 hộp có cờ theo luật khác (3 `R_DAY`, 4 `R_CENTER`), nhưng không được tính là khớp E3; 2 hộp không có cờ.
- **4 lỗi E6:** là các hộp Pedestrian `#488–#491` ở L1. Không hộp nào được `R_PTS` (<5 điểm) hoặc `R_DUP` (BEV-IoU >0,3) gắn cờ, nên không có mã E6 để khớp audit.

## 4. Kiểm tra phạm vi và hình học

- Hồ sơ nhóm ghi nhận `R_RANGE` đã quét **365 cuboid**, trong đó **4 hộp vượt 50 m** ở vòng đầu. Đây là cổng phạm vi độc lập, không nằm trong 193 cờ từ các luật của `checks.py`.
- Sau khi lọc còn **361 cuboid trong 50 m**; kiểm tra R_DUP không có cặp nghi trùng theo ngưỡng đã dùng.
- Hồ sơ nhóm ghi L2 giảm hộp ngoài phạm vi từ **1/81 (1,23%)** xuống **0/80** ở lần kiểm sau. Đây là kết quả kiểm tra được ghi nhận trong `ket-qua/TEAM.md`, không thay thế xác nhận nghiệm thu của Coach.
- Tự kiểm hình học tổng hợp trong báo cáo hiện có: R_DUP **6/6** và R_CENTER/R_AXIS **8/8** trên dữ liệu mô phỏng. Đây là self-test, không phải metric chất lượng trên dữ liệu VF.

## 5. Hạn chế và bước rà soát tiếp theo

1. Cờ do ngưỡng heuristic tạo ra; cần mở camera, góc nhìn LiDAR hoặc BEV/CVAT trước khi sửa nhãn.
2. Precision ở vòng 1 là **giới hạn dưới theo audit**, vì cờ chưa có dòng audit có thể là lỗi reviewer chưa phát hiện. Không diễn giải mọi cờ chưa khớp là false positive.
3. R_AXIS không nhận biết quay đầu/đuôi 180°; dùng ảnh camera để xác nhận hướng.
4. R_PTS có thể cảnh báo vật thật bị che khuất; không xóa hộp chỉ vì ít điểm.
5. R_CENTER có nhiều cờ và cần được ưu tiên xem lại; điểm LiDAR có thể phân bố lệch do góc nhìn hoặc che khuất.
6. Trước khi chốt metric vòng 2, đối chiếu audit với đúng snapshot và đúng lượt reviewer đã xem; giữ nguyên distinction giữa lỗi xác nhận, ca nghi vấn và cờ tự động.

## 6. Lệnh tái lập

Đã chạy từ thư mục gốc repo trong PowerShell bằng Python ở `.venv`. Data-VF dùng là `data/` trong repo (5 sequence, mỗi sequence có 60 BIN). Cả hai lượt hoàn tất và cập nhật JSON/CSV đầu ra trong `ket-qua/`.

```powershell
$DATA = (Resolve-Path .\data).Path

.\.venv\Scripts\python.exe scripts\script_eval.py scripts\checks.py ket-qua\audit_log_r1.csv --snapshots ket-qua\snapshots --data-vf "$DATA" --round 1 --schedule ket-qua\schedule.csv --out ket-qua\script_eval_r1.json --flags-out ket-qua\flags_eval_r1.csv

.\.venv\Scripts\python.exe scripts\script_eval.py scripts\checks.py ket-qua\audit_log_r2.csv --snapshots ket-qua\snapshots --data-vf "$DATA" --round 2 --schedule ket-qua\schedule_r2.csv --out ket-qua\script_eval_r2.json --flags-out ket-qua\flags_eval_r2.csv

```

Kết quả chạy:

- Vòng 1: 44 lỗi audit so được, 364 cờ, 34 khớp; recall 77,3%, precision tối thiểu 9,3%.
- Vòng 2: 13 lỗi audit so được, 339 cờ, 0 khớp; recall và precision tối thiểu theo phép đối chiếu hiện tại đều 0%.
- Checkpoint nộp: **đạt cấu trúc hồ sơ**. Trong PowerShell cần bật UTF-8 để thông báo tiếng Việt không lỗi mã hóa:

```powershell
$env:PYTHONIOENCODING = 'utf-8'
.\.venv\Scripts\python.exe -m labkit --checkpoint submit
git add -- ket-qua/
git diff --cached --name-only
```

Lệnh `labkit` kiểm tra cấu trúc hồ sơ; không xác nhận độ đúng nội dung. Lần chạy đầu không đặt UTF-8 làm PowerShell báo `UnicodeEncodeError` khi in thông báo hoàn tất; chạy lại với `PYTHONIOENCODING=utf-8` đã thành công. Trước khi commit, vẫn cần đối chiếu `SUBMISSION.md` và danh sách tệp staged. Không đưa dữ liệu VF, BIN/PCD, ảnh camera hoặc ảnh BEV vào hồ sơ nộp.

## 7. Kết quả cuối cùng

| Hạng mục | Kết quả cuối |
|---|---|
| Đánh giá vòng 1 | 34/44 audit khớp; recall **77,3%**; precision tối thiểu **9,3%** trên 364 cờ. |
| Đánh giá vòng 2 | 0/13 audit khớp; recall **0,0%**; precision tối thiểu **0,0%** trên 339 cờ. |
| Giải thích vòng 2 | 9 lỗi E3 audit dùng ngưỡng chặt hơn dung sai ±15% của `R_SIZE`; 4 lỗi E6 không được `R_PTS`/`R_DUP` gắn cờ. Đây là lệch tiêu chí giữa luật và audit, không phải bằng chứng rằng các cờ hoặc lỗi audit đều sai. |
| Kiểm tra hồ sơ | `python -m labkit --checkpoint submit` báo đủ cấu trúc hồ sơ. |
| Tệp kết quả chạy thử | `script_eval_r1.json`, `flags_eval_r1.csv`, `script_eval_r2.json`, `flags_eval_r2.csv` là đầu ra cục bộ; không nằm trong danh sách bắt buộc ở `SUBMISSION.md`, không cần stage/nộp trừ khi Coach yêu cầu. |

**Kết luận:** Các lệnh đánh giá đã chạy thành công và hồ sơ đạt kiểm tra cấu trúc. Tuy nhiên, không dùng kết quả vòng 2 để khẳng định chất lượng phát hiện của scripts cho đến khi nhóm thống nhất lại ngưỡng E3/E6 giữa code và audit rồi chạy đánh giá lại. Chưa có xác nhận bằng mắt cho toàn bộ cờ và chưa có xác nhận nghiệm thu cuối của Coach.
