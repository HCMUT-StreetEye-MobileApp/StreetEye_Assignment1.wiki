# 10. Xác định Phạm vi Sản phẩm Khả thi Tối thiểu

Dựa trên Ma trận Impact–Effort và kết quả đánh giá bằng chứng, nhóm định nghĩa phạm vi **Semester MVP** của **StreetEye** nhỏ gọn, mạch lạc để có thể thiết kế, lập trình, kiểm thử thực địa và thu thập phản hồi thực tế ngay trong học kỳ.

## 10.1. Mục tiêu Cốt lõi của Người dùng
Người điều khiển xe máy có thể di chuyển từ điểm A đến điểm B qua các tuyến đường đô thị một cách **an toàn và chủ động**: được báo trước bằng giọng nói khi cách ổ gà, điểm ngập hoặc rào chắn 50–100m, nhận diện chính xác ngã rẽ phức tạp thông qua mốc thực tế, và đóng góp/xác thực lại dữ liệu mặt đường chỉ với 1 chạm hoặc hoàn toàn tự động qua cảm biến.

---

## 10.2. Luồng Giá trị Cốt lõi
1. **Trước khi chạy:** Người dùng nhập điểm đến ---> Ứng dụng hiển thị lộ trình trên bản đồ 2D kèm tổng quan các điểm cảnh báo (ổ gà, ngập nước, công trình) đã được lưu đệm trên tuyến đường đó.
2. **Cảnh báo âm thanh khi di chuyển:** Khi xe tiến vào bán kính 50–100m trước điểm nguy hiểm, ứng dụng tự động phát giọng nói tiếng Việt cảnh báo sớm (không bật pop-up ảnh làm che bản đồ).
3. **Mốc nhận diện tại nút giao phức tạp:** Khi cách ngã rẽ phức tạp 80–100m, ứng dụng phát giọng đọc tên mốc nhận diện kèm thẻ ảnh thu gọn ở góc màn hình, tự động ẩn đi sau khi xe đã rẽ qua.
4. **Đóng góp & Làm sạch dữ liệu:** Khi đi qua điểm cảnh báo cũ, người dùng bấm 1 chạm xác nhận *"Vẫn còn / Đã hết"*; nếu gặp ổ gà mới, người dùng bấm nút nổi **1-Tap Quick Flag** hoặc để cảm biến gia tốc tự động ghi nhận và xác nhận lại ở màn hình tổng kết cuối chuyến đi.

---

## 10.3. Danh sách Tính năng Bắt buộc trong MVP
* **Feature 1 – 2D Navigation & Pre-Ride Hazard Preview:** Tích hợp bản đồ dẫn đường 2D quen thuộc với các ghim cảnh báo màu sắc tương phản cao (Ổ gà, Ngập nước, Rào chắn) và chế độ xem trước chi tiết kèm ảnh xác thực khi xe đang dừng.
* **Feature 2 – Proactive Audio Hazard Radar:** Động cơ theo dõi vị trí GPS kích hoạt giọng nói cảnh báo tiếng Việt tự động trong bán kính 50–100m trước chướng ngại vật, hoạt động được cả khi tắt màn hình.
* **Feature 3 – Glanceable Landmark Turn Cue:** Hiển thị thẻ ảnh mốc nhận diện thu gọn (lấy từ Mapillary API hoặc dữ liệu seed tại khu vực Pilot) kết hợp giọng đọc mô tả mốc tại các nút giao chuyển hướng.
* **Feature 4 – 1-Tap Quick Flag & Verification Bar:** Nút nổi kích thước lớn cho phép ghim tọa độ nguy hiểm mới chỉ với 1 chạm, và thanh hỏi nhanh *"Vẫn còn / Đã hết"* tự động đóng sau 5 giây.
* **Feature 5 – Passive Accelerometer Bump Detection & Post-Ride Review:** Mô-đun đọc cảm biến gia tốc phát hiện cú xóc mạnh theo trục Z khi xe đang chạy (> 15 km/h), lưu tọa độ tạm thời và hiển thị danh sách để người dùng xác nhận/bổ sung ảnh khi đã dừng xe kết thúc chuyến đi.
* **Feature 6 – Route Hazard Local Caching & Adaptive GPS Sampling:** Tự động tải và lưu bộ nhớ đệm toàn bộ tọa độ nguy hiểm của tuyến đường ngay khi bấm bắt đầu đi (đảm bảo vẫn phát âm thanh cảnh báo nếu mất mạng 4G giữa đường) và giảm tần suất quét GPS khi xe đứng yên để tiết kiệm pin.

---

## 10.4. Các Tính năng Chủ động Loại bỏ khỏi MVP
Để tránh dàn trải nguồn lực, nhóm chủ động **KHÔNG** đưa các tính năng sau vào MVP:
1. **Không quét mặt đường bằng Camera AI thời gian thực:** Tốn tài nguyên phần cứng, gây nóng máy và sụt pin nghiêm trọng.
2. **Không bật Pop-up ảnh chụp ổ gà khi xe đang di chuyển:** Đã bị bác bỏ bởi 70.6% người dùng khảo sát vì gây mất tập trung thị giác.
3. **Không phủ dữ liệu toàn quốc / toàn thành phố:** Trong phạm vi môn học, dữ liệu mốc nhận diện và điểm nguy hiểm khởi tạo chỉ tập trung vào **Khu vực thử nghiệm (Khu đô thị ĐHQG TP.HCM và khu vực Quận 10 quanh ĐH Bách Khoa)**.
4. **Không làm tính năng mạng xã hội, chat, tạo đoàn đi phượt hay bảng xếp hạng phức tạp.**

---

## 10.5. Rủi ro Chính & Giả thuyết Chưa giải quyết Triệt để
* **Rủi ro Nhiễu Cảm biến Gia tốc:** Điện thoại gắn trên giá đỡ xe máy rẻ tiền bị lỏng hoặc người dùng cầm điện thoại trên tay có thể tạo ra dao động giả giống như sụp ổ gà. *Hướng xử lý trong MVP:* Kết hợp điều kiện vận tốc GPS (> 15 km/h) và chỉ đưa điểm phát hiện bằng cảm biến vào danh sách chờ xác nhận cuối chuyến đi chứ không tự động đăng công khai ngay lập tức.
* **Rủi ro Hao pin trên các dòng máy cũ:** Cần kiểm thử thực tế trên thiết bị Android/iOS tầm trung trong giai đoạn tiếp theo để tinh chỉnh chu kỳ quét GPS và cảm biến.

---
<--- [9. Impact–Effort Matrix](09-Impact-Effort-Matrix) | [Home](Home) | [11. User Stories](11-User-Stories) --->