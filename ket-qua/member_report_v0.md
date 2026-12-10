# Báo cáo điểm yếu v0 · Nhóm Nhỏ Nhỏ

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
| Thành viên | Điểm yếu | Hành động đo được | Chỉ số kiểm tra |
| --- | --- | --- | --- |
| A | E5: 2 dòng nguồn T | Quét đủ 6 frame theo phạm vi trước bàn giao | E5 nguồn T giảm về 0; cần A xác nhận |
| B | Ngoài 50 m: 1/81 (1.23%) | Chạy R_RANGE trên 100% cuboid | 0 hộp ngoài phạm vi; mục tiêu đã chọn |
| C | E2: 5 dòng nguồn T | Kiểm đáy bằng view bên | E2 nguồn T giảm ít nhất 50%; cần C xác nhận |
| D | E2: 5 dòng nguồn T | Kiểm đáy bằng view bên | E2 nguồn T giảm ít nhất 50%; cần D xác nhận |

## Lỗi lặp lại và CR
| Mã / vấn đề | Số dòng audit | Rule ID | CR |
| --- | --- | --- | --- |
| E2 | 30 | R-NNN-04 | ĐX-04 |
| E3 | 7 | R-NNN-06 | ĐX-01 |
| E6 (gồm nghi vấn) | 7 | R-NNN-02 | ĐX-03 |
| Phạm vi | 4/365 hộp T (QC, không phải dòng lỗi E6) | R-NNN-07 | ĐX-02 |

Báo cáo phản hồi nghề nghiệp, không dùng để xếp hạng. Chờ A/C/D xác nhận mục tiêu và Coach duyệt CR.
