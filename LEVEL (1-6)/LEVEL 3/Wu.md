Đến level 3 lại cải tiến thêm:

<img width="877" height="645" alt="image" src="https://github.com/user-attachments/assets/23bd3889-d296-4607-9c38-5d20f8d0a5e7" />

Ta tập trung vào đoạn code:

```bash
$filename = $_FILES["file"]["name"];
$extension = end(explode(".", $filename));
if ($extension === "php") {
    die("Hack detected");
}
```

Đoạn này chặn người dùng upload file php:

* `explode(".", $filename)`: Cắt tên file thành một mảng dựa trên dấu chấm .

* `end(...)`: Lấy phần tử cuối cùng của mảng đó

Nhưng phép so sánh này không chuyển về chuỗi chữ thường nên các đuôi PHP, pHp, phP đều vượt qua kiểm tra vì regex không khớp, Apache sẽ không giao cho PHP xử lý mà trả về nguyên nội dung file như file tĩnh.
<img width="1555" height="572" alt="image" src="https://github.com/user-attachments/assets/2f9a18d7-0e6f-47b8-ba53-78d248c559d5" />

Với việc thêm dấu cách ở cuối đuôi file thì vẫn tạo được nhưng file tạo ra bị rỗng, file vẫn có dấu cách ở cuối nhưng khi mở ra các phầm mềm xử lý bỏ dấu cách đi nên không tìm được

<img width="1575" height="835" alt="image" src="https://github.com/user-attachments/assets/c5434cd8-9ba7-40dd-a162-4a8738620b8b" />

Kết quả server trả về 404 Not Found, nghĩa là trình duyệt đã kết nối thành công tới web server nhưng không tìm thấy, điều này là do quá trình xử lý của Apache chứ không phải do quy tắc Regex ngăn chặn.

## Cách 1: Upload file cấu hình (.htaccess)
Cách này được dùng ở LEVEL 4
## Cách 2: xem cấu hình `docker-php.conf`

File này có ý nghĩa quan trọng: nó là cấu hình mặc định của image PHP chính thức, dùng để kiểm soát file nào được thực thi như PHO và file nào bị chặn

* `FilesMatch ".+\.ph(ar|p|tml)$"` : Khớp các file có đuôi .phar, .php, .phtml (chỉ chữ thường, phân biệt hoa thường)
* `SetHandler application/x-httpd-php`: Giao các file khớp cho module PHP xử lý, tức là thực thi mã PHP

Từ đây bước xử lý với bài này sẽ là đổi đuôi file theo các định dạng cho phép.

Ta đổi thành `at.phar` và sau đó làm như các bài khác:

<img width="3160" height="815" alt="image" src="https://github.com/user-attachments/assets/1590ef99-bdc7-4d8b-bb1c-4ae9c39683e8" />
<img width="2010" height="592" alt="image" src="https://github.com/user-attachments/assets/3e578a9f-c3f4-4bcf-b0cf-c31bdc82c268" />
