# Script report — Day 24 | Nhóm Nhỏ Nhỏ

<!-- DAY24_UPDATE_BEGIN -->
## Kết quả cập nhật T4 — đối chiếu audit vòng 1

Nguồn: local/script_eval_r1.json và audit_log_r1.csv (47 dòng); 8 snapshot T/K1 của L1–L4. Phạm vi 50 m, chưa có xác nhận thay đổi. Các số liệu dưới đây thay thế trạng thái “chưa đo” của báo cáo lịch sử phía dưới.

| Mã | Audit so được | Cờ | Khớp | Recall | Precision tối thiểu |
| --- | --- | --- | --- | --- | --- |
| E1 | 1 | 8 | 0 | 0.00% | 0.00% |
| E2 | 30 | 105 | 28 | 93.33% | 26.67% |
| E3 | 7 | 12 | 5 | 71.43% | 41.67% |
| E4 | 0 | 0 | 0 | N/A | N/A |
| E5 | 0 | 0 | 0 | N/A | N/A |
| E6 | 6 | 3 | 1 | 16.67% | 33.33% |
| E7 | 0 | 236 | 0 | N/A | 0.00% |
| E8 | 0 | 0 | 0 | N/A | N/A |
| Tổng | 44 | 364 | 34 | 77.27% | 9.34% |

| Luật | Cờ | Khớp | Precision tối thiểu |
| --- | --- | --- | --- |
| R_DAY | 105 | 28 | 26.67% |
| R_SIZE | 12 | 5 | 41.67% |
| R_PTS | 3 | 1 | 33.33% |
| R_DUP | 0 | 0 | N/A |
| R_CENTER | 236 | 0 | 0.00% |
| R_AXIS | 8 | 0 | 0.00% |

- Audit ngoài mẫu: E6: 1, E5: 2. E5 không có hộp để kiểm; ID ngoài mẫu không được tính vào mẫu số recall.
- Recall theo audit hiện tại = 34/44 = 77.27%; precision tối thiểu theo cách đo của script = 34/364 = 9.34%.
- R_CENTER có 236 cờ nhưng audit chưa có E7. Không kết luận cờ không khớp là false positive. R_AXIS chỉ đo trục, không phân biệt quay đầu 180°. R_DUP không có cờ nên precision N/A.
- Audit L2 có dòng nghi vấn/chưa xác minh, trong đó hộp ngoài phạm vi được ghi E6 dù chưa có mã phạm vi duyệt. Kết quả là đối chiếu nhật ký sơ bộ, không phải precision/recall trên ground truth; cần lọc và đo lại sau xác nhận.

### Ca đối chiếu để reviewer mở lại
| Snapshot | Frame | ID | Luật | Trạng thái |
| --- | --- | --- | --- | --- |
| r1_L1_K1.csv | s01f02 | 365 | R_DAY | Khớp audit; chưa kiểm ảnh lại |
| r1_L1_T.csv | s01f00 | 311 | R_DAY | Khớp audit; chưa kiểm ảnh lại |
| r1_L2_T.csv | s01f08 | 1956 | R_SIZE | Khớp audit; chưa kiểm ảnh lại |
| r1_L1_K1.csv | s01f00 | 301 | R_CENTER | Không khớp audit; chưa xác định cờ nhầm |
| r1_L1_K1.csv | s01f00 | 303 | R_CENTER | Không khớp audit; chưa xác định cờ nhầm |

Các ví dụ khớp/không khớp không tự chứng minh TP/FP. Giữ phần kiểm thử mô phỏng cũ; chưa đủ bằng chứng ảnh để xác nhận số cờ đúng/nhầm thật.
<!-- DAY24_UPDATE_END -->

**Ngày:** 10/12/2026  
**Phiên bản code:** `c7f84b7` (`main`)  
**Trạng thái:** Đã đo trên audit hiện có; chờ A/C xác minh dữ liệu và ví dụ thực tế.

## 1. Phạm vi và phương pháp

Chạy `scripts/checks.py` trên bốn snapshot vòng 1 sau lượt tác giả (T), trước khi K1 sửa. Phạm vi đang áp dụng: bán kính ngang 50 m theo tâm cuboid, dung sai kích thước ±15%. Chạy `scripts/check_range_B.py` trên CSV chưa lọc để phát hiện hộp ngoài phạm vi. Không sử dụng kết quả này thay cho đánh giá đủ các snapshot T và K1.

| Phần | Tổng hộp trong CSV | Trong 50 m | Ngoài 50 m | Cờ từ checks.py |
|---|---:|---:|---:|---:|
| L1 | 134 | 132 | 2 | 54 |
| L2 | 81 | 80 | 1 | 60 |
| L3 | 58 | 57 | 1 | 34 |
| L4 | 92 | 92 | 0 | 45 |
| **Tổng** | **365** | **361** | **4** | **193** |

Có 4/365 hộp ngoài phạm vi (1,10%). Các cờ QC không đồng nghĩa với lỗi thật hoặc số hộp duy nhất bị cờ; một hộp có thể nhận nhiều cờ. Số 193 không bao gồm R_RANGE.

## 2. Luật QC và số cờ

| Luật | Mã lỗi dự kiến | Điều kiện / phương pháp | Số cờ | Precision tối thiểu |
|---|---|---|---:|---|
| R_DAY | E2 | Đáy hộp lệch mặt đất ước lượng > 0,3 m | 61 | Chưa đo |
| R_SIZE | E3 | Chiều l/w/h ngoài khoảng kích thước lớp với dung sai ±15% | 7 | Chưa đo |
| R_PTS | E6 | Dưới 5 điểm LiDAR trong hộp | 2 | Chưa đo |
| R_DUP | E6 | Hai hộp cùng frame có BEV-IoU > 0,3; cờ cả hai hộp | 0 | null trên tập T (mẫu số 0) |
| R_CENTER | E7 | Phương tiện không đánh dấu che khuất; ≥30 điểm sau lọc; khoảng phân vị 5–95% đủ 40% kích thước ở mỗi trục; lệch trung điểm phân vị > max(0,3 m; 15% kích thước trục) | 119 | Chưa đo |
| R_AXIS | E1 | Phương tiện không đánh dấu che khuất; ≥30 điểm sau lọc; PCA có tỷ số phương sai ≥3; độ trải trục chính ≥1,5 m; lệch trục >30° theo modulo 180° | 4 | Chưa đo |
| **Tổng** | | | **193** | **Chưa đo** |

R_RANGE là cổng độc lập, phát hiện 4 hộp vượt 50 m. Chưa gán mã lỗi E9 khi chưa được Coach thống nhất; không gộp cờ này vào precision/recall của `checks.py`.

## 3. Bảng lịch sử trước khi có audit (đã được thay thế bởi kết quả cập nhật ở đầu file)

| Mã | Cờ thô trên T | Lỗi audit so được (T + K1) | Cờ khớp audit | Recall | Precision tối thiểu |
|---|---:|---|---|---|---|
| E1 | 4 | Chưa có | Chưa đo | Chưa đo | Chưa đo |
| E2 | 61 | Chưa có | Chưa đo | Chưa đo | Chưa đo |
| E3 | 7 | Chưa có | Chưa đo | Chưa đo | Chưa đo |
| E4 | 0 | Chưa có | Chưa đo | Chưa đo | Chưa đo |
| E5 | 0 | Chưa có | Chưa đo | Chưa đo | Chưa đo |
| E6 | 2 | Chưa có | Chưa đo | Chưa đo | Chưa đo |
| E7 | 119 | Chưa có | Chưa đo | Chưa đo | Chưa đo |
| E8 | 0 | Chưa có | Chưa đo | Chưa đo | Chưa đo |

Recall = số cờ khớp audit / số lỗi audit so được. Precision tối thiểu = số cờ khớp audit / số cờ duy nhất. Dùng `script_eval.py` để khử trùng theo snapshot, frame, box ID, mã lỗi và đo đúng trên T/K1. Ghi tử số, mẫu số thực tế; chỉ ghi null khi mẫu số đã xác định bằng 0. Không coi audit chưa có là audit rỗng. E5 thiếu hộp thường không có ID để đối chiếu bằng script hiện tại.

## 4. Ví dụ và kiểm thử

### Bằng chứng phạm vi (R_RANGE, xác nhận được từ tọa độ CSV)

| Snapshot | Frame | ID | Lớp | Khoảng cách ngang (m) |
|---|---|---|---|---:|
| r1_L1_T | s01f04 | 503 | Car | 52,7963 |
| r1_L1_T | s01f05 | 508 | Bus | 53,9490 |
| r1_L2_T | s01f08 | 1958 | Car | 52,6592 |
| r1_L3_T | s01f13 | 8610 | Car | 64,9830 |

Đây là vi phạm phạm vi 50 m, không phải các ca E1–E8 đã đối chiếu audit.

### Cảnh báo thực tế cần mở lại để xác minh

| Frame | ID | Cờ | Kiểm chứng cần làm |
|---|---|---|---|
| s01f06 | 1756 | R_DAY / E2 | So đáy hộp và mặt đường tại vật thể, xem góc bên |
| s01f08 | 1956 | R_SIZE / E3 | Đối chiếu chiều rộng, lớp và ảnh camera |
| s01f10 | 1919 | R_DAY / E2; R_PTS / E6 | Kiểm mặt đất, số điểm, vật thể thật và che khuất |

Số ví dụ cờ đúng đã xác nhận cho 6 luật trong audit: chưa xác nhận. Số ví dụ cờ nhầm đã xác nhận: chưa xác nhận. Không dùng các cảnh báo trên làm TP/FP trước khi reviewer kiểm tra. Sau khi có audit và mở BEV/CVAT, bổ sung tối đa 3 cờ đúng và 2 cờ nhầm có bằng chứng.

### Ví dụ tự tạo cho các luật mới (không tính vào metric thực tế)

| Luật | Ca mô phỏng dương tính | Kết quả |
|---|---|---|
| R_DUP | Hai hình chữ nhật 4×2 m đồng tâm, cùng yaw, BEV-IoU = 1 | Cờ E6 dự kiến; kiểm thử hình học 6/6 đạt |
| R_CENTER | Hộp 4×2 m, điểm trải x từ 0 đến 1,9 m và y từ −0,8 đến 0,8 m, tâm hộp (0,0) | Cờ E7 |
| R_AXIS | Hộp yaw = 0; điểm trải dọc trục y, x từ −0,2 đến 0,2 m | Cờ E1 |

R_CENTER/R_AXIS: self-test tổng 8/8 đạt. Đây là kiểm thử mô phỏng, không chứng minh precision trên dữ liệu VF.

## 5. Nhận xét và giới hạn

- R_CENTER có 119/193 cờ (61,66%). Phân bố điểm LiDAR có thể lệch về mặt gần cảm biến, đặc biệt khi che khuất, nên trung điểm cụm điểm không nhất thiết là tâm thật. Ưu tiên xác minh cờ này, không tự động dịch tâm.
- R_DAY có 61 cờ; địa hình dốc hoặc điểm mặt đường bị nhiễu có thể làm sai ước lượng mặt đất. Cần xem góc bên.
- R_AXIS chỉ kiểm trục chính modulo 180°, không bắt được trường hợp quay ngược đầu/đuôi 180°; cần camera xác minh.
- R_PTS chỉ là tín hiệu thưa điểm; không tự động xóa hộp. R_DUP chỉ phát hiện chồng lấn theo ngưỡng, không chứng minh toàn bộ hộp đều không trùng khi số cờ bằng 0.
- R_RANGE kiểm được toàn bộ CSV gốc, trong khi `checks.py` chỉ nạp hộp trong 50 m. Cần thống nhất thay đổi phạm vi và dung sai sau khi Coach duyệt, trước vòng 2.

## 6. Lệnh tái lập T4 (đã chạy; cần chạy lại khi audit được xác minh)

Cần đủ 8 snapshot trước lượt kiểm (T và K1 cho L1–L4), cùng `ket-qua/audit_log_r1.csv` do C tập hợp. Không tạo snapshot giả hoặc điền audit từ cờ tự động. Chạy từ thư mục gốc repo bằng PowerShell:

```powershell
$DATA = "$HOME\Downloads\Data-VF\Data-VF"
python scripts/script_eval.py scripts/checks.py ket-qua/audit_log_r1.csv --snapshots ket-qua/snapshots --data-vf "$DATA" --round 1 --schedule ket-qua/schedule.csv --out local/script_eval_r1.json --flags-out local/script_flags_r1.csv
Get-Content .\local\script_eval_r1.json -Raw
```

Điền các bảng theo JSON, kiểm tra các cờ không khớp bằng BEV/CVAT và ghi nhận ví dụ có bằng chứng. Giữ dữ liệu camera, LiDAR, ảnh và cờ chi tiết ở nơi được phép. Báo cáo này chưa xác nhận hoàn tất T4 chính thức.
