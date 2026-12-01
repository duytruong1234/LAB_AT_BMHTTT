# Lab 4: Trao đổi khóa Diffie–Hellman và TCP Socket

## 1. Họ và tên

Nguyễn Duy Trường

## 2. MSSV

1150070048

## 3. Tên Lab

Trao đổi khóa Diffie–Hellman, truyền thông TCP Socket mã hóa AES-GCM và lưu lịch sử sự kiện trên SQL Server.

## 4. Phiên bản môi trường thực hành

- Hệ điều hành: Windows 11 64-bit.
- Ngôn ngữ và công cụ: OpenJDK 21.0.13 LTS, Maven, Visual Studio Code, thư viện mssql-jdbc 12.8.1.jre11.
- Hệ quản trị cơ sở dữ liệu: Microsoft SQL Server 2025 và SQL Server Management Studio.

## 5. Cách dựng môi trường

Triển khai dự án Java Maven giao diện Swing kết hợp TCP Socket và Microsoft SQL Server để trao đổi khóa Diffie–Hellman, mã hóa DES/AES-GCM và lưu lịch sử sự kiện thao tác.

Cấu hình chi tiết hệ thống theo bảng:

| Thành phần | Giá trị thiết lập | Vai trò |
|---|---|---|
| Dự án Java | LAB4_DHSocket | Chứa pom.xml, 17 lớp Java trong package week_04 và thư mục khóa data_lab4 |
| Kênh Socket | 127.0.0.1:12345 | Trao đổi khóa Diffie–Hellman và gửi bản tin mã hóa AES-GCM |
| Giao thức CSDL | TCP/IP cổng 14333 | Kết nối cố định giữa ứng dụng Java và SQL Server |
| Cơ sở dữ liệu | LAB4_DHSocket | Lưu trữ bảng dbo.EventHistory ghi nhận lịch sử sự kiện |
| Tài khoản kết nối | lab4_user | Chỉ cấp quyền SELECT và INSERT trên bảng dbo.EventHistory |

Hướng dẫn chạy chương trình:
- Bước 1: Mở SSMS bằng Windows Authentication, chạy 01_Tao_CSDL.sql và 02_Tao_User_SQL.sql (hoặc Database.sql) trong thư mục SQL.
- Bước 2: Mở thư mục LAB4_DHSocket trong Visual Studio Code và cập nhật Maven để tải mssql-jdbc.
- Bước 3: Chạy frm_Menu, vào Kết nối SQL Server nhập mật khẩu để kết nối rồi mở các bài 4.1, 4.2 và Xem lịch sử.

## 6. Các tình huống thực hành

| Tình huống | Tên kịch bản | Nội dung thực hiện |
|---|---|---|
| 1 | Khởi tạo CSDL và frm_KetNoiSQL | Tạo cơ sở dữ liệu LAB4_DHSocket, bảng dbo.EventHistory, tài khoản lab4_user và kiểm tra kết nối thành công cổng 14333. |
| 2 | Bài 4.1 – Alice và Bob | Kiểm thử lỗi Bob tạo khóa trước Alice; thực hiện đủ 4 bước thu được vân tay SHA-256 978F0A3080F74721, khóa DES 674E4BE08E377634 trùng khớp và tạo đủ 4 tệp trong data_lab4. |
| 3 | Bài 4.1 – Mã hóa DESCS | Mã hóa bằng khóa Alice, giải mã bằng khóa Bob, lưu mở tệp descs_ciphertext.txt và sửa sai 1 ký tự khóa kiểm tra báo lỗi. |
| 4 | Bài 4.2 – TCP Socket CLI | Chạy socket_Server và socket_Client (vân tay AES 666B0100078FDBEF), gửi giải mã đúng 2 thông điệp và gõ exit để ngắt kết nối. |
| 5 | Bài 4.2 – TCP Socket Swing | Gửi thông điệp Unicode tiếng Việt (vân tay 6A6F0FB1A71A5619), ngắt và kết nối lại phiên mới sinh khóa mới (FF064C810A1F2C74), kiểm tra lỗi khi Server dừng. |
| 6 | Tích hợp frm_Menu và SQL Server | Chạy toàn bộ 4.1, 4.2 từ frm_Menu, kiểm tra frm_LichSu và đối chiếu bằng 03_Kiem_Tra.sql trong SSMS. |

## 7. Kết quả PASS/FAIL

| Nội dung kiểm thử | Kết quả thực tế | Đánh giá |
|---|---|---|
| Trao đổi khóa Diffie–Hellman và DESCS | Vân tay SHA-256 và khóa DES hai bên khớp 100%, mã hóa/giải mã và bắt lỗi sai khóa đúng yêu cầu. | PASS |
| TCP Socket dòng lệnh (CLI) | Vân tay AES trùng nhau, bản rõ giải mã đúng từng ký tự, Server tự chờ client mới sau khi ngắt. | PASS |
| TCP Socket giao diện Swing | Truyền đúng tiếng Việt Unicode, không treo giao diện, mỗi phiên tạo khóa AES mới và báo lỗi đúng khi Server dừng. | PASS |
| Menu chính và lịch sử SQL Server | Mở nhiều cửa sổ con ổn định, lưu và đối chiếu khớp đủ 19 bản ghi sự kiện trên SSMS. | PASS |

## 8. Lỗi gặp phải và cách khắc phục

| Lỗi gặp phải | Cách khắc phục |
|---|---|
| Dư khoảng trắng trước dòng khai báo XML đầu tệp pom.xml khiến chưa tải được mssql-jdbc. | Xóa khoảng trắng đầu dòng 1 trong pom.xml và chạy Java: Update Project trong VS Code. |
| Bấm Bob's Key Generate trước Alice báo lỗi thiếu tệp A.pub. | Thực hiện đúng thứ tự: bấm Alice's Key Generate trước để tạo p, g rồi mới tạo khóa Bob. |
| Cổng 12345 bị chiếm khi chuyển từ Socket CLI sang Socket Swing. | Dừng tiến trình socket_Server CLI trong Terminal trước khi bấm Start ở giao diện Swing. |
