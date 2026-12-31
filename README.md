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
- Đồng hồ giờ–phút–giây nổi bật ngay màn mở đầu, cùng bộ đếm nhỏ ở cuối mọi màn, đếm đến 00:00 ngày 01/01/2027 theo múi giờ Việt Nam. Khi chuyển sang năm 2027, đồng hồ hiển thị 00:00:00 và chúc mừng tự động.
- Đếm ngược 5 giây và pháo hoa hạt 3D với chiếu phối cảnh, quỹ đạo vật lý, màu sắc và hình trái tim.
- Năm lời chúc, hộp quà, thư riêng và màn pháo hoa kết thúc.
- Ba tấm thẻ thông điệp may mắn để lựa chọn, tiếp nối bằng màn pháo hoa cuối.
- Tạo thiệp PNG 1080 × 1440, hỗ trợ chia sẻ qua thiết bị hoặc tải xuống.
- Có chế độ giảm chuyển động theo thiết lập hệ thống.
- Font Playfair Display (SIL Open Font License) được lưu cùng website, gồm bản thường và nghiêng có hỗ trợ đầy đủ dấu tiếng Việt. Xem giấy phép tại `fonts/OFL-PlayfairDisplay.txt`.
- Pháo hoa tối ưu điện thoại: giới hạn độ phân giải, vẽ hạt theo nhóm, tự động điều chỉnh chất lượng khi khung hình chậm, dừng vòng lặp ở màn hình tĩnh và khi chuyển tab. Các màn chúc năm mới và kết thúc tự động bắn pháo hoa liên tục cho đến khi người dùng chuyển màn.
- Tiếng pháo nổ và tiếng lách tách đồng bộ từng vụ nổ được tổng hợp một lần với Web Audio, không cần tải thêm tệp. Bật/tắt tiếng pháo trong hộp Âm thanh.
