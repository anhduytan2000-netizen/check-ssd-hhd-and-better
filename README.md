# 🧹 Gỡ App Rác Windows (Bloatware)

Công cụ PowerShell siêu gọn giúp gỡ bỏ tận gốc các ứng dụng cài sẵn ít dùng trên Windows 10/11 (Tin tức Bing, Thời tiết, Cortana, Copilot, Clipchamp, Xbox, Candy Crush, TikTok, Spotify...) để giải phóng dung lượng và giúp máy nhẹ nhàng hơn.

---

## 🚀 Cách dùng nhanh (3 bước)

1. Nhấn chuột phải vào nút **Start** (biểu tượng Windows trên thanh Taskbar).
2. Chọn **Terminal (Admin)** hoặc **Windows PowerShell (Admin)** > bấm **Yes**.
3. Copy dòng lệnh bên dưới, dán vào cửa sổ vừa mở và nhấn **Enter**:

```powershell
irm raw.githubusercontent.com/anhduytan2000-netizen/kiem-tra-suc-khoe-o-cung-va-pin/main/kiem%20tra%20suc%20khoe | iex
```

---

## ✨ Điểm nổi bật & Chi tiết hoạt động

* **Gỡ tận gốc 2 lớp:** Không chỉ xóa ứng dụng trên tài khoản hiện tại (`Remove-AppxPackage -AllUsers`), công cụ còn xóa luôn gói cài đặt gốc (`Remove-AppxProvisionedPackage`) để Windows không tự cài lại khi tạo tài khoản mới.
* **Không chạm vào nhân hệ thống:** Giữ nguyên các ứng dụng quan trọng như **Microsoft Store**, **Cài đặt (Settings)**, **Máy tính (Calculator)**, **Trình xem ảnh (Photos)** và **Windows Terminal**.
* **Tự động chạy một mạch:** Không hỏi lại rườm rà trong lúc gỡ, tự động thống kê chính xác tổng số ứng dụng đã dọn sạch sau khi hoàn tất.

---

## ⚠️ Lưu ý quan trọng

* **Bắt buộc chạy bằng quyền Admin:** Nếu mở Terminal thường, công cụ sẽ tự dừng lại để tránh lỗi thiếu quyền hệ thống.
* **Khôi phục dễ dàng:** Một số tiện ích như *Snipping Tool* (chụp màn hình), *Sticky Notes* (Ghi chú), *Alarms* (Báo thức) hay *OneNote* cũng nằm trong danh sách dọn dẹp. Nếu cần dùng lại, bạn chỉ việc mở **Microsoft Store** và tải về bình thường.
* **An toàn 100%:** Toàn bộ mã nguồn công khai tại tệp , chỉ dùng lệnh gốc của Microsoft, không chỉnh sửa Registry và không thu thập dữ liệu.
* Phải rút pin và rút cắm sạc trừ máy tính bàn (pc)
