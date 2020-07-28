Nama     : MEIDA SAFIRA<br>
NIM      : 1800016025<br>
Kls Prak : Tekweb Lanjut A<br>
Kls Teori: Tekweb Lanjut A<br>
<br><br>
<h2>TAMPILAN SEKILAS AlpikasiCRUD</h2><br>
* Ini tampilan login<br>

![1](https://user-images.githubusercontent.com/62318532/88651717-2b94ef80-d0f4-11ea-95ec-324c6139552c.png)<br>

* Tampilan utama<br>

![2](https://user-images.githubusercontent.com/62318532/88652043-7f9fd400-d0f4-11ea-99cb-fbd93e7c7157.JPG)<br><br>

* Tampilan Edit data<br>

![3](https://user-images.githubusercontent.com/62318532/88651750-35b6ee00-d0f4-11ea-98f2-e92580051c53.JPG)<br>

* Tampilan buat data<br>

![4](https://user-images.githubusercontent.com/62318532/88651799-436c7380-d0f4-11ea-916f-798b5340c5e7.JPG)<br>

* Tampilan Detai data<br>

![5](https://user-images.githubusercontent.com/62318532/88651812-46fffa80-d0f4-11ea-89bf-c0c20a72dce1.JPG)<br>

* Tampilan hapus data<br>

![6](https://user-images.githubusercontent.com/62318532/88651858-52ebbc80-d0f4-11ea-8e59-00230396f555.JPG)<br><br>

<h2>Langkah- langkah membuat Aplikasi_CRUD</h2><br><br>

1. Pertama kita ketikkan perintah npm install -g @angular/cli pada cmd kita<br>

![7](https://user-images.githubusercontent.com/62318532/88651903-5bdc8e00-d0f4-11ea-81c2-f40fd774bb0e.png)<br>

2. Ketikkan ng --version untuk melihat versinya<br>

![8](https://user-images.githubusercontent.com/62318532/88651925-6008ab80-d0f4-11ea-8112-0a7151001862.JPG)<br>

3. selanjutnya kita ketikkan perintah ng new AplikasiCRUD untuk membuat project baru angular bernama AplikasiCRUD<br><br>

4. Maka akan terbentuk file angular seperti berikut ini<br>

![9](https://user-images.githubusercontent.com/62318532/88651961-67c85000-d0f4-11ea-9de5-b6f8aee94cdb.png)<br>

5. Setelah terminal masuk kedalam folder aplikasi Angular tulislah perintah ng serve seperti pada gambar berikut:Tanda proses ini berhasil adalah munculnya informasi Compiled successfully. Buka browser Anda dan arahkan ke alamat localhost:4200. Artinya sistem Angular membuat server portable yang dapat diakses pada alamat domain localhost dengan port 4200.<br>

![10](https://user-images.githubusercontent.com/62318532/88651973-6b5bd700-d0f4-11ea-9b34-6edac7bf3dfa.png)<br>

6. Selanjutnya kita tambahkan material design dengan mengetikkan ng add @angular/material<br>

7. Membuat Toolbar untuk AplikasiCRUD<br>
8. Import modul toolbar dan MatButton pada app.modulet.ts, seperti tampilan dibawah ini<br>

![no8](https://user-images.githubusercontent.com/62318532/88652518-28e6ca00-d0f5-11ea-8d30-fe23b06d7fc7.png)<br>

9. tambahkan codingan pada app.component.css seperti dibawah ini:<br>

![no9](https://user-images.githubusercontent.com/62318532/88652538-2f754180-d0f5-11ea-9f97-b446b460557f.png)<br>

10. lalu pada app.component.html ketikkan kodingan seperti dibawah ini<br>

![no10](https://user-images.githubusercontent.com/62318532/88652547-313f0500-d0f5-11ea-9198-8209333410f1.png)<br>

11. Memasukkan komponen Card, List,Icon dan menu kedalam app.module.ts<br>

![no11](https://user-images.githubusercontent.com/62318532/88652561-3439f580-d0f5-11ea-815b-10c3465dd231.png)<br>

12. Masukkan image yang akan ditampilkan pada project di bagian bagian src/assets<br>

![no12](https://user-images.githubusercontent.com/62318532/88652572-369c4f80-d0f5-11ea-9baa-bf530a1f14f1.JPG)<br>

13. Lalu pada app.component.html tambahkan kodingan seperti ini:<br>

![no13](https://user-images.githubusercontent.com/62318532/88652580-39974000-d0f5-11ea-89ab-3303efa7b64a.png)<br>

14. Tambahkan Button untuk detail, edit dan delete<br>

![no14](https://user-images.githubusercontent.com/62318532/88652586-3c923080-d0f5-11ea-9c56-6811d7ce321f.png)<br>

15. Tambahkan code pada app.component.css<br>

![no15](https://user-images.githubusercontent.com/62318532/88652601-4156e480-d0f5-11ea-808c-dfe116cfb1ca.png)<br>

16. Tambah kode pada index.html seperti ini:<br>

![no16](https://user-images.githubusercontent.com/62318532/88652604-43b93e80-d0f5-11ea-9001-da63793702d3.png)<br>

17. Tampilannya akan seperti ini<br>

![no17](https://user-images.githubusercontent.com/62318532/88652613-47e55c00-d0f5-11ea-8a3f-55e4fbd19d1e.png)<br>

18. Buat halaman login yaitu ketikkan ng generate component login<br>

![no18](https://user-images.githubusercontent.com/62318532/88652697-6186a380-d0f5-11ea-93ff-5231ec047e0d.png)<br>

19. Tambahkan module matFormField, MattInput dan MatTable pada app.component.ts<br>

![no19](https://user-images.githubusercontent.com/62318532/88652707-63506700-d0f5-11ea-954c-8a5e84626e52.png)<br>


20. Ketikkan pada halaman login.component.html<br>

![no20](https://user-images.githubusercontent.com/62318532/88653128-deb21880-d0f5-11ea-80d8-7ca294d595e6.png)<br>

21. pada login.component.css<br>

![no21](https://user-images.githubusercontent.com/62318532/88653140-e376cc80-d0f5-11ea-9824-0a03adbe51eb.png)<br>

22. Lalu routing module pada app.routing.ts seperti dibawah ini:<br>

![no22](https://user-images.githubusercontent.com/62318532/88653147-e4a7f980-d0f5-11ea-9891-def03f365e56.png)<br>

23. Tampilan Login seperti ini<br>

![no23](https://user-images.githubusercontent.com/62318532/88653151-e70a5380-d0f5-11ea-934d-981e0d227311.png)<br>

24. nanti kita akan tambah pada login.component.ts seperti dibawah ini, untuk bisa masuk ke halaman maka kita harus mengetikkan username dan password yang benar yaitu username=admin dan passwor=admin<br>

![no24](https://user-images.githubusercontent.com/62318532/88653159-e8d41700-d0f5-11ea-8dd5-8d189ba7c05a.png)<br>

25. Selanjutnya buat halaman tambah data yaitu dengan mengetikkan perintah ng g c tambah-data, seperti berikut ini<br>

![no25](https://user-images.githubusercontent.com/62318532/88653162-ea054400-d0f5-11ea-8310-fa15969bab43.png)<br>

26. import module tambah data pada app.module.ts<br>

![no26](https://user-images.githubusercontent.com/62318532/88653171-ec679e00-d0f5-11ea-82b6-7bd4b9b111af.png)<br>

![no26,2](https://user-images.githubusercontent.com/62318532/88653165-ebcf0780-d0f5-11ea-81e8-dd6c06015a4a.png)<br>

27. ketikkan pada tambah-data.component.html<br>

![no27](https://user-images.githubusercontent.com/62318532/88653180-ef628e80-d0f5-11ea-8fd3-4b14dafca367.png)<br>

![no27,2](https://user-images.githubusercontent.com/62318532/88653175-ee316180-d0f5-11ea-88d7-a7d04f27f985.png)<br>

28. pada tambah-data.component.css<br>

![no28](https://user-images.githubusercontent.com/62318532/88653189-f1c4e880-d0f5-11ea-95b5-b1371f1c9d13.png)<br>

29. Menambahkan perintah untuk menampilkan dialog dengan cara menambahkan kode pada file app.component.ts<br>

![no29](https://user-images.githubusercontent.com/62318532/88653195-f38eac00-d0f5-11ea-86b9-64f01431ac91.JPG)<br>

30. serta tambahkan codingan pada app.component.ts seperti tampilan dibawah ini:<br>

![no30](https://user-images.githubusercontent.com/62318532/88653201-f5f10600-d0f5-11ea-93fb-338ada29b9d5.png)<br>

31. Tambahkan codingan pada button tambah data siswa<br>

![no30](https://user-images.githubusercontent.com/62318532/88653201-f5f10600-d0f5-11ea-93fb-338ada29b9d5.png)<br>

32. Ini adalah tampilan tambah data siswa baru<br>

![no32](https://user-images.githubusercontent.com/62318532/88653718-a19a5600-d0f6-11ea-9d77-d1cd5396b462.png)<br>

33. Selanjutnya kita buat halaman untuk detail data yaitu ketikkan perintah ng g c detail-data pada comand promt<br>

![no33](https://user-images.githubusercontent.com/62318532/88653779-b70f8000-d0f6-11ea-9f07-85013fc8ab79.png)<br>

34. Pada detail-data.component.html ketikklah seperti berikut ini:<br>

![no34](https://user-images.githubusercontent.com/62318532/88653842-cbec1380-d0f6-11ea-8485-593c2ec50e85.png)<br>

35. Pada detail-data.component.css<br>

![no35](https://user-images.githubusercontent.com/62318532/88653887-d9090280-d0f6-11ea-8eb6-d3cb4a4cb181.JPG)<br>

36. Tambahkan module DetailDataComonent pada app.component.ts<br>

![no36](https://user-images.githubusercontent.com/62318532/88653913-df977a00-d0f6-11ea-92dc-20acbb874e44.JPG)<br>

37. Tambah function detail()<br>

![no37](https://user-images.githubusercontent.com/62318532/88653916-e1f9d400-d0f6-11ea-9359-3e2c32f4a713.png)<br>

38. Pada app.component.html bagian button detail kita tambahkan function detail()<br>

![no38](https://user-images.githubusercontent.com/62318532/88653929-e7571e80-d0f6-11ea-9195-c6da5b6ea0c6.png)<br>

39. Berikut ini adalah tampilan untuk detail datanya<br>

![no39](https://user-images.githubusercontent.com/62318532/88653917-e2926a80-d0f6-11ea-883e-142cc1b10d85.png)<br>

40. Selanjutnya kita membuat halaman dialog-konfirmasi ini untuk tampilan saat hapus data dengan perintah ng g c dialog-konfirmasi<br>

![no40](https://user-images.githubusercontent.com/62318532/88653939-eaeaa580-d0f6-11ea-9ad0-47528bebfb9e.png)<br>

41. Import DialogKonfirmasi Component ke app.module.ts serta tambahkan kode untuk function Konfirmasihapus()<br>

42. ketikkan kode pada dialog-konfirmasi.component.ts<br>

![no42](https://user-images.githubusercontent.com/62318532/88654858-23d74a00-d0f8-11ea-824f-1a721d8e4d46.png)<br>

43. pada dialog-konfirmasi.component.css<br>

![no43](https://user-images.githubusercontent.com/62318532/88654872-276ad100-d0f8-11ea-9ab9-6cc71de2864e.JPG)<br>

44. pada dialog-konfirmasi.component.ts buat function knfirmasi()<br>

![no44](https://user-images.githubusercontent.com/62318532/88654891-2c2f8500-d0f8-11ea-9fd8-1876930caf35.png)<br>

45. Berikut adalah tampilan untuk dialog konfirmasi hapus data<br>

![no45](https://user-images.githubusercontent.com/62318532/88654898-2df94880-d0f8-11ea-9733-500ff3e930dc.JPG)<br>

46. sebelum menyambungkan dengan server kita buat REST-API dengan ci4 terlebih dahulu langkah - langkahnya seperti di bawah ini:<br>
* kita download framewor CI4 terlebih dahulu, jika sudah selsai download kita ekstrak dan letakkan ile ci4 ke dalam folder xampp/htdocs<br>
* lalu kita jalankan dengan perintah php spark serve, untuk mengetahui ci4 kita sudah berjalan 
* kita ketikkan php spark migrate:create kontak<br>

![c](https://user-images.githubusercontent.com/62318532/88656545-b24ccb00-d0fa-11ea-9e35-c655030dd7a4.png)<br>

* sehingga terbentuk File 2020-07-26-164300_Kontak.php  pada folder database/migration, lalu isilah dengan kodingan seperti tampilan dibawah ini<br>

![d](https://user-images.githubusercontent.com/62318532/88656553-b4af2500-d0fa-11ea-96b0-a51767064c7b.png)<br>

* Kita buka phpMyAdmin, dan buat database baru mykontak<br>

![e](https://user-images.githubusercontent.com/62318532/88656569-b842ac00-d0fa-11ea-915f-68df080a9a17.png)<br>

* Kembali lagi ke CI4, buat file Kontak_model.php, lalu tulisalh kode seperti dibawah ini:<br>

![f](https://user-images.githubusercontent.com/62318532/88656577-baa50600-d0fa-11ea-85c6-326822400685.png)<br>

* Pada file app/config/validation.php buatlah validasinya<br>

![v1](https://user-images.githubusercontent.com/62318532/88656751-ffc93800-d0fa-11ea-8334-aa3cbf54034c.png)<br>

![v2](https://user-images.githubusercontent.com/62318532/88656802-12437180-d0fb-11ea-8b83-371fcb8effb7.png)<br>

* Buat file baru pada Controller/Kontak.php, lalu isikan kode seperti ini:<br>

![k1](https://user-images.githubusercontent.com/62318532/88657140-a4e41080-d0fb-11ea-96e6-fe3b8a0e0504.png)<br>

![k2](https://user-images.githubusercontent.com/62318532/88657248-d230be80-d0fb-11ea-8b74-8d0099ea7503.png)<br>

* Kita isi table kontak kita terlebih dahulu<br>

![k3](https://user-images.githubusercontent.com/62318532/88657152-a9a8c480-d0fb-11ea-84dc-b99863809be5.png)<br>

* Lalu kita tes dengan mengetikkan http://localhoost/Kontak/Create<br>

![cek1](https://user-images.githubusercontent.com/62318532/88657580-597e3200-d0fc-11ea-8d43-4d926963ac12.png)<br>


![cek1,2](https://user-images.githubusercontent.com/62318532/88657569-55521480-d0fc-11ea-99ca-1af7f733f80a.png)<br>

* Atau bisa juga kita cek si aplikasi postman seperti ini<br>

![cek3,2](https://user-images.githubusercontent.com/62318532/88657584-5b47f580-d0fc-11ea-9949-22651dc458e4.png)<br>

![cek3](https://user-images.githubusercontent.com/62318532/88657600-600ca980-d0fc-11ea-983d-9181d572e0af.png)<br>

* Selanjutnya kita buat function show<br>

![show1](https://user-images.githubusercontent.com/62318532/88658474-b29a9580-d0fd-11ea-8c0a-7b5863218458.png)<br>

* Lalu kita tes coba lihat data Kontak dengan id 1 dengan mengetikkan perintah http://localhoost/Kontak/show/1 maka akan muncul data dengan id 1<br>

![show2](https://user-images.githubusercontent.com/62318532/88658558-d3fb8180-d0fd-11ea-88ea-b0a691a2cd71.png)<br>


* Lalu kita tes coba lihat data Kontak dengan id 2 dengan mengetikkan perintah http://localhoost/Kontak/show/2 maka akan muncul data dengan id 2<br>

![show3](https://user-images.githubusercontent.com/62318532/88658574-da89f900-d0fd-11ea-83c1-5b641e89bd36.png)<br>

* Selanjutnya buat function delete<br>

![del1](https://user-images.githubusercontent.com/62318532/88659099-b24eca00-d0fe-11ea-91c4-d1d0ec4158fc.png)<br>

* Coba kita cek, contoh kita delete id 3 dengan perintah http://localhoost/Kontak/delete/3 <br>

![del2](https://user-images.githubusercontent.com/62318532/88659106-b5e25100-d0fe-11ea-8824-03f34f1ba5fe.png)<br>

* Maka data dengan id 3 sudah terhapus<br>

![del3](https://user-images.githubusercontent.com/62318532/88659109-b7137e00-d0fe-11ea-8140-b648d002daef.png)<br>

47. Untuk menyambungkan dengan rest api diatas ada masalah saat disambungkan dengan project angular AplikasiCRUD sehingga saya akhirnya menyambungkan dengan Codeigniter3 bukualamat kemarin sebagai rest apinya, tapi rest api CI4 yang sudah saya buat saya push di github<br>

48. . Kita akan membuat pengaturan pada aplikasi Angular agar terhubung dengan API Codeigniter. Ikuti langkah berikut untuk melakukan pengaturan koneksi HTTP pada angular. Pertama, kita perlu untuk memasang modul HTTP pada app.module.ts seperti tampak pada kode berikut:<br>

![no48](https://user-images.githubusercontent.com/62318532/88654908-305ba280-d0f8-11ea-81d5-089ee363b44a.png)<br>

49. Berikutnya adalah membuat api.service.ts dengan menjalankan perintah berikut ini melalui terminal.
Perintah ng g service api akan menciptakan dua file yaitu api.service.spec.ts dan api.service.ts. Tuliskan kode berikut ini pada file api.service.ts.<br>

![no49](https://user-images.githubusercontent.com/62318532/88655155-90eadf80-d0f8-11ea-9ae7-ad7b8131eba2.png)<br>

![no49,1](https://user-images.githubusercontent.com/62318532/88654917-3487c000-d0f8-11ea-8d98-0513f62cbccb.png)<br>


50. Setelah itu, memanggil data pada server melalui komponen app.component.ts. Tambahkan kode berikut ini pada file app.component.ts.<br>

![no50](https://user-images.githubusercontent.com/62318532/88655231-acee8100-d0f8-11ea-9f97-d323ea7faa9a.png)<br>

51. Buka browser dan cek statusnya, maka akan muncul tampilan seperti ini<br>

![no51](https://user-images.githubusercontent.com/62318532/88655260-b546bc00-d0f8-11ea-9ce5-ad316c0be7e1.png)<br>

52. Menampilkan Data pada Aplikasi Angular<br>

![no52](https://user-images.githubusercontent.com/62318532/88655273-ba0b7000-d0f8-11ea-853a-0b2e7da9e28f.png)<br>

Pada tahap ini kita akan menampilkan data yang tersedia pada API pada daftar alamat yang sudah kita buat sebelumnya di aplikasi Angular. Ikuti langkah berikut:
Pertama, update file api.service.ts sehingga menjadi seperti kode berikut:<br>
53. Pada app.components.ts<br>

![no53](https://user-images.githubusercontent.com/62318532/88655278-bbd53380-d0f8-11ea-8d56-82e0b0a228d7.png)<br>

54. Gambar di atas adalah respon data yang dihasilkan oleh fungsi getData(). Selanjutnya, kita akan tampilkan hasil tersebut pada User Interface daftar siswa yang sudah dibuat sebelumnya.<br>

![no54](https://user-images.githubusercontent.com/62318532/88655294-bed02400-d0f8-11ea-9dcf-7b580b3ebd82.png)<br>

55. update file app.component.html sehingga seperti pada kode berikut:
Kode *ngFor="let item of dataSiswa" yang ada pada tag list-item akan melakukan perulangan sepanjang data dataSiswa yang merupakan hasil dari pembacaan data pada server. Coba lakukan penambahan data pada server, maka secara otomatis data akan tampil pada list yang sudah dibuat.<br>

![no55](https://user-images.githubusercontent.com/62318532/88655314-c55e9b80-d0f8-11ea-9784-60e3116f689d.png)<br>

56. Menambahkan data baru, Pertama, buka kembali file api.service.ts dan sesuaikan kode sehingga menjadi seperti dibawah ini:<br>

![no56](https://user-images.githubusercontent.com/62318532/88655320-c7285f00-d0f8-11ea-824c-8362eaec9c5f.png)<br>

57. pada tambah-data.component.ts
58. Tambah module Formsmodul pada app.module.ts<br>
59. Pada file tambah-data.component.html tambahkan kodingannya seperti ini<br>

![no59](https://user-images.githubusercontent.com/62318532/88655553-1bcbda00-d0f9-11ea-9e50-4ef5b5fb5936.png)<br>

![no59,2](https://user-images.githubusercontent.com/62318532/88655536-18d0e980-d0f9-11ea-8023-e42c6158b91f.png)<br>

60. Membuat List Daftar siswa Otomatis Diperbarui, menampilkan data Pertama, sesuaiakan trigger pada tombol yang membuka dialog detail data pada file app.component.html.<br>

![no60](https://user-images.githubusercontent.com/62318532/88655635-3a31d580-d0f9-11ea-9d59-7a7e7302be09.png)<br>

61. pada app.component.ts sesuaikan dengan kodingan dibawah ini<br>

![no61](https://user-images.githubusercontent.com/62318532/88655648-3ef68980-d0f9-11ea-8151-e929fdf06618.png)<br>

62. pada detail-data.components.ts sesuaikan dengan dibawah ini:<br>

![no62](https://user-images.githubusercontent.com/62318532/88655654-40c04d00-d0f9-11ea-8973-15c45505b13b.png)<br>

63. tabahkan pada detail-data.component.html<br>

![no63](https://user-images.githubusercontent.com/62318532/88655664-428a1080-d0f9-11ea-8d3f-6aff77cd7f26.png)<br>

64. ini tampilannya<br>

<br>

65. Untuk memperbarui data atau mengatur bagian eedit, Pertama, buka file app.component.html dan pastikan tombol Edit Data sudah memuat perintah untuk membuka dialog, dilengkapi dengan parameter item (edit (item)).<br>

![no65](https://user-images.githubusercontent.com/62318532/88655671-46b62e00-d0f9-11ea-8983-c99ac0c1dc06.png)<br>

66. pada app.component.ts sesuaikan dengan dibawah ini<br>

![no66](https://user-images.githubusercontent.com/62318532/88655688-4e75d280-d0f9-11ea-8f6f-05578f7a03f2.png)<br>

67. pada tambah-data.component.ts<br>

![no67](https://user-images.githubusercontent.com/62318532/88655695-50d82c80-d0f9-11ea-8cdd-5a97e5fe9c02.png)<br>

68. Pada api.services.ts<br>

![no68](https://user-images.githubusercontent.com/62318532/88655706-533a8680-d0f9-11ea-8563-39dbe16ab1ef.png)<br>

69 Tampilan edit data yang sudah tersambung dengan server<br>

![no69](https://user-images.githubusercontent.com/62318532/88655716-55044a00-d0f9-11ea-89ac-e09feada8f5a.png)<br>

70. Selanjutnya menghapus data, Untuk menambahka fungsi penghapusan data, kita perlu untuk melakukan modifikasi pada app.component.ts. Sesuaikan kode sehigga menjadi seperti berikut:<br>

![no70](https://user-images.githubusercontent.com/62318532/88655733-59c8fe00-d0f9-11ea-9188-ce63111ed914.png)<br>

71. Tambah pada api.servis.ts<br>

![no71](https://user-images.githubusercontent.com/62318532/88655952-bc21fe80-d0f9-11ea-873c-b58354f956ae.png)<br>

72. Pastikan perintah hapus pada tombol sudah dilengkapi dengan paramter id data.<br>

![no72](https://user-images.githubusercontent.com/62318532/88655968-c0e6b280-d0f9-11ea-9bec-4cd959d53c2e.png)<br>

73. Tampilan hapus<br>

![no73](https://user-images.githubusercontent.com/62318532/88655975-c2b07600-d0f9-11ea-802f-d2299fe060b8.JPG)<br>






