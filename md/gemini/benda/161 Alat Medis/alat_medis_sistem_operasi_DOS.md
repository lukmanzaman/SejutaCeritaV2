# Misteri Kedipan Kursor di Ruang Operasi

Di Rumah Sakit Jantung Bengkak Permanen, yang terletak strategis di antara toko reparasi radio tabung dan warung soto legendaris dengan kuah yang konon bisa membuat orang lupa hutang, kedatangan sebuah mesin baru selalu menjadi peristiwa besar. Kali ini, yang datang adalah Kardiograf Kilat 3.11, sebuah mesin EKG dengan desain futuristik yang berkilauan, menjanjikan pembacaan denyut jantung seakurat ramalan cuaca BMKG yang kadang tepat. Namun, di balik kemewahannya, tersembunyi sebuah rahasia kelam dari era digital purbakala: ia hanya bisa beroperasi menggunakan sistem operasi DOS.

## Bab I: Kedatangan yang Menggemparkan (dan Berdebu)

Mesin Kardiograf Kilat 3.11 tiba di lobi Rumah Sakit Jantung Bengkak Permanen (RSJBP) dengan kemasan yang lebih mirip peti harta karun bajak laut daripada peralatan medis. Dibutuhkan empat petugas kebersihan, dua satpam yang kebetulan lewat, dan seekor kucing lobi bernama Oyen (yang lebih banyak mengawasi daripada membantu) untuk mendorongnya ke ruang instalasi.

Dr. Pino Sembiring, kepala kardiologi yang rambutnya mulai memutih seiring dengan jumlah pasien yang ditanganinya, mengamati mesin itu dengan tatapan campuran antara kagum dan curiga. "Canggih sekali," gumamnya, menyentuh layar sentuh yang masih terbungkus plastik. "Pasti bisa mendeteksi desiran angin di pembuluh darah."

Suster Melati Wangi, perawat muda yang baru lulus dan masih bersemangat menguasai teknologi terbaru, mendekat dengan tablet di tangan. "Menurut manual digitalnya, Dok, akurasinya 99.9%, sisanya 0.1% untuk kemungkinan mesinnya tiba-tiba ingin main Tetris."

Namun, kegembiraan itu sirna saat Pak Komarudin, kepala bagian IT rumah sakit yang puncak karirnya adalah berhasil menginstal Windows 95 di komputer administrasi pada tahun 1998, membuka bagian panel kontrol mesin tersebut. Di sana, alih-alih slot USB-C atau koneksi Wi-Fi 6, terdapat sebuah *floppy disk drive* 3.5 inci dan sebuah port serial 9-pin yang tampak antik.

"Ini... ini apa, Pak Komar?" tanya Suster Melati, menunjuk drive floppy disk itu seolah itu adalah artefak alien.

Pak Komarudin menggaruk kepalanya yang tidak gatal, mengeluarkan kacamata bacanya yang salah satu gagangnya diikat dengan karet gelang. "Waduh, ini... ini seperti komputer zaman saya kuliah dulu, Sus. Jangan-jangan..."

Ia menyalakan mesin itu. Layar hitam legam muncul, menampilkan tulisan putih kehijauan yang ikonik:

`C:\>`

Hening seketika. Hanya suara dengungan halus dari mesin dan detak jantung Pak Komarudin yang mendadak tidak teratur (ironis, mengingat mereka berada di rumah sakit jantung).

"DOS?" bisik Dr. Pino, matanya membelalak. "Mereka mengirim mesin EKG tercanggih di abad 21 yang berjalan di atas sistem operasi dari zaman batu digital?"

Suster Melati menatap layar dengan bingung. "C titik dua backslash lebih besar dari? Itu kode apa, Dok? Semacam mantra pemanggil teknisi?"

Pak Komarudin berkeringat dingin. Pengetahuan DOS-nya sudah terkubur di bawah lapisan-lapisan pemahaman tentang *screensaver* ikan terbang dan *game Solitaire*. "Ini... ini gawat," ucapnya lirih. "Drivernya pasti ada di disket ini." Ia menunjuk sebuah disket biru kusam berlabel 'Kardiograf Kilat 3.11 - Driver Utama Ver 1.0'.

## Bab II: Perburuan Pengetahuan Kuno dan Kegagalan `CHKDSK`

Kabar tentang mesin EKG baru yang membutuhkan DOS menyebar lebih cepat dari gosip tentang perselingkuhan hantu penunggu kamar mayat. Seluruh staf IT rumah sakit (yang terdiri dari Pak Komarudin dan seorang staf magang bernama Didit yang lebih ahli merakit *gaming PC* daripada memperbaiki *printer*) dipanggil ke ruang instalasi.

"Baiklah, tim," kata Pak Komarudin dengan nada seorang jenderal yang memimpin pasukan ke medan perang yang salah. "Kita harus menginstal driver ini. Didit, kamu tahu cara pakai DOS?"

Didit, yang lahir setelah era `AUTOEXEC.BAT`, menggeleng polos. "Itu bukannya merk sepatu, Pak?"

Pak Komarudin menghela napas panjang, aroma kapur barus dari sakunya menguar. "Bukan, Dit. Ini... leluhurnya Windows. Coba masukkan disketnya."

Suster Melati memasukkan disket biru itu ke dalam drive dengan hati-hati. Terdengar bunyi `krrrk-krrrk-kchk` yang nyaring, diikuti kedipan lampu drive.

"Oke," kata Pak Komarudin, mendekat ke keyboard yang tombolnya terasa keras dan berbunyi 'klik' memuaskan setiap kali ditekan. "Kita coba lihat isinya. Perintahnya... eh... `DIR A:`"

Ia mengetik `DIR A:`, lalu menekan Enter. Layar menampilkan:
`Volume in drive A has no label`
`Volume Serial Number is 1337-B33F`
`Directory of A:\`
`INSTALL BAT 1,024 04-01-92 3:11a`
`README TXT 512 04-01-92 3:12a`
`EKGDRVR SYS 153,600 04-01-92 3:10a`
`3 file(s) 155,136 bytes`
`1,288,192 bytes free`

"Aha!" seru Pak Komarudin. "Ada `INSTALL.BAT`. Ini pasti program instalasinya. Tinggal ketik `INSTALL`."

Ia mengetik `INSTALL` dan menekan Enter. Layar berkedip, lalu muncul pesan:
`Bad command or file name`

Semua orang terdiam. "Kok `Bad command`?" tanya Suster Melati.

"Mungkin... mungkin harus diketik lengkap? `INSTALL.BAT`?" coba Dr. Pino.

Pak Komarudin mengetik `A:\INSTALL.BAT`. Hasilnya sama: `Bad command or file name`.

Mereka mencoba berbagai variasi: `install`, `Install`, `iNsTaLl`, bahkan `tolonginstall.dong` – semuanya gagal. Mesin Kardiograf Kilat 3.11 tetap diam membisu, layar `C:\>` menatap mereka dengan dingin.

"Mungkin disketnya rusak?" usul Didit. "Coba `CHKDSK A:` Pak?"

Pak Komarudin, merasa sedikit lebih percaya diri karena mengingat perintah itu, mengetik `CHKDSK A:`. Mesin berderak sejenak, lalu menampilkan:
`1,457,664 bytes total disk space`
`155,136 bytes in 3 user files`
`1,288,192 bytes available on disk`
`1,024 bytes in each allocation unit`
`1,423 total allocation units on disk`
`1,258 available allocation units on disk`
`655,360 total bytes memory`
`589,824 bytes free`
`Checking disk structure...`
`Heartbeat detected: Sinus rhythm, 72 bpm. Occasional premature ventricular contractions noted.`
`CHKDSK complete. No errors found on disk, but patient might need further evaluation.`

Ruangan kembali hening.
"Mesinnya... baru saja... mendiagnosis disketnya?" tanya Suster Melati tak percaya.
"Atau mendiagnosis dirinya sendiri?" timpal Dr. Pino.
"Atau... mendiagnosis saya?" Pak Komarudin memegangi dadanya. "Tadi pagi memang terasa sedikit aneh."

Didit menatap layar dengan mata berbinar. "Keren! Diagnostik hardware sekaligus diagnostik medis! Ini fitur atau bug, Pak?"

Dr. Pino mengusap wajahnya. "Saya tidak tahu lagi mana yang lebih absurd, mesin ini atau rumah sakit ini."

## Bab III: Sang Maestro `COMMAND.COM` yang Tersembunyi

Hari-hari berlalu. Mesin Kardiograf Kilat 3.11 menjadi monumen bisu di sudut ruangan, sesekali mengeluarkan bunyi 'bip' acak yang membuat perawat jaga terlonjak kaget. Pak Komarudin menghabiskan waktu berjam-jam membaca buku "DOS for Dummies" edisi 1991 yang ditemukannya di gudang, tapi tetap tidak berhasil menjalankan `INSTALL.BAT` itu. Ia bahkan mencoba memformat ulang disket tersebut (untungnya Didit sempat membuat salinannya dengan perintah `DISKCOPY A: B:` di komputer tua lain yang entah kenapa masih ada di ruang arsip).

Suatu sore, saat sedang frustrasi menatap layar `C:\>`, Dr. Pino Sembiring tanpa sengaja menyenggol tumpukan map di mejanya. Sebuah map usang jatuh, mengeluarkan beberapa lembar kertas dan sebuah disket 5.25 inci (yang lebih besar dan lebih 'floppy' dari disket 3.5 inci). Disket itu berlabel "Kenangan Manis Turbo Pascal & Resep Sambal Terasi Nenek".

Dr. Pino memungutnya dengan senyum tipis. "Ah, masa-masa kuliah..." gumamnya. Lalu matanya tertuju pada disket biru Kardiograf Kilat 3.11 yang tergeletak di sebelah mesin. Sebuah ide gila terlintas di benaknya.

Ia berjalan mendekati mesin, mengabaikan tatapan heran Suster Melati dan Pak Komarudin yang sedang berdebat apakah `FDISK` bisa digunakan untuk mempartisi hati pasien. Dengan gerakan yang mengejutkan lincah untuk usianya, Dr. Pino duduk di depan keyboard.

"Minggir sebentar," katanya tenang. Jari-jarinya menari di atas tombol-tombol keyboard yang kaku itu.

`C:\>DEBUG`
`-A 100`
`XXXX:0100 MOV AH,09`
`XXXX:0102 MOV DX,OFFSET MSG`
`XXXX:0105 INT 21`
`XXXX:0107 MOV AX,4C00`
`XXXX:010A INT 21`
`XXXX:010C DB 'Halo, dunia DOS dari dokter bedah jantung!$'`
`XXXX:0145`
`-G`

Di layar muncul tulisan: `Halo, dunia DOS dari dokter bedah jantung!` diikuti `Program terminated normally`.

Pak Komarudin dan Suster Melati ternganga. Didit menjatuhkan obeng yang sedang digunakannya untuk membuka casing CPU tua.

"Dokter... bisa... bahasa Assembly?" tanya Pak Komarudin terbata-bata.

Dr. Pino tersenyum tipis. "Dulu sekali. Sebelum saya memutuskan bahwa membedah kode lebih rumit daripada membedah aorta. Coba kita lihat file `INSTALL.BAT` itu."

Ia mengetik `TYPE A:\INSTALL.BAT`. Di layar muncul:
`@ECHO OFF`
`ECHO Memulai instalasi Kardiograf Kilat 3.11...`
`IF EXIST C:\DOS\JANTUNGSEHAT.SYS GOTO SUDAHADA`
`COPY A:\EKGDRVR.SYS C:\DOS\JANTUNGSEHAT.SYS`
`ECHO Menambahkan driver ke CONFIG.SYS...`
`ECHO DEVICE=C:\DOS\JANTUNGSEHAT.SYS /IRQ=5 /PORT=3F8 >> C:\CONFIG.SYS`
`ECHO Instalasi Selesai. Silakan REBOOT komputer.`
`GOTO SELESAI`
`:SUDAHADA`
`ECHO Driver sudah terinstal.`
`:SELESAI`

"Aneh," gumam Dr. Pino. "Skrip batch biasa. Seharusnya berjalan. Kenapa `Bad command or file name`?" Ia berpikir sejenak, jarinya mengetuk-ngetuk dagu. "Kecuali... `COMMAND.COM`-nya dimodifikasi atau ada TSR aneh yang aktif."

Ia mengetik beberapa perintah lagi: `MEM /C`, `VER`. Semuanya tampak normal. Lalu ia mencoba sesuatu yang lain.

`C:\>SET`

Layar menampilkan variabel lingkungan sistem. Di antara baris-baris standar seperti `PATH` dan `PROMPT`, ada satu baris yang janggal:
`SAMBAL=TERASI_PEDAS_LEVEL_NERAKA`

"Apa ini?" tanya Suster Melati, membaca tulisan di layar.

Dr. Pino terdiam, lalu tertawa kecil. "Saya rasa saya tahu masalahnya. Pembuat mesin ini pasti punya selera humor yang aneh, atau... sangat menyukai sambal terasi." Ia kembali menatap disket 5.25 inci miliknya yang berlabel "Kenangan Manis Turbo Pascal & Resep Sambal Terasi Nenek". Sebuah firasat muncul.

"Pak Komarudin, tolong carikan saya drive 5.25 inci eksternal dan kabel serial yang cocok."

## Bab IV: Diskette Keramat dan Denyut Jantung `C:\>`

Menemukan drive 5.25 inci di tahun 2024 di Kota Kipas Angin Berkarat adalah misi yang hampir mustahil. Namun, Pak Komarudin, dengan jaringan pertemanannya yang luas di kalangan teknisi radio tua dan kolektor barang antik, berhasil mendapatkan satu unit dari seorang pensiunan guru fisika yang menyimpannya untuk "proyek mesin waktu" yang tidak pernah selesai.

Dengan susah payah, drive eksternal itu dihubungkan ke Kardiograf Kilat 3.11 melalui port serial, menggunakan adapter buatan tangan Pak Komarudin yang melibatkan banyak selotip hitam dan doa.

Dr. Pino memasukkan disket "Resep Sambal Terasi Nenek" miliknya. Ia mengetik:
`C:\>B:`
`B:\>DIR *.PAS`

Layar menampilkan daftar file Pascal dari masa kuliahnya, dan satu file teks: `RESEP_SAMBAL_FINAL_V3_ULTIMATE.TXT`.

"Bukan ini," gumamnya. Lalu ia mencoba:
`B:\>DIR *.EXE`

Satu file muncul: `TERASI.EXE`.

"Ini dia," kata Dr. Pino dengan keyakinan aneh. "Insting saya mengatakan ini ada hubungannya."

Ia kembali ke drive C: dan mengetik:
`C:\>COPY B:\TERASI.EXE A:\`
`1 file(s) copied`
`C:\>A:`
`A:\>REN TERASI.EXE INSTALL.BAT`
`A:\>INSTALL`

Layar berkedip. Muncul tulisan:
`Memulai instalasi Kardiograf Kilat 3.11...`
`Password Sambal Rahasia:`

Semua mata tertuju pada Dr. Pino. "Password?" tanya Suster Melati.

Dr. Pino berpikir keras. "Variabel lingkungan tadi `SAMBAL=TERASI_PEDAS_LEVEL_NERAKA`. Mungkin itu?"

Ia mengetik `TERASI_PEDAS_LEVEL_NERAKA` dan menekan Enter.

Layar menampilkan:
`Password Diterima! Memvalidasi Tingkat Kepedasan... Valid!`
`Menyalin A:\EKGDRVR.SYS ke C:\DOS\JANTUNGSEHAT.SYS...`
`Menambahkan driver ke CONFIG.SYS...`
`Instalasi Selesai. Anda sekarang memenuhi syarat untuk merasakan sensasi pedasnya diagnostik jantung. Silakan REBOOT komputer.`

Pak Komarudin buru-buru menekan tombol reset di bagian belakang mesin (yang tersembunyi di balik stiker hologram bergambar cabai). Mesin mati sejenak, lalu menyala kembali. Logo Kardiograf Kilat 3.11 muncul, diikuti layar booting DOS yang kini menampilkan baris `Loading C:\DOS\JANTUNGSEHAT.SYS... Driver Jantung Sehat Loaded!`.

Akhirnya, layar hitam `C:\>` menghilang, digantikan oleh antarmuka grafis sederhana berwarna biru dan abu-abu, dengan menu-menu seperti "Mulai Pindai Jantung", "Lihat Riwayat Pasien (jika disket cukup)", dan "Konfigurasi Tingkat Kepedasan Alarm".

"Berhasil!" seru Suster Melati dan Didit bersamaan.
Pak Komarudin menyeka keringat di dahinya. "Saya perlu kopi. Dan mungkin... pemeriksaan jantung."

## Bab V: Diagnostik Darurat dengan Perintah `FORMAT /Q`

Tepat ketika mereka merayakan keberhasilan kecil itu, alarm darurat berbunyi dari ruang ICU. Seorang pasien penting, Tuan Hartono Pengusaha Properti yang jantungnya sering rewel seperti mobil tua, mengalami kondisi kritis. Mesin EKG lama di ICU tiba-tiba rusak, menampilkan pesan "Error 404: Heart Not Found".

"Cepat! Bawa Kardiograf Kilat ke ICU!" perintah Dr. Pino.

Mesin EKG baru yang kini berfungsi itu segera didorong menyusuri koridor, kabel-kabelnya menjuntai seperti sulur tanaman digital. Di ICU, Suster Melati dengan cekatan memasang elektroda ke dada Tuan Hartono. Dr. Pino duduk di depan layar Kardiograf Kilat.

Antarmuka grafisnya tampak bagus, tapi saat Dr. Pino mencoba memulai pemindaian, mesin itu macet. Kursor mouse (yang berbentuk hati kecil berkedip) berhenti bergerak. Layar membeku.

"Jangan sekarang!" desis Dr. Pino. "Pak Komarudin, Didit, lakukan sesuatu!"

Pak Komarudin mencoba menekan Ctrl+Alt+Del, tapi tidak ada respons. Didit mencoba mencabut dan memasang kembali kabel mouse, tanpa hasil.

"Grafisnya mungkin terlalu berat untuk prosesornya!" seru Didit. "Kita harus kembali ke mode teks!"

"Bagaimana caranya?" tanya Suster Melati panik, melihat monitor pasien menunjukkan ritme yang semakin kacau.

Dr. Pino teringat sesuatu. "Di `README.TXT` tadi... ada *hotkey* darurat." Ia meraih salinan `README.TXT` yang sempat dicetak Pak Komarudin. Matanya cepat memindai teks. "Aha! Ctrl+Alt+Shift+F12!"

Ia menekan kombinasi tombol itu. Layar grafis lenyap seketika, kembali ke prompt `C:\>`.

"Oke, sekarang apa?" tanya Pak Komarudin.

"Kita butuh data real-time!" kata Dr. Pino. "Cari program EKG versi command-line!" Ia mengetik `DIR C:\DOS\*.EXE`.

Di antara daftar file, ada satu yang mencurigakan: `JANTUNG.EXE`.
"Coba jalankan itu!"

Ia mengetik `JANTUNG` dan menekan Enter. Layar berubah menjadi rentetan angka dan simbol ASCII yang bergerak cepat, menyerupai grafik EKG primitif.
`HR: 155 BPM | Status: VENTRICULAR TACHYCARDIA | Saran: PERTIMBANGKAN DEFIBRILLASI SEGERA`

"VTach!" seru Dr. Pino. "Siapkan defibrilator!"

Saat Suster Melati menyiapkan alat kejut jantung, Tuan Hartono kejang sesaat lalu tidak sadarkan diri. Monitor menunjukkan garis datar.

"Asistol! Cepat!"

"Tunggu, Dok!" seru Didit, menunjuk layar Kardiograf Kilat. "Ada opsi tersembunyi di program `JANTUNG.EXE`! Tadi saya lihat di help-nya (`JANTUNG /?`). Kita bisa memicu defibrilasi eksternal terkontrol dari sini!"

"Apa? Dengan DOS?" tanya Dr. Pino tak percaya.

"Ketik `JANTUNG /DEFIB /JOULE=200 /CHARGE /FIRE_ON_MY_COMMAND`!" kata Didit cepat.

Dr. Pino mengetik perintah itu dengan jari gemetar. Layar menampilkan:
`Mode Defibrilasi Aktif.`
`Mengisi daya ke 200 Joule... KLIK... KLIK... ZZZZT... CHARGED!`
`Menunggu perintah FIRE... (PERHATIAN: PASTIKAN SEMUA AMAN!)`
`Pada hitungan ketiga, ketik 'API'`

"Semua siap?" tanya Dr. Pino. Suster Melati mengangguk, paddle defibrilator sudah siap di atas dada pasien (dengan gel konduktif, tentu saja, mereka profesional). "Satu... dua... tiga!"

Ia mengetik `API` dan menekan Enter.

Terdengar bunyi `ZZZAPP!` keras dari defibrilator eksternal yang terhubung ke mesin via port serial antik itu. Tubuh Tuan Hartono tersentak.

Semua mata tertuju pada layar Kardiograf Kilat. Garis-garis ASCII mulai bergerak lagi, membentuk pola yang lebih teratur.
`HR: 80 BPM | Status: SINUS RHYTHM RESTORED | Saran: PASANG MUSIK KLASIK LEMBUT`

Napas lega terdengar di seluruh ruangan. Tuan Hartono mulai sadar kembali, mengeluh tentang mimpi aneh dikejar disket raksasa.

Dr. Pino bersandar di kursinya, menatap prompt `C:\>` yang kini terasa seperti sahabat lama yang menyebalkan namun bisa diandalkan. "Saya tidak akan pernah meremehkan DOS lagi," gumamnya. "Atau sambal terasi."

Sejak hari itu, Kardiograf Kilat 3.11 menjadi andalan RSJBP. Meskipun antarmuka grafisnya kadang masih macet, staf sudah terbiasa menggunakan mode command-line untuk situasi darurat. Pak Komarudin bahkan membuat beberapa *batch file* khusus: `CEK_JANTUNG_CEPAT.BAT`, `DEFIB_DARURAT.BAT`, dan yang paling populer di kalangan perawat, `PASANG_MUSIK_NENANGIN.BAT` (yang sebenarnya hanya memutar file MIDI lagu keroncong melalui speaker PC internal mesin). Rumah Sakit Jantung Bengkak Permanen mungkin satu-satunya rumah sakit di dunia di mana keselamatan pasien terkadang bergantung pada ketepatan mengetik perintah di layar hitam berhuruf hijau. Dan sesekali, jika Anda berjalan di koridor pada malam hari, Anda mungkin mendengar bunyi 'bip' Morse code dari Kardiograf Kilat 3.11, yang menurut Didit, adalah caranya mengirim laporan bug ke pabriknya melalui sinyal radio frekuensi rendah yang dipantulkan oleh bulan sabit. Atau mungkin, ia hanya sedang mencoba memesan sambal terasi.

---
**Illustration:** "A sleek, futuristic EKG machine with a glowing screen stands in a slightly dingy hospital room. However, plugged into its side is an ancient, beige 3.5-inch floppy disk drive with a blue diskette inserted. On the screen, instead of modern medical graphics, is the classic green-on-black DOS prompt `C:\>`. An elderly doctor (Dr. Pino) with messy white hair is expertly typing commands on a clunky, beige keyboard, while a young nurse (Suster Melati) looks on in utter confusion, holding a modern tablet showing an error message. A dusty floppy disk labeled 'Resep Sambal Terasi Nenek' sits near the keyboard."