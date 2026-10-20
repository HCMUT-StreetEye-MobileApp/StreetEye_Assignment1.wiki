# 13. Kế hoạch Dự án & Ma trận Truy vết Toàn diện

## 13.1. Tổ chức Không gian Làm việc trên GitHub
Nhóm đã thiết lập đầy đủ cơ sở hạ tầng quản lý mã nguồn và tài liệu công khai theo đúng yêu cầu của môn học CO3043:
* **GitHub Organization:** [Dán link GitHub Organization của nhóm tại đây]
* **Main Repository & Wiki:** [Dán link Repository chính tại đây]
* **GitHub Project Board:** [Dán link GitHub Project Board tại đây]
* **Quy trình làm việc trên Bảng Kanban:**
  `Backlog` ---> `To Do` ---> `In Progress` ---> `In Review / QA` ---> `Done`

---

## 13.2. Ma trận Truy vết Toàn diện
Bảng dưới đây chứng minh mọi công việc lập trình trên GitHub Project đều bắt nguồn từ **Bằng chứng khảo sát thực tế ---> Nhu cầu người dùng ---> User Story ---> Tính năng MVP ---> Sơ đồ luồng**:

| Bằng chứng Khảo sát | Nhu cầu Người dùng | User Story | Tính năng MVP | User Flow | Mã Issue / Task trên GitHub | Tên Công việc Kỹ thuật | Milestone | Phân công | Trạng thái Hiện tại |
| :--- | :--- | :---: | :--- | :---: | :---: | :--- | :---: | :--- | :---: |
| 100% dùng Google Maps; 64.7% đi vào vùng ngập/thi công không được báo trước; đề xuất giữ giao diện quen thuộc. | Nhìn trước tổng quan các điểm nguy hiểm trên tuyến đường với giao diện bản đồ 2D đơn giản. | **US03** | **F1:** 2D Map & Route Hazard Preview | Flow 1 | `TASK-01` | Khởi tạo kiến trúc ứng dụng Mobile và tích hợp Map SDK hiển thị lộ trình 2D cùng lớp Marker cảnh báo tương phản cao. | M2: Prototype & UI | [Tên TV 2] | `To Do` |
| | | **US03** | **F1:** Data Seeding | Flow 1 | `TASK-02` | Xây dựng Backend Schema & Script nạp dữ liệu khởi tạo các điểm ngập, rào chắn và ổ gà tại khu vực Pilot (ĐHQG & Quận 10). | M2: Prototype & UI | Tô Thế Hưng | `In Progress` |
| **58.8%** yêu cầu chỉ phát âm thanh cảnh báo sớm 50–100m mà không cần nhìn màn hình để tránh tai nạn. | Nghe cảnh báo giọng nói kịp thời trước khi tới chướng ngại vật để mắt tập trung nhìn đường. | **US01** | **F2:** Proactive Audio Hazard Radar | Flow 1 | `TASK-03` | Cài đặt dịch vụ theo dõi GPS và thuật toán Geofencing tính khoảng cách kích hoạt sự kiện trong bán kính 50–100m theo hướng xe chạy. | M3: Core MVP | [Tên TV 2] | `To Do` |
| | | **US01** | **F2:** Audio TTS Engine | Flow 1 | `TASK-04` | Tích hợp mô-đun Text-to-Speech tiếng Việt hỗ trợ phát âm thanh cảnh báo đè lên nhạc nền khi tắt màn hình. | M3: Core MVP | [Tên TV 3] | `To Do` |
| **70.6%** từng rẽ nhầm/lố ngã rẽ trên bản đồ 2D; **64.7%** ủng hộ ảnh mốc nhận diện kèm giọng nói mô tả mốc. | Nhận diện ngay nhánh rẽ đúng tại nút giao phức tạp nhờ ảnh thực tế và giọng đọc tên mốc. | **US02** | **F4:** Glanceable Landmark Turn Cue | Flow 1 | `TASK-05` | Tích hợp Mapillary API / Landmark Dataset để truy xuất ảnh thực tế và tên mốc nhận diện tại các tọa độ chuyển hướng phức tạp. | M3: Core MVP | Tô Thế Hưng | `Backlog` |
| | | **US02** | **F4:** Landmark UI Card | Flow 1 | `TASK-06` | Thiết kế và lập trình UI Component "Thẻ mốc nhận diện thu gọn" tự động hiển thị trước ngã rẽ 80m và tự ẩn sau khi rẽ. | M2: Prototype & UI | [Tên TV 4] | `To Do` |
| **47.1%** sẵn sàng báo cáo nếu chỉ cần 1 chạm; **76.5%** đòi hỏi dữ liệu phải cập nhật đúng thực tế. | Báo cáo điểm nguy hiểm mới hoặc xác thực điểm cũ chỉ với 1 chạm an toàn, không gây xao nhãng. | **US04, US06** | **F3:** 1-Tap Quick Flag & Verification | Flow 1 & Flow 2 | `TASK-07` | Xây dựng UI nút nổi 1-Tap Quick Flag tự đóng sau 4s và thanh xác nhận *"Vẫn còn / Đã hết"* tự đóng sau 5s. | M2: Prototype & UI | [Tên TV 4] | `To Do` |
| | | **US04, US06** | **F3:** Confidence Score API | Flow 1 & Flow 2 | `TASK-08` | Xây dựng RESTful API ghi nhận báo cáo mới và thuật toán tính điểm tin cậy để tự động ẩn các cảnh báo đã hết. | M3: Core MVP | Tô Thế Hưng | `To Do` |
| **35.3%** muốn tự động ghi nhận qua cảm biến rung lắc; **17.6%** không muốn chạm tay vào màn hình khi lái xe. | Tự động phát hiện ổ gà qua độ dằn xóc của xe và xác nhận lại sau khi chuyến đi kết thúc. | **US05** | **F5:** Passive Accelerometer Detection | Flow 2 | `TASK-09` | Lập trình mô-đun đọc cảm biến `Accelerometer` phát hiện xung chấn trục Z vượt ngưỡng (> 2.5g khi tốc độ > 15 km/h) và màn hình Post-Ride Review. | M3: Core MVP | [Tên TV 3] | `Backlog` |
| **58.8%** cần hoạt động Offline; **52.9%** (và 8 ý kiến mở) coi hao pin là rào cản số 1 khiến họ xóa ứng dụng. | Nhận cảnh báo ngay cả khi mất mạng 4G giữa đường và giảm thiểu mức tiêu thụ pin của điện thoại. | **US07** | **F6:** Offline Hazard Cache & Battery Saver | Flow 1 & Flow 2 | `TASK-10` | Cài đặt cơ chế lưu bộ nhớ đệm SQLite danh sách điểm nguy hiểm dọc lộ trình và tối ưu tần suất lấy mẫu GPS theo vận tốc. | M4: Field Testing & Polish | [Tên TV 2] | `Backlog` |

*Ghi chú: Các công việc của Giai đoạn 1 như Thiết kế Khảo sát, Thu thập & Làm sạch dữ liệu, Phân tích Đối thủ, Chốt phạm vi MVP đã được tạo và chuyển sang cột **Done** thuộc Milestone 1 trên GitHub Project Board.*

---

## 13.3. Lộ trình Thực hiện Dự án theo Học kỳ

| Milestone | Thời gian Dự kiến | Mục tiêu & Sản phẩm Bàn giao | Trạng thái |
| :--- | :---: | :--- | :---: |
| **Milestone 1: Product Discovery & Foundation** | Tuần 1 – Tuần 3 | • Hoàn thành khảo sát người dùng thực tế (N = 17 mẫu hợp lệ) và phân tích 6 giải pháp hiện có.<br>• Đánh giá bằng chứng, quyết định chuyển hướng sang **Audio-First & Glanceable UI**.<br>• Hoàn thiện 13 mục tài liệu Wiki, GitHub Organization và Project Kanban Board. | **Done** |
| **Milestone 2: UI/UX Wireframing & Interactive Prototype** | Tuần 4 – Tuần 6 | • Thiết kế Wireframe và Prototype cho 2 luồng cốt lõi (Flow 1 & Flow 2) ưu tiên độ tương phản cao và vùng bấm lớn cho người đi xe máy.<br>• Kiểm thử khả năng liếc nhìn nhanh với 5–8 sinh viên để tinh chỉnh kích thước chữ và thời gian tự đóng thông báo.<br>• Hoàn thành dữ liệu khởi tạo tại khu vực Pilot (`TASK-01, TASK-02, TASK-06, TASK-07`). | **In Progress** |
| **Milestone 3: Core MVP Implementation** | Tuần 7 – Tuần 11 | • Lập trình hoàn chỉnh luồng dẫn đường 2D, động cơ Geofencing phát giọng nói TTS tiếng Việt (`TASK-03, TASK-04`).<br>• Tích hợp hiển thị mốc nhận diện ngã rẽ, API báo cáo/xác thực 1 chạm và mô-đun cảm biến gia tốc (`TASK-05, TASK-08, TASK-09`). | **Planned** |
| **Milestone 4: Field Testing, Battery Optimization & Final Release** | Tuần 12 – Tuần 14 | • Tối ưu bộ nhớ đệm Offline và thuật toán tiết kiệm pin (`TASK-10`).<br>• Chạy thử nghiệm thực địa ngoài đường thật tại Khu đô thị ĐHQG TP.HCM & Quận 10; đo lường độ chính xác của cảnh báo âm thanh và mức tiêu thụ pin thực tế. | **Planned** |

---
<--- [12. Critical User Flows](12-Critical-User-Flows) | [Quay về Trang chủ](Home)