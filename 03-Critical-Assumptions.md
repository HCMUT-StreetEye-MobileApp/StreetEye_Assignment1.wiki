# 3. Critical Assumptions (Các Giả thuyết Cốt lõi)

## 3.1. Danh sách các giả thuyết của dự án
Trước khi thiết kế chi tiết và lập trình, nhóm lập danh sách 5 giả thuyết cốt lõi chứa đựng rủi ro đối với sự thành bại của **StreetEye**:

| Mã | Nội dung Giả thuyết (Assumption Statement) | Phân loại | Mức độ Quan trọng | Mức độ Chưa chắc chắn |
| :---: | :--- | :--- | :---: | :---: |
| **A1** | Người đi xe máy tại đô thị thường xuyên gặp sự cố (sụp ổ gà, đi vào vùng ngập/thi công, lố ngã rẽ) do bản đồ 2D hiện tại thiếu thông tin bề mặt đường và mốc trực quan. | Problem & Frequency | Rất cao | Thấp |
| **A2** | Việc hiển thị hình ảnh thực tế (pop-up ảnh chụp) của cả ngã rẽ lẫn các chướng ngại vật (ổ gà, ngập nước) ngay trên màn hình khi đang lái xe sẽ giúp người dùng xử lý tình huống tốt hơn mà **không gây xao nhãng nguy hiểm**. | **Value & UX Safety** | **Rất cao (Critical)** | **Rất cao** |
| **A3** | Người dùng sẵn sàng đóng góp dữ liệu cảnh báo cho cộng đồng nếu thao tác được tối giản thành **1 chạm (Quick-tap)** hoặc **tự động ghi nhận qua cảm biến rung lắc**, thay vì phải dừng xe chụp ảnh. | Adoption & Workflow | Rất cao | Cao |
| **A4** | Người dùng chấp nhận cài đặt và bật ứng dụng chạy liên tục khi di chuyển nếu ứng dụng giải quyết được bài toán **tiêu thụ pin thấp** và **độ chính xác dữ liệu cao**. | Retention & Constraint | Cao | Trung bình |
| **A5** | Nguồn dữ liệu mở (Mapillary API, Cổng thông tin giao thông TP.HCM) kết hợp dữ liệu do nhóm tự thu thập (Seed data) tại khu vực thử nghiệm đủ để cung cấp giá trị ngay từ ngày đầu tiên (vượt qua bài toán Cold-start). | Resource & Data Feasibility | Cao | Trung bình |

---

## 3.2. Lựa chọn Giả thuyết Trọng tâm để Kiểm chứng Đầu tiên (Selected Critical Assumption)

Nhóm lựa chọn tổ hợp **Giả thuyết A2 & A3** làm trọng tâm điều tra trong giai đoạn Product Discovery:

> **Tuyên bố giả thuyết cần kiểm chứng (Investigated Claim):**  
> *"Người điều khiển xe máy đô thị muốn xem hình ảnh thực tế trên màn hình cho cả ngã rẽ phức tạp lẫn các điểm chướng ngại vật (ổ gà, ngập nước) khi đang di chuyển, và họ sẵn sàng đóng góp lại dữ liệu mặt đường thông qua thao tác chạm nhanh hoặc cảm biến tự động."*

### Lý do lựa chọn giả thuyết này:
1. **Tính cụ thể và khả năng kiểm chứng (Specific & Testable):** Có thể đo lường rõ ràng qua việc đặt người dùng vào tình huống lựa chọn giữa *Hình ảnh trực quan*, *Âm thanh cảnh báo*, và *Biểu tượng tối giản*, cũng như lựa chọn phương thức báo cáo họ chấp nhận sử dụng.
2. **Tác động trực tiếp đến quyết định thiết kế sản phẩm (Capable of Changing Product Decisions):** 
   * Nếu giả thuyết này **đúng**: MVP sẽ tập trung vào giao diện giàu hình ảnh (Visual-centric UI) với các cửa sổ pop-up ảnh tại mọi điểm cảnh báo.
   * Nếu giả thuyết này **sai một phần hoặc toàn bộ** (ví dụ: người dùng sợ nhìn ảnh khi đang chạy xe vì nguy hiểm): Nhóm sẽ phải **loại bỏ** tính năng tự động bật ảnh chướng ngại vật khi xe đang chạy và chuyển hướng kiến trúc sang **Audio-First (Ưu tiên giọng nói cảnh báo sớm)** kết hợp cảm biến thụ động.

---
<--- [2. Mobile Product Rationale](02-Mobile-Product-Rationale) | 🏠 [Home](Home) | ---> [4. Evidence Plan](04-Evidence-Plan)