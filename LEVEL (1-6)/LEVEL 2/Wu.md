Đối với level 2, xem source code ta thấy nó đã cải tiến hơn bằng cách kiểm tra đuôi file:

<img width="1070" height="510" alt="image" src="https://github.com/user-attachments/assets/8ea4c4fb-6949-4d61-8f0d-0b729c9399d1" />

Nhưng server chi kiểm tra phần tử thú 2 sau khi tách file bằng dấu chấm. Nghĩa là:

Nếu đặt tên file là shell.php tách ra ["shell", "php"] thì [1] là php → bị chặn

Nếu đặt là shell.abc.php tách ra ["shell", "abc", "php"] → [1] là abc → không bị chặn

<img width="882" height="585" alt="image" src="https://github.com/user-attachments/assets/a04edaae-1e15-451f-83e4-b0cd1f203a3c" />

Nên giải bài này ta sẽ đổi đuôi file khác khác đi là được.

Và các bước còn lại thì như level 1

<img width="2777" height="995" alt="image" src="https://github.com/user-attachments/assets/97a9172d-e751-4a03-a6b4-5acb1019ada1" />

<img width="2170" height="640" alt="image" src="https://github.com/user-attachments/assets/86788bb7-3c01-4e0b-87d3-e30100126116" />

