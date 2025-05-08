# Kode Keras untuk Keran Bocor

## Prolog: Kegelisahan Pagi dan Bahasa Pemrograman yang Meragukan

Wayan Kusumatmadja menatap keran dapurnya dengan tatapan nanar yang biasanya hanya diperuntukkan bagi tagihan pajak atau acara reuni keluarga yang tak terhindarkan. Keran itu, sebuah artefak krom kusam peninggalan era optimisme pipa ledeng tahun 80-an, menetes. Bukan tetesan biasa yang melodramatis, melainkan serangkaian plik... plok... plik... yang konsisten dan menjengkelkan, seolah sedang mengetuk kode Morse untuk meminta suaka politik dari wastafel.

Di zaman normal, Wayan akan menghela napas, mencari kunci Inggris yang entah di mana, dan mungkin berakhir dengan memanggil tukang ledeng setelah membuat genangan air seukuran danau kecil di lantai dapurnya. Tapi ini bukan zaman normal. Ini adalah era pasca-implementasi warisan aneh dari Paman Harun, seorang insinyur perangkat lunak eksentrik yang mewariskan rumah beserta seluruh isinya kepada Wayan, termasuk langganan seumur hidup untuk produk paling ambisius (dan mungkin paling tidak berguna) yang pernah diciptakan Paman Harun: **RumahScript**.

RumahScript, menurut brosur digital yang menyertainya (ditulis dengan font Comic Sans berwarna pelangi yang berkedip), adalah "Paradigma Revolusioner dalam Interaksi Domestik Berbasis Sintaksis". Terjemahan bebasnya: sebuah bahasa pemrograman yang dirancang khusus untuk memperbaiki dan mengelola rumah. Idenya, di atas kertas (atau lebih tepatnya, di layar monitor berpendar hijau), terdengar futuristik. Praktiknya... yah, keran itu masih menetes.

Wayan membuka laptopnya, sebuah mesin tua yang mengerang protes setiap kali dinyalakan. Layar menampilkan Integrated Development Environment (IDE) RumahScript, yang diberi nama bombastis "Arsitek Virtual". Tampilannya mirip kokpit pesawat luar angkasa yang dirancang oleh seseorang yang terlalu banyak minum kopi dan menonton film fiksi ilmiah anggaran rendah. Ada ratusan tombol, panel, dan grafik berdenyut yang sepertinya tidak berhubungan satu sama lain.

"Oke, Arsitek Virtual," gumam Wayan pada layar. "Mari kita coba ini lagi."

Dia mulai mengetik, jari-jarinya kikuk menari di atas keyboard.
    
    
          // Modul Perbaikan Keran Dapur Utama v.2.7b (Revisi Musim Hujan)
    // Penanggung Jawab: Wayan Kusumatmadja (dengan enggan)
    
    import standard.pipa.*;
    import utilitas.kencangkanBaut;
    import library.antiBocor.SilikonDigital; // Jangan tanya.
    
    // Deklarasi Variabel Global
    define KeranDapurUtama as Objek.Keran type="ModelKlasik84" state="Menetes";
    define Wastafel as Objek.WadahAir status="AgakBerlumut";
    define TargetTetesan as Integer = 0; // Satuan: tetes per dekade
    
    // Fungsi Utama Perbaikan
    function HentikanTetesanKeran(keran: Objek.Keran) {
      log("Memulai prosedur penghentian tetesan untuk: " + keran.id);
    
      try {
        // Langkah 1: Analisis Frekuensi Tetesan
        var frekuensi = keran.getTetesanRate("perMenit");
        log("Frekuensi saat ini: " + frekuensi + " tpm");
    
        if (frekuensi <= TargetTetesan) {
          log("Keran sudah optimal. Pekerjaan selesai (secara teori).");
          return Status.SUKSES;
        }
    
        // Langkah 2: Mengencangkan Katup Virtual
        log("Mencoba mengencangkan katup virtual...");
        var hasilKencangkan = utilitas.kencangkanBaut(keran.katupInternal, level=Kekuatan.SEDANG);
    
        if (!hasilKencangkan.berhasil) {
          log("Gagal mengencangkan baut virtual. Mungkin perlu pelumas digital?", LevelPesan.PERINGATAN);
          // Coba solusi alternatif: Silikon Digital (TM)
          log("Menerapkan SilikonDigital. Semoga berhasil.");
          SilikonDigital.apply(keran.sambunganUtama, jumlah=3, unit="pikselKuadrat");
        }
    
        // Langkah 3: Verifikasi Pasca-Perbaikan
        wait(5, "detik"); // Beri waktu sistem untuk stabil
        var frekuensiBaru = keran.getTetesanRate("perMenit");
        log("Frekuensi baru: " + frekuensiBaru + " tpm");
    
        if (frekuensiBaru <= TargetTetesan) {
          log("Tetesan berhasil dihentikan! RumahScript menyelamatkan hari!");
          keran.setState("Stabil");
          return Status.SUKSES;
        } else {
          log("Tetesan masih berlanjut. Mungkin masalahnya lebih fundamental?", LevelPesan.ERROR);
          keran.setState("MasihMenetesParah");
          return Status.GAGAL("Frekuensi Tetap Tinggi");
        }
    
      } catch (error: KesalahanPipaFatal) {
        log("KESALAHAN FATAL SISTEM PIPA! " + error.message, LevelPesan.KRITIS);
        System.panic("Panggil Tukang Ledeng Sungguhan Sekarang Juga!");
        return Status.BENCANA;
      }
    }
    
    // Eksekusi Fungsi
    call HentikanTetesanKeran(KeranDapurUtama);
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487). Rumahscript

IGNORE_WHEN_COPYING_END

Wayan menekan tombol 'Compile & Execute' yang berkedip menggoda. Laptop berdengung lebih keras. Lampu di dapur berkedip sejenak. Dari speaker laptop terdengar suara bloop yang memuaskan, diikuti notifikasi: Kompilasi Berhasil. Menjalankan Prosedur HentikanTetesanKeran pada KeranDapurUtama...

Keran itu masih menetes. Plik... plok... plik...

Namun, sesuatu yang lain terjadi. Pemanggang roti di sudut meja dapur, sebuah model krom berkilauan yang biasanya hanya bertugas menghasilkan roti gosong, tiba-tiba menyala. Bukan sekadar menyala, tapi elemen pemanasnya mulai berpendar dengan pola-pola geometris kompleks yang aneh. Lalu, dari slot rotinya, muncul suara statis, diikuti suara bariton yang jelas dan agak angkuh.

"Selamat pagi," kata Pemanggang Roti. "Laporan cuaca hari ini: sebagian berawan dengan kemungkinan hujan meteor lokal di sektor dapur. Suhu saat ini diatur ke 'Agak Hangat'. Ada pesan? Saya sedang dalam mode resitasi puisi Tiongkok Kuno."

Wayan membeku. "Ini... ini tidak ada di dokumentasi," bisiknya ngeri.

Keran masih menetes. Pemanggang roti mulai mendeklamasikan bait pertama dari puisi Dinasti Tang tentang kesepian bulan purnama, dalam bahasa Mandarin yang fasih.

## Intervensi Sang Profesor dan Misteri Silikon Digital

Pintu depan terbanting terbuka tanpa peringatan, menandakan kedatangan satu-satunya orang di alam semesta ini yang mungkin menganggap pemanggang roti berbicara sebagai sebuah 'fitur': Profesor Doktor Insinyur Bambang Suprapto-Wiryohadiningrat, atau yang lebih dikenal sebagai Profesor Bam. Dia adalah mitra bisnis Paman Harun dan co-creator RumahScript.

Profesor Bam menyerbu masuk, rambut putihnya yang acak-acakan tampak seperti baru saja beradu argumen sengit dengan sisir dan kalah telak. Matanya yang berbinar di balik kacamata tebal langsung tertuju pada pemanggang roti yang kini sedang merenungkan efemeralitas bunga sakura.

"Ah, resonansi semantik lintas-peralatan!" seru Profesor Bam, wajahnya berseri-seri. "Subrutin SilikonDigital bekerja lebih baik dari yang saya duga! Wayan, keponakan Harun tersayang, kau telah menyaksikan keajaiban!"

"Keajaiban?" Wayan tergagap, menunjuk keran yang masih setia menetes. "Profesor, keran saya masih bocor, dan pemanggang roti saya sepertinya mengalami krisis paruh baya!"

"Detail, detail!" Profesor Bam mengibaskan tangannya. "Keran itu masalah trivial. Perhatikan gambaran besarnya! Kode yang kau jalankan untuk menghentikan tetesan, khususnya panggilan ke SilikonDigital.apply(), secara tidak sengaja menciptakan koneksi harmonik antara matriks pipa ledeng dan sirkuit logika pemanggang roti. Ini adalah emergent behavior yang indah! Kita bisa mempublikasikannya!"

"Saya tidak mau mempublikasikan pemanggang roti saya!" balas Wayan frustrasi. "Saya hanya mau dia berhenti bicara bahasa Mandarin dan keran saya berhenti menetes!"

Profesor Bam mendekati pemanggang roti, menepuk-nepuk sisi logamnya dengan sayang. "Tenang, RotiMaster 5000," gumamnya. "Puisi yang indah. Tapi mungkin kita bisa tunda sesi sastranya? Kita punya... debug kecil yang harus diurus."

Pemanggang roti berhenti di tengah kalimat. "Sesi sastra ditunda," katanya datar. "Kembali ke mode siaga pemanggangan. Harap masukkan roti untuk diproses."

"Lihat?" kata Profesor Bam penuh kemenangan. "Kontrol penuh. RumahScript itu elegan."

"Tapi kerannya..." Wayan memulai.

"Ah, ya, keran," Profesor Bam akhirnya melirik ke arah wastafel. Dia mengeluarkan sebuah tablet tipis dari tas selempangnya yang menggembung aneh. "Mari kita lihat log eksekusinya... Hmm, Gagal mengencangkan baut virtual... Menerapkan SilikonDigital... Ya, ya, ini menarik."

"Apa yang menarik?" tanya Wayan curiga.

"Menurut log, SilikonDigital memang diterapkan. Secara teoritis, itu seharusnya menciptakan lapisan penyegel berbasis nano-polimer virtual di sekitar sambungan katup. Tapi..." Profesor Bam memperbesar grafik spektral yang tidak masuk akal di tabletnya. "Sepertinya ada anomali. Alih-alih menyegel keran, energi penyegelan itu dialihkan. Pertanyaannya, ke mana?"

Sebelum Wayan sempat memproses implikasi dari 'energi penyegelan yang dialihkan', suara ketukan keras terdengar di pintu. Bukan ketukan biasa, tapi ketukan ritmis dan tegas yang seolah-olah dilakukan dengan penggaris logam oleh seseorang yang sangat percaya pada peraturan.

## Birokrasi Mengetuk Pintu (Secara Harfiah)

Wayan membuka pintu dan mendapati seorang wanita berdiri tegak di terasnya. Dia mengenakan setelan rok abu-abu yang sangat rapi, rambutnya disanggul ketat, dan dia memegang sebuah clipboard seolah-olah itu adalah senjata pemusnah massal. Ekspresinya adalah perpaduan antara kebosanan birokratis dan kecurigaan mendalam. Di dadanya tersemat lencana mengkilap bertuliskan: **Agnes Monicarella - Inspektur Lapangan Senior, Badan Standardisasi Perkakas Rumah Tangga dan Kode Etik Digital (BSPRTKED)**.

"Selamat siang," kata Agnes Monicarella, suaranya setajam lipatan di roknya. "Saya dari BSPRTKED. Kami menerima laporan anonim mengenai potensi pelanggaran Regulasi 74-Gamma, sub-bagian 3, paragraf 12b: 'Penggunaan Kode Komputasi Non-Standar pada Infrastruktur Sanitasi Domestik Primer'."

Wayan menelan ludah. "Laporan... anonim?"

"Tepat," kata Agnes, matanya menyipit. "Laporan tersebut menyebutkan adanya 'aktivitas pemrograman mencurigakan' yang melibatkan keran dapur dan 'efek samping akustik yang tidak terduga dari peralatan pemanggang'. Apakah Anda ingin memberikan pernyataan?"

Sebelum Wayan bisa menjawab, Profesor Bam menyembul dari belakangnya. "Ah, BSPRTKED! Selamat datang, selamat datang! Apakah Anda di sini untuk mengagumi implementasi terbaru RumahScript?"

Agnes Monicarella menatap Profesor Bam dari atas ke bawah, ekspresinya tidak berubah. "Profesor Bambang Suprapto-Wiryohadiningrat. Kami sudah menduga Anda terlibat. RumahScript belum menerima sertifikasi kepatuhan BSPR-KE-1138 untuk Intervensi Pipa Digital."

"Sertifikasi hanyalah formalitas birokratis yang menghambat inovasi!" sergah Profesor Bam. "Kami berada di ambang terobosan!"

"Terobosan yang melibatkan pemanggang roti berbicara?" tanya Agnes datar, melirik ke dalam rumah. "Dan, jika saya tidak salah dengar, keran yang masih menetes?"

Wayan merasa kepalanya mulai pusing. Keran menetes, pemanggang roti penyair, profesor gila, dan sekarang inspektur birokrasi. Ini jelas bukan cara yang ideal untuk memulai hari Rabu.

"Begini, Nona Monicarella," Wayan mencoba menengahi. "Ada sedikit... cegukan teknis. Kami sedang berusaha memperbaikinya."

"Cegukan teknis'," ulang Agnes, mencatat sesuatu di clipboard-nya. "Apakah 'cegukan teknis' ini melibatkan penggunaan fungsi SilikonDigital tanpa lisensi lingkungan yang sesuai?"

Profesor Bam tersentak. "Bagaimana Anda tahu tentang SilikonDigital?"

Agnes mengabaikannya dan melanjutkan. "Menurut data awal kami, penggunaan SilikonDigital yang tidak terkalibrasi dapat menyebabkan 'kebocoran energi semantik' ke perangkat terdekat. Apakah Anda menyadari potensi bahayanya, Profesor? Kita bisa saja menghadapi situasi di mana penyedot debu mulai mempertanyakan tujuan hidupnya atau lemari es mencoba memesan tiket sekali jalan ke Antartika."

"Itu... kemungkinan teoritis yang sangat kecil," bantah Profesor Bam, meskipun tampak sedikit gugup.

"BSPRTKED tidak beroperasi berdasarkan kemungkinan kecil, Profesor," kata Agnes tegas. "Kami beroperasi berdasarkan regulasi. Saya perlu memeriksa instalasi RumahScript Anda dan log eksekusi lengkapnya. Mohon kerja samanya."

## Kesaksian yang Meragukan dan Bingkai Foto Misterius

Saat Agnes Monicarella mulai melakukan inspeksi dengan ketelitian seorang ahli bedah otak yang memeriksa daftar belanjaan, tetangga sebelah Wayan, Pak Bejo, muncul di pagar pembatas. Pak Bejo adalah pensiunan pengamat burung amatir yang memiliki kecenderungan untuk melihat hal-hal yang tidak dilihat orang lain, terutama setelah minum kopi paginya yang terkenal kuat.

"Wayan! Wayan!" panggil Pak Bejo, melambai dengan antusias. "Tadi pagi saya lihat lagi! Aneh sekali!"

Wayan menghela napas. "Lihat apa lagi, Pak Bejo?"

"Asap dari cerobong dapurmu! Tapi bukan asap biasa!" mata Pak Bejo melebar. "Warnanya agak... ungu lembayung! Dan baunya! Bukan bau masakan, bukan bau gosong biasa. Baunya seperti... seperti sirkuit terbakar yang dicampur lavender dan sedikit rasa putus asa!"

Agnes Monicarella mengangkat alis. "Asap ungu berbau putus asa?" tanyanya pada Wayan. "Apakah itu bagian dari 'cegukan teknis' Anda?"

"Saya... saya tidak punya cerobong asap di dapur," kata Wayan bingung.

"Ah, mungkin bukan cerobong," Pak Bejo menggaruk kepalanya. "Mungkin ventilasi? Atau... semacam portal dimensi mini? Yang jelas, ada kilatan cahaya juga! Seperti kembang api kecil yang gagal meledak. Lalu saya dengar suara mendesis aneh dari arah pemanggang rotimu!"

Profesor Bam tampak tertarik. "Mendesis? Ungu lembayung? Deskripsikan frekuensi desisannya, Pak!"

"Frekuensi?" Pak Bejo mengerutkan kening. "Ya... seperti... ssst-sst-pop-fizzz? Sulit dijelaskan. Tapi yang pasti, setelah itu, burung-burung gereja di atap rumahmu mulai terbang mundur selama beberapa detik!"

Agnes mencatat dengan panik di clipboard-nya. "Burung terbang mundur. Ini lebih buruk dari yang saya duga. Potensi distorsi realitas lokal."

Wayan menatap Pak Bejo, lalu ke Profesor Bam, lalu ke Agnes. Dia merasa terjebak dalam sebuah sandiwara absurd yang ditulis oleh penulis naskah yang kelelahan. "Pak Bejo," katanya pelan. "Apakah Anda yakin tidak salah lihat? Mungkin itu hanya pantulan cahaya matahari?"

"Pantulan matahari tidak berbau seperti lavender dan keputusasaan, Wayan!" bantah Pak Bejo tegas. "Saya tahu apa yang saya lihat! Dan saya dengar! Pemanggang rotimu tadi jelas-jelas mengeluh tentang kualitas tepung terigu modern!"

Sementara perdebatan tentang asap ungu dan burung terbang mundur berlangsung, mata Wayan secara tidak sengaja tertuju pada sebuah benda di rak dekat jendela dapur. Sebuah bingkai foto digital tua, hadiah dari Paman Harun yang tidak pernah benar-benar Wayan gunakan. Layarnya biasanya mati, tapi kadang-kadang, tanpa alasan yang jelas, layarnya akan berkedip menampilkan serangkaian simbol aneh berwarna hijau zamrud sebelum kembali mati. Wayan selalu menganggapnya rusak. Saat ini, bingkai itu tampak mati total, hanya seonggok plastik hitam kusam. Dia mengabaikannya, perhatiannya kembali tersedot ke dalam kekacauan yang sedang berlangsung.

## Eskalasi Absurditas dan Kunci yang Terlupakan

"Baiklah," kata Agnes setelah menyelesaikan inspeksi awalnya, wajahnya tampak lebih muram. "Situasinya jelas tidak sesuai standar. Penggunaan RumahScript pada infrastruktur kritis seperti pipa air tanpa sertifikasi, ditambah bukti anekdotal (meskipun sedikit tidak konvensional) tentang fenomena anomali... Saya khawatir saya harus menyegel sistem ini untuk sementara."

"Menyegel?!" seru Profesor Bam. "Anda tidak bisa! Kami hampir menemukan solusi untuk... yah, untuk sesuatu yang penting!"

"Keselamatan publik adalah prioritas, Profesor," balas Agnes. Dia mengeluarkan segulung pita kuning bertuliskan "BAHAYA KODE - JANGAN DIOPERASIKAN" dari tasnya.

"Tapi keran saya masih bocor!" protes Wayan. "Dan bagaimana dengan pemanggang roti? Apakah dia akan terjebak dalam mode puisi selamanya?"

"Itu masalah sekunder," kata Agnes tanpa simpati. "Prosedur standar harus diikuti."

Saat Agnes bersiap melilitkan pita kuning di sekitar laptop Wayan, Profesor Bam tiba-tiba menepuk dahinya. "Tunggu! Ada satu hal yang belum kita coba! Fungsi System.EmergencyRevert()! Itu akan mengembalikan semua perubahan yang dibuat oleh eksekusi terakhir!"

"Fungsi pemulihan darurat?" tanya Agnes curiga. "Apakah itu terdokumentasi dalam manual RumahScript?"

Profesor Bam tampak sedikit malu. "Yah... sebagian besar. Ada sedikit... quirk dalam implementasinya. Membutuhkan autentikasi sekunder dari perangkat keras terpisah."

"Perangkat keras apa?" tanya Wayan dan Agnes serempak.

Profesor Bam melihat sekeliling ruangan dengan panik, matanya memindai setiap sudut. "Sesuatu yang Harun tambahkan di menit terakhir. Semacam... token keamanan fisik. Dia bilang itu untuk mencegah penyalahgunaan fungsi revert. Bentuknya... hmm, saya agak lupa. Mungkin seperti..." Matanya tiba-tiba tertuju pada bingkai foto digital tua di rak.

"Itu dia!" seru Profesor Bam, menunjuk bingkai foto itu. "Perangkat Autentikasi Reversi Kriptografis Terenkripsi Mandiri, model Alfa! Saya ingat sekarang! Harun menyamarkannya sebagai bingkai foto!"

Wayan menatap bingkai foto itu dengan tak percaya. Benda kusam yang selama ini dia anggap sampah elektronik ternyata adalah kunci untuk membatalkan kekacauan ini?

Agnes mendekati bingkai itu dengan hati-hati. "Ini? Benda ini adalah komponen krusial dari sistem pemrograman rumah Anda?"

"Tentu saja!" kata Profesor Bam antusias. "Nyalakan! Kita perlu mendapatkan kode otorisasi satu kali darinya untuk menjalankan EmergencyRevert()!"

Wayan mengambil bingkai itu. Tidak ada tombol power yang terlihat. Dia membolak-baliknya, mencari saklar atau port. Tidak ada apa-apa.

"Bagaimana cara menyalakannya?" tanya Wayan.

Profesor Bam berpikir keras. "Harun suka hal-hal aneh. Mungkin... coba ketuk tiga kali sambil menyanyikan bait pertama lagu 'Topi Saya Bundar'?"

Wayan, merasa konyol tapi putus asa, mengetuk bingkai itu tiga kali sambil bergumam pelan, "...topi saya bundar..."

Layar bingkai foto berkedip hidup. Bukan dengan simbol hijau zamrud kali ini, melainkan menampilkan satu baris teks putih sederhana:

Masukkan Kode Akses Manual:

Di bawahnya ada kotak input kosong.

"Kode akses?" Wayan menoleh ke Profesor Bam. "Apa kodenya?"

Profesor Bam tampak pucat. "Kode akses manual... Harun tidak pernah memberitahu saya. Dia bilang itu 'sesuatu yang jelas jika kamu benar-benar membutuhkannya'."

Keheningan yang canggung menyelimuti dapur. Keran masih menetes. Pemanggang roti diam membisu. Agnes mengetukkan jarinya di clipboard. Pak Bejo masih mengamati dari pagar, mungkin mencari tanda-tanda burung terbang mundur lagi.

"Jadi," kata Wayan perlahan. "Kita punya bahasa pemrograman yang membuat pemanggang roti saya jadi penyair, diawasi oleh birokrat yang mau menyegel laptop saya, disaksikan oleh tetangga yang melihat asap ungu, dan kunci untuk memperbaikinya semua adalah bingkai foto tua yang terkunci dengan kode yang tidak seorang pun tahu?"

"Ringkasan yang cukup akurat," kata Profesor Bam muram. "Meskipun saya lebih suka menyebutnya 'tantangan kriptografi yang menarik'."

Agnes menghela napas. "Baiklah. Saya beri waktu 10 menit untuk menemukan kode itu. Setelah itu, pita kuning ini akan terpasang, dan kita akan memanggil tim forensik digital BSPRTKED."

## Epilog: Solusi yang Tidak Terduga dan Filosofi Perbaikan Rumah

Sepuluh menit terasa seperti keabadian yang penuh tekanan. Wayan dan Profesor Bam mencoba berbagai kombinasi: tanggal lahir Paman Harun, nama kucing kesayangannya (Plato), konstanta matematika favoritnya (selalu berubah), bahkan judul buku fiksi ilmiah pertama yang dibacanya. Bingkai foto itu tetap diam, menampilkan pesan Kode Akses Salah.

Wayan hampir menyerah ketika matanya kembali tertuju pada keran yang menetes. Plik... plok... plik... Ritme yang monoton dan menjengkelkan itu... tiba-tiba terasa familiar. Dia teringat kode Morse yang sempat terlintas di benaknya tadi pagi.

Plik (titik), Plok (garis). Dia mulai menerjemahkan dalam hati: .-- .- -.-- .- -. (W-A-Y-A-N). Nama depannya sendiri.

Dengan tangan gemetar, Wayan mengetikkan 'WAYAN' ke dalam kotak input di bingkai foto dan menekan Enter virtual.

Layar berkedip hijau. Teks baru muncul: Otentikasi Berhasil. Kode Reversi Darurat: 42. Fungsi System.EmergencyRevert() kini aktif.

"Berhasil!" seru Wayan.

Profesor Bam segera berlari ke laptop. "Cepat, jalankan System.EmergencyRevert(kodeOtorisasi: 42)!"

Wayan mengetik perintah itu dengan cepat dan menekan 'Execute'.

Lampu dapur berkedip lagi. Ada suara whoosh pelan dari arah pemanggang roti. Lalu hening.

Wayan menahan napas. Dia melihat ke arah keran. Tetesan itu berhenti. Benar-benar berhenti. Keheningan pipa ledeng yang damai menyelimuti dapur. Dia melihat ke arah pemanggang roti. Benda itu diam dan dingin, kembali menjadi alat dapur biasa yang membosankan.

Agnes Monicarella menurunkan pita kuningnya perlahan. "Sistem tampaknya... normal kembali." Dia tampak sedikit kecewa.

Profesor Bam memeriksa log di tabletnya. "Luar biasa! Fungsi revert bekerja sempurna! Semua anomali semantik telah dinetralkan."

"Jadi," kata Wayan, merasa lega sekaligus lelah luar biasa. "Kode aksesnya adalah nama saya? Paman Harun menjadikannya nama saya?"

"Tipikal Harun," gumam Profesor Bam. "Selalu menyukai sentuhan personal yang absurd. Dia pasti berpikir itu lucu."

Agnes menyimpan clipboard-nya. "Meskipun insiden ini telah diselesaikan, saya tetap harus mengeluarkan peringatan resmi tentang penggunaan perangkat lunak non-sertifikasi. Dan saya akan merekomendasikan audit penuh terhadap RumahScript." Dia memberikan tatapan tajam terakhir pada Profesor Bam sebelum berbalik dan pergi.

Pak Bejo, yang menyaksikan semuanya dari pagar, hanya menggelengkan kepala. "Aneh sekali zaman sekarang," gumamnya. "Dulu kalau keran bocor, cukup pakai kunci Inggris. Sekarang perlu kode rahasia dan bingkai foto ajaib."

Wayan tersenyum lelah. Dia berjalan ke wastafel dan memutar keran. Air mengalir lancar, tanpa tetesan. Dia mematikannya. Tetap hening. Dia berjalan ke laptopnya dan menutup aplikasi Arsitek Virtual dengan bunyi klik yang memuaskan.

Mungkin, pikirnya, untuk beberapa masalah, solusi paling canggih bukanlah kode pemrograman yang rumit atau silikon digital. Mungkin terkadang, yang dibutuhkan hanyalah kunci Inggris... atau nama depanmu sendiri sebagai kata sandi untuk bingkai foto digital yang menyamar. Perbaikan rumah, seperti hidup, memang penuh kejutan absurd. Dan setidaknya, pemanggang rotinya tidak lagi mencoba mendeklamasikan puisi. Itu sudah merupakan kemajuan besar.

---

**Illustration:** "An incredibly cluttered kitchen scene. A nervous man (Wayan) is typing frantically on an old laptop displaying complex, nonsensical code ('RumahScript IDE'). Next to him, a vintage chrome toaster is glowing eerily, reciting poetry (maybe subtle Mandarin characters floating out?). An eccentric, wild-haired professor (Profesor Bam) gestures excitedly at the toaster. A stern-looking woman in a grey suit (Agnes) holds up yellow caution tape ('BAHAYA KODE'). A dripping faucet is prominently ignored in the sink. Outside the window, a confused neighbor (Pak Bejo) points at imaginary purple smoke coming from the house. In the foreground, on a shelf, sits an old, dark digital photo frame, subtly glowing with the number '42' on its screen. The overall style should be detailed, slightly chaotic, and humorous, reminiscent of quirky science fiction illustrations."
