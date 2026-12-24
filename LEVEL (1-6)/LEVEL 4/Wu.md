Level 4 thì web đã chặn hết các định dạng file thực thi php trong file cấu hình Apache có sẵn trong các Docker image PHP

<img width="867" height="612" alt="image" src="https://github.com/user-attachments/assets/b6da0f18-75ac-49b5-942c-4d0b4fc44aa1" />

Ta sẽ nghĩ đến chuyện sửa file cấu hình `.htaccess`, thì toi không biết là tạo file mới hay là ghi đè luôn vào file `.htaccess` có sẵn rồi khởi động lại web. Nên ta thử cách sửa trực tiếp trước:

Đầu tiên thêm câu lệnh này vào:

```bash
AddType application/x-httpd-php .jpg
```

Ý nghĩa: tải lên một shell PHP với đuôi `.jpg` để nó vượt qua blacklist


Nếu AddType không ăn do thứ tự ưu tiên của `docker-php.conf` thì ta thử với dùng `SetHandler`:

```bash
<FilesMatch "\.jpg$">
    SetHandler application/x-httpd-php
</FilesMatch>
```

Nhưng để có hiệu lực thì Apache được cấu hình `AllowOverride` cho phép : 

```
<Directory /var/www/html>
    AllowOverride All
</Directory>
```

Nên ta sẽ kiểm tra:

<img width="1782" height="635" alt="Screenshot 2026-12-25 021320" src="https://github.com/user-attachments/assets/813379ff-cce5-40ad-8c7a-9fa12888a1e6" />

<img width="1742" height="397" alt="image" src="https://github.com/user-attachments/assets/07c7f905-ddbc-449c-b692-9fe17ddc1b04" />

AllowOverride All ở `<Directory /var/www/>` - áp dụng cho toàn bộ cây thư mục con bên trong `/var/www/`, bao gồm cả `/var/www/html/` và `/var/www/html/upload/....`
Nó giống như phân quyền thư mục cha tự động kế thừa xuống con.

Sau khi thử cả 2 code trên, toi upload file đã chuyển sang đuôi `.jpg` nhưng vẫn hiện file tĩnh, có thể là do `.htaccess` chưa được đọc hoặc gì đó và lý do là toi chỉ tắt rồi bấm run lại chứ chưa build lại để cập nhật
---------------------------
***Phân tích kĩ hơn*** :

```bash
WORKDIR /var/www/html/
COPY ./src .
```

Nghĩa là thư mục `level4/src/upload` trên máy được copy vào `/var/www/html/upload`

Nhưng trong `index.php`

```bash
$_SESSION['dir'] = 'upload/' . session_id();
```

File ta up lên như at.jpg nằm ở `/var/www/html/upload/e7dee7f6223.../at.jpg`.

Trong khi file .htaccess mà toi sửa ở tên lại nằm ở `/var/www/html/upload/.htaccess` (thư mục cha) và nó có thể kế thừa xuống thư mục con.

Ở `docker-php.conf`:

```bash
<LocationMatch ^/upload/$>
    Order deny,allow
    Deny from all
</LocationMatch>
```

<LocationMatch ^/upload/$> chặn không cho truy cập thư mục gốc /upload/ (nhưng không chặn thư mục con /upload/e7dee.../). 

## Cách 1: Tạo 1 file .htaccess bên ngoài và đưa nó vào thư mục con

Không cần quan tâm nó ở chỗ nào và nó không liên quan đến thực thi php

```bash
<FilesMatch "\.phngan$">
    SetHandler application/x-httpd-php
</FilesMatch>
```
Có thể đuôi là gì cũng được để ép PHP xử lý file `.jpg`

Upload file này lên trên web:
* Khi upload, .htaccess lên, index.php sẽ kiểm tra và vì nó không trong blacklist nên up thành công
* File sẽ được lưu vào /var/www/html/upload/<session_id>/.htaccess (cùng thư mục với file at.phngan ta sẽ upload sau đó).

Sau đó làm như bình thường

## Cách 2: Sửa trực tiếp file .htaccess và build lại (vì mik được cho source :<)

Build lại Docker để test cho chắc

Nếu container cũ đang chạy, tắt và xóa trước:
```bash
docker ps
docker stop <container_id>
docker rm <container_id>
```

```bash
docker build -t level4:latest .
docker run -d -p 8084:80 --name level4_new level4:latest
```
Ta upload file at.jpg lên và đã thành công
<img width="2650" height="962" alt="image" src="https://github.com/user-attachments/assets/b82e1b65-1892-4f2b-b84a-e5e46c0fe3b2" />
<img width="2067" height="707" alt="image" src="https://github.com/user-attachments/assets/2124e8fc-ec9b-4225-8834-9cc68dce617a" />


















