# Gold report · Nhóm Nhỏ Nhỏ

Coach chấm trên bộ v1 `r2_L1..L4_K2.csv`, khóa ở commit `e593752`. Gold ẩn do coach giữ. Các ô "điền theo bảng coach" phải chép đúng số coach chiếu ở T8, không tự suy ra.

## 1. Số coach công bố (điền theo bảng chiếu)

| Lớp | F1 Gold |
| --- | --- |
| Car | _điền theo bảng coach_ |
| Truck | _điền theo bảng coach_ |
| Bus | _điền theo bảng coach_ |
| Cyclist | _điền theo bảng coach_ |
| Pedestrian | _điền theo bảng coach_ |
| F1 có trọng số | _điền theo bảng coach_ |

| Chỉ số | Kết quả |
| --- | --- |
| Số ca ngược đầu | _điền theo bảng coach_ |
| Sai đáy trung bình (m) | _điền theo bảng coach_ |
| Sai kích thước trung bình (%) | _điền theo bảng coach_ |
| Bắt thật / gây thêm / bỏ lọt | _điền theo bảng coach_ |

## 2. Ba nhận xét có số

Các số dưới đây lấy từ snapshot và nhật ký của nhóm. Khi coach chiếu Gold, đối chiếu lại và thêm số Gold vào từng nhận xét.

1. **Lỗi còn sót sau v1 là sai đáy (E2).** QC5 tìm thấy 6/60 hộp có đáy lệch hơn 0,3 m, tức 10,0%, cộng thêm 4 hộp chờ phân xử. Lỗi dồn vào L2 với 4/15 hộp sai. Ở vòng 1, E2 đã chiếm 30/46 dòng nhật ký (65%). Như vậy hành động "kiểm đáy ở view Side" chưa đủ: R_DAY bắt được 28/30 lỗi E2 nhưng chỉ đúng 28/105 cờ, nên người kiểm bỏ qua nhiều cờ đúng. _So với Gold: sai đáy trung bình = …_

2. **Thao tác kiểm có thể gây thêm lỗi.** Nhật ký vòng 1 ghi 4 dòng có `nguon_loi=K1` (3 dòng E2, 1 dòng E3), tức K1 đã sửa một hộp đang đúng thành sai. Trên máy D, có một lần sửa ở view Side làm hộp Pedestrian 27253 bị nghiêng 1,8°, và `export_snapshot.py` từ chối xuất file. Cách phòng tránh: chỉ xoay hộp ở view Top, và chạy `find_bad_cuboids.py` cùng `checks.py` trước khi chuyền máy. _So với Gold: gây thêm (đúng → sai) = …_

3. **Pre-label sai ở một chỗ mà cả nhóm không sửa hết.** PointPillars đặt một hộp Car vào **chính xe mình** (tâm cách LiDAR 0,3–1,4 m) ở 18/18 frame của L1, L2 và L4. Nhóm xóa được 15/18 hộp, nhưng **3 hộp vẫn còn trong v1** sau cả T, K1, K2 của hai vòng: L2 `s01f11` #2118, L4 `s01f18` #27259 và L4 `s01f23` #27414. Nhật ký không có dòng nào cho 3 hộp này, đúng tình huống "ai cũng giữ nguyên không có nghĩa là đúng". _So với Gold: 3 hộp này là FP của lớp Car._

## 3. Bài học cho Day 25

Hãy thêm luật E6 "tâm hộp cách LiDAR dưới 2 m" vào cổng QC. Luật này cần 1 phép tính và sẽ bắt được 18/18 ca ở trên.
