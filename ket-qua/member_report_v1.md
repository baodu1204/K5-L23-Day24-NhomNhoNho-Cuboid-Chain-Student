# Báo cáo cải thiện v1 · Nhóm Nhỏ Nhỏ

- **Người tổng hợp:** C (Audit Lead – phụ trách Nhật ký lỗi)
- **Nguồn số liệu:** `audit_log_r1.csv` (47 dòng), `audit_log_r2.csv` (13 dòng, chạy kiểm tra bằng `scripts/audit_report.py --schedule ket-qua/schedule_r2.csv`), bộ snapshot khóa v0 (`r1_L1..L4_K2.csv`) và v1 (`r2_L1..L4_K2.csv`).
- **Quy ước đếm:** Bảng 1 chỉ đếm dòng có `nguon_loi = T` (theo logic `audit_report.py`, không gộp `PL` và `K1`). Vòng 2 đổi chỗ `K1 ↔ K2` ở cả 4 lát (`L1: C→B`, `L2: D→C`, `L3: A→D`, `L4: B→A`). Báo cáo dùng để phản hồi quy trình, không xếp hạng cá nhân.

## Bảng 1 · Mã lỗi × tác giả (Vòng 2, `nguon_loi = T`)

| Tác giả (Lát) | Số hộp T (v0 → v1) | E1 | E2 | E3 | E4 | E5 | E6 | E7 | E8 | Tổng v1 (so với v0) |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| A (`L1`) | 134 → 136 | 0 | 0 | 1 | 0 | 0 | 4 | 0 | 0 | 5 (v0: 5) |
| B (`L2`) | 81 → 80 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 (v0: 3) |
| C (`L3`) | 58 → 58 | 0 | 0 | 7 | 0 | 0 | 0 | 0 | 0 | 7 (v0: 9) |
| D (`L4`) | 92 → 87 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 (v0: 6) |
| **Toàn nhóm** | **365 → 361** | **0** | **0** | **8** | **0** | **0** | **4** | **0** | **0** | **12 (v0: 23)** |

*(Ngoài 12 dòng nguồn `T`, `audit_log_r2.csv` còn 1 dòng nguồn `PL` là `L3` `s01f12` `#8550`, lỗi `E3`, đã sửa.)*

## Bảng 2 · Lỗi bị bỏ lọt × người kiểm Vòng 2 (K1 bỏ, K2 mới bắt)

| Người kiểm K1 (Lát vòng 2) | E1 | E2 | E3 | E4 | E5 | E6 | E7 | E8 | Tổng bỏ lọt | Gây thêm (`nguon_loi = K1`) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| A (`L3`) | 0 | 0 | 4 | 0 | 0 | 0 | 0 | 0 | 4 | 0 |
| B (`L4`) | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| C (`L1`) | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| D (`L2`) | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

*(So với vòng 1 có 4 dòng `nguon_loi = K1`, vòng 2 giảm xuống 0 dòng gây thêm lỗi ở cả 4 người kiểm.)*

## So sánh mục tiêu cải thiện từng thành viên (Vòng 1 → Vòng 2)

Công thức theo rubric: `Tỷ lệ đạt mục tiêu = clamp((v1 − v0) / (mục_tiêu − v0), 0, 1)`, đo trên cùng định nghĩa và đơn vị giữa hai vòng.

| Thành viên | Chỉ số theo dõi (đơn vị) | Vòng 1 (v0) | Mục tiêu | Vòng 2 (v1) | Mức đạt mục tiêu | Ghi chú bối cảnh & đổi vai |
| --- | --- | ---: | ---: | ---: | ---: | --- |
| **A** (`L1`) | `E5` nguồn `T` (lỗi / 10 hộp `T`) | 0,149 (2/134) | 0,000 | 0,000 (0/136) | 100% | K1 đổi `B→C`, K2 đổi `C→B`. Không còn `E5`, nhưng vòng 2 phát hiện và xóa 4 hộp ma `E6` + sửa 1 `E3` ở `s01f02`. |
| **B** (`L2`) | Tỷ lệ hộp ngoài 50 m (`%` hộp `T`) | 1,23% (1/81) | 0,00% | 0,00% (0/80) | 100% | K1 đổi `C→D`, K2 đổi `D→C`. Đạt 0 hộp ngoài 50 m sau khi chạy `R_RANGE` trên 100% cuboid. |
| **C** (`L3`) | `E2` nguồn `T` (lỗi / 10 hộp `T`) | 0,862 (5/58) | ≤ 0,431 (giảm ≥50%) | 0,000 (0/58) | 100% | K1 đổi `D→A`, K2 đổi `A→D`. Đã khôi phục 4 hộp `Pedestrian` chờ xe buýt bị xóa nhầm vòng 1; vòng 2 sửa thêm 8 hộp `E3` (6 Car nới `w` lên `1,85 m` bao trọn gương, 2 Bus thu `w` từ `3,24 m` về `3,05 m`). |
| **D** (`L4`) | `E2` nguồn `T` (lỗi / 10 hộp `T`) | 0,543 (5/92) | ≤ 0,272 (giảm ≥50%) | 0,000 (0/87) | 100% | K1 đổi `A→B`, K2 đổi `B→A`. Số hộp giảm từ 92 xuống 87 sau khi dọn hộp thừa vòng 1; vòng 2 ghi nhận 0 dòng `E2`. |

- **Mức đạt mục tiêu trung bình trên chỉ số đã chốt:** `(1,00 + 1,00 + 1,00 + 1,00) / 4 = 100%` (tối đa 7/7 điểm cải thiện theo dữ liệu audit 2 vòng; lưu ý giới hạn kiểm chéo ở mục 3 bên dưới).

## Ba nhận xét có số (tổng hợp của Audit Lead C)

1. **Tổng số dòng lỗi audit giảm 72,3% và không còn lỗi gây thêm từ người kiểm:** tổng nhật ký giảm từ **47 dòng** ở vòng 1 xuống **13 dòng** ở vòng 2 (lỗi nguồn `T` giảm từ **23** xuống **12 dòng**, tức từ `0,63` xuống `0,33` lỗi / 10 hộp); số dòng `nguon_loi = K1` giảm từ **4 dòng** (vòng 1) xuống **0 dòng** (vòng 2).
2. **Cơ cấu lỗi vòng 2 dịch chuyển từ `E2` sang `E3` và `E6`:** vòng 1 có **30/47 dòng `E2` (63,8%)**, sang vòng 2 có **0 dòng `E2`**, thay vào đó là **9/13 dòng `E3` (69,2%)** (chủ yếu 8 hộp ở `L3` chỉnh bề rộng bao trọn gương xe và thu khít xe buýt) và **4/13 dòng `E6` (30,8%)** ở `L1`.
3. **Giới hạn trung thực cần nêu rõ khi đối chiếu QC5 và Gold:** cả `L2` (80 hộp) và `L4` (87 hộp) giữ nguyên `T → K1 → K2` ở vòng 2 nên `audit_log_r2.csv` có **0 dòng** cho hai lát này; tuy nhiên QC5 vẫn ghi nhận **6/60 hộp (10,0%)** còn sai đáy `E2` (tập trung **4/15 hộp** ở `L2`) và `gold_report.md` ghi nhận **3 hộp ego car** còn sót trong bản khóa v1 (`L2` `#2118`, `L4` `#27259`, `L4` `#27414`). Vì vậy kết quả `0` dòng ở `L2`/`L4` phản ánh nhật ký vòng 2, không đồng nghĩa nhãn đã tuyệt đối sạch lỗi.
