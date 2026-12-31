# Gửi Bảo Thu · 2027

Website chúc mừng năm mới cá nhân hóa cho Nguyễn Thị Bảo Thu. Không cần cài thư viện hay build.

## Chạy trên máy

Mở `index.html` bằng trình duyệt, hoặc chạy một máy chủ static tại thư mục dự án.

## Nhạc nền

Đặt tệp MP3 do người gửi cung cấp tại `music.mp3`, cùng thư mục với `index.html`. Khi đó nhạc tự phát sau khi người nhận mở món quà, tuân thủ chính sách autoplay của trình duyệt.

Nếu chưa có tệp, website vẫn hoạt động không có nhạc. Nút **Nhạc nền** cho phép chọn MP3 từ máy chỉ cho phiên đang mở.

## Vercel

Import repository `ITduow/2027_NTBT` vào Vercel, chọn framework preset **Other**, giữ root directory ở gốc repository và không đặt lệnh build. Triển khai production từ nhánh main.

## Trải nghiệm

- Phong thư và giao diện đêm giao thừa thân thiện với điện thoại.
- Đồng hồ đếm ngược đến 00:00 ngày 01/01/2027 theo múi giờ Việt Nam.
- Đếm ngược 5 giây và pháo hoa hạt 3D với chiếu phối cảnh, quỹ đạo vật lý, màu sắc và hình trái tim.
- Năm lời chúc, hộp quà, thư riêng và màn pháo hoa kết thúc.
- Ba tấm thẻ thông điệp may mắn để lựa chọn, và đèn điều ước thả lên bầu trời; nội dung điều ước chỉ nằm trong phiên trình duyệt.
- Tạo thiệp PNG 1080 × 1440, hỗ trợ chia sẻ qua thiết bị hoặc tải xuống.
- Có chế độ giảm chuyển động theo thiết lập hệ thống.
- Pháo hoa tối ưu điện thoại: giới hạn độ phân giải, vẽ hạt theo nhóm, giảm chất lượng tự động khi khung hình chậm, dừng vòng lặp ở màn hình tĩnh và khi chuyển tab. Có nút Hiệu ứng nhẹ để bật thủ công.
