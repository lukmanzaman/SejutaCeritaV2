# Kode Etik Bayang Tak Kasat Mata

Dunia perkantoran, pada intinya, adalah sebuah ekosistem rumit yang berjalan di atas bahan bakar berupa kopi basi, ambisi samar-samar, dan ketakutan kolektif terhadap hari Senin. Namun, di Departemen Harmonisasi Estetika Digital Nasional (DHEDN), sebuah lembaga pemerintah yang namanya terdengar jauh lebih penting daripada fungsi sebenarnya, ada satu elemen tambahan yang krusial: kepanikan akut terhadap `box-shadow` CSS yang tidak sempurna.

Bagi sebagian besar umat manusia yang waras, `box-shadow` hanyalah properti CSS untuk menambahkan efek bayangan halus di sekitar elemen kotak pada halaman web. Benda sepele. Dekorasi digital. Bagi Raden Kusumo Nugroho, yang bersikeras dipanggil Den Kus meskipun tidak ada darah biru yang bisa diverifikasi dalam radius lima generasi silsilahnya, `box-shadow` adalah pilar peradaban. Ia adalah Kepala Sub-Direktorat Pengawasan Implementasi Bayangan Digital (Subdit Pibad), sebuah posisi yang ia ciptakan sendiri dalam sebuah memo sepanjang delapan halaman yang disetujui oleh atasannya, Bapak Basuki Pranowo, kemungkinan besar karena Pak Bas saat itu sedang sibuk mengagumi pantulan cahaya di permukaan salah satu paperweight giok kesayangannya.

## Krisis Skala Piksel

Pagi itu dimulai seperti pagi-pagi lainnya di DHEDN. Udara terasa pengap dengan aroma samar keputusasaan birokratis dan pengharum ruangan aroma pinus palsu yang gagal total menyamarkan bau debu arsip. Den Kus, dengan kemeja batik lengan panjangnya yang disetrika hingga nyaris setajam pisau lipat, membungkuk di atas monitornya. Wajahnya tegang, urat di pelipisnya berdenyut-denyut seirama dengan kedipan lampu neon di langit-langit. Di sebelahnya, lampu meja merk "Sinar Abadi Model 7-Gamma" – satu-satunya model yang ia percayai mampu mereproduksi spektrum cahaya yang "jujur secara spektral" untuk penilaian bayangan digital – menyinari layar dengan intensitas nyaris interogatif.

"Ajeng!" Suara Den Kus memecah keheningan relatif kantor, nadanya setajam pecahan kaca.

Ajeng Larasati, pengembang web junior yang malang di Subdit Pibad, nyaris melompat dari kursinya. Ia sedang berusaha keras mengabaikan eksistensi pekerjaannya dengan menatap kosong pada potret resmi Presiden dan Wakil Presiden yang tergantung sedikit miring di dinding seberang, sambil memikirkan apakah kapibara peliharaannya, Parno, sudah diberi makan kangkung ekstra pagi ini. "Ya, Pak Den Kus?" jawabnya, berusaha terdengar sigap dan tidak seperti seseorang yang baru saja ditarik dari lamunan tentang hewan pengerat semi-akuatik.

Den Kus menunjuk layar monitornya dengan jari gemetar. "Lihat ini! Bencana! Subversi digital tingkat tertinggi!"

Ajeng mendekat dengan enggan. Di layar terpampang halaman web resmi *Layanan Pengaduan Keluhan Tetangga Berisik*. Tampak seperti halaman web pemerintah pada umumnya: membosankan, penuh teks, dengan beberapa tombol dan kotak input. "Apanya yang salah, Pak?"

"Bayangannya!" desis Den Kus, matanya membelalak. "Lihat bayangan di bawah tombol 'Kirim Pengaduan'! Seharusnya, sesuai dengan Standar Operasional Prosedur (SOP) DHEDN Bab VII, Pasal 14, Ayat 3b, sub-ayat ii, bayangan harus memiliki properti `box-shadow: 2px 4px 8px rgba(0, 0, 0, 0.15);`. Mutlak! Tidak bisa ditawar!"

Ajeng menyipitkan mata. Bayangan itu tampak... normal. Seperti bayangan digital pada umumnya. "Saya lihat, Pak. Kelihatannya..."

"Kelihatannya?!" potong Den Kus. "Ini bukan soal 'kelihatannya', Ajeng! Ini soal presisi! Ini soal integritas estetika nasional! Gunakan *inspector tool*-mu!"

Dengan desahan samar yang nyaris tak terdengar, Ajeng membuka *developer tools* di peramban. Ia mengarahkan kursor ke tombol 'Kirim Pengaduan' dan memeriksa properti CSS-nya. Alisnya sedikit terangkat. "Hmm, aneh. Di sini tertulis `box-shadow: 2px 4px 7.9px rgba(0, 0, 0, 0.149);`."

Den Kus tersentak seolah baru saja disetrum. "TUJUH KOMA SEMBILAN PIKSEL?! NOL KOMA SATU EMPAT SEMBILAN ALPHA TRANSPARENCY?! Ini... ini penghinaan! Ini anarki visual! Bagaimana mungkin blur radiusnya kurang 0.1 piksel? Dan transparansinya? Kurang 0.001? Siapa yang bertanggung jawab atas kekacauan ini?"

"Mungkin... pembulatan *rendering engine* peramban?" Ajeng mencoba memberi penjelasan logis, meskipun ia tahu logika jarang diterima di DHEDN.

"Pembulatan?!" sergah Den Kus. "Tidak ada ruang untuk pembulatan dalam Harmonisasi Estetika Digital Nasional! Piksel adalah piksel! Transparansi adalah transparansi! Ini pasti sabotase! Mungkin... mungkin ini ulah mereka dari Departemen Optimalisasi Tata Letak Formulir!" Ia melirik penuh curiga ke arah koridor yang menuju departemen lain.

"Pak," kata Ajeng sabar, "Dengan segala hormat, saya ragu Departemen Optimalisasi Tata Letak Formulir peduli dengan 0.1 piksel blur radius bayangan kita. Mereka mungkin lebih sibuk memastikan kolom 'Nama Ibu Kandung' tidak terlalu dekat dengan kolom 'Nomor Pokok Wajib Pajak'."

Den Kus mengabaikannya. "Ini harus diperbaiki. Segera! Sebelum ketidakharmonisan visual ini merembet dan menyebabkan... entahlah... mungkin menyebabkan bayangan di dunia nyata mulai memudar atau bertingkah aneh! Pikirkan konsekuensinya, Ajeng! Pikirkan bayangan tiang listrik yang tiba-tiba memutuskan untuk miring 3 derajat! Kekacauan!"

Ajeng menahan keinginan untuk memutar bola matanya. "Baik, Pak. Saya akan coba periksa kodenya."

## Penyelidikan Ke Dalam Jurang Kode

Ajeng kembali ke mejanya, membuka editor kode, dan mulai menyelami lapisan-lapisan HTML dan CSS situs *Layanan Pengaduan Keluhan Tetangga Berisik*. Pekerjaan ini mirip arkeologi digital; menggali melalui `<div>` bersarang yang tak terhitung jumlahnya, kelas CSS dengan nama-nama samar seperti `.box-utama-fix-final-v3`, dan komentar kode yang ditinggalkan oleh pengembang sebelumnya yang tampaknya berkomunikasi secara eksklusif melalui haiku atau referensi serial TV tahun 90-an.

Ia menemukan deklarasi `box-shadow` yang dimaksud. Tertulis dengan jelas: `box-shadow: 2px 4px 8px rgba(0, 0, 0, 0.15);`. Sesuai SOP. Sempurna. Tapi mengapa peramban menampilkannya berbeda?

"Mungkin ada *override* di tempat lain?" gumam Ajeng pada dirinya sendiri. Ia mulai melacak alur CSS, memeriksa *specificity*, aturan `!important` (yang untungnya tidak ada, sebuah keajaiban kecil di dunia pengembangan web pemerintah), dan skrip JavaScript yang mungkin memanipulasi gaya secara dinamis.

Beberapa jam berlalu. Ajeng sudah memeriksa ratusan baris kode. Ia menemukan fungsi JavaScript aneh bernama `optimasiBayanganRealtime()` yang tampaknya tidak melakukan apa-apa selain menambahkan dan menghapus kelas CSS secara acak pada elemen `<body>` setiap 5 detik. Ia juga menemukan komentar kode yang berbunyi: `// Jangan sentuh bagian ini. Naga tidur di sini. Dan dia sensitif soal spasi.`

Semakin dalam ia menggali, semakin aneh jadinya. Ada beberapa aturan CSS yang tampaknya menargetkan elemen berdasarkan atribut data yang tidak ada di HTML. Ada pula file CSS terpisah bernama `gaya_darurat_pak_basuki.css` yang isinya hanya satu baris: `body { font-family: 'Comic Sans MS' !important; /* HANYA UNTUK DEMO KE PAK BASUKI, JANGAN LUPA DIHAPUS!!! TGL 17-08-2015 */ }`. File itu jelas tidak pernah dihapus.

Namun, tidak ada satu pun dari keanehan ini yang secara langsung menjelaskan penyimpangan 0.1 piksel dan 0.001 alpha pada `box-shadow` tombol sialan itu. Rasanya seperti kode itu sendiri memiliki kehendak bebas, sebuah keinginan halus untuk menentang peraturan Den Kus yang kaku.

Tepat ketika Ajeng mulai mempertimbangkan untuk menyerah dan menyarankan agar tombol itu dihapus saja ("Tetangga berisik? Pindah rumah saja!"), sebuah notifikasi muncul di layar komputernya. Email internal. Dari alamat anonim: `pengamat.bayangan@dhedn.gov.mail.priv`.

Subjek: *Protokol Omega*.

Isi email hanya satu baris: *Bayangan sejati tidak tunduk pada piksel. Carilah sumber cahaya yang sesungguhnya. Omega menanti.*

Ajeng mengerutkan kening. "Protokol Omega? Apa pula ini?" Ia melirik ke arah Den Kus, yang masih khusyuk menatap monitornya, sesekali menggeser lampu Sinar Abadi Model 7-Gamma beberapa milimeter ke kiri atau ke kanan, seolah sedang melakukan kalibrasi teleskop radio.

## Memo, Rapat, dan Misteri Omega

Ajeng menunjukkan email misterius itu kepada Den Kus. Reaksinya bisa ditebak.

"Protokol Omega!" serunya, matanya bersinar dengan campuran ketakutan dan kegembiraan detektif amatir. "Aku tahu ini! Ini pasti konspirasi! Pengamat Bayangan... siapa dia? Apa yang dia tahu? Omega... apa artinya Omega?"

"Mungkin... akhir dari segalanya?" celetuk Ajeng datar.

"Tepat!" Den Kus membanting telapak tangannya ke meja, membuat tumpukan formulir permohonan cuti bergoyang berbahaya. "Akhir dari ketidaksempurnaan `box-shadow`! Atau mungkin... akhir dari DHEDN? Kita harus bertindak cepat!"

Tindakan cepat versi Den Kus melibatkan:
1.  Menulis memo empat halaman kepada Pak Basuki mengenai potensi ancaman "Protokol Omega" terhadap stabilitas bayangan digital nasional, lengkap dengan lampiran tangkapan layar email anonim dan diagram alir spekulatif.
2.  Mengadakan rapat darurat Subdit Pibad (yang hanya terdiri dari Den Kus dan Ajeng) untuk membahas implikasi strategis "Protokol Omega". Rapat ini sebagian besar diisi oleh Den Kus yang mondar-mandir sambil berteori tentang kemungkinan keterlibatan agen rahasia dari divisi standardisasi *favicon*.
3.  Mengirimkan balasan ke email anonim tersebut (setelah perdebatan sengit dengan Ajeng tentang kata-kata yang tepat) yang berbunyi: "Identifikasikan dirimu. Makna Omega harus dijelaskan sesuai Prosedur Komunikasi Internal DHEDN Bab III." Tentu saja, tidak ada balasan.

Sementara Den Kus tenggelam dalam paranoia konspirasi, Ajeng terus mencoba memecahkan masalah teknisnya. Ia mulai curiga bahwa masalahnya bukan murni pada CSS. Mungkin ada interaksi aneh dengan *rendering engine* peramban tertentu? Atau mungkin... sesuatu yang lebih aneh?

Ia kembali memperhatikan Den Kus dan lampu mejanya. Sinar Abadi Model 7-Gamma. Den Kus sangat terobsesi dengan lampu itu. Ia pernah bercerita panjang lebar (saat Ajeng terjebak bersamanya di lift selama 15 menit) tentang bagaimana frekuensi cahaya spesifik lampu itu adalah satu-satunya yang memungkinkan "persepsi akurat terhadap nuansa sub-piksel bayangan digital". Ajeng selalu menganggapnya omong kosong. Tapi... bagaimana jika?

## Cahaya Pencerahan (Secara Harfiah)

Sebuah ide gila mulai terbentuk di benak Ajeng. Ide yang begitu absurd sehingga mungkin saja benar di lingkungan DHEDN. Ia bangkit dan mendekati meja Den Kus.

"Pak Den Kus," katanya hati-hati. "Boleh saya coba sesuatu dengan lampu Bapak?"

Den Kus menatapnya curiga. "Lampu Sinar Abadi Model 7-Gamma saya? Ini adalah instrumen presisi, Ajeng. Bukan mainan."

"Saya tahu, Pak. Tapi saya punya teori. Tentang... interaksi frekuensi cahaya dan *rendering* piksel." Ajeng mengarang penjelasan teknis yang terdengar cukup meyakinkan, menggunakan istilah-istilah seperti "resonansi foton sub-piksel" dan "interferensi medan elektromagnetik display".

Den Kus tampak ragu, tapi rasa ingin tahunya terusik. "Hmm... resonansi foton... kedengarannya... ilmiah. Baiklah. Tapi hati-hati! Jangan sampai mengganggu kalibrasinya!"

Dengan sangat perlahan, Ajeng menggeser posisi lampu Sinar Abadi Model 7-Gamma di meja Den Kus. Ia memutarnya sekitar 10 derajat berlawanan arah jarum jam.

"Coba refresh halamannya sekarang, Pak," kata Ajeng, menahan napas.

Den Kus menekan tombol F5 dengan khidmat. Halaman *Layanan Pengaduan Keluhan Tetangga Berisik* dimuat ulang. Ia segera membuka *developer tools* dan memeriksa properti `box-shadow` tombol 'Kirim Pengaduan'.

Keheningan menyelimuti ruangan. Den Kus menatap layar, lalu menatap Ajeng, lalu kembali ke layar. Wajahnya pucat.

"Dua... piksel..." bisiknya tak percaya. "Empat... piksel... DELAPAN piksel! Nol koma satu lima alpha! Sempurna! Persis seperti SOP!" Ia menatap Ajeng dengan campuran kekaguman dan kebingungan. "Bagaimana... bagaimana kau melakukannya? Resonansi foton itu?"

Ajeng hanya tersenyum tipis. "Sesuatu seperti itu, Pak." Ia tidak berani menjelaskan teorinya yang sebenarnya: bahwa medan elektromagnetik dari trafo lampu Sinar Abadi Model 7-Gamma yang terkenal rewel itu, ketika diposisikan pada sudut tertentu yang sangat spesifik, entah bagaimana mengganggu cara monitor Den Kus (model lama yang dibeli dari lelang inventaris kantor pos) menampilkan nilai desimal sub-piksel tertentu dalam *rendering* CSS peramban. Masalahnya bukan pada kode sama sekali, tapi pada kombinasi absurd antara lampu meja rewel dan monitor kuno.

Tepat pada saat itu, sebuah email masuk lagi ke komputer Ajeng. Dari `pengamat.bayangan@dhedn.gov.mail.priv`.

Subjek: *Re: Protokol Omega*.

Isi: *Oh, itu? Salah kirim. Seharusnya ke Departemen Katering. Omega itu nama kode untuk proyek rahasia pengembangan resep sambal terasi baru. Maaf merepotkan.*

Den Kus, yang ikut membaca email itu dari balik bahu Ajeng, hanya bisa terdiam. Wajahnya perlahan memerah. Ia berdehem keras. "Ah, ya. Tentu saja. Sambal terasi. Sangat... strategis." Ia cepat-cepat mengalihkan topik. "Ajeng! Kerja bagus! Kau telah menyelamatkan integritas estetika digital kita! Sebagai penghargaan, saya akan merekomendasikan promosi untukmu menjadi... Spesialis Senior Harmonisasi Bayangan Digital Tingkat III!"

Ajeng tahu 'Tingkat III' berarti tidak ada kenaikan gaji, hanya sertifikat baru yang mungkin dicetak miring. "Terima kasih, Pak," katanya lelah. Ia hanya ingin pulang dan memastikan Parno tidak mencoba memakan kabel chargernya lagi.

## Epilog Bayangan

Malam itu, saat Ajeng sedang memberikan sepotong wortel kepada Parno, ia merenungkan kejadian hari itu. Apakah benar hanya karena posisi lampu? Atau apakah ia tanpa sadar memperbaiki sesuatu di kode saat ia mengira sedang mencari masalah lain? Mungkin komentar tentang naga tidur itu sebenarnya petunjuk? Misteri `box-shadow` itu, seperti banyak hal di DHEDN, mungkin akan tetap menjadi teka-teki yang tak terpecahkan, tersembunyi di balik lapisan birokrasi dan absurditas teknologi.

Di kantor DHEDN yang sudah kosong, hanya lampu Sinar Abadi Model 7-Gamma di meja Den Kus yang masih menyala, memancarkan cahaya "jujur secara spektral" ke ruangan yang gelap, seolah mengawasi bayangan-bayangan tak kasat mata yang menari di antara tumpukan formulir dan monitor yang mati. Bayangan `2px 4px 8px rgba(0, 0, 0, 0.15)`. Sempurna. Setidaknya, untuk saat ini.

---
**Illustration:** "A dimly lit, absurdly bureaucratic government office at night. In the center, a single, intensely bright vintage desk lamp (labeled 'Sinar Abadi Model 7-Gamma') shines onto a computer monitor displaying a tiny, perfect CSS box-shadow under a button. A slightly exasperated young female web developer stands beside the desk, sighing, while her overly meticulous, batik-clad male boss beams proudly at the monitor, completely oblivious to the ridiculousness of the situation. Scattered around are piles of forms and a slightly tilted presidential portrait on the wall. The overall style should be humorous and slightly surreal, reminiscent of bureaucratic satire."