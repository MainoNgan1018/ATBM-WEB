Ở level 5 có:

`$_FILES["file"]["type"]` : là trường do trình duyệt/clienr tự gửi lên trong header `Content-Type` của multipart req.

<img width="2160" height="1640" alt="image" src="https://github.com/user-attachments/assets/fb4b39d3-4c6a-4b47-9a12-ff01877191a7" />

Server không đọc nội dung của file và nó chỉ tin vào chuỗi `image/jpeg, image/png, image/gif` mà client khai báo.

Vì vậy có thể dùng Burp Suite để sửa `Content-Type` của file upload từ `application/x-php` (hoặc text/plain) thành `image/jpeg`, dù file thực tế là mã PHP.

## B1: Bật Intercept (chặn req)

Vào tab `Proxy` -> `Open Browser` -> dán url vào trình duyệt tích hợp sẵn của Burp -> Up file `at.php` lên -> Upload -> submit

<img width="3015" height="1947" alt="image" src="https://github.com/user-attachments/assets/01076b19-9de7-4fbb-8d27-55922fc511f3" />

## B2: Upload và bắt req

Lúc này, Burp sẽ chặn request lại (vì Intercept đang on). Ta quay lại cửa sổ Burp, tab `Proxy` → `Intercept`. Ta sẽ thấy toàn bộ nội dung request hiện lên

Tìm đúng dòng Content-Type: application/x-php nằm ngay dưới dòng filename="shell.php".

<img width="525" height="155" alt="image" src="https://github.com/user-attachments/assets/804492a4-5064-4d70-a005-180eb831dcfb" />

Sửa thành:
```bash
Content-Type: image/jpeg
```

Bấm nút Forward ở góc trên bên trái để gửi request đã sửa đi tiếp.

## B3: Thực thi lệnh

Upload thành công thì tắt Intercept đi và làm như bình thường

<img width="1022" height="342" alt="image" src="https://github.com/user-attachments/assets/05393355-d857-4844-8269-935d0b564a2c" />

<img width="1030" height="377" alt="image" src="https://github.com/user-attachments/assets/4addb944-0627-418e-9fae-2ec1c8a339af" />

<img width="817" height="340" alt="image" src="https://github.com/user-attachments/assets/0e9f8301-519e-44d1-afd1-eb22d67eb207" />
