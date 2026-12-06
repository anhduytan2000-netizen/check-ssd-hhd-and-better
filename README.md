
🚀 Hướng dẫn sử dụng công cụ Gỡ App Rác (3 bước)

1. Mở cửa sổ dòng lệnh quyền quản trị:
	• Nhấn chuột phải vào nút Start (biểu tượng Windows trên thanh Taskbar).
	• Chọn Terminal (Admin) hoặc Windows PowerShell (Admin) > bấm Yes khi có thông báo xác nhận.
2. Dán lệnh chạy trực tiếp: Copy nguyên văn dòng lệnh bên dưới, dán vào cửa sổ vừa mở và nhấn Enter:powershell
irm "https://raw.githubusercontent.com/anhduytan2000-netizen/xo-bloatware-/main/apprac" | iex
Hãy thận trọng khi sử dụng mã.
(Hoặc dùng bản rút gọn siêu nhanh: irm raw.githubusercontent.com/anhduytan2000-netizen/xo-bloatware-/main/apprac | iex)
3. Chờ hoàn tất: Công cụ sẽ tự động quét và gỡ bỏ toàn bộ ứng dụng thừa cho đến khi hiện thông báo màu xanh lá "Đã gỡ X ứng dụng" (hoặc "Máy đã sạch!").

🔍 Chi tiết những gì công cụ này thực hiện

• Xóa tận gốc cho mọi tài khoản: Sử dụng đồng thời hai lệnh chuẩn của Windows là Remove-AppxPackage -AllUsers (gỡ trên các tài khoản hiện có) và Remove-AppxProvisionedPackage (xóa gói cài đặt gốc để Windows không tự cài lại khi cập nhật hoặc tạo tài khoản mới).
• Danh sách ứng dụng được dọn sạch: Tự động loại bỏ hơn 45 nhóm ứng dụng ít dùng hoặc quảng cáo cài sẵn như Tin tức/Thời tiết Bing, Cortana, Copilot, Clipchamp, Teams, Xbox/Gaming Bar, Candy Crush, TikTok, Spotify, Netflix, Facebook, McAfee....
• Giữ nguyên thành phần cốt lõi của Windows: Tuyệt đối không chạm vào Microsoft Store, Cài đặt (Settings), Máy tính (Calculator), Trình xem ảnh (Photos) hay Windows Terminal, đảm bảo hệ điều hành luôn ổn định.

⚠️ Các lưu ý quan trọng cần biết

• Bắt buộc chạy bằng quyền Administrator: Nếu mở Terminal thường, công cụ sẽ tự dừng lại và nhắc màu đỏ "Hãy mở PowerShell bằng quyền Administrator rồi chạy lại!" để tránh lỗi thiếu quyền gỡ ứng dụng hệ thống.
• Một số tiện ích phổ thông cũng nằm trong danh sách gỡ: Công cụ sẽ gỡ luôn cả Snipping Tool (chụp màn hình Win + Shift + S), Sticky Notes (Ghi chú), Alarms & Clock (Báo thức), Sound Recorder (Ghi âm) và OneNote. Nếu cần dùng lại bất kỳ ứng dụng nào trong số này, bạn chỉ cần mở Microsoft Store, gõ tên và bấm cài đặt lại bình thường.
• An toàn & Minh bạch 100%: Toàn bộ mã nguồn công khai trên GitHub, chỉ dùng lệnh gỡ ứng dụng mặc định của Microsoft, không chỉnh sửa Registry và không thu thập bất kỳ dữ liệu nào của máy.
Bạn có muốn mình tổng hợp tất cả 4 công cụ của bạn (Kiểm tra bản quyền, Dọn rác, Xóa bloatware, Kiểm tra sức khỏe Pin & Ổ cứng) vào một trang hướng dẫn chung hoặc tạo Menu chọn phím 1–4 để chạy bằng một lệnh duy nhất không?
