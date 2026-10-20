# 12. Sơ đồ Luồng Tương tác Cốt lõi

Nhóm xây dựng 2 sơ đồ luồng người dùng đại diện cho giá trị cốt lõi của MVP **StreetEye**, thể hiện điểm bắt đầu, hành động chính, nút quyết định, nhánh ngoại lệ và kết quả đầu ra.

---

## 12.1. Flow 1: Dẫn đường, Cảnh báo Âm thanh & Xác thực
*Liên kết với User Stories: **US01, US02, US03, US06, US07***

```mermaid
flowchart LR
    S(["Nhập điểm đến<br/>Tải lộ trình + cache<br/>(tùy chọn: xem ảnh khi dừng xe)"]) --> N["Đi + theo dõi GPS"]
    N --> D{"≤ 100m tới<br/>điểm sự kiện?"}
    D -- "Chưa" --> N
    D -- "Ngã rẽ phức tạp" --> T["Đọc mốc + thẻ ảnh nhỏ<br/>(qua ngã rẽ tự ẩn)"] --> A
    D -- "Ổ gà / Ngập / Rào" --> V{"Tốc độ<br/>> 10 km/h?"}
    V -- "Nhanh" --> W["TTS + icon đỏ"]
    V -- "Chậm / dừng" --> X["TTS + ảnh nhỏ"]
    W --> C{"Hỏi xác nhận<br/>5 giây"}
    X --> C
    C -- "Vẫn còn: tăng tin cậy" --> A{"Đến<br/>đích?"}
    C -- "Đã hết: giảm điểm, ẩn" --> A
    C -- "Hết 5s: tự đóng" --> A
    A -- "Chưa" --> N
    A -- "Rồi" --> E(["Kết thúc chuyến đi"])
```

---

## 12.2. Flow 2: Báo cáo Chướng ngại vật (1 Chạm & Cảm biến Tự động)
*Liên kết với User Stories: **US04, US05, US07***

```mermaid
flowchart LR
    S(["Đang dẫn đường"]) --> Q{"Nguồn<br/>phát hiện?"}
    Q -- "Người dùng bấm" --> P["Chạm Ghim Nguy Hiểm<br/>Chọn loại trong 4s<br/>(quá hạn: nhãn mặc định)"]
    P --> M{"Có mạng?"}
    M -- "Có: gửi server" --> Z
    M -- "Mất: lưu SQLite" --> Z
    Q -- "Xóc mạnh" --> G["Gia tốc kế<br/>> 2.5g"]
    G --> K{"> 15 km/h &<br/>máy cố định?"}
    K -- "Sai: bỏ qua nhiễu" --> I(["Bỏ qua"])
    K -- "Đúng: lưu ngầm tọa độ" --> Z
    Z["Dừng xe,<br/>kết thúc chuyến"] --> R{"Xác nhận điểm<br/>cảm biến / thêm ảnh?"}
    R -- "Xác nhận: lên bản đồ cộng đồng" --> E(["Hoàn tất đóng góp"])
    R -- "Bỏ qua: xóa điểm cảm biến" --> E
```

---
<--- [11. User Stories](11-User-Stories) | [Home](Home) | [13. Project Plan & Traceability](13-Project-Plan-and-Traceability) ---></document_content>