# Algoritma Bayangan Pagi Buta

## Otomasi yang (Seharusnya) Memudahkan

Bambang Purnomo adalah tipe pria yang meyakini bahwa puncak peradaban manusia bukanlah roda, api, atau bahkan internet, melainkan kemampuan untuk tidak perlu beranjak dari sofa untuk melakukan sesuatu. Sesuatu apa saja. Termasuk, dan terutama, mengatur posisi tirai jendela di ruang tamunya. Baginya, berjalan lima langkah untuk menarik tali adalah sebuah kemunduran evolusi yang memalukan.

Maka, dengan semangat pionir abad ke-21 dan kartu kredit yang sedikit bergetar, Bambang membeli sebuah paket "Rumah Cerdas untuk Pemula yang Ambisius tapi Agak Malas". Paket ini datang dengan beberapa lampu pintar, satu soket listrik pintar, dan – primadonanya – sebuah motor penggerak tirai jendela otomatis yang bisa dikendalikan via aplikasi ponsel.

Aplikasi tersebut memiliki fitur "Skrip Kustom". Ini bukan sekadar tombol buka-tutup biasa. Oh, tidak. Ini adalah kanvas digital tempat Bambang bisa melukiskan simfoni otomatisasi jendelanya. Ia bisa mengatur tirai untuk terbuka perlahan saat matahari terbit, tertutup rapat saat malam tiba, atau bahkan menari salsa jika suhu ruangan mencapai 27.3 derajat Celsius (fitur terakhir ini tidak disarankan oleh pabrikan, tapi Bambang sempat tergoda).

Dengan penuh konsentrasi, layaknya seorang komposer merangkai nada terakhir mahakaryanya, Bambang menyusun skrip pertamanya. Tujuannya mulia: tirai harus terbuka secara otomatis setiap pagi, menyambut mentari dengan keanggunan mekanis. Ia menggunakan antarmuka grafis yang intuitif – seret dan lepas balok-balok logika berwarna cerah. Satu balok untuk "Waktu", disetel ke 06:00. Satu balok untuk "Kondisi", dipilih "Hari Kerja". Dan satu balok untuk "Aksi", dipilih "Buka Tirai Penuh". Ia menamai skrip itu: "Rutinitas Pagi Sempurna". Lalu, dengan senyum puas, ia menekan tombol "Simpan & Jalankan".

## Ketika Logika Bertemu Realitas (dan Gagal Paham)

Pagi pertama setelah implementasi "Rutinitas Pagi Sempurna" dimulai dengan suara yang aneh. Bukan alarm ponsel Bambang, bukan kicau burung di luar jendela, melainkan suara *zzzzrrrttt-CLACK!* yang tegas dari arah ruang tamu. Bambang, yang masih setengah sadar, menganggapnya sebagai bagian dari mimpi tentang robot pembuat kopi yang memberontak.

Namun, suara itu berulang. *Zzzrrrttt-CLACK! Zzzrrrttt-CLACK!*

Dengan enggan, Bambang menyeret dirinya keluar dari tempat tidur. Di ruang tamu, ia mendapati pemandangan yang membingungkan. Tirai jendelanya, alih-alih terbuka penuh menyambut pagi, justru sedang melakukan senam ritmik yang aneh. Terbuka seperempat, berhenti sejenak, tertutup lagi dengan cepat, lalu terbuka lagi sedikit lebih lebar, berhenti, tertutup lagi. Polanya tampak acak, namun penuh determinasi.

"Aneh," gumam Bambang, sambil menggaruk kepalanya yang tidak gatal. Ia membuka aplikasi di ponselnya. Skrip "Rutinitas Pagi Sempurna" tampak aktif dan berjalan tanpa laporan kesalahan. Semuanya hijau. Semuanya tampak benar.

"Mungkin... mungkin dia sedang kalibrasi?" pikir Bambang, mencoba mencari penjelasan rasional untuk perilaku tirai yang semakin mirip penari hip-hop pemula itu.

Hari kedua, polanya sedikit berbeda. Kali ini, tirai terbuka penuh, tapi hanya selama tiga detik, sebelum menutup lagi dengan kecepatan yang mengkhawatirkan. Lalu hening. Sepuluh menit kemudian, ia terbuka lagi selebar dua bilah, lalu diam membisu.

Istri Bambang, Laras, mulai kehilangan kesabaran. "Mas, itu tirainya kenapa lagi? Kemarin senam, sekarang main petak umpet sama matahari?"

"Tenang, Sayang," ujar Bambang dengan nada yang berusaha terdengar meyakinkan. "Ini bagian dari *machine learning*. Dia sedang mempelajari preferensi cahaya kita." (Bambang sama sekali tidak yakin apakah motor tirai itu punya fitur *machine learning*, tapi kedengarannya canggih).

## Misteri di Balik Kode Blok Warna-Warni

Masalahnya memuncak pada hari keempat. Saat itu akhir pekan, dan skrip "Rutinitas Pagi Sempurna" seharusnya tidak aktif. Namun, tepat pukul 08:17, tirai tersebut mulai bergerak naik-turun dengan interval yang sangat presisi: tiga detik naik, satu detik berhenti, tiga detik turun, satu detik berhenti. Gerakannya hipnotis dan, sejujurnya, agak menyeramkan.

"Oke, ini sudah tidak lucu," kata Laras, sambil menatap tirai itu seolah-olah tirai itu baru saja menghina gaya rambutnya.

Dengan perasaan terdesak, Bambang kembali membuka aplikasi skripnya. Ia memeriksa setiap balok logika dengan teliti. "Waktu: 06:00", "Kondisi: Hari Kerja", "Aksi: Buka Tirai Penuh". Semuanya tampak sempurna. Tidak ada kode tersembunyi, tidak ada variabel aneh. Ia bahkan memeriksa pembaruan firmware motor tirai – semuanya terbaru.

Ia mencoba membuat skrip baru: "Tes Darurat Tirai", isinya hanya satu perintah: "Tutup Tirai Sekarang". Ketika dijalankan, tirai itu malah terbuka setengah, bergetar sebentar, lalu mati.

Putus asa, Bambang mulai menggali lebih dalam. Ia menemukan log aktivitas sistem. Di sana, di antara ratusan baris data waktu dan status, ada satu entri yang janggal, berulang setiap kali tirai bertingkah aneh: `Trigger Source: External_API_Call - SourceID: NachoBell_Promo_Feed`.

NachoBell? Promo? Bambang mengerutkan kening. Ia tidak ingat pernah menghubungkan sistem rumah pintarnya dengan aplikasi restoran cepat saji Meksiko favoritnya. Ia memeriksa kembali antarmuka skrip. Dan di sanalah ia menemukannya, tersembunyi di balik opsi "Pemicu Lanjutan" yang tidak pernah ia sentuh sebelumnya. Rupanya, saat pertama kali mengatur sistem, dalam euforia teknologi, ia secara tidak sengaja mengaktifkan integrasi beta dengan "API Mitra Pilihan". Salah satu mitra itu adalah NachoBell, yang entah mengapa, mengirimkan sinyal setiap kali mereka meluncurkan promo *Taco Tuesday* atau diskon *Burrito Bonanza*.

Lebih parah lagi, karena *bug* dalam terjemahan API (atau mungkin karena selera humor pengembang yang sangat kering), perintah "Buka Tirai" dari skrip Bambang secara internal diterjemahkan oleh sistem menjadi "Sesuaikan Posisi Tirai Berdasarkan Persentase Diskon Nacho Terdekat". Dan perintah "Tutup Tirai" diterjemahkan menjadi "Simulasikan Gerakan Mengunyah Keripik Tortilla".

Jadi, selama ini, tirai jendela ruang tamu Bambang tidak sedang menyambut pagi atau belajar preferensi cahaya. Tirai itu sedang merespons fluktuasi harga paket kombo Fiesta Meal dan ketersediaan saus keju ekstra di gerai NachoBell terdekat. Gerakan naik-turun di akhir pekan? Itu adalah respons terhadap promo "Weekend Guacamole Extravaganza".

## Epilog Keju Nacho

Dengan perasaan campur aduk antara lega dan malu yang luar biasa, Bambang menonaktifkan integrasi API NachoBell. Seketika, tirai jendelanya kembali menjadi benda mati yang membosankan dan patuh. Ia menghela napas panjang.

"Sudah beres?" tanya Laras dari dapur.

"Sudah," jawab Bambang. "Ternyata... ada sedikit gangguan sinkronisasi data cuaca." Ia memutuskan bahwa penjelasan tentang diskon taco akan terlalu rumit – dan terlalu memalukan – untuk diungkapkan.

Malam itu, saat Bambang duduk di sofa, menatap tirai yang diam sempurna, ia merenung. Mungkin, hanya mungkin, berjalan lima langkah untuk menarik tali tirai tidak seburuk itu. Setidaknya, tali tirai tidak akan pernah mencoba menyimulasikan gerakan mengunyah keripik hanya karena ada promo beli satu gratis satu untuk Quesadilla Keju.

---
**Illustration:** "A man in pajamas looking utterly bewildered at his living room window blinds, which are erratically opening and closing in a jerky, uncoordinated rhythm. On his phone screen, instead of a smart home app, there's a bright, flashing advertisement for NachoBell tacos. The overall style should be slightly cartoonish and chaotic, capturing the absurdity of the situation."