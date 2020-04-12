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

### Membuat API menggunakan Codeigniter

**Instalasi Codeigniter**

26. Mengunduh file dari repositori github https://github.com/faridsurya/restapi_codeigniter3. Ekstrak file aplikasi dan pindahkan pada folder htdocs pada XAMPP. Ubah nama folder menjadi rest-api.

![32](https://user-images.githubusercontent.com/62318609/78894295-002fbb80-7a97-11ea-99ba-6ea2a800db4e.JPG)

### Mengatur Koneksi HTTP Angular

27. Menambahkan modul HTTP pada file **app.module.ts**

![33](https://user-images.githubusercontent.com/62318609/78894298-0160e880-7a97-11ea-9b46-4e5000895b6a.JPG)

28. Membuat api.service.ts dengan perintah ** ng g service api** . Perintah **ng g service api** akan menciptakan dua file yaitu **api.service.spec.ts** dan **api.service.ts**. 

![34](https://user-images.githubusercontent.com/62318609/78894300-01f97f00-7a97-11ea-9459-05d71a0947f8.JPG)

29. Menuliskan kode pada file **api.service.ts**

![35](https://user-images.githubusercontent.com/62318609/78894303-02921580-7a97-11ea-839e-af430990f380.JPG)

Dan menambahkan juga fungsi pada **api.service.ts**

![36](https://user-images.githubusercontent.com/62318609/78894306-032aac00-7a97-11ea-93b3-48b447ff6f3e.JPG)

30. Menambahkan kode pada file **app.component.ts** untuk memanggil data pada server.

![37](https://user-images.githubusercontent.com/62318609/78894307-045bd900-7a97-11ea-8462-4fe2742e469f.JPG)

Terdapat tiga bagian kode yang harus ditambahkan pada file **app.component.ts**. Kode **this.getData() **akan dieksekusi ketika halaman tersebut ditampilkan. Kode **this.getData()** akan mengeksekusi fungsi **getData()**. Fungsi tersebut memanggil **this.api** yang sudah dibuat pada tahap 4. Service yang dipanggil pada fungsi tersebut adalah fungsi** status()** yang memanggil data dari server **http://localhost/rest-api/index.php/api/status**. Buka browser dan fokus pada bagian Network, gambar dibawah menunukkan bahwa permintaan data dari aplikasi Angular sudah berjalan dengan baik dan memperoleh response dari server sesuai dengan yang diharapkan.

![38](https://user-images.githubusercontent.com/62318609/78894309-04f46f80-7a97-11ea-8ade-39f92bb61844.JPG)

### Menampilkan Data Server

**Menyediakan Data pada API**

31. Membuat database dengan membuka aplikasi **Phpmyadmin** melalui browser dengan alamat **localhost/phpmyadmin**. Buat database baru dengan nama **buku_alamat**.

![39](https://user-images.githubusercontent.com/62318609/78894311-058d0600-7a97-11ea-893b-98dcb25dfe7e.JPG)

Kemudian buat data sample seperti pada gambar.

![40](https://user-images.githubusercontent.com/62318609/78894314-06259c80-7a97-11ea-98d1-6e3a93cd433b.JPG)

32. Kemudian, menyediakan data pada API Codeigniter agar API yang dibuat dapat membaca data yang tersimpan dalam Mysql database maka perlu dilakukan pengaturan koneksi database pada Codeigniter. Buka file pada application/config/database.php dan isikan buku_alamat pada atribut database sesuai dengan nama database yang sudah buat.

![41](https://user-images.githubusercontent.com/62318609/78894319-07ef6000-7a97-11ea-8053-658b8cb0df6b.JPG)

33. Kemudian buka file application/controllers/Api.php yang ada pada aplikasi API Codeigniter.

![42](https://user-images.githubusercontent.com/62318609/78894320-0887f680-7a97-11ea-96e2-043329f138a5.JPG)

### Menampilkan Data pada Aplikasi Angular

34. Meng-update pada file **api.service.ts** seperti pada gambar.

![43](https://user-images.githubusercontent.com/62318609/78894321-09208d00-7a97-11ea-8006-d1ebb165def4.JPG)

35. Meng-update pada file** app.component.ts**

![44](https://user-images.githubusercontent.com/62318609/78894323-09b92380-7a97-11ea-8aa8-19b85ebd4ce7.JPG)

36. Kemudian jalankan aplikasi Angular dan periksa apakah data alamat yang disediakan oleh API Codeigniter sudah tesedia dengan memeriksa Network pada Browser.

![45](https://user-images.githubusercontent.com/62318609/78894325-0a51ba00-7a97-11ea-83cc-a4b84e57138d.JPG)

37. Meng- update pada file **app.component.html** 

![46](https://user-images.githubusercontent.com/62318609/78894326-0aea5080-7a97-11ea-9dd4-5830463012ad.JPG)

### Menambahkan Data Baru

38. Membuka file **api.service.ts** dan sesuaikan kode seperti gambar dibawah.  Fungsi **simpan(data)** akan mengirimkan data ke server dengan metode POST. Data tersebut akan diterima oleh aplikasi API Codeigniter melalui fungsi data_post() pada Class Api.php.

![47](https://user-images.githubusercontent.com/62318609/78894327-0b82e700-7a97-11ea-8af5-426e2cdfefe5.JPG)

39. Membuka file **tambah-alamat.component.ts** dan sesuaikan kode seperti gambar dibawah.

![48](https://user-images.githubusercontent.com/62318609/78894328-0c1b7d80-7a97-11ea-8710-87bbd74cb0da.JPG)

40. Membuka file **tambah-alamat.component.html** dan sesuaikan kode seperti gambar dibawah.

![49](https://user-images.githubusercontent.com/62318609/78894329-0cb41400-7a97-11ea-80bc-9302d716cf99.JPG)

41. Menambahkan modul Form pada **app.module.ts**.

![50](https://user-images.githubusercontent.com/62318609/78894333-0de54100-7a97-11ea-9279-fec07dc7cf93.JPG)

### Membuat List Daftar Alamat Otomatis Diperbarui
42. Menambahkan kode seperti gambar dibawah untuk menampilkan dialog penambahan data dan pengguna sudah mengisi data lalu menyimpannya, dialog akan ditutup otomatis oleh perintah this.dialogRef.close(true);. Tapi setelah dialog tertutup data baru tersebut belum masuk ke daftar alamat.

![51](https://user-images.githubusercontent.com/62318609/78894334-0de54100-7a97-11ea-8c8e-84166e8357e0.JPG)

### Menampilkan Data

43. Menambahkan kode untuk menyesuaiakan trigger pada tombol yang membuka dialog detail data pada file **app.component.html**

![52](https://user-images.githubusercontent.com/62318609/78894336-0e7dd780-7a97-11ea-915e-4cf5a660c0f6.JPG)

44. Membuka file **app.component.ts** dan menambahkan kode seperti pada gambar.

![53](https://user-images.githubusercontent.com/62318609/78894337-0f166e00-7a97-11ea-80ed-8211754b12c0.JPG)

45. Membuka file **detail-alamat.component.ts** dan menambahkan kode seperti pada gambar.

![54](https://user-images.githubusercontent.com/62318609/78894339-0faf0480-7a97-11ea-90d5-fbe47f215c2a.JPG)

46. Membuka file **detail-alamat.component.html** dan menambahkan kode seperti pada gambar. {{data.nama}} akan menampilkan variabel nama yang diperoleh dari list data. Nama atribut pada objek data merupakan nama atribut yang ada pada database.

![55](https://user-images.githubusercontent.com/62318609/78894340-10479b00-7a97-11ea-80da-25311c37f985.JPG)

### Memperbarui Data

47. Membuka file **app.component.html** dan pastikan tombol Edit Data sudah memuat perintah untuk membuka dialog, kemudian dilengkapi dengan parameter item (editAlamat(item)).

![56](https://user-images.githubusercontent.com/62318609/78894341-10e03180-7a97-11ea-8a44-abfe04aa4202.JPG)

48. Menyesuaikan kode pada **app.component.ts** seperti pada gambar. Parameter data akan dikirimkan ke dialog sebagai data masukan yang ditampilkan pada formulir.

![57](https://user-images.githubusercontent.com/62318609/78894343-1178c800-7a97-11ea-8914-f64929db138e.JPG)

49. Menyesuaikan file **tambah-alamat.component.ts** seperti pada gambar.

![58](https://user-images.githubusercontent.com/62318609/78894346-12115e80-7a97-11ea-8e3f-7af3e1aaa84d.JPG)

50. Variabel data akan diisi oleh data detail alamat jika nilai variabel itemData bernilai null. Maka perlu melakukan modifikasi juga terhadap file **app.component.ts** untuk fungsi **buatAlamat()** agar fungsi simpan(data) memiliki dua fungsi yakni menambahkan data baru atau memperbarui data yang sudah ada.

![59](https://user-images.githubusercontent.com/62318609/78894348-13428b80-7a97-11ea-8e51-75b5754f779f.JPG)

### Menghapus Data

51. Untuk menghapus data dengan memodifikasi kode pada file **app.component.ts** seperti pada gambar. Kemudian pastikan perintah hapus pada tombol sudah dilengkapi dengan paramter id data pada file **app.component.html**.

![60](https://user-images.githubusercontent.com/62318609/78894349-13428b80-7a97-11ea-8b85-e5872e813254.JPG)

![61](https://user-images.githubusercontent.com/62318609/78894209-e7270a80-7a96-11ea-9294-805f5694bfb4.JPG)

### Mendistribusikan Aplikasi ke Website

52. Mendistribusikan aplikasi Angular agar dapat dijalankan pada browser dengan menggunakan perintah **ng build --base-href ./** . Perintah tersebut akan menciptakan folder **dist** pada proyek Angular.

![62](https://user-images.githubusercontent.com/62318609/78894214-e9896480-7a96-11ea-9355-d78b9111e115.JPG)

![64](https://user-images.githubusercontent.com/62318609/79069271-2358a600-7cf7-11ea-8c11-7490fff2eae4.JPG)

### Hasil

**Tambah alamat baru**

![65](https://user-images.githubusercontent.com/62318609/79069379-e80aa700-7cf7-11ea-80e8-228224c1217e.JPG)

![66](https://user-images.githubusercontent.com/62318609/79069371-e3de8980-7cf7-11ea-9f53-bdc65c3272a1.JPG)

**Detail**

![67](https://user-images.githubusercontent.com/62318609/79069374-e50fb680-7cf7-11ea-95a6-ff74d90f6faf.JPG)

**Edit**

![68](https://user-images.githubusercontent.com/62318609/79069375-e5a84d00-7cf7-11ea-9264-69fa03512c77.JPG)

![69](https://user-images.githubusercontent.com/62318609/79069376-e640e380-7cf7-11ea-9a7d-7c48318f4d85.JPG)

**Hapus**

![70](https://user-images.githubusercontent.com/62318609/79069377-e6d97a00-7cf7-11ea-99eb-6b40c1600775.JPG)

![71](https://user-images.githubusercontent.com/62318609/79069378-e7721080-7cf7-11ea-9428-ea2427b2792f.JPG)

### Membuat Repositori baru

![63](https://user-images.githubusercontent.com/62318609/78894217-ea21fb00-7a96-11ea-9c94-60f78e463189.JPG)





