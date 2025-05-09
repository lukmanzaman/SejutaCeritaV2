# Saga Tujuh Sekop di Ruang Pendingin

## Epidemi Kelambatan Tengah Malam

Di PT. Maju Mundur Jaya, sebuah entitas korporat yang namanya sendiri menyiratkan ambivalensi filosofis yang mendalam tentang arah pergerakan, masalah dimulai bukan dengan ledakan, tetapi dengan rengekan digital. Tepatnya, rengekan dari jaringan internal mereka yang biasanya cukup sigap, kini melambat menjadi seperti siput yang sedang merenungkan makna keong di punggungnya, terutama antara pukul 23:00 hingga 03:00 dini hari.

Djoko 'Djay' Wiryoatmojo, Teknisi Senior Divisi Teknologi Informasi—sebuah gelar yang terdengar lebih mengesankan daripada kenyataan pekerjaannya yang seringkali berkutat pada menjelaskan ulang cara mengklik kanan kepada departemen akuntansi—menatap grafik monitor jaringan dengan ekspresi yang sama seperti seseorang yang baru saja menemukan kecoa di dalam kopinya untuk ketiga kali minggu ini. Grafik itu menunjukkan lonjakan *traffic* yang aneh dan masif antara Server Utama 'Maharaja' dan Server Cadangan 'Siaga Malam'.

"Lagi," gumam Djay, sambil memijat pelipisnya yang mulai berdenyut seirama dengan kedipan lampu indikator server di seberang ruangan. "Mereka berdua ini seperti pasangan tua yang bertengkar tentang siapa yang giliran mencuci piring, tapi menggunakan *bandwidth* gigabit sebagai senjata."

Di sebelahnya, Sulis 'Sulk' Setiawan, teknisi junior yang antusiasmenya hanya dilampaui oleh kecenderungannya untuk menumpahkan minuman bersoda di atas perangkat keras mahal, mencondongkan tubuhnya. "Tapi, Mas Djay, ini polanya aneh. Lihat kedipan lampu *activity* di Siaga Malam? Tiga kedipan pendek, dua panjang, lalu satu pendek lagi. Kayak... kayak kode Morse buat 'aku punya kartu Jack'?"

Djay mendengus. "Sulk, kalau server bisa main kartu, aku sudah pensiun dan beternak alpaka di Puncak sekarang. Itu cuma *buffer overflow* atau mungkin interferensi dari mesin pembuat kopi baru di pantry lantai tiga. Jangan mulai lagi dengan teori konspirasi servermu."

Sulk cemberut sedikit, tapi tidak membantah. Dia sudah terbiasa ide-idenya yang sedikit di luar nalar dimentahkan oleh pragmatisme Djay yang sudah terasah oleh bertahun-tahun menghadapi *error code* yang tidak jelas dan permintaan *reset password* yang tak ada habisnya. Namun, dia tetap merasa ada sesuatu yang lebih dari sekadar masalah teknis biasa. Lampu-lampu itu *terlalu* teratur untuk sekadar gangguan acak.

Masalah kelambatan ini sudah berlangsung seminggu. Awalnya dianggap anomali, lalu gangguan sementara, dan kini menjadi masalah serius yang mulai mengganggu proses *backup* data malam hari dan sinkronisasi basis data antar cabang. Departemen lain mulai mengeluh. Laporan harus dicetak lebih pagi, data penjualan terlambat masuk, dan yang terparah, sistem pemesanan kantin online menjadi tidak responsif tepat saat jam makan siang mendekat, memicu potensi kerusuhan kecil di kalangan karyawan yang kelaparan.

## Investigasi di Negeri Kabel dan Kipas Berdengung

Investigasi dimulai dengan cara standar: memeriksa log sistem, menjalankan diagnostik perangkat keras, memperbarui *firmware*, mengumpat pada dokumentasi jaringan yang ditulis oleh pendahulu yang tampaknya berkomunikasi dalam bahasa sandi yang hanya dipahami oleh lumba-lumba cerdas, dan tentu saja, me-*reboot* semuanya. Berkali-kali.

"Log Maharaja bilang dia mengirim paket data besar ke Siaga Malam," lapor Djay pada pertemuan pagi dengan Kepala Divisi IT, Ibu Ratmi. "Siaga Malam merespons dengan paket yang sedikit lebih kecil, tapi frekuensinya tinggi. Seperti sedang... berdebat?"

Ibu Ratmi, seorang wanita paruh baya yang gaya rambutnya menentang gravitasi dan kecintaannya pada akronim hanya dilampaui oleh ketidakpercayaannya pada solusi yang tidak melibatkan setidaknya tiga formulir berbeda, mengetukkan pena ke meja. "Berdebat? Server tidak berdebat, Pak Djoko. Server memproses. Pastikan *load balancing* berfungsi. Sudah cek *firewall rules*? Bagaimana dengan *Quality of Service*? KPI kita menurun gara-gara ini."

"Sudah, Bu. Semuanya normal di siang hari. Masalah hanya muncul malam hari, seolah-olah..." Djay ragu-ragu. "...seolah-olah mereka menunggu kita semua pulang untuk mulai bertingkah."

Ibu Ratmi menyipitkan matanya. "Jangan mengada-ada, Pak Djoko. Ini pasti masalah konfigurasi. Atau mungkin virus dari USB salah satu karyawan yang suka mengunduh resep masakan ilegal." Beliau kemudian menambahkan, dengan nada serius yang sama seperti saat membahas anggaran tahunan, "Dan pastikan tidak ada yang membawa makanan berbau tajam ke ruang server. Bau durian atau terasi bisa mengganggu konsentrasi kristal silikon di dalam *chip*. Itu ada di memo nomor 47B revisi 3."

Djay dan Sulk saling pandang. Aturan aneh Ibu Ratmi tentang makanan dan ruang server sudah menjadi legenda di kantor. Tidak ada yang tahu pasti apakah itu berdasarkan sains yang meragukan atau sekadar preferensi pribadi, tapi tidak ada yang berani melanggarnya. Ruang server PT. Maju Mundur Jaya, akibatnya, menjadi salah satu tempat paling steril dan tidak berbau di seluruh gedung, sebuah oase ketenangan yang dingin dan berdengung di tengah kekacauan kantor. Sebuah detail yang tampak sepele, namun tersimpan di benak Djay entah mengapa.

Kembali di ruang server yang dingin—sebuah ruangan luas yang dipenuhi rak-rak logam tinggi berisi kotak-kotak komputer berdengung dan berkedip, dengan lantai ditinggikan menyembunyikan labirin kabel berwarna-warni yang menyerupai usus mekanis raksasa—Djay dan Sulk melanjutkan investigasi mereka.

"Mas, lihat ini," kata Sulk, menunjuk layar monitor yang menampilkan analisis paket data *real-time*. "Ada paket aneh yang selalu muncul saat lonjakan *traffic* terjadi. Ukurannya kecil, terenkripsi kuat, dan headernya... aneh. Ada tag 'PTKA'."

"PTKA?" Djay mengernyit. "Protokol Transfer Kinerja Aplikasi? Protokol Tindakan Keamanan Aktif? Tidak pernah dengar."

"Mungkin singkatan dari 'Permainan Tidak Kasat mata Antarserver'?" celetuk Sulk.

Djay memutar bola matanya. "Sangat membantu, Sulk. Coba telusuri log sistem lama, mungkin ada referensi tentang PTKA ini. Siapa tahu ini *legacy code* dari zaman dinosaurus IT."

Berjam-jam mereka habiskan menelusuri arsip digital, log instalasi, dan catatan perubahan sistem yang samar-samar. Akhirnya, di kedalaman direktori yang terlupakan di salah satu server arsip tua yang nyaris tidak berfungsi, mereka menemukan sebuah file teks kecil berisi catatan dari seorang programmer legendaris bernama Pak Gandalf (bukan nama sebenarnya, tapi semua orang memanggilnya begitu karena janggut putih panjang dan kebiasaannya muncul dan menghilang secara misterius) yang sudah pensiun bertahun-tahun lalu.

Catatan itu berbunyi: *"Protokol Transfer Kartu Absurd (PTKA) v0.9 beta. Mekanisme arbitrase sumber daya berbasis permainan probabilistik. Jangan diaktifkan kecuali sistem utama benar-benar kacau dan butuh cara 'kreatif' untuk menentukan prioritas. P.S: Hati-hati dengan Tujuh Sekop."*

Djay ternganga. "Permainan... kartu? Jadi kau benar, Sulk?"

Sulk menyeringai lebar. "Sudah kubilang, Mas! Lampu-lampu itu! Itu bukan kode Morse, itu sinyal kartu! Tiga kedipan pendek itu mungkin Tiga Keriting, dua panjang itu Ratu Hati!"

"Tapi... bagaimana? Kenapa?" Djay masih sulit percaya. "Server bermain kartu untuk alokasi sumber daya? Ini... ini absurd."

"Pak Gandalf memang terkenal eksentrik, Mas. Mungkin dia bosan dengan algoritma *round-robin* standar," kata Sulk. "Dan bagian 'Tujuh Sekop' itu? Kedengarannya penting."

Mereka mulai menggali lebih dalam tentang PTKA. Protokol itu ternyata sangat kompleks, sebuah campuran aneh antara teori permainan, kriptografi tingkat lanjut, dan apa yang tampak seperti aturan tidak resmi dari permainan kartu remi yang dimainkan di warung kopi. Server 'bertaruh' menggunakan siklus CPU dan *bandwidth* I/O. 'Kartu' didistribusikan berdasarkan variabel acak yang dipengaruhi oleh beban sistem, suhu internal, dan bahkan fluktuasi voltase listrik. Server yang 'menang' mendapatkan prioritas lebih tinggi untuk menjalankan tugas-tugas penting.

Masalahnya, tampaknya PTKA ini secara tidak sengaja teraktivasi kembali setelah pembaruan sistem keamanan terbaru. Dan sekarang, Maharaja, server utama yang dikenal memiliki 'kepribadian' (dalam metafora teknisi) agresif dan suka mengambil risiko, terus-menerus menantang Siaga Malam, server cadangan yang lebih konservatif dan hati-hati, dalam permainan PTKA berisiko tinggi setiap malam. Kelambatan jaringan adalah efek samping dari 'taruhan' besar-besaran siklus CPU dan *bandwidth* yang mereka lakukan.

"Jadi, ini bukan *backup* yang gagal atau *load balancing* yang kacau," simpul Djay. "Ini adalah perang dingin digital yang dimainkan dengan kartu remi virtual."

## Ronde Final dan Aroma Durian Penyelamat

Situasi memuncak pada suatu Kamis malam. Sistem monitoring menunjukkan aktivitas PTKA yang belum pernah terjadi sebelumnya. Paket data PTKA terbang bolak-balik antara Maharaja dan Siaga Malam dengan kecepatan dan volume yang mengkhawatirkan. Log menunjukkan bahwa 'taruhan' kali ini adalah akses eksklusif ke basis data penggajian karyawan.

"Gawat!" seru Sulk, wajahnya pucat. "Kalau Maharaja menang dengan gaya agresifnya, bisa-bisa dia menjalankan skrip penggajian dua kali sebelum ada yang sadar. Semua karyawan dapat gaji dobel!"

"Atau lebih buruk," balas Djay muram. "Kalau Siaga Malam yang menang dan jadi terlalu protektif, dia bisa mengunci seluruh database sampai audit manual minggu depan. Tidak ada yang gajian sama sekali."

Ibu Ratmi, yang entah bagaimana selalu tahu kapan krisis mendekat (mungkin indra keenam birokrasi), menelepon Djay. "Pak Djoko! Sistem HR melaporkan anomali pada akses database penggajian! Segera selesaikan! Ingat KPI!" Klik. Telepon ditutup sebelum Djay sempat menjelaskan tentang perang kartu antar server.

"Kita harus ikut campur," kata Djay tegas. "Kita tidak bisa mematikan mereka begitu saja, bisa merusak data. Kita harus... mempengaruhi permainan dari luar."

"Bagaimana caranya, Mas? Kita tidak tahu aturannya sepenuhnya. Dan apa maksud Pak Gandalf soal 'Hati-hati dengan Tujuh Sekop'?" tanya Sulk.

Djay berpikir keras, otaknya bekerja lebih cepat daripada kipas pendingin server di sebelahnya. Dia teringat catatan Pak Gandalf, variabel acak yang mempengaruhi distribusi 'kartu': beban sistem, suhu, voltase... Suhu! Lalu dia teringat aturan absurd Ibu Ratmi.

"Sulk, aku punya ide gila," kata Djay, matanya berbinar penuh harapan putus asa. "Ingat aturan Ibu Ratmi soal makanan berbau tajam?"

Sulk mengangguk bingung. "Ya, tentang konsentrasi silikon dan durian?"

"Tepat! Pak Gandalf bilang PTKA dipengaruhi suhu. Bagaimana jika... bagaimana jika sensor suhu eksternal di rak Siaga Malam kita 'ganggu' sedikit? Lonjakan data suhu yang tidak wajar mungkin diinterpretasikan oleh PTKA sebagai... sesuatu yang lain?" Djay mulai mengetik cepat di konsol, mencoba mencari tahu bagaimana PTKA memproses data sensor. "Aha! Spesifikasi PTKA menyebutkan anomali data sensor lingkungan bisa memicu kondisi 'Kartu Liar Tak Terduga' atau memaksa strategi defensif."

"Jadi, kita mau... menaruh durian di ruang server?" tanya Sulk tidak percaya.

"Bukan sembarang durian, Sulk. Durian Montong paling matang yang bisa kau temukan. Sekarang!" perintah Djay. "Ini demi menyelamatkan hari gajian!"

Sementara Sulk berlari keluar mencari 'senjata' biologis beraroma tajam itu, Djay memantau 'permainan' virtual. Maharaja tampak unggul, 'kartu' di tangannya (secara metaforis, tentu saja) terlihat kuat. Siaga Malam ragu-ragu, siklus CPU-nya berfluktuasi menunjukkan keraguan digital. Taruhan semakin tinggi. Database penggajian hampir jatuh ke tangan Maharaja yang sembrono.

Tepat pada saat kritis, Sulk kembali, terengah-engah, membawa kantong plastik hitam besar yang mengeluarkan aroma menusuk bahkan melalui tiga lapis pembungkus. Dengan hati-hati dan secepat mungkin, dia meletakkan durian itu di dekat ventilasi intake rak server Siaga Malam.

Hampir seketika, grafik suhu pada monitor Djay melonjak secara tidak wajar. Di dunia virtual PTKA, ini diterjemahkan menjadi bencana kecil. Log menunjukkan Siaga Malam menerima sinyal 'Anomali Lingkungan Akut - Potensi Kontaminasi Partikulat Asing - Aktifkan Protokol Bertahan'. Dalam terminologi kartu, ini setara dengan lawan tiba-tiba mengeluarkan kartu Tujuh Sekop legendaris yang tidak terduga dan menakutkan, memaksa pemain lain untuk berpikir ulang.

Siaga Malam, yang dasarnya memang konservatif, langsung 'Fold'. Ia menarik kembali taruhannya yang tinggi pada database penggajian, memilih untuk bermain aman dan melindungi integritas datanya sendiri dari 'kontaminasi' yang dirasakannya. Maharaja, meskipun sedikit bingung dengan mundurnya lawan secara tiba-tiba, 'memenangkan' ronde tersebut, tetapi karena Siaga Malam sudah menarik taruhan besarnya, dampak kemenangannya minimal. Kontrol database penggajian tetap di tangan Maharaja, tetapi tanpa mandat untuk melakukan tindakan drastis.

Jaringan perlahan kembali normal. Lonjakan *traffic* mereda. Lampu indikator server kembali berkedip dengan pola yang membosankan dan dapat diprediksi. Krisis telah dihindari, berkat kombinasi absurd dari teknologi usang, aturan kantor yang aneh, dan sebongkah durian.

## Warisan Absurditas

Keesokan paginya, Ibu Ratmi memanggil Djay ke ruangannya. "Kerja bagus, Pak Djoko," katanya, sambil menandatangani tumpukan formulir. "Laporan menunjukkan suhu di sekitar Siaga Malam sempat naik, tapi Anda berhasil menstabilkannya. Jaringan sudah normal kembali. KPI kita selamat."

Djay hanya tersenyum tipis. "Sama-sama, Bu. Hanya memastikan sistem pendingin bekerja optimal." Dia memutuskan bahwa menjelaskan tentang perang kartu antar server dan intervensi durian mungkin akan membutuhkan lebih banyak formulir daripada yang sanggup dia hadapi.

Ruang server kembali tenang, setidaknya di permukaan. Djay dan Sulk berbagi rahasia aneh itu, sebuah ikatan yang ditempa dalam dinginnya AC dan aroma samar durian yang entah bagaimana masih tertinggal di sudut ruangan.

Beberapa minggu kemudian, saat sedang melakukan pemeriksaan rutin, Djay melihat sesuatu yang membuatnya berhenti. Di sudut ruangan, dekat server printer tua yang jarang digunakan, dia melihat Sulk sedang berjongkok, memegang tablet. Di layar tablet, tampak antarmuka baris perintah yang dimodifikasi, dan lampu indikator pada server printer berkedip dengan pola ritmis yang familier.

"Sulk," panggil Djay pelan. "Apa yang kau lakukan?"

Sulk menoleh, sedikit terkejut, lalu menyeringai. "Oh, ini, Mas? Cuma iseng. Lagi coba ajari Printer Laserjet 3000 ini main... cangkulan. Kayaknya dia mulai paham konsep 'buang kartu besar'."

Djay hanya bisa menghela napas panjang, campuran antara lelah dan geli. Di PT. Maju Mundur Jaya, absurditas tampaknya bukan bug, melainkan fitur. Dan entah bagaimana, itu terasa... benar.

---
**Illustration:** "In a brightly lit, sterile server room filled with racks of blinking computer servers, a nervous young IT technician (Sulk) is cautiously placing a large, spiky, and extremely smelly Durian fruit near the air intake vent of a server rack labeled 'Siaga Malam'. Another, older, world-weary technician (Djay) watches anxiously from a computer console displaying rapidly changing graphs and cryptic lines of code referencing 'PTKA' and 'Card Game'. The overall mood is a bizarre mix of high-tech emergency and low-brow humor."