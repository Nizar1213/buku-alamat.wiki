Welcome to the buku-alamat wiki!
1. Membuat project baru "buku-alamat"
   lakukan perintah ng new buku-alamat
   ![1](https://user-images.githubusercontent.com/62318506/79970084-9b278d00-84bc-11ea-833c-c2763a747e2d.PNG)
   ![2](https://user-images.githubusercontent.com/62318506/79970088-9c58ba00-84bc-11ea-85ef-059156fa8bed.PNG)
   ![3](https://user-images.githubusercontent.com/62318506/79970092-9d89e700-84bc-11ea-81a8-32b65c2741a5.PNG)
   ![4](https://user-images.githubusercontent.com/62318506/79970097-9ebb1400-84bc-11ea-84ce-4e73e0885018.PNG)

buka gitbash kitik perintah ng serve 
   ![5](https://user-images.githubusercontent.com/62318506/79970101-a084d780-84bc-11ea-8ee5-6b6467af0e17.PNG)
   ![6](https://user-images.githubusercontent.com/62318506/79970109-a1b60480-84bc-11ea-8c63-382b978b40dc.PNG)
lalu akan muncul tampilan pada browser
   ![7](https://user-images.githubusercontent.com/62318506/79970116-a4185e80-84bc-11ea-9055-349f9390931c.PNG)
2. Memasang Tempalte
pada gitbash lakukakn perintah ng add @angular/material
   ![8](https://user-images.githubusercontent.com/62318506/79970120-a67ab880-84bc-11ea-8cf9-d19c44a0d8d1.PNG)
menerapkan template dalam aplikasi
import modul material desain pada app.module.ts
   ![9](https://user-images.githubusercontent.com/62318506/79970123-a8447c00-84bc-11ea-89a0-f396df7456b2.PNG)
memasukan komponen desain pada app.component.html
   ![5](https://user-images.githubusercontent.com/62318506/79970101-a084d780-84bc-11ea-8ee5-6b6467af0e17.PNG)

3. Membuat Desain UI
- Membuat tombol tambah alamat untuk membuat alamat baru
-setiap daftar alamat berisi 3 menu yaitu DEATIL,EDIT, dan DELETE

4. Membuat Toolbar
- menambahkan CSS pada file app.component.css
   ![6](https://user-images.githubusercontent.com/62318506/79970109-a1b60480-84bc-11ea-8c63-382b978b40dc.PNG)
- menambahkanmodul komponent Button pada app.module.ts
   ![10](https://user-images.githubusercontent.com/62318506/79970125-a975a900-84bc-11ea-8f5d-3ee33f21b78d.PNG)
   ![11](https://user-images.githubusercontent.com/62318506/79970133-abd80300-84bc-11ea-8112-2e70c7e0ab71.PNG)
- menambahkan button pada app.component.html
   ![15](https://user-images.githubusercontent.com/62318506/79970146-b09cb700-84bc-11ea-8a31-7f2f51007126.PNG)

5. Membuat Card Daftar Alamat
- memasukan komponen Card, List, dan Icon kedalam app.module.ts
   ![10](https://user-images.githubusercontent.com/62318506/79970125-a975a900-84bc-11ea-8f5d-3ee33f21b78d.PNG)
   ![11](https://user-images.githubusercontent.com/62318506/79970133-abd80300-84bc-11ea-8112-2e70c7e0ab71.PNG)
- membuat desain card pada app.component.html
   ![15](https://user-images.githubusercontent.com/62318506/79970146-b09cb700-84bc-11ea-8a31-7f2f51007126.PNG)

6. Membuat List Menu
- menambahkan modul menu pada app.module.ts
   ![10](https://user-images.githubusercontent.com/62318506/79970125-a975a900-84bc-11ea-8f5d-3ee33f21b78d.PNG)
   ![11](https://user-images.githubusercontent.com/62318506/79970133-abd80300-84bc-11ea-8112-2e70c7e0ab71.PNG)
- membuat desain pada app.component.html
   ![15](https://user-images.githubusercontent.com/62318506/79970146-b09cb700-84bc-11ea-8a31-7f2f51007126.PNG)
7. Dialog Penambahan Alamat
- menambahkan modul MatDialog, MatFormFiald dan MatInput pada app.module.ts
   ![10](https://user-images.githubusercontent.com/62318506/79970125-a975a900-84bc-11ea-8f5d-3ee33f21b78d.PNG)
   ![11](https://user-images.githubusercontent.com/62318506/79970133-abd80300-84bc-11ea-8112-2e70c7e0ab71.PNG)
- pada gitbash lakukan perintah ng generate tambah-alamat
   ![13](https://user-images.githubusercontent.com/62318506/79970140-ae3a5d00-84bc-11ea-8d7b-353e53f20e3c.PNG)
- membuat kode pada tambah-alamat.component.html
   ![24](https://user-images.githubusercontent.com/62318506/79970208-c316f080-84bc-11ea-9643-c2bd294a2136.PNG)
- menambahkan kode perintah untuk menampilkan dialog pada app.component.ts
   ![25](https://user-images.githubusercontent.com/62318506/79970213-c611e100-84bc-11ea-8493-525a1c01e1eb.PNG)
   ![26](https://user-images.githubusercontent.com/62318506/79970220-c90cd180-84bc-11ea-97c4-aed438f06662.PNG)
   ![27](https://user-images.githubusercontent.com/62318506/79970228-cad69500-84bc-11ea-89d1-fe0c5df919dd.PNG)
- tambahakan perintah (clicl)="tambahAlamat()" pada app.component.html
   ![15](https://user-images.githubusercontent.com/62318506/79970146-b09cb700-84bc-11ea-8a31-7f2f51007126.PNG)
8. Dialog Detail Alamat
- pada gitbash lakukan perintah ng generate detail-alamat
   ![14](https://user-images.githubusercontent.com/62318506/79970144-aed2f380-84bc-11ea-8f35-9def31b8d62b.PNG)
-tambahkan kode pada detail-alamat.html
   ![38](https://user-images.githubusercontent.com/62318506/79975246-df1e9000-84c4-11ea-94eb-2630e9519a83.PNG)
- Tambahkan komponen DetailAlamatComponent pada EntryComponents dalam file app.module.ts
   ![11](https://user-images.githubusercontent.com/62318506/79970133-abd80300-84bc-11ea-8112-2e70c7e0ab71.PNG)
- Tambahkan juga komponen DetailAlamatComponent pada app.component.ts dan buat juga fungsi untuk membuka dialog
   ![25](https://user-images.githubusercontent.com/62318506/79970213-c611e100-84bc-11ea-8493-525a1c01e1eb.PNG)
   ![26](https://user-images.githubusercontent.com/62318506/79970220-c90cd180-84bc-11ea-97c4-aed438f06662.PNG)
   ![27](https://user-images.githubusercontent.com/62318506/79970228-cad69500-84bc-11ea-89d1-fe0c5df919dd.PNG)
- panggil fungsi detailAlamat() melalui tombol DETAIL pada list menu
   ![15](https://user-images.githubusercontent.com/62318506/79970146-b09cb700-84bc-11ea-8a31-7f2f51007126.PNG)
9. Membuat Dialog Konfirmasi Hapus Data
- pada gitbash lakukan perintah ng generate dialog-konfirmasi
   ![14](https://user-images.githubusercontent.com/62318506/79970144-aed2f380-84bc-11ea-8f35-9def31b8d62b.PNG)
- Menambahkan DialogKonfirmasiComponent pada atribut entryComponents pada file app.module.ts
   ![11](https://user-images.githubusercontent.com/62318506/79970133-abd80300-84bc-11ea-8112-2e70c7e0ab71.PNG)
- Import komponen DialogKonfirmasiComponent pada app.component.ts dan tambahkan fungsi untuk menampilkan dialog.
   ![25](https://user-images.githubusercontent.com/62318506/79970213-c611e100-84bc-11ea-8493-525a1c01e1eb.PNG)
   ![26](https://user-images.githubusercontent.com/62318506/79970220-c90cd180-84bc-11ea-97c4-aed438f06662.PNG)
   ![27](https://user-images.githubusercontent.com/62318506/79970228-cad69500-84bc-11ea-89d1-fe0c5df919dd.PNG)
- tambahkan kode HTML pada file dialog-konfirmasi/dialog-konfirmasi.html
   ![28](https://user-images.githubusercontent.com/62318506/79970236-cca05880-84bc-11ea-817f-31b3733e040d.PNG)
- menambahkan fungsi konfirmasi() pada dialog-konfirmasi/dialog-konfirmasi.component.ts untuk memberikan nilai true saat pengguna menekan tombol Ya, Hapus!.
   ![29](https://user-images.githubusercontent.com/62318506/79970242-cdd18580-84bc-11ea-89aa-7429b763b465.PNG)
10. Membuat Dialog Edit Data
- edit kode pada tambah-alamat.component.ts
   ![39](https://user-images.githubusercontent.com/62318506/79978397-0af04480-84ca-11ea-8535-0ccdb90ca090.PNG)
11. Komunikasi Angular dengan Server
Angular merupakan framework yang berorientasi pada perangkat klien seperti browser. Aplikasi angular dapat berjalan tanpa server, meskipun dapat juga berjalan pada server. Namun jika aplikasi yang kita buat memerlukan kemampuan untuk penyimpanan data secara online maka data-data tersebut harus tersedia pada server.

Angular menyediakan modul agar aplikasi dapat berkomunikasi dengan server melalui HTTP. Kali ini kita akan membuat koneksi sederhana antara aplikasi Angular dengan server yang akan kita buat menggunakan PHP.
12. Membuat API menggunakan Codeigniter
- Instalasi Codeigniter
Unduh file dari repositori github https://github.com/faridsurya/restapi_codeigniter3. Ekstraksi file aplikasi dan pindahkan pada folder htdocs pada XAMPP. Ubah nama folder menjadi rest-api.
   ![31](https://user-images.githubusercontent.com/62318506/79970248-d1650c80-84bc-11ea-9fa5-3ba12dd98021.PNG)
- memasang modul HTTP pada app.module.ts
   ![10](https://user-images.githubusercontent.com/62318506/79970125-a975a900-84bc-11ea-8f5d-3ee33f21b78d.PNG)
   ![11](https://user-images.githubusercontent.com/62318506/79970133-abd80300-84bc-11ea-8112-2e70c7e0ab71.PNG)
-membuat api.service.ts dengan menjalankan perintah ng g service api melalui gitbash
   ![12](https://user-images.githubusercontent.com/62318506/79970138-ad093000-84bc-11ea-9887-8905ece4a4e0.PNG)
- Tuliskan kode pada file api.service.ts.
   ![32](https://user-images.githubusercontent.com/62318506/79970254-d3c76680-84bc-11ea-887e-f85caeb0a50e.PNG)
-  membuat fungsi pada api.service.ts
   ![32](https://user-images.githubusercontent.com/62318506/79970254-d3c76680-84bc-11ea-887e-f85caeb0a50e.PNG)
- memanggil data pada server melalui komponen app.component.ts
   ![25](https://user-images.githubusercontent.com/62318506/79970213-c611e100-84bc-11ea-8493-525a1c01e1eb.PNG)
   ![26](https://user-images.githubusercontent.com/62318506/79970220-c90cd180-84bc-11ea-97c4-aed438f06662.PNG)
   ![27](https://user-images.githubusercontent.com/62318506/79970228-cad69500-84bc-11ea-89d1-
- mengecek CI sudah berjalan melalui browser http://localhost/rest-api/index.php/api/status
   ![33](https://user-images.githubusercontent.com/62318506/79970262-d629c080-84bc-11ea-86e9-73625f4d284a.PNG)
13. Menampilkan Data Server
- Membuat Mysql database. Buatlah database baru dengan nama buku_alamat.
   ![34](https://user-images.githubusercontent.com/62318506/79970051-8d720780-84bc-11ea-9222-c9e0600d8a21.PNG)
- Buka file pada application/config/database.php dan isikan buku_alamat pada atribut database sesuai dengan nama database yang sudah kita buat pada langkah pertama.
   ![35](https://user-images.githubusercontent.com/62318506/79970062-9367e880-84bc-11ea-92e1-c3a8909e4c3a.PNG)
- update file api.service.ts
   ![32](https://user-images.githubusercontent.com/62318506/79970254-d3c76680-84bc-11ea-887e-f85caeb0a50e.PNG)
- Update file app.component.ts.
   ![25](https://user-images.githubusercontent.com/62318506/79970213-c611e100-84bc-11ea-8493-525a1c01e1eb.PNG)
   ![26](https://user-images.githubusercontent.com/62318506/79970220-c90cd180-84bc-11ea-97c4-aed438f06662.PNG)
   ![27](https://user-images.githubusercontent.com/62318506/79970228-cad69500-84bc-11ea-89d1-
- update file app.component.html
   ![15](https://user-images.githubusercontent.com/62318506/79970146-b09cb700-84bc-11ea-8a31-7f2f51007126.PNG)
14. Menambahkan Data Baru
- buka kembali file api.service.ts lalu edit kodenya
   ![32](https://user-images.githubusercontent.com/62318506/79970254-d3c76680-84bc-11ea-887e-f85caeb0a50e.PNG)
- buka file tambah-alamat.component.ts lalu edit kodenya
   ![39](https://user-images.githubusercontent.com/62318506/79978397-0af04480-84ca-11ea-8535-0ccdb90ca090.PNG)
- buka file tambah-alamat.component.html lalu edit
   ![24](https://user-images.githubusercontent.com/62318506/79970208-c316f080-84bc-11ea-9643-c2bd294a2136.PNG)
-tambahkan modul Form pada app.module.ts
   ![10](https://user-images.githubusercontent.com/62318506/79970125-a975a900-84bc-11ea-8f5d-3ee33f21b78d.PNG)
   ![11](https://user-images.githubusercontent.com/62318506/79970133-abd80300-84bc-11ea-8112-2e70c7e0ab71.PNG)
15. Membuat List Daftar Alamat Otomatis Diperbarui
-edit file app.component.ts
   ![25](https://user-images.githubusercontent.com/62318506/79970213-c611e100-84bc-11ea-8493-525a1c01e1eb.PNG)
   ![26](https://user-images.githubusercontent.com/62318506/79970220-c90cd180-84bc-11ea-97c4-aed438f06662.PNG)
   ![27](https://user-images.githubusercontent.com/62318506/79970228-cad69500-84bc-11ea-89d1-
16. Menampilkan Data
-  sesuaiakan trigger pada tombol yang membuka dialog detail data pada file app.component.html.
   ![15](https://user-images.githubusercontent.com/62318506/79970146-b09cb700-84bc-11ea-8a31-7f2f51007126.PNG)
- edit file app.component.ts
   ![25](https://user-images.githubusercontent.com/62318506/79970213-c611e100-84bc-11ea-8493-525a1c01e1eb.PNG)
   ![26](https://user-images.githubusercontent.com/62318506/79970220-c90cd180-84bc-11ea-97c4-aed438f06662.PNG)
   ![27](https://user-images.githubusercontent.com/62318506/79970228-cad69500-84bc-11ea-89d1-
- edit file detail-alamat.component.ts
   ![40](https://user-images.githubusercontent.com/62318506/79981511-ffebe300-84ce-11ea-8f5d-116ea5db1657.PNG)
- edit  file detail-alamat.component.html
   ![38](https://user-images.githubusercontent.com/62318506/79975246-df1e9000-84c4-11ea-94eb-2630e9519a83.PNG)
17. Memperbarui Data
- buka file app.component.html dan pastikan tombol Edit Data sudah memuat perintah untuk membuka dialog, dilengkapi dengan parameter item (editAlamat(item)).
   ![15](https://user-images.githubusercontent.com/62318506/79970146-b09cb700-84bc-11ea-8a31-7f2f51007126.PNG)
- sesuaikan kode pada app.component.ts sehingga fungsi untuk menampilkan dialog formulir 
   ![25](https://user-images.githubusercontent.com/62318506/79970213-c611e100-84bc-11ea-8493-525a1c01e1eb.PNG)
   ![26](https://user-images.githubusercontent.com/62318506/79970220-c90cd180-84bc-11ea-97c4-aed438f06662.PNG)
   ![27](https://user-images.githubusercontent.com/62318506/79970228-cad69500-84bc-11ea-89d1-
- edit file tambah-alamat.component.ts
   ![39](https://user-images.githubusercontent.com/62318506/79978397-0af04480-84ca-11ea-8535-0ccdb90ca090.PNG)
- Sesuaikan kode pada app.component.ts
   ![25](https://user-images.githubusercontent.com/62318506/79970213-c611e100-84bc-11ea-8493-525a1c01e1eb.PNG)
   ![26](https://user-images.githubusercontent.com/62318506/79970220-c90cd180-84bc-11ea-97c4-aed438f06662.PNG)
   ![27](https://user-images.githubusercontent.com/62318506/79970228-cad69500-84bc-11ea-89d1-
18. Menghapus Data
- modifikasi pada app.component.ts
   ![25](https://user-images.githubusercontent.com/62318506/79970213-c611e100-84bc-11ea-8493-525a1c01e1eb.PNG)
   ![26](https://user-images.githubusercontent.com/62318506/79970220-c90cd180-84bc-11ea-97c4-aed438f06662.PNG)
   ![27](https://user-images.githubusercontent.com/62318506/79970228-cad69500-84bc-11ea-89d1-
- Pastikan perintah hapus pada tombol sudah dilengkapi dengan paramter id data.
19. Mendistribusikan Aplikasi ke Website
- Tahap terakhir adalah mendistribusikan aplikasi Angular agar dapat dijalankan pada browser. Jalankan perintah ng build --base-href ./
   ![36](https://user-images.githubusercontent.com/62318506/79970082-9a8ef680-84bc-11ea-8ecd-3648ee749c0d.PNG)
20. Akses melalui browser dengan alamat localhost/buku-alamat. Itulah aplikasi Angular pertama Anda yang berhasil didistribusikan dalam web.
   ![23](https://user-images.githubusercontent.com/62318506/79970202-c27e5a00-84bc-11ea-89fe-2eb9c612498d.PNG)
- Tambah Alamat
   ![18](https://user-images.githubusercontent.com/62318506/79970161-b6929800-84bc-11ea-863f-e95403048c77.PNG)
- Detail Alamat
   ![19](https://user-images.githubusercontent.com/62318506/79970170-b98d8880-84bc-11ea-9807-25a2392b6d30.PNG)
- Edit
   ![20](https://user-images.githubusercontent.com/62318506/79970179-bbefe280-84bc-11ea-81dc-1e2db1a04b15.PNG)
-Detail Alamat Setelah di Edit
   ![21](https://user-images.githubusercontent.com/62318506/79970184-bdb9a600-84bc-11ea-80c8-d03a202d9304.PNG)
-Hapus
   ![22](https://user-images.githubusercontent.com/62318506/79970198-c14d2d00-84bc-11ea-9f9d-66b3b7a2a2d4.PNG)


TERDAPAT EROR CORS POLICY
![IMG_20200413_114403_835](https://user-images.githubusercontent.com/62318506/80174540-199b4080-861d-11ea-8ef9-65542bca4412.jpg)
