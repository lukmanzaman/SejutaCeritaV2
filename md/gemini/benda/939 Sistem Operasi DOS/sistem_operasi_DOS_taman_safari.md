# Perintah Fatal di Rimba Raya Digital

Purnomo Wiryosumitro menghela napas panjang, suara yang terdengar seperti hardisk tua sedang mencoba melakukan *booting* di pagi yang dingin dan lembap. Udara Taman Safari Nusantara Megah Sentosa (TSNMS) memang segar, dipenuhi aroma dedaunan basah, tanah lembap, dan—jika indra penciumannya tidak salah, yang jarang terjadi kecuali jika menyangkut bau ozon dari monitor CRT yang *overheat*—sedikit aroma samar kotoran kuda nil. Namun, kesegaran ini kontras dengan kekusutan di benaknya, sebuah kekusutan yang jauh lebih kompleks daripada kabel pita IDE kusut di belakang casing ATX tua.

Dia membetulkan letak kacamatanya yang tebal, bingkai kotak berwarna cokelat kusam yang seolah-olah dirancang oleh seseorang yang percaya bahwa estetika adalah *bug* yang belum teratasi. Di tangannya, tergenggam erat sebuah tas laptop berbahan kanvas tebal, yang isinya bukan laptop modern tipis mengilap, melainkan sebuah Compaq Portable III—mesin legendaris berwarna krem dengan layar gas-plasma oranye monokrom yang gagah—beserta koleksi disket 5.25 inci dan 3.5 inci dalam kotak plastik anti-statis. Salah satunya, sebuah disket 5.25 inci berwarna ungu neon yang mencolok, tampak berkedip genit di bawah cahaya matahari pagi yang menerobos dedaunan.

"Jadi," kata Purnomo kepada wanita berseragam khaki di sampingnya, yang memperkenalkan diri sebagai Jubaedah, atau Jubed, Kepala Divisi Pemeliharaan Satwa Non-Unggas (sebuah jabatan yang terdengar sangat spesifik sekaligus ambigu), "Anda mengatakan bahwa sistem... *seluruh sistem*... berjalan di atas MS-DOS 6.22?"

Jubed menggaruk kepalanya dengan ujung teropong binokularnya, sebuah gerakan yang Purnomo catat sebagai tidak higienis dan berpotensi merusak lensa. "Ya begitulah, Pak Pur. Kata Pak Direktur sih, 'hemat anggaran' dan 'menjaga warisan digital bangsa'. Saya sih nggak ngerti, Pak. Saya lebih ngerti kalau tapir lagi pengen kawin daripada apa itu `C:\>`."

Purnomo mengernyit. "Tapi ini taman safari modern. Dengan kontrol suhu kandang, sistem pemberian makan otomatis, bahkan... kereta gantung?" Dia menunjuk ke kabel-kabel tebal yang melintas di atas kepala, tempat beberapa gondola berwarna cerah menggantung diam.

"Oh, kereta gantung itu pakai Windows 95, Pak," sahut Jubed santai. "Itu baru, tahun lalu. Makanya sering *bluescreen*. Yang DOS ini justru yang ngurusin hal-hal penting: gerbang kandang, jadwal pakan, sistem tiket masuk, sama mesin penjual minuman otomatis di dekat kandang babun."

Purnomo merasakan sensasi dingin menjalari tulang punggungnya, sensasi yang biasanya muncul ketika dia tidak sengaja mengetik `FORMAT C:` tanpa parameter `/Q`. "Mesin... penjual... minuman... otomatis... pakai DOS?"

"Iya. Kadang kalau lagi error, dia ngeluarin Fanta rasa sarsaparila, padahal tombolnya Coca-Cola. Misterius," jawab Jubed, kini membersihkan lensanya dengan ujung lengan bajunya, membuat Purnomo meringis tertahan.

## Kekacauan di Gerbang Utama

Masalah yang membawa Purnomo ke rimba beton dan sungguhan ini berawal di gerbang tiket. Antrean mengular panjang, lebih panjang dari output perintah `TREE` di direktori Windows yang sangat berantakan. Anak-anak menangis, orang tua mengipasi diri dengan brosur bergambar harimau tersenyum palsu, dan di loket, seorang petugas muda berkeringat deras sambil memukuli keyboard IBM Model M klasik dengan frustrasi.

Di layar CRT hijau monokrom, pesan keramat itu berkedip-kedip: `Bad command or file name`.

"Ini sudah setengah jam begini terus!" keluh seorang pria berperut buncit yang memakai topi safari terlalu kecil. "Saya cuma mau tiket keluarga, kenapa malah keluar struk tagihan listrik atas nama Komodo?"

Petugas loket, namanya tertera sebagai "Agus (Sedang Belajar)", hanya bisa menggeleng pasrah. "Maaf, Pak. Sistemnya lagi... unik. Tadi malah cetak resep gulai kambing pas ada yang minta tiket terusan."

Pak Direktur Broto, seorang pria tambun dengan kumis melintang tebal dan setelan safari yang terlalu necis untuk lingkungan kerjanya, berdiri di samping Purnomo dengan wajah pias. "Lihat kan, Purnomo? Ini bencana! Reputasi TSNMS di ujung tanduk! Investor bisa lari! Saham bisa anjlok!" Dia berbicara seolah taman safari ini adalah perusahaan teknologi multinasional, bukan tempat orang melihat zebra buang air besar.

"Tenang, Pak Broto," ujar Purnomo datar, membuka tasnya dan mengeluarkan Compaq Portable III dengan hati-hati. Suara *klik* engselnya yang kokoh terdengar menenangkan di tengah keributan. "Saya akan coba diagnosis. Mungkin ada masalah di `AUTOEXEC.BAT` atau `CONFIG.SYS`. Atau mungkin... virus? Meskipun virus DOS biasanya tidak sekreatif mencetak resep gulai."

Dia menyambungkan kabel serial null-modem dari laptopnya ke port belakang komputer tiket yang tampak purba itu. Layar oranye Compaq menyala, menampilkan prompt `C:\>` yang familiar dan menghangatkan hati Purnomo. Jubed menatap layar itu dengan ekspresi bingung, seolah mencoba membaca hieroglif Mesir kuno.

"Itu... apa, Pak?" tanya Jubed, menunjuk kursor yang berkedip.

"Ini? Ini adalah awal dari segalanya, Mbak Jubed," jawab Purnomo dengan nada hampir religius. "Ini adalah tanah suci. Rahim dari komputasi modern."

"Oh," kata Jubed. "Saya kira cuma huruf C sama titik dua."

Purnomo mulai mengetikkan serangkaian perintah: `DIR`, `CHKDSK`, `MEM /C`. Suara ketukan keyboard mekaniknya beradu dengan suara teriakan monyet di kejauhan dan keluhan pengunjung yang tidak sabar. Setelah beberapa saat, dia bergumam, "Aneh. Tidak ada file yang korup. Memori konvensional cukup. `COMMAND.COM` tampaknya utuh."

Dia lalu mencoba menjalankan program tiket secara manual. `TIKET.EXE`. Layar berkedip. Muncul logo TSNMS versi 8-bit yang kasar. Lalu... `Abort, Retry, Fail?`

"Ah," kata Purnomo. "Pesan error klasik. Setidaknya konsisten." Dia memilih 'Retry'. Hasilnya sama. 'Fail' menghasilkan bunyi `BEEP` keras dari PC speaker yang membuat beberapa burung pipit di dekatnya terbang kocar-kacir.

"Gimana, Pak Pur?" tanya Pak Broto cemas.

"Saya perlu akses lebih dalam," kata Purnomo. "Mungkin ada konflik *interrupt* atau masalah dengan driver perangkat keras custom yang mereka gunakan untuk printer tiket thermal ini. Atau..." Dia berhenti sejenak, matanya tertuju pada disket ungu neon di dalam tasnya. "Atau mungkin ada sesuatu yang lebih... fundamental."

## Eskalasi Perintah Aneh

Masalah tiket ternyata hanyalah gejala awal dari sebuah epidemik digital yang melanda TSNMS. Saat Purnomo sedang sibuk menyalin file sistem tiket ke disket untuk dianalisis lebih lanjut (`COPY TIKET.EXE A:`, sebuah proses yang memakan waktu terasa seperti era geologi), laporan-laporan aneh mulai berdatangan melalui radio HT Jubed yang sesekali berbunyi statis.

"Jubed, ini Wawan dari Kandang Primata," suara panik terdengar. "Gerbang kandang orangutan terbuka sendiri! Di monitor kontrol tulisannya `ACCESS DENIED`, tapi gerbangnya mangap lebar! Untung Mak Erot lagi tidur siang!"

"Roger, Wan. Coba tutup manual!" balas Jubed.

"Sudah, Mbak! Tapi lima menit kemudian kebuka lagi! Kayak ada yang iseng mainin `FDISK` di sistem keamanan!"

Purnomo tersentak. `FDISK`? Itu alat berbahaya. "Tidak mungkin sistem keamanan kandang terhubung langsung ke partisi disk," gumamnya pada diri sendiri. "Itu desain yang sangat... ceroboh."

Laporan berikutnya datang dari divisi herbivora. Jadwal penyiraman otomatis di padang rumput zebra berjalan di tengah hari bolong, padahal seharusnya malam hari. Akibatnya, sekelompok turis yang sedang naik mobil safari basah kuyup. Sistem kontrol menampilkan pesan `Invalid time format - Please enter time in HH:MM:SS (using Roman numerals)`.

"Angka Romawi?" Purnomo mengerutkan dahi. "DOS tidak pernah menggunakan angka Romawi untuk format waktu. Ini... tidak standar."

Kemudian, dari area akuatik, dilaporkan bahwa pompa filter kolam kuda nil tiba-tiba mati, dan monitornya menampilkan puisi limerick tentang seekor berang-berang yang kehilangan kaos kakinya.

"Puisi?" Pak Broto tampak semakin pucat. "Sejak kapan sistem kita jadi puitis? Ini pasti sabotase! Mata-mata dari Taman Safari Pesaing!"

Jubed menepuk pundak Pak Broto. "Tenang, Pak. Mungkin cuma korslet. Atau tikus gigit kabel. Di sini lebih sering masalah tikus daripada mata-mata."

Purnomo, bagaimanapun, mulai melihat pola. Pola yang aneh, tidak logis menurut standar pemrograman normal, tetapi memiliki semacam... logika internal yang terpelintir. Seperti seseorang atau sesuatu sedang bermain-main dengan sistem, memasukkan perintah-perintah atau data sampah, tapi dengan cara yang spesifik dan aneh. Dia mengeluarkan buku manual MS-DOS tebal dari tasnya, halaman-halamannya sudah menguning dan berbau debu.

"Saya perlu ke ruang server," kata Purnomo tegas. "Pusat kendali utama."

"Ruang server kita nggak kayak di film-film lho, Pak," kata Jubed sambil memimpin jalan melewati kandang jerapah yang tampak tidak terpengaruh oleh kekacauan digital itu. "Lebih mirip gudang tua yang kebanyakan kabel sama sarang laba-laba."

## Di Jantung Kegelapan (Berbasis Teks)

Ruang server TSNMS memang persis seperti deskripsi Jubed, bahkan mungkin sedikit lebih buruk. Terletak di bunker beton lembap di bawah kantor administrasi, ruangan itu dipenuhi rak-rak logam berkarat yang menampung serangkaian PC tower berwarna krem kusam, monitor CRT hijau yang berdengung pelan, dan jaringan kabel koaksial serta serial yang menyerupai spaghetti raksasa yang dimasak oleh koki mabuk. Bau debu bercampur dengan aroma samar kapur barus dan kelembapan. Satu-satunya pendingin ruangan adalah kipas angin langit-langit yang berputar malas dengan bunyi *klak-klok* ritmis.

Di tengah ruangan, berdiri sebuah konsol utama: PC IBM AT dengan monitor amber monokrom, keyboard Model M yang legendaris, dan sebuah drive 5.25 inci ganda. Di layarnya, serangkaian pesan error bergulir cepat, sebagian besar tidak dapat dipahami, diselingi dengan baris-baris teks acak seperti `Llama needs more RAM` atau `Penguin subsystem offline - Replaced withBadger.sys? (Y/N)`.

"Ini dia pusatnya," kata Purnomo, matanya berbinar seperti melihat kode assembly yang elegan. "Jantung dari operasi ini."

"Lebih mirip rongsokan, Pak," gumam Jubed, menyinari sudut ruangan dengan senternya, menyorot tumpukan disket berdebu dan beberapa manual QuickBASIC yang sampulnya sudah robek.

Purnomo duduk di depan konsol utama, mengabaikan kursi reyot yang berderit protes. Jari-jarinya menari di atas keyboard dengan kecepatan yang mengejutkan. `CTRL+C` untuk menghentikan proses yang menggila. `CLS` untuk membersihkan layar. `DIR /W /P` untuk melihat isi direktori utama.

"Banyak file `.BAT` aneh di sini," gumamnya. "`MAKAN_MALAM_SINGA.BAT`, `BUKA_PINTU_BADAK.BAT`, `PUTAR_LAGU_UNTUK_FLAMINGO.BAT`?"

"Itu skrip otomatisasi kami, Pak," jelas Pak Broto, yang ikut masuk dengan hati-hati. "Dibuat oleh konsultan sebelumnya. Katanya sih 'solusi custom yang efisien'."

"Efisien mungkin iya, tapi ini sangat tidak aman!" balas Purnomo. "Tidak ada validasi input, tidak ada error handling yang layak. Satu karakter salah ketik di salah satu batch file ini bisa..." Dia berhenti, sebuah ide mengerikan terbentuk di benaknya. Dia membuka salah satu file batch dengan perintah `EDIT`.

`@ECHO OFF`
`ECHO Memberi makan Singa...`
`REM Perintah asli: Panggil API Pakan Otomatis`
`REM Modifikasi iseng: Ganti pakan singa dengan pakan jerapah? Hehe.`
`PAUSE`
`C:\DOS\GORILLA.EXE /FEED:JANGKRIK`
`ECHO Selesai? Mungkin.`

"Astaga," desah Purnomo. "Seseorang telah mengedit file-file batch ini! Menambahkan komentar aneh, bahkan mengubah perintah vital! Siapa yang punya akses ke sini?"

Pak Broto dan Jubed saling pandang. "Hanya teknisi internal kami, Pak," kata Pak Broto ragu. "Namanya Didin. Tapi dia sudah seminggu cuti sakit, katanya keracunan dodol garut."

"Dan... mungkin beberapa petugas senior punya akses baca, tapi tidak tulis," tambah Jubed. "Kecuali..." Dia berhenti, matanya membelalak sedikit. "Kecuali kabel jaringan yang menjuntai di dekat pos jaga monyet kapusin itu. Kadang suka dipakai anak-anak magang buat main game ular."

Purnomo berdiri. "Kabel jaringan? Dekat monyet kapusin? Monyet terkenal pintar dan... usil. Bawa saya ke sana!"

## Misteri Monyet dan Disket Ungu

Pos jaga di dekat area monyet kapusin adalah sebuah bilik kecil berdinding kayu, dengan jendela menghadap ke habitat luas tempat monyet-monyet kecil nan lincah itu bergelantungan dan bercengkerama. Di dalam pos, terdapat sebuah terminal *thin client* tua—layar hijau monokrom dan keyboard—yang terhubung ke sistem utama melalui kabel jaringan eternet koaksial berwarna kuning kusam. Kabel itu memang tampak agak longgar dan menjuntai rendah di luar jendela, tepat di jangkauan dahan pohon terdekat tempat beberapa monyet kapusin sering bermain.

"Ini dia terminalnya," kata Jubed. "Biasanya cuma dipakai buat ngecek status hewan atau kirim pesan singkat antar pos."

Purnomo mendekati terminal. Layarnya menampilkan prompt `C:\>` yang tenang. Tapi di atas keyboard, berserakan beberapa kulit kacang dan... sehelai bulu monyet. Purnomo menekan tombol panah atas beberapa kali, memanggil kembali perintah-perintah terakhir yang dimasukkan.

`DEL *.TXT`
`COPY MONYET.GIF C:\WINDOWS\SYSTEM` (Ini bahkan tidak ada direktori Windows!)
`FORMAT A: /U` (Mencoba memformat disket kosong?)
`EDIT C:\AUTOEXEC.BAT`
`TYPE SECRET.TXT | MORE`
`DEBUG`
`QBASIC GORILLA.BAS` (Mencoba menjalankan game GORILLA.BAS dari QBasic?)

"Luar biasa," bisik Purnomo. "Perintah-perintah ini... acak, destruktif sebagian, tapi juga menunjukkan semacam... keingintahuan? Seperti seseorang yang baru belajar mengetik dan mencoba semua tombol."

Tiba-tiba, seekor monyet kapusin kecil, yang paling berani di antara kelompoknya, melompat ke dahan dekat jendela. Matanya yang cerdas menatap Purnomo, lalu ke keyboard. Dengan gerakan lincah, ia meraih kabel yang menjuntai, menariknya sedikit, lalu melompat ke ambang jendela. Sebelum ada yang bisa bereaksi, ia sudah berada di atas meja, jari-jari mungilnya menekan beberapa tombol secara acak. Di layar, muncul huruf-huruf `ASDF JKL;`.

"Astaga!" seru Pak Broto. "Jadi selama ini... monyet?"

"Bukan sembarang monyet," kata Purnomo, matanya terpaku pada hewan kecil itu. "Ini... ini adalah *user error* tingkat primata! Mereka mungkin tidak sengaja mengedit file batch krusial saat mencoba meniru petugas atau anak magang!"

Monyet itu mencicit, lalu menekan tombol `Enter`. Di layar muncul: `Bad command or file name`. Monyet itu memiringkan kepalanya, tampak bingung, lalu menekan tombol `F1`, seolah mencari bantuan.

"Dia mencoba memanggil *help file*!" kata Purnomo takjub.

Namun, kekacauan belum berakhir. Saat monyet itu melompat kembali ke luar, ia tidak sengaja menyenggol tumpukan kertas di meja. Di bawah tumpukan itu, tersembunyi sebuah disket 3.5 inci berwarna biru kusam dengan label tulisan tangan: "PROGRAM PELATIHAN BAHASA PRIMATA v0.1 - JANGAN DIHAPUS!!! - Didin".

"Didin," gumam Jubed. "Teknisi yang sakit itu. Jangan-jangan..."

Purnomo mengambil disket itu. "Program pelatihan bahasa primata? Dijalankan di DOS? Ini menjelaskan pola aneh di perintah. Monyet ini tidak hanya mengetik acak, dia mungkin... mencoba berkomunikasi atau menjalankan program yang dia lihat pernah dijalankan Didin!"

Tiba-tiba, dari radio HT Jubed terdengar suara panik lagi. "Jubed! Gawat! Sistem pendingin kandang pinguin mati total! Monitornya cuma menampilkan... gambar ikan?"

"Gambar ikan?" ulang Purnomo. "Itu tidak mungkin di mode teks DOS kecuali... ANSI art?"

"Dan... gerbang utama macan tutul sekarang terbuka! Dia lagi jalan-jalan santai ke arah kafe!"

"Kita harus mematikan sistem pusat!" seru Pak Broto panik.

"Tidak bisa!" balas Purnomo. "Mematikan paksa bisa merusak data lebih parah! Dan mungkin memicu protokol darurat yang lebih kacau! Saya butuh solusi cepat untuk me-reset semua skrip yang termodifikasi dan mengunci akses dari terminal luar." Dia merogoh tasnya, tangannya gemetar sedikit saat mengeluarkan disket 5.25 inci berwarna ungu neon itu. "Hanya ada satu cara."

"Apa itu, Pak?" tanya Jubed tegang.

"Utilitas pamungkas saya," jawab Purnomo. "Sebuah program kecil yang saya tulis bertahun-tahun lalu. Namanya `PURNO-FIXER.COM`. Sangat efisien. Sangat... radikal."

Dia bergegas kembali ke ruang server, diikuti Jubed dan Pak Broto yang cemas. Dia memasukkan disket ungu itu ke drive A: di konsol utama. Mengetik `A:`, lalu `PURNO-FIX.COM`.

Layar berkedip. Teks muncul:
`PURNO-FIXER v1.0 - Ultimate DOS Recovery Utility`
`WARNING: This program will aggressively attempt to fix common DOS issues.`
`Potential side effects include: data loss, spontaneous formatting, existential dread for floppy disks, and/or sudden urge to play Tetris.`
`Proceed? (Y/N)`

"Efek sampingnya termasuk..." Pak Broto membaca dengan ngeri.

"Abaikan saja bagian itu," kata Purnomo cepat, menekan 'Y' dan 'Enter'.

Program berjalan dengan serangkaian bunyi `BEEP` dan `BOOP` aneh. Teks bergulir cepat di layar: `Checking MBR... OK.`, `Rebuilding FAT... Probably OK.`, `Scanning for mischievous primate input... Found!`, `Applying proprietary Purnomo Algorithm...`, `Defragmenting Llama thoughts...`, `Optimizing Penguin coolness...`, `Restoring original .BAT files from hidden backup (clever, Purnomo!)... Done.`, `Disabling all external terminals except this one... Done.`, `Injecting calming subliminal frequency via PC Speaker... Optional. Skipped.`, `Operation complete. Have a nice day, or whatever is left of it.`

Seketika, radio HT Jubed berbunyi. "Jubed, gerbang macan tutul nutup lagi! Sistem pendingin pinguin nyala! Semuanya... normal?"

Purnomo tersenyum tipis, senyum langka yang tampak sedikit kaku di wajahnya. "Sepertinya berhasil."

Pak Broto menghela napas lega. "Luar biasa, Purnomo! Anda menyelamatkan TSNMS! Berapa tagihannya?"

"Nanti kita bicarakan," kata Purnomo, mengeluarkan disket ungu itu. "Tapi ada satu hal lagi." Dia mengambil disket biru "Pelatihan Bahasa Primata" milik Didin. "Saya ingin mempelajari ini. Mungkin... monyet kapusin itu punya potensi."

## Epilog di Prompt C:\>

Seminggu kemudian, Taman Safari Nusantara Megah Sentosa berjalan (relatif) normal kembali. Sistem tiket berfungsi, meskipun kadang masih mencetak pesan "Insert Disk 2" entah kenapa. Hewan-hewan kembali ke rutinitas mereka. Pak Broto sedang mempertimbangkan untuk mengupgrade sistem ke Windows 3.1 sebagai kompromi.

Purnomo Wiryosumitro masih di sana. Dia tidak langsung pulang. Dia mendirikan 'kantor' sementara di pos jaga dekat kandang monyet kapusin, Compaq Portable III-nya berdengung pelan di samping terminal tua. Dia sedang sibuk memodifikasi program pelatihan bahasa primata milik Didin, menambahkan perintah-perintah DOS dasar sebagai bagian dari kurikulum.

Jubed mengunjunginya, membawa termos kopi hitam pekat. "Masih di sini, Pak Pur?"

"Masih ada... optimasi yang perlu dilakukan," jawab Purnomo, tanpa mengalihkan pandangan dari layar oranye. Seekor monyet kapusin duduk tenang di ambang jendela, memperhatikan layar dengan penuh minat.

Di layar Compaq Purnomo, terlihat baris perintah:
`C:\PRIMATA\> TEACH KIKO DIR`

Purnomo menekan Enter. Dia lalu menoleh ke monyet kapusin itu, yang bernama Kiko. "Oke, Kiko. Sekarang coba kau ketik: `DIR`."

Monyet kecil itu melompat ke keyboard terminal, dengan hati-hati mengetik: `D... I... R...` lalu menekan Enter. Daftar file muncul di layar hijau.

Purnomo tersenyum lagi, kali ini lebih lebar. "Bagus. Besok kita belajar `COPY CON`."

Jubed hanya bisa menggelengkan kepala, menyerahkan termos kopi, dan berjalan pergi sambil bergumam, "Dasar dunia aneh. Kemarin ngurusin tapir sembelit, hari ini ngeliat monyet belajar DOS." Di kejauhan, dari arah mesin penjual minuman otomatis dekat kandang babun, terdengar bunyi `BEEP` aneh, diikuti suara kaleng jatuh. Mungkin Fanta rasa sarsaparila lagi. Atau mungkin, hanya mungkin, itu adalah sinyal bahwa sistem lama yang keras kepala itu masih punya beberapa kejutan tersembunyi di balik prompt `C:\>` nya.

---
**Illustration:** "An old, beige Compaq Portable III computer with a glowing orange monochrome screen displaying a C:\> prompt, sitting on a rustic wooden table inside a safari park guard post. Outside the window, a small, intelligent-looking capuchin monkey is perched, curiously peering at the screen. On the desk near the computer are scattered peanut shells and a single, conspicuous 5.25-inch floppy disk colored bright neon purple. The atmosphere is a blend of outdated technology and wild nature, slightly absurd."