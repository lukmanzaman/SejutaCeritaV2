# Ketika Kursor Bertemu Karnivora

## Penemuan yang Sedikit Lembap

Bambang menemukan laptop itu saat menggali fondasi untuk kolam ikan koi yang, jujur saja, lebih merupakan upaya putus asa untuk menghindari revisi ke-17 logo klien daripada hasrat mendalam terhadap ikan hias. Benda itu aneh. Terlihat seperti laptop, terasa seperti laptop, tetapi memiliki tekstur dan aroma samar kapur barus purba dan tanah basah. Ajaibnya, setelah dijemur sebentar di atas *rice cooker* (teknik pengeringan elektronik standar Bambang), benda itu menyala.

Sistem operasinya minimalis, mungkin “DinoDOS 1.0”. Hanya ada satu file: `peliharaan_lucu.html`, dan sebuah folder berisi `gaya_reptil.css`. Sebagai seorang *web developer* yang rasa ingin tahunya hanya dilampaui oleh tingkat kafein dalam darahnya, Bambang langsung membukanya. Kode HTML-nya sederhana, hampir primitif. Hanya ada satu `div` dengan ID `spesimen_besar`.

“Struktur DOM yang payah,” gumam Bambang, jemarinya secara otomatis mengetik `code .` untuk membuka Visual Studio Code. “Tidak ada *semantic tags*, tidak ada ARIA *attributes*... siapa yang menulis ini? Zaman Batu?”

Iseng, dia membuka `gaya_reptil.css`. Kosong, kecuali sebuah komentar: `/* Jangan ubah warna latar belakang jadi merah. Serius. */`

Tentu saja, hal pertama yang dilakukan Bambang adalah mengetik:
```css
#spesimen_besar {
  background-color: #FF0000; /* Merah menyala, biar ngejreng */
  width: 100vw;
  height: 100vh;
  border: 5px dashed yellow; /* Sentuhan artistik */
}
```
Dia menekan Simpan. Di luar jendela, terdengar suara gemuruh rendah, seperti truk sampah raksasa sedang mencoba parkir paralel di gang sempit. Kemudian suara itu diikuti pekikan panik Bu RT dan gonggongan histeris anjing-anjing kompleks.

## Debugging Dinosaurus

Seekor Tyrannosaurus Rex setinggi rumah dua lantai kini berdiri canggung di tengah jalan perumahan Griya Asri Permai III, tampak sangat kesal dan, berkat imajinasi Bambang atau efek CSS yang aneh, sedikit memerah. Ia menggeram, sebuah suara yang membuat jendela bergetar dan hutang kartu kredit Bambang terasa semakin nyata.

“Oke,” kata Bambang pada dirinya sendiri, mengintip dari balik tirai bergambar nanas. “Mungkin komentar itu ada benarnya.” Dia buru-buru mengubah `background-color` menjadi `lightblue`. T-Rex di luar berhenti menggeram dan mulai melihat sekeliling dengan ekspresi bingung, seolah baru menyadari ia ketinggalan episode terbaru sinetron favoritnya.

Telepon Bambang berdering. Kliennya. “Mas Bambang! Itu tombol ‘Beli Sekarang’-nya kok geser 2 piksel ke kiri di browser Internet Explorer versi prasejarah? Harus *pixel perfect*, Mas!”

“Saya lagi ada... *bug fixing* skala besar, Pak,” jawab Bambang, matanya tertuju pada T-Rex yang kini mencoba menggaruk punggungnya menggunakan tiang listrik. “Ada elemen yang tidak terduga muncul dan merusak *layout*... secara harfiah.”

Seorang wanita berjas lab putih tiba-tiba muncul di depan pintu Bambang, terengah-engah. “Saya Profesor Agni dari Institut Paleontologi Terapan! Saya mendeteksi anomali Kretaseus di area ini! Apakah Anda yang bertanggung jawab atas *rendering* spesimen ini?”

Bambang hanya bisa menunjuk laptop fossil di mejanya. Profesor Agni menerjang maju. “Luar biasa! Kode sumber kehidupan prasejarah! Coba tambahkan `font-weight: bold;` pada rahangnya! Saya ingin lihat apakah gigitannya lebih kuat!”

“Prof, ini bukan simulasi!” protes Bambang. “Itu T-Rex asli!”

“Detail teknis!” balas Profesor Agni. “Yang penting, apakah *responsiveness*-nya bagus? Coba ubah *viewport*!”

Klien Bambang menelepon lagi. “Mas, websitenya sekarang malah jadi gambar dinosaurus! Ini bukan bagian dari *brief*!”

Di tengah kekacauan, Bambang melihat komentar lain di `gaya_reptil.css` yang tersembunyi di bawah seratus baris kode kosong: `/* P.S. Hindari penggunaan 'float'. Entah kenapa, properti itu bikin dia agak... mengambang? Dan jangan pernah atur 'padding' lebih dari 10px kecuali ingin dia marah soal ruang pribadi. Margin belum diuji. Semoga berhasil, penerusku. Salam dari Zaman Batu Digital. */`

“Float?” gumam Bambang. “Siapa yang masih pakai float di zaman sekarang?” Tapi jemarinya, yang lelah dan dikuasai *muscle memory* dari proyek-proyek lama, secara tidak sengaja mengetik:

```css
#spesimen_besar {
  float: left;
  margin-right: 20px; /* Biar rapi sama elemen lain? Elemen apa?! */
}
```

Di luar, T-Rex mulai berkedip-kedip seperti lampu neon rusak. Ia sedikit transparan, lalu solid lagi, lalu bergerak tersentak-sentak ke kiri, menabrak pagar rumah Pak RW seolah-olah itu adalah *div* lain yang menghalangi jalannya di *layout*.

“Oh tidak,” desah Bambang. “Dia jadi *buggy*.”

## Solusi Universal dan Sedikit Antiklimaks

T-Rex yang kini berperilaku seperti elemen web bermasalah mulai bergerak tak menentu menuju pusat kota, atau mungkin hanya mencoba membersihkan *cache*-nya dengan merusak beberapa mobil. Profesor Agni sibuk mencatat. “Fascinating! Interaksi *collision detection*-nya buruk sekali! Ini pasti *legacy code*!”

Klien Bambang mengirim pesan WhatsApp: “MAS BAMBANG ITU DINOSAURUSNYA MAKAN PAPAN REKLAME SAYA!”

Panik, Bambang teringat komentar soal *padding*. Jika *padding* kecil membuatnya marah soal ruang pribadi, mungkin *padding* besar akan membuatnya... sangat santai? Atau mungkin menghilang? Dia mengetik dengan kecepatan yang biasanya hanya muncul saat *deadline* tinggal 5 menit lagi.

```css
* {
  padding: 500px !important; /* Kasih ruang pribadi sebanyak-banyaknya */
  margin: auto !important; /* Coba tengahkan dia di... alam semesta? */
  display: none !important; /* Jurus pamungkas! */
  background-color: white !important; /* Jaga-jaga kalau display:none gagal */
}
```
Dia menambahkan `!important` di mana-mana, sebuah praktik yang biasanya dia caci maki, tapi situasi darurat membutuhkan solusi darurat (dan sedikit curang). Dia menekan Simpan.

Di luar, T-Rex berhenti berkedip. Ia melihat sekeliling sejenak, tampak sangat lega seolah baru saja diberi ruang gerak yang cukup di dalam *div* induknya, lalu lenyap begitu saja. Hening. Hanya suara sirine polisi di kejauhan dan Bu RT yang masih histeris soal pot bunga kesayangannya yang pecah.

Profesor Agni menjatuhkan buku catatannya. “Hilang? Tapi saya belum selesai mengukur *hex code* sisiknya!”

Telepon Bambang berdering. Kliennya. “Mas Bambang... websitenya sekarang... kosong. Putih semua. Tapi anehnya... saya merasa tenang. Damai. Ini... konsep baru ya? Minimalisme Zen?”

“Betul, Pak,” kata Bambang, suaranya bergetar. “Itu... *cutting-edge*. Sangat filosofis.”

Bambang menutup laptop fossil itu, membungkusnya dengan kantong plastik berlapis-lapis, dan menguburnya kembali di calon kolam ikannya, kali ini jauh lebih dalam. Dia memutuskan untuk berhenti jadi *freelancer* dan mungkin mencoba berternak lele saja. Setidaknya lele tidak bisa dikendalikan oleh CSS. Atau bisa? Dia bergidik. Mungkin lebih baik tetap dengan kode. Setidaknya kode tidak punya gigi sepanjang pisang.

Profesor Agni, sementara itu, mulai menulis draf proposal penelitian berjudul: "Analisis Heuristik Properti `display: none;` pada Makrofauna Kretaseus: Implikasi bagi Desain Antarmuka Paleontologis". Proposal itu ditolak mentah-mentah dengan catatan "kurang relevan dengan prioritas pendanaan saat ini". Dunia kembali normal, kecuali fakta bahwa Bambang sekarang selalu menambahkan `padding: 500px !important;` pada setiap elemen `body` di semua proyeknya. Untuk jaga-jaga.

---
**Illustration:** "A humorous scene where a giant, slightly pixelated T-Rex is awkwardly glitching and phasing like a bad web element (`float: left;` effect) in a suburban street, bumping into a garden gnome. A stressed web developer peeks from a window holding a steaming laptop that looks like a fossil, while an overly excited scientist in a lab coat tries to measure the T-Rex with a giant tape measure, ignoring the chaos."