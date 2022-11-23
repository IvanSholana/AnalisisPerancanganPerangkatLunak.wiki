# Sistem Informasi

![](https://mastahbisnis.com/wp-content/uploads/2020/03/Sistem-Informasi.jpg)

Sistem informasi terdiri dari 2 kata, yaitu sistem dan informasi. 
1. `Sistem` adalah kumpulan dari komponen atau element seperti sub program yang bekerja bersama untuk mencapai sebuah tujuan. Dalam sebuah sistem haruslah memiliki `input` dan menghasilkan `output` guna mencapai tujuan yang diinginkan. 
2. `Informasi` adalah data yang telah diolah sehingga memiliki nilai dan makna yang dapat diambil dan dapat digunakan untuk menentukkan sebuah keputusan.
Sehingga dari 2 definisi di atas, maka dapat disimpulkan `Sistem Informasi` adalah sebuah sistem yang terdiri dari banyak subsistem yang bekerja untuk melakukan pengolahan data (mengumpulkan,memfilter,mendistribusu) sebagai input dan menghasilkan informasi sebagai untut guna tujuan pengambilan keputusan dari sebuah organisasi.

Sebuah sistem informasi terdiri dari 6 komponen, yaitu : Hardware, Software, Database, Orang, Jaringan Komputer, dan Prosedur.

![image](https://user-images.githubusercontent.com/94579033/203438343-50b9ec67-478e-457a-b4d2-35cc4b6c93f8.png)

1. `Hardware` adalah seluruh perangkat keras yang digunakan untuk melakukan pengolahan data, seperti komputer dan printer.
2. `Software` adalah seluruh perangkat lunak yang digunakan untuk melakukan pengolahan data.
3. `Database`adalah sebuah metode untuk melakukan penyimpanan dan pengolahan sekumpulan data.
4. `Prosedur` adalah seluruh aturan yang digunakan untuk mengatur jalannya proses kerja seluruh komponen dalam mencapai tujuan sehingga output yang dihasilkan sesuai dengan yang diinginkan.
5. `Orang` adalah seluruh pihak yang terlibat dan bertanggungjawab dalam melakukan pengolahan data dan informasi untuk mencapai sebuah tujuan yang diinginkan. 
6. `Jaringan Komputer` sebuah sistem yang berguna untuk menghubungkan _data resource_ atau antar pengguna sehingga _data resource_ dapat diakses secara bersama sama oleh banyak personil sekaligus.
# Arsitektur Informasi
Sebuah perencanaan dan pemetaan kebutuhan informasi di dalam sebuah organisasi dengan memadukan kebutuhan informasi dengan komponen-komponen sistem informasi untuk mencapai tujuan yang telah ditetapkan. Menurut arsitektur teknologinya, arsitektur informasi dibagi menjadi 3 : 
1. `Arsitektur Tersentralisasi`
Arsitektur informasi atau pelayanan informasi yang dikelolah secara terpusat dengan `mainframe` sebagai pusatnya. `Mainframe` merupakan komputer berukuran besar untuk menunjang keperluan penyimpanan dan pengolahan data berukuran besar dengan ribuan terminal dan melibatkan jutaan transaksi. 

   ![image](https://user-images.githubusercontent.com/94579033/203442274-191c72a0-df9d-4448-9aab-587965a21cda.png)

2. `Arsitektur Desentralisasi`
Merupakan kebalikan dari arsitektur tersentralisasi, pada arsitektur ini pemrosesan data dilakukan oleh sejumlah komputer yang tersebar pada berbagai lokasi dan dihubungkan oleh sarana telekomunikasi sehingga tiap-tiap komputer dapat melakukan interaksi satu sama lain.

   ![image](https://user-images.githubusercontent.com/94579033/203442804-f09f98a2-ab44-4bf9-af1f-4756be56de07.png)

3. `Arsitektur Client Server` 
Pada `arsitektur client server` penyimpanan database dilakukan oleh server sedangkan untuk melakukan pengolahan database di dalam server dilakukan oleh _client_. Server sendiri merupakan sistem yang melakukan penyimpanan dan menyediakan data ketika diminta oleh _client_, sedangan _client_ merupakan sistem yang melakukan pengolahan data dengan cara meminta data dan layanan ke _server_.

   ![image](https://user-images.githubusercontent.com/94579033/203447417-cdee3b73-e331-46b8-897e-c27c8d63b5bb.png)

# Hirarki Sistem Informasi
1. Transaction Processing System, merupakan sistem informasi yang bekerja sebagai pintu utama atau tahap awal dalam melakukan pengumpulan dan pengelolahan data dalam suatu organisasi. Transaction Processing System bekerja dengan berinteraksi langsung dengan sumber data seperti konsumen secara teratur dan kontinue untuk mengumpulkan dan menyiapkan keperluan sistem informasi yang lain. Pada transaction processing system, jumlah data yang diproses sangat besar sehingga sistem informasi ini memerlukan penyimpanan yang besar pula, selain besar data pada proses ini juga teratur karena data-data pada proses ini memiliki standard dan format yang telah ditentukan. Kemudian selain memiliki jumlah data yang besar, level kerincian data yang dikumpulkan pada proses ini juga tinggi.
2. Management Information System, merupakan sistem informasi yang bekerja untuk membantu dalam pengambilan sebuah keputusan demi menyelesaikan masalah yang tersruktur, kebutuhan analisis, dan visualisasi. Pada management information system, informasi yang disimpan bersifat benar dan dapat diakses oleh semua user yang berhak ketika informasi tersebut dibutuhkan. Pengaksesan informasi secara bersama-sama ini dilakukan dengan cara berbagi database.
3. Excecutive Support System, merupakan sistem informasi yang digunakan untuk memberikan akses informasi kepada senior executive untuk membantu dalam pengambilan keputusan berdasarkan informasi yang disediakan baik itu informasi internal maupun eksternal yang relevan dengan tujuan perusahaan.

![image](https://user-images.githubusercontent.com/94579033/203456788-9e0f7ab1-d8f7-41a4-906a-1807ced16f1d.png)

# Konsep Pengembangan Sistem
Dalam melakukan pengembangan sebuah sistem, maka ada beberapa konsep dan tahapan yang dilalui.
1. Sistem analis melakukan analisis kepada kebutuhan _client_ dengan menggunakan pendekatan _what_. Dalam hal ini ditentukan domain dari aplikasi, layanan yang harus ada di dalam sistem, dan batasan-batasan dari sistem.
2. Desainer meembangun desain sesuai dengan kebutuhan _client_ yang telah disiapkan oleh sistem analis. Dalam hal ini, desain yang dibuat dalam bentuk UML, Class Diagram, dll.
3. Programmer melakukan develope sistem berdasarkan desain diagram kebutuhan _client_ yang telah dibuat oleh desasiner.
4. Setelah develope dari sistem selesai, maka dilakukan testing yang terdiri dari **testing sistem** dan **testing kebutuhan**. Hal ini dilakukan guna mengetahui apakah sistem yang telah dibuat telah sesuai dengn kebutuhan _client_.
 