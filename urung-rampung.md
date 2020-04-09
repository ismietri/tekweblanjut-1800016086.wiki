1. Buat project baru pada lokal komputer D: dengan mengetik ng new **buku-alamat**, kemudian pilih Stylesheet CSS. Tunggu sampai proses selesai.

![1](https://user-images.githubusercontent.com/62318609/78894218-eaba9180-7a96-11ea-9391-f0caa596f3d6.JPG)

![2](https://user-images.githubusercontent.com/62318609/78894220-eb532800-7a96-11ea-8712-57a2ee4ca219.JPG)

2. Kemudian masuk ke folder project yang telah dibuat dengan mengetik **cd buku-alamat**. Untuk menjalankan aplikasinya dengan menggunakan perintah **ng serve** . Saat menjalankan aplikasi, command prompt tidak boleh ditutup. 

![3](https://user-images.githubusercontent.com/62318609/78894224-ebebbe80-7a96-11ea-9395-f4b33917c1c4.JPG)

![4](https://user-images.githubusercontent.com/62318609/78894225-ec845500-7a96-11ea-85ae-2d9d71c9fb90.JPG)

3. Jika sudah muncul informasi **Compiled successfully**. Buka browser dan kemudian arahkan ke alamat localhost:4200. 

![5](https://user-images.githubusercontent.com/62318609/78894227-edb58200-7a96-11ea-8626-25fa380e5e0c.JPG)

4. Buka command prompt baru, kemudian untuk mengintegrasikan **Material Desain** kedalam project Angular dengan menggunakan perintah **ng add @angular/material**. Material Desain akan memberikan pilihan untuk tema yang digunakan. Material Desain memberikan 4 pilihan tema yang dapat kita pilih.

![6](https://user-images.githubusercontent.com/62318609/78894228-edb58200-7a96-11ea-9d96-619466cdb892.JPG)

5. Buka folder app dari project yang dibuat, kemudian memasukkan modul komponen Material Desain kedalam modul **app.module.ts**, import modul Material Design.

![7](https://user-images.githubusercontent.com/62318609/78894230-ee4e1880-7a96-11ea-9a37-02ca290540e1.JPG)

6. Buka file **app.component.html** untuk memasukkan komponen desain. 

![8](https://user-images.githubusercontent.com/62318609/78894232-ef7f4580-7a96-11ea-9589-630984075f64.JPG)

### Membuat ToolBar

7. Buka file **app.component.css** , kemudian tambahkan komponen CSS nya.

![9](https://user-images.githubusercontent.com/62318609/78894236-f017dc00-7a96-11ea-982e-0dd6fe7537ff.JPG)

8. Buka file **app.modul.ts** , kemudian tambahkan komponen modul Button.

![10](https://user-images.githubusercontent.com/62318609/78894238-f0b07280-7a96-11ea-8ee4-a28814988e73.JPG)

9. Pada file **app.component.html** tambahkan button di dalam Toolbar.

![11](https://user-images.githubusercontent.com/62318609/78894240-f1490900-7a96-11ea-8eee-f8d0bd194762.JPG)

### Membuat Card Daftar Alamat

10. Pada file **app.modul.ts** , tambahkan komponen Card, List, dan Icon.

![12](https://user-images.githubusercontent.com/62318609/78894242-f1e19f80-7a96-11ea-84fa-5e5627481fd1.JPG)

11. Membuat desain card pada **app.component.html** , menambahkan perintah-perintah seperti pada gambar, kemudian menambahkan gambar berupa avatar yang disimpan src/assets.

![13](https://user-images.githubusercontent.com/62318609/78894245-f27a3600-7a96-11ea-9984-612701bafa6b.JPG)

12.  Buka file **app.component.css** , kemudian tambahkan perintah untuk membuat tampilan card memiliki batas 100px di kanan dan kiri serta batas 50px di atas dan bawah.

![14](https://user-images.githubusercontent.com/62318609/78894248-f312cc80-7a96-11ea-8866-20294072644e.JPG)

### Membuat List Menu

13. Buka file **app.modul.ts** , kemudian tambahkan komponen modul untuk Menu. Kemudian tambahkan juga pada file **app.component.html** untuk menambahkan menu pada list.

![15](https://user-images.githubusercontent.com/62318609/78894250-f3ab6300-7a96-11ea-96ad-48c0a6bf9df7.JPG)

![16](https://user-images.githubusercontent.com/62318609/78894251-f4dc9000-7a96-11ea-8ef2-c38aaf5422f5.JPG)

### Dialog Penambahan Alamat

14. Buka file **app.modul.ts** , untuk menambahkan dialog dengan menuliskan modul MatDialog, MatFormField, dan MatInput.

![17](https://user-images.githubusercontent.com/62318609/78894256-f5752680-7a96-11ea-9718-e239af52394b.JPG)

15. Buka kembali Command Prompt untuk membuat Component baru untuk membuat desain dialog dengan perintah **ng generate component tambah-alamat**. Kemudian secara otomatis file-file yang dibutuhkan akan muncul. Pada saat komponen baru dibuat, secara otomatis sistem Angular juga menambahkan kode baru pada **app.module.ts**.

![18](https://user-images.githubusercontent.com/62318609/78894257-f60dbd00-7a96-11ea-803f-2af2d386f1c9.JPG)

![19](https://user-images.githubusercontent.com/62318609/78894258-f6a65380-7a96-11ea-83d3-5312e3072cfb.JPG)

![20](https://user-images.githubusercontent.com/62318609/78894261-f73eea00-7a96-11ea-985f-d4c6cd0798b0.JPG)

16. Buka file **tambah-alamat.component.html** untuk menuliskan perintah menambah alamat baru. Kemudian menambahkan perintah untuk menampilkan dialog pada file app.component.ts.

![20,5](https://user-images.githubusercontent.com/62318609/78899013-fb6f0580-7a9e-11ea-8bf2-d8ea98660771.JPG)

![21](https://user-images.githubusercontent.com/62318609/78894266-f908ad80-7a96-11ea-82c8-a4fb78050b91.JPG)

17. Pada file **app.component.html** tambahkan trigger pada tombol TAMBAH ALAMAT yang ada pada Toolbar. Tombol tersebut digunakan untuk memanggil fungsi buatAlamat() yang sudah dibuat pada file **app.component.ts**. Tambahkan perintah (click)="tambahAlamat()", perintah (click)="tambahAlamat() adalah trigger untuk memanggil fungsi tambahAlamat() pada saat tombol TAMBAH ALAMAT ditekan.

![22](https://user-images.githubusercontent.com/62318609/78894268-f9a14400-7a96-11ea-8d14-078c01349f96.JPG)

### Dialog Detail Alamat

18. Buka kembali Command Prompt untuk membuat Component baru untuk membuat desain dialog dengan perintah **ng generate component detail-alamat**. Kemudian secara otomatis file-file yang dibutuhkan akan muncul. Pada saat komponen baru dibuat, secara otomatis sistem Angular juga menambahkan kode baru pada **app.module.ts**.

![23](https://user-images.githubusercontent.com/62318609/78894270-fa39da80-7a96-11ea-99d4-2fcc8cf54112.JPG)

19. Tambahkan kode HTML berikut ini pada **detail-alamat.component.html**

![24](https://user-images.githubusercontent.com/62318609/78894272-fad27100-7a96-11ea-9f9d-6b7799791982.JPG)

20. Menambahkan komponen **DetailAlamatComponent** pada **EntryComponents** dalam file **app.module.ts** seperti pada langkah serupa sebelumnya. Tambahkan juga komponen **DetailAlamatComponent** pada **app.component.ts** dan buat fungsi untuk membuka dialog.

![25](https://user-images.githubusercontent.com/62318609/78894276-fb6b0780-7a96-11ea-9cb8-5e545ce48ab4.JPG)

21. Buka file **app.component.html**. Kemudian panggil fungsi detailAlamat() melalui tombol DETAIL pada list menu.

![26](https://user-images.githubusercontent.com/62318609/78894279-fc039e00-7a96-11ea-86ab-c6c332573f6d.JPG)

### Dialog Konfirmasi Hapus Data

22. Buka kembali Command Prompt untuk membuat Component baru untuk membuat desain dialog dengan perintah **ng generate componentdialog-konfirmasi**. Kemudian secara otomatis file-file yang dibutuhkan akan muncul. Pada saat komponen baru dibuat, secara otomatis sistem Angular juga menambahkan kode baru pada **app.module.ts**.

![27](https://user-images.githubusercontent.com/62318609/78894281-fc9c3480-7a96-11ea-88d7-3ad08588319e.JPG)

23. Menambahkan **DialogKonfirmasiComponent** pada atribut **entryComponents** pada file **app.module.ts**. Kemudian import komponen **DialogKonfirmasiComponent** pada **app.component.ts** dan tambahkan fungsi untuk menampilkan dialog.

![28](https://user-images.githubusercontent.com/62318609/78894284-fd34cb00-7a96-11ea-8cd1-604a89a0b132.JPG)

![29](https://user-images.githubusercontent.com/62318609/78894288-fdcd6180-7a96-11ea-9a81-43fd223aeab1.JPG)

24. Menambahkan kode HTML pada file **dialog-konfirmasi.component.html**.

![30](https://user-images.githubusercontent.com/62318609/78894290-fe65f800-7a96-11ea-9219-4b17c39075b0.JPG)

25. Menambahkan fungsi konfirmasi() pada **dialog-konfirmasi.component.ts** untuk memberikan nilai true saat pengguna menekan tombol Ya, Hapus!.

![31](https://user-images.githubusercontent.com/62318609/78894292-ff972500-7a96-11ea-8276-6425397bb26a.JPG)