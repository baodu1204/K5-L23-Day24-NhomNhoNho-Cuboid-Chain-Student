# Báo cáo điểm yếu và cải thiện cá nhân – Day 24

**Họ tên:** Doãn Thị Phương Thảo
**Mã học viên:** 2A202603255
**Vai trò:** B – Guideline Owner
**Phần việc:** L2

## 1. Điểm yếu vòng 1

Kiểm soát phạm vi gán nhãn chưa chặt chẽ.

- Tổng số cuboid: 81.
- Số hộp ngoài 50 m: 1.
- Tỷ lệ vi phạm: 1,23%.
- Bằng chứng: s01f08, Box ID 1958, khoảng cách 52,6592 m.

## 2. Hành động cải thiện

Chạy luật R_RANGE trên 100% cuboid trước khi bàn giao.
Mục tiêu: 0% cuboid ngoài phạm vi quy định.

## 3. Kết quả cải thiện cá nhân

| Chỉ số | Trước | Sau |
|---|---:|---:|
| Tổng cuboid | 81 | 80 |
| R_RANGE | 1 | 0 |
| R_SIZE | 4 | 3 |
| R_DAY | 18 | 18 |
| R_CENTER | 36 | 36 |
| R_AXIS | 1 | 1 |
| R_PTS | 1 | 1 |
| R_DUP | 0 | 0 |
| Tổng cảnh báo | 61 | 59 |

Tỷ lệ vi phạm phạm vi giảm từ 1,23% xuống 0%.

## 4. Đóng góp cho nhóm

- Xây dựng guideline v0 và dự thảo v1.
- Soạn 3 đề xuất đổi quy tắc.
- Xây dựng R_RANGE, R_DUP, R_CENTER và R_AXIS.
- Kiểm tra phạm vi 365 cuboid, phát hiện 4 vi phạm.
- Kiểm tra 361 cuboid trong phạm vi, không phát hiện cặp nghi trùng.
- Tích hợp đủ 6 luật vào checks.py.
- Hoàn thiện báo cáo script QC sơ bộ.

## 5. Giới hạn

Kết quả trên là kết quả cải thiện cá nhân bằng script QC,
chưa phải kết quả vòng 2 chính thức.
Chưa đủ audit để xác nhận precision và recall.
Các đề xuất đổi quy tắc vẫn chờ Coach duyệt.
