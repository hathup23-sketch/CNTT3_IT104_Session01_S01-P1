# 1. Bảng phân tích ba địa chỉ

| Địa chỉ | Ai mở được | Trình duyệt hiện gì | Vì sao |
| :---: | :---: | :---: | :---: |
| A | Chỉ máy có tệp ở đúng đường dẫn đó | Hiện trang web: "Đăng ký phòng tự học" | Chỉ máy có tệp tại đường dẫn đó mở được · hiện trang "Đăng ký phòng tự học" · đọc trực tiếp từ bộ nhớ/ổ cứng của máy đang mở, không đi qua mạng hay máy chủ. |
| B | Bất kỳ ai có kết nối mạng | Hiện trang web: "Đăng ký phòng tự học" | Ai có kết nối mạng cũng mở được · hiện trang "Đăng ký phòng tự học" · dùng https:// gọi tới máy chủ kytucxa.example theo đúng đường dẫn /phong-tu-hoc/index.html và nhận trang web. |
| C | Bất kỳ ai có kết nối mạng | Hiện trang thông báo lỗi | Ai có kết nối mạng cũng mở được · hiện trang báo lỗi, mã trạng thái máy chủ trả về là 404 · nối được máy chủ kytucxa.example nhưng tên tệp gõ thiếu e (indx.html thay vì index.html) nên không tìm thấy tài nguyên. |

# 2. Tách địa chỉ thành 3 phần

<https://kytucxa.example/phong-tu-hoc/index.html>

- https:// -> giao thức truyền dữ liệu bảo mật qua mạng
- kytucxa.example -> tên miền dùng để tra ra địa chỉ IP của máy chủ.
- /phong-tu-hoc/index.html -> đường dẫn thư mục và tên tệp cần lấy trên máy chủ.
# 3. Thông báo lỗi

`ERR_FILE_NOT_FOUND_404`

# 4. Lựa chọn địa chỉ dán lên bảng tin

- Địa chỉ B: <https://kytucxa.example/phong-tu-hoc/index.html>
- Giải thích: Đây là địa chỉ duy nhất trỏ đúng tới tệp trang web đã được lưu trữ trên máy chủ công cộng với tên tệp chính xác, giúp mọi sinh viên trong ký túc xá đều có thể truy cập từ thiết bị cá nhân qua Internet,mọi người có thể truy cập từ thiết bị của mình qua mạng thay vì phụ thuộc vào tệp trên một máy riêng.
