Kemajuan teknologi saat ini semakin meningkat, merambah ke semua lini baik bidang sosial, budaya, dan hankam. Sejalan dengan itu era pendidikan modern dituntut untuk menguasai dan megaplikasian kemajuan teknologi tersebut, salah satunya adalah penggunaan IT (Information Technology) atau teknologi informasi yang tidak terlepas dari internet.
Seperti kita ketahui, dunia internet telah digunakan dalam setiap rangkaian kegiatan, dalam hal ini kegiatan di kampus (perkuliahan). Diantara rangkaian kegiatan tersebut yaitu penggunaan aplikasi buku alamat. 
Aplikasi buku alamat ini menjadi salah satu tugas di mata kuliah teknologi web. Aplikasi ini memenuhi fungsional dasar CRUD (Create, Read, Update, Delete) data.
Aplikasi Buku Tamu tersimpan dalam perangkat lokal dan dijalankan melalui aplikasi browser yang tersedia (Chrome, Mozila, Safari). Aplikasi tersebut akan berkomunikasi dengan data yang tersedia pada server melalui aplikasi PHP.
Aplikasi ini dibuat menggunakan Angular dan Codeigniter. Angular adalah framework berbasis NodeJS untuk membangun sistem berorientasi klien yang dibuat oleh Google. Aplikasi yang dibuat menggunakan angular dapat di deploy ke berbagai macam perangkat (cross platform). Aplikasi yang dibuat menggunakan Angular dapat di distribusikan melalui website , Aplikasi Ekstensi Chrome, mobile (Android, iOS), dan juga desktop (Linux, Mac, Windows).
Untuk lebih jelasnya berikut saya uraikan secara singkat langkah-langkah pengerjaan aplikasi tersebut:


1.	Persyaratan utama sebelum melakukan instalasi Angular adalah NodeJS.
![image](https://user-images.githubusercontent.com/62327903/79350685-f5c36500-7f61-11ea-81c7-bcf2bf009aeb.png)

2.	Instalasi Angular
Angular tersedia dalam berbagai macam Sistem Operasi (SO) diantaranya Linux, Windows, dan Mac. Panduan teknis untuk instalasi Angular dapat disimak melalui website resmi https://angular.io
 
![image](https://user-images.githubusercontent.com/62327903/79350938-4470ff00-7f62-11ea-957e-c8804d8e172e.png)

3.	Membuat project baru Angular dilakukan menggunakan command line (cmd) NodeJs jika menggunakan Windows atau aplikasi Terminal jika menggunakan Linux.
Dengan cara mengetikan perintah : ng new buku-alamat
Perintah ng new buku-alamat akan menghasilkan folder baru bernama buku-alamat. Arahkan terminal kedalam folder yang baru saja dibuat.
Setelah terminal masuk kedalam folder aplikasi Angular tulislah perintah ng serve
 
![image](https://user-images.githubusercontent.com/62327903/79351009-581c6580-7f62-11ea-8953-540ffc9378b2.png)

4.	Tanda proses ini berhasil adalah munculnya informasi Compiled successfully. Buka browser Anda dan arahkan ke alamat localhost:4200. Artinya sistem Angular membuat server portable yang dapat diakses pada alamat domain localhost dengan port 4200.
 
![image](https://user-images.githubusercontent.com/62327903/79351048-64a0be00-7f62-11ea-8ff8-f13bd93572dc.png)

5.	Sebelum memulai lebih lanjut untuk membuat aplikasi, terlebih dahulu kita pahami struktur file pada Angular. Struktur file pada Angular adalah sebagai berikut:
 
![image](https://user-images.githubusercontent.com/62327903/79351069-6ec2bc80-7f62-11ea-970f-15392bb1a0e7.png)

6.	Memasang Template
Pada poject kali ini kita akan menggunakan Material Desain sebagai framework UI. Material Desain (MD) merupakan framework UI yang dibangun oleh Google untuk memudahkan pengembang membuat desain UI. Pengembang tidak perlu lagi membuat CSS untuk membuat aspek-aspek dasar UI seperti Button, Card, Navbar, Dialog, dll.
Material desain dapat diakses melalui http://material.angular.io. Untuk mengintegrasikan MD kedalam project Angular tulis perintah berikut ini:
 
![image](https://user-images.githubusercontent.com/62327903/79351098-77b38e00-7f62-11ea-9d65-b4ddd7ddf3b4.png)

7.	Menerapkan Template pada Aplikasi
Sekarang kita akan memasang beberapa komponen UI kedalam aplikasi dengan langkah berikut ini:
Memasukkan modul komponen Material Desain kedalam modul app.module.ts
Buka file app.module.ts dan import modul maerial desain seperti pada kode program berikut:
 
![image](https://user-images.githubusercontent.com/62327903/79351128-80a45f80-7f62-11ea-87ee-86d4f49304a1.png)

8.	Memasukkan komponen desain pada app.component.html
 
![image](https://user-images.githubusercontent.com/62327903/79351143-8732d700-7f62-11ea-87c4-ad5ff4e2243d.png)

9.	Membuat Toolbar
Tambahkan CSS pada file app.component.css dengan kode berikut ini:
 
![image](https://user-images.githubusercontent.com/62327903/79351175-9023a880-7f62-11ea-9751-14081061013a.png)

10.	Menambahkan modul komponen Button pada app.module.ts
 
![image](https://user-images.githubusercontent.com/62327903/79351207-99ad1080-7f62-11ea-937d-9a1cb43057f9.png)
![image](https://user-images.githubusercontent.com/62327903/79351245-a6316900-7f62-11ea-84cc-9b22760db393.png)


11.	Menambahkan button pada app.component.html didalam Toolbar
 
![image](https://user-images.githubusercontent.com/62327903/79351268-acbfe080-7f62-11ea-8e1b-dde1bf17d2dc.png)

12.	Membuat Card Daftar Alamat
Card daftar alamat digunakan untuk menampilkan data alamat. Komponen yang dugunakan adalah Card, List, Icon, dan Button.

13.	Memasukkan komponen Card, List, dan Icon kedalam app.module.ts
 
![image](https://user-images.githubusercontent.com/62327903/79351300-b5181b80-7f62-11ea-93ea-aef95c0a6e11.png)

14.	Membuat desain card pada app.component.html. Gambar pada matListAvatar mengarah pada folder src/assets. Oleh sebab itu Anda perlu menambahkan gambar dengan nama avatar.png agar gambar tersebut muncul sebagai avatar pada list yang dibuat.
 
![image](https://user-images.githubusercontent.com/62327903/79351331-bf3a1a00-7f62-11ea-95a5-e9b10ebed52b.png)

15.	Menambahkan CSS pada app.component.css. CSS .container akan membuat tampilan card memiliki batas 100px di kanan dan kiri serta batas 50px di atas dan bawah.
 
![image](https://user-images.githubusercontent.com/62327903/79351355-c5c89180-7f62-11ea-94e2-262c8722e3be.png)

16.	Membuat List Menu
List menu merupakan komponen Material Desain untuk menampilkan daftar menu dalam tampilan popup yang muncul setelah sebuah tombol ditekan. Daftar menu yang akan kita tampilkan adalah DETAIL, EDIT, dan DELETE. Untuk lebih detail, lihat referensi pada https://material.angular.io/components/menu/examples.
 
![image](https://user-images.githubusercontent.com/62327903/79351390-d1b45380-7f62-11ea-9e1a-0bbd2ad4230e.png)

17.	Desain yang akan dibuat adalah seperti pada gambar diatas. Tahap sebelumnya sudah memasukkan MatListModule kedalam app.module.ts. Maka untuk menambahkan menu pada list, kita tambahkan kode HTML pada file app.component.html yang sebelumnya sudah diberikan kode untuk menampilkan Card dan List. Tambahkan kode pada bagian berikut ini:
Pada app.module.ts
 
![image](https://user-images.githubusercontent.com/62327903/79351416-d8db6180-7f62-11ea-9585-279a72faab34.png)


18.	Pada app.component.html
 
![image](https://user-images.githubusercontent.com/62327903/79351435-df69d900-7f62-11ea-8083-af99263a8ec3.png)

19.	Dialog Penambahan Alamat
Aplikasi ini menggunakan MatDialog untuk menambahkan data baru. Tampilan dialog yang akan kita buat adalah seperti pada gambar berikut:
 
![image](https://user-images.githubusercontent.com/62327903/79351456-e55fba00-7f62-11ea-8180-a3ff7147a5c1.png)

20.	Untuk menambahkan dialog ikuti langkah berikut:
Tambahkan modul MatDialog, MatFormField, dan MatInput pada app.module.ts
 
![image](https://user-images.githubusercontent.com/62327903/79351472-ed1f5e80-7f62-11ea-8d49-12c90fab7865.png)

21.	Membuat Component baru untuk membuat desain dialog. Melalui terminal,tuliskan perintah berikut.
 
![image](https://user-images.githubusercontent.com/62327903/79351490-f27ca900-7f62-11ea-9195-9bb3881da9bd.png)

22.	Pastikan terminal sudah mengarah pada project Angular. Perintah diatas akan membuat beberapa file secara otomatis.

23.	Pada saat komponen baru dibuat, secara otomatis sistem Angular juga menambahkan kode baru pada app.module.ts. Kode baru tersebut adalah:
 
![image](https://user-images.githubusercontent.com/62327903/79351532-fa3c4d80-7f62-11ea-88e4-1016fb2068af.png)

24.	Karena komponen baru tersebut akan ditampilkan sebagai Dialog maka kita perlu menambahkan komponen tersebut pada atribut EntryComponents yang ada pada app.module.ts.
 
![image](https://user-images.githubusercontent.com/62327903/79351558-03c5b580-7f63-11ea-9d5d-557b301f7482.png)

25.	Membuat desain HTML untuk menambahkan alamat baru. Pada file tambah-alamat/tambah-alamat.component.html buatlah kode HTML berikut:
 
![image](https://user-images.githubusercontent.com/62327903/79351576-09230000-7f63-11ea-885b-e206f6389e5e.png)

26.	Menambahkan perintah untuk menampilkan dialog dengan cara menambahkan kode pada file app.component.ts
 
![image](https://user-images.githubusercontent.com/62327903/79351611-13dd9500-7f63-11ea-8e6f-9c2a89d4a216.png)

Perintah diatas memanggil halaman TambahAlamatComponent yang ditampilkan dalam dialog.
Menambahkan trigger pada tombol TAMBAH ALAMAT yang ada pada Toolbar. Tombol tersebut digunakan untuk memanggil fungsi buatAlamat() yang sudah dibuat pada proses sebelum ini. Tambahkan perintah (click)="tambahAlamat()" pada file app.component.html.
![image](https://user-images.githubusercontent.com/62327903/79351692-3079cd00-7f63-11ea-9122-c7197ff37fb0.png)

Perintah (click)="tambahAlamat() adalah trigger untuk memanggil fungsi tambahAlamat() pada saat tombol TAMBAH ALAMAT ditekan.

27.	Dialog Detail Alamat
 
![image](https://user-images.githubusercontent.com/62327903/79351844-5dc67b00-7f63-11ea-9226-ed9ecd528cb6.png)

Dialog detail alamat digunakan untuk menampilkan data alamat secara detail. Proses untuk membuat dialog detail alamat ini sama seperti saat membuat dialog tambah alamat. Perbedaannya hanyalah pada kode HTML pada dialog yang dibuat. Ikuti langkah berikut:

Buatlah komponen baru dengan menuliskan perintah berikut ini pada terminal.
 
![image](https://user-images.githubusercontent.com/62327903/79351882-661eb600-7f63-11ea-9209-0cafe0f8c582.png)


28.	Tambahkan kode HTML berikut ini pada detail-alamat.component.html:
 
![image](https://user-images.githubusercontent.com/62327903/79351907-6dde5a80-7f63-11ea-8629-accb718e2c81.png)

29.	Tambahkan komponen DetailAlamatComponent pada EntryComponents dalam file app.module.ts. (Lihat langkah serupa pada bagian sebelum ini). Tambahkan juga komponen DetailAlamatComponent pada app.component.ts dan buat juga fungsi untuk membuka dialog.
 
![image](https://user-images.githubusercontent.com/62327903/79351946-76369580-7f63-11ea-8092-93511a17e0be.png)

30.	Kemudian panggil fungsi detailAlamat() melalui tombol DETAIL pada list menu.
 
![image](https://user-images.githubusercontent.com/62327903/79351965-7c2c7680-7f63-11ea-8810-9b5897b019a5.png)

31.	Membuat Dialog Konfirmasi Hapus Data
 
![image](https://user-images.githubusercontent.com/62327903/79352006-82baee00-7f63-11ea-8102-c6734a3f2b68.png)

Konfirmasi diperlukan ketika pengguna akan menghapus data. Hal ini dilakukan untuk memastikan bahwa pengguna benar-benar akan menghapus data, bukan disebabkan karena ketidaksengajaan menekan tombol hapus data. Pada kasus ini kita akan membuat konfirmasi menggunaka MatDialog. Ikuti langkah berikut ini.
Pertama, membuat komponen dialog-konfirmasi menggunakan perintah berikut ini. Perintah ini adalah shortcut untuk membuat komponen baru pada Angular.
 
![image](https://user-images.githubusercontent.com/62327903/79352040-8b132900-7f63-11ea-9a89-2b8bde1d3700.png)


32.	Menambahkan DialogKonfirmasiComponent pada atribut entryComponents pada file app.module.ts.Import komponen DialogKonfirmasiComponent pada app.component.ts dan tambahkan fungsi untuk menampilkan dialog.
 
![image](https://user-images.githubusercontent.com/62327903/79352059-91090a00-7f63-11ea-8fcf-71bc3b3231e9.png)

33.	Menambahkan kode HTML pada file dialog-konfirmasi/dialog-konfirmasi.html.
 
![image](https://user-images.githubusercontent.com/62327903/79352077-98301800-7f63-11ea-9ea8-8e4aa2fa26aa.png)

34.	menambahkan fungsi konfirmasi() pada dialog-konfirmasi/dialog-konfirmasi.ts untuk memberikan nilai true saat pengguna menekan tombol Ya, Hapus!.
 
![image](https://user-images.githubusercontent.com/62327903/79352113-a1b98000-7f63-11ea-8a3c-126ffa75928b.png)

Kondisional if(result == 'true') pada tahap 4 adalah untuk mengeksekusi jika pengguna menyetujui konfirmasi penghapusan. Jika variabel result bernilai true maka hal itu berarti pengguna menyetujui penghapusan data. Buka console (Ctrl+Shift+i) pada browser untuk memastikan bahwa semua berjalan benar. Jika terdapat output Menghapus data saat tombol YA, Hapus! maka semua benar-benar sudah benar.
35.	Membuat Dialog Edit Data
Dialog edit data para prinsipnya sama dengan dialog membuat data baru. Oleh sebab itu kita akan memanfaatkan desain UI membuat data baru untuk keperluan edit data. Langkah teknis untuk melakukan hal tersebut akan kita bahas secara spesifik pada bagian edit data. Oleh sebab itu, menu EDIT pada list alamat akan kita kerjakan pada tahap selanjutnya.
36.	Komunikasi Angular dengan server
Angular merupakan framework yang berorientasi pada perangkat klien seperti browser. Aplikasi angular dapat berjalan tanpa server, meskipun dapat juga berjalan pada server. Namun jika aplikasi yang kita buat memerlukan kemampuan untuk penyimpanan data secara online maka data-data tersebut harus tersedia pada server.Angular menyediakan modul agar aplikasi dapat berkomunikasi dengan server melalui HTTP. Kali ini kita akan membuat koneksi sederhana antara aplikasi Angular dengan server yang akan kita buat menggunakan PHP.


37.	Membuat API menggunakan Codeigniter
Pastikan sudah memiliki Apache web service. API (Application Programming Interface) ini digunakan untuk media komunikasi antara aplikasi Angular dengan database. Hal ini dilakukan karena Angular tidak dapat berkomunikasi secara langsung dengan SQL database yang ada pada server. API bertugas untuk mengambil, menyimpan, memperbarui, atau menghapus data dari database jika ada permintaan dari aplikasi angular untuk kemudian memberikan respon kepada aplikasi Angular tentang permintaan yang dikirim. (Lihat skema aplikasi pada bagian awal).

38.	Instalasi Codeigniter
Framework PHP yang akan kita gunakan untuk membuat API adalah Codeigniter. Hal ini dipilih untuk memangkas beberapa proses yang harus dibangun jika menggunakan PHP yang dibangun dari awal. Ikuti langkah berikut untuk membuat API menggunakan Codeigniter. Disarankan menggunakan Codeigniter yang sudah dikonfirgurasi agar dapat digunakan untuk keperluan pembuatan API. Unduh file dari repositori github https://github.com/faridsurya/restapi_codeigniter3. Ekstraksi file aplikasi dan pindahkan pada folder htdocs pada XAMPP. Ubah nama folder menjadi rest-api.
 
![image](https://user-images.githubusercontent.com/62327903/79352148-aa11bb00-7f63-11ea-9f01-ad1345c1dc52.png)

39.	Pastikan isi folder rest-api adalah seperti berikut ini:
 
![image](https://user-images.githubusercontent.com/62327903/79352202-bac23100-7f63-11ea-9e1a-aa5d94d32435.png)

40.	Mengatur Koneksi HTTP Angular
Membuat pengaturan pada aplikasi Angular agar terhubung dengan API Codeigniter. Ikuti langkah berikut untuk melakukan pengaturan koneksi HTTP pada angular.
kita perlu untuk memasang modul HTTP pada app.module.ts seperti tampak pada kode berikut:
 
![image](https://user-images.githubusercontent.com/62327903/79352239-c6adf300-7f63-11ea-9b85-ca5d9a1ae4a1.png)

41.	Berikutnya adalah membuat api.service.ts dengan menjalankan perintah berikut ini melalui terminal.
 
![image](https://user-images.githubusercontent.com/62327903/79352263-cdd50100-7f63-11ea-9eb0-0cc97158617a.png)

42.	Perintah ng g service api akan menciptakan dua file yaitu api.service.spec.ts dan api.service.ts. Tuliskan kode berikut ini pada file api.service.ts.
 
![image](https://user-images.githubusercontent.com/62327903/79352291-d7f6ff80-7f63-11ea-9c04-ef8dcd790b7a.png)

43.	Selanjutnya adalah membuat fungsi pada api.service.ts
 
![image](https://user-images.githubusercontent.com/62327903/79352251-c9a8e380-7f63-11ea-8cf5-04251f85afb5.png)

44.	Setelah itu, memanggil data pada server melalui komponen app.component.ts. Tambahkan kode berikut ini pada file app.component.ts.
 
![image](https://user-images.githubusercontent.com/62327903/79352299-da595980-7f63-11ea-8936-fad972e9b7e4.png)

45.	Terdapat tiga bagian kode yang harus ditambahkan pada file app.component.ts. Kode this.getData() akan dieksekusi ketika halaman tersebut ditampilkan. Kode this.getData() akan mengeksekusi fungsi getData(). Fungsi tersebut memanggil this.api yang sudah dibuat pada tahap 4. Service yang dipanggil pada fungsi tersebut adalah fungsi status() yang memanggil data dari server http://localhost/rest-api/index.php/api/status.
 
![image](https://user-images.githubusercontent.com/62327903/79352348-ec3afc80-7f63-11ea-8314-8328ee651ec7.png)

Gambar diatas menunukkan bahwa permintaan data dari aplikasi Angular sudah berjalan dengan baik dan memperoleh response dari server sesuai dengan yang diharapkan.
46.	Menampilkan Data Server
Pada tahap ini kita akan menampilkan data yang bersumber dari server dan menampilkannya pada aplikasi angular
47.	Menyediakan Data pada API
Membuat Mysql database. Untuk melakukan hal ini, buatlah data dummy pada Mysql database. Buka aplikasi Phpmyadmin melalui browser dengan alamat localhost/phpmyadmin. Buatlah database baru dengan nama buku_alamat.
 
48.	Membuat data sample dengan mengeksekusi kode sql berikut ini:
 
![image](https://user-images.githubusercontent.com/62327903/79352376-f6f59180-7f63-11ea-84e9-8dc95b371d1b.png)

49.	Setelah itu, kita perlu menyediakan Data pada API Codeigniter agar API yang kita buat dapat membaca data yang tersimpan dalam Mysql database maka perlu dilakukan pengaturan koneksi database pada Codeigniter. Buka file pada application/config/database.php dan isikan buku_alamat pada atribut database sesuai dengan nama database yang sudah kita buat pada langkah pertama.
 
![image](https://user-images.githubusercontent.com/62327903/79352411-0248bd00-7f64-11ea-9861-ad82dc15865f.png)

50.	Berikutnya buka file application/controllers/Api.php yang ada pada aplikasi API Codeigniter.
 
![image](https://user-images.githubusercontent.com/62327903/79352447-12f93300-7f64-11ea-9ea8-14b58052f8b0.png)
![image](https://user-images.githubusercontent.com/62327903/79352482-1e4c5e80-7f64-11ea-8ad8-523b427045f1.png)

Kode diatas merupakan contoh API yang siap kita gunakan. Nama fungsi setelah tanda underscore (_) adalah metode transmisi data via HTTP. Misalnya data_get() maka itu berarti fungsi tersebut dapat diakses melalui url http://localhost/rest-api/index.php/api/data dengan metode GET. Segmen api merupakan nama file pada controller (Api.php) dan segmen data adalah nama fungsi pada class Api. Pola yang sama berlaku untuk metode HTTP POST, PUT, dan DELETE.
51.	Menampilkan Data pada Aplikasi Angular\
Pada tahap ini kita akan menampilkan data yang tersedia pada API pada daftar alamat yang sudah kita buat sebelumnya di aplikasi Angular.
52.	Update file api.service.ts sehingga menjadi seperti kode berikut:
 
![image](https://user-images.githubusercontent.com/62327903/79352514-2906f380-7f64-11ea-889d-824a72061295.png)

53.	Update file app.component.ts.
 
![image](https://user-images.githubusercontent.com/62327903/79352561-38863c80-7f64-11ea-8f10-0ef299b65a44.png)

Jalankan aplikasi Angular dan periksa apakah data alamat yang disediakan oleh API Codeigniter sudah tesedia dengan memeriksa Network pada Browser.
 
Gambar di atas adalah respon data yang dihasilkan oleh fungsi getData(). Selanjutnya, kita akan tampilkan hasil tersebut pada User Interface daftar alamat yang sudah dibuat sebelumnya.

54.	Update file app.component.html sehingga seperti pada kode berikut:
 
![image](https://user-images.githubusercontent.com/62327903/79352571-3b812d00-7f64-11ea-8071-eca21cb80275.png)

55.	Kode *ngFor="let item of dataAlamat" yang ada pada tag list-item akan melakukan perulangan sepanjang data dataAlamat yang merupakan hasil dari pembacaan data pada server. Coba lakukan penambahan data pada server, maka secara otomatis data akan tampil pada list yang sudah dibuat.
 
![image](https://user-images.githubusercontent.com/62327903/79352634-4fc52a00-7f64-11ea-81cf-eb1b6e23e9cc.png)

56.	Menambahkan Data Baru
Buka kembali file api.service.ts dan sesuaikan kode sehingga menjadi seperti dibawah ini:
 
![image](https://user-images.githubusercontent.com/62327903/79352684-5e134600-7f64-11ea-99d6-73d18dc3cc70.png)

Fungsi simpan(data) akan mengirimkan data ke server dengan metode POST. Data tersebut akan diterima oleh aplikasi API Codeigniter melalui fungsi data_post() pada Class Api.php.
57.	Membuka file tambah-alamat.component.ts. Sesuaikan kode terhadap penambahan kode berikut:
 
![image](https://user-images.githubusercontent.com/62327903/79352737-6cf9f880-7f64-11ea-8b90-dfb9c5b6fc1f.png)

ApiService digunakan untuk mengakses service yang menghubungkan aplikasi Angular dengan API Codeigniter yang terapat pada server. MatDialogRef digunakan untuk menutup dialog setelah data berhasil disimpan oleh fungsi simpan(data).
Parameter data pada fungsi simpan() diperoleh dari trigger tombol yang terdapat pada tambah-alamat.component.html. Parameter data tersebut merupakan objek yang berisi data-data formulir yang diisi oleh pengguna.
58.	Membuka file tambah-alamat.component.html dan sesuaikan sehigga kode menjadi seperti berikut ini:
 
![image](https://user-images.githubusercontent.com/62327903/79352697-623f6380-7f64-11ea-8ef8-856d7dfce83b.png)

Pada contoh ini, kita menggunakan [(ngModel)] untuk mengambil data input. Ada cara lain yakni menggunakan FormBuilder tapi hal itu akan kita gunakan untuk mengelola data dalam bentuk file (akan dibahas dalam cookbook lainnya).
Trigger penyimpanan diletakkan pada tombol pada saat di klik yakni dengan menjalankan fungsi simpan(data).
59.	Menambahkan modul Form pada app.module.ts. Buka file tersebut dan sesuaikan kode dengan tambahan berikut:
 
![image](https://user-images.githubusercontent.com/62327903/79352746-6ff4e900-7f64-11ea-98a5-7d8b6275767c.png)

60.	Membuat List Daftar Alamat Otomatis Diperbarui
Setelah dialog penambahan data ditampilkan dan pengguna sudah mengisi data lalu menyimpannya, dialog akan ditutup otomatis oleh perintah this.dialogRef.close(true); yang ada pada langkah ke-2. Tapi setelah dialog tertutup data baru tersebut belum masuk ke daftar alamat. Untuk membuat data secara otomatis diperbarui ketika terdapat pembaruan data, buka file app.component.ts dan sesuaikan kode menjadi seperti dibawah ini:
 
![image](https://user-images.githubusercontent.com/62327903/79352774-784d2400-7f64-11ea-8c35-b433d710f521.png)

61.	Menampilkan Data
sesuaiakan trigger pada tombol yang membuka dialog detail data pada file app.component.html.
 
![image](https://user-images.githubusercontent.com/62327903/79352821-826f2280-7f64-11ea-9809-ae45f432ba88.png)

Membuka detail alamat dieksekusi oleh perintah (click)="detailAlamat(item)". Parameter item merupakan object yang didalamnya terdapat data-data alamat (nama, email, hp, dll).
62.	Membuka file app.component.ts dan sesuaikan kode dengan kode berikut:
![image](https://user-images.githubusercontent.com/62327903/79352848-8b5ff400-7f64-11ea-815a-59cc9eedd15d.png)

Atribut data:item pada object dialogRef akan mengirimkan data item ke komponen dialog detail data.
63.	Membuka file detail-alamat.component.ts dan sesuaikan kode menjadi seperti berikut:
 
![image](https://user-images.githubusercontent.com/62327903/79352888-97e44c80-7f64-11ea-9772-834bad45b4f4.png)

Object data : any merupakan variabel yang dapat dibaca pada komponen HTML.
64.	Membuka file detail-alamat.component.html dan sesuaikan kode menjadi seperti berikut ini:
 
![image](https://user-images.githubusercontent.com/62327903/79352905-9b77d380-7f64-11ea-949f-ae26be213c89.png)

{{data.nama}} akan menampilkan variabel nama yang diperoleh dari list data. Nama atribut pada objek data merupakan nama atribut yang ada pada database.
65.	Memperbarui Data
Untuk memperbarui data, kita akan menggunakan desain UI yang sama dengan fungsi penambahan data. Kita akan melakukan modifikasi pada file tambah-alamat.component.ts sehingga dapat berfungsi juga untuk melakukan pembaruan data
buka file app.component.html dan pastikan tombol Edit Data sudah memuat perintah untuk membuka dialog, dilengkapi dengan parameter item (editAlamat(item)).
 
![image](https://user-images.githubusercontent.com/62327903/79352924-a0d51e00-7f64-11ea-935d-96c9748fb03f.png)

66.	sesuaikan kode pada app.component.ts sehingga fungsi untuk menampilkan dialog formulir menjadi seperti berikut:
 
![image](https://user-images.githubusercontent.com/62327903/79352963-acc0e000-7f64-11ea-9705-32f6fe94c1cb.png)

Parameter data akan dikirimkan ke dialog sebagai data masukan yang ditampilkan pada formulir. Proses ini mirip dengan prosedur untuk menampilkan detail data yang sudah dibahas pada bagian sebelum ini.
67.	Sesuaikan file tambah-alamat.component.ts menjadi seperti di bawah ini:
 
![image](https://user-images.githubusercontent.com/62327903/79352985-b1859400-7f64-11ea-85d4-e3912f7e4c12.png)

Variabel data akan diisi oleh data detail alamat jika nilai variabel itemData bernilai null. Kita juga perlu melakukan modifikasi juga terhadap file app.component.ts untuk fungsi buatAlamat() agar fungsi simpan(data) memiliki dua fungsi yakni menambahkan data baru atau memperbarui data yang sudah ada

68.	Sesuaikan kode pada app.component.ts menjadi seperti berikut ini:
 
![image](https://user-images.githubusercontent.com/62327903/79353011-b6e2de80-7f64-11ea-9377-4b0b266cfb0a.png)

Kondisional if(data.id == undefined) pada fungsi simpan(data) adalah untuk membedakan fungsu tambah baru atau pembaruan data. Jika variabel data tidak memiliki atribut id maka berarti formulir tersebut adalah formulir baru. Oleh sebab itu perintah yang diberikan adalah perintah penambahan data baru.
69.	Menghapus Data
Untuk menambahka fungsi penghapusan data, kita perlu untuk melakukan modifikasi pada app.component.ts. Sesuaikan kode sehigga menjadi seperti berikut:
 
![image](https://user-images.githubusercontent.com/62327903/79353045-c104dd00-7f64-11ea-88bf-c323b3472a79.png)

70.	Pastikan perintah hapus pada tombol sudah dilengkapi dengan paramter id data.
 
![image](https://user-images.githubusercontent.com/62327903/79353289-0f19e080-7f65-11ea-80a0-5416f3a19830.png)

71.	Mendistribusikan Aplikasi ke Website
Pastikan nama folder pada htdocs adalah buku-alamat. Akses melalui browser dengan alamat localhost/buku-alamat. Itulah aplikasi Angular pertama Anda yang berhasil didistribusikan dalam web.
 
![image](https://user-images.githubusercontent.com/62327903/79353313-17721b80-7f65-11ea-9461-310d69f137d5.png)


















