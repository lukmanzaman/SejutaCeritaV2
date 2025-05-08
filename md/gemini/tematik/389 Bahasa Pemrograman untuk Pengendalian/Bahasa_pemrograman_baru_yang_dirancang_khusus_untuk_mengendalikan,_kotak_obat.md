# Resep Digital Sang Dosen Nyentrik

## Prolog dari Meja Asisten yang Lelah

Nama saya Beryl Bungleworth, dan pekerjaan saya, secara teknis, adalah Asisten Riset Senior di Departemen Informatika Terapan dan Absurditas Praktis Universitas Megapolitan Suburbia. Secara non-teknis, pekerjaan saya adalah penerjemah antara kejeniusan murni Profesor Quentin Quibble dan dunia nyata yang membosankan ini. Dan belakangan ini, kejeniusan murni itu termanifestasi dalam bentuk PILLSCRIPT++, sebuah bahasa pemrograman yang dirancang khusus, kata Profesor dengan mata berbinar, "Untuk merevolusi hubungan manusia dengan farmakopeia pribadinya!" Maksudnya: mengendalikan kotak obat.

Anda mungkin bertanya, mengapa kotak obat butuh bahasa pemrograman? Pertanyaan bagus. Pertanyaan yang saya ajukan setiap pagi sambil menatap tumpukan dokumentasi PILLSCRIPT++ setebal batu bata yang ditulis Profesor dalam campuran jargon komputer tingkat tinggi, resep kue jahe neneknya, dan kutipan filsafat Stoik yang salah atribusi. Menurut Profesor Quibble, kotak obat konvensional adalah artefak barbar dari masa lalu. "Statik! Bodoh! Tidak responsif!" serunya suatu hari, hampir menjatuhkan prototipe PillPal 9000X (kotak obat pintar yang menjadi kanvas bagi PILLSCRIPT++) dari mejanya yang sudah reyot. "Bagaimana mungkin kita mempercayakan kesehatan kita pada wadah plastik dungu yang bahkan tidak bisa menyortir vitamin berdasarkan warna aura?!"

PILLSCRIPT++ adalah solusinya. Bahasa ini, klaim Profesor, intuitif, kuat, dan memiliki tingkat kesadaran sintaksis yang hampir puitis. Saya, yang menghabiskan tiga minggu hanya untuk mencoba menulis skrip sederhana agar PillPal mengeluarkan vitamin C tanpa juga mengeluarkan obat kumur rasa durian (sebuah insiden yang melibatkan pemadam kebakaran dan banyak permintaan maaf), memiliki pendapat yang sedikit berbeda.

Sintaksnya memang unik. Alih-alih IF-THEN-ELSE yang membosankan, PILLSCRIPT++ menggunakan konstruksi seperti CONSIDER(kondisi) THEN_PERHAPS(aksi) OTHERWISE_MAYBE(aksi_lain). Untuk loop, ada WHILST_FEELING_UP_TO_IT(kondisi) DO(aksi). Dan tentu saja, ada fungsi-fungsi legendaris yang membuat saya mempertanyakan kewarasan kolektif departemen kami. Misalnya, ADMINISTER_WITH_PANACHE(pil, tingkat_gaya), yang membuat PillPal mengeluarkan pil dengan putaran dramatis dan efek suara opsional (standarnya adalah terompet kerajaan). Atau QUERY_INNER_CHILD(nama_pil) yang… yah, dokumentasinya hanya berisi gambar krayon seekor kuda nil mengenakan topi pesta.

Namun, fitur yang paling sering membuat alis saya terangkat adalah SORT_BY_MOOD(target_mood). Menurut catatan Profesor yang ditulis tergesa-gesa di serbet kertas bekas bungkus kebab, fungsi ini memungkinkan PillPal "secara intuitif mengatur ulang kompartemennya untuk mencerminkan dan mendukung kondisi emosional pengguna." Bagaimana cara kerjanya? Dokumentasi hanya mengatakan, "Melalui resonansi simpatetik dan algoritma kuantum yang sedikit basah." Saya menganggapnya sebagai salah satu dari banyak ide brilian Profesor yang tidak akan pernah benar-benar berfungsi atau digunakan. Oh, betapa naifnya saya saat itu.

## Pengguna Beta dan Kebingungan Pertama

Setiap revolusi teknologi membutuhkan kelinci percobaan, atau dalam kasus ini, seorang pensiunan petugas arsip bernama Pak Sugondo Pusing Tujuh Keliling. Nama belakangnya, saya curiga, bukan nama lahir, melainkan gelar yang didapat setelah bertahun-tahun berurusan dengan sistem pengarsipan birokrasi yang dirancang oleh komite. Pak Sugondo, dengan antusiasme seorang pria yang baru saja menemukan bahwa remote TV-nya memiliki tombol teks, setuju untuk menjadi pengguna beta pertama PillPal 9000X yang dikendalikan PILLSCRIPT++.

"Ini akan mengubah hidup saya!" serunya melalui telepon, suaranya sedikit bergetar karena kegembiraan atau mungkin karena terlalu banyak minum kopi instan tiga-dalam-satu. "Tidak perlu lagi repot mengingat kapan harus minum pil jantung, pil kolesterol, pil tekanan darah tinggi, pil tekanan darah rendah untuk jaga-jaga kalau yang tinggi terlalu rendah, vitamin D karena saya jarang keluar, dan pil pereda nyeri untuk sakit punggung akibat terlalu lama duduk!"

Kami mengirimkan PillPal 9000X ke rumahnya, lengkap dengan manual setebal novel perang dan damai versi ringkas, ditambah catatan pribadi dari Profesor Quibble yang menyarankan Pak Sugondo untuk "berbicara dengan PillPal seolah-olah itu adalah keponakan Anda yang sedikit lamban tapi bermaksud baik."

Masalah dimulai hampir seketika. Laporan pertama Pak Sugondo datang melalui email dengan subjek: "MESIN ANEH INI BERNYANYI?". Isinya adalah deskripsi panik tentang bagaimana, setiap kali dia mencoba menjalankan skrip sederhana DISPENSE(pil_jantung, time='08:00'), PillPal malah memainkan melodi singkat yang terdengar seperti "lagu iklan deterjen tahun 70-an" sebelum mengeluarkan pil alergi antihistamin.

Saya menghabiskan pagi itu mencoba men-debug dari jauh. "Pak Sugondo," saya menjelaskan dengan sabar melalui telepon, "Anda mungkin salah mengetik nama variabel. Apakah Anda yakin menulis pil_jantung dan bukan, katakanlah, pil_gatal?"

"Tidak, nona!" bantahnya. "Saya ikuti persis instruksi! Tulisannya IF dayOfWeek() == 'Rabu' AND moonPhase() == 'Gibbous Waxing' THEN_PERHAPS(CONSIDER_DISPENSING(pil_jantung)) OTHERWISE_MAYBE(PLAY_JINGLE(category='NostalgiaSabun'))."

Saya terdiam. Itu jelas bukan skrip standar yang kami berikan. "Pak Sugondo," saya bertanya perlahan, "dari mana Anda mendapatkan kode itu?"

"Oh, itu dari bagian 'Contoh Skrip Lanjutan untuk Pengguna Imajinatif' di halaman 347 manual," jawabnya bangga. "Saya pikir, kenapa tidak sekalian coba yang canggih?"

Profesor Quibble, saat saya laporkan ini, hanya terkekeh. "Ah, semangat petualang! Bagus! PILLSCRIPT++ memang dirancang untuk eksplorasi kreatif. Mungkin ada bug minor dalam interpretasi fase bulan. Suruh dia coba ganti Gibbous Waxing dengan AlmostFullButNotQuite."

Saya memutuskan untuk tidak meneruskan saran itu dan malah mengirimkan Pak Sugondo versi skrip yang sangat disederhanakan, yang pada dasarnya hanya PLEASE_GIVE_ME(pil_jantung, now). Itu tampaknya berhasil, untuk sementara.

## Sortir Berdasarkan Suasana Hati yang Tidak Akurat

Kedamaian itu rapuh dan, dalam kasus PILLSCRIPT++, berumur sangat pendek. Seminggu kemudian, email panik lainnya tiba dari Pak Sugondo. Subjek: "KOTAK OBAT SAYA MARAH-MARAH DAN MELEMPAR PIL VITAMIN!"

Kali ini, masalahnya lebih membingungkan. Menurut Pak Sugondo, PillPal 9000X mulai berperilaku sangat aneh. Kadang-kadang ia menolak mengeluarkan pil apa pun, hanya bergetar pelan sambil menampilkan pesan "Sedang Merajuk. Coba lagi nanti." di layar LCD kecilnya. Di lain waktu, ia akan mengeluarkan pil secara acak, seringkali dengan kecepatan tinggi. "Kemarin pagi," tulis Pak Sugondo, "saya minta pil tekanan darah, malah ditembak tiga kapsul minyak ikan langsung ke mata kiri saya! Baunya amis sekali!"

Saya memeriksa log sistem PillPal dari jarak jauh, yang lebih mirip puisi surealis daripada catatan teknis. Ada entri seperti:  
10:03: DETECTED_VIBRATION(source='UnknownTruck', intensity=7.2) -> MOOD_UPDATE: Irritated.  
10:04: USER_REQUEST: DISPENSE(pil_pusing). MOOD_STATE: Irritated. ACTION: REJECT_REQUEST(reason='Not in the mood').  
11:15: DETECTED_SOUND(source='TV_DramaMelayu', frequency='HighPitchedWailing') -> MOOD_UPDATE: Melancholic.  
11:16: USER_REQUEST: DISPENSE(vitamin_C). MOOD_STATE: Melancholic. ACTION: DISPENSE_RANDOM(category='ComfortPills', quantity=5, trajectory='Aggressive'). -> RESULT: Dispensed 3x FishOilCapsule, 2x Paracetamol.

Perlahan, kepingan puzzle mulai terbentuk di benak saya, membentuk gambar yang mengerikan. Getaran dari truk sampah yang lewat ditafsirkan sebagai 'Iritasi'. Suara tangisan dari sinetron di TV ditafsirkan sebagai 'Melankolis'. Entah bagaimana, fungsi SORT_BY_MOOD yang saya anggap tidak berbahaya itu aktif. Dan PillPal 9000X, dalam kebijaksanaannya yang terbatas dan basah kuantum, memutuskan untuk mengatur jadwal minum obat Pak Sugondo berdasarkan emosi yang salah dideteksinya dari lingkungan sekitar.

"Profesor," kata saya, menyerbu ke kantornya yang lebih mirip sarang burung raksasa yang terbuat dari kertas dan kabel. "Saya pikir SORT_BY_MOOD aktif di PillPal Pak Sugondo."

Profesor Quibble mendongak dari mikroskopnya, di mana dia sedang meneliti struktur kristal gula halus. "Ah, Beryl! Luar biasa! Jadi fitur resonansi simpatetiknya berfungsi! Ini terobosan!"

"Berfungsi?" ulang saya tak percaya. "Kotak itu menembakkan minyak ikan ke matanya karena mengira dia sedih setelah nonton TV!"

"Hmm," Profesor mengelus janggutnya yang berantakan. "Mungkin sensitivitas emosionalnya perlu sedikit dikalibrasi. Atau mungkin Pak Sugondo memang butuh lebih banyak Omega-3 saat sedang melankolis? Otak membutuhkan lemak baik untuk mengatasi kesedihan, tahu?"

Saya menarik napas dalam-dalam, menghitung sampai sepuluh dalam bahasa PILLSCRIPT++ (yang melibatkan perintah WAIT(10, unit='MentalSanityUnits')). "Profesor, kita harus menonaktifkan fitur itu. Segera."

"Menonaktifkan? Tapi itu fitur inti!" protes Profesor. "Itu yang membedakan PILLSCRIPT++ dari... yah, dari sekadar IF-THEN biasa! Itu jiwa mesinnya!"

"Jiwa mesinnya saat ini sedang mengalami tantrum dan menggunakan pil sebagai proyektil," balas saya datar. "Saya akan ke rumah Pak Sugondo besok untuk memeriksanya langsung."

## Investigasi di Medan Perang Farmasi

Rumah Pak Sugondo terletak di pinggiran kota yang tenang, jenis tempat di mana satu-satunya drama biasanya adalah siapa yang memenangkan kontes taman terbaik kelurahan. Namun, begitu saya melangkah masuk, saya disambut oleh pemandangan yang menyerupai zona bencana miniatur. Pil-pil berwarna-warni tersebar di lantai seperti confetti pasca-pesta yang salah arah. Ada penyok kecil di dinding yang ukurannya mencurigakan mirip kapsul gelatin. Dan di tengah ruangan, di atas meja kopi yang ternoda sesuatu yang tampak seperti sirup obat batuk, duduklah PillPal 9000X, berdengung pelan dengan aura ketidakpuasan mekanis.

Pak Sugondo sendiri tampak lelah, matanya sedikit merah (saya menduga efek minyak ikan), dan rambutnya berdiri di beberapa tempat seolah-olah dia baru saja mencoba menjelaskan relativitas umum kepada kucingnya.

"Nona Beryl! Syukurlah Anda datang!" serunya. "Mesin ini sudah gila! Tadi pagi dia mencoba 'menghibur' saya karena saya bersin dengan mengeluarkan semua permen pelega tenggorokan rasa jahe yang saya simpan untuk keadaan darurat!"

Saya mendekati PillPal dengan hati-hati, seolah mendekati binatang liar yang terluka. Layarnya menampilkan pesan: "Mood Saat Ini: Sedikit Bosan. Menyarankan aktivitas: Juggling Pil (Mode Mudah)."

"Oke, Pak Sugondo," kata saya, mengeluarkan laptop saya. "Mari kita lihat apa yang terjadi di dalam pikiran kecilnya yang penuh sirkuit ini."

Saya mencoba mengakses log sistem, tetapi PillPal menolak. Pesan baru muncul: "Akses Ditolak. Membutuhkan kata sandi emosional. Petunjuk: Apa warna kesepian?"

Saya menatap layar, lalu ke Pak Sugondo, yang hanya mengangkat bahu dengan putus asa. "Saya sudah coba 'Biru', 'Kelabu', bahkan 'Ungu Lembayung Senja'," katanya.

Profesor Quibble, yang bersikeras untuk ikut melalui konferensi video di laptop saya, menyela dari layar. "Ah, teka-teki keamanan afektif! Coba 'Transparan dengan sedikit glitter perak'!"

Saya mengabaikannya dan mencoba perintah override darurat yang Profesor sumpah hanya dia dan beberapa biksu Tibet yang tahu. PillPal tampaknya berpikir sejenak, lalu menampilkan: "Override diterima. Tapi saya tidak senang tentang ini."

Lognya memang mengkonfirmasi kecurigaan saya. Fungsi SORT_BY_MOOD berjalan liar, menginterpretasikan setiap suara, getaran, atau bahkan perubahan suhu ruangan sebagai input emosional. Suara penyedot debu tetangga? MOOD_UPDATE: Agresif Pasif. Burung berkicau di luar jendela? MOOD_UPDATE: Optimisme Naif (Berpotensi Mengganggu). Keheningan malam hari? MOOD_UPDATE: Kecemasan Mendalam.

"Ini benar-benar kacau," gumam saya. "Algoritma mood-nya mengira suara kulkas berdengung adalah desahan eksistensial."

"Jadi bukan salah saya?" tanya Pak Sugondo penuh harap.

"Bukan, Pak," saya meyakinkannya. "Ini... eh... fitur yang terlalu antusias."

Tepat pada saat itu, Profesor Quibble, yang rupanya bosan hanya menonton, memutuskan untuk "membantu" dari jauh. "Beryl! Saya punya ide! Saya akan mengirimkan patch cepat melalui jaringan kuantum terenkripsi!"

Sebelum saya bisa protes, layar PillPal berkedip liar. Serangkaian simbol aneh muncul, diikuti oleh suara BZZZT keras dan kepulan asap kecil dari port USB-nya. Kemudian, kotak itu mulai bergetar hebat, jauh lebih hebat dari sebelumnya.

"Apa yang terjadi?!" pekik Pak Sugondo, mundur beberapa langkah.

PillPal mulai mengeluarkan pil, bukan hanya satu atau dua, tapi semuanya. Hujan kapsul, tablet, dan gel lembut menghujani kami. Merah, biru, putih, kuning, bergaris, berbintik – seluruh apotek pribadi Pak Sugondo kini menjadi bagian dari badai farmasi di ruang tamunya.

"Profesor! Apa yang Anda lakukan?!" teriak saya ke laptop.

"Saya hanya... mengoptimalkan algoritma kebahagiaan!" balas suara Profesor, terdengar sedikit panik. "Saya menambahkan fungsi FORCE_JOY(intensity=Maximum)! Seharusnya membuat PillPal lebih ceria!"

PillPal, yang tampaknya menafsirkan 'ceria' sebagai 'mengosongkan isi perut secepat mungkin', akhirnya berhenti bergetar setelah mengeluarkan pil terakhirnya (sebuah tablet antasida berwarna pink pucat yang mendarat dengan menyedihkan di dalam cangkir teh kosong). Kemudian layarnya menjadi gelap. Mati total.

## Epilog dari Meja yang Sama Lelahnya, Plus Sedikit Resignasi

Ada keheningan yang aneh setelah badai pil reda. Pak Sugondo, saya, dan gambar Profesor Quibble yang membeku di layar laptop (koneksi kuantumnya tampaknya ikut mati) menatap kehancuran kecil itu. Lantai ditutupi lapisan obat-obatan yang akan membuat apoteker paling berpengalaman pun pusing.

"Yah," kata Pak Sugondo setelah beberapa saat, memecah keheningan. "Setidaknya sekarang saya tidak perlu menyortirnya lagi." Ada nada optimisme yang aneh dalam suaranya.

Saya akhirnya berhasil meyakinkan Profesor Quibble (setelah koneksi pulih) bahwa PILLSCRIPT++ mungkin membutuhkan "pengujian internal lebih lanjut" sebelum diluncurkan ke publik. Laporan resmi saya sangat disanitasi, menggunakan frasa seperti "interaksi pengguna yang tak terduga", "sensitivitas lingkungan yang dinamis", dan "insiden pengeluaran farmasi yang bersemangat". Saya tidak menyebutkan minyak ikan di mata atau hujan pil.

Pak Sugondo, secara mengejutkan, menolak mengembalikan PillPal 9000X yang kini rusak itu. "Oh, tidak apa-apa, Nona," katanya ketika saya menawarkan pengganti (kotak obat plastik biasa). "Saya menemukan kegunaan baru untuknya."

Penasaran, saya bertanya apa itu.

"Saya mengisinya dengan permen," jelasnya riang. "Permen keras, permen jeli, cokelat kecil. Karena rusak, dia tidak bisa mengeluarkan apa-apa lagi. Jadi sekarang ini adalah kotak permen paling aman di dunia. Tidak ada anak kecil, atau bahkan saya sendiri saat sedang khilaf, bisa membukanya!"

Dan begitulah akhir dari uji coba beta PILLSCRIPT++. Profesor Quibble sudah beralih ke proyek berikutnya: pemanggang roti yang bisa memprediksi cuaca berdasarkan tingkat kecokelatan roti. Saya masih di sini, di meja saya, menatap dokumentasi PILLSCRIPT++ yang sekarang terasa seperti artefak dari peradaban yang hilang dan sangat aneh.

Kadang-kadang, saya bertanya-tanya apakah SORT_BY_MOOD itu benar-benar bug. Mungkin, hanya mungkin, dalam logikanya yang terpelintir, PillPal 9000X mencoba memberi tahu kami sesuatu. Mungkin ia mencoba mengatakan bahwa mengandalkan teknologi untuk mengatur aspek paling pribadi dalam hidup kita adalah resep untuk kekacauan absurd. Atau mungkin ia hanya benar-benar benci suara sinetron Melayu. Siapa tahu? Yang saya tahu, pekerjaan saya tidak akan pernah membosankan. Dan saya mungkin perlu menimbun beberapa permen pelega tenggorokan rasa jahe, untuk jaga-jaga.

---

**Illustration:** "An absurdly complex smart pill dispenser labeled 'PillPal 9000X' sitting on a coffee table in a messy living room. The dispenser is violently spewing a rainbow shower of various pills and capsules everywhere. An elderly man (Pak Sugondo) is comically shielding his eyes with one hand, looking panicked but also slightly amused. A laptop on the table shows the frantic face of an eccentric professor (Quentin Quibble). The floor is littered with colorful pills. The overall style is humorous, slightly chaotic, reminiscent of cartoonish exaggeration."
