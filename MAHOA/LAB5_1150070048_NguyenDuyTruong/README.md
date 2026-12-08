# Lab 5: Hàm băm – Chứng chỉ số – BCrypt

## 1. Họ và tên
Nguyễn Duy Trường

## 2. MSSV
1150070048

## 3. Tên Lab
Hàm băm (MD5, SHA-1/256/512), toàn vẹn tệp tin, chứng chỉ X.509 (SHA256withRSA), BCrypt và SQL Server.

## 4. Phiên bản môi trường thực hành
- OS: Windows 11 64-bit.
- Java & Tools: OpenJDK 21.0.13 LTS, Maven 3.9.9, VS Code, BouncyCastle 1.78.1, jBCrypt 0.4, mssql-jdbc 12.8.1.jre11.
- CSDL: Microsoft SQL Server 2025 (17.00.1000) và SSMS.

## 5. Cách dựng môi trường
- Bước 1: Mở SSMS (Windows Authentication), chạy 01_TAO_CSDL.sql và 02_TAO_TAI_KHOAN.sql (hoặc Database.sql) trong thư mục SQL để tạo DB LAB5_HamBam và tài khoản lab5_user (cổng TCP 14333).
- Bước 2: Mở thư mục LAB5_HamBam trong VS Code, chạy mvn clean compile để nạp đủ thư viện Maven.
- Bước 3: Chạy frm_Menu → Kết nối SQL Server → Test Connection → thực hành 5.1 – 5.5 và Xem lịch sử băm.

## 6. Các tình huống thực hành

| STT | Kịch bản | Nội dung |
|---|---|---|
| 1 | SQL Server & frm_KetNoiSQL | Tạo CSDL LAB5_HamBam (3 bảng), tài khoản lab5_user và kết nối cổng 14333. |
| 2 | 5.1 MD5 & 5.2 SHA | Băm "abc", "abd", chuỗi rỗng và tiếng Việt UTF-8; đối chiếu giá trị chuẩn. |
| 3 | 5.3 File Hash (SHA-256) | Băm hopdong.txt, lưu .sha256, kiểm tra MATCH/MISMATCH và đối chiếu certutil. |
| 4 | 5.4 Chứng chỉ X.509 | Tạo chứng chỉ tự ký RSA 2048 + SHA256withRSA, kiểm tra .crt trên Windows & certutil -dump. |
| 5 | 5.5 BCrypt & SQL | Băm cost 12 khác salt, Verify đúng/sai, kiểm tra <8 ký tự, Register/Login SQL. |
| 6 | frm_Menu & frm_LichSu | Tích hợp 7 chức năng, xem lịch sử trên frm_LichSu và kiểm tra 03_KIEM_TRA.sql. |

## 7. Kết quả PASS/FAIL

| Hạng mục | Kết quả | Đánh giá |
|---|---|---|
| MD5 & SHA-1/256/512 | Khớp 100% giá trị chuẩn, có hiệu ứng tuyết lở, hỗ trợ UTF-8. | PASS |
| Toàn vẹn tệp SHA-256 | Nhận diện đúng MATCH/MISMATCH, khớp certutil -hashfile. | PASS |
| Chứng chỉ X.509 | Xuất PEM/CRT hợp lệ, certutil -dump khớp chữ ký, bắt lỗi trống CN. | PASS |
| BCrypt & SQL Server | Khác salt mỗi lần băm, lưu chuẩn $2a$12$..., đăng nhập đúng/sai chuẩn xác. | PASS |
| Menu & Lịch sử SQL | Đủ dữ liệu 3 bảng HashHistory (5 dòng), PasswordUsers (1), CertificateHistory (1). | PASS |

## 8. Lỗi gặp phải và cách khắc phục

| Lỗi | Cách khắc phục |
|---|---|
| Thiếu Maven CLI và pom.xml nên chưa tải bcpkix, jbcrypt. | Cài Maven 3.9.9, tạo pom.xml ở gốc LAB5_HamBam và chạy mvn clean compile. |
| Ô Port trên frm_KetNoiSQL bị co nhỏ khi đổi trạng thái HTML. | Thêm setMinimumSize(...) cho các điều khiển cố định trong GridBagLayout. |
| Kiểm thử MD5 chuỗi rỗng gõ nhầm dấu "". | Xóa trống hoàn toàn ô Plaintext rồi bấm MD5 Hash. |
