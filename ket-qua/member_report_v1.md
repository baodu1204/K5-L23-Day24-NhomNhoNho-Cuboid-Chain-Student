# Báo cáo cải thiện v1 · Nhóm Nhỏ Nhỏ — cập nhật sơ bộ

Nguồn: audit_log_r1.csv (47 dòng, 6 dòng lượt 3), audit_report_r1.json. Chỉ đếm nguồn T trong bảng tác giả theo script, không gộp PL. Dữ liệu audit L2 có dòng chưa xác minh; 0 nghĩa là không có dòng trong nhật ký hiện tại, không chứng minh không có lỗi. Các mục tiêu A/C/D là đề xuất, chưa xác nhận cá nhân.

## Bảng 1 · Mã lỗi × tác giả
| Tác giả | E1 | E2 | E3 | E4 | E5 | E6 | E7 | E8 | Tổng |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| A | 1 | 1 | 1 | 0 | 2 | 0 | 0 | 0 | 5 |
| B | 0 | 0 | 2 | 0 | 0 | 1 | 0 | 0 | 3 |
| C | 0 | 5 | 0 | 0 | 0 | 4 | 0 | 0 | 9 |
| D | 0 | 5 | 1 | 0 | 0 | 0 | 0 | 0 | 6 |

## Bảng 2 · Lỗi bị bỏ lọt × người kiểm (K1 bỏ, K2 mới bắt)
| Người kiểm | E1 | E2 | E3 | E4 | E5 | E6 | E7 | E8 | Tổng bỏ lọt | Gây thêm (dòng audit) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| A | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| B | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 4 |
| C | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| D | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 | 2 | 0 |

## Mỗi người một điểm yếu, một hành động
| Thành viên | Điểm yếu | Hành động đo được | Chỉ số kiểm tra | Kết quả vòng 2 |
| --- | --- | --- | --- | --- |
| A | E5: 2 dòng nguồn T | Quét đủ 6 frame theo phạm vi trước bàn giao | E5 nguồn T giảm về 0; cần A xác nhận | Chờ audit vòng 2 và xác nhận |
| B | Ngoài 50 m: 1/81 (1.23%) | Chạy R_RANGE trên 100% cuboid | 0 hộp ngoài phạm vi; mục tiêu đã chọn | 0/80 (0.00%); đạt chỉ số phạm vi, chưa xác nhận kiểm chéo |
| C | E2: 5 dòng nguồn T | Kiểm đáy bằng view bên | E2 nguồn T giảm ít nhất 50%; cần C xác nhận | Chờ audit vòng 2 và xác nhận |
| D | E2: 5 dòng nguồn T | Kiểm đáy bằng view bên | E2 nguồn T giảm ít nhất 50%; cần D xác nhận | Chờ audit vòng 2 và xác nhận |

## Ba nhận xét có số
1. Audit vòng 1 ghi 30/47 dòng E2 (63.83%); đây là căn cứ đề xuất kiểm đáy, chưa có số so sánh vòng 2.
2. B: phạm vi từ 1/81 (1.23%) xuống 0/80 (0.00%) ở snapshot cuối vòng 2. Đạt mục tiêu phạm vi theo tọa độ; chưa chứng minh kiểm chéo độc lập.
3. QC trên T/K1 vòng 1 khớp 34/44 dòng so được (77.27%); không dùng tỷ lệ này làm kết quả cải thiện vòng 2.

Chưa có audit vòng 2 đầy đủ và bộ K2 khóa toàn nhóm. Không tính mức cải thiện chính thức của A/C/D hoặc điểm rubric khi thiếu dữ liệu. Báo cáo phản hồi nghề nghiệp, không dùng để xếp hạng.
