# 9. Ma trận Tác động – Công sức

Để đảm bảo MVP nhỏ gọn, khả thi trong khuôn khổ môn học nhưng vẫn giải quyết trọn vẹn bài toán cốt lõi dựa trên bằng chứng khảo sát, nhóm đánh giá và phân loại toàn bộ các tính năng đề xuất vào **Ma trận Impact–Effort** dưới đây:

## 9.1. Bảng Phân tích Ma trận Ưu tiên Tính năng

| Phân vùng Chiến lược | Tên Tính năng | Tác động với User | Công sức Kỹ thuật | Lý do Phân loại dựa trên Bằng chứng | Quyết định cho MVP |
| :--- | :--- | :---: | :---: | :--- | :---: |
| **1. HIGH IMPACT – LOW/MEDIUM EFFORT** | **F1. Bản đồ 2D tối giản kèm Lớp Ghim Nguy hiểm & Xem trước lộ trình** | Rất cao | Trung bình | 100% người dùng quen bố cục Google Maps; 64.7% cần biết trước đường ngập/công trình; người dùng yêu cầu giao diện đơn giản, ít thao tác (58.8%). | **ĐƯA VÀO MVP (P0)** |
| | **F2. Radar Cảnh báo Âm thanh Sớm 50–100m** | Rất cao | Thấp | **58.8%** người khảo sát chọn chỉ cần nghe âm thanh cảnh báo sớm mà không cần nhìn màn hình để tránh tai nạn. Công sức kỹ thuật vừa phải (Geofencing + Native TTS). | **ĐƯA VÀO MVP (P0)** |
| | **F3. Báo cáo Nhanh 1 Chạm & Xác thực "Vẫn còn / Đã hết"** | Cao | Thấp | **47.1%** sẵn sàng đóng góp nếu chỉ tốn 1 chạm; cơ chế xác thực giúp giải quyết nỗi sợ dữ liệu cũ/sai thực tế (76.5% đánh giá rất quan trọng). | **ĐƯA VÀO MVP (P0)** |
| | **F4. Thẻ Ảnh & Giọng đọc Mốc nhận diện tại Ngã rẽ** | Cao | Trung bình | Giải quyết trực tiếp vấn đề của **70.6%** người dùng bị bối rối/lố ngã rẽ trên bản đồ 2D; **64.7%** ủng hộ ảnh mốc nhận diện kèm giọng nói mô tả mốc. | **ĐƯA VÀO MVP (P1)** |
| **2. HIGH IMPACT – MEDIUM/HIGH EFFORT** | **F5. Phát hiện Ổ gà Tự động qua Cảm biến Gia tốc** | Cao | Trung bình – Cao | **35.3%** người dùng muốn tự động ghi nhận độ dằn xóc mà không cần chạm màn hình. Nhóm triển khai bản thu gọn (đo ngưỡng xung lực trục Z + hỏi xác nhận sau chuyến đi). | **ĐƯA VÀO MVP (P1 - Bản thu gọn)** |
| | **F6. Lưu đệm Điểm nguy hiểm Ngoại tuyến & Tối ưu Pin** | Cao | Trung bình | **58.8%** yêu cầu hoạt động Offline và **52.9%** sợ hao pin. Thay vì tải toàn bộ bản đồ offline hàng GB, nhóm lưu đệm danh sách tọa độ nguy hiểm của lộ trình vào SQLite/Local Storage. | **ĐƯA VÀO MVP (P1 - Bản thu gọn)** |
| **3. LOW/MEDIUM IMPACT – HIGH EFFORT** | **F7. Quét ổ gà thời gian thực bằng Camera AI** | Trung bình | Rất cao | Dù nghe hấp dẫn về công nghệ nhưng việc bật Camera + chạy mô hình AI liên tục làm **máy cực nóng và tụt pin nhanh**, vi phạm trực tiếp rào cản lớn nhất của 52.9% người dùng. | **LOẠI KHỎI MVP** |
| | **F8. Tính năng Mạng xã hội, Bảng xếp hạng Biker & Quay video 3D hành trình** | Thấp | Cao | Không giải quyết trực tiếp bài toán an toàn mặt đường hay định hướng ngã rẽ; làm giao diện phức tạp trái với yêu cầu tối giản của người dùng. | **LOẠI KHỎI MVP** |
| **4. NEGATIVE IMPACT** | **F9. Tự động bật Pop-up Ảnh chụp Ổ gà che màn hình khi đang lái xe & Bắt dừng xe chụp ảnh** | **Tiêu cực** | Trung bình | Bị bác bỏ trực tiếp bởi khảo sát: **70.6%** không muốn nhìn ảnh ổ gà khi xe đang chạy vì gây xao nhãng nguy hiểm; không ai muốn dừng xe chụp ảnh giữa đường. | **HỦY BỎ VĨNH VIỄN** |

---

## 9.2. Sơ đồ Trực quan Ma trận Impact–Effort

```text
   IMPACT
    ▲
Cao │  ★ [F2] Audio Radar 50-100m (P0)      ◆ [F5] Cảm biến Gia tốc Tự động (P1)
    │  ★ [F1] Bản đồ 2D & Hazard Pins (P0)  ◆ [F6] Cache Điểm nguy hiểm & Tối ưu Pin (P1)
    │  ★ [F3] 1-Tap Flag & Verify (P0)
    │  ★ [F4] Landmark Turn Cue (P1)
────┼──────────────────────────────────────────────────────────────────────────
Thấp│  ✖ [F9] Pop-up Ảnh ổ gà khi đang chạy  ⏳ [F7] Camera AI Quét mặt đường
    │                                        ⏳ [F8] Mạng xã hội / Bảng xếp hạng
    └─────────────────────────────────────────────────────────────────────────►
            Thấp / Trung bình                              Cao          EFFORT
```

---
<--- [8. Business Canvas](08-Business-Canvas) | [Home](Home) | [10. MVP Scope](10-MVP-Scope) --->