Level 6 kiểm tra Mime thật của file và chỉ cho phép `image/jpeg, image/png, image/gif`.

Vì vậy đổi đuôi là không đủ vì file ảnh chứa <?php...?> sẽ bị `finfo` nhận diện là text/x-php hoặc text/plain và bị chặn (Hack detected) mà thêm file `.htaccess` để đặt nó vào thư mục con cũng không được vid nó không nằm trong whitelist nên bị chặn ngay tại bước upload.

Ta cũng không thể sử dụng BurpSuite: nó có thể sửa `Content-Type` trong req, sửa `filename` và phát lại req. Nhung trong bài này  server dùng `finfo_file($_FILES['file']['tmp_name'])` để đọc nội dung thực tế của file, không phải `$_FILES['file']['type']` do client gửi lên. Sửa Content-Type không có tác dụng với finfo. 

<img width="2342" height="1645" alt="image" src="https://github.com/user-attachments/assets/4385cf71-bebb-420a-bb4c-5264d2617497" />
