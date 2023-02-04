## Introduction

### Latar Belakang
xyz.com adalah perusahan rintisan B2B yang menjual berbagai produk tidak langsung kepada end user tetapi ke bisnis/perusahaan lainnya. Sebagai data-driven company, maka setiap pengambilan keputusan di xyz.com selalu berdasarkan data. Setiap quarter xyz.com akan mengadakan townhall dimana seluruh atau perwakilan divisi akan berkumpul untuk me-review performance perusahaan selama quarter terakhir.

### Tugas dan Langkah
Sebagai seorang data analyst, kamu dimintai untuk menyediakan data dan analisa mengenai kondisi perusahaan bulan terakhir untuk dipresentasikan di townhall tersebut. (Asumsikan tahun yang sedang berjalan adalah tahun 2004).

Adapun hal yang akan direview adalah:
1. Bagaimana pertumbuhan penjualan saat ini?
2. Apakah jumlah customers xyz.com semakin bertambah?
3. Dan seberapa banyak customers tersebut yang sudah melakukan transaksi?
4. Category produk apa saja yang paling banyak dibeli oleh customers?
5. Seberapa banyak customers yang tetap aktif bertransaksi?

Langkah yang akan dilakukan:
1. Menggunakan klausa “Select … From …” untuk mengambil data di database
2. Menggunakan klausa Where dan Operator untuk menfilter data
3. Menggunakan “group by”dan fungsi aggregat untuk aggregasi penjualan dan revenue
4. Menggunakan “order by” untuk mengurutkan data
5. Menggunakan “union” untuk menggabungkan tabel data penjualan
6. Menggunakan “date and time function” dan fungsi text untuk data manipulation
7. Menggunakan subquery untuk menyimpan hasil sementara untuk digunakan kembali dalam query


## Pengenalan tabel

### Tabel yang Digunakan
Tabel yang akan digunakan pada project kali ini adalah sebagai berikut:
* Tabel Orders_1 : Berisi data terkait transaksi penjualan periode quarter 1 (Jan – Mar 2004)
* Tabel Orders_2 : Berisi data terkait transaksi penjualan periode quarter 2 (Apr – Jun 2004)
* Tabel Customer : Berisi data profil customer yang mendaftar menjadi customer xyz.com

![image](https://user-images.githubusercontent.com/63007054/216513093-617c8bc9-2814-4423-84ce-b6d13b716680.png)


### Memahami table
Sebelum memulai menyusun query SQL dan membuat Analisa dari hasil query, hal pertama yang perlu dilakukan adalah menjadi familiar dengan tabel yang akan digunakan. Hal ini akan sangat berguna dalam menentukan kolom mana sekiranya berkaitan dengan problem yang akan dianalisa, dan proses manipulasi data apa yang sekiranya perlu dilakukan untuk kolom – kolom tersebut, karena tidak semua kolom pada tabel perlu untuk digunakan.
* Mengecek tabel orders_1 : SELECT * FROM orders_1 limit 5;
* Mengecek tabel orders_2 : SELECT * FROM orders_2 limit 5;
* Mengecek tabel customer : SELECT * FROM customer limit 5;

Query:

![DQLab 18_02 (2)](https://user-images.githubusercontent.com/63007054/216514585-cfdcc291-a097-4af9-adce-907dfe2e68ee.JPG)

Hasilnya sebagai berikut:

![image](https://user-images.githubusercontent.com/63007054/216513249-7cef577c-6586-4d27-8852-917ec04a513f.png)


## Bagaimana Pertumbuhan Penjualan Saat Ini
Untuk mengetahui pertumbuhan penjualan maka dapat dilakukan dengan menghitung persentase penjualan bulan lalu dengan jumlah penjualan sebelumnya dan selisih pendapatan bulan terakhir dengan pendapatan periode sebelumnya:
* % Y (t) = jumlah (jumlah (t)) - jumlah (jumlah (t-1)) / jumlah (jumlah (t-1))
* % X (t) = jumlah (harga (t)) - jumlah (harga (t-1)) / jumlah (harga (t-1))


### Total Penjualan dan Revenue pada Quarter-1 (Jan, Feb, Mar) dan Quarter-2 (Apr,Mei,Jun)
1. Dari tabel orders_1 lakukan penjumlahan pada kolom quantity dengan fungsi aggregate sum() dan beri nama “total_penjualan”, kalikan kolom quantity dengan kolom priceEach kemudian jumlahkan hasil perkalian kedua kolom tersebut dan beri nama “revenue”.
2. Perusahaan hanya ingin menghitung penjualan dari produk yang terkirim saja, jadi kita perlu mem-filter kolom ‘status’ sehingga hanya menampilkan order dengan status “Shipped”.
3. Lakukan Langkah 1 &, 2 untuk tabel orders_2.

**Note**: Jangan lupa untuk mengakhiri setiap statement dengan titik koma (;) sehingga kedua statement dapat dijalankan bersamaan.

Query:

![DQLab 18_04 (2)](https://user-images.githubusercontent.com/63007054/216515085-793b0254-b358-4310-81fe-57f8294aade4.JPG)

Hasilnya sebagai berikut:

![image](https://user-images.githubusercontent.com/63007054/216515412-62a333e0-5f82-4c99-bbbe-e8249e4fd499.png)

### Menghitung persentasi keseluruhan penjualan
Kedua tabel orders_1 dan orders_2 masih terpisah, untuk menghitung persentasi keseluruhan penjualan dari kedua tabel tersebut perlu digabungkan:
1. Pilihlah kolom “orderNumber”, “status”, “quantity”, “priceEach” pada tabel orders_1, dan tambahkan kolom baru dengan nama “quarter” dan isi dengan value “1”. Lakukan yang sama dengan tabel orders_2, dan isi dengan value “2”, kemudian gabungkan kedua tabel tersebut.
2. Gunakan statement dari Langkah 1 sebagai subquery dan beri alias “tabel_a”.
3. Dari “tabel_a”, lakukan penjumlahan pada kolom “quantity” dengan fungsi aggregate sum() dan beri nama “total_penjualan”, dan kalikan kolom quantity dengan kolom priceEach kemudian jumlahkan hasil perkalian kedua kolom tersebut dan beri nama “revenue”.
4. Filter kolom ‘status’ sehingga hanya menampilkan order dengan status “Shipped”.
5. Kelompokkan total_penjualan berdasarkan kolom “quarter”, dan jangan lupa menambahkan kolom ini pada bagian select.

Query:

![DQLab 18_07 (2)](https://user-images.githubusercontent.com/63007054/216516701-5ff6ecbf-3fd6-4a1a-bd05-29bfe751921c.JPG)

Hasil kolom sebagai berikut:

![image](https://user-images.githubusercontent.com/63007054/216515805-dc343cfe-4b8e-495e-b0e6-869c67324c6f.png)

### Perhitungan Growth Penjualan dan Revenue
Untuk project ini, perhitungan pertumbuhan penjualan akan dilakukan secara manual menggunakan formula yang disediakan di bawah. Adapun perhitungan pertumbuhan penjualan dengan SQL dapat dilakukan menggunakan “window function” yang akan dibahas di materi DQLab berikutnya.
* %Growth Penjualan = (6717 – 8694)/8694 = -22%
* %Growth Revenue = (607548320 – 799579310)/ 799579310 = -24%


## Customer Analytics

### Apakah jumlah customers xyz.com semakin bertambah?
Penambahan jumlah customers dapat diukur dengan membandingkan total jumlah customers yang registrasi di periode saat ini dengan total jumlah customers yang registrasi diakhir periode sebelumnya.
1. Dari tabel customer, pilihlah kolom customerID, createDate dan tambahkan kolom baru dengan menggunakan fungsi QUARTER(…) untuk mengekstrak nilai quarter dari CreateDate dan beri nama “quarter”.
2. Filter kolom “createDate” sehingga hanya menampilkan baris dengan createDate antara 1 Januari 2004 dan 30Juni 2004.
3. Gunakan statement Langkah 1 & 2 sebagai subquery dengan alias tabel_b.
4. Hitunglah jumlah unik customers à tidak ada duplikasi customers dan beri nama “total_customers”.
5. Kelompokkan total_customer berdasarkan kolom “quarter”, dan jangan lupa menambahkan kolom ini pada bagian select.

Query:

![DQLab 18_10 (2)](https://user-images.githubusercontent.com/63007054/216516521-7d0824ae-c540-41bd-bd42-c25e0d2173c8.JPG)

Hasilnya sebagai berikut:

![image](https://user-images.githubusercontent.com/63007054/216516317-de60e5aa-690b-4fbc-b6d2-53b3523bc236.png)

### Seberapa banyak customers tersebut yang sudah melakukan transaksi?
Problem ini merupakan kelanjutan dari problem sebelumnya yaitu dari sejumlah customer yang registrasi di periode quarter-1 dan quarter-2, berapa banyak yang sudah melakukan transaksi.
1. Dari tabel customer, pilihlah kolom customerID, createDate dan tambahkan kolom baru dengan menggunakan fungsi QUARTER(…) untuk mengekstrak nilai quarter dari CreateDate dan beri nama “quarter”.
2. Filter kolom “createDate” sehingga hanya menampilkan baris dengan createDate antara 1 Januari 2004 dan 30 Juni 2004.
3. Gunakan statement Langkah A&B sebagai subquery dengan alias tabel_b.
4. Dari tabel orders_1 dan orders_2, pilihlah kolom customerID, gunakan DISTINCT untuk menghilangkan duplikasi, kemudian gabungkan dengan kedua tabel tersebut dengan UNION.
5. Filter tabel_b dengan operator IN() menggunakan 'Select statement langkah 4' , sehingga hanya customerID yang pernah bertransaksi (customerID tercatat di tabel orders) yang diperhitungkan.
6. Hitunglah jumlah unik customers (tidak ada duplikasi customers) di statement SELECT dan beri nama “total_customers”.
7. Kelompokkan total_customer berdasarkan kolom “quarter”, dan jangan lupa menambahkan kolom ini pada bagian select.

Query:

![DQLab 18_12 (2)](https://user-images.githubusercontent.com/63007054/216517135-0698040c-adbe-4de5-81a6-597e7663661d.JPG)

Hasilnya sebagai berikut:

![image](https://user-images.githubusercontent.com/63007054/216516962-5894845c-553e-4526-a107-041323ad67d6.png)

### Category produk apa saja yang paling banyak di-order oleh customers di Quarter-2?
Untuk mengetahui kategori produk yang paling banyak dibeli, maka dapat dilakukan dengan menghitung total order dan jumlah penjualan dari setiap kategori produk.
1. Dari kolom orders_2, pilih productCode, orderNumber, quantity, status.
2. Tambahkan kolom baru dengan mengekstrak 3 karakter awal dari productCode yang merupakan ID untuk kategori produk; dan beri nama categoryID.
3. Filter kolom “status” sehingga hanya produk dengan status “Shipped” yang diperhitungkan.
4. Gunakan statement Langkah 1, 2, dan 3 sebagai subquery dengan alias tabel_c.
5. Hitunglah total order dari kolom “orderNumber” dan beri nama “total_order”, dan jumlah penjualan dari kolom “quantity” dan beri nama “total_penjualan”.
6. Kelompokkan berdasarkan categoryID, dan jangan lupa menambahkan kolom ini pada bagian select.
7. Urutkan berdasarkan “total_order” dari terbesar ke terkecil.

Query:

![DQLab 18_14 (2)](https://user-images.githubusercontent.com/63007054/216517375-d4b7b9ad-a4c6-479f-89c0-ac40342d2f18.JPG)

Hasilnya sebagai berikut :

![image](https://user-images.githubusercontent.com/63007054/216517399-9f63bd3a-37f9-4256-8e12-41abc9339b51.png)

### Seberapa banyak customers yang tetap aktif bertransaksi setelah transaksi pertamanya?
Mengetahui seberapa banyak customers yang tetap aktif menunjukkan apakah xyz.com tetap digemari oleh customers untuk memesan kebutuhan bisnis mereka. Hal ini juga dapat menjadi dasar bagi tim product dan business untuk pengembangan product dan business kedepannya. Adapun metrik yang digunakan disebut retention cohort. Untuk project ini, kita akan menghitung retention dengan query SQL sederhana, sedangkan cara lain yaitu JOIN dan SELF JOIN akan dibahas dimateri selanjutnya.

Oleh karena baru terdapat 2 periode yang Quarter 1 dan Quarter 2, maka retention yang dapat dihitung adalah retention dari customers yang berbelanja di Quarter 1 dan kembali berbelanja di Quarter 2, sedangkan untuk customers yang berbelanja di Quarter 2 baru bisa dihitung retentionnya di Quarter 3.
1. Dari tabel orders_1, tambahkan kolom baru dengan value “1” dan beri nama “quarter”.
2. Dari tabel orders_2, pilihlah kolom customerID, gunakan distinct untuk menghilangkan duplikasi.
3. Filter tabel orders_1 dengan operator IN() menggunakan 'Select statement langkah 2', sehingga hanya customerID yang pernah bertransaksi di quarter 2 (customerID tercatat di tabel orders_2) yang diperhitungkan.
4. Hitunglah jumlah unik customers (tidak ada duplikasi customers) dibagi dengan total_ customers dalam percentage, pada Select statement dan beri nama “Q2”.

Query:

![DQLab 18_16 (2)](https://user-images.githubusercontent.com/63007054/216517740-4a8e772b-1c12-40fe-bea5-7ebbd213b9f7.JPG)

Hasilnya sebagai berikut :

![image](https://user-images.githubusercontent.com/63007054/216517837-80d03b72-f88f-4cd7-a8f4-c2a8e0cec472.png)


## Penutup

### Kesimpulan
Berdasarkan data yang telah kita peroleh melalui query SQL, Kita dapat menarik kesimpulan bahwa:
1. Performance xyz.com menurun signifikan di quarter ke-2, terlihat dari nilai penjualan dan revenue yang drop hingga 20% dan 24%.
2. Perolehan customer baru juga tidak terlalu baik, dan sedikit menurun dibandingkan quarter sebelumnya.
3. Ketertarikan customer baru untuk berbelanja di xyz.com masih kurang, hanya sekitar 56% saja yang sudah bertransaksi. Disarankan tim Produk untuk perlu mempelajari behaviour customer dan melakukan product improvement, sehingga conversion rate (register to transaction) dapat meningkat.
4. Produk kategori S18 dan S24 berkontribusi sekitar 50% dari total order dan 60% dari total penjualan, sehingga xyz.com sebaiknya fokus untuk pengembangan category S18 dan S24.
5. Retention rate customer xyz.com juga sangat rendah yaitu hanya 24%, artinya banyak customer yang sudah bertransaksi di quarter-1 tidak kembali melakukan order di quarter ke-2 (no repeat order).
6. xyz.com mengalami pertumbuhan negatif di quarter ke-2 dan perlu melakukan banyak improvement baik itu di sisi produk dan bisnis marketing, jika ingin mencapai target dan positif growth di quarter ke-3. Rendahnya retention rate dan conversion rate bisa menjadi diagnosa awal bahwa customer tidak tertarik/kurang puas/kecewa berbelanja di xyz.com.
