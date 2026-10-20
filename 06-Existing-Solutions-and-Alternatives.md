# 6. Existing Solutions and Alternatives

Nhóm tiến hành nghiên cứu 6 giải pháp trực tiếp, gián tiếp và các quy trình thủ công mà người điều khiển xe máy tại Việt Nam đang sử dụng để giải quyết bài toán tìm đường và né tránh rủi ro mặt đường:

## 6.1. Bảng Phân tích Chi tiết 6 Giải pháp Hiện có

| Giải pháp / Công cụ | Điểm mạnh | Điểm hạn chế với xe máy tại VN | Bài học & Khoảng trống cho StreetEye |
| :--- | :--- | :--- | :--- |
| **1. Google Maps** *(100% người khảo sát đang dùng)* | • Cơ sở dữ liệu địa điểm (POI) và mạng lưới đường sá toàn diện nhất.<br>• Giao diện chuẩn mực, quen thuộc với mọi người dùng.<br>• Dự báo kẹt xe theo màu sắc khá chính xác trên đường lớn. | • Thuật toán tối ưu theo thời gian ngắn nhất thường dẫn xe máy vào hẻm nhỏ ngoằn ngoèo, đường đang đào cống hoặc đang ngập nước.<br>• Hoàn toàn không có cảnh báo ổ gà, nắp cống hỏng.<br>• Chỉ dẫn bằng tên đường/hướng địa lý (*"Đi về hướng Tây Nam"*) gây bối rối tại các ngã năm, ngã sáu. | Kế thừa bố cục bản đồ tối giản quen thuộc của Google Maps, nhưng bổ sung **Lớp dữ liệu Rủi ro Mặt đường** và **Chỉ dẫn bằng Mốc nhận diện thực tế**. |
| **2. Waze** | • Tiên phong về mô hình cộng đồng báo cáo sự cố giao thông (cảnh sát, tai nạn, công trình, ổ gà) thời gian thực.<br>• Có tính năng xác nhận chéo (*"Still there?"*) để làm sạch dữ liệu cũ. | • Thiết kế tối ưu hoàn toàn cho **tài xế ô tô** tại thị trường Âu/Mỹ.<br>• Lượng người dùng tại Việt Nam rất thưa thớt dẫn đến bản đồ trống dữ liệu.<br>• Menu báo cáo yêu cầu bấm 3–4 bước chọn danh mục nhỏ, gây nguy hiểm cho người chạy xe máy. | Học hỏi cơ chế xác nhận *"Vẫn còn / Đã hết"* của Waze để làm sạch dữ liệu, nhưng rút gọn thao tác báo cáo xuống **1-Tap Quick Flag** kết hợp **Cảm biến gia tốc tự động**. |
| **3. VietMap Live** | • Dữ liệu giao thông bản địa tại Việt Nam rất mạnh: cảnh báo giới hạn tốc độ, camera phạt nguội, cấm rẽ, phí qua trạm BOT.<br>• Hỗ trợ cảnh báo bằng giọng nói tiếng Việt rõ ràng. | • Định vị khách hàng mục tiêu là **chủ xe hơi (ô tô)**.<br>• Thu phí thuê bao đắt đỏ (khoảng 400.000đ – 500.000đ/năm), không phù hợp với sinh viên/người đi xe máy.<br>• Giao diện hiển thị quá nhiều biển báo ô tô gây rối mắt trên màn hình điện thoại nhỏ. | Học hỏi cách phát âm thanh cảnh báo sớm bằng tiếng Việt của VietMap, nhưng tập trung hoàn toàn vào **rủi ro của xe hai bánh** (ổ gà, ngập nước, ngã rẽ hẻm) và miễn phí cho người dùng. |
| **4. Ứng dụng / Web TTGT TP.HCM** | • Nguồn dữ liệu chính thống về các điểm ngập nước, rào chắn thi công hạ tầng và hệ thống camera giao thông tại TP.HCM. | • Chỉ đóng vai trò tra cứu thông tin tĩnh rời rạc; người dùng phải tự mở xem trước khi đi.<br>• Không có tính năng dẫn đường theo lộ trình và không tự động phát cảnh báo khi xe chạy tới gần điểm ngập/công trình. | Tận dụng thông tin công trình/điểm ngập từ Cổng TTGT làm **nguồn dữ liệu khởi tạo (Data Seeding)** để giải quyết bài toán Cold-start cho StreetEye. |
| **5. Các hội nhóm Facebook / Zalo / TikTok Giao thông** | • Tốc độ chia sẻ thông tin cực nhanh khi có mưa ngập lớn, cây đổ, hoặc đường đang bị rải đinh/hư hỏng nặng kèm hình ảnh thực tế. | • Dữ liệu phi cấu trúc, trôi theo dòng thời gian, không gắn lên tọa độ GPS.<br>• Người đang lái xe máy trên đường không thể mở Facebook để đọc tin cảnh báo. | Chuyển hóa nhu cầu chia sẻ cảnh báo của cộng đồng thành các **Ghim định vị (Geo-pins)** có khả năng phát âm thanh tự động vào tai nghe người đi đường. |
| **6. Dừng xe hỏi người dân / Đi theo kinh nghiệm**  | • Độ chính xác cao tức thời tại địa phương; người dân chỉ đường luôn dùng các mốc dễ thấy (*"Tới ngã tư chỗ Bách Hóa Xanh thì quẹo phải"*). | • Bất tiện, làm gián đoạn hành trình, phải tấp xe vào lề (29.4% người khảo sát phải làm điều này).<br>• Không khả thi khi đi vào ban đêm vắng người hoặc dưới trời mưa lớn. | Số hóa cách chỉ đường tự nhiên của người dân bản địa thành tính năng **Landmark Voice & Visual Cue** tại các nút giao phức tạp. |

---

## 6.2. Tổng kết Khoảng trống Thị trường & Điểm Khác biệt Thực tế của StreetEye
1. **Nhu cầu nào đã được giải quyết tốt?** Bài toán tìm đường cơ bản từ A đến B và tra cứu địa điểm đã được Google Maps giải quyết hoàn hảo; bài toán biển báo tốc độ/phạt nguội cho ô tô đã có VietMap Live. StreetEye sẽ không cạnh tranh trực diện ở các mảng này.
2. **Khoảng trống nào còn bỏ ngỏ?** Chưa có ứng dụng nào tại Việt Nam giải quyết **An toàn bề mặt đường (ổ gà, nắp cống, ngập nước)** và **Định hướng nút giao bằng mốc thực tế** được thiết kế chuyên biệt cho **ngữ cảnh rảnh tay của người lái xe máy**.
3. **Sự khác biệt khả thi của StreetEye:**
   * **Audio-First Hazard Radar:** Cảnh báo giọng nói sớm 50–100m giúp người lái xe máy không cần nhìn màn hình.
   * **Glanceable Landmark Navigation:** Kết hợp ảnh chụp nút giao từ nguồn mở (Mapillary) với câu lệnh âm thanh đọc tên mốc nhận diện.
   * **Hybrid Zero/Low-Effort Sensing:** Kết hợp cảm biến gia tốc tự động phát hiện ổ gà với nút báo cáo 1 chạm kích thước lớn.

---
<--- [5. User & Market Research](05-User-and-Market-Research) | 🏠 [Home](Home) | ---> [7. Evidence Evaluation & Product Decisions](07-Evidence-Evaluation-and-Product-Decisions)