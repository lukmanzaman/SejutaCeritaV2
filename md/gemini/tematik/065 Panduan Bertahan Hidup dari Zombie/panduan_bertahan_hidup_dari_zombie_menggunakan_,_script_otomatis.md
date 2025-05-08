# Otomatisasi Akhir Zaman Ala Budi

## Ketika Dunia Berakhir Tapi Kode Tetap Berjalan

Baiklah, mari kita luruskan satu hal sejak awal. Ketika peradaban runtuh dan tetangga Anda mulai menggeram lebih dari biasanya serta menunjukkan minat yang tidak sehat pada isi tengkorak Anda, kebanyakan orang akan panik. Mereka akan lari ke bunker (jika cukup beruntung memilikinya), menimbun mi instan (pilihan yang meragukan untuk jangka panjang, jujur saja), atau mungkin mencoba mengingat cara menggunakan benda runcing yang mereka beli saat diskon akhir tahun di toko perkakas. Tapi saya? Saya, Budi Santoso, programmer paruh waktu dan penikmat kopi penuh waktu, melihatnya sebagai sebuah challenge. Tantangan optimisasi, lebih tepatnya.

Dunia boleh saja berakhir, tapi itu bukan alasan untuk mengabaikan best practices. Masalahnya jelas: ada entitas biologis yang tidak efisien (baca: zombie) mencoba mengganggu rutinitas harian saya (baca: ngopi sambil ngoding). Solusi konvensional? Terlalu banyak manual labor. Mengayunkan pemukul bisbol? Tidak ergonomis. Menembakkan senapan? Terlalu bising, bisa mengganggu konsentrasi saat debugging. Jawabannya, seperti biasa, ada di ujung jari saya: Python.

## Merancang Protokol Anti Gigitan

Prioritas pertama adalah keamanan perimeter. Lupakan pagar kawat berduri atau barikade dari sofa. Itu kuno. Saya memasang beberapa webcam murah yang saya beli online (yang iklannya menjanjikan kualitas HD tapi lebih mirip lukisan cat air buram) di sekeliling rumah. Webcam ini terhubung ke Raspberry Pi yang menjalankan skrip deteksi gerakan sederhana yang saya tulis dalam satu malam sambil menenggak tiga cangkir kopi tubruk.

Namanya ZombieSentry v0.1-alpha. Sangat canggih. Jika ada gerakan terdeteksi, sistem akan melakukan analisis heuristik yang kompleks (baca: memeriksa apakah objek bergerak lebih cepat dari siput dan lebih lambat dari mobil) untuk menentukan tingkat ancaman. Level 1: Kucing tetangga (lagi-lagi). Level 5: Kemungkinan besar Pak RT yang sudah berubah dan lupa jalan pulang.

Jika ancaman Level 3 ke atas terdeteksi, protokol berikutnya aktif: AquaDefend.py. Ini mengontrol sistem penyiram halaman yang saya modifikasi. Alih-alih air biasa, saya mengisinya dengan larutan garam pekat. Kenapa garam? Saya baca di sebuah forum obskur (antara thread soal konspirasi alien dan resep kue tanpa telur) bahwa entitas berbasis air-liur-busuk tidak suka garam. Logis, kan? Mungkin. Setidaknya teorinya kedengaran ilmiah di kepala saya saat itu.

Tentu saja, ada sistem penguncian otomatis pintu dan jendela, SecureShell.sh (ya, saya tahu itu skrip Bash, bukan Python, jangan rewel soal detail teknis di tengah kiamat). Semuanya terjadwal rapi menggunakan cron job. Pintu terkunci pukul 18:00 tepat, jendela tertutup rapat 18:05. Efisien. Kecuali hari pertama implementasi, ketika saya lupa kalau jadwal kurir pizza favorit saya adalah pukul 18:10. Pizzanya selamat, kurirnya tidak begitu beruntung. Detail kecil. Masih dalam tahap beta testing, bisa dibilang.

## Kalibrasi Lapangan yang Sedikit Basah

Uji coba pertama AquaDefend.py berjalan… menarik. Sistem mendeteksi gerakan mencurigakan di dekat gerbang. Alarm internal saya (baca: jantung berdebar) berbunyi. AquaDefend.py langsung menyemprotkan air garam dengan tekanan penuh. Ternyata itu bukan zombie. Itu Bu Ida, tetangga sebelah, yang mencoba mengembalikan Tupperware saya yang dipinjamnya minggu lalu. Dia tidak senang. Sangat tidak senang. Basah kuyup dan asin. Saya mencatat di log: "Perlu penyesuaian sensitivitas sensor. Pertimbangkan penambahan whitelist untuk tetangga yang tidak bermusuhan (dan membawa Tupperware)."

Insiden lain melibatkan ZombieSentry yang mengklasifikasikan seekor burung merpati sebagai ancaman Level 4 hanya karena ia mendarat dengan gaya yang kurang anggun. Sistem penyiram aktif lagi, menyebabkan kepanikan singkat di kalangan populasi burung lokal. Saya mulai berpikir mungkin perlu menambahkan modul pengenalan spesies. Tapi itu proyek untuk nanti, setelah suplai kopi aman.

Oh, dan ada satu fitur iseng yang saya tambahkan di ZombieSentry. Jika sistem mendeteksi lebih dari lima entitas bergerak secara bersamaan dalam radius 10 meter dari pintu depan (angka yang saya pilih secara acak), ia akan secara otomatis memutar file dangdut_ultimate_defense.mp3 melalui speaker luar yang biasanya saya gunakan untuk mengusir kucing liar. Isinya? Kompilasi lagu dangdut koplo dengan bass paling menggelegar yang bisa saya temukan. Kenapa? Entahlah. Mungkin saya terlalu banyak minum kopi malam itu. Saya menganggapnya sebagai easter egg pribadi.

## Ketika Algoritma Bertemu Realita Busuk

Seminggu berlalu. Sistem berjalan dengan tingkat keberhasilan yang… bervariasi. Beberapa kali saya nyaris terkunci di luar rumah sendiri karena SecureShell.sh terlalu patuh pada jadwal. AquaDefend.py berhasil menghalau beberapa zombie individual, meskipun halaman rumah saya sekarang tampak seperti percobaan garam industri yang gagal.

Lalu suatu sore, saat saya sedang mencoba mengoptimalkan algoritma pengenalan bentuk (apakah zombie berjalan miring ke kiri atau kanan?), segalanya menjadi serius. Bukan hanya satu atau dua zombie. Bukan hanya Pak RT. Tapi segerombolan. Mungkin dua puluh, mungkin tiga puluh. Mereka bergerak lambat tapi pasti menuju rumah saya, mengerang dengan nada sumbang yang membuat bulu kuduk berdiri (dan membuat saya ingin memeriksa sound card laptop).

ZombieSentry langsung panik. Notifikasi membanjiri layar saya. Level 5! Level 5! Level 5! AquaDefend.py aktif, menyemprotkan sisa air garamnya dengan sia-sia ke gerombolan itu. Mereka hanya sedikit melambat, tampak seperti baru keluar dari spa lumpur yang sangat buruk. SecureShell.sh sudah mengunci semuanya, tapi saya bisa mendengar suara gedoran di pintu dan jendela. Kaca mulai retak.

Saya menatap layar, terminal menampilkan log error yang semakin panjang. Sistem overload. Pertahanan saya, mahakarya otomatisasi saya, gagal. Saya meraih cangkir kopi terakhir saya, bersiap menghadapi final exception. Mungkin seharusnya saya belajar menggunakan linggis saja.

## Simfoni Keselamatan yang Memekakkan Telinga

Tiba-tiba, di tengah keputusasaan dan aroma kopi basi, sesuatu yang lain terjadi. Suara baru memecah keheningan yang mencekam. Bukan geraman zombie. Bukan kaca pecah. Tapi… jedag-jedug. Bass yang menghentak. Suara penyanyi dangdut melengking tentang cinta yang kandas.

dangdut_ultimate_defense.mp3. Fitur iseng saya aktif.

Speaker luar meraung-raung dengan volume maksimal. Lagu "Oplosan" versi remix hardcore menggelegar, diikuti "Kereta Malam" dengan beat yang bisa merontokkan gigi. Efeknya… ajaib.

Gerombolan zombie itu berhenti. Mereka tampak bingung. Beberapa mulai menggerakkan kepala mengikuti irama, bukan dengan ancaman, tapi lebih seperti orang yang mencoba mengingat gerakan senam aerobik dari tahun 80-an. Yang lain hanya berdiri diam, kepala miring, seolah mencoba memproses input auditori yang tidak masuk akal ini. Tidak ada serangan. Tidak ada gedoran. Hanya kebingungan massal yang diiringi musik dangdut.

Setelah sekitar tiga lagu (yang terasa seperti selamanya), gerombolan itu mulai bubar. Perlahan, satu per satu, mereka berbalik dan menjauh, seolah baru saja menghadiri konser paling aneh dan memutuskan ini bukan selera mereka. Mungkin kebisingannya terlalu menyiksa. Mungkin mereka punya standar musik yang lebih tinggi dari yang saya kira. Atau mungkin, hanya mungkin, algoritma pertahanan sonik saya benar-benar bekerja.

## Panduan Bertahan Hidup Edisi Programmer

Jadi, inilah panduan bertahan hidup zombie ala Budi Santoso:

  1. Pastikan koneksi internet stabil. Ini krusial.

  2. Pelajari bahasa pemrograman. Python direkomendasikan karena library-nya banyak.

  3. Otomatiskan segalanya. Pertahanan, penguncian pintu, bahkan jadwal minum kopi Anda.

  4. Jangan remehkan kekuatan fitur iseng. Kadang solusi paling absurd adalah yang paling efektif.

  5. Air garam? Mungkin opsional. Tapi playlist dangdut koplo yang bagus? Wajib hukumnya.




Sekarang, permisi dulu. Saya harus menambahkan fitur shuffle ke dangdut_ultimate_defense.mp3 dan mungkin mulai mengerjakan ZombieSentry v0.2-beta, yang akan menyertakan analisis sentimen geraman dan, tentu saja, request lagu untuk para mayat hidup. Dunia mungkin telah berakhir, tapi kode akan selalu menemukan jalannya.

---

**Illustration:** "A slightly overweight programmer in a messy room, wearing headphones and looking intently at a laptop screen filled with code. Outside the window, a comical scene unfolds: several confused-looking zombies in various states of decay are awkwardly attempting to dance or shuffle away from a house blasting colourful soundwaves labelled 'DANGDUT KOPLO!!!' from an oversized outdoor speaker. One zombie is scratching its head, another seems to be trying a clumsy moonwalk. The overall style is cartoonish and absurdly humorous."
