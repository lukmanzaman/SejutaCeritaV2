# Riwayat Karat dan Piksel di Tepi Pantai

Di Teluk Karat, tempat bangkai-bangkai kapal beristirahat dalam keheningan yang berkarat, waktu berjalan sedikit berbeda. Di sini, karat bukan sekadar oksidasi besi, melainkan medium penyimpan memori digital yang bocor dari era komputasi purba. Dan di tengah semua itu, hiduplah Pak Bengkok, penjaga tunggal teluk sekaligus teknisi sistem operasi jiwa-jiwa digital kapal yang telah lama tenggelam.

## Babak Satu: Perintah Pagi dan Seekor Camar Kode

"C:\>FORMAT BURUNG /Q /U!" Pak Bengkok menggeram, jarinya yang keriput menari di atas papan ketik Komputron 3.1, sebuah mesin purba yang monitor CRT-nya memancarkan cahaya hijau redup di kabin reyotnya yang bertengger di dermaga paling ujung.

Di luar jendela, seekor camar bernama Komandan Bunyi hinggap di pagar. Ia memiringkan kepalanya, lalu mengeluarkan suara serak, "Err: Bad command or file name."

"Oh, diam kau, unggas pemakan interupsi!" balas Pak Bengkok, tanpa mengalihkan pandangan dari layar. "Aku sedang mencoba menjalankan diagnostik pada KMP Fregatonia Cepat, lambung nomor #00FF00. Semalam dia mengeluarkan suara *beep* aneh, mirip modem 14.4k yang mencoba mengunduh resep acar."

Komandan Bunyi mengepakkan sayapnya sedikit, seolah sedang menjalankan *cache flush*. "Syntax error near 'BURUNG'. Sarankan: Gunakan sapu lidi."

Pak Bengkok mendengus. Berdebat dengan Komandan Bunyi adalah bagian dari rutinitas paginya, sama pentingnya dengan kopi pahit dan memeriksa tabel pasang surut yang, menurut Komputron 3.1, kadang-kadang dipengaruhi oleh *buffer overflow* di inti bumi. Komandan Bunyi, entah bagaimana, telah menginternalisasi sintaks dasar DOS dan menggunakannya sebagai satu-satunya bentuk komunikasi, sebuah fenomena yang oleh Pak Bengkok dianggap sebagai "kompatibilitas lintas-spesies yang tidak terdokumentasi".

Monitor berkedip. `CHKDSK KMP_FREGATONIA_CEPAT /F` selesai dijalankan. Hasilnya: `78% Bad Sectors (mostly barnacles), 22% Free Space (mostly spectral echo). Fixed minor registry barnacles.`

"Hmm, lumayan," gumam Pak Bengkok. "Setidaknya tidak ada *blue screen of death* versi air asin." Ia meraih secarik kertas kusam dari tumpukan di sebelahnya. Itu adalah daftar tugas hariannya:
1.  `MEM /C` status memori Kapal Kargo Logika Absurd.
2.  Jalankan `DEFRAG /FRAGMENTASI_JIWA` pada Kapal Pesiar Mimpi Buruk (jika mood sedang bagus).
3.  Cari disket `GAME_ULAR_RAHASIA.EXE` – mungkin bisa menenangkan anomali `IRQ Konflik` di sekitar Kapal Selam Filosofis.
4.  Sapih camar dari mencoba `DELTREE /Y C:\LAUT`.

Di sudut mejanya, di bawah tumpukan manual DOS yang menguning dan sebuah kompas yang selalu menunjuk ke arah pabrik disket terdekat, tergeletak sebuah disket 5.25 inci berwarna krem. Labelnya ditulis tangan dengan spidol permanen yang hampir luntur: `GAME_ULAR_RAHASIA.EXE`. Pak Bengkok meliriknya sekilas. Ah, nostalgia. Game sederhana dari masa lalu, tidak sepenting tugasnya menjaga keseimbangan digital Teluk Karat.

## Babak Dua: Kapal Kargo Logika Absurd dan Masalah Memori Konvensional

Menjelang siang, Pak Bengkok mendayung sampan kecilnya, yang dinamai `PERAHU.BAT`, menuju reruntuhan Kapal Kargo Logika Absurd. Kapal ini unik; alih-alih tenggelam lurus ke bawah, ia justru mendarat dengan posisi aneh, separuh badannya mencuat dari air seperti sedang mencoba melakukan *push-up* yang gagal total selama tiga dekade.

"Baiklah, Logika Absurd," sapa Pak Bengkok sambil menepuk lambung kapal yang berkarat. "Bagaimana keadaan *conventional memory*-mu hari ini? Masih cukup untuk memuat kenangan tentang muatan peti kemas berisi argumen melingkar?"

Ia mengeluarkan perangkat aneh: sebuah keyboard anti-air yang terhubung ke Komputron 3.1 di kabinnya melalui kabel serat optik sepanjang 500 meter yang sering disangka rumput laut oleh ikan-ikan bingung. Dengan hati-hati, ia menempelkan beberapa elektroda ke lambung kapal di titik-titik yang ia yakini sebagai *port* paralel non-standar.

Di layar Komputron 3.1 (yang bisa ia lihat melalui teropong khusus yang dimodifikasi dengan layar LCD kecil), ia mengetik: `MEM /C | MORE`.

Output mulai bergulir perlahan:

`Modules using memory below 1 MB:`

`Name Total Conventional Upper Memory`
`-------- ---------- ------------- -----------`
`SYSTEM 19,872 (19K) 9,872 (10K) 10,000 (10K) <- Kernel Karat`
`HIMEM 1,072 (1K) 1,072 (1K) 0 (0K) <- Pengelola Memori Tinggi Ombak`
`EMM386 4,128 (4K) 4,128 (4K) 0 (0K) <- Ekspander Memori Pasang Surut`
`COMMAND 3,888 (4K) 3,888 (4K) 0 (0K) <- Interpreter Perintah Angin Laut`
`SEAGULL 88,192 (86K) 88,192 (86K) 0 (0K) <- Cache Pikiran Komandan Bunyi (Error?)`
`BARNACLE 214,784 (210K) 214,784 (210K) 0 (0K) <- Proses Latar Belakang Teritip`
`GHOSTDAT 310,400 (303K) 310,400 (303K) 0 (0K) <- Data Hantu Tak Terklasifikasi`
`Free 11,008 (11K) 11,008 (11K) 0 (0K)`

Pak Bengkok mengerutkan kening. "SEAGULL memakan 86K? Komandan Bunyi, apa yang kau pikirkan sepanjang pagi ini? Algoritma pencarian ikan teri yang terlalu kompleks?"

Dari arah kabinnya, terdengar sahutan samar Komandan Bunyi, "C:\>ATTRIB +R IKAN_TERI.YUM"

"Dan lihat ini," gumam Pak Bengkok, menunjuk ke baris `BARNACLE`. "210K hanya untuk teritip? Mereka pasti sedang menjalankan simulasi pembentukan koloni terumbu karang skala penuh di *background*. Tidak heran kapal ini terasa lemot."

Ia mencoba mengetik `MEMMAKER`, utilitas optimasi memori legendaris, namun hanya mendapat balasan: `Error: Insufficient conventional barnacles to optimize.`

"Sial," keluh Pak Bengkok. "Sepertinya aku harus melakukan *cold reboot* manual." Ia mengambil palu karet besar dari dasar sampannya. "Maaf Logika Absurd, ini demi kebaikanmu sendiri." Ia lalu mulai mengetuk-ngetuk lambung kapal dengan pola ritmis yang aneh, menyerupai kode Morse untuk perintah `CTRL+ALT+DEL`. Terdengar bunyi *glug-glug* dari dalam kapal, diikuti hening sejenak, lalu suara *beep* tunggal yang nyaring, pertanda *reboot* berhasil. Pak Bengkok tersenyum puas. Pekerjaan seorang sysadmin maritim tidak pernah mudah.

## Babak Tiga: Defragmentasi Jiwa dan Kemunculan Ular Digital

Kapal Pesiar Mimpi Buruk adalah kasus yang berbeda. Bangkainya tergeletak anggun di dasar teluk yang dangkal, jendela-jendelanya yang pecah menatap kosong ke permukaan air yang beriak. Konon, kapal ini dulunya mengangkut para filsuf dan penyair yang terlalu banyak merenung, dan sisa-sisa pemikiran mereka masih beresonansi dalam struktur logamnya, menciptakan semacam *fragmentasi data* spiritual.

"Baiklah, Mimpi Buruk," kata Pak Bengkok, kali ini berbicara melalui hidrofon yang dicelupkan ke air. "Waktunya merapikan sektor-sektor pemikiranmu yang berserakan."

Di Komputron 3.1, ia mengetik perintah sakral: `DEFRAG /FRAGMENTASI_JIWA /TARGET=MIMPI_BURUK /MODE=ZEN`.

Layar monitor berubah menjadi representasi grafis dari 'disk' jiwa kapal tersebut. Blok-blok berwarna berbeda—mewakili kenangan, ide-ide setengah matang, penyesalan samar, dan resep kue yang terlupakan—tersebar acak. Proses defragmentasi dimulai. Blok-blok itu mulai bergerak perlahan, mencoba berkumpul dengan warna sejenisnya.

Ini adalah proses yang lambat dan meditatif. Pak Bengkok menyeduh teh chamomile sambil mengamati layar. Kadang-kadang, sebuah blok 'kenangan memalukan masa remaja' (warna magenta) akan menolak pindah, dan Pak Bengkok harus mengetik perintah tambahan seperti `MOVE /FORCE /OVERWRITE_MALU` untuk membujuknya.

Tiba-tiba, terjadi anomali. Di tengah layar, di area yang seharusnya kosong (`Free Space`), muncul sebuah pola aneh. Garis-garis hijau berpiksel mulai bergerak, membentuk sebuah bentuk yang memanjang dan berkelok-kelok.

"Apa-apaan ini?" Pak Bengkok memicingkan mata. Pola itu bergerak semakin cepat, 'memakan' blok-blok data kosong di sekitarnya.

Komandan Bunyi, yang entah sejak kapan sudah bertengger di bahu Pak Bengkok (mungkin menggunakan perintah `CD \BAHU_PAK_BENGKOK`), bersuara, "Alert! Unidentified process detected. Resembles... SNAKE.EXE?"

Pak Bengkok terbelalak. "Tidak mungkin! Itu kan..." Ia teringat disket tua di mejanya. `GAME_ULAR_RAHASIA.EXE`. Bagaimana bisa program dari disket itu aktif di dalam jiwa Kapal Pesiar Mimpi Buruk?

Ular digital itu kini tumbuh semakin besar, gerakannya semakin panik di layar defragmentasi. Lampu-lampu di kabin Pak Bengkok mulai berkedip tak menentu. Air di sekitar bangkai Mimpi Buruk mulai bergolak.

"Dia menyebabkan *fragmentation loop*!" seru Pak Bengkok. "Jika ini terus berlanjut, jiwa kapal bisa mengalami *segmentation fault* permanen!"

Ia mencoba menghentikan proses `DEFRAG` dengan `CTRL+C`, tapi tidak berhasil. Ular digital itu seolah memiliki kehendaknya sendiri.

"Komandan Bunyi, opsi?" tanya Pak Bengkok panik.

"Suggest: `CHKDSK /SCAN /SPOTFIX /HOPE`. Alternative: `REBOOT /HARD /PRAY`."

"Tidak ada waktu!" Pak Bengkok berpikir keras. Jika ular ini berasal dari game itu, mungkin... "Aku harus menjalankan game itu sendiri! Mungkin ada semacam *kill switch* atau... atau kode cheat untuk menghentikannya!"

## Babak Empat: Pertarungan di Layar Hijau dan Rahasia Disket Krem

Pak Bengkok buru-buru mendayung `PERAHU.BAT` kembali ke kabinnya, Komandan Bunyi terbang di atasnya sambil meneriakkan kode-kode status sistem (`CPU Usage: 99%... Disk Activity: Critical... Seagull Buffer: Overflowing with panic...`).

Setibanya di kabin, ia langsung menyambar disket krem bertuliskan `GAME_ULAR_RAHASIA.EXE`. Dengan tangan gemetar, ia memasukkannya ke dalam *drive* 5.25 inci Komputron 3.1 yang berderit protes.

`A:\>DIR`
`Volume in drive A has no label`
`Volume Serial Number is 1988-B00B`
`Directory of A:\`
`GAME_ULA 12,345 04-01-88 12:00p`
`RAHASIA .TXT 666 04-01-88 12:01p`
`README .DOC 1,024 04-01-88 12:02p`
`2 file(s) 14,035 bytes`
`1 dir(s) 348,160 bytes free`

"Ular... Rahasia... Readme?" Pak Bengkok penasaran. Ia mengetik `TYPE RAHASIA.TXT`.

Layar menampilkan teks singkat:
`Ular ini bukan sekadar permainan.`
`Ia adalah manifestasi dari entropi digital yang tertinggal.`
`Ia memakan kekosongan.`
`Untuk mengendalikannya, jangan melawannya.`
`Beri dia makan... perintah.`

"Memberinya makan perintah?" Pak Bengkok bingung. Ia melirik layar yang masih menunjukkan proses `DEFRAG` yang kacau di Kapal Mimpi Buruk. Ular digital itu kini hampir memenuhi seluruh 'disk'.

Ia kembali ke drive A: dan mengetik `GAME_ULA`.

Layar Komputron 3.1 berubah hitam, lalu muncul antarmuka game ular klasik. Sebuah ular piksel hijau kecil muncul, siap bergerak. Tapi ada yang aneh. Alih-alih menggunakan tombol panah, instruksi di layar bertuliskan: `KETIK PERINTAH DOS UNTUK MENGARAHKAN ULAR.`

"Astaga," desah Pak Bengkok. "Game ular yang dikendalikan baris perintah? Ini lebih absurd dari Kapal Kargo Logika Absurd itu sendiri."

Ia mencoba mengetik `DIR`. Ular itu bergerak maju satu langkah. Ia mengetik `CD ..`. Ular itu berbelok ke kiri. `COPY CON ULAR.TXT`. Ular berbelok ke kanan. `DEL ULAR.TXT`. Ular itu bergerak maju lagi.

Tiba-tiba Pak Bengkok mendapat ide. Bagaimana jika ia 'memberi makan' ular di game ini dengan perintah yang sama yang menyebabkan kekacauan di Kapal Mimpi Buruk?

Ia mulai mengetik perintah-perintah yang berhubungan dengan manajemen disk dan memori: `CHKDSK`, `FORMAT`, `FDISK`, `MEMMAKER`, `SCANDISK`. Setiap kali ia mengetik sebuah perintah, ular di layar game bergerak sesuai arah implisit dari perintah itu (misalnya, `CHKDSK` membuatnya bergerak lurus memeriksa, `FORMAT` membuatnya berputar menghapus ekornya sendiri, `DEFRAG` membuatnya bergerak merapikan jalurnya).

Dan yang lebih aneh, setiap kali ular di *game* bergerak, ular digital yang mengacau di layar `DEFRAG` Kapal Mimpi Buruk tampak merespons. Gerakannya menjadi lebih tenang, lebih teratur. Seolah-olah game di Komputron 3.1 adalah *remote control* untuk anomali spektral di teluk.

"Komandan Bunyi! Sepertinya berhasil!" seru Pak Bengkok.

"Affirmative," sahut Komandan Bunyi. "Correlation detected. Suggest inputting `WIN` command for potential high score."

"Jangan konyol!" bentak Pak Bengkok. "Perintah `WIN` bisa memicu *graphical user interface cascade* yang belum pernah terjadi sebelumnya!"

Ia terus 'memainkan' game ular itu dengan perintah-perintah DOS yang hati-hati. Ia mengetik `TREE`, dan ular itu menggambar struktur direktori yang rumit di layar. Ia mengetik `EDIT`, dan ular itu berhenti sejenak, seolah sedang menulis puisi. Akhirnya, setelah mengetik rangkaian perintah `BACKUP`, `RESTORE`, dan `VERIFY`, ular di layar `DEFRAG` Kapal Mimpi Buruk mulai menyusut, kembali menjadi blok-blok data yang tenang. Proses defragmentasi kembali normal.

Pak Bengkok menghela napas lega. Ia keluar dari game ular dengan mengetik `EXIT`. Layar kembali ke *prompt* `C:\>`.

## Babak Lima: Ketenangan (Sementara) di Teluk Karat

Keesokan paginya, suasana di Teluk Karat terasa berbeda. Lebih... terstruktur. Airnya tampak lebih jernih, seolah *cache*-nya baru saja dibersihkan. Bangkai-bangkai kapal terlihat sedikit lebih tegak, seolah *file system*-nya baru saja diperbaiki.

Pak Bengkok duduk di dermaga, menyeruput kopinya. Komandan Bunyi bertengger di sebelahnya, membersihkan bulunya yang tampak sedikit lebih *render* dari biasanya.

"Kerja bagus kemarin, Komandan," kata Pak Bengkok.

"Acknowledge. System resources optimized. Seagull process running at nominal capacity," jawab Komandan Bunyi. "Query: What was `RAHASIA.TXT`?"

"Ah, itu," Pak Bengkok tersenyum tipis. "Hanya catatan lama dari programmer game itu. Rupanya, game ular itu bukan sekadar game. Itu adalah utilitas diagnostik kuno untuk menangani 'kebocoran data residual' dari sistem operasi yang sangat tua. Entah bagaimana, salinannya berakhir di disket itu, dan entitasnya termanifestasi di Kapal Mimpi Buruk ketika aku mencoba mendefragnya."

"Logical conclusion: Entropy finds a way. Preferably through outdated software," komentar Komandan Bunyi.

"Tepat sekali," kata Pak Bengkok. Ia memandang ke arah Teluk Karat yang tenang. Pekerjaannya mungkin aneh, mengurus kuburan kapal yang dihantui oleh sisa-sisa kode komputer purba. Tapi setidaknya, tidak pernah membosankan. Selalu ada *bug* baru untuk diperbaiki, *glitch* baru untuk didiagnosis, atau game ular DOS rahasia yang harus dimainkan untuk menyelamatkan hari.

Ia menyimpan disket `GAME_ULAR_RAHASIA.EXE` itu baik-baik di laci khusus berlabel "Utilitas Darurat Tingkat Absurd". Siapa tahu kapan ia membutuhkannya lagi. Di Teluk Karat, satu-satunya hal yang pasti adalah ketidakpastian... dan kebutuhan sesekali untuk menjalankan `SCANDISK` pada hantu digital.

Komandan Bunyi tiba-tiba menegakkan kepala. "Incoming transmission... Source: KMP Fregatonia Cepat. Message: `B:\>INSERT DISKETTE FOR DRIVE B: AND STRIKE ANY KEY WHEN READY`."

Pak Bengkok mendesah. "Sepertinya hari ini aku harus mencari drive B: spektral." Ia bangkit, siap menghadapi tantangan absurd berikutnya di perbatasan antara karat dan piksel.

---
**Illustration:** "A quirky old man, Pak Bengkok, in a messy cabin overlooking a bay filled with rusty shipwrecks. He's frantically typing on an ancient beige computer running DOS (green text on black screen). A seagull wearing a tiny captain's hat perches on his shoulder, squawking 'Syntax Error!'. Outside the window, one of the shipwrecks has ghostly green circuit board patterns flickering across its hull."