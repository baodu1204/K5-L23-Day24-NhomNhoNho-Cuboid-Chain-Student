# Quyết định nghiệm thu QC5 · Nhóm Nhỏ Nhỏ — **REWORK**

## Lô đã khóa

| Mục | Giá trị |
| --- | --- |
| Mã lô | NHOMNHONHO · sequence_01, 24 frame `s01f00`–`s01f23`, 4 phần việc L1–L4 |
| Bộ snapshot v1 | `ket-qua/snapshots/r2_L1..L4_K2.csv`, khóa ở commit `e593752` |
| Guideline | `ket-qua/guideline_v1.md` |
| Số hộp trong lô | 357 hộp, trong đó 353 hộp nằm trong 50 m |
| Cách lấy mẫu | `local/qc5_sample.py`, seed **20261211**. Chạy lại cho ra đúng mẫu cũ |
| Người ký | D (QA lead), ngày 11/12/2026 |

## Mẫu cuboid (`qc5.csv`)

| Chỉ số | Giá trị | Yêu cầu |
| --- | --- | --- |
| Số hộp đã kiểm | **60** (L1 15, L2 15, L3 15, L4 15) | ≥ 60, ≥ 10 mỗi phần việc ✔ |
| Truck hoặc Bus | 7 | ≥ 1 nếu có ✔ |
| Hộp ở dải trên 30 đến 50 m | 34 | Có lấy ✔ |
| Frame khó | không áp dụng | Coach cho bỏ hạn ngạch này |
| Lỗi nặng | **0** | |
| Lỗi chính | **6/60 = 10,0%** (đều là E2) | Ngưỡng ≤ 5% ✘ |
| Lỗi nhẹ | 0 | |
| Hộp chờ phân xử | 4 (E2, không ước lượng được mặt đất) | |

Sáu lỗi chính:

| Mã QC | Phần việc | Hộp | Bằng chứng |
| --- | --- | --- | --- |
| QC-001 | L1 | 308 | lơ lửng 0,73 m |
| QC-007 | L1 | 362 | chìm 0,57–0,90 m |
| QC-018 | L2 | 2063 | lơ lửng 0,52–0,62 m |
| QC-019 | L2 | 2078 | lơ lửng 0,32–0,45 m |
| QC-020 | L2 | 2082 | lơ lửng 0,54–0,66 m |
| QC-028 | L2 | 2119 | lơ lửng 0,50 m |

Theo phần việc, lỗi tập trung ở **L2**: 4 hộp sai và 3 hộp chờ phân xử trên 15 hộp. L1 có 2/15 hộp sai. L3 có 0 hộp sai, 1 hộp chờ phân xử. L4 có 0/15 hộp sai.

Khoảng tin cậy Wilson 95% cho tỷ lệ 6/60 là khoảng **4,7–20,1%**. Ngay cả cận dưới cũng xấp xỉ ngưỡng 5%, nên kết luận Rework không phụ thuộc vào ranh giới quy ước giữa 3 và 4 lỗi.

## Quét frame (`qc5-frames.csv`)

| Chỉ số | Giá trị |
| --- | --- |
| Số frame trong danh sách quét | 4, mỗi phần việc 1 frame thưa nhất: `s01f05`, `s01f08`, `s01f14`, `s01f21` |
| Số frame đã quét | 4/4 |
| Số frame có E5 đã xác minh | 0/4 |
| Phát hiện chờ phân xử | 1 |

Phát hiện chờ phân xử là `s01f14` (L3): một cụm 196 điểm cách xe 21 m, kích thước khoảng 3 × 1,5 × 2,6 m, chưa có hộp. Cụm này có thể là xe hoặc bụi cây, cần xem camera. Nếu xác minh được đó là xe, đây là lỗi E5 nặng.

## Áp luật theo thứ tự (mục 8.5)

1. Có lỗi nặng trong mẫu, hoặc có E5 nặng đã xác minh? **Không** (E5 ở L3 mới ở trạng thái chờ phân xử).
2. Số liệu mâu thuẫn, có dòng ngoài phạm vi, hoặc thiếu thông tin bắt buộc? **Không**. Cả 60 hộp đều nằm trong 50 m và có trong bộ v1.
3. Thiếu hạn ngạch mẫu? **Không**.
4. Lỗi chính vượt 5% số hộp đã kiểm? **Có, 6/60 = 10,0%** → **REWORK**.

## Việc phải làm khi Rework

- Sửa 6 hộp E2 nêu trên, và soát lại đáy toàn bộ L2 ở view Side. L2 có 7/15 hộp trong mẫu là sai hoặc chờ phân xử.
- Xem camera để xử lý 4 hộp chờ phân xử (QC-023, 029, 030, 035) và cụm điểm ở `s01f14`.
- Xóa 3 hộp ngoài mẫu đặt đúng vào chính xe mình, có tâm cách LiDAR dưới 1,5 m. Ba hộp này còn sót trong bộ v1 sau cả hai vòng kiểm:

  | Phần việc | Frame | Hộp | Khoảng cách tâm |
  | --- | --- | --- | --- |
  | L2 | s01f11 | 2118 | 0,67 m |
  | L4 | s01f18 | 27259 | 1,30 m |
  | L4 | s01f23 | 27414 | 0,61 m |

  Thêm luật "tâm < 2 m là E6" vào `checks.py`.
- Sửa xong thì lấy mẫu lại bằng seed mới và chạy lại QC5.

## Giới hạn của lần kiểm này

- Đáy, kích thước và số điểm của từng hộp được đo trên point cloud Data-VF và đối chiếu bằng ảnh BEV/Side.
- **Chưa kiểm hướng xe (E1) và lớp (E4) bằng camera.** Nếu kiểm thêm, số lỗi chỉ có thể tăng, nên quyết định Rework không đổi.
- Cờ R_CENTER của `checks.py` không được tính là E7. Ở vòng 1, precision của luật này đo được 0/236.
