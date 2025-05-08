# Perintah Fatal di Sektor Nol

Dunia, atau setidaknya bagian dunia yang dianggap penting oleh mereka yang merasa berhak untuk menganggap sesuatu itu penting, berjalan di atas fondasi kokoh dari Sistem Operasi Disk. Bukan sistem operasi canggih dengan jendela berkilauan atau ikon yang bisa diklik dengan jari gemuk. Tidak, ini adalah DOS yang asli, murni, dan seringkali menyebalkan. Jenis yang membuat layar hitam berkedip dengan kursor putih yang menantang, menunggu perintah Anda berikutnya seolah-olah ia punya pilihan lain selain patuh atau menampilkan pesan kesalahan yang samar.

Semesta ini, bagi penghuninya, tampak logis seperti struktur direktori yang tertata rapi. Setiap aspek kehidupan dikelola melalui baris perintah. Ingin sarapan? TYPE SARAPAN.TXT | MORE. Perlu transportasi? Jalankan KERETA.BAT dengan parameter tujuan yang benar (dan berharap tidak ada Bad command or file name). Romantisme? Mungkin melibatkan pertukaran file .NFO yang dirancang dengan seni ASCII yang rumit.

## Kursor Berkedip Kehidupan Sehari-hari

Kliwon Saputro, seorang Teknisi Dukungan Lapangan Tingkat Rendah (sebuah jabatan yang terdengar jauh lebih mengesankan daripada kenyataan mengetik CHKDSK berulang kali), memulai harinya seperti biasa: dengan bunyi beep internal dari jam biologisnya yang disinkronkan dengan server waktu pusat melalui protokol jaringan yang sudah ketinggalan zaman bahkan sebelum ia lahir. Ia menggeliat di ranjang kapsulnya, yang lebih mirip sebuah casing PC raksasa daripada tempat peristirahatan yang nyaman.

"Baiklah, dunia," gumamnya pada langit-langit logam kusam. "CLS." Layar imajiner di benaknya seolah dibersihkan, siap untuk perintah hari ini.

Rutinitas paginya melibatkan serangkaian perintah yang monoton. COPY C:\GIGI\SIKAT.DAT LPT1: mengirimkan instruksi ke sikat gigi robotiknya. EXECUTE MANDI.EXE /PARAM:AIR_HANGAT /TIMEOUT:300 memulai pancuran lima menit yang efisien. Sarapannya, bubur nutrisi sintetis rasa kardus basah, dikeluarkan dari dispenser dinding setelah perintah PRINT C:\MAKAN\PAGI\BUBUR_01.PRN. Semuanya efisien, logis, dan benar-benar tanpa jiwa.

Hari ini, bagaimanapun, ada sesuatu yang terasa... off. Seperti ada bad sector di hard drive eksistensinya. Saat ia mencoba menjalankan KOPI.COM untuk mendapatkan dosis kafein paginya, terminal dapurnya hanya mengeluarkan bunyi bloop menyedihkan dan menampilkan pesan:
    
    
          Kesalahan Alokasi Memori Konvensional.
    Dibutuhkan: 64KB. Tersedia: Astaga, bahkan tidak cukup untuk menjalankan DIAGNOSTIK.COM.
    Coba lagi nanti, mungkin setelah defragmentasi kosmik?
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).

IGNORE_WHEN_COPYING_END

Kliwon menghela napas. Ini bukan pertama kalinya. Batasan 640KB memori konvensional adalah momok abadi peradaban mereka. Segala sesuatu yang melebihi batas itu harus didorong ke Memori Atas (UMB) atau Memori Diperluas (EMS) atau Memori Diperpanjang (XMS), menciptakan labirin manajemen memori yang akan membuat Minotaur sendiri meminta peta dan secangkir kopi kental (jika saja mesin kopinya berfungsi).

"Sialan," gerutunya. "Pasti ada TSR sialan yang memakan semua RAM." Ia mulai mengetik dengan marah: MEM /C /P. Layar dipenuhi daftar program residen yang misterius, masing-masing mengklaim beberapa kilobyte berharga. Ada MOUSE.SYS (meskipun tidak ada yang menggunakan mouse), SMARTDRV.EXE (yang ironisnya sering membuat sistem lebih lambat), dan favoritnya, DOSKEY.COM, yang memungkinkan dia mengingat perintah sebelumnya, seolah-olah ada banyak variasi dalam rutinitasnya yang membosankan.

Dan kemudian, ada satu entri yang tidak biasa: UNGU.SYS. Mengambil 3KB yang tampak tidak berdosa. Kliwon mengerutkan kening. Ia tidak ingat pernah menginstal driver bernama UNGU.SYS. Kedengarannya seperti nama untuk utilitas grafis murahan dari era pra-VGA.

Sebelum ia sempat menyelidiki lebih lanjut, terminal komunikasinya berdering – suara melengking speaker PC internal yang memainkan file .WAV 8-bit monofonik dari lagu tema opera sabun populer era itu, "Cinta di Antara Cluster". Itu pasti atasannya, Pak Broto.

## Birokrasi Berbasis Batch File

Pak Broto adalah definisi berjalan dari prinsip Peter: seseorang yang dipromosikan hingga tingkat ketidakmampuannya, yang dalam kasus ini adalah memahami apa pun di luar DIR, COPY, dan sesekali FORMAT A: /Q (yang terakhir biasanya diikuti dengan kepanikan).

"Kliwon!" Suara Pak Broto terdengar serak melalui speaker kecil terminal. "Ada... sesuatu. Di Sektor 7G. Laporan mengatakan... lampu lalu lintas menampilkan seni ASCII porno."

Kliwon memutar matanya. "Seni ASCII porno, Pak? Lagi? Bukankah kita sudah mem-patch ANSI.SYS minggu lalu untuk mencegah buffer overflow itu?"

"Ini berbeda!" seru Pak Broto. "Kali ini... itu beranimasi! Dan menggunakan extended character set! Sangat tidak pantas! Mengganggu arus lalu lintas data pejalan kaki!"

"Apakah Bapak sudah mencoba me-reboot pengendali lalu lintasnya?" tanya Kliwon, pertanyaan standar pertama dalam buku pegangan Dukungan Teknis DOS.

"Tentu saja sudah! Aku mengetik CTRL+ALT+DEL. Tiga kali! Yang ketiga bahkan aku tahan tombolnya lebih lama! Tidak berhasil!"

Kliwon menghela napas lagi. "Baiklah, Pak. Saya akan menjalankan diagnostik jarak jauh. Berikan saya path ke direktori kontrol lalu lintas."

Ada jeda panjang, diikuti suara ketikan yang canggung. "Uh... C:\LALIN\STL\SEKTOR7G\?"

"Itu direktori Surat Tilang Lama, Pak," kata Kliwon sabar. "Yang Bapak inginkan mungkin C:\SISTEM\TRAFIK\KONTROL\S7G\."

"Ah, ya! Itu dia! Aku selalu bingung antara tilang dan trafik. Keduanya dimulai dengan 'T', kau tahu."

Kliwon menjalankan beberapa perintah diagnostik. CHKDSK melaporkan tidak ada masalah. SCANDISK juga tidak menemukan kesalahan permukaan. Aneh. Ia mencoba melihat isi AUTOEXEC.BAT dan CONFIG.SYS pengendali lalu lintas. Semuanya tampak standar.

"Pak," kata Kliwon, "Saya tidak melihat ada yang salah dari sini. Mungkin ini masalah perangkat keras? Atau mungkin... mungkin ini bukan bug, tapi fitur?"

"Fitur?!" Pak Broto terdengar ngeri. "Seni ASCII porno beranimasi sebagai fitur keselamatan lalu lintas? Kliwon, apakah kau sudah minum kopi pagimu?"

"Mesin kopi saya mengalami kesalahan alokasi memori, Pak," jawab Kliwon datar. "Dan tidak, menurutku itu bukan fitur keselamatan. Maksudku, mungkin ada yang sengaja melakukannya?"

"Sabotase? Di Sektor 7G? Siapa yang cukup gila untuk melakukan itu? Itu kan sektor paling membosankan di seluruh kota! Satu-satunya hal menarik di sana adalah Pabrik Penjepit Kertas Otomatis Model 3B!"

Saat itulah Kliwon mengingat sesuatu. Beberapa minggu lalu, saat melakukan pemeliharaan rutin di Pabrik Penjepit Kertas Otomatis Model 3B (tugas yang melibatkan pembersihan debu dari slot ISA dan memastikan kipas pendingin 486DX2 masih berputar), seorang teknisi senior yang eksentrik bernama Profesor Wimbuh memberinya sebuah floppy disk 3.5 inci. Disket itu berwarna ungu neon yang mencolok.

"Kliwon, anak muda," kata Profesor Wimbuh saat itu, matanya berbinar di balik kacamata tebal berlensa botol, "Simpan ini baik-baik. Ini... yah, anggap saja ini asuransi. Jangan pernah memformatnya. Jangan pernah mencoba membacanya kecuali... yah, kecuali kau merasa alam semesta mulai berjalan sedikit miring."

Kliwon, yang menganggap Profesor Wimbuh sedikit sinting tapi tidak berbahaya, hanya mengangkat bahu dan memasukkan disket itu ke dalam kantong jaket teknisinya, di mana disket itu terlupakan... sampai sekarang. UNGU.SYS. Disket ungu neon. Kebetulan? Di dunia yang dijalankan oleh logika biner yang kaku, kebetulan seringkali adalah nama lain untuk bug yang belum terdokumentasi.

"Pak Broto," kata Kliwon perlahan, "Saya punya firasat. Saya akan ke Sektor 7G. Mungkin ada sesuatu yang saya lewatkan."

"Bagus, Kliwon! Cepat selesaikan! Dan kalau kau lihat seni ASCII itu, coba DEBUG sedikit. Mungkin kita bisa menemukan sumbernya!"

Kliwon menutup koneksi sebelum Pak Broto bisa menyarankan untuk menggunakan EDIT.COM untuk mengedit kernel sistem operasi secara langsung. Ia meraih jaketnya, merasakan tonjolan persegi dari disket ungu neon di sakunya. Perasaan tidak enak menjalari tulang punggungnya, perasaan yang biasanya muncul tepat sebelum pesan General Protection Fault muncul di layar.

## Perjalanan Melalui Jalur Pipa Data

Perjalanan ke Sektor 7G melibatkan menaiki "Kereta Cepat Data", serangkaian pod logam yang melaju melalui tabung vakum raksasa, didorong oleh ledakan udara terkompresi yang diatur oleh file .BAT yang sangat kompleks. Jadwalnya, seperti yang diduga, diatur oleh perintah AT di server pusat, yang terkenal tidak dapat diandalkan. Tidak jarang kereta terlambat karena server lupa waktu saat menjalankan tugas DEFRAG terjadwal.

Di dalam pod, Kliwon duduk di seberang seorang wanita paruh baya yang sedang asyik merajut menggunakan sepasang jarum logam dan seutas kabel serial tua. Di pangkuannya ada terminal portabel kecil yang menampilkan pola rajutan dalam bentuk kode heksadesimal.

"Permisi," kata Kliwon, mencoba sopan. "Apakah kereta ini sering menampilkan seni ASCII di jendela?"

Wanita itu mendongak, kacamatanya melorot di hidungnya. "Seni ASCII? Oh, tidak, anak muda. Itu hanya refleksi dari terminal iklan di luar. Biasanya menampilkan promosi untuk Norton Utilities versi terbaru atau diskon pembersih head drive. Tapi akhir-akhir ini... agak aneh."

"Aneh bagaimana?"

"Yah," wanita itu mendekat, suaranya berbisik, "Kemarin, selama beberapa milidetik, aku bersumpah melihat... resep rendang. Ditulis dalam DEBUG script."

Kliwon merinding. Resep rendang dalam DEBUG script? Itu bahkan lebih aneh dari seni ASCII porno. Sesuatu yang sangat fundamental tampaknya mulai rusak di jantung sistem.

Pod melambat saat mendekati Stasiun Sektor 7G, sebuah bangunan beton brutalist yang tampak seperti seseorang mencoba membangun replika motherboard ATX skala besar. Udara di sini terasa lebih pengap, dengan aroma ozon samar dari peralatan listrik tua dan debu yang mengendap.

Saat Kliwon melangkah keluar, ia langsung melihatnya. Di persimpangan utama, layar lalu lintas raksasa yang biasanya menampilkan BERJALAN atau BERHENTI dalam font Terminal yang monoton, kini menampilkan... yah, Pak Broto benar. Itu adalah representasi ASCII dari dua modem Hayes yang sedang... handshaking... dengan cara yang sangat sugestif. Dan itu beranimasi, lengkap dengan karakter blok yang berkedip-kedip. Beberapa pejalan kaki berhenti, pura-pura memeriksa PIM (Personal Information Manager) mereka sambil melirik ke layar dengan campuran rasa malu dan ingin tahu.

"Ini lebih buruk dari yang kukira," gumam Kliwon. Ia berjalan cepat menuju panel kontrol lalu lintas terdekat, sebuah kotak logam abu-abu kusam dengan keyboard membran yang sudah menguning dan layar CRT monokrom kecil.

Ia mencoba login. LOGIN KLIWON_S. Kata sandi standar. Gagal. Akses Ditolak. Aneh. Ia mencoba akun administrator cadangan. Akses Ditolak. Ia bahkan mencoba akun GUEST. Akses Ditolak. Dan omong-omong, kata sandimu lemah.

"Sial!" Kliwon mengumpat. Seseorang telah mengunci sistem. Tapi siapa? Dan mengapa?

## Misteri Disket Ungu Neon

Kliwon mundur selangkah, memikirkan langkah selanjutnya. Ia tidak bisa mengakses sistem secara normal. Mungkin... mungkin ini saatnya untuk disket ungu itu. Ia ragu-ragu. Peringatan Profesor Wimbuh bergema di benaknya. "Jangan pernah mencoba membacanya kecuali alam semesta mulai berjalan sedikit miring." Yah, alam semesta jelas tidak berjalan lurus saat ini. Seni ASCII cabul di lampu lalu lintas adalah bukti yang cukup.

Ia mengeluarkan disket ungu neon itu dari sakunya. Warnanya hampir menyakitkan mata di bawah pencahayaan redup stasiun. Ia mendekati panel kontrol lagi. Di sisinya, hampir tersembunyi di balik lapisan debu dan stiker peringatan voltase tinggi yang sudah pudar, ada slot drive 3.5 inci.

Dengan tangan sedikit gemetar, Kliwon memasukkan disket itu. Drive berputar dengan bunyi grrr-chunk yang familiar. Ia mengetikkan perintah yang terasa hampir seperti penghujatan: A:. Lalu DIR.

Layar berkedip. Alih-alih daftar file, hanya ada satu baris teks:
    
    
          AKTIFKAN.BAT - Untuk saat-saat ketika 'Abort, Retry, Fail?' bukan lagi pilihan.
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).

IGNORE_WHEN_COPYING_END

Kliwon menelan ludah. Ini dia. Tidak ada jalan kembali. Ia mengetik AKTIFKAN.BAT dan menekan Enter.

Tidak ada yang terjadi. Selama beberapa detik yang terasa seperti keabadian, kursor hanya berkedip mengejek di layar. Lalu, tiba-tiba, layar menjadi hitam. Kemudian, teks putih muncul, menggulir cepat:
    
    
          Memulai Urutan Pemulihan Darurat Wimbuh (Versi 3.14159 - Tidak Resmi)...
    Menganalisis Integritas Sistem Inti... Kesalahan Terdeteksi di Sektor Boot Logika Temporal.
    Penyebab: Entitas Tak Dikenal Menyuntikkan Paradoks Ontologis melalui Buffer ANSI.SYS.
    Motif: Kemungkinan Besar Bosan.
    Mem-bypass Protokol Keamanan Standar (Maaf, Pak Broto)...
    Menginisialisasi Rutinitas Koreksi 'ANTI-BOSAN'...
    Menyuntikkan Kode Penyeimbang Semantik...
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).

IGNORE_WHEN_COPYING_END

Lalu, layar menampilkan pesan:
    
    
          Koreksi Diterapkan. Alam Semesta Seharusnya Kembali ke Tingkat Kebosanan Normal.
    Namun, sebagai efek samping, semua penjepit kertas di Sektor 7G kini mungkin secara spontan berubah menjadi origami bangau. Kami mohon maaf atas ketidaknyamanan ini.
    PS: UNGU.SYS adalah lelucon. Itu hanya memutar lagu MIDI yang sangat pelan. Masalah memori Anda mungkin nyata. Coba `LOADHIGH DOSKEY`.
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).

IGNORE_WHEN_COPYING_END

Di layar lalu lintas raksasa, seni ASCII porno menghilang, digantikan oleh pesan standar BERJALAN. Namun, dari arah Pabrik Penjepit Kertas Otomatis Model 3B, terdengar serangkaian bunyi pling dan plonk yang aneh, diikuti oleh suara kepakan kertas.

Kliwon berhasil login ke panel kontrol dengan akunnya. Semuanya tampak normal. Tapi ia merasa ada yang aneh. Ia memeriksa log sistem. Ada celah waktu sekitar 15 menit yang tidak tercatat. Dan file AKTIFKAN.BAT di disket A: kini menunjukkan ukuran 0 byte.

## Gema di Mesin

Beberapa hari kemudian, kehidupan kembali normal, atau setidaknya, senormal mungkin di dunia yang dijalankan oleh DOS. Mesin kopi Kliwon akhirnya berfungsi setelah ia dengan susah payah mengoptimalkan CONFIG.SYS dan AUTOEXEC.BAT untuk membebaskan 7KB memori konvensional tambahan. Pak Broto memberinya pujian setengah hati ("Kerja bagus, Kliwon! Tapi lain kali, coba FORMAT C: saja, mungkin lebih cepat?") dan kembali sibuk mencoba mencetak dokumen .WPD di printer laser yang hanya mendukung PostScript.

Sektor 7G menjadi atraksi turis kecil-kecilan. Orang-orang datang dari jauh hanya untuk melihat ribuan origami bangau kertas yang kini menghiasi setiap permukaan datar di sekitar pabrik penjepit kertas. Beberapa bahkan mencoba menjualnya sebagai suvenir.

Namun, Kliwon tidak bisa menghilangkan perasaan gelisah. Apa sebenarnya yang terjadi? Siapa "Entitas Tak Dikenal" yang bosan itu? Dan apa isi sebenarnya dari AKTIFKAN.BAT sebelum terhapus? Profesor Wimbuh menghilang tak lama setelah insiden itu, meninggalkan catatan samar yang ditulis dalam kode EBCDIC pada selembar kertas punch card.

Terkadang, larut malam, ketika Kliwon menjalankan CHKDSK /F rutin pada drive sistem pusat, ia bersumpah melihat pesan kesalahan yang aneh muncul sepersekian detik sebelum layar bersih:
    
    
          Kesalahan Sistem File Logika No. 42:
    Realitas mungkin merupakan objek yang lebih aneh dari yang Anda bayangkan.
    Abort, Retry, Fail, Reboot Semesta? (A/R/F/S)? _
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).

IGNORE_WHEN_COPYING_END

Kursor putih itu berkedip, menunggu input. Kliwon selalu menekan 'R' untuk Retry, berharap itu adalah pilihan yang tepat. Ia tidak yakin ingin tahu apa yang terjadi jika ia menekan 'S'. Di dunia yang bergantung pada DOS, terkadang lebih baik tidak tahu file apa yang ada di direktori tersembunyi. Misteri, seperti memori konvensional, adalah sumber daya yang terbatas dan paling baik dikelola dengan hati-hati. Dan disket ungu neon itu? Entah bagaimana, disket itu kembali muncul di saku jaketnya keesokan paginya, terasa berat seolah penuh dengan file yang belum ditulis.

---

**Illustration:** "A dimly lit, grimy control room dominated by old CRT monitors displaying green DOS prompts. In the center, a flustered technician named Kliwon Saputro, wearing a slightly oversized technician's jacket, stares in disbelief at a giant traffic light screen visible through a window. Instead of 'WALK/DON'T WALK', the screen displays animated ASCII art of two old Hayes modems suggestively 'handshaking' with flashing block characters. In Kliwon's hand is a ridiculously bright, neon purple 3.5-inch floppy disk. The overall mood is a blend of mundane retro-tech bureaucracy and sheer absurdity. Style: detailed, slightly grimy, retro-futuristic absurdism."
