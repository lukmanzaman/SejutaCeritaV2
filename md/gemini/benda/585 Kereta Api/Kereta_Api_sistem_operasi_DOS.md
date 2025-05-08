# Perintah Tak Dikenal di Jalur Tiga

Stasiun Kertapati DOS Jaya adalah sebuah anomali arsitektur dan teknologi. Dibangun pada era ketika optimisme terhadap beton brutal bertemu dengan keyakinan tak tergoyahkan pada kekuatan prosesor 8088, stasiun ini berdiri kokoh—atau lebih tepatnya, kaku—di tengah kota yang telah lama beralih ke layar sentuh dan komputasi awan. Di sini, suara paling dominan bukanlah deru kereta modern, melainkan bunyi ketukan ritmis printer dot-matrix yang mencetak jadwal dengan font Courier New pada kertas bersambung, dan tentu saja, bunyi *beep* khas dari komputer-komputer beige yang menjalankan sistem operasi yang seharusnya sudah menghuni museum: DOS.

## Komando Pagi dan Kopi Pahit

Bu Retno, Kepala Stasiun Kertapati DOS Jaya, memulai harinya seperti biasa: dengan secangkir kopi instan yang rasanya mengingatkan pada keputusasaan cair dan sebuah sesi interogasi intensif terhadap layar monitor CRT hijau fosfor di mejanya. Pagi ini, layar itu menampilkan kedipan kursor yang mengancam di samping prompt `C:\STASIUN\JADWAL>`.

"Agung!" Suara Bu Retno memecah keheningan pagi yang hanya diinterupsi oleh dengungan trafo tua dan desahan pasrah dari mesin kopi. Agung, teknisi IT merangkap ahli segala hal yang berkaitan dengan kabel dan disket, muncul dari ruang server (yang lebih mirip lemari sapu berisi tumpukan CPU usang) dengan ekspresi seseorang yang semalam bermimpi dikejar perintah `FORMAT C: /U`.

"Ya, Bu?" sahut Agung, berusaha menyembunyikan noda oli di kemejanya. Oli itu berasal dari upayanya semalam memperbaiki mekanisme penggulung kertas printer dot-matrix kepala stasiun, sebuah tugas yang memerlukan kesabaran seorang santo dan kelincahan jari seorang pencopet.

"Kereta DOS Express 06.15 tujuan Tanjung Karang Antivirus," Bu Retno mengetuk-ngetuk layar dengan jari telunjuknya yang dihiasi cincin batu akik sebesar kenari, "Kenapa statusnya masih `WAITING FOR COMMAND`? Seharusnya sudah `READY TO DEPART` lima menit yang lalu!"

Agung mengintip layar. "Itu... normal, Bu. Sistem sedang melakukan `CHKDSK` rutin pada direktori lokomotif. Kadang butuh waktu kalau ada *bad sector* di jalur pemikiran masinis."

Bu Retno mendengus. "Masinisnya Pak Djamin hari ini. Dia lebih paham cara kerja ketel uap daripada perintah `DIR /W`. Pastikan dia tidak mengetik `DEL *.*` di konsol lokomotif lagi."

"Sudah saya pasang *batch file* proteksi, Bu," kata Agung. "Sekarang kalau dia coba menghapus sistem, komputernya cuma akan menampilkan puisi tentang kesia-siaan birokrasi dalam bentuk ASCII art."

Di sudut lain stasiun, di peron tiga yang lantainya dilapisi ubin teraso retak-retak, calon penumpang DOS Express mulai menunjukkan tanda-tanda ketidaksabaran kolektif. Ada seorang pria berjas hujan kuning cerah meskipun cuaca terik, memeluk erat sebuah bebek karet raksasa berwarna oranye neon. Ada seorang wanita tua dengan keranjang penuh disket 3.5 inci berbagai warna, yang sesekali dia keluarkan dan elus-elus penuh sayang. Ada pula sekelompok pelajar berseragam pramuka yang tampak bingung, mungkin salah stasiun atau salah dekade.

Di dalam lokomotif DOS Express—sebuah mesin diesel perkasa yang interior kabinnya dimodifikasi secara absurd dengan panel kontrol penuh tombol lampu LED hijau dan sebuah monitor CRT 14 inci yang tertanam di dasbor—Pak Djamin sedang berjuang. Jari-jarinya yang lebih terbiasa menggenggam tuas rem bergetah oli, kini kaku di atas keyboard QWERTY yang menguning.

"C... titik dua... backslash... RUN... TRAIN... titik... E... X... E..." eja Pak Djamin pelan, matanya menyipit membaca contekan di kertas kumal yang ditempel di samping layar. Dia menekan Enter dengan hati-hati, seolah takut membangunkan sesuatu yang tertidur di dalam mesin.

Layar berkedip. `Bad command or file name.`

Pak Djamin menghela napas panjang. "Dasar kaleng rombeng..." gumamnya. Dicobanya lagi. `RUN TRAIN.EXE`. Hasilnya sama. Dia melirik contekan lagi. Oh, dia lupa mengetik `CD C:\LOKOMOTIF\GO`. Setelah mengetik perintah itu, lalu `RUN TRAIN.EXE`, akhirnya terdengar bunyi *beep* konfirmasi yang melegakan, diikuti deru mesin diesel yang menyala dengan enggan.

Di ruang kontrol stasiun, layar Bu Retno berubah status menjadi `DEPARTING`. "Akhirnya!" serunya lega. "Agung, pantau terus parameter operasinya. Saya tidak mau ada insiden `General Protection Fault` di tengah jembatan Ampera nanti."

"Siap, Bu," jawab Agung, kembali ke ruang servernya. Di mejanya yang berantakan, di antara tumpukan manual DOS, kabel serial, dan obeng berbagai ukuran, tergeletak sebuah disket 5.25 inci. Warnanya tidak biasa: *fuchsia* terang yang mencolok. Labelnya hanya bertuliskan: `PATCH DARURAT AYAM - JANGAN DIGUNAKAN KECUALI SANGAT TERPAKSA (ATAU BOSAN)`. Agung meliriknya sekilas, lalu mengabaikannya. Itu peninggalan teknisi sebelumnya, seorang eksentrik yang dipecat karena mencoba mengganti suara *startup* Windows 3.1 di komputer akunting dengan suara bebek.

## Perjalanan Penuh Kode Error

DOS Express melaju meninggalkan Stasiun Kertapati DOS Jaya, meninggalkan kepulan asap diesel dan aura kebingungan teknologi. Di dalam gerbong, para penumpang mulai merasa nyaman, atau setidaknya, mencoba beradaptasi dengan kondisi perjalanan yang unik. Pendingin udara, misalnya, tampaknya beroperasi berdasarkan logika `IF THEN ELSE` yang aneh. Terkadang dingin membekukan (`MODE CON: TEMP=16`), lalu tiba-tiba mati total (`SYS HALT AC`), kemudian berganti mode menjadi hembusan angin hangat yang berbau ozon samar (`FAN ON /SPEED=LOW`).

Pengumuman dari sistem interkom juga menjadi sumber hiburan tersendiri. Suara robotik yang datar akan mulai mengumumkan stasiun berikutnya, lalu tiba-tiba berhenti dengan bunyi *krzzt* dan pesan, "Syntax error near 'Stasiun Martapura Megabyte'." Lampu neon di langit-langit gerbong berkedip-kedip tak menentu, seolah sedang mencoba menampilkan kode Morse yang hanya dipahami oleh program `DEBUG.EXE`.

Pria berjas hujan kuning memeluk bebek karetnya semakin erat. "Dia tidak suka kalau lampunya berkedip," gumamnya pada penumpang di sebelahnya, seorang ibu-ibu yang sedang merajut sesuatu yang bentuknya ambigu, bisa jadi syal, bisa jadi penutup monitor CRT.

Wanita tua dengan koleksi disketnya tampak gelisah. "Frekuensi kedipan ini... mirip sekali dengan proses format disket kapasitas rendah. Semoga data perjalanan kita tidak terhapus," bisiknya cemas.

Di lokomotif, Pak Djamin mulai merasa sedikit lebih tenang. Kereta berjalan, rel lurus, dan layar DOS di depannya hanya menampilkan status `CRUISING AT OPTIMAL PARAMETERS`. Dia bahkan sempat bersenandung kecil lagu keroncong lama. Namun, ketenangan ini, seperti RAM di bawah 640KB, tidak bertahan lama.

Tiba-tiba, tanpa peringatan, kereta berderit keras dan berhenti mendadak. Pak Djamin terlempar ke depan, kepalanya nyaris membentur monitor CRT. Di luar jendela, hamparan sawah hijau membentang sejauh mata memandang. Tidak ada stasiun, tidak ada sinyal merah, hanya ada beberapa kerbau yang menatap lokomotif dengan pandangan filosofis.

Layar DOS di depan Pak Djamin berkedip panik, lalu menampilkan pesan yang sama sekali tidak ada di buku manual troubleshooting setebal bantal miliknya:

`FATAL SYSTEM ERROR 667: Ayam Tidak Ditemukan.`
`Operation Aborted. System Halted.`
`C:\>`

Pak Djamin menatap layar itu dengan pandangan kosong. "Ayam?" gumamnya. "Sejak kapan kereta ini butuh ayam untuk jalan?"

## Diagnosa Lintas Platform

Kepanikan segera menyebar di gerbong penumpang seperti virus komputer melalui jaringan Novell NetWare yang tidak aman. Pria berjas hujan kuning mulai meniup peluit kecil dari sakunya. Wanita tua kolektor disket mulai menyusun disketnya berdasarkan warna, sebuah ritual penenang diri yang aneh. Para pelajar pramuka mengeluarkan buku sandi Morse, mencoba mengartikan kedipan lampu yang kini semakin sporadis.

Di Stasiun Kertapati DOS Jaya, alarm berbunyi nyaring di ruang kontrol Bu Retno. Layar monitornya menampilkan peta jalur kereta dengan titik merah berkedip di lokasi antah berantah. Status: `ERROR 667 - UNKNOWN POULTRY EXCEPTION`.

"AGUUUNG!" Teriakan Bu Retno kali ini memiliki desibel yang cukup untuk membuat casing PC bergetar. Agung berlari tergopoh-gopoh, hampir tersandung kabel printer LPT1.

"Ada apa, Bu?"
"DOS Express berhenti! Error 667! Ayam Tidak Ditemukan! Apa maksudnya ini?" Bu Retno menunjuk-nunjuk layar dengan gemas.

Agung mengerutkan kening. "Error 667? Itu tidak ada di dokumentasi standar. Mungkin... mungkin itu kode custom dari programmer sebelumnya?" Dia teringat teknisi eksentrik penyuka suara bebek. "Atau mungkin Pak Djamin salah ketik lagi?"

"Tidak mungkin! Aku sudah menyuruhnya pakai *batch file*!" bentak Bu Retno. "Coba lakukan *remote diagnostics*!"

Agung duduk di depan terminalnya, mulai mengetikkan serangkaian perintah `PING`, `TRACERT`, dan `NET VIEW \\DOSEXPRESS`, berharap mendapatkan respons. Hasilnya nihil. Koneksi terputus total.

"Tidak bisa terhubung, Bu. Sepertinya sistemnya *hang* total."
Bu Retno mondar-mandir di ruangannya. "Ini bencana! Jadwal akan kacau! Reputasi stasiun kita yang terkenal presisi (rata-rata keterlambatan hanya 45 menit) akan hancur!" Dia berhenti, matanya tertuju pada sebuah manual DOS tebal berjilid kulit imitasi di rak bukunya. "Aku akan coba pandu Pak Djamin lewat radio. Kau siapkan peralatanmu, pergi ke sana sekarang!"

"Ke sana? Naik apa, Bu? Di tengah sawah begitu?"
"Naik ojek! Pesan sekarang! Ambil *toolkit* disketmu! Jangan lupa bawa disket *bootable* DOS 6.22 dan Norton Utilities!" perintah Bu Retno, sudah memegang gagang mikrofon radio.

Sementara Agung bergegas mengumpulkan peralatan—kabel null modem, obeng set, sekaleng cairan pembersih head disket, dan tentu saja, tumpukan disket termasuk yang berwarna *fuchsia* mencolok—Bu Retno mencoba menghubungi lokomotif.

"DOS Express, DOS Express, Kertapati DOS Jaya memanggil. Pak Djamin, lapor kondisi!"
Setelah beberapa saat penuh bunyi statis, suara Pak Djamin terdengar parau. "Stasiun, ini Djamin. Kereta berhenti. Layar bilang... ayam tidak ditemukan."

"Abaikan pesan itu, Pak Djamin! Itu pasti *glitch*!" sahut Bu Retno. "Sekarang, coba tekan Ctrl+Alt+Del secara bersamaan!"

Terdengar bunyi ketukan di ujung sana. "Sudah, Bu. Layarnya mati sebentar, terus nyala lagi. Pesannya sama."
"Baik. Coba ketik `FDISK /MBR`!"
"Apa itu, Bu? Nanti data penumpangnya hilang?" tanya Pak Djamin ragu.
"Jangan banyak tanya, Pak! Ikuti saja instruksi!"

Di tengah sawah, Pak Djamin menuruti perintah Bu Retno dengan perasaan was-was. Hasilnya tetap sama. Error 667. Ayam Tidak Ditemukan.

Di sela-sela instruksi Bu Retno yang semakin panik ("Coba ketik `DEBUG`, lalu `G=C800:5`!"), Pak Djamin melirik ke luar jendela. Dia melihat sesuatu bergerak di pematang sawah. Seekor ayam kampung sedang mematuk-matuk tanah dengan santai, tidak menyadari krisis teknologi yang sedang melanda di dekatnya. Lalu, mata Pak Djamin menangkap sesuatu yang lain. Sebuah kabel tipis berwarna abu-abu menjuntai dari bawah bemper depan lokomotif, ujungnya hampir menyentuh tanah berlumpur. Kabel itu tampak longgar dan tidak pada tempatnya, seolah-olah hiasan yang terlupakan. Dia pernah melihat kabel serupa saat inspeksi mingguan, tapi teknisi sebelumnya bilang itu "aksesori aerodinamis eksperimental". Pak Djamin mengangkat bahu saat itu, lebih fokus pada level oli mesin.

## Operasi Penyelamatan Unggas Digital

Agung akhirnya tiba di lokasi kejadian setelah perjalanan ojek yang menegangkan melintasi jalan setapak berlumpur. Pengemudi ojeknya, seorang pemuda bernama Udin, tampak lebih terkesan dengan lokomotif yang mogok daripada dengan cerita Agung tentang error ayam. "Wah, keren, Mas. Keretanya mogok kayak komputer jadul ya?" komentarnya sambil menerima ongkos.

Agung menghampiri lokomotif, disambut oleh Pak Djamin yang tampak kusut dan Bu Retno yang masih mengoceh di radio. "Agung, kau sudah sampai? Cepat periksa *interrupt request* (IRQ) conflictn-ya!"

"Sebentar, Bu," kata Agung, mencoba mengatur napas. Dia melongok ke kabin. Layar Error 667 masih terpampang jelas. "Pak Djamin, ada hal aneh sebelum kereta berhenti?"

Pak Djamin menunjuk ke luar. "Aku lihat ayam itu," katanya. "Dan kabel ini," dia menunjuk kabel abu-abu yang menjuntai.

Agung memeriksa kabel itu. Terlihat seperti kabel sensor standar, tapi dia tidak ingat ada sensor eksternal dalam skema sistem kontrol DOS Express. Kecuali... dia teringat lagi pada teknisi eksentrik penyuka bebek. Jangan-jangan...

"Bu Retno," kata Agung ke mikrofon radio, "Saya rasa error ini... literal."
"Literal? Maksudmu apa?"
"Saya curiga sistem ini benar-benar mencari ayam."
Hening sejenak di ujung sana, hanya terdengar bunyi statis. Lalu suara Bu Retno, "Agung, apa kau sudah terlalu banyak menghirup uap solder?"

"Tidak, Bu. Teknisi sebelumnya itu aneh. Mungkin dia menambahkan semacam... 'fitur keamanan' berbasis unggas?" Agung mengeluarkan disket *fuchsia* dari tasnya. "Dan saya punya ini. Patch darurat 'AYAM'."

"Jangan macam-macam, Agung! Ikuti prosedur standar!"
Tapi Agung sudah memasukkan disket *fuchsia* itu ke dalam *drive* A: lokomotif. Dia mengetik `A:` lalu `DIR`. Muncul satu file: `AYAM.BAT`.

"Pak Djamin," kata Agung pelan, "Saya punya teori gila. Bagaimana kalau kita coba pancing ayam itu mendekat ke kabel sensor ini?"
Pak Djamin menatap Agung, lalu ke ayam di sawah, lalu ke kabel yang menjuntai. Dia merogoh sakunya, mengeluarkan bungkusan roti bekalnya. "Ide gila memang sering berhasil di jalur ini," gumamnya, mulai meremah-remah roti ke arah ayam.

Di dalam gerbong, penumpang pria berjas hujan kuning mulai membuka taruhan. "Saya pasang dua puluh ribu kereta ini jalan kalau bebek saya bersuara!" serunya. Wanita tua kolektor disket menimpali, "Saya pasang disket Verbatim langka kalau masalahnya ada di *file allocation table*!"

## Reboot dengan Kearifan Lokal

Sementara Pak Djamin dengan sabar memancing ayam kampung mendekat menggunakan remah roti, Agung menatap prompt `A:\>`. Dia ragu sejenak. Menjalankan *batch file* misterius dari disket berwarna nyentrik di sistem kontrol kereta api yang mogok karena error unggas? Ini terdengar seperti premis film komedi B-movie. Tapi pilihan lain adalah mendengarkan Bu Retno membacakan seluruh isi `COMMAND.COM` melalui radio.

"Baiklah," gumam Agung, lalu mengetik `AYAM.BAT` dan menekan Enter.

Layar berkedip. Alih-alih memperbaiki sistem, layar malah menampilkan permainan sederhana berbasis teks:

```
***************************
*    TEMBAK AYAM v1.0     *
* (c) Programmer Iseng    *
***************************
Arahkan (A/D) Tembak (Spasi)
Ayam muncul di ....... GOTCHA!
Skor: 0
```

"Ini... ini game?" seru Agung tak percaya.
Pak Djamin, yang berhasil memancing ayam hingga beberapa meter dari lokomotif, menoleh. "Game apa?"

Tiba-tiba, ayam itu, tertarik oleh remah roti terakhir, mematuk-matuk tanah tepat di dekat ujung kabel sensor yang menjuntai. Kabel itu sedikit bergoyang.

Seketika, layar DOS di lokomotif berkedip lagi. Game Tembak Ayam menghilang. Pesan baru muncul:

`Sensor Unggas Eksternal: DETECTED.`
`Verifikasi Keamanan: AYAM CONFIRMED.`
`Mengembalikan Kontrol Sistem... OK.`
`C:\>`

Prompt `C:\>` yang solid dan stabil kembali muncul. Error 667 lenyap.

"Berhasil!" teriak Agung.
Pak Djamin menatap ayam itu, lalu ke layar. "Jadi... kereta ini butuh konfirmasi dari ayam untuk jalan?"
"Sepertinya begitu, Pak," kata Agung sambil menggelengkan kepala. "Logika programmernya mungkin sudah terkontaminasi `AUTOEXEC.BAT` yang korup."

"Terus sekarang bagaimana?" tanya Pak Djamin.
"Sekarang... kita jalankan keretanya," kata Agung. Dia melirik contekan Pak Djamin. "Bukan `RUN TRAIN.EXE`, Pak. Coba ketik `GO.BAT`."

Pak Djamin mengetik `GO.BAT`. Terdengar bunyi *beep* ganda yang mantap. Mesin diesel menderu hidup dengan kekuatan penuh. Kereta mulai bergerak perlahan, meninggalkan ayam yang kebingungan dan sisa-sisa remah roti di pematang sawah.

Di ruang kontrol, layar Bu Retno berubah status menjadi `RESUMING NORMAL OPERATION`. Dia menurunkan mikrofon radio dengan tangan gemetar. "Aku butuh kopi lagi," gumamnya. "Dan mungkin manual DOS edisi baru yang ada bab tentang unggas."

DOS Express akhirnya tiba di Stasiun Tanjung Karang Antivirus, terlambat tiga jam dua puluh tujuh menit. Bu Retno kemudian menulis laporan insiden setebal lima puluh halaman, dengan cermat menghindari kata "ayam" dan menyalahkan fluktuasi voltase serta "anomali partikel sub-atomik pada jalur fiber optik virtual". Agung mendapatkan bonus kecil atas "pemecahan masalah kreatif", yang segera dia gunakan untuk membeli obat sakit kepala. Pak Djamin memutuskan untuk selalu membawa sekantong remah roti setiap kali bertugas. Disket *fuchsia* disimpan di brankas stasiun sebagai artefak keramat, diberi label "Solusi Unggas Darurat - Gunakan Hanya Jika Semua Harapan Telah Sirna". Pria berjas hujan kuning memenangkan taruhan kecil karena bebek karetnya sempat mengeluarkan bunyi 'kwek' pelan saat kereta mulai jalan lagi. Dan di suatu tempat, mungkin, arwah programmer eksentrik itu tersenyum puas. Kereta api mungkin modern, tapi sedikit kekacauan DOS dan seekor ayam kampung selalu bisa membuatnya lebih menarik.

---
**Illustration:** "An old, grizzled train driver (Pak Djamin) in a uniform, cautiously luring a real-life chicken towards a dangling grey cable hanging from the front of a stopped, slightly absurd-looking diesel locomotive (DOS Express). The locomotive has a visible CRT monitor embedded in its dashboard showing a faint `C:\>` prompt. The train is stopped in the middle of a lush green rice paddy field. Kneeling beside the driver is a young, exasperated IT technician (Agung) holding a conspicuously bright fuchsia-colored 5.25-inch floppy disk. In the background, strange passengers, including one man in a yellow raincoat holding a giant neon orange rubber duck, peer curiously from the train windows. The overall mood is comedic absurdity and low-tech chaos."