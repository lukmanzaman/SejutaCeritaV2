# Properti Digital dan Janji Kertas Nasi

## Di Mana Piksel Bertemu Paragraf Hukum

Barnaby Klewang menatap layar komputernya dengan ekspresi yang biasanya hanya terlihat pada orang yang baru saja menyadari bahwa kunci mobilnya tertelan oleh seekor pelikan yang lewat. Di hadapannya terpampang sebaris kode CSS, sesuatu yang seharusnya mengatur tampilan sebuah halaman web—membuat teks berwarna biru, atau gambar melayang ke kanan, atau tombol tampak sedikit lebih... tombol. Namun, kode CSS spesifik ini, yang dikirim oleh pelanggan bernama Ibu Ratna Suminar, tampaknya memiliki ambisi yang jauh melampaui sekadar pewarnaan piksel.

Menurut email Ibu Ratna yang panjangnya menyaingi naskah drama tiga babak (lengkap dengan catatan kaki dan lampiran berisi foto kucingnya yang tidak relevan), CSS ini menyebabkan situs web toko kuenya berperilaku aneh. Bukan sekadar *bug* biasa, seperti teks tumpang tindih atau gambar yang kabur. Tidak. Situs web Ibu Ratna, menurutnya, kini menampilkan warna latar belakang yang berubah sesuai fase bulan (meskipun saat ini sedang bulan baru), dan deskripsi produk roti bolu kukusnya secara spontan menyusun ulang dirinya menjadi puisi haiku tentang kesepian eksistensial seekor bajing. Lebih buruk lagi, tombol "Beli Sekarang" kadang-kadang berubah menjadi tombol "Mungkin Nanti Saja, Kalau Tidak Hujan".

"Ini pasti tercakup dalam garansi!" tulis Ibu Ratna di akhir emailnya, dengan tiga tanda seru dan emoji kue mangkuk yang tampak mengancam.

Ah, garansi. Kata keramat di PT Solusi Digital Abadi Sejahtera (SDAS), tempat Barnaby bekerja di Departemen Dukungan Teknis Tingkat Pertama (yang secara tidak resmi dikenal sebagai "Palung Mariana Keluhan Pelanggan"). Garansi SDAS adalah sebuah mahakarya birokrasi yang legendaris. Dokumen setebal 800 halaman itu dicetak pada kertas daur ulang berkualitas rendah yang rapuh, diikat dengan benang kasur, dan ditulis dalam bahasa hukum yang begitu rumit sehingga para pengacara pun sering menyerah dan memutuskan untuk menekuni profesi yang lebih mudah, seperti menangkap belut dengan tangan kosong di tengah badai petir.

Barnaby menghela napas, suara yang mirip balon kempes perlahan. Ia membuka dokumen garansi digital (versi PDF yang, entah bagaimana, tetap terasa rapuh). Pasal 1 Ayat 3(b) menyatakan bahwa garansi mencakup "cacat intrinsik dalam sintaks kode CSS yang disediakan," tetapi pengecualian di Pasal 78 Ayat 12(k) sub-ayat (iv) menyatakan bahwa garansi tidak berlaku jika kode tersebut digunakan pada hari Selasa ketiga setiap bulan ganjil, atau jika server web ditenagai oleh kentang, atau jika pengguna akhir memiliki alergi terhadap warna magenta (#FF00FF).

## Investigasi di Lorong-Lorong Kode dan Kertas

"Ada masalah dengan CSS Ibu Ratna," kata Barnaby kepada Brenda Manopo, kepala Departemen Validasi Klaim Garansi dan Interpretasi Semantik Kontrak (DVKGISK). Kantor Brenda adalah sebuah kubikel kecil yang dijejali tumpukan kertas formulir berwarna pastel dan sebuah tanaman kaktus yang tampak depresi.

Brenda menyesuaikan kacamatanya yang tebal. "CSS, ya? Pasal 56 Ayat 9(c) menyebutkan bahwa 'perilaku tak terduga' tidak dijamin kecuali jika 'tak terduga' tersebut dapat direplikasi secara konsisten di setidaknya tiga peramban berbeda yang berjalan pada sistem operasi yang namanya mengandung huruf 'x', dan hanya jika suhu ruangan berada di antara 21,7 dan 22,3 derajat Celsius."

"Tapi warnanya berubah sesuai fase bulan, Brenda," Barnaby memelas. "Dan teksnya jadi puisi haiku."

"Fase bulan?" Brenda mengetuk-ngetukkan jarinya di dagu. "Itu tidak tercakup dalam Klausul Fenomena Astronomi di Pasal 112. Kecuali," matanya menyipit, "jika bulan tersebut adalah bulan buatan yang diluncurkan oleh pesaing bisnis Ibu Ratna untuk tujuan sabotase komersial, yang mana itu masuk ke Klausul Persaingan Tidak Sehat di Lampiran G, sub-bagian 'Perang Antariksa Skala Kecil'."

Barnaby memutuskan pendekatan yang berbeda. Ia kembali meneliti kode CSS dan HTML yang dikirim Ibu Ratna. CSS-nya sendiri tampak normal, membosankan bahkan. `body { background-color: #F5F5DC; }` seharusnya menghasilkan warna *beige* yang sopan, bukan palet warna kosmik. Namun, saat melihat kode HTML-nya, Barnaby menemukan sesuatu yang aneh. Tersembunyi di antara tag `<p>` dan `<div>` yang biasa, ada beberapa tag `<!-- legacy_hook_HR_mood_sensor_v2.7(DO_NOT_REMOVE_OR_WE_ALL_GET_FIRED) -->`.

Komentar HTML. Biasanya tidak berbahaya. Tapi yang ini terasa... signifikan. Dan sedikit mengancam.

Barnaby, didorong oleh campuran rasa ingin tahu dan keputusasaan, menggali lebih dalam ke sistem internal SDAS yang sudah usang. Ia menemukan arsip proyek lama dari awal tahun 2000-an, sebuah inisiatif kesehatan karyawan yang gagal total bernama "Proyek Harmoni Batiniah Melalui Sinergi Digital". Rupanya, SDAS pernah memasang sensor—di kursi kantor, di mesin kopi, bahkan di gagang pintu toilet—untuk memantau "kesejahteraan holistik" karyawan. Data ini, entah bagaimana, terhubung ke beberapa sistem *backend* kuno yang seharusnya sudah lama dinonaktifkan.

Dan *backend* kuno itu, karena alasan yang hilang dalam kabut waktu dan dokumentasi yang buruk, memiliki kemampuan untuk menyuntikkan *inline style* langsung ke *template* HTML situs web klien tertentu. Termasuk situs web toko kue Ibu Ratna.

## Penjelasan yang Tidak Menjelaskan Apapun

Barnaby kembali ke meja Brenda dengan penemuannya. "Jadi, begini," ia memulai, "warna latar belakang situs Ibu Ratna berubah bukan karena fase bulan, tapi karena suhu mesin kopi di lantai empat. Jika kopinya terlalu panas, warnanya jadi merah menyala. Jika terlalu dingin, jadi biru pucat. Dan puisi haiku itu... itu muncul setiap kali Pak Santoso dari akunting merasa stres karena laporan akhir bulan. Sensor di kursinya memicu *script* yang menata ulang teks paragraf terdekat menjadi format 5-7-5 suku kata."

Brenda mendengarkan dengan saksama, sesekali mengangguk. "Menarik," katanya setelah Barnaby selesai. "Sangat menarik. Tapi sayangnya, ini tidak mengubah status garansinya."

"Apa maksudmu?" tanya Barnaby.

"Garansi mencakup *kode CSS yang disediakan*," jelas Brenda, menunjuk dokumen garansi dengan ujung pulpennya. "Kode CSS Ibu Ratna secara teknis tidak cacat. Sintaksnya benar. Warnanya didefinisikan sebagai *beige*. Yang menyebabkan masalah adalah sistem sensor internal kita yang sudah usang dan sedikit gila yang menimpa CSS tersebut dengan gaya *inline* berdasarkan suasana hati Pak Santoso dan suhu minuman panas."

"Jadi... kita yang salah, tapi garansinya tidak berlaku?" Barnaby merasa otaknya mulai berasap.

"Tepat!" seru Brenda ceria. "Bukankah birokrasi itu indah? Namun," ia menambahkan, melihat ekspresi Barnaby, "kita bisa menawarkan Ibu Ratna solusi kompromi sesuai Pasal 345 Ayat 2(f): voucher diskon 10% untuk layanan 'Optimalisasi SEO Berbasis Astrologi' atau pasokan *file* gambar format GIF berukuran 1x1 piksel transparan seumur hidup."

Barnaby kembali ke mejanya, merasakan kekalahan yang mendalam namun anehnya juga tercerahkan. Ia mengetik email balasan untuk Ibu Ratna, menjelaskan dengan hati-hati bahwa masalahnya bukan pada CSS, melainkan pada "interaksi dinamis tak terduga dengan infrastruktur *legacy* internal perusahaan yang merespons fluktuasi lingkungan mikro-kantor." Ia memutuskan untuk tidak menyebutkan Pak Santoso atau mesin kopi. Ia juga melampirkan voucher untuk piksel transparan. Mungkin Ibu Ratna bisa menggunakannya untuk puisinya.

Di suatu tempat di kota, sebuah tombol "Beli Sekarang" berubah menjadi "Bagaimana Kalau Pesan Salad Saja?". Pak Santoso baru saja menumpahkan kopinya. Dan garansi SDAS, dalam keagungannya yang absurd, tetap tak tergoyahkan.

---
**Illustration:** "A frantic-looking office worker, Barnaby, sitting at a cluttered desk, staring in horror at a computer screen displaying a website where cake descriptions are rearranging themselves into haiku poetry. Beside the monitor, a ridiculously large, ancient-looking document labeled 'GARANSI' is tied with rough twine. In the background, dimly visible through a window, the moon is shown in the wrong phase, and a coffee machine is glowing faintly red. The overall style is slightly surreal and comedic."