# Kode Etik Lipatan Pandan

## Kelahiran yang Tak Terhindarkan (Menurut Beberapa Pihak)

Di sudut sebuah kabupaten yang namanya selalu salah dieja dalam formulir resmi pemerintah—sesuatu antara Ronggongbromo dan Ringgengbrama, tergantung tingkat kafein petugas sensus—berdirilah sebuah institusi yang sama membingungkannya: Laboratorium Riset Tenun Digital Terapan (LRTD-T). Jangan tanya apa kepanjangannya atau apa misinya. Tak seorang pun, termasuk direkturnya, Profesor Bambang Untir-Untir, bisa menjelaskannya secara konsisten dalam dua kesempatan berbeda.

Namun, dari rahim ketidakjelasan birokrasi dan antusiasme teknologis yang salah arah inilah lahir PandanScript. Sebuah bahasa pemrograman. Bukan untuk roket, bukan untuk kecerdasan buatan yang mengancam mengambil alih dunia (atau setidaknya pekerjaan kasir minimarket), bukan pula untuk aplikasi kencan yang mempertemukan pecinta durian dengan standar kebersihan gigi yang sama. Tidak. PandanScript diciptakan dengan satu tujuan spesifik, mulia, dan, harus diakui, agak membingungkan: mengendalikan perilaku tikar anyaman.

"Revolusioner!" seru Profesor Bambang pada suatu Selasa pagi yang gerah, sambil menunjuk sebuah tikar pandan standar ukuran 2x3 meter yang tergeletak patuh di lantai laboratorium. Di sebelahnya, Ratih Serabut, programmer junior yang rambutnya mulai menyerupai benang kusut setelah tiga malam tanpa tidur, menyesap kopi dinginnya dengan tatapan kosong. "Dengan PandanScript," lanjut Profesor, matanya berbinar seperti lampu LED murahan, "kita bisa memerintahkan tikar ini untuk, katakanlah, menggulung dirinya sendiri!"

Ratih mendesah. "Prof, kita sudah menghabiskan dana riset tiga tahun untuk membuat tikar bisa menggulung sendiri. Sementara itu, pasar sudah punya teknologi serupa yang disebut... tangan manusia."

"Ah, Ratih, pikiranmu terlalu terikat pada paradigma lama!" Profesor Bambang mengibaskan tangannya, nyaris mengenai tumpukan disket berisi kode sumber versi awal PandanScript yang diberi label "Mungkin_Jalan_V.0.0.1_Alpha_Wingit". "Ini bukan sekadar menggulung! Ini tentang presisi! Tentang algoritma lipatan yang optimal! Bayangkan tikar yang bisa melipat dirinya menjadi bentuk angsa untuk menyambut tamu! Atau tikar sembahyang yang otomatis menghadap kiblat dengan akurasi sepersekian derajat!"

"Saya lebih membayangkan tikar yang error di tengah malam dan mencoba melipat saya seperti origami saat tidur," gumam Ratih pelan, sambil mengetikkan baris perintah terakhir: tikar.gulung(arah='utara', kecepatan='agak_santai', mode_lipatan='lumpia_basah');. Di dekat salah satu sudut tikar, sehelai serat lontar tipis yang disisipkan khusus mulai berpendar redup, menandakan proses kompilasi sedang berjalan. Serat ini, ide brilian Profesor Bambang lainnya, berfungsi sebagai semacam debugger visual primitif, warnanya berubah sesuai status eksekusi kode. Saat ini warnanya hijau kecoklatan, artinya 'sedang berpikir keras, atau mungkin hanya macet'.

## Sintaks yang Berbelit dan Fungsi yang Meragukan

PandanScript, seperti namanya, memiliki sintaks yang terinspirasi dari kerumitan pola anyaman itu sendiri. Variabel dideklarasikan dengan kata kunci anyam, loop menggunakan ulir_terus, dan fungsi kondisional memakai jika_pola(sesuai) ... maka_gerak ... jika_tidak(ya_sudah). Komentar ditulis dengan mengapitnya di antara <!-- serat_lepas --> dan <!-- ujung_kusut -->.

Contoh kode sederhana untuk membuat tikar melambai pelan:
    
    
          anyam kekuatan_lambai = 3;
    anyam durasi_detik = 10;
    anyam target_pengguna = 'tamu_agung'; <!-- Atau 'kucing_tetangga' -->
    
    fungsi lambaikan_tikar(pengguna) {
      jika_pola(pengguna == 'tamu_agung') {
        ulir_terus (i = 0; i < durasi_detik * 2; i++) {
          jika_pola(i % 2 == 0) {
            tikar.gerakkan_ujung('kanan', kekuatan_lambai);
          } jika_tidak(ya_sudah) {
            tikar.gerakkan_ujung('kiri', kekuatan_lambai);
          }
          tunggu(0.5); <!-- Biar gemulai -->
        }
      } jika_tidak(ya_sudah) {
        tikar.diam_saja(status='merajuk');
      }
    }
    
    lambaikan_tikar(target_pengguna);
    <!-- ujung_kusut -->
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Pandanscript

IGNORE_WHEN_COPYING_END

Masalahnya, implementasi fisik dari perintah-perintah ini seringkali menghasilkan interpretasi yang… liar. Perintah tikar.gulung() kadang membuat tikar itu malah melipat dirinya menjadi topi sombrero. Fungsi tikar.ratakan_permukaan() pernah secara misterius membuat semua buku di rak terdekat jatuh berdebam. Dan jangan tanya soal fungsi optimalkan_aliran_fengshui(); Ratih masih trauma setelah tikar itu mencoba menata ulang perabotan lab dengan menyeret sebuah lemari arsip baja ke tengah ruangan.

"Ini bukan bug, Ratih!" Profesor Bambang bersikeras suatu ketika, setelah sebuah tikar yang diprogram untuk menampilkan pola selamat datang malah menghasilkan gambar abstrak mirip cumi-cumi mabuk. "Ini adalah emergent behavior! Kompleksitas tak terduga yang lahir dari interaksi dinamis antara kode dan material!"

"Atau mungkin," balas Ratih datar, sambil menunjuk kabel USB yang terjepit di bawah kaki meja, "koneksinya kendor lagi." Ia memperbaiki kabel itu, dan pola cumi-cumi mabuk seketika berubah menjadi tulisan "SELAMAT DATAN"—kurang huruf 'G', tapi setidaknya ada kemajuan. Serat lontar berpendar di sudut tikar berkedip-kedip dengan warna kuning cerah, kode internal untuk 'hampir benar, tapi jangan terlalu berharap'.

## Kunjungan Pak Lurah dan Demonstrasi yang Tak Terlupakan

Kabar tentang PandanScript, meski samar dan seringkali dibumbui rumor tentang tikar yang bisa meramal cuaca atau memesan pizza, akhirnya sampai ke telinga Pak Lurah Ganjil. Beliau adalah pejabat lokal yang menandatangani proposal pendanaan awal LDTD-T, sebagian besar karena judulnya mengandung kata "Terapan" dan "Digital", dua kata sakti yang selalu berhasil meluluhkan hati komite anggaran.

Pak Lurah Ganjil, seorang pria berperut buncit dengan kegemaran memakai batik motif parang rusak dikombinasikan dengan sepatu olahraga neon, memutuskan untuk melakukan inspeksi mendadak. Beliau ingin melihat langsung "revolusi tikar" yang didanai oleh pajak rakyat yang susah payah dikumpulkan dari retribusi parkir pasar dan denda keterlambatan pengembalian buku perpustakaan desa.

"Jadi, Profesor," kata Pak Lurah, berdiri canggung di tengah lab yang penuh kabel berseliweran dan aroma samar pandan bercampur ozon dari server yang kepanasan. "Mana ini tikar pintarnya? Saya dengar bisa bikin kopi?"

Profesor Bambang tertawa terbahak-bahak, tawa yang terdengar sedikit panik. "Oh, tentu tidak, Pak Lurah! Belum sampai situ! Tapi kami punya sesuatu yang lebih mengesankan!" Ia memberi isyarat pada Ratih, yang dengan enggan mengetikkan perintah demo. jalankan_skrip('demo_pamungkas_v3_final_fix_banget.pds');

"Kami akan menunjukkan fungsi 'Penyambutan Tamu Kehormatan'!" seru Profesor Bambang. "Tikar ini akan secara otomatis membentang, menampilkan pola selamat datang yang dinamis, dan melakukan sedikit gerakan hormat!"

Tikar di lantai mulai bergetar. Serat lontar berpendar di sudutnya berubah menjadi merah padam—kode untuk 'bahaya laten atau kesalahan fatal segera terjadi'.

"Seharusnya tidak merah," bisik Ratih cemas.

"Shhh, mungkin itu bagian dari efek dramatis," balas Profesor Bambang, sama cemasnya.

Tikar itu tiba-tiba melesat membentang dengan kecepatan mengerikan, ujungnya nyaris mengenai sepatu neon Pak Lurah. Alih-alih pola selamat datang, permukaannya menampilkan serangkaian simbol acak yang lebih mirip hieroglif Mesir kuno yang digambar oleh balita hiperaktif. Lalu, alih-alih gerakan hormat, kedua ujung tikar terangkat dan mulai bertepuk tangan—dengan suara debukan keras yang menggema di ruangan. Debu pandan beterbangan.

Pak Lurah Ganjil terbatuk. "Menarik," katanya, berusaha terdengar terkesan sambil menyeka debu dari kumisnya. "Jadi, tepuk tangan. Untuk apa?"

"Itu... apresiasi spontan terhadap kehadiran Bapak!" Profesor Bambang mencoba menyelamatkan situasi. "Kecerdasan buatannya mengenali aura kepemimpinan Bapak!"

Tepukan tikar semakin cepat dan keras. Salah satu ujungnya terlepas dari mekanisme penggerak dan terbang melintasi ruangan, menabrak tumpukan laporan penelitian tentang "Analisis Tegangan Puntir pada Serat Nanas Kering Akibat Kelembaban Udara".

"Saya rasa dia sangat mengapresiasi Bapak," tambah Ratih datar, sambil diam-diam menekan tombol Ctrl+Alt+Delete pada keyboard yang terhubung ke tikar. Tepukan berhenti mendadak. Tikar itu terdiam, menampilkan pola cumi-cumi mabuk lagi. Serat lontar di sudutnya kini berkedip-kedip oranye, kode untuk 'butuh istirahat panjang dan mungkin terapi'.

Pak Lurah Ganjil berdeham. "Profesor, dana riset berikutnya mungkin akan sedikit... dievaluasi ulang. Mungkin fokus pada sesuatu yang lebih... mendasar? Seperti, sapu lidi otomatis?"

## Krisis Eksistensial Tikar (atau Hanya Bug Biasa?)

Sepeninggal Pak Lurah Ganjil, suasana di LDTD-T menjadi muram. Dana terancam dipotong, motivasi anjlok, dan tikar-tikar percobaan mulai menunjukkan perilaku yang semakin aneh. Satu tikar mulai melipat dirinya menjadi bentuk-bentuk geometris kompleks setiap kali hujan turun. Tikar lain menolak digulung kecuali diputarkan lagu keroncong nostalgia. Yang paling mengganggu adalah tikar di ruang utama, yang mulai menampilkan pesan-pesan samar di malam hari menggunakan serat lontar berpendar yang kini entah bagaimana bisa menampilkan teks sederhana.

"Semalam dia menulis 'MENGAPA AKU DI SINI?'," lapor Ratih pada Profesor Bambang suatu pagi, lingkaran hitam di bawah matanya semakin pekat.

"Fascinating!" seru Profesor. "Dia mulai mempertanyakan keberadaannya! Ini lompatan kuantum dalam kecerdasan artifisial berbasis anyaman!"

"Atau mungkin," kata Ratih lelah, "ada korsleting di papan sirkuitnya yang terhubung ke kamus internal." Dia menunjuk ke sebuah area di bawah tikar di mana seekor cicak malang terlihat gepeng dan sedikit hangus di dekat salah satu konektor daya. "Mungkin ini penyebabnya?"

Profesor Bambang mengamati cicak itu dengan saksama. "Hmm, bisa jadi. Tapi kita tidak boleh mengesampingkan kemungkinan pencerahan filosofis. Kita perlu menjalankan diagnostik lebih lanjut. Coba kompilasi ulang kernel Kesadaran_Semu.pds dengan flag \--abaikan_reptil_gepeng."

Ratih menghela napas panjang. Kadang ia bertanya-tanya apakah pekerjaan ini sepadan dengan kewarasannya yang perlahan terkikis. Ia mulai mengetik, mengabaikan kedutan aneh di kelopak mata kirinya.

Sementara itu, di sudut ruangan, tikar demo yang tadi bertepuk tangan mulai bergerak pelan. Serat lontar berpendar di ujungnya yang masih utuh menyala redup, membentuk satu kata: "BOSAN".

## Malam Gelap Gulita dan Serat yang Berbicara

Beberapa minggu kemudian, saat semangat tim berada di titik terendah dan ancaman penutupan laboratorium semakin nyata, bencana melanda desa. Bukan bencana alam, melainkan pemadaman listrik total akibat gardu induk lokal disambar petir saat seorang teknisi mencoba mengusir seekor musang dengan galah bambu yang ternyata masih basah.

Gelap gulita menyelimuti LDTD-T. Layar monitor mati, server berdengung pelan lalu hening, lampu darurat berkedip sebentar lalu menyerah. Hanya ada suara jangkrik di luar dan desahan kolektif Ratih dan Profesor Bambang.

"Habislah kita," keluh Profesor. "Bagaimana kita bisa mendemonstrasikan kemajuan jika tidak ada listrik?"

"Mungkin ini pertanda, Prof," kata Ratih. "Pertanda untuk kembali ke teknologi dasar. Seperti obor, atau lilin."

Saat itulah mereka melihatnya. Di tengah kegelapan total, satu-satunya sumber cahaya berasal dari tikar utama di tengah ruangan. Serat lontar berpendar yang biasanya hanya menampilkan warna status atau teks sederhana, kini bersinar terang dengan warna hijau stabil yang menenangkan. Bukan sekadar bersinar, serat itu membentuk pola yang rumit dan jelas di seluruh permukaan tikar.

"Apa itu?" bisik Ratih, matanya menyipit.

Profesor Bambang ternganga. "Itu... itu bukan kode. Itu bukan teks. Itu... pola anyaman!"

Benar saja. Serat berpendar itu meniru pola anyaman tradisional yang sangat rumit, pola yang hanya dikuasai oleh pengrajin paling ahli di desa, pola yang konon katanya digunakan untuk menandai lokasi harta karun legendaris peninggalan kerajaan kuno setempat. Pola yang sama yang pernah Ratih lihat di sebuah buku sejarah lusuh di perpustakaan desa, dan dia ingat pernah iseng memasukkannya sebagai easter egg dalam salah satu library PandanScript berbulan-bulan lalu, dalam file bernama Aset_Grafis_GakPenting.lib. Dia bahkan menggunakan konstanta SERAT_LONTAR_BERPENDAR_MAKSIMAL untuk nilai kecerahannya, berpikir tidak akan pernah dipakai.

"Ratih," kata Profesor Bambang pelan, suaranya penuh kekaguman bercampur kebingungan. "Bagaimana bisa tikar ini menampilkan pola itu? Dan mengapa sekarang?"

Ratih terdiam sejenak, otaknya yang lelah mencoba menghubungkan titik-titik. Pemadaman listrik... satu-satunya komponen yang masih aktif adalah papan sirkuit kecil bertenaga baterai cadangan yang mengontrol serat lontar... fungsi diagnostik darurat... file library aset grafis...

"Prof," kata Ratih perlahan. "Saya rasa... saat listrik padam, sistem masuk ke mode failsafe. Dan satu-satunya output visual yang bisa ditampilkannya dengan daya minimal adalah... aset grafis paling sederhana yang tersimpan di memori paling dasar. Pola anyaman itu."

Keheningan menyelimuti ruangan, hanya dipecah oleh cahaya hijau berpendar dari tikar. Pola itu tampak agung dan misterius dalam kegelapan.

"Jadi," lanjut Ratih, "bukan kecerdasan buatan, bukan pesan dari alam baka, bukan pula kode rahasia."

"Lalu apa?" tanya Profesor Bambang, masih terpukau oleh pola itu.

Ratih tersenyum tipis, senyum pertama dalam beberapa minggu. "Itu... screensaver, Prof. Itu pada dasarnya adalah screensaver paling mahal dan paling tidak efisien di dunia."

Profesor Bambang menatap tikar itu, lalu menatap Ratih, lalu kembali ke tikar. Ekspresinya perlahan berubah dari kekaguman menjadi pemahaman yang agak getir, lalu akhirnya menjadi tawa kecil yang tertahan. Tawa itu perlahan membesar menjadi gelak tawa yang menggema di laboratorium yang gelap, sebuah tawa absurditas murni di hadapan sebuah tikar yang, dalam kondisi darurat, memutuskan untuk menampilkan pola anyaman kuno sebagai bentuk hibernasi digital. Mungkin, pikir Ratih, PandanScript memang punya tujuan, meskipun tujuan itu jauh lebih aneh dan jauh lebih tidak berguna daripada yang pernah mereka bayangkan. Setidaknya, serat lontar berpendar itu cukup terang untuk mencari senter.

---

**Illustration:** "An absurdly cluttered laboratory where wires are tangled with colorful yarn. In the center, a large woven pandan mat lies on the floor. One corner of the mat has a special glowing fiber woven into it, currently displaying the cryptic text 'BOSAN' (Bored) in dim orange light. A slightly singed, flattened gecko is visible near a power connector under the mat. An eccentric professor with wild hair (Profesor Bambang) stares at the mat with confused fascination, while a tired-looking junior programmer (Ratih) facepalms beside a computer displaying complex but nonsensical code labeled 'PandanScript'. Indonesian setting details visible, batik patterns mixed with tech elements."
