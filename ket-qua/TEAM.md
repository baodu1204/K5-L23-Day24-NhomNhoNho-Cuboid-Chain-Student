# TEAM - Day 24

- Nhóm: Nhỏ Nhỏ
- Level: L2/L3

## Phân công dây chuyền

| Phần việc | T | K1 vòng 1 | K2 vòng 1 | K1 vòng 2 | K2 vòng 2 |
|---|---|---|---|---|---|
| L1 | A | B | C | C | B |
| L2 | B | C | D | D | C |
| L3 | C | D | A | A | D |
| L4 | D | A | B | B | A |

## Vai trò chuyên trách

| Thành viên | Trách nhiệm |
|---|---|
| A | Script Lead và điều phối |
| B - Doãn Thị Phương Thảo | Guideline Owner |
| C | Audit Lead |
| D | QA Lead |

## Đóng góp và cải thiện

- A: Đã có snapshot tác giả L1; cần bổ sung tự đánh giá.
- B: Guideline v0/v1, 3 CR, pre-label L2, luật QC.
- C: Tác giả lát L3 (58 hộp), kiểm chéo L1/L2 hai vòng, gom và chuẩn hóa nhật ký lỗi chung (`audit_log_r1.csv`, `audit_log_r2.csv`). Thay đổi thử ở vòng 2: khôi phục 4 hộp Pedestrian đứng chờ xe buýt bị xóa nhầm ở vòng 1 và rà lại bề rộng hộp Car (bao trọn gương) và Bus (thu khít <= 3,10 m).
- D: Đã có snapshot tác giả L4; cần bổ sung tự đánh giá.

## Kết quả cải thiện của B

- Kiểm tra R_RANGE: 365 cuboid, phát hiện 4 hộp ngoài phạm vi.
- Kiểm tra R_DUP: 361 cuboid, không có cặp nghi trùng.
- L2 giảm tỷ lệ ngoài phạm vi từ 1,23% xuống 0%.
- Cảnh báo kích thước giảm từ 4 xuống 3.
- Tổng cảnh báo giảm từ 61 xuống 59.
- Đây là kết quả QC cá nhân, chưa phải vòng 2 chính thức.
