# Perintah SaltStack Yang Memberontak

Barnabas Blintik menatap layar monitornya dengan ekspresi yang biasanya hanya diperuntukkan bagi kecoak yang mencoba merundingkan sewa di dapurnya. Di layar, berbaris kode-kode yang tampak seperti hasil persilangan antara resep masakan nenek yang pelupa dan manual perakitan bom molotov berbahasa Swahili kuno. Ini adalah OVO-Syntax, bahasa pemrograman yang baru seminggu ini menjadi sumber utama kerutan di dahinya dan peningkatan konsumsi kopi instan tiga-dalam-satu.

Pekerjaan ini datang melalui email samar dari sebuah alamat yang tampak seperti ketukan acak pada keyboard: prof.kwek.uber.telur12@giga.mail.co.biz.id.net. Awalnya Barnabas mengira itu spam, mungkin tawaran memperbesar bagian tubuh yang tidak dia miliki atau warisan dari pangeran Nigeria yang kebetulan juga seorang peternak bebek. Tapi lampirannya berisi kontrak kerja lepas yang anehnya sah secara hukum (setidaknya menurut pamannya yang pengacara spesialis sengketa warung tenda) dan uang muka yang cukup untuk melunasi cicilan panci presto ajaibnya. Tugasnya: men-debug dan mengoptimalkan "platform perangkat lunak revolusioner". Detailnya sengaja dibuat kabur, seperti foto KTP yang diambil saat mati lampu.

Hanya setelah menandatangani perjanjian kerahasiaan setebal kamus Oxford edisi saku (dan sama membingungkannya), Barnabas diberi akses ke repositori kode OVO-Syntax dan bertemu dengan sang kreator, Profesor Archibald Kwek. Pertemuan itu terjadi di sebuah laboratorium darurat di belakang ruko penjual pakan unggas, diapit oleh karung-karung dedak dan aroma amonia yang menusuk namun familiar bagi siapa saja yang pernah naik angkot di jam sibuk.

Profesor Kwek adalah perwujudan antusiasme yang tak terkendali dan kebersihan pribadi yang dipertanyakan. Rambutnya berdiri acak seperti baru saja beradu argumen sengit dengan stopkontak, dan kacamata tebalnya bertengger di hidung mancung yang tampak lebih tertarik pada sampel tanah liat di meja daripada lawan bicaranya.

"Ah, Tuan Blintik! Sang Ksatria Kode! Penjinak Bug! Pahlawan Sintaksis!" sambut Profesor Kwek, menjabat tangan Barnabas dengan kekuatan yang mengejutkan untuk pria sekurus ranting pohon kelor. "Selamat datang di garis depan revolusi oologi komputasional!"

"Oologi... komputasional?" ulang Barnabas, mencoba melepaskan tangannya yang mulai terasa kebas.

"Tepat sekali!" Profesor Kwek berputar, hampir menabrak rak berisi toples-toples berisi cairan berwarna mencurigakan dan benda-benda yang tampak seperti embrio alien gagal. "Selama berabad-abad, manusia hanya mampu menebak-nebak keinginan terdalam sebutir telur asin! Tingkat keasinan? Tekstur kuning telur? Kepekatan aroma? Semua hanya perkiraan kasar! Intuisi peternak! Resep warisan! Omong kosong!"

Barnabas mengangguk pelan, tidak yakin apakah harus setuju atau mulai mencari pintu keluar darurat.

"Tapi tidak lagi!" seru Profesor Kwek, matanya berbinar di balik kacamata. "Dengan OVO-Syntax, kita bisa berkomunikasi! Kita bisa memahami! Kita bisa, Tuan Blintik, memprogram telur asin sesuai spesifikasi eksak yang kita inginkan!"

Dan di sanalah Barnabas berada sekarang, menatap baris kode seperti:
    
    
          DECLARE telur_target AS SaltyEgg OBJECT;
    SET telur_target.yolk_texture = PREFERENCE.MASIR_LEVEL_ULTRA;
    SET telur_target.saltiness_profile = CURVE.EXPONENTIAL(start=0.8, peak=1.2, duration=14_days);
    SET telur_target.shell_hue_preference = COLOR.AQUAMARINE_SUBTLE(opacity=0.6);
    
    FUNCTION CalculateOptimalMudWrap(texture_goal, salt_curve) RETURNS Duration;
      VAR base_duration = 10; // Hari standar
      VAR texture_modifier = GET_MODIFIER(texture_goal); // Mungkin +2 untuk Masir Ultra?
      VAR salt_complexity_factor = CALCULATE_COMPLEXITY(salt_curve); // Bisa jadi rumit!
      RETURN base_duration + texture_modifier + salt_complexity_factor * 0.75; // 0.75 adalah konstanta Kwek yang misterius
    END FUNCTION;
    
    APPLY MudWrap(telur_target, DURATION = CalculateOptimalMudWrap(telur_target.yolk_texture, telur_target.saltiness_profile));
    
    // TODO: Implementasikan fungsi 'WhisperSweetNothingsToEgg' untuk meningkatkan moral.
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Ovosyntax

IGNORE_WHEN_COPYING_END

Masalahnya, OVO-Syntax tidak hanya sulit dibaca. Ia juga, tampaknya, memiliki pikirannya sendiri. Compile pertama Barnabas menghasilkan output bukan data profil keasinan, melainkan ramalan cuaca detail untuk kawah Tycho di Bulan, lengkap dengan rekomendasi pakaian hangat (wol disarankan). Compile kedua menghasilkan soneta sepanjang 14 baris yang memuji keindahan algoritma bubble sort. Compile ketiga, yang paling mengkhawatirkan, memicu printer di sudut ruangan untuk mencetak resep "Rendang Bebek Saus Karamel dengan Taburan Keju Edam".

"Profesor," kata Barnabas melalui interkom darurat yang terpasang di mejanya, menghubungkannya ke 'ruang kontrol' Profesor Kwek yang lebih mirip sarang burung raksasa. "Saya pikir kita punya masalah. Kompilernya... agak puitis hari ini."

Terdengar suara berisik dari ujung sana, diikuti suara Profesor Kwek yang terengah-engah. "Puitis? Ah, mungkin dia sedang dalam fase 'kontemplasi garam'! Itu normal dalam tahap awal pengembangan kesadaran oologis! Coba tambahkan parameter \--strict_prose_mode saat kompilasi!"

Barnabas menghela napas. Tidak ada parameter seperti itu di dokumentasi (yang ditulis tangan di serbet kertas dengan tinta yang luntur). Dia mencobanya saja. Hasilnya? Layar monitornya kini menampilkan lirik lagu dangdut koplo tentang patah hati sebutir telur puyuh.

## Birokrasi Beraroma Pandan

Keadaan menjadi semakin rumit ketika BPMUNSTAD memutuskan untuk meninjau proyek tersebut. BPMUNSTAD, atau Badan Pengawasan Mutu Unggas Nasional Seksi Telur Asin dan Derivatifnya, adalah entitas birokrasi yang keberadaannya tampak didedikasikan untuk memastikan bahwa setiap inovasi di dunia per-telur-asinan harus melalui setidaknya tujuh lapis formulir, tiga rapat koordinasi yang tidak perlu, dan satu sesi minum teh dengan kue lapis yang agak basi.

Perwakilan mereka adalah Ratri Rembesai, seorang wanita dengan setelan berwarna beige yang kaku dan tatapan mata yang bisa membekukan lahar panas. Dia membawa koper aluminium yang bukan berisi pakaian ganti, melainkan tumpukan formulir berkode warna dan stempel berbagai ukuran. Di kerah bajunya tersemat bros kecil berbentuk bebek berwarna perak—detail yang tampak biasa saja, mungkin hadiah dari keponakan atau suvenir dari konferensi perunggasan.

"Profesor Kwek, Tuan Blintik," sapa Ratri tanpa basa-basi, suaranya datar seperti permukaan meja rapat. "Saya di sini untuk audit kemajuan Proyek OVO-Syntax sesuai mandat Surat Keputusan No. 47B/Subseksi-TA/Div-Unggas/XII/2023."

Dia meletakkan tumpukan formulir di atas meja Barnabas, hampir menimpa secangkir kopi dinginnya. "Mohon isi Formulir A1 sampai G3 sebelum jam makan siang. Lampirkan diagram alir proses kompilasi dalam format vektor di Formulir C2-b. Sertakan analisis dampak risiko sintaksis pada ekosistem mikroba lumpur pembungkus di Formulir F9. Dan jangan lupa materai rasa pandan untuk setiap lembar."

"Materai... rasa pandan?" tanya Barnabas, alisnya terangkat.

"Standar baru untuk proyek dengan tingkat keanehan di atas rata-rata," jawab Ratri tanpa ekspresi. "Untuk menenangkan saraf para evaluator."

Profesor Kwek, bukannya gentar, malah tampak bersemangat. "Ah, Ibu Rembesai! Kesempatan emas untuk mendemonstrasikan potensi OVO-Syntax! Kita hampir saja mencapai terobosan! Barnabas, tunjukkan padanya!"

Barnabas menelan ludah. Menunjukkan apa? Lirik lagu dangdut? Ramalan cuaca bulan? "Eh, Profesor, mungkin sebaiknya kita selesaikan dulu masalah... interpretasi output-nya?"

"Omong kosong! Justru ini saatnya! Biarkan Ibu Rembesai melihat kekuatan mentahnya!" desak Profesor Kwek.

Sementara Barnabas dengan enggan mencoba menjalankan kompilasi ulang (kali ini dengan harapan outputnya setidaknya berhubungan dengan Bumi), Ratri Rembesai mengeluarkan sebuah alat kecil dari kopernya. Alat itu tampak seperti termometer digital, tapi ujungnya bercabang tiga seperti garpu mini. Dia mendekati salah satu toples berisi telur asin eksperimental Profesor Kwek.

"Prosedur standar," gumamnya, menusukkan alat itu perlahan ke permukaan cangkang. Lampu indikator di alat itu berkedip hijau, lalu kuning, lalu merah menyala disertai bunyi 'bip' pelan.

"Hmm," gumam Ratri, mencatat sesuatu di formulir lain (Formulir H-1: Pemeriksaan Integritas Cangkang Non-Invasif). "Tingkat permeabilitas garam 12% di atas ambang batas aman. Potensi kebocoran aroma yang tidak diinginkan."

Di layar Barnabas, kode OVO-Syntax kembali berulah. Kali ini, ia tidak menghasilkan teks, melainkan mulai menggambar pola-pola kompleks menggunakan karakter ASCII. Pola itu perlahan terbentuk menjadi... gambar wajah seekor bebek yang tampak sangat marah, lengkap dengan topi koki.

"Profesor..." panggil Barnabas lagi, suaranya tercekat.

"Luar biasa!" seru Profesor Kwek, mengabaikan kepanikan Barnabas dan wajah bebek pemarah di layar. "Lihat, Ibu Rembesai! OVO-Syntax bahkan memiliki kemampuan representasi visual! Ini melampaui ekspektasi terliar saya!"

Ratri Rembesai hanya mengangkat sebelah alisnya. "Apakah representasi visual wajah bebek pemarah ada dalam spesifikasi proyek awal, Profesor?" tanyanya datar, sambil terus mencatat. "Formulir B-4, bagian III, sub-bagian 'Fitur Tak Terduga'."

Barnabas memperhatikan bros bebek perak di kerah Ratri. Aneh, sepertinya mata kecil bros itu berkedip merah sekejap saat bunyi 'bip' dari alat pemeriksa cangkang terdengar. Mungkin hanya pantulan cahaya, pikirnya. Atau mungkin kopi instan itu akhirnya benar-benar merusak otaknya.

Di sudut lain laboratorium, seekor bebek lokal yang sering menyelinap masuk melalui ventilasi—para staf memanggilnya Reginald karena ia tampak angkuh—mengawasi mereka dengan tatapan penuh perhitungan. Reginald bukan bebek biasa. Ia adalah agen lepas (atau setidaknya merasa begitu) dari "Aliansi Bebek Tradisionalis Brebes", sebuah kelompok bawah tanah yang menentang segala bentuk modernisasi dalam industri telur asin. Reginald curiga OVO-Syntax adalah ancaman eksistensial bagi cara hidup mereka yang berbasis lumpur dan garam kasar. Ia mengamati bros Ratri dengan minat khusus. Sesuatu tentang kilatan itu terasa familiar.

## Insiden Sendok Teh Kuantum

Hari demo resmi di hadapan komite lengkap BPMUNSTAD (yang entah bagaimana berhasil dijejalkan ke dalam laboratorium sempit itu, berdiri di antara karung dedak dan tabung reaksi) adalah puncak dari segala kekacauan. Profesor Kwek, dengan jas lab terbaiknya (yang masih memiliki noda tak teridentifikasi di bagian siku), menyiapkan proyektor kuno yang berdengung keras. Ratri Rembesai berdiri di sampingnya, memegang clipboard dengan sikap seorang jenderal yang akan menginspeksi barisan. Barnabas duduk di depan komputer, jari-jarinya melayang di atas keyboard, berkeringat dingin meskipun AC ruangan meraung seperti mesin jet yang sekarat.

"Hadirin sekalian dari komite terhormat BPMUNSTAD!" Profesor Kwek memulai dengan suara bergetar karena antusiasme. "Hari ini, Anda akan menyaksikan fajar baru dalam hubungan antarspesies! Momen ketika kita akhirnya dapat memahami bisikan jiwa dari... telur asin!"

Barnabas menekan 'Enter' untuk memulai kompilasi demo. Di layar proyektor, baris-baris kode OVO-Syntax mulai berjalan. Awalnya tampak normal. Variabel dideklarasikan, fungsi dipanggil. Komite bergumam pelan, beberapa tampak mencoba memahami sintaksis IF telur.mood == "SLIGHTLY_ANNOYED" THEN IncreaseSaltSoakTime(duration = "2_hours").

Lalu, seperti biasa, OVO-Syntax memutuskan untuk berimprovisasi.

Teks yang muncul di layar proyektor bukanlah data profil keasinan atau analisis tekstur. Melainkan:
    
    
          PUISI CINTA UNTUK TRAKTOR MERAH DI SEBERANG JALAN
    
    Oh, Traktor Merah, kokoh dan perkasa,
    Roda besarmu menggetarkan jiwa (bebek)-ku,
    Kilau catmu di bawah mentari senja,
    Lebih memikat dari lumpur sawah terindah.
    
    Suara mesinmu, simfoni di telingaku,
    Mengalahkan kvak merdu kawananku,
    Andai aku bisa terbang ke sisimu,
    Bersarang nyaman di knalpotmu.
    
    Cintaku padamu, tak terukur oleh garam,
    Tak terlukiskan oleh warna cangkang kusam,
    Oh, Traktor Merah, idolaku yang temaram...
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).

IGNORE_WHEN_COPYING_END

Keheningan melanda ruangan. Anggota komite saling pandang. Profesor Kwek membeku, senyumnya terkunci di wajah. Ratri Rembesai mengerutkan kening, mencari formulir yang sesuai untuk "Insiden Puisi Lintas Spesies Kendaraan Pertanian".

"Eh," Barnabas mencoba menyelamatkan situasi. "Ini... ini bagian dari modul 'Analisis Sentimen Lingkungan Eksternal'. Program sedang mengkalibrasi..."

Tiba-tiba, layar berkedip liar. Proyektor mulai menampilkan gambar acak: diagram molekul garam, peta rute migrasi burung camar, logo sebuah merek mi instan, dan kembali ke wajah bebek pemarah bertopi koki. Komputer mulai mengeluarkan bunyi 'bip' aneh, seperti kode morse yang dikirim oleh seseorang yang gagap.

"Dia tidak stabil!" pekik Profesor Kwek. "Fluktuasi kuantum di matriks garamnya tidak terkendali!"

Barnabas panik. Di sebelahnya, di atas tumpukan kertas bekas, tergeletak sendok teh perak miliknya. Sendok itu adalah warisan nenek buyutnya, konon pernah digunakan untuk mengaduk teh Earl Grey untuk seorang duta besar Mongolia yang sedang singgah. Dalam keputusasaan, tanpa berpikir panjang, Barnabas meraih sendok itu dan—karena tidak tahu harus berbuat apa lagi—menggunakannya untuk mengaduk sisa kopi dingin di cangkirnya yang kebetulan diletakkan sangat dekat dengan unit pemrosesan pusat komputer OVO-Syntax yang terbuka.

Seketika, bunyi 'bip' aneh berhenti. Layar proyektor menjadi stabil, menampilkan satu baris teks sederhana:

STATUS: Stabil. Tingkat Keasinan Ideal: 1.1 SaltoMeter. Tekstur Kuning Telur: Pasir Pantai Kuta Saat Matahari Terbenam. Rekomendasi Konsumsi: Dengan Nasi Hangat dan Sambal Terasi.

Keheningan kembali melanda, kali ini penuh keheranan.

Profesor Kwek adalah yang pertama memecah keheningan. "Luar biasa! Sendok teh perak! Tentu saja! Komposisi logam paduan perak-nikelnya pasti menetralkan interferensi ionik dari medan bio-elektrik bebek di sekitar sini! Barnabas, kau jenius!"

Barnabas menatap sendok teh di tangannya, lalu ke layar, lalu ke Ratri Rembesai yang kini sedang sibuk mengisi Formulir K-7: "Penggunaan Alat Makan Tak Terduga Sebagai Stabilisator Komputasi Kuantum".

Ratri mendekati Barnabas. "Tuan Blintik," katanya, suaranya sedikit kurang datar dari biasanya. "Kami menemukan ini tergeletak di dekat ventilasi. Sepertinya terjatuh dari kerah baju saya." Dia menyerahkan bros bebek perak miliknya. Anehnya, salah satu mata kecilnya tampak pecah.

Barnabas teringat kilatan merah yang dilihatnya tempo hari. Dia melihat ke arah ventilasi, di mana dia bisa bersumpah melihat sepasang mata bulat kecil (milik Reginald si bebek?) mengintip sebelum menghilang.

"Rupanya," lanjut Ratri, "alat pemeriksa cangkang kami mendeteksi sinyal aneh yang berasal dari bros ini setiap kali berada di dekat telur asin Profesor Kwek. Analisis awal menunjukkan ini adalah... alat penyadap miniatur yang dirancang untuk mengganggu frekuensi resonansi garam."

Profesor Kwek ternganga. "Sabotase!"

Barnabas teringat nota pembelian garam grosir yang pernah dia lihat sekilas di meja Profesor Kwek. Ada coretan kecil di baliknya, tampak seperti rumus kimia yang aneh dan sebaris kode OVO-Syntax yang janggal: DISABLE_EXTERNAL_INTERFERENCE(source="avian_espionage"). Itu pasti petunjuknya! Tersembunyi di tempat terbuka!

## Epilog Rasa Asin

Demonstrasi itu, meskipun kacau balau, secara teknis dianggap berhasil oleh BPMUNSTAD. Formulir-formulir terisi (dengan beberapa kategori baru yang harus diciptakan di tempat), materai rasa pandan habis digunakan, dan kesimpulan resminya adalah bahwa OVO-Syntax "memiliki potensi yang belum terdefinisi sepenuhnya namun secara birokratis dapat dipertanggungjawabkan."

Bahasa pemrograman itu tidak pernah benar-benar diadopsi secara massal. Kompleksitasnya, ditambah dengan kecenderungannya untuk menulis puisi dan meramal cuaca di benda langit lain, membuatnya tidak praktis untuk produksi telur asin skala industri. Namun, OVO-Syntax menjadi legenda di kalangan programmer underground dan peternak bebek progresif. Beberapa mengklaim telah berhasil menggunakan cuplikan kodenya untuk membuat telur asin yang bisa bersinar dalam gelap atau memprediksi harga saham (dengan tingkat akurasi yang meragukan).

Profesor Archibald Kwek melanjutkan penelitiannya, kali ini mencoba mengembangkan bahasa pemrograman untuk berkomunikasi dengan acar timun. Hasilnya belum diketahui.

Ratri Rembesai dipromosikan menjadi Kepala Sub-Divisi Pengawasan Risiko Teknologi Unggas Non-Konvensional. Bros bebeknya diganti dengan bros berbentuk ayam kalkun lapis baja.

Barnabas Blintik kembali ke pekerjaan lepasnya yang normal, men-debug situs web toko online dan aplikasi resep masakan. Dia tidak pernah lagi melihat telur asin dengan cara yang sama. Setiap kali dia memecahkan cangkang biru pucat itu, dia setengah berharap kuning telurnya akan memberinya nasihat keuangan atau mengeluh tentang kualitas garam. Dan dia selalu menyimpan sendok teh perak nenek buyutnya di dekat komputernya, untuk berjaga-jaga.

Adapun Reginald si bebek? Beberapa bulan kemudian, sebuah kedai telur asin baru yang sangat populer buka di pinggir kota. Namanya "Kwek-Kwek Nomz". Spesialisasinya adalah telur asin dengan tingkat keasinan yang "secara intuitif sempurna" dan kuning telur "berpasir dengan karakter". Pemiliknya adalah seekor bebek yang sangat angkuh dengan topi koki kecil, yang sering terlihat mengawasi pelanggannya dengan tatapan penuh perhitungan. Tidak ada yang tahu pasti, tapi beberapa orang bersumpah kadang-kadang mendengar bunyi 'bip' pelan dari arah dapur.

---

**Illustration:** "An absurdist scene inside a cramped, chaotic laboratory filled with jars of pickled things and sacks of feed. In the center, a nervous programmer (Barnabas Blintik) frantically stirs his cold coffee with a silver teaspoon near an overheating, open-cased computer. An ancient projector beams onto a screen the image of a love poem from a duck to a red tractor. An eccentric professor (Archibald Kwek) beams with misplaced pride. A stern bureaucrat woman in a beige suit (Ratri Rembesai) ignores the chaos, diligently filling out complex forms with a pandan-scented stamp nearby. In the background, a single, haughty-looking duck (Reginald) wearing a tiny chef's hat peeks out from an air vent, observing the scene with suspicion. The overall atmosphere is a blend of high-tech absurdity and low-tech clutter. Style: Humorous, detailed, slightly cartoonish, reminiscent of intricate comic book panels."
