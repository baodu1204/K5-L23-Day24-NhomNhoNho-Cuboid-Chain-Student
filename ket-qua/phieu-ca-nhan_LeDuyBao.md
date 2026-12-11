# Phiếu tự kiểm cá nhân · Day 24

Đọc [bài bằng ảnh](../docs/lab/nhap-mon-day-24.html). Tự trả lời rồi mới mở gợi ý. Có thể ghi trên giấy hoặc lưu phiếu PDF trực tiếp từ bài bằng ảnh.

| Ca | Kết luận của tôi | Dấu hiệu tôi nhìn thấy | Việc cần kiểm thêm hoặc hành động kế tiếp |
| --- | --- | --- | --- |
| Ảnh bãi xe · Hướng đầu | Hộp xe đen quay ngược đầu (E1). | Mũi tên chỉ về cụm đèn hậu màu đỏ, tức phần đuôi xe. | Xác nhận hướng đầu bằng ảnh camera rồi xoay hướng hộp; giữ nguyên tâm và kích thước nếu chúng đang khớp. |
| Sơ đồ · Đáy hộp | Đáy hộp đang cao hơn mặt đường (E2). | Nhìn từ bên thấy khe hở dưới đáy; chiều cao hộp vẫn đúng. | Hạ cả hộp để đáy chạm mặt đường; kiểm lại bằng góc bên và cụm điểm, không kéo riêng cạnh đáy. |
| Sơ đồ · Kích thước và tâm | Hộp giữa quá nhỏ (E3); hộp bên phải đủ kích thước nhưng lệch tâm (E7). | Hộp giữa cắt vào thân xe; hộp bên phải trượt khỏi thân xe dù kích thước vẫn đủ. | Nới các cạnh bị thiếu của hộp giữa; dời nguyên hộp bên phải về tâm vật. Dùng thêm góc nhìn hoặc cụm điểm để kiểm phần bị che. |
| Ảnh Hội An | Gán người áo tím là Pedestrian (người đi bộ). | Người ở cạnh xe đạp, chân chạm mặt đường và tay giữ tay lái. | Nếu tư thế hoặc chân bị che, chờ kiểm thêm; xem góc khác để xác nhận người đang dắt xe chứ không ngồi điều khiển xe. |
| Lô A | Giao lô (Release). | Đã quét đủ frame; 3/60 lỗi chính, không phát hiện E5 và không còn ca chờ. | Ghi nhận kết quả kiểm và bàn giao lô. |
| Lô B | Sửa và kiểm lại (Rework). | Đã xác minh người ở cách 22 m chưa có hộp; đây là E5 trong phạm vi lỗi nặng ≤30 m. | Bổ sung hộp theo bằng chứng, sau đó kiểm lại và lấy mẫu theo quy trình trước khi giao. |
| Lô C | Chờ kiểm (Hold). | Có vật nghi bỏ sót nhưng ảnh hiện tại chưa đủ xác minh; chưa có căn cứ Rework khác. | Ghi frame và vị trí nghi thiếu; tìm góc camera hoặc cụm điểm đủ để xác nhận vật thuộc phạm vi gán rồi mới quyết định. |

Một điều tôi đổi hoặc vẫn còn phân vân sau khi tự đối chiếu: Tôi sẽ không kết luận chỉ từ một dấu hiệu chưa rõ; cần đối chiếu camera với góc nhìn/cụm điểm LiDAR. Tôi cũng sẽ phân biệt lỗi đã xác minh với ca còn nghi vấn trước khi sửa nhãn hoặc ký giao lô.
