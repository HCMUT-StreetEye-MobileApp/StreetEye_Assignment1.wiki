# 12. Sơ đồ Luồng Tương tác Cốt lõi

Nhóm xây dựng 2 sơ đồ luồng người dùng đại diện cho giá trị cốt lõi của MVP **StreetEye**. Các luồng này thể hiện rõ điểm bắt đầu, hành động của người dùng, các nút kiểm tra điều kiện logic (kiểm tra tốc độ xe để bảo vệ an toàn thị giác, kiểm tra kết nối mạng, tự động đóng thông báo khi hết thời gian chờ) và kết quả đầu ra.

---

## 12.1. Flow 1: Luồng Dẫn đường Chủ động, Nhận Cảnh báo Âm thanh & Xác thực Chướng ngại vật
*Liên kết trực tiếp với User Stories: **US01, US02, US03, US06, US07***

```mermaid
flowchart TD
    Start([Bắt đầu: Người dùng mở ứng dụng StreetEye]) --> InputDest[Nhập điểm đến & Tìm tuyến đường]
    InputDest --> PreCache[Hệ thống tải lộ trình + Lưu bộ nhớ đệm toàn bộ điểm Hazard & Ảnh ngã rẽ trên tuyến]
    PreCache --> PreviewMap[Hiển thị bản đồ 2D tổng quan kèm số lượng điểm nguy hiểm sắp đi qua]
    
    PreviewMap --> CheckInspect{Người dùng có bấm xem chi tiết điểm nguy hiểm khi xe đang dừng?}
    CheckInspect -- Có --> ShowDetailModal[Mở thẻ xem trước Hình ảnh xác thực & Loại chướng ngại vật]
    ShowDetailModal --> StartNavBtn[Người dùng bấm 'Bắt đầu đi' & Gắn máy lên xe / Đeo tai nghe]
    CheckInspect -- Không --> StartNavBtn
    
    StartNavBtn --> ActiveGPS[Theo dõi GPS & Tự động giảm tần suất quét nếu xe dừng đèn đỏ để tiết kiệm pin]
    ActiveGPS --> CheckDistance{Khoảng cách tới điểm sự kiện <= 100m?}
    
    CheckDistance -- Chưa tới (> 100m) --> ActiveGPS
    
    %% Nhánh 1: Ngã rẽ phức tạp
    CheckDistance -- Có: Điểm Ngã rẽ phức tạp (<= 100m) --> PlayLandmarkVoice[Phát giọng đọc Mốc nhận diện: VD 'Rẽ phải ngay cạnh Cây xăng Petrolimex']
    PlayLandmarkVoice --> ShowGlanceCard[Hiển thị Thẻ ảnh mốc nhận diện thu gọn ở góc trên màn hình]
    ShowGlanceCard --> PassIntersection[Xe di chuyển qua khỏi tọa độ nút giao 20m]
    PassIntersection --> AutoHideCard[Tự động ẩn Thẻ ảnh mốc nhận diện để trả lại không gian bản đồ]
    AutoHideCard --> CheckArrived
    
    %% Nhánh 2: Điểm nguy hiểm mặt đường
    CheckDistance -- Có: Điểm Ổ gà / Ngập nước / Rào chắn (<= 100m) --> CheckBikeSpeed{Kiểm tra vận tốc xe hiện tại?}
    
    CheckBikeSpeed -- Đang chạy (> 10 km/h) --> AudioAlertOnly[Phát âm thanh cảnh báo sớm TTS + Phóng to Icon Đỏ trên bản đồ - KHÔNG bật pop-up ảnh chi tiết]
    CheckBikeSpeed -- Đang dừng / Bò chậm (<= 10 km/h) --> AudioPlusThumb[Phát âm thanh cảnh báo TTS + Hiển thị khung ảnh nhỏ vị trí chướng ngại vật]
    
    AudioAlertOnly --> PassHazardPoint[Xe vừa đi qua tọa độ điểm cảnh báo]
    AudioPlusThumb --> PassHazardPoint
    
    %% Luồng xác thực làm sạch dữ liệu
    PassHazardPoint --> ShowVerifyBar[Hiện thanh xác nhận 1 chạm ở đáy màn hình trong 5 giây: 'Chướng ngại vật vẫn còn chứ?']
    ShowVerifyBar --> VerifyDecision{Hành động của người dùng trong 5 giây?}
    
    VerifyDecision -- Chạm 'Vẫn còn' --> IncreaseScore[Tăng điểm tin cậy Confidence Score & Cập nhật thời gian mới nhất]
    VerifyDecision -- Chạm 'Đã hết' --> DecreaseScore[Giảm điểm tin cậy / Tự động gỡ ghim nếu đủ 3 người báo đã hết]
    VerifyDecision -- Không chạm sau 5 giây --> TimeoutDismiss[Tự động đóng thanh xác nhận, không làm phiền người lái]
    
    IncreaseScore --> CheckArrived{Đã đến điểm đích chưa?}
    DecreaseScore --> CheckArrived
    TimeoutDismiss --> CheckArrived
    
    CheckArrived -- Chưa đến --> ActiveGPS
    CheckArrived -- Đã đến đích --> EndTrip([Kết thúc dẫn đường & Chuyển sang màn hình Tổng kết chuyến đi])
```

---

## 12.2. Flow 2: Luồng Báo cáo Chướng ngại vật An toàn (1-Tap Quick Flag & Cảm biến Gia tốc Thụ động)
*Liên kết trực tiếp với User Stories: **US04, US05, US07***

```mermaid
flowchart TD
    Start([Đang trong chế độ Dẫn đường]) --> DetectionSource{Nguồn phát hiện chướng ngại vật mới?}
    
    %% Nhánh A: Người dùng chủ động bấm Quick-Tap 1 chạm
    DetectionSource -- 1. Chủ động: Người dùng nhìn thấy ổ gà / điểm ngập --> TapFAB[Người dùng chạm 1 lần vào Nút nổi lớn 'Ghim Nguy Hiểm' trên màn hình]
    TapFAB --> LockGPS[Hệ thống lập tức khóa tọa độ GPS tại thời điểm chạm & Phát rung phản hồi]
    LockGPS --> ShowBigIcons[Hiện 3 nút biểu tượng cực lớn trong 4 giây: Ổ GÀ | NGẬP NƯỚC | RÀO CHẮN]
    
    ShowBigIcons --> CategoryChoice{Người dùng có chạm chọn loại trong 4 giây?}
    CategoryChoice -- Có chọn loại --> TagSpecific[Gán nhãn loại nguy hiểm tương ứng cho tọa độ vừa khóa]
    CategoryChoice -- Không chọn sau 4 giây --> TagDefault[Tự động gán nhãn 'Cảnh báo mặt đường chung' & Thu gọn menu ngay lập tức]
    
    TagSpecific --> CheckConnectivity{Kiểm tra kết nối mạng Internet?}
    TagDefault --> CheckConnectivity
    
    CheckConnectivity -- Có mạng 4G --> PushRealtime[Gửi bản tin Hazard lên Server & Hiển thị ghim trên bản đồ]
    CheckConnectivity -- Mất mạng --> SaveOfflineQueue[Lưu vào hàng đợi SQLite Local Queue, tự động đồng bộ ngầm khi có mạng lại]
    
    %% Nhánh B: Cảm biến gia tốc tự động phát hiện
    DetectionSource -- 2. Thụ động: Xe sụp ổ gà / Dằn xóc mạnh --> ReadSensor[Cảm biến Accelerometer ghi nhận xung lực trục Z vượt ngưỡng > 2.5g]
    ReadSensor --> FilterNoise{Kiểm tra điều kiện lọc nhiễu: Vận tốc GPS > 15 km/h & Điện thoại cố định góc nghiêng?}
    
    FilterNoise -- Không thỏa mãn --> DiscardSignal[Bỏ qua tín hiệu nhiễu - Không lưu]
    DiscardSignal --> Start
    
    FilterNoise -- Thỏa mãn --> LogCandidate[Âm thầm lưu tọa độ 'Điểm nghi vấn ổ gà' vào bộ nhớ tạm - KHÔNG bật thông báo làm phiền lúc đang lái]
    
    %% Hậu kỳ sau khi kết thúc chuyến đi
    PushRealtime --> TripFinished[Người dùng đến đích & Dừng xe an toàn]
    SaveOfflineQueue --> TripFinished
    LogCandidate --> TripFinished
    
    TripFinished --> ShowPostRideSummary[Màn hình Post-Ride Review: Hiển thị danh sách các điểm đã Ghim 1-chạm hoặc Cảm biến tự bắt dọc đường]
    ShowPostRideSummary --> PostRideAction{Người dùng muốn xác nhận điểm cảm biến / bổ sung ảnh?}
    
    PostRideAction -- Bấm Xác nhận / Bổ sung chi tiết --> PublishVerified[Đồng bộ dữ liệu đã xác thực lên Bản đồ Cộng đồng StreetEye]
    PostRideAction -- Bấm Bỏ qua / Đóng ứng dụng --> KeepBasicPin[Lưu giữ các điểm Quick-Tap cơ bản & Hủy các điểm cảm biến chưa xác nhận]
    
    PublishVerified --> EndFlow([Hoàn tất quy trình đóng góp dữ liệu an toàn])
    KeepBasicPin --> EndFlow
```

---
<--- [11. User Stories](11-User-Stories) | [Home](Home) | [13. Project Plan & Traceability](13-Project-Plan-and-Traceability) --->