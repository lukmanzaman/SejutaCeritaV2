# Kodeks Kaus Kaki dan Kolapsnya Kolom Tengah

## Pagi yang Biasa Saja, Sejauh Kaus Kaki Memungkinkan

Barnaby Bumble tiba di kantor Synapse Solutions tepat pukul 8:57 pagi, sebuah pencapaian yang patut dicatat mengingat perdebatan internal sengit yang terjadi setengah jam sebelumnya mengenai pilihan kaus kaki. Pilihan hari itu jatuh pada pola argyle berwarna lavender dan hijau limau, sebuah kombinasi yang menurut Barnaby memancarkan "kompetensi teknis dengan sentuhan petualangan". Kaus kaki adalah kanvas ekspresi diri Barnaby; kode HTML dan CSS hanyalah pekerjaan sampingan yang kebetulan membayar tagihan.

Kantor Synapse Solutions sendiri adalah organisme yang aneh. Terletak di lantai tujuh sebuah gedung yang arsitekturnya tampak terinspirasi oleh tumpukan kotak sepatu yang tidak stabil, interiornya merupakan perpaduan membingungkan antara *open-plan office* modern dan gudang barang bekas festival musik indie. Ada *bean bag* yang bentuknya sudah menyerah pada gravitasi, mesin kopi yang mengeluarkan suara mirip paus terdampar saat digunakan, dan tanaman hias yang tampaknya bertahan hidup murni karena dendam.

Barnaby baru saja berhasil menyeimbangkan cangkir berisi cairan cokelat panas yang ambigu (mesin kopi itu lagi) ketika sesosok bayangan panik melesat dari sudut ruangan. Itu adalah Pak Herman "Deadline" Dharmawan, CEO, Kepala Divisi Inovasi, dan kadang-kadang, petugas pengganti sementara bagian kebersihan saat keadaan benar-benar mendesak. Wajahnya menunjukkan tingkat stres yang biasanya hanya terlihat pada orang yang baru menyadari dompetnya tertinggal di taksi yang sudah melaju ke cakrawala.

## Misi Mustahil di Tengah Deru Deadline

"Barnaby! Syukurlah kau sudah datang!" seru Pak Herman, napasnya tersengal seolah baru saja lari maraton sambil dikejar tenggat waktu literal. "Ada masalah! Masalah besar! Klien Naga Emas Grup menelepon. Mereka memajukan jadwal peluncuran! Besok pagi! Dan halaman *landing page* produk baru... elemen utamanya... tidak mau... ke tengah!"

Pak Herman mengucapkan kata "ke tengah" dengan nada horor yang sama seperti saat seseorang mengumumkan invasi alien atau kehabisan biskuit di ruang istirahat.

Barnaby mengerjap. "Tidak mau ke tengah, Pak? Maksudnya `margin: auto;` tidak berfungsi?"

"Aku tidak tahu bahasa alienmu itu, Barn!" balas Pak Herman, melambaikan tangannya dengan panik. "Pokoknya, itu, benda penting di tengah halaman, malah menempel di kiri seperti perangko malu-malu! Ini bencana! Reputasi kita dipertaruhkan! Masa depan perusahaan! Mungkin juga nasib peradaban seperti yang kita kenal!"

Barnaby, yang merasa bahwa nasib peradaban kemungkinan besar tidak bergantung pada posisi sebuah `<div>` di halaman web, mencoba menenangkan. "Baik, Pak. Saya akan lihat. Mungkin hanya masalah *parent container* atau konflik *style* lain."

"Cepat, Barnaby! Waktu adalah uang! Dan saat ini, waktu sedang menertawakan kita sambil membakar uang kita!" Pak Herman kemudian menghilang secepat dia muncul, mungkin untuk mencari dosis kafein darurat atau tempat persembunyian yang aman dari klien.

## Penyelidikan Kode dan Konsultasi Kosmik

Barnaby duduk di depan komputernya, membuka *file* HTML dan CSS yang dimaksud. Kodenya tampak... normal. Cukup rapi, bahkan. Dia memeriksa *parent container*, memastikan `display: block;` dan `width` sudah diatur. Dia mencoba `text-align: center;` pada *parent*, hanya untuk berjaga-jaga, meskipun dia tahu itu tidak akan berhasil untuk *block element*. Dia mencoba *Flexbox* (`display: flex; justify-content: center; align-items: center;`). Dia bahkan mencoba *Grid* (`display: grid; place-items: center;`). Tidak ada yang berhasil. Elemen `<div>` itu tetap membandel di sisi kiri, seolah-olah memiliki fobia sosial terhadap bagian tengah halaman.

Frustrasi mulai merayap, mengalahkan ketenangan yang biasanya dipancarkan oleh kaus kaki argyle-nya. Dia memeriksa *developer tools* di *browser*. Tidak ada pesan *error*. Tidak ada *style* lain yang menimpanya. Seolah-olah hukum dasar CSS memutuskan untuk mengambil cuti khusus untuk elemen ini.

"Ada masalah, Barn?" Suara lembut itu milik Fiona "Figment" Fitriani, desainer UI/UX Synapse Solutions yang mendekati pekerjaannya dengan perpaduan antara Adobe Creative Suite dan astrologi Veda. Dia melayang di dekat meja Barnaby seperti peri digital, rambut ungunya berkilauan di bawah lampu neon kantor.

Barnaby menjelaskan masalahnya. Fiona manggut-manggut penuh pengertian, matanya menyipit saat menatap layar. "Ah, ya. Aku merasakan ketidakseimbangan energi di sini," gumamnya. "Elemen ini... dia tidak merasa aman di tengah. Mungkin *color palette* di sekitarnya terlalu agresif? Coba ganti warna latar belakangnya menjadi biru langit yang menenangkan, atau mungkin hijau sage?"

Barnaby biasanya akan mengabaikan saran Fiona sebagai omong kosong New Age, tapi keputusasaan mulai menggerogoti rasionalitasnya. Dia mencoba mengganti warna latar belakang. Tidak ada perubahan pada posisi elemen.

"Atau," lanjut Fiona, matanya menerawang, "mungkin posisi server kita tidak selaras dengan garis ley bumi hari ini? Itu bisa mempengaruhi *rendering* CSS, kau tahu."

Barnaby memutuskan sudah waktunya untuk secangkir lagi cairan cokelat ambigu dari mesin paus terdampar.

## Eureka di Ujung Kaus Kaki

Saat Barnaby kembali ke mejanya, pikirannya berkecamuk. Apakah mungkin kode itu dikutuk? Apakah ada *gremlin* digital yang sengaja mengacaukan *margin*? Dia menatap layar, lalu tanpa sadar melirik ke bawah, ke kaus kakinya. Pola argyle lavender dan hijau limau itu tampak begitu... harmonis. Begitu... seimbang.

Tiba-tiba, sebuah ide gila, ide yang begitu absurd hingga mungkin saja benar di alam semesta Synapse Solutions, muncul di benaknya. Ide itu sebagian terinspirasi oleh omongan Fiona tentang energi dan keselarasan, sebagian lagi oleh keputusasaan murni.

Bagaimana jika... bagaimana jika masalahnya bukan pada kode, bukan pada server, bukan pada garis ley bumi, tetapi pada... dirinya? Atau lebih tepatnya, pada apa yang dia kenakan?

Dia ingat pernah membaca artikel (di sudut internet yang sangat aneh, tentu saja) tentang bagaimana medan bio-elektrik seseorang dapat secara teoritis berinteraksi dengan perangkat elektronik sensitif. Itu omong kosong, tentu saja. Tapi bagaimana jika mesin kopi paus terdampar itu bukan satu-satunya perangkat temperamental di kantor ini? Bagaimana jika server mereka... *rewel*?

Dengan perasaan campur aduk antara geli dan putus asa, Barnaby membungkuk dan, dengan hati-hati agar tidak ada yang melihat, menyelipkan ujung celananya ke atas, menyembunyikan kaus kaki argyle-nya. Dia kemudian me-refresh halaman web di layarnya.

Dan elemen `<div>` itu... bergeser. Perlahan, hampir enggan, tapi pasti... ia bergerak ke tengah halaman.

Barnaby menatap layar, tidak percaya. Dia menarik ujung celananya ke bawah lagi, memperlihatkan kaus kakinya. Dia me-refresh halaman. Elemen itu meluncur kembali ke kiri. Dia menyembunyikan kaus kakinya lagi. Refresh. Kembali ke tengah.

Ini gila. Ini tidak masuk akal. Ini adalah solusi paling bodoh untuk masalah teknis yang pernah ada. Tapi itu berhasil.

## Kesimpulan yang Tidak Memuaskan Secara Logis

Barnaby dengan cepat menyimpan perubahan (yang sebenarnya tidak ada perubahan pada kode sama sekali), memastikan kaus kakinya tetap tersembunyi di balik celana panjangnya. Dia memanggil Pak Herman.

"Sudah beres, Pak!" katanya dengan nada ceria yang dibuat-buat.

Pak Herman datang tergopoh-gopoh, matanya melebar saat melihat elemen `<div>` duduk manis di tengah halaman. "Bagaimana... bagaimana kau melakukannya, Barnaby? Apakah kau menggunakan sihir hitam CSS?"

"Hanya sedikit penyesuaian *refactoring* pada *nested container*, Pak," jawab Barnaby lancar, memutuskan bahwa penjelasan tentang preferensi estetika server terhadap kaus kaki tersembunyi mungkin akan membuat Pak Herman memerlukan perawatan medis darurat.

Pak Herman tampak lega, meskipun jelas tidak mengerti. "Bagus! Kerja bagus, Barnaby! Kau menyelamatkan hari! Mungkin juga peradaban!" Dia menepuk bahu Barnaby sebelum bergegas pergi, mungkin untuk membatalkan pesanan bunker kiamatnya.

Barnaby bersandar di kursinya, menatap layar tempat elemen itu sekarang berada di posisi yang benar. Krisis telah dihindari, bukan oleh keahlian teknis, tetapi oleh kesediaan untuk menyembunyikan pilihan fesyennya dari perangkat keras yang terlalu sensitif. Dia menghela napas. Setidaknya kaus kaki argyle-nya masih terlihat bagus, meskipun hanya untuk dirinya sendiri. Hari kerja baru saja dimulai, dan sudah terasa sangat, sangat panjang.

---
**Illustration:** "A frazzled office worker wearing brightly colored argyle socks peeking from under his trousers, staring in disbelief at a computer screen where a website element is perfectly centered, while his eccentric boss gives him a thumbs-up in the background next to a coffee machine shaped vaguely like a sad whale. The office is cluttered and slightly chaotic."