# 🔋 Kiểm Tra Sức Khỏe Pin & Ổ Cứng Windows

Công cụ dòng lệnh PowerShell siêu nhẹ, chạy trực tiếp không cần cài đặt phần mềm, giúp đo chính xác độ chai pin laptop, số lần sạc, nhiệt độ và tuổi thọ còn lại của ổ cứng SSD/HDD.

---

## 🚀 Hướng dẫn sử dụng (3 bước)

1. **Chuẩn bị (với Laptop):** Rút dây sạc ra khỏi máy và đảm bảo pin đang gắn bên trong máy *(nếu dùng máy tính bàn PC thì bỏ qua bước này)*.
2. **Mở Terminal quyền quản trị:**
   * Nhấn chuột phải vào nút **Start** (biểu tượng Windows trên thanh Taskbar).
   * Chọn **Terminal (Admin)** hoặc **Windows PowerShell (Admin)** > bấm **Yes**.
3. **Chạy lệnh kiểm tra:** Copy dòng lệnh bên dưới, dán vào cửa sổ vừa mở và nhấn **Enter**:

```powershell
irm raw.githubusercontent.com/anhduytan2000-netizen/kiem-tra-suc-khoe-o-cung-va-pin/main/kiem%20tra%20suc%20khoe | iex
```

---

## 🔍 Chi tiết những gì công cụ kiểm tra

### 1. Thông tin Pin (Dành cho Laptop)
* **Dung lượng thiết kế (`DesignedCapacity`):** Mức dung lượng gốc của pin khi mới xuất xưởng (mWh).
* **Dung lượng thực tế (`FullChargedCapacity`):** Mức dung lượng tối đa pin có thể nạp đầy ở thời điểm hiện tại.
* **Tỷ lệ sức khỏe & Độ chai:** Tự động tính toán phần trăm pin còn lại (`Thực tế / Thiết kế * 100`) và hiển thị màu trực quan:
  * 🟢 **Xanh lá (≥ 80%):** Pin tốt, hoạt động ổn định.
  * 🟡 **Vàng (60% – 79%):** Pin trung bình, đã có dấu hiệu hao mòn.
  * 🔴 **Đỏ (< 60%):** Pin yếu / chai nhiều, nên cân nhắc thay mới.
* **Số lần sạc (`Cycle Count`) & Trạng thái nguồn:** Đếm tổng số chu kỳ sạc-xả và báo trạng thái hiện tại (Đang dùng pin, Đang sạc, hoặc Đã ngắt sạc).

### 2. Thông tin Ổ cứng (SSD / HDD)
* **Nhận diện phần cứng:** Hiển thị tên ổ cứng, chuẩn kết nối (NVMe, SATA, USB...) và dung lượng thực tế.
* **Nhiệt độ & Thời gian hoạt động:** Đo nhiệt độ hiện tại (°C) và tổng số giờ ổ cứng đã bật sáng (`PowerOnHours`).
* **Tuổi thọ & Sức khỏe S.M.A.R.T:** Đọc mức độ hao mòn của chip nhớ SSD (`Wear`) và tình trạng tổng thể (`Healthy` - Khỏe mạnh, `Warning` - Cảnh báo, hoặc lỗi phần cứng).

---

## ⚠️ Các lưu ý quan trọng

* **Rút sạc và gắn pin trước khi đo:** Khi cắm sạc (đặc biệt lúc pin đầy hoặc bật tính năng giới hạn sạc 80%), mạch quản lý pin thường giữ nguyên mức điện áp khiến Windows chưa cập nhật ngay dung lượng thực tế. Rút sạc khoảng 1–2 phút trước khi chạy lệnh sẽ cho ra kết quả chuẩn nhất(trừ máy tính bàn(pc))
* **Nên chạy bằng quyền Administrator:** Nếu mở PowerShell quyền thường, Windows vẫn cho xem thông tin Pin nhưng sẽ **ẩn mất Nhiệt độ, Tuổi thọ (%) và Số giờ chạy của ổ cứng** vì lý do bảo vệ phần cứng.
* **Số lần sạc phụ thuộc vào hãng laptop:** Một số dòng laptop (như Dell, HP, Lenovo đời cũ) khóa bộ đếm chu kỳ sạc trong chip pin nên kết quả sẽ báo *"Hãng không hỗ trợ đếm"* — đây là đặc điểm bình thường của phần cứng chứ không phải lỗi.
* **Tuổi thọ (%) trên ổ cứng cũ:** Các ổ SSD NVMe đời mới luôn hiển thị đầy đủ % tuổi thọ còn lại, nhưng một số ổ SSD SATA giá rẻ hoặc ổ cứng cơ (HDD) không xuất chỉ số này nên dòng tuổi thọ sẽ tự động ẩn đi.
* **An toàn & Minh bạch 100%:** Toàn bộ mã nguồn công khai tại tệp [`kiem tra suc khoe`](https://github.com), chỉ đọc thông số phần cứng có sẵn của Windows, không chỉnh sửa hệ thống và không gửi dữ liệu ra ngoài.
