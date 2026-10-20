# 1. Project Direction (Định hướng Dự án)

## 1.1. Bài toán cụ thể (Problem Statement)
Người điều khiển xe máy tại các đô thị lớn ở Việt Nam (đặc biệt là TP.HCM) phụ thuộc hoàn toàn vào bản đồ véc-tơ 2D (như Google Maps) khi di chuyển qua các tuyến đường lạ. Tuy nhiên, bản đồ 2D hiện tại tồn tại hai khoảng trống lớn gây mất an toàn trực tiếp cho phương tiện hai bánh:

1. **Mù thông tin về rủi ro bề mặt đường (Surface Hazard Blindness):** Bản đồ truyền thống chỉ tối ưu hóa quãng đường ngắn nhất mà không cảnh báo các chướng ngại vật vật lý đặc thù đối với xe máy như ổ gà sâu, nắp cống sụt lún, đoạn đường đang cày xới/rào chắn thi công hoặc ngập nước cục bộ khi mưa lớn. Người lái xe máy thường phát hiện quá muộn ở khoảng cách gần, dẫn đến phanh gấp, trượt ngã hoặc hư hỏng phương tiện.
2. **Quá tải nhận thức tại các nút giao phức tạp (Junction Cognitive Overload):** Tại các ngã năm, ngã sáu hoặc hẻm nhánh liên thông, mũi tên chỉ hướng 2D trừu tượng không khớp với tầm nhìn thực tế ngoài đường. Điều này buộc người lái phải vừa chạy chậm vừa nhìn chằm chằm vào màn hình điện thoại, tấp xe vào lề, hoặc đi lố đường rồi quay đầu nguy hiểm.

---

## 1.2. Đối tượng người dùng mục tiêu (Target Users)
* **Nhóm người dùng trọng tâm (Primary Target Users):** Sinh viên đại học, người đi làm trẻ và tài xế giao hàng di chuyển thường xuyên bằng **xe máy** tại khu vực nội thành và ven đô TP.HCM (tần suất di chuyển từ 3–7 ngày/tuần), thường xuyên phải tìm đường tới các địa điểm mới.
* **Đặc điểm hành vi & Thiết bị:** Gắn điện thoại trên giá đỡ ghi-đông xe máy hoặc bỏ túi kết nối tai nghe khi di chuyển; nhạy cảm với mức tiêu thụ pin, độ nóng của máy và sự phức tạp của giao diện khi đang cầm lái.

---

## 1.3. Bối cảnh xuất hiện vấn đề (Usage Context)
Dựa trên khảo sát thực tế người dùng mục tiêu (N = 17), vấn đề xảy ra nghiêm trọng nhất trong các bối cảnh sau:
* **Trời mưa lớn, mặt đường trơn hoặc ngập nước (76.5% người dùng gặp khó khăn):** Nước mưa che khuất hoàn toàn ổ gà, nắp cống hở và gờ lề đường.
* **Khi đi vào các khu ngõ hẻm hoặc nút giao phức tạp chưa từng đi qua (76.5%):** Biển tên đường bị che khuất, nhiều nhánh rẽ sát nhau khiến định vị GPS trên bản đồ 2D bị trễ nhịp.
* **Giờ cao điểm trên các trục đường đông đúc (52.9%):** Áp lực dòng phương tiện dày đặc phía sau khiến người lái không thể đi chậm để dò bản đồ.
* **Ban đêm hoặc cung đường thiếu đèn chiếu sáng công cộng (41.2%):** Tầm nhìn đèn pha xe máy ngắn, khó phát hiện chướng ngại vật mặt đường từ xa.

---

## 1.4. Cách giải quyết hiện tại của người dùng (Current User Behavior)
* **100%** người dùng khảo sát sử dụng **Google Maps** làm công cụ tìm đường mặc định, nhưng có tới **58.8%** vẫn phải kết hợp **tự nhớ đường hoặc dừng xe hỏi thăm người dân ven đường**.
* Khi gặp nút giao phức tạp mà bản đồ 2D khó hình dung:
  * **35.3%** vừa đi chậm vừa nhìn chằm chằm vào màn hình điện thoại để rẽ theo linh cảm.
  * **29.4%** bắt buộc phải tấp xe vào lề đường để phóng to bản đồ hoặc hỏi người dân.
  * **23.5%** chấp nhận đi lố qua ngã rẽ rồi tìm chỗ quay đầu vòng lại.
  * Chỉ **11.8%** cảm thấy tự tin hoàn toàn với bản đồ 2D hiện tại.

---

## 1.5. Định hướng giải pháp & Sự thay đổi sau khảo sát (Evolution of Project Direction)
* **Ý tưởng ban đầu (Original Idea):** Xây dựng một ứng dụng bản đồ hiển thị hình ảnh thực tế cho *mọi đoạn đường* đi qua, đồng thời yêu cầu người dùng dừng xe chụp ảnh ổ gà/đường xấu để hiển thị pop-up hình ảnh chi tiết cho người đi sau.
* **Định hướng điều chỉnh dựa trên bằng chứng (Revised Direction):** Kết quả khảo sát thực nghiệm cho thấy **70.6%** người dùng không muốn nhìn ảnh chụp ổ gà chi tiết khi đang chạy xe vì sợ xao nhãng gây tai nạn (58.8% chỉ muốn nghe âm thanh cảnh báo sớm, 11.8% chỉ cần icon đỏ lớn), và người dùng ngại thao tác chụp ảnh thủ công. Do đó, nhóm điều chỉnh định hướng của **StreetEye** thành **Trợ lý dẫn đường ưu tiên âm thanh & nhận diện nhanh (Proactive Audio Hazard Radar & Glanceable Landmark Navigation)**:
  1. **Audio-First Hazard Alert:** Cảnh báo sớm chướng ngại vật (ổ gà, ngập nước, rào chắn) trước **50–100m chủ yếu bằng giọng nói (Text-to-Speech)** kết hợp biểu tượng cảnh báo độ tương phản cao trên bản đồ.
  2. **Glanceable Landmark Cue:** Chỉ hiển thị thẻ ảnh thu gọn kèm giọng đọc mô tả mốc nhận diện thực tế (ví dụ: *"Rẽ phải cạnh cây xăng"*) tại các nút giao chuyển hướng phức tạp.
  3. **Hybrid Data Collection:** Thay thế việc bắt người dùng dừng xe chụp ảnh bằng **Nút báo cáo 1 chạm (1-Tap Quick Flag)**, **Tự động phát hiện độ xóc qua cảm biến gia tốc (Accelerometer)** và **Nạp sẵn dữ liệu mở (Mapillary API & Cổng thông tin giao thông)**.

---
<--- [Trang chủ (Home)](Home) | ---> [2. Mobile Product Rationale](02-Mobile-Product-Rationale)