# 12. Sơ đồ Luồng Tương tác Cốt lõi

Nhóm xây dựng 2 sơ đồ luồng người dùng đại diện cho giá trị cốt lõi của MVP **StreetEye**, thể hiện rõ điểm bắt đầu, hành động chính, các nút quyết định, nhánh xử lý ngoại lệ và kết quả đầu ra.

---

## 12.1. Flow 1: Luồng Dẫn đường, Nhận Cảnh báo Âm thanh & Xác thực
*Liên kết với User Stories: **US01, US02, US03, US06, US07***

```mermaid
flowchart TD
    Start(["Bắt đầu: Mở app & Nhập điểm đến"]) --> PreCache["Tải lộ trình & Lưu đệm điểm nguy hiểm"]
    PreCache --> Inspect{"Xem trước chi tiết<br/>điểm cảnh báo?"}
    
    Inspect -- "Có (Khi xe dừng)" --> ShowModal["Hiện ảnh xác thực & Loại nguy hiểm"]
    ShowModal --> StartNav["Bắt đầu đi & Theo dõi GPS"]
    Inspect -- "Không" --> StartNav
    
    StartNav --> CheckDist{"Cách điểm sự kiện <= 100m?"}
    CheckDist -- "Chưa tới" --> StartNav
    
    %% Nhánh 1: Ngã rẽ phức tạp
    CheckDist -- "Ngã rẽ phức tạp" --> TurnCue["Phát giọng đọc tên mốc<br/>+ Hiện thẻ ảnh nhỏ"]
    TurnCue --> HideCard["Qua ngã rẽ: Tự ẩn thẻ ảnh"]
    HideCard --> Arrived
    
    %% Nhánh 2: Điểm nguy hiểm mặt đường
    CheckDist -- "Ổ gà / Ngập / Rào chắn" --> Speed{"Tốc độ xe > 10 km/h?"}
    Speed -- "Đang chạy nhanh" --> AudioOnly["Chỉ phát âm thanh TTS<br/>+ Phóng to Icon đỏ (Ẩn ảnh)"]
    Speed -- "Đang dừng / Đi chậm" --> AudioImg["Phát âm thanh TTS<br/>+ Hiện ảnh nhỏ"]
    
    AudioOnly --> Verify{"Qua điểm báo: Hỏi xác nhận<br/>trong 5 giây"}
    AudioImg --> Verify
    
    Verify -- "Chạm: Vẫn còn" --> Up["Tăng điểm tin cậy"]
    Verify -- "Chạm: Đã hết" --> Down["Giảm điểm / Ẩn cảnh báo"]
    Verify -- "Hết 5 giây không chạm" --> Skip["Tự đóng thanh hỏi"]
    
    Up --> Arrived{"Đã đến đích?"}
    Down --> Arrived
    Skip --> Arrived
    
    Arrived -- "Chưa" --> StartNav
    Arrived -- "Đã đến" --> End(["Kết thúc chuyến đi"])
```

---

## 12.2. Flow 2: Luồng Báo cáo Chướng ngại vật (1 Chạm & Cảm biến Tự động)
*Liên kết với User Stories: **US04, US05, US07***

```mermaid
flowchart TD
    Start(["Đang trong chế độ Dẫn đường"]) --> Source{"Nguồn phát hiện<br/>chướng ngại vật?"}
    
    %% Nhánh A: Chủ động 1 chạm
    Source -- "1. Người dùng bấm nút" --> Tap["Chạm nút nổi Ghim Nguy Hiểm<br/>(Khóa tọa độ GPS)"]
    Tap --> Menu{"Chọn loại trong 4 giây?<br/>(Ổ gà / Ngập / Rào chắn)"}
    
    Menu -- "Có chọn" --> Tag1["Gán nhãn loại nguy hiểm"]
    Menu -- "Không chọn (Hết 4 giây)" --> Tag2["Gán nhãn Mặc định & Tự đóng"]
    
    Tag1 --> Net{"Có mạng 4G?"}
    Tag2 --> Net
    
    Net -- "Có mạng" --> Sync["Gửi ngay lên Server"]
    Net -- "Mất mạng" --> Local["Lưu tạm SQLite chờ đồng bộ"]
    
    %% Nhánh B: Cảm biến tự động
    Source -- "2. Xe sụp ổ gà / Xóc mạnh" --> Sensor["Gia tốc kế bắt cú xóc > 2.5g"]
    Sensor --> Valid{"Tốc độ > 15 km/h &<br/>Máy cố định?"}
    
    Valid -- "Sai (Nhiễu cầm tay)" --> Ignore(["Bỏ qua tín hiệu nhiễu"])
    Valid -- "Đúng" --> Temp["Lưu ngầm tọa độ nghi vấn"]
    
    %% Hậu kỳ cuối chuyến đi
    Sync --> Stop["Dừng xe kết thúc chuyến đi"]
    Local --> Stop
    Temp --> Stop
    
    Stop --> Review{"Xác nhận điểm cảm biến<br/>hoặc thêm ảnh?"}
    Review -- "Xác nhận" --> Pub["Cập nhật lên Bản đồ cộng đồng"]
    Review -- "Bỏ qua" --> Keep["Chỉ giữ điểm bấm tay,<br/>xóa điểm cảm biến"]
    
    Pub --> End(["Hoàn tất đóng góp"])
    Keep --> End
```

---
<--- [11. User Stories](11-User-Stories) | [Home](Home) | [13. Project Plan & Traceability](13-Project-Plan-and-Traceability) --->