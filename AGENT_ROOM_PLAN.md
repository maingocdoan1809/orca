# Kế hoạch phát triển Orca thay cho Agent Room

## Mục tiêu bản dev đầu tiên

- Dùng Orca làm nền cho web client, host runtime và Chat UI. Thử trên fork này trước khi chuyển luồng làm việc khỏi Agent Room.
- Cho phép lưu nhiều cấu hình cho cùng một loại agent, ví dụ `Codex1`, `Codex2`, `Claude1`, `Claude2`.
- Cho phép mở URL dev từ thiết bị đã được cấp quyền và vào thẳng Orca runtime, không cần nhập mã pairing trong giao diện.

## 1. Cấu hình agent

- Rà soát cấu hình executable theo agent, bộ dò CLI, các bộ chọn agent và đường khởi chạy structured chat hiện có. Dùng lại các cơ chế này để giữ cách Orca kiểm tra phiên bản, tìm executable và báo lỗi.
- Thêm ID ổn định, tên hiển thị, loại agent và **Executable Path** cho từng cấu hình. Lưu và phân giải cấu hình trên host chạy agent. Cấu hình mặc định tiếp tục dùng thiết lập Orca hiện có.
- Cho phép mỗi cấu hình trỏ tới thư mục dữ liệu CLI riêng khi cần tách tài khoản. Chỉ hỗ trợ tùy chọn này khi adapter của provider có cơ chế phù hợp. Hai executable khác nhau có thể vẫn dùng chung tài khoản nếu dùng chung thư mục dữ liệu.
- Đưa các cấu hình vào bộ chọn khi mở workspace chat và khi tạo bot. Lưu ID cấu hình cho lần tiếp tục phiên. Nếu cấu hình đã bị xóa hoặc executable lỗi, hiển thị lý do và cho chọn lại. Không tự đổi sang tài khoản khác.
- Giữ thiết lập tài khoản và đường dẫn của Agent Room ngoài repo. Nhập cấu hình bằng giao diện sau khi bản dev chạy.

## 2. Web dev tự kết nối

- Dùng web client và RPC của Orca với một runtime dev. Chạy bằng bộ dữ liệu riêng để thử độc lập với Agent Room.
- Thêm chế độ bootstrap chỉ dành cho dev. Host hoặc gateway đã xác thực cấp quyền qua cơ chế có thể thu hồi của runtime. Web tự lấy quyền và kết nối khi mở trang. Trình duyệt vẫn đi qua kiểm tra quyền của runtime.
- Phục vụ qua loopback cho thử tại chỗ hoặc qua gateway riêng trên Tailscale cho thử từ điện thoại. Giới hạn quyền bằng danh tính đã cấp quyền. Không đưa token pairing cố định vào source, bundle, URL hoặc log. Giữ luồng pairing tiêu chuẩn của các bản build thông thường.
- Ghi lại cách chạy launcher, URL dev, cách dừng và cách thu hồi quyền truy cập.

## 3. Kiểm tra trước khi bàn giao

1. Build và chạy fork ở chế độ dev. Từ máy host và từ điện thoại nếu có đường Tailscale, mở URL và xác nhận web vào phiên mà không hỏi mã. Tải lại trang và kiểm tra reconnect. Xác nhận yêu cầu thiếu quyền bị từ chối.
2. Tạo hai cấu hình của cùng provider, kiểm tra đường dẫn có dấu cách trên Windows và đường dẫn không hợp lệ. Mở chat bằng từng cấu hình rồi kiểm tra executable thực tế và việc tiếp tục đúng phiên. Nếu đã cấp hai tài khoản thử, xác nhận hai cấu hình dùng đúng dữ liệu đăng nhập riêng.
3. Tạo hai bot dùng hai cấu hình, thêm vào Bot Group và kiểm tra gửi tin, phản hồi theo bot và cập nhật trên web.
4. Ghi rõ kết quả smoke test với CLI thật, thiết bị thực tế và các bước còn phụ thuộc tài khoản hoặc mạng.

## Sau bản dev đầu tiên

Đối chiếu các luồng Agent Room đang dùng trước khi chuyển hẳn. Ưu tiên giao việc trong phòng, checkpoint dùng chung và cơ chế giữ chỗ task/file khi nhiều agent cùng sửa một checkout. Đánh giá luồng nào dùng được Orca Orchestration, luồng nào cần port. Việc chuyển lịch sử Agent Room và điều khiển màn hình điện thoại là các hạng mục riêng.
