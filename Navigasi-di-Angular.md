1. Praktikum kali ini akan membuat navigasi ke halaman baru dan balik ke halaman sebelumnya. Langkah pertama  adalah buka cmd dan masuk ke folder project kemudian ketikkan perintah _ng generate component pages/home –module=app_. Tetapi sebelum itu kita sudah menyiapkan halaman yang berisi code tampilan aplikasi web kita. 
![11](https://user-images.githubusercontent.com/62329250/78147313-8b88cb80-745d-11ea-8bf9-1afea9c4f8b7.png)
2. Langkah selanjutnya adalah pada app-routing-module.ts tambahkan path dan component seperti pada gambar dibawah ini.
![12](https://user-images.githubusercontent.com/62329250/78147455-bbd06a00-745d-11ea-8c9e-17d7cfd7a7ee.png)
3. Buka localhost:4200/home pada web browser anda maka Tampilannya akan seperti berikut.
![13](https://user-images.githubusercontent.com/62329250/78149758-9133e080-7460-11ea-8e95-9cf52e2355c2.png)
4. Kemudian tambahkan _router link_ untuk membuat navigasi ke halaman home ataupun student.
![14](https://user-images.githubusercontent.com/62329250/78150685-d7d60a80-7461-11ea-9762-5e961e7f653e.png)
5. Untuk halaman yang lain misalnya student buat secara manual dengan membuat folder baru dan mencopy isi folder home ke folder yang baru.
![15](https://user-images.githubusercontent.com/62329250/78150064-f7b8fe80-7460-11ea-8753-249a532c047d.png)
6. Kemudian pada file home.component ubah menjadi HomeComponent StudentComponent seperti ini.
![116](https://user-images.githubusercontent.com/62329250/78150151-17e8bd80-7461-11ea-99fc-5bfaf3b31564.png)
7. Lakukan perubahan code pada file app-routing-module.ts
![17](https://user-images.githubusercontent.com/62329250/78150235-351d8c00-7461-11ea-8b4f-126197c3d039.png)
8. Lakukan perubahan pada file app.module.ts
![18](https://user-images.githubusercontent.com/62329250/78150333-5d0cef80-7461-11ea-9e7a-ddf1677ec1c5.png)
9. Tambahkan routerLInk lagi pada Student agar bisa navigasi ke halaman Student
![19](https://user-images.githubusercontent.com/62329250/78150450-83328f80-7461-11ea-8d2c-ffd6fbcd0281.png)
10.Lakukan hal yang sama jika ingin menambahkan halaman yang baru lagi.