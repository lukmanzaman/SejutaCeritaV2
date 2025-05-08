# Koleksi Otomatis Kekacauan Tertata

## Asal Mula Algoritma Akumulasi

Bartholomew "Barty" Bumble bukanlah seorang penimbun biasa. Tentu, rumahnya tampak seperti gudang ekspedisi yang baru saja mengalami ledakan internal yang sangat spesifik, tetapi Barty bersikeras ada metode dalam kegilaannya. Masalahnya, metode itu sering kali hanya bisa dipahami oleh Barty sendiri, dan bahkan itu pun hanya pada hari Selasa ketiga setiap bulan ganjil, jika angin bertiup dari barat laut. Ia tidak menimbun sembarang barang; ia adalah seorang *kolektor* spesialis. Spesialisasinya? Barang-barang yang kehilangan pasangannya, fungsinya, atau sekadar martabatnya. Kaus kaki kiri tanpa kanan, tutup panci tanpa panci, manual instruksi untuk perangkat yang sudah punah bahkan sebelum internet ditemukan.

Masalahnya, mencari barang-barang unik nan yatim piatu ini secara manual di lautan lelang daring adalah pekerjaan penuh waktu yang melelahkan. Barty merasa waktunya lebih baik dihabiskan untuk, katakanlah, menyusun tumpukan majalah bekas berdasarkan gradasi warna sampul atau merenungkan misteri mengapa sendok garpu selalu hilang lebih cepat daripada pisau. Maka, ia melakukan apa yang akan dilakukan oleh kolektor modern yang terhormat: ia menyewa seorang programmer.

Cuthbert Crumb adalah seorang pemuda dengan kacamata setebal dasar botol soda dan keyakinan yang goyah pada hukum termodinamika. Ia mendengarkan spesifikasi Barty dengan penuh perhatian (atau setidaknya menirukan ekspresi penuh perhatian dengan cukup baik). Barty menginginkan sebuah skrip otomatis, sebuah program kecil yang cerdas, yang akan menjelajahi internet, menemukan lelang untuk barang-barang spesifiknya (daftar itu sendiri memakan waktu tiga jam untuk dibacakan, melibatkan sub-kategori seperti "gagang pintu porselen retak motif bunga Krisan" dan "boneka beruang dengan satu mata kancing yang berbeda warna"), dan secara otomatis menawar hingga batas harga yang ditentukan.

Cuthbert, yang lebih terbiasa membuat skrip untuk mengotomatiskan pemesanan pizza atau mengganti semua kata "rapat" dengan "ritual pengorbanan kopi" di email kantornya, mengangguk perlahan. "Jadi... semacam bot belanja, tapi untuk... barang aneh?"

"Tepat!" seru Barty, hampir menjatuhkan tumpukan katalog perangko dari tahun 1978. "Sebut saja... `AutoAcquire Versi Satu Titik Nol`!"

Cuthbert menamakannya `barty_junk_grabber_v1.py`, tetapi tidak memberi tahu Barty. Ia mengerjakannya selama seminggu, didorong oleh kafein dan kebingungan eksistensial ringan. Tantangan utamanya adalah logika "pencarian barang serupa". Barty ingin skrip itu cukup pintar untuk mengenali barang yang *hampir* cocok dengan kriterianya. Cuthbert, dalam momen kelelahan pukul 3 pagi, mengimplementasikan algoritma kesamaan yang... agak liberal. Sangat, sangat liberal. Algoritma itu menganggap "kaus kaki kiri berbahan wol" cukup mirip dengan "karpet wol bekas dari Peru" atau "seekor llama yang membutuhkan potongan rambut".

## Ketika Logika Serupa Menjadi Liar

Skrip `AutoAcquire v1.0` (atau `barty_junk_grabber_v1.py`) diluncurkan pada suatu Senin pagi yang tenang. Awalnya, semua tampak normal. Email konfirmasi pembelian mulai masuk: satu kaus kaki ski ukuran 42, sebuah manual untuk mesin faks Panasonic KX-F90, tiga gagang laci kuningan kusam. Barty berseri-seri. Teknologi sungguh luar biasa.

Kemudian, Selasa datang. Dan Rabu. Dan seterusnya.

Pada hari Kamis, truk pengiriman pertama tiba. Isinya: 500 bola pingpong bekas, sebagian besar penyok. Barty mengerutkan kening. Ia tidak ingat memasukkan bola pingpong ke daftarnya. Mungkin "barang bulat kecil yang memantul" dianggap mirip dengan "kelereng edisi terbatas"?

Jumat membawa palet berisi patung-patung taman gnome yang hidungnya patah. Barty mulai curiga.

Sabtu adalah hari bencana. Tiga truk flatbed tiba serempak, membawa muatan yang terdiri dari:
1.  Sebuah perahu dayung bocor (dianggap mirip dengan "wadah kedap air yang kehilangan fungsinya").
2.  Sekitar 2.000 eksemplar novel roman picisan berjudul "Bisikan Hati di Pantai Berbatu" (dianggap mirip dengan "kertas bekas dengan cerita tercetak").
3.  Satu set lengkap armor samurai replika, minus helm (dianggap mirip dengan "pakaian pelindung yang tidak lengkap").

Rumah Barty, yang sebelumnya hanya penuh sesak, kini mulai meluap ke halaman depan. Tetangganya mulai berbisik. Petugas pos mengembangkan otot bisep hanya dari mengirimkan paket ke alamat Barty. Cuthbert Crumb, ketika dihubungi, hanya bergumam sesuatu tentang "variabel tak terduga dalam fungsi pencocokan fuzzy" sebelum menutup telepon dan tampaknya pindah ke negara lain tanpa meninggalkan alamat.

## Intervensi Birokrasi dan Keajaiban Ayam Karet

Brenda Fiddlesticks dari Departemen Tata Kota dan Kerapian Lingkungan tiba di depan rumah Barty seminggu kemudian, membawa clipboard dan ekspresi wajah seseorang yang baru saja diberitahu bahwa kopi kantor telah diganti dengan air rendaman kaus kaki bekas. Pemandangan yang menyambutnya—gunungan barang acak yang menjulang, dihiasi beberapa gnome tanpa hidung dan sesekali kilatan armor samurai—membuatnya terdiam selama beberapa menit.

"Tuan Bumble," Brenda memulai, suaranya tegang, "kami menerima... beberapa keluhan. Mengenai... estetika properti Anda."

"Estetika?" Barty balas bertanya, muncul dari balik tumpukan ban sepeda kempes. "Ini bukan sekadar estetika, Nona. Ini adalah kurasi! Koleksi! Sebuah arsip entropi!"

"Arsip Anda tampaknya menghalangi trotoar dan mungkin telah membentuk ekosistemnya sendiri," balas Brenda datar. "Ada laporan tentang seekor musang yang bersarang di dalam perahu dayung itu."

Percakapan mereka terganggu oleh bunyi sirene yang aneh dan terputus-putus dari pusat kota. Sirene itu melengking sebentar, batuk, lalu mati. Beberapa menit kemudian, mobil patroli polisi berhenti dengan derit rem. Sersan Miller yang tampak panik melompat keluar.

"Brenda! Barty! Gawat!" serunya. "Sistem Peringatan Darurat kota rusak! Ada badai besar mendekat, dan kami tidak bisa menyiarkan peringatan! Teknisi bilang ada komponen audio modulator frekuensi rendah yang rusak, barang antik, sudah tidak diproduksi lagi!"

Brenda dan Barty saling pandang. Teknisi kota menjelaskan bentuk komponen aneh itu – sebuah tabung karet kecil dengan diafragma internal yang spesifik. Deskripsi itu samar-samar familier bagi Barty.

"Tunggu sebentar," gumam Barty, matanya menyipit saat memindai gunung harta karunnya. Ia mulai menggali dengan semangat baru, mengabaikan Brenda dan Sersan Miller. Ia menyibak tumpukan keyboard tanpa beberapa tombol, menyingkirkan koleksi pembuka kaleng tanpa pemutar, hingga akhirnya tangannya mencengkeram sesuatu.

Dengan penuh kemenangan, ia mengangkat sebuah ayam karet kuning cerah yang tampak sedih, salah satu matanya hilang, dan yang terpenting, tidak bersuara saat dipencet. "Ini dia!" serunya. "Ayam Karet Model 'Squeaky Deluxe' Defect Produksi tahun 1998! Skrip saya membelinya minggu lalu karena dianggap mirip dengan 'mainan anak-anak rusak'!"

Teknisi kota, yang baru saja tiba, menatap ayam karet itu, lalu pada diagramnya, lalu kembali ke ayam karet itu. "Ya Tuhan," bisiknya. "Peluit internalnya... ukurannya... bahannya... persis sama dengan modulator yang rusak!"

Dalam adegan yang hanya bisa digambarkan sebagai absurditas heroik, ayam karet tanpa suara itu dibedah dengan hati-hati, peluit internalnya diambil dan dipasang ke Sistem Peringatan Darurat kota. Beberapa menit kemudian, sirene meraung kembali dengan kekuatan penuh, memperingatkan warga tentang badai yang mendekat, tepat pada waktunya.

Barty Bumble, sang penimbun otomatis, secara tidak sengaja telah menyelamatkan kota dengan koleksi sampahnya yang dikurasi oleh algoritma yang rusak. Brenda Fiddlesticks hanya bisa menggelengkan kepala, merobek surat peringatan resmi, dan memutuskan bahwa beberapa bentuk kekacauan mungkin memang memiliki tujuannya sendiri di alam semesta ini. Barty, sementara itu, sudah kembali ke komputernya, berpikir untuk sedikit menyetel parameter `AutoAcquire` – mungkin kali ini fokus pada pengumpulan pembungkus permen antik atau tutup botol soda dari negara-negara yang tidak ada lagi. Bagaimanapun, koleksi harus terus bertambah.

---
**Illustration:** "A slightly overwhelmed man, Bartholomew Bumble, standing proudly amidst a chaotic mountain of bizarre junk (broken gnomes, mismatched socks, old manuals, a leaky rowboat) spilling from his house onto the lawn, while a stern-looking council official holds a clipboard with a defeated expression, and in the foreground, a technician frantically installs the squeaker from a sad-looking rubber chicken into a complex piece of electronic equipment labeled 'Emergency Broadcast System'. The style should be whimsical, slightly cartoonish, and capture the organized chaos."