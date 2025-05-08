# Kepanikan Titik Tegak di Ruang Pendingin

## Senin yang Terlalu Bersemangat

Senin pagi di kantor PT Maju Mundur Sejahtera selalu disambut dengan antusiasme yang dipaksakan dan kopi instan yang rasanya seperti air bekas cucian kaus kaki auditor. Bagi Budi, satu-satunya awak departemen IT yang tersisa setelah perampingan anggaran terakhir (yang ironisnya dialokasikan untuk membeli mesin kopi baru yang lebih mahal dan lebih buruk), Senin berarti bencana yang tertunda. Dan pagi ini, bencana itu datang lebih awal, bahkan sebelum kopi sachet ketiganya sempat larut sempurna.

Masalahnya bukan virus. Bukan juga hard disk yang memutuskan pensiun dini. Masalahnya, menurut Pak Harun, sang Manajer Pemasaran yang pemahamannya tentang teknologi berakhir di tombol 'kirim' aplikasi email, adalah kurangnya penekanan.

"Budi! Email saya yang krusial tentang strategi penjualan kuartal depan itu terkirim tanpa... tanpa *greget*!" seru Pak Harun dari seberang kubikel, suaranya memantul di partisi tipis seperti bola squash yang kelebihan kafein.

"Greget, Pak?" tanya Budi, mengucek mata. Tidurnya semalam diganggu mimpi buruk tentang kabel LAN yang berubah menjadi ular piton dan menuntut kenaikan gaji.

"Iya! Tanda serunya kurang! Biasanya saya pakai lima, ini kok cuma satu? Klien bisa mengira kita tidak serius! Ini menyangkut citra perusahaan!"

Budi menghela napas. Lagi-lagi soal tanda seru. Pak Harun memiliki teori bahwa jumlah tanda seru berbanding lurus dengan tingkat urgensi dan profesionalisme. Teori yang, sejauh ini, hanya berhasil membuat server email perusahaan bekerja lembur menyortir spam internal.

"Mungkin ada *lag* di jaringan, Pak," Budi mencoba berkilah, "Data tanda serunya mungkin tertahan di suatu tempat." Sebuah penjelasan yang sama sekali tidak masuk akal, tapi biasanya cukup untuk menenangkan Pak Harun selama beberapa jam.

Namun, kali ini berbeda. Telepon di meja Budi mulai berdering tanpa henti. Keluhan datang bertubi-tubi. Laporan keuangan mendadak memiliki kolom tambahan berisi tanda seru acak. Jadwal rapat tiba-tiba terlihat seperti teriakan panik ("RAPAT ANGGARAN PUKUL 10.00 PAGI!!! DI RUANG MELATI!!! JANGAN TELAT!!!"). Bahkan pesan otomatis "Selamat Datang di Jaringan Internal" kini terbaca "SELAMAT DATANG!!!!!" seolah-olah jaringan itu sendiri sedang mengalami serangan panik.

Sesuatu yang sangat, sangat salah sedang terjadi. Dan Budi punya firasat buruk ini ada hubungannya dengan lebih dari sekadar kebiasaan buruk Pak Harun dalam berkorespondensi.

## Investigasi di Sarang Kabel

Ruang server PT Maju Mundur Sejahtera terletak di sudut basement yang lembap, berbagi dinding dengan gudang arsip yang berdebu dan toilet staf yang keran airnya selalu meneteskan irama kematian perlahan. Suhu ruangan dijaga pada tingkat "nyaris beku", konon untuk menjaga mesin tetap dingin, meski Budi curiga itu lebih untuk mencegah karyawan lain berlama-lama di sana.

Di tengah dengungan monoton rak-rak server yang berkedip-kedip, Budi merasa seperti seorang detektif di film noir murahan, mencari petunjuk di antara lautan kabel kusut dan lampu LED yang berkedip tanpa pola yang jelas. Semua server tampak normal, kecuali satu: Server #7, unit yang bertanggung jawab menangani... yah, Budi tidak pernah benar-benar yakin apa tugas spesifik Server #7. Dokumentasinya hilang bertahun-tahun lalu, dan semua orang terlalu takut untuk mematikannya kalau-kalau ternyata itu adalah penopang digital seluruh perusahaan.

Lampu indikator Server #7 tidak berkedip seperti yang lain. Alih-alih ritme hijau-tenang atau merah-panik yang biasa, lampunya berdenyut. Cepat, intens, dan seputih tulang. Dan denyutannya... anehnya... terasa *tegas*. Seolah-olah lampu itu sendiri sedang mencoba memberi penekanan.

Budi memeriksa log sistem Server #7. Isinya kosong. Benar-benar kosong, kecuali satu baris yang terus berulang setiap milidetik: `!!!`

"Apa-apaan ini?" gumam Budi. Dia mencoba menjalankan diagnostik standar, tapi sistem menolak. Pesan kesalahan yang muncul sederhana saja: `AKSES DITOLAK!!!`

Tiba-tiba, pintu ruang server berderit terbuka. Bu Siti, petugas kebersihan paruh baya yang gerakannya senyap seperti ninja dan pengetahuannya tentang gosip kantor melebihi jaringan intranet mana pun, masuk sambil membawa sapu dan pengki.

"Agak berisik ya di sini hari ini, Mas Budi," kata Bu Siti datar, sambil menyapu debu imajiner di sudut ruangan. "Kayak ada yang lagi semangat banget."

"Semangat?" Budi menatap Bu Siti, lalu kembali ke Server #7 yang berdenyut ganjil. "Ibu dengar sesuatu?"

"Ndak dengar, Mas. Cuma *rasanya* saja. Kayak ada yang lagi teriak-teriak tapi nggak ada suaranya." Bu Siti mengangkat bahu, lalu melanjutkan pekerjaannya, meninggalkan Budi dengan perasaan tidak nyaman yang semakin menjadi-jadi.

Teriak tanpa suara. Penekanan tanpa kata. Server #7 tidak hanya rusak; server itu sedang *bersemangat*. Terlalu bersemangat. Dan semangatnya menular ke seluruh jaringan dalam bentuk badai tanda seru.

## Menenangkan Mesin yang Terlalu Antusias

Teori mulai terbentuk di benak Budi yang kekurangan kafein. Bagaimana jika, entah bagaimana, akumulasi penggunaan tanda seru yang berlebihan oleh Pak Harun selama bertahun-tahun telah menciptakan semacam anomali data, singularitas tanda baca, yang kini bersemayam di Server #7 yang misterius itu? Bagaimana jika server itu sekarang *menjadi* tanda seru itu sendiri, sebuah entitas digital yang terobsesi dengan penekanan?

Itu adalah teori paling gila yang pernah dia pikirkan, tapi mengingat pesan `AKSES DITOLAK!!!`, itu adalah satu-satunya teori yang dia punya. Jika server itu terobsesi dengan penekanan, mungkin cara menenangkannya adalah dengan... kebalikannya? Dengan ambiguitas? Dengan ketidaktegasan?

Sebuah rencana nekat mulai terbentuk. Budi membuka laptopnya, mengabaikan pesan kesalahan `SYSTEM OVERLOAD!!!` yang kini memenuhi layarnya. Dia mulai mengetik skrip sederhana, sebuah program kecil yang dirancang untuk melakukan satu hal: membanjiri jaringan dengan tanda baca yang paling tidak tegas dan paling ambigu yang bisa dia pikirkan. Titik (.), koma (,), dan yang paling berisiko, tanda tanya (?).

Dia ragu sejenak. Apa yang akan terjadi jika dia salah? Apakah laporan keuangan akan berubah menjadi novel filsafat? Apakah email Pak Harun akan terdengar seperti interogasi polisi?

"Ah, persetan!!!" gumam Budi, kali ini menggunakan tanda seru miliknya sendiri, lalu menekan 'Enter'.

Skrip berjalan. Laptopnya berdengung keras. Lampu-lampu di ruang server berkedip-kedip liar. Denyutan putih di Server #7 semakin cepat, lalu tiba-tiba berubah menjadi cahaya redup yang bergetar. Terdengar suara *'bloop'* samar, seperti gelembung udara yang pecah di lumpur.

Perlahan, badai tanda seru di jaringan mulai mereda. Pesan `SELAMAT DATANG!!!!!` kembali menjadi `Selamat datang.` Laporan keuangan kini tampak normal, meskipun ada beberapa angka yang diikuti tanda tanya kecil (`Laba Bersih: Rp 50.000.000?`). Email Pak Harun berikutnya, yang menanyakan perkembangan situasi, hanya memiliki satu tanda tanya di akhir kalimat.

Budi memeriksa log Server #7 lagi. Baris `!!!` telah menghilang, digantikan oleh satu pesan sederhana: `...?`

Server itu tampak bingung. Dan itu, pikir Budi, jauh lebih baik daripada terlalu bersemangat.

Ketika Budi terhuyung keluar dari ruang server, dia melihat Bu Siti sedang mengelap gagang pintu.

"Sudah lebih tenang ya, Mas?" tanyanya tanpa menoleh. "Kadang memang cuma perlu diajak bicara pelan-pelan."

Budi hanya bisa mengangguk, terlalu lelah untuk mempertanyakan bagaimana Bu Siti bisa tahu. Dia memutuskan untuk tidak memberi tahu siapa pun tentang anomali tanda seru itu. Biarlah itu menjadi salah satu dari banyak misteri tak terpecahkan di dunia IT PT Maju Mundur Sejahtera. Lagipula, siapa yang akan percaya? Setidaknya, untuk hari ini, kepanikan titik tegak itu sudah berakhir. Mungkin besok masalahnya adalah koma yang koma, atau titik dua yang melihat ganda. Siapa tahu?

---
**Illustration:** "An extremely tired IT guy in a freezing server room, cautiously peering into an open server rack where instead of wires, there's a brightly glowing, pulsating, white exclamation mark anomaly humming aggressively. Tangled cables snake everywhere, and blinking LED lights flash erratically around him. He's holding a laptop open displaying lines of code filled with question marks and periods. A cleaning lady with a broom is nonchalantly sweeping in the background, unfazed by the techno-punctuation chaos."