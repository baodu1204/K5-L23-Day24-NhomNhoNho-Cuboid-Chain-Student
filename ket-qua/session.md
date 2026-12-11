# Session · Day 24

- Mã nhóm: NHOMNHONHO
- SEED (coach cấp): sequence_01
- SHA256 danh sách frame: `ddc8a284a00fb9393d3d4f819728642afaccae6f5b594d6d074d7f2215004b40`

## Thành viên và vai
| Bí danh | Vai phụ trách |
| --- | --- |
| A | Lead: script và điều phối |
| B | Guideline |
| C | Nhật ký lỗi |
| D | Nghiệm thu QC 5 |

## Phân phần việc vòng 1
| Phần | Frame (6) | Tác giả | K1 | K2 | Task ID CVAT |
| --- | --- | --- | --- | --- | --- |
| L1 | s01f00–s01f05 | A | B | C | |
| L2 | s01f06–s01f11 | B | C | D | |
| L3 | s01f12–s01f17 | C | D | A | |
| L4 | s01f18–s01f23 | D | A | B | |

## Phân phần việc vòng 2
| Phần | Frame (6) | Tác giả | K1 | K2 | Task ID CVAT |
| --- | --- | --- | --- | --- | --- |
| L1 | s01f00–s01f05 | A | C | B | |
| L2 | s01f06–s01f11 | B | D | C | |
| L3 | s01f12–s01f17 | C | A | D | |
| L4 | s01f18–s01f23 | D | B | A | |

## Ghi chú snapshot L4 vòng 2
- Task CVAT của L4 là task 37, trên máy D.
- Hai file `r2_L4_T.csv` và `r2_L4_K1.csv` không được xuất trong buổi lab. Chúng được tái tạo sau buổi (11/12/2026) từ task 37.
- Cơ sở để tái tạo: `r1_L4_K2.csv` và `r2_L4_K2.csv` giống hệt nhau (87/87 hộp, SHA256 `ea10d60f…74dbb`, `prelabel.py cost` cho edited 0, deleted 0, added 0).
- Tác giả D và K1 B xác nhận không sửa hộp nào ở vòng 2. Vì vậy trạng thái sau lượt T và sau lượt K1 trùng với trạng thái sau K2.
- Hệ quả: số bắt lỗi, gây thêm lỗi và bỏ lọt của L4 vòng 2 đều bằng 0 theo snapshot. Kết quả này là do vòng 2 không ai sửa, không phải do dữ liệu bị thiếu.
