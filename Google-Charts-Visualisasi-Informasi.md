### **Visualisasi Informasi**

Visualisasi data merupakan representasi visual dan teknik interaksi dengan memanfaatkan indera penglihatan manusia yang diolah dalam pikiran sehingga memungkinkan pengguna dapat melihat, menjelajahi, dan memahami sejumlah besar informasi sekaligus.Visualisasi informasi membantu pengguna untuk memperoleh pengetahuan melalui berbagai macam variabel data yang disajikan dalam bentuk grafis.

Memudahkan pengguna melihat, menjelajahi, dan memahami sejumlah informasi sekaligus. Membantu pengguna untuk memperoleh pengetahuan baru tentang sebuah proses. Membantu pengguna untuk menentukan keputusan.

Framework yang digunakan pada visualisasi data ini adalah:

1. Codeigniter v3.1.11 (PHP Framework)
2. Uikit v3.4.0 (UI Framework)
3. Google Charts (Visualization Framework)

### **Instalasi Codeigniter**

Codeigniter merupakan perangkat lunak dengan sumber daya terbuka (open source) yang dapat digunakan oleh pengembang dalam membangun aplikasi berbasis server menggunakan bahasa PHP. Codeigniter dapat diperoleh dengan cara mengunduh di website resminya. Instalasi codeigniter dilakukan dengan cara:

1. Unduh file master Codeigniter v3.1.11
2. Extrak file CI dan letakkan folder CI pada folder htdocs Xampp. Nama folder yang kita gunakan adalah visin-gcharts.
3. Pastikan Xampp sudah berjalan dan akses melalui browser ke alamat localhost/visin-gcharts.

![visin-gcharts_1](https://user-images.githubusercontent.com/62318730/79582021-6949ab80-80f5-11ea-8bc7-9e916e0d672d.png)



### **Instalasi Uikit**

Uikit merupakan framework User Interface (UI) yang akan kita gunakan untuk membuat elemen-elemen desain seperti card dan layout. Uikit menyediakan file CSS dan Javascript yang dapat kita integrasikan pada project Codeigniter. Berikut ini adalah langkah untuk mengintegrasikan Uikit kedalam Codeigniter:

1. Unduh Uikit dari web resmi. Versi yang kita gunakan adalah Uikit Versi 3.
2. Buat folder pada proyek Codeigniter dengan nama vendor. Simpan folder CSS dan JS dari Uikit kedalam folder vendor/uikit/.
![visin-gcharts_2](https://user-images.githubusercontent.com/62318730/79582239-b168ce00-80f5-11ea-901c-3a332f77a948.png)

3. Setelah itu menambah helper url di autoload agar fungsi-fungsi berkaitan dengan URL dan URI dapat berfungsi seperti base_url().
![visin-gcharts_2 5](https://user-images.githubusercontent.com/62318730/79582172-9b5b0d80-80f5-11ea-8cfa-160967c36c12.png)

4. Membuat file views bernama visin.php
![visin-gcharts_3](https://user-images.githubusercontent.com/62318730/79582392-e70db700-80f5-11ea-96e3-e46151db37eb.png)

5. Setelah itu membuat controller bernama Visin.php (nama controller di codeigniter diawali dengan huruf kapital)
![visin-gcharts_4](https://user-images.githubusercontent.com/62318730/79582510-07d60c80-80f6-11ea-8f4e-1999b198b314.png)

6. Update file application/config/routes.php dengan mengganti default_controller menjadi seperti gambar dibawah ini
![visin-gcharts_5](https://user-images.githubusercontent.com/62318730/79582556-220fea80-80f6-11ea-8a25-d580c68dbe05.png)

7. Kemudian buka localhost/visin-gcharts hasilnya akan seperti dibawah ini
![visin-gcharts_6](https://user-images.githubusercontent.com/62318730/79582680-48358a80-80f6-11ea-854a-2f15c944557a.png)

### **Instalasi Google Charts**

1. Import librari Javascript google charts pada elemen head di file views visin.php
![visin-gcharts_7](https://user-images.githubusercontent.com/62318730/79584237-5684a600-80f8-11ea-908e-a9eb1231feca.png)

2. Buat sample grafik berikut ini untuk memeriksa apakah librari sudah berhasil diintegrasikan kedalam Codeigniter.
![visin-gcharts_8](https://user-images.githubusercontent.com/62318730/79584500-b2e7c580-80f8-11ea-8367-8b8bd1a8d9de.png)

3. Buka localhost/visin-gcharts dan hasilnya akan seperti dibawah ini
![visin-gcharts_9](https://user-images.githubusercontent.com/62318730/79584451-9cda0500-80f8-11ea-996b-c5c8cd32fd0c.png)

### **Menyiapkan Data dalam File JSON**
* Mengunduh data json dari [repository github](https://github.com/faridsurya/dataset) dan meletakan file tersebut pada project CI visin-gcharts/assets

### **Membaca File JSON**

1. Update file application/controllers/Visin.php menjadi seperti berikut ini:
![visin-gcharts_10](https://user-images.githubusercontent.com/62318730/79867917-50007200-8409-11ea-86e4-5430f2d8d162.png)

2. Untuk sementara kode $this->load->view('visin'); dinonaktifkan terlebih dahulu untuk memeriksa apakah file json sudah berhasil dibaca. Pembacaan file json tersebut menggunakan fungsi file_get_contens(). Buka browser utuk memastikan file berhasil terbaca.
![visin-gcharts_12](https://user-images.githubusercontent.com/62318730/79868044-876f1e80-8409-11ea-8117-f68b9ade9186.png)

### **Menentukan Layout Visualisasi**

1. Layout visualisasi kita susun berdasarkan problem statemen yang sudah dibuat. Studi kasus ini menggunakan 5 problem statement sehingga akan menghasilkan 5 grafik visualisasi. Kita akan menentukan 5 grafik tersebut dalam layout berikut:
![visin-gcharts_13](https://user-images.githubusercontent.com/62318730/79868586-4e837980-840a-11ea-921f-45aeb1be5781.png)

2. Update file visin.php pada folder view
![visin-gcharts_14](https://user-images.githubusercontent.com/62318730/79868655-6824c100-840a-11ea-80a1-85ceacadbcfd.png)

### **Visualisasi**

1. Jika format data sudah sesuai maka selanjutnya adalah memvisualkan data menggunakan Google Charts. Pertama, pastikan kode pada file controllers/Visin.php adalah seperti berikut:
![visin-gcharts_15](https://user-images.githubusercontent.com/62318730/79868894-cd78b200-840a-11ea-8fe9-a81c01f2b0ef.png)

2. Selanjutnya update kode Javascript yang ada pada file view/visin.php menjadi seperti berikut ini:
![visin-gcharts_16](https://user-images.githubusercontent.com/62318730/80366400-68620800-88b3-11ea-88f1-d1f23da674d3.png)

3. Jalankan browser maka akan terlihat tampilan seperti berikut:
![visin-gcharts_17](https://user-images.githubusercontent.com/62318730/80366818-1b326600-88b4-11ea-9dfb-c317e8ef6988.png)

### **Data Penjualan Berdasarkan Sales**

1. Untuk membuat visualisasi penjualan berdasarkan sales, update file controllers/Visin.php sehigga menjadi seperti berikut:
![visin-gcharts_18](https://user-images.githubusercontent.com/62318730/80366935-5765c680-88b4-11ea-8652-974f8fccd3bc.png)
