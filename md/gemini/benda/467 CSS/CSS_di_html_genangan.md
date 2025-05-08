# Kode Basah Trotoar Kering

### Departemen yang Lebih Lembap dari Seharusnya

Barnaby Pringgodigdo menatap layar komputernya dengan intensitas yang biasanya hanya diperuntukkan bagi negosiasi sandera atau upaya terakhir menjinakkan bom. Di layar, baris-baris kode CSS berkelip-kelip seperti kunang-kunang digital yang mabuk. Barnaby bekerja di Departemen Urusan Drainase dan Penanganan Genangan Metropolitan (DUDPGM), sebuah entitas pemerintah yang namanya saja sudah cukup untuk membuat orang menguap atau setidaknya memeriksa apakah sepatu mereka basah.

Masalahnya bukan sekadar *bug* biasa. Ini adalah *bug* yang memiliki konsekuensi hidrologis yang nyata dan sangat menjengkelkan. Secara spesifik, elemen `<div id="indikator-genangan-kota">` pada situs web resmi DUDPGM menolak untuk berperilaku. Alih-alih menampilkan grafik kecil nan sopan yang menunjukkan tingkat genangan aktual di berbagai penjuru kota (sebuah fitur yang, sejujurnya, tidak pernah benar-benar akurat atau dilihat siapa pun), elemen div tersebut malah... bocor. Tidak secara digital, tentu saja. Tapi secara harfiah.

Setiap kali Barnaby mencoba menerapkan gaya CSS tertentu—misalnya, `position: relative;` atau bahkan sesuatu yang polos seperti `padding: 10px;`—sebuah genangan air yang nyata, dingin, dan basah akan muncul entah dari mana di trotoar tepat di bawah jendela kantornya di lantai tiga. Genangan itu tidak besar, paling banter seukuran piring makan malam keluarga, tapi kehadirannya konstan, membingungkan, dan membuat Pak Bejo, petugas kebersihan gedung yang filosofis, menggerutu tentang "anomali presipitasi terlokalisir akibat pergeseran lempeng tektonik minor atau karma buruk kolektif penghuni gedung."

### Perang Melawan Kelembapan Sintaksis

"Sudah coba `display: none !important;`?" tanya suara dari belakang Barnaby. Itu Bu Sastroamidjojo, manajernya, seorang wanita yang mendekati teknologi dengan kewaspadaan seseorang yang berhadapan dengan kucing liar yang mungkin membawa penyakit eksotis.

"Sudah, Bu," desah Barnaby, mengklik panik pada keyboardnya. "Saat saya pakai itu, genangannya malah... beriak."

"Beriak?" Bu Sastro mengangkat alis. "Mungkin dia mencoba berkomunikasi, Barnaby. Seperti lumba-lumba. Coba tawarkan ikan digital?"

Barnaby memutuskan untuk mengabaikan saran tersebut demi kewarasan mentalnya sendiri. Ia mencoba properti lain: `z-index: -9999;`. Genangan di luar sedikit menyusut, tapi kemudian terdengar bunyi *'gluk'* samar dari pipa air di langit-langit kantor. Barnaby buru-buru menghapus baris itu.

Ia mulai mencurigai properti aneh yang ditinggalkan pengembang sebelumnya: `overflow: liquid;`. Itu bukan properti CSS standar. Sama sekali bukan. Mungkin itu hanya komentar yang salah ketik? Atau lelucon internal? Tapi setiap kali Barnaby mencoba menghapusnya, situs web akan menampilkan pesan kesalahan samar "Error 418: Saya Teko Teh" dan genangan di luar akan menggelegak sejenak.

Sementara itu, Pak Bejo muncul di pintu kantor Barnaby, membawa pel dan ekspresi wajah yang menyiratkan bahwa akhir dunia sudah dekat dan dimulai dari genangan misterius itu. "Mas Barnaby," katanya dengan nada muram, "Saya sudah periksa semua pipa di lantai ini. Tidak ada yang bocor. Saya juga sudah cek ramalan cuaca, katanya cerah berawan tanpa potensi hujan lokal apalagi super lokal persis di bawah jendela Mas."

"Saya tahu, Pak Bejo," kata Barnaby lelah. "Ini... masalah teknis."

"Teknis?" Pak Bejo memiringkan kepala. "Teknis seperti keran rusak atau teknis seperti portal ke dimensi air?"

Barnaby berharap itu hanya keran rusak.

### Momen Pencerahan (yang Agak Lembap)

Frustrasi, Barnaby memutuskan untuk melakukan sesuatu yang drastis: melacak sejarah *commit* kode tersebut di repositori internal DUDPGM, sebuah arsip digital yang serumit dan sekuno labirin Minotaur. Setelah berjam-jam menggali melewati komentar-komentar tak berguna ("menambahkan tombol biru"), pesan-pesan putus asa ("KENAPA INI TIDAK BEKERJA?!"), dan satu *commit* misterius berjudul "Implementasi Sinergi Hidro-Digital v0.1b (semoga berhasil)", Barnaby menemukan jawabannya.

Itu tersembunyi dalam sebuah dokumen PDF terkunci berlabel "CATATAN_INFRASTRUKTUR_DARURAT_JANGAN_DIBUKA_KECUALI_ANDA_SERIUS". Ternyata, beberapa tahun lalu, dalam sebuah episode penghematan anggaran yang legendaris, DUDPGM memutuskan untuk mengalihdayakan hosting server mereka ke sebuah perusahaan bernama "TeknoHijau Mandiri Sejahtera". Perusahaan ini, dalam upaya menggabungkan efisiensi biaya dengan kesadaran lingkungan yang salah kaprah, mengintegrasikan sistem pendingin server mereka dengan... tangki penampungan air hujan tua di atap gedung DUDPGM yang sudah bocor sejak zaman Belanda.

Entah bagaimana, sistem operasi server yang antik (yang tampaknya menafsirkan beberapa properti CSS sebagai perintah kontrol katup ledeng) telah menciptakan hubungan kausal yang mengerikan. Setiap kali CSS untuk `#indikator-genangan-kota` menyebabkan *rendering overflow* tertentu—kondisi yang secara tidak sengaja dipicu oleh hampir semua upaya Barnaby untuk memperbaikinya—server akan mengirim sinyal yang salah ke katup di tangki air hujan. Katup ini, yang kebetulan terletak persis di atas posisi vertikal jendela Barnaby, akan terbuka sedikit, melepaskan sejumlah kecil air hujan purba ke trotoar di bawah.

Properti `overflow: liquid;`? Itu bukan properti CSS. Itu adalah teriakan minta tolong dari pengembang sebelumnya, sebuah catatan putus asa yang disamarkan sebagai kode, berharap seseorang suatu hari nanti akan mengerti.

### Solusi Kering untuk Masalah Basah

Mengetahui penyebabnya adalah satu hal. Memperbaikinya adalah hal lain. Mengubah infrastruktur server dan sistem ledeng gedung jelas di luar lingkup pekerjaan Barnaby (dan mungkin memerlukan izin dari selusin departemen lain, doa restu leluhur, dan pengorbanan seekor kambing jantan digital).

Jadi, Barnaby melakukan hal terbaik berikutnya: solusi paling absurd yang bisa dia pikirkan.

Dia tidak mencoba memperbaiki *rendering overflow*. Sebaliknya, dia memastikan elemen `#indikator-genangan-kota` *selalu* dirender dengan benar, tanpa *overflow* sedikit pun. Caranya? Dia mengubah konten div tersebut sepenuhnya. Alih-alih grafik data genangan yang rumit, dia memasukkan gambar JPEG besar bergambar matahari tersenyum cerah di langit biru. Di bawah gambar itu, dengan font kecil dan hampir tak terlihat, dia menambahkan teks: *"Peringatan: Data tingkat genangan saat ini tidak tersedia karena kondisi atmosfer mikro yang tidak terduga dan sangat terlokalisir pada sepetak trotoar spesifik di bawah jendela ini. Kami mohon maaf atas ketidaknyamanan ini dan sarankan Anda membawa payung... atau tidak."*

Dia menekan 'Simpan'. Dia mengunggah perubahan. Dia menahan napas.

Di luar jendela, genangan air itu bergidik untuk terakhir kalinya, lalu surut perlahan, meninggalkan bercak basah yang menguap cepat di bawah sinar matahari sore yang sebenarnya. Bunyi *'gluk'* dari pipa berhenti.

Bu Sastroamidjojo menepuk pundaknya. "Kerja bagus, Barnaby! Akhirnya Anda berhasil menyelaraskan algoritma dengan kelembapan ambient. Sangat proaktif!"

Pak Bejo melongok dari pintu, melihat trotoar yang kering, lalu menatap Barnaby dengan curiga. "Ajaib," gumamnya, sebelum kembali ke dunianya yang penuh pel dan teka-teki eksistensial ringan.

Barnaby menutup laptopnya. Dia menatap trotoar yang kini kering kerontang. Sebuah pikiran melintas di benaknya: jika `overflow: liquid;` bisa mengontrol katup air, apa yang mungkin dilakukan oleh `font-weight: bold;`? Apakah itu akan membuat mesin kopi di pantry menyeduh espresso ganda secara otomatis? Mungkin lebih baik tidak mencari tahu. Setidaknya tidak hari ini.

---
**Illustration:** "A confused-looking office worker in a drab cubicle staring intently at a computer screen displaying complex CSS code, while outside his window, a single, perfectly round puddle sits inexplicably on a sunny, dry pavement, with a lone rubber duck floating sadly in it. The building itself looks slightly dilapidated and bureaucratic."