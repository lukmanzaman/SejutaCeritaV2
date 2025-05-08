# Perintah Gagal Panen di Lumbung Berkode Keras

## Sawah Digital dan Kegagalan Sintaksis Pagi Hari

Di Desa Sukagalih Maju Mundur, berdiri sebuah struktur yang akan membuat arsitek modern mengernyitkan dahi dan insinyur sipil mempertanyakan pilihan karirnya. Struktur itu adalah Lumbung Padi Megah Jaya Abadi, sebuah nama yang dipilih dengan optimisme berlebihan yang hanya bisa disaingi oleh keyakinan bahwa celana *baggy* akan kembali populer. Lumbung ini, secara teori, adalah puncak teknologi pertanian desa: dinding baja tahan karat (yang mulai sedikit berkarat di bagian bawah), sistem kontrol suhu otomatis (yang sering mengira musim kemarau adalah zaman es mini), dan yang paling membanggakan sekaligus paling membingungkan, Sistem Operasi Gabah, atau SOG.

SOG bukanlah sistem operasi canggih berbasis awan dengan antarmuka grafis menawan. Oh, bukan. SOG adalah anak haram dari mimpi buruk seorang programmer tahun 80-an dan keterbatasan anggaran desa: sebuah sistem yang berjalan di atas fondasi kokoh nan reyot dari MS-DOS versi entah-berapa-titik-berapa, ditampilkan pada monitor CRT hijau fosfor yang berkedip-kedip seperti mata kunang-kunang kelelahan.

Pagi itu, seperti pagi-pagi sebelumnya yang diwarnai keputusasaan teknologi, Pak Jupri duduk di depan konsol SOG. Wajahnya berkerut lebih dalam dari parit sawah di musim kering. Jarinya, yang lebih terbiasa memegang cangkul daripada *keyboard* QWERTY yang tombolnya beberapa sudah hilang entah ke mana, melayang ragu di atas papan ketik. Di layar hijau, kursor berkedip-kedip sabar, menunggu perintah yang mungkin akan menentukan nasib panen varietas terbaru, "Sinthia Super Wangi 7000" (nama yang dipilih melalui voting sengit di balai desa, mengalahkan "Godzilla Gigit" dan "Melati Mekar di Antara Error").

"Baiklah, SOG bodoh," gumam Pak Jupri, lebih kepada monitor daripada kepada siapa pun, karena istrinya, Bu Wati, sedang sibuk di luar, melakukan sesuatu yang jauh lebih produktif: mencabuti rumput dengan tangan, sebuah teknologi yang terbukti andal selama ribuan tahun. "Mari kita coba... `IRIGASI /SAWAH_BLOK_C /MODE=RINAI_SYAHDU`."

Ia menekan Enter dengan kekuatan yang cukup untuk membuat meja reyot itu bergetar. Layar berkedip. Teks bergulir cepat. Lalu berhenti.

`Kesalahan Sintaks: '/MODE=RINAI_SYAHDU' tidak dikenali. Apakah Anda bermaksud '/MODE=BANJIR_BANDANG'? (Y/N)`

Pak Jupri mendengus. "Tidak, SOG keparat! Aku tidak mau banjir bandang! Aku mau rinai syahdu! Seperti di brosur!" Ia mengetik `N` dengan kesal.

`Perintah Dibatalkan. Memulai Mode Default: Penyiraman Acak Sporadis Bertema Kejutan.`

Di luar, terdengar teriakan Bu Wati. Pak Jupri berlari ke jendela. Sistem irigasi di Blok C memang menyala, tapi tidak dengan rinai syahdu. Air menyembur deras dari beberapa titik, sementara titik lain benar-benar kering. Dan yang lebih aneh, air yang keluar berwarna... ungu lavender?

"Jupri! Apa yang kau lakukan pada air kita?!" seru Bu Wati dari kejauhan, tangannya berkacak pinggang, ekspresinya campuran antara marah dan curiga air itu akan mengubah padi mereka menjadi terong raksasa.

"Bukan aku! SOG-nya ngaco lagi!" balas Pak Jupri, kembali ke konsol. Ia mencoba perintah lain: `HAMA_CONTROL /TARGET=WERENG /INTENSITAS=SEDANG`.

Layar berkedip lagi. `Perintah Diterima. Memulai Pembasmian Hama Spesifik...` Jeda sesaat. `Peringatan: Ditemukan anomali hama non-standar. Melanjutkan? (Y/N)`

"Anomali apa lagi sekarang?" gerutu Pak Jupri, mengetik `Y`.

`Memulai Pembasmian Anomali... Target: Kumbang Pola Kotak-Kotak Piksel (Kumbangus Pixelatus). Metode: Semprotan Digital Berbasis Kebingungan.`

Pak Jupri mengintip keluar jendela lagi. Di atas tanaman padi, berdengung sekelompok serangga aneh. Mereka memang tampak seperti kumbang, tapi cangkang mereka berpola kotak-kotak hitam putih yang berkedip-kedip acak, mirip layar TV rusak. Mereka terbang dengan pola zig-zag yang tidak efisien, seolah-olah mereka sendiri bingung harus ke mana.

"Ini sudah keterlaluan," desah Pak Jupri. "Wati! Telepon Barnabas!"

## Teknisi Kopi dan Disket Keramat

Barnabas Glepung adalah definisi berjalan dari "dukungan teknis dengan kearifan lokal". Penampilannya lebih mirip filsuf jalanan daripada ahli komputer: rambut gondrong acak-acakan, kacamata tebal yang selalu melorot, dan tas selempang kanvas yang isinya diduga campuran antara obeng, kabel bekas, dan buku resep masakan Sunda. Reputasinya di desa terbagi dua: sebagian menganggapnya jenius eksentrik, sebagian lagi menganggapnya orang yang sebaiknya dijauhkan dari perangkat elektronik apa pun, terutama pemanggang roti. Tapi, dia satu-satunya yang berani (atau cukup naif) untuk mengklaim mengerti SOG.

Setengah jam kemudian, Barnabas tiba dengan motor bebeknya yang suaranya mirip sekawanan kaleng rombeng dilempar ke jurang. Ia masuk ke ruang kontrol lumbung, mengabaikan monitor hijau yang menampilkan pesan error baru (`Kesalahan 0xDEADBEEF: Terlalu Banyak Warna Ungu Terdeteksi`), dan langsung menuju meja tempat Bu Wati meletakkan secangkir kopi tubruk panas.

"Ah, kopi Sukagalih," kata Barnabas setelah menyeruput panjang, matanya terpejam penuh apresiasi. "Ada aura... fundamental di dalamnya. Seperti kode sumber alam semesta yang belum dikompilasi."

"Barnabas, bisakah kau fokus pada SOG sebentar saja?" pinta Pak Jupri, menunjuk ke layar. "Panen kami dalam bahaya. Airnya ungu, hamanya pikselated!"

Barnabas akhirnya menoleh ke monitor. "Hmm, menarik. `Kumbangus Pixelatus`. Spesies baru, tampaknya. Mungkin hasil dari fluktuasi tegangan kosmik yang berinteraksi dengan medan energi laten beras varietas Sinthia."

"Atau mungkin karena SOG-nya rusak?" sela Bu Wati datar, sambil menyodorkan sepiring singkong goreng.

"Itu juga kemungkinan, tentu saja," kata Barnabas, mengambil singkong. "Tapi kurang puitis. Coba kita lihat log sistem." Ia mulai mengetik perintah-perintah aneh: `DIR /P /W /CARI_KEANEHAN`, `CHKDSK /F /X /RAMAL_MASA_DEPAN`. Sistem merespons dengan serangkaian bunyi *beep* dan teks yang tidak membantu.

"Menurut analisis awal saya," ujar Barnabas setelah beberapa menit menggaruk-garuk kepalanya yang memang sudah gatal, "masalahnya ada pada... *interface* antara karbon dan silikon."

"Maksudmu?" tanya Pak Jupri bingung.

"Maksud saya, mungkin Anda salah ketik, Pak," jawab Barnabas sambil nyengir. "Atau," tambahnya, matanya bersinar penuh teori, "bisa jadi ada interferensi dari dimensi lain yang menggunakan protokol komunikasi berbasis teks!"

Pak Jupri hanya bisa memijat pelipisnya. Sementara Barnabas sibuk mencoba perintah `MEM /DEBUG /LIHAT_HANTU_DIGITAL`, matanya menangkap sesuatu di sudut ruangan, di atas tumpukan karung goni kosong: sebuah kotak kardus usang berisi disket 5.25 inci. Salah satu disket memiliki label tulisan tangan yang sudah pudar: "CADANGAN DARURAT - JANGAN SENTUH!!!"

"Apa ini?" tanya Barnabas, mengambil disket itu. Warnanya krem kusam, dan terasa lentur di tangannya.

"Oh, itu!" Pak Jupri tampak gugup. "Jangan sentuh itu! Itu... eh... resep rahasia keluarga turun-temurun. Sangat rahasia. Ditulis dalam format... eh... gabah digital."

Barnabas mengangkat alis. "Resep rahasia dalam disket DOS? Menarik. Boleh saya lihat *header file*-nya?"

"Tidak boleh!" tegas Pak Jupri. "Pokoknya jangan dimasukkan ke SOG. Bisa-bisa resepnya terhapus atau malah membuat sistem meledak!"

Barnabas tampak kecewa tapi meletakkan kembali disket itu, meskipun matanya sesekali masih melirik ke arahnya. Ia kembali fokus pada SOG, mencoba meyakinkan sistem bahwa warna ungu sebenarnya adalah hijau yang sedang mengalami krisis identitas. Pengalihan fokus pada kemungkinan kesalahan Pak Jupri atau gangguan kosmik membuat disket itu terlupakan sejenak, tergeletak diam seperti rahasia kecil yang menunggu saatnya tiba.

## Eskalasi Absurditas dan Simfoni Beep Beras

Hari semakin siang, dan situasi di Lumbung Padi Megah Jaya Abadi semakin mendekati definisi kekacauan murni. Upaya Barnabas untuk 'menenangkan' SOG hanya menghasilkan efek sebaliknya. Perintah `COLOR RESTORE /DEFAULT` malah mengubah warna air irigasi menjadi hijau neon yang menyilaukan. Perintah `PEST_IGNORE /ALL` secara tidak sengaja mengaktifkan fitur tersembunyi: mesin penggiling padi mulai beroperasi sendiri, namun alih-alih menghasilkan beras normal, ia mengeluarkan butiran-butiran beras yang anehnya berbentuk seperti karakter-karakter ASCII: ada beras berbentuk tanda seru (!), tanda tanya (?), bahkan beberapa yang samar-samar mirip simbol dolar ($).

"Beras... ASCII?" gumam Barnabas, memungut segenggam. "Ini revolusioner! Atau mungkin hanya *bug* yang sangat spesifik."

Pak Jupri sudah pasrah. Ia duduk di pojok, memandangi tumpukan beras berbentuk kurung kurawal ({}) dengan tatapan kosong. Bu Wati, setelah memastikan tidak ada bahaya langsung, kembali ke luar, bergumam tentang perlunya kembali ke sistem barter saja.

Dan kemudian, suara itu dimulai. Awalnya pelan, hampir tak terdengar. Suara *beep* singkat, monoton, datang dari arah tumpukan karung beras Sinthia Super Wangi 7000.

*Beep... beep... beep...*

"Apa itu?" tanya Pak Jupri, waspada.

Barnabas mendekati karung beras, menempelkan telinganya. "Aneh. Seperti... kode Morse? Atau mungkin hanya gas lambung kolektif dari mikroorganisme di dalam beras."

*Beep... beep... beep... beep...* Suaranya semakin jelas, meskipun masih sangat pelan.

"Sistem SOG ini pasti sudah merasuki berasnya!" seru Pak Jupri panik. "Sebentar lagi mereka akan meminta *password root*!"

Barnabas memeriksa konsol SOG. Tidak ada indikasi sistem mengeluarkan suara. Monitor masih menampilkan pesan-pesan aneh (`Peringatan: Tingkat Keabsurdan Sistem Melebihi Batas Aman. Direkomendasikan Tidur Siang.`)

"Bukan SOG," kata Barnabas. "Ini sesuatu yang lain. Sesuatu yang... fundamental." Ia kembali melirik ke arah disket "CADANGAN DARURAT". Sebuah ide gila, atau mungkin jenius, mulai terbentuk di benaknya.

## Klimaks Pong dan Resolusi Tikus

"Sudah cukup!" teriak Pak Jupri, bangkit berdiri. "Matikan saja sistem ini! Kita kembali pakai cangkul dan doa!"

"Tunggu!" cegah Barnabas, matanya berbinar liar. "Saya punya firasat! Disket ini!" Ia menyambar disket "CADANGAN DARURAT" sebelum Pak Jupri sempat bereaksi.

"Jangan, Barnabas! Itu isinya daftar utang lama keluarga!" seru Pak Jupri putus asa, akhirnya mengakui kebenarannya.

Tapi terlambat. Barnabas sudah memasukkan disket itu ke dalam *floppy drive* SOG yang berderit protes. Ia mengetikkan sesuatu dengan cepat: `A:`, lalu `DIR`, lalu `PONG.EXE`.

"PONG.EXE?" tanya Pak Jupri bingung. "Apa itu?"

Barnabas menekan Enter. Layar hijau berkedip liar, lalu menampilkan gambar yang sangat sederhana: dua garis vertikal di sisi kiri dan kanan, dan sebuah titik kecil di tengah.

"Tidak mungkin..." bisik Barnabas.

Di layar SOG, permainan *Pong* klasik dimulai. Titik kecil (bola) memantul bolak-balik, 'dipukul' oleh dua garis (pemukul). Tapi ada yang aneh. Setiap kali bola memantul, terdengar suara *beep* dari speaker internal komputer – suara yang sama persis dengan yang datang dari tumpukan beras. Dan 'bola' di layar tampak bergerak sedikit tidak menentu, seolah dipengaruhi oleh sesuatu di luar program.

"Ini..." Pak Jupri ternganga. "Ini game yang dibuat anak saya, si Ujang, waktu dia masih SMP! Dia bilang ini untuk proyek sekolah!"

"Tapi kenapa ini berjalan sekarang? Dan kenapa berasnya berbunyi?" tanya Barnabas, sama bingungnya.

Saat itulah, dari bawah meja konsol, seekor tikus gemuk berlari keluar, mulutnya penuh remah-remah kabel. Ia berlari melintasi ruangan, sempat berhenti sejenak di dekat *floppy drive*, lalu menghilang ke dalam lubang di dinding.

Barnabas berlutut, memeriksa bagian belakang komputer dan *floppy drive*. Ada bekas gigitan di beberapa kabel, dan tombol 'Reset' eksternal yang dipasang seadanya tampak sedikit longgar dan tergores.

"Saya rasa... saya tahu apa yang terjadi," kata Barnabas perlahan. "Tikus itu. Dia mungkin bersarang di dekat *floppy drive*. Setiap kali dia bergerak atau menggerogoti sesuatu, dia tidak sengaja menekan tombol reset atau menyebabkan hubungan pendek singkat."

"Jadi... semua kekacauan ini? Air ungu? Kumbang piksel? Beras ASCII?" tanya Pak Jupri.

"Kemungkinan besar adalah hasil dari sistem SOG yang terus-menerus di-reset secara acak, menyebabkan *glitch* dan memuat data atau perintah yang rusak," jelas Barnabas. "Dan disket 'CADANGAN DARURAT' ini... mungkin saja sudah ada di dalam *drive* sebelumnya, atau tikus itu secara tidak sengaja 'memasukkannya' saat mondar-mandir. Ketika saya mengetik `PONG.EXE`, saya hanya menjalankan apa yang mungkin sudah setengah termuat."

"Lalu suara *beep* dari beras?"

Barnabas tersenyum tipis. "Mungkin hanya kebetulan. Atau mungkin... frekuensi suara *beep* dari game *Pong* ini secara kebetulan beresonansi dengan struktur molekul pati dalam beras Sinthia Super Wangi 7000. Siapa tahu?"

Mereka mematikan SOG. Suasana hening seketika terasa melegakan, meskipun sedikit antiklimaks. Lumbung Padi Megah Jaya Abadi kembali menjadi gudang baja biasa, tanpa air berwarna aneh atau hama digital.

Pak Jupri menatap monitor yang gelap, lalu ke tumpukan beras ASCII. "Jadi... apa gunanya semua teknologi ini kalau seekor tikus bisa mengalahkannya?"

Barnabas mengangkat bahu. "Mungkin gunanya adalah untuk memberi kita cerita yang bagus? Dan kopi yang enak." Ia mengambil segenggam beras berbentuk tanda tanya. "Boleh saya bawa pulang ini sebagai pembayaran? Saya ingin coba menanaknya."

Pak Jupri mengangguk lesu. Entah kenapa, setelah melihat permainan *Pong* di layar hijau itu, bertani terasa sedikit kurang menarik dibandingkan sebelumnya. Mungkin ia akan meminta Ujang mengajarinya bermain lagi.

---
**Illustration:** "A dimly lit, slightly rusty high-tech barn control room. An old, green-phosphor CRT monitor displays a classic game of Pong, but the 'ball' looks like a grain of rice and the paddles look like traditional wooden rice pestles. A confused, eccentric technician (Barnabas Glepung) with messy hair and thick glasses stares at the screen. Next to him, an old farmer (Pak Jupri) looks panicked, pointing towards a pile of rice sacks from which faint 'beep' sounds emanate. A fat mouse is seen scurrying away near the floppy disk drive under the table. Some pixelated, box-patterned beetles (Kumbangus Pixelatus) fly aimlessly in the air near the monitor. On the table, a cup of black coffee and discarded ASCII-shaped rice grains (like '$' and '?'). The overall mood is absurdly chaotic yet strangely mundane. Style: detailed cartoon, reminiscent of humorous science fiction illustrations."