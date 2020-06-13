Nama : David Edy Kuncoro 

NIM  : 1800016058

Kelas Praktikum : E

Kelas Teori : C

[Materi Dasar Pembelajaran PHP]

  Jika ingin menjalankan program php menggunakan LocalHost simpan file di dalam folder Xampp dan letakkan di htdoc. Setelah itu buka Xampp dan jalankan terlebih dahulu seperti berikut ini : 

![image](https://user-images.githubusercontent.com/62317435/84479698-95307a00-acbd-11ea-9b07-70f3bbdadd8c.png)

Setekah itu siapkan aplikasi editor seperti notepad++, Visual Studio Code, Sublime, ataupun editor yang lainnya. Untuk percobaan kali ini saya menggunakan aplikasi editor notepad++.

* Module 1

> Menulis Program dalam PHP.

Tulislah code seperti berikut ini, dan simpan dengan nama hello.php : 

![image](https://user-images.githubusercontent.com/62317435/84479666-8a75e500-acbd-11ea-8376-359c269360a5.png)

Contoh outputnya seperti berikut ini : 

![image](https://user-images.githubusercontent.com/62317435/84479723-9eb9e200-acbd-11ea-9f91-56380fc60545.png)

> Variabel dalam Php

Variabel dalam PHP ditandai dengan awalan karakter $ diikuti nama variabel, contoh $nama_variabel. Variabel dalam PHP tidak secara eksplisit ditentukan tipe datanya. Simpan percobaan ini dengan nama demo_var.php

![image](https://user-images.githubusercontent.com/62317435/84479744-a4afc300-acbd-11ea-8a40-a2fd6625785d.png)

Contoh Output percobaannya seperti berikut ini : 

![image](https://user-images.githubusercontent.com/62317435/84479762-aa0d0d80-acbd-11ea-95b0-28fc0c612cdb.png)

> Latihan Module 1 

Membuat tabel program berisikan Nama dan Nim : 

Untuk codenya seperti berikut ini : 

![image](https://user-images.githubusercontent.com/62317435/84479777-b1341b80-acbd-11ea-8b98-9e163db21bbe.png)

Contoh Outputnya seperti berikut ini : 

![image](https://user-images.githubusercontent.com/62317435/84479793-b85b2980-acbd-11ea-95ca-5ad0ddd2b468.png)

> Percabangan dalam PHP 

Dalam percobaan ini percabangan yang akan di bahas yaitu if else. Dalam pemrograman PHP penulisan if else seperti berikut ini : 
<?php
if (expression) statement;
else statement;
?>
Contoh codenya seperti berikut ini : 

![image](https://user-images.githubusercontent.com/62317435/84479837-c8730900-acbd-11ea-9fb2-3793c9f85735.png)

Hasil outputnya seperti berikut ini [ Karena 10 lebih besar dari 5, maka hasilnya nilai x lebih besar dari nilai y ]: 

![image](https://user-images.githubusercontent.com/62317435/84479878-da54ac00-acbd-11ea-8007-a9fdc4be3d87.png)

> Latihan Percabangan

1.Ubahlah nilai x = 15, dan nilai y = 50. Amati perbedaannya.
 
Disini telah saya ubah untuk nilai x dari 10 menjadi 15. Dan nilai y dari 5 menjadi 50. Seperti berikut ini 

![image](https://user-images.githubusercontent.com/62317435/84480357-a037da00-acbe-11ea-927c-b07bf0799fc0.png)

Dan Hasil Outputnya menjadi seperti berikut ini [ karena nilai y lebih besar dari nilai x maka terjadi perubahan ]: 

![image](https://user-images.githubusercontent.com/62317435/84480390-ac239c00-acbe-11ea-9e06-97f93eee4f03.png)

2. Ubahlah kode tersebut sehingga bisa menampikan hasil “ x sama dengan y” jika nilai x=y. Disini menggunakan elseif sebagai percabangan baru. Seperti berikut ini : 

![image](https://user-images.githubusercontent.com/62317435/84480404-b2b21380-acbe-11ea-8e56-35cfb7c396e6.png)

Maka outputnya akan menjadi seperti berikut ini. [ Karena nilai x=y (sama),maka hasilnya akan berubah menjadi “x sama dengan y” ]. Seperti berikut ini 

![image](https://user-images.githubusercontent.com/62317435/84480449-c8bfd400-acbe-11ea-9e0c-eedb7d54dc00.png)

*Modul 2 

>Percabangan Switch

Dalam PHP bisa juga menggunakan percabangan Switch, dengan format penulisan seperti berikut ini : 

![image](https://user-images.githubusercontent.com/62317435/84480466-d1180f00-acbe-11ea-849b-cce8f44962ab.png)

Untuk outputnya seperti ini :

![image](https://user-images.githubusercontent.com/62317435/84480491-d8d7b380-acbe-11ea-8a40-b78bab759e29.png)

>Latihan Switch

Tambahkanlah perintah default, jika nilai pilihan ”1-3”. Tapi yang dipilih bukan “1-3”, seperti berikut ini :

![image](https://user-images.githubusercontent.com/62317435/84480510-df662b00-acbe-11ea-8fe4-96c9204f382f.png)

Contoh outputnya seperti berikut ini [ Karena pilihannya hanya ada “1-3”, ketika pilihan = 4. Maka otomatis akan mencetak hasil dari default ] seperti berikut ini: 

![image](https://user-images.githubusercontent.com/62317435/84480539-ea20c000-acbe-11ea-8e8b-c3891dbcbac7.png)
>Perulangan While 

Dalam php juga memiliki perulangan. Format penulisan 	while seperti code berikut ini :

![image](https://user-images.githubusercontent.com/62317435/84480564-f0af3780-acbe-11ea-9b08-f566f191c216.png)

Untuk outputnya seperti berikut ini :

![image](https://user-images.githubusercontent.com/62317435/84480581-f6a51880-acbe-11ea-8683-797d525a976c.png)

>Perulangan DO

Dalam php juga memiliki perulangan. Format penulisan 	DO seperti code berikut ini :

![image](https://user-images.githubusercontent.com/62317435/84480600-002e8080-acbf-11ea-85c8-7b9d5336f4c8.png)

Hasil outpunya seperti berikut ini : 

![image](https://user-images.githubusercontent.com/62317435/84480614-07558e80-acbf-11ea-99f0-3a608e2b627d.png)

>Perulangan FOR

Dalam php juga memiliki perulangan. Format penulisan 	FOR seperti code berikut ini :

![image](https://user-images.githubusercontent.com/62317435/84480654-19373180-acbf-11ea-8ce4-d8f6e912040e.png)

Hasil outputnya seperti berikut ini :
![image](https://user-images.githubusercontent.com/62317435/84480665-1fc5a900-acbf-11ea-9bfb-45c62a9f199b.png)

*Modul 3

>Array

Array merupakan himpunan variabel sejenis. Untuk mengakses array digunakan nama variabel diikuti indeks. Dalam PHP indeks  dimulai  dari  0. Contoh penulisan codenya seperti berikut ini : 

![image](https://user-images.githubusercontent.com/62317435/84480993-9e224b00-acbf-11ea-80fd-73e88982bdd2.png)

Hasil Outputnya seperti berikut ini : 

![image](https://user-images.githubusercontent.com/62317435/84481013-a4b0c280-acbf-11ea-9f35-ae4751d04a35.png)

>Associative Array

Indeks  dalam  array di PHP dapat menggunakan nilai berupa string. Nilai tersebut diasosiasikan dengan nilai yang lain. Contoh penulisan codenya seperti berikut ini :

![image](https://user-images.githubusercontent.com/62317435/84481031-ab3f3a00-acbf-11ea-85d5-7d7952cae7aa.png)

Hasil outputnya seperti berikut ini : 

![image](https://user-images.githubusercontent.com/62317435/84481040-aed2c100-acbf-11ea-8de1-ec831de8d78c.png)

>Perintah FOREACH

Di PHP dikenal perulangan menggunakan perintah foreach, yang akan melakukan pengulangan sejumlah elemen yang ada dalam  variabel  array.  Format Penulisannya : 
foreach (array as value)
{
code to be executed;
}

Contoh penulisan codenya seperti berikut ini :

![image](https://user-images.githubusercontent.com/62317435/84481056-b2fede80-acbf-11ea-9cf5-69f9030ce4e1.png)

Hasil Outpunya seperti berikut ini : 

![image](https://user-images.githubusercontent.com/62317435/84481068-b6926580-acbf-11ea-9501-3d7450354688.png)

Format Penulisan Perintah FOREACH yang lainnya : 
foreach (array as key => value)
{
code to be executed;
}

Contoh penulisan codenya seperti berikut ini : 

![image](https://user-images.githubusercontent.com/62317435/84481076-ba25ec80-acbf-11ea-9d99-2a41da425114.png)

Hasil outputnya seperti berikut ini : 

![image](https://user-images.githubusercontent.com/62317435/84481088-beeaa080-acbf-11ea-9c23-ede2e771f70b.png)

*Modul 4

>Input Form

Input dalam pemrograman Web dapat dilakukan melalui form dalam halaman HTML. Tag untuk menandai form yaitu  <form>... </form>. Contoh penulisan codenya seperti berikut ini :

![image](https://user-images.githubusercontent.com/62317435/84481225-fbb69780-acbf-11ea-8b04-7b46d93c1043.png)

Hasil outputnya seperti berikut ini : 

![image](https://user-images.githubusercontent.com/62317435/84481238-0113e200-acc0-11ea-8e88-3b432664f489.png)

>Penanganan Input di PHP

PHP dapat menangani variabel input melalui dua macam environment variabel yaitu $_GET dan $_POST. Contoh penulisan codenya seperti berikut ini : 

![image](https://user-images.githubusercontent.com/62317435/84481271-0c670d80-acc0-11ea-9b38-c9a3e0edcd95.png)

Hasil outputnya seperti berikut ini :

![image](https://user-images.githubusercontent.com/62317435/84481303-138e1b80-acc0-11ea-831b-6843159fca2e.png)

>TUGAS 

* Tuliskan kode HTML  untuk  menampilkan  form , dengan  action merujuk ke file biodata.php dengan method POST

>Penjelasan perpoint : 

*Point 1 : 

Menentukan variabel data dan mengatur data menjadi nilai kosong. Disini kita telah menentukan 4 variabel yaitu $nama,$nim,$gender,dan$prodi. Dan membuat nilai semua variabel menjadi kosong.


![image](https://user-images.githubusercontent.com/62317435/84555543-a45c0a00-ad47-11ea-8ada-6485c7080f3c.png)

*Point 2 : 

$_SERVER mengirimkan tipe permintaaan atau  “REQUEST METHOD” yaitu “POST”. 

$nama = test_input($post[“nama”]); itu fungsi yang digunakan sebagai rujukan validasi input. Artinya jika tidak ada komentar yang dimasukkan maka data akan kosong.

*Point 3 : 

$data = trim($data); berfungsi untuk menghapus karakter yang tidak perlu dari data input.

$data = stripslashes($data); berfungsi untuk menghapus backslashes dari data input.

$data = htmlspecialchars($data); berfungsi untuk mengonversi karakter khusus ke entitas HTML


![image](https://user-images.githubusercontent.com/62317435/84555560-aa51eb00-ad47-11ea-8d10-c0306fd75c59.png)

*Point 4 : 

Menampilkan data yang telah dibaca oleh “Test_Input”.

![image](https://user-images.githubusercontent.com/62317435/84555578-b8a00700-ad47-11ea-9149-751f56be59ac.png)

Contoh Output yang Inputan datanya lengkap.

>Pembahasan singkat tentang program : 

1.Pertama variabel data $nim,$nama,$gender,dan$prodi masih bernilai kosong. Karena belum diinputkan data nya.

2.Setelah datanya diinputkan, maka data akan mengirimkan permintaan untuk memproses data dengan cara “POST”. 

3.Data di lanjutkan ke proses Penginputan data melalui code berikut ini : “$nama = test_input($post[“nama”]);”, artinya untuk variabel nama = validasi input(Post[data]);.

4.Pemanggilan data ataupun mencetak data melalui code <?php echo $nama; ?>.

![image](https://user-images.githubusercontent.com/62317435/84555586-c5bcf600-ad47-11ea-9d0b-e1ae018be7cb.png)

hasilnya seperti berikut ini : 

![image](https://user-images.githubusercontent.com/62317435/84555591-cce40400-ad47-11ea-884b-7ad4ab478dfb.png)

Contoh Output yang Inputan datanya tidak lengkap.

>Pembahasan singkat tentang program : 

1.Pertama variabel data $nim,$nama,$gender,dan$prodi masih bernilai kosong. Karena belum diinputkan data nya.

2.Setelah datanya diinputkan, maka data akan mengirimkan permintaan untuk memproses data dengan cara “POST”.  ( Tapi dalam percobaan kali ini saya tidak menginputkan data nim )

3.Data di lanjutkan ke proses Penginputan data melalui code berikut ini : “$nama = test_input($post[“nama”]);”, artinya untuk variabel nama = validasi input(Post[data]);.

4.Pemanggilan data ataupun mencetak data melalui code <?php echo $nama; ?>.

![image](https://user-images.githubusercontent.com/62317435/84555600-db322000-ad47-11ea-9415-f983b5e14f3e.png)

Hasilnya seperti berikut ini, karena data nim tidak diinput. Jadi data untuk variabel nim kosong dan ketika proses validasi input datanya kosong makanya ketika data nim di POST atau di cetak hasilnya kosong.

![image](https://user-images.githubusercontent.com/62317435/84555606-e422f180-ad47-11ea-86d0-144cf9ce70df.png)

*  Buatlah form input dalam file HTML, kemudian  buatlah  file php dengan nama mhs.php untuk menangani input  

>Penjelasan perpoint : 

*Point 1 : 

Menentukan variabel data dan mengatur data menjadi nilai kosong. Disini kita telah menentukan 4 variabel yaitu $nama,$nim,$alamat,$gender,$prodi, dan $bahasa. Dan membuat nilai semua variabel menjadi kosong.

![image](https://user-images.githubusercontent.com/62317435/84555612-eab16900-ad47-11ea-8952-ed2d91e7d6ed.png)

*Point 2 : 

$_SERVER mengirimkan tipe permintaaan atau  “REQUEST METHOD” yaitu “POST”. 

$nama = test_input($post[“nama”]); itu fungsi yang digunakan sebagai rujukan validasi input. Artinya jika tidak ada komentar yang dimasukkan maka data akan kosong.

*Point 3 : 

$data = trim($data); berfungsi untuk menghapus karakter yang tidak perlu dari data input.

$data = stripslashes($data); berfungsi untuk menghapus backslashes dari data input.

$data = htmlspecialchars($data); berfungsi untuk mengonversi karakter khusus ke entitas HTML

![image](https://user-images.githubusercontent.com/62317435/84555615-f0a74a00-ad47-11ea-9feb-7ec2241ecae9.png)

*Point 4 : 

Menampilkan data yang telah dibaca oleh “Test_Input”.

![image](https://user-images.githubusercontent.com/62317435/84555621-f735c180-ad47-11ea-9a63-75b0d1fcdefc.png)

Contoh Output yang Inputan datanya lengkap.

>Pembahasan singkat tentang program : 

1.Pertama variabel data $nim,$nama,$gender,dan$prodi masih bernilai kosong. Karena belum diinputkan data nya.

2.Setelah datanya diinputkan, maka data akan mengirimkan permintaan untuk memproses data dengan cara “POST”. 

3.Data di lanjutkan ke proses Penginputan data melalui code berikut ini : “$nama = test_input($post[“nama”]);”, artinya untuk variabel nama = validasi input(Post[data]);.

4.Pemanggilan data ataupun mencetak data melalui code <?php echo $nama; ?>.

![image](https://user-images.githubusercontent.com/62317435/84555634-0288ed00-ad48-11ea-8576-943805f3afc9.png)

Hasilnya seperti berikut ini : 

![image](https://user-images.githubusercontent.com/62317435/84555641-0a489180-ad48-11ea-94af-1e0d9e8ff228.png)

Contoh Output yang Inputan datanya tidak lengkap.

>Pembahasan singkat tentang program : 

1.Pertama variabel data $nim,$nama,$gender,dan$prodi masih bernilai kosong. Karena belum diinputkan data nya.

2.Setelah datanya diinputkan, maka data akan mengirimkan permintaan untuk memproses data dengan cara “POST”.  ( Tapi dalam percobaan kali ini saya tidak menginputkan data jenis kelamin )

3.Data di lanjutkan ke proses Penginputan data melalui code berikut ini : “$nama = test_input($post[“nama”]);”, artinya untuk variabel nama = validasi input(Post[data]);.

4.Pemanggilan data ataupun mencetak data melalui code <?php echo $nama; ?>.

![image](https://user-images.githubusercontent.com/62317435/84555644-13d1f980-ad48-11ea-8563-bbd031246541.png)

Hasilnya seperti berikut ini, karena data nim tidak diinput. Jadi data untuk variabel nim kosong dan ketika proses validasi input datanya kosong makanya ketika data nim di POST atau di cetak hasilnya kosong.

Tapi ada notice diatas tabel yang berisi “ Undefined index: gender in C:\xampp\htdocs\test\table2.php on line 20. Yang artinya indeks yang tidak terdefinisi di line ke 20.

![image](https://user-images.githubusercontent.com/62317435/84555651-1896ad80-ad48-11ea-8793-2b41408e9fea.png)


Sekian, Terima Kasih...