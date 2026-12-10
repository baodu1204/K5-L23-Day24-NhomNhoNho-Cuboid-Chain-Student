# Báo cáo điểm yếu v0 · Nhóm Nhỏ Nhỏ — DỰ THẢO

Nguồn hiện có: QC tự động trên 4 snapshot tác giả vòng 1; chưa có audit_log_r1.csv. Không dùng số cờ thay cho lỗi đã xác minh.

## Bảng 1 — Mã lỗi × tác giả
Chờ C chạy audit_report.py sau khi đủ nhật ký. Không điền 0 cho dữ liệu chưa có.

## Bảng 2 — Lỗi bị bỏ lọt × người kiểm
Chờ audit lượt 3 và phân loại nguồn lỗi T/K1/PL.

## Mỗi người một điểm yếu và hành động
| Thành viên | Bằng chứng sơ bộ (QC, chưa phải audit) | Hành động đề xuất | Mục tiêu đề xuất |
|---|---|---|---|
| A | R_RANGE 2/134 (1,49%) | Kiểm phạm vi tất cả hộp trước bàn giao | 0 hộp ngoài phạm vi |
| B | R_RANGE 1/81 (1,23%) | Chạy R_RANGE trên 100% hộp | 0 hộp ngoài phạm vi |
| C | R_RANGE 1/58 (1,72%) | Kiểm phạm vi tất cả hộp trước bàn giao | 0 hộp ngoài phạm vi |
| D | 45 cờ QC/92 hộp; chưa có loại lỗi đã xác minh | Đối chiếu cờ với LiDAR/camera và chọn một điểm yếu từ audit | Chờ D chốt chỉ số |

A/C/D phải xác nhận điểm yếu và hành động; B đã có báo cáo riêng. Phạm vi hiện hành 50 m khi chưa có đơn đổi yêu cầu xác nhận.

## Lỗi lặp lại và CR
ĐX-02: R-NNN-07, 4/365 hộp ngoài phạm vi, xuất hiện ở 3/4 phần việc. ĐX-01: R-NNN-06, 7 cờ R_SIZE toàn nhóm (chưa xác minh). ĐX-03: R-NNN-02, 2 cờ R_PTS toàn nhóm (chưa xác minh). Cả ba chờ duyệt; cần đối chiếu nhật ký.

Báo cáo phản hồi nghề nghiệp, không dùng để xếp hạng.
