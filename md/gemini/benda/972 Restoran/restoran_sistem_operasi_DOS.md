# Sistem Operasi Santapan Malam

## Selamat Datang di ByteBites

Restoran ByteBites bukanlah tempat makan biasa. Dari luar, fasadnya berkilauan seperti gigi seri paus sperma yang baru disikat dengan pasta gigi berbahan dasar nebula. Interiornya lebih heboh lagi: kursi melayang beberapa milimeter di atas lantai berpola sirkuit terpadu, meja-meja memproyeksikan menu holografik tiga dimensi yang berputar pelan, dan dindingnya dilapisi panel sentuh interaktif yang (katanya) bisa menampilkan sejarah singkat setiap bahan makanan hingga ke tingkat molekuler, meskipun sejauh ini hanya berhasil menampilkan iklan deterjen diskon dari supermarket sebelah.

Semua kemewahan ini dirancang untuk meneriakkan satu kata: Masa Depan. Kecuali satu hal. Satu detail kecil, mengganggu, dan secara fundamental tidak pada tempatnya seperti seekor badak mengenakan topi bowler di pesta teh kebun: sistem pemesanan dan kasirnya.

Di tengah hiruk-pikuk teknologi *ultramodern*, di balik konter kasir yang terbuat dari aloi titanium-kripton langka, duduklah sebuah komputer beige kusam dari era geologi yang berbeda. Monitor CRT-nya yang cembung berkedip-kedip malas, menampilkan teks hijau tajam di atas latar belakang hitam pekat. Di layar itu, sebuah kursor berkedip menanti perintah: `C:\>_`.

Ya, seluruh operasional ByteBites, dari pesanan Sup Kental Singularitas hingga pembayaran Es Krim Antimateri, dijalankan pada sistem operasi Disk Operating System, atau yang lebih dikenal sebagai DOS. Ini bukan lelucon. Ini bukan instalasi seni konseptual. Ini adalah kenyataan pahit sehari-hari bagi Agnes, satu-satunya pelayan yang cukup waras (atau mungkin sudah pasrah) untuk bekerja di sana.

"Meja tujuh pesan satu Puding Paradoks Pelancong Waktu dan dua Kopi Lubang Hitam," kata Agnes ke mikrofon kecil di kerahnya, berharap suatu hari nanti mikrofon itu benar-benar terhubung ke sesuatu yang lebih canggih dari sekadar interkom dapur yang sering korslet.

Ia lalu bergegas ke terminal keramat itu. Jari-jarinya menari di atas keyboard mekanik yang berbunyi *klak-klak-klak* memekakkan telinga, bunyinya tenggelam di antara desingan lembut kursi melayang dan bisikan menu holografik.

`C:\>CD PESANAN`
`C:\PESANAN>EDIT MEJA07.TXT`

Sebuah editor teks biru sederhana muncul. Agnes mengetik dengan hati-hati:

`ITEM_1=PUDDING_PARADOX_QTY1`
`ITEM_2=KOPI_LUBANGHITAM_QTY2`
`STATUS=BARU`

Ia menekan Alt+F, lalu X untuk menyimpan dan keluar. Kembali ke command prompt.

`C:\PESANAN>COPY MEJA07.TXT LPT1:`
`Access denied.`

Agnes menggeram pelan. "Ah, sialan," gumamnya. "Lupa `MODE LPT1:,,,P` dulu." Ia mengetik lagi, kali ini dengan lebih kesal.

`C:\PESANAN>MODE LPT1:,,,P`
`C:\PESANAN>COPY MEJA07.TXT LPT1:`
`1 file(s) copied.`

Di dapur, sebuah printer dot matrix tua meraung-raung seperti banshee kesakitan, mencetak pesanan di atas kertas bersambung. Proses yang seharusnya memakan waktu sepersekian detik di restoran normal, di ByteBites bisa memakan waktu hingga lima menit jika Agnes salah ketik direktori atau lupa nama file batch untuk menu spesial hari itu (`NASGOR_KEBETULAN.BAT`, mungkin?).

## Bad Command or File Name di Meja Lima

Pak Lurbo, pemilik ByteBites yang selalu optimis secara membabi buta, muncul dari kantor belakangnya. Ia mengenakan setelan perak mengkilap yang membuatnya terlihat seperti bola disko humanoid. Senyumnya lebar, memamerkan gigi yang terlalu putih.

"Bagaimana pagi ini, Agnes? Semua lancar terkendali seperti roda gigi kosmik yang diminyaki dengan baik?" tanyanya riang, sama sekali tidak menyadari urat yang berkedut di pelipis Agnes.

"Lancar, Pak Lurbo," jawab Agnes datar. "Hanya saja, barusan perlu tiga kali coba untuk mengirim pesanan Meja Tujuh karena saya lupa menambahkan parameter `/Q` saat menjalankan `XCOPY` untuk backup log pesanan malam tadi."

Pak Lurbo menepuk pundak Agnes. "Ah, detail teknis! Jangan khawatirkan kepalamu yang cantik dengan itu. Yang penting, sistem DOS kita yang handal ini bekerja, kan? Kokoh seperti batu! Tidak seperti sistem-sistem baru yang rewel itu, penuh virus dan pembaruan paksa."

Agnes menahan keinginan untuk menjelaskan bahwa sistem DOS ini *memang* rewel, hanya saja dengan cara yang berbeda, cara yang melibatkan sintaks perintah yang kaku, keterbatasan memori 640KB, dan ketidakmampuan mutlak untuk melakukan *multitasking*. Memesan kopi dan roti bakar secara bersamaan adalah puncak kompleksitas yang bisa ditangani sistem ini tanpa risiko *hang*.

Tiba-tiba, seorang pelanggan dari Meja Lima melambai dengan tidak sabar. "Permisi! Sudah setengah jam saya menunggu Sup Alfabet Kuantum saya! Apa supnya sedang mengeja dirinya sendiri huruf per huruf?"

Agnes menghela napas. "Sebentar, Pak." Ia kembali ke terminal. `C:\PESANAN>TYPE MEJA05.TXT`. Tidak ada file itu. Ia mencoba direktori lain. `C:\ARSIP\KEMARIN>DIR MEJA05.TXT`. Juga tidak ada.

"Pak Lurbo," kata Agnes, suaranya mulai meninggi. "Pesanan Meja Lima sepertinya hilang dari sistem."

"Hilang?" Pak Lurbo tampak bingung. "Tidak mungkin! DOS tidak pernah kehilangan data! Mungkin hanya terselip di direktori lain. Coba `CHKDSK /F`?"

Sebelum Agnes sempat menjelaskan bahwa `CHKDSK /F` tidak akan secara ajaib menemukan file yang tidak pernah dibuat, sesosok pria tua dengan kacamata tebal dan rambut putih acak-acakan mendekati konter. Ini adalah Profesor Ziggle, pelanggan tetap yang merupakan mantan programmer COBOL dan penggemar berat segala sesuatu yang berbau kuno.

"Ah, masalah dengan sistem?" Profesor Ziggle bertanya, matanya berbinar di balik lensa tebalnya. "Mungkin ada *bad sector* di *hard disk*? Atau jangan-jangan *interrupt request* (IRQ) konfliknya dengan kartu suara?"

"Restoran ini bahkan tidak punya kartu suara, Profesor," desah Agnes.

"Justru itu!" seru Profesor Ziggle. "Mungkin sistem ini merindukan dentingan speaker PC internal saat *booting*! Coba ketik `DEBUG`, lalu `E 100 B8 00 00 B9 01 00 BA 30 03 CD 10 E2 FD`."

Agnes menatapnya kosong. "Itu... itu kode untuk apa, Profesor?"

"Oh, hanya program kecil untuk membuat layar berkedip merah. Mungkin bisa 'membangunkan' sistemnya," kata Profesor Ziggle santai.

Pak Lurbo tampak terkesan. "Ide bagus, Profesor! Agnes, coba!"

Agnes, di ambang keputusasaan, memutuskan untuk mencoba sesuatu yang lebih masuk akal (dalam konteks ini). Ia ingat pernah melihat Pak Lurbo menggunakan sebuah disket 5.25 inci yang lembek sebagai tatakan gelas kopi di mejanya. Mungkin, hanya mungkin...

## Misteri Disket Lembek

"Pak Lurbo," kata Agnes, mencoba mengalihkan perhatian dari saran Profesor Ziggle yang semakin absurd. "Disket yang biasa Bapak pakai tatakan gelas itu... isinya apa ya?"

Pak Lurbo mengerutkan kening. "Oh, yang itu? Entahlah. Ditemukan di laci saat kami membeli gedung ini. Warnanya cocok dengan taplak meja virtual, jadi saya pakai saja."

Agnes bergegas ke kantor Pak Lurbo, mengabaikan protes Profesor Ziggle tentang pentingnya membersihkan *head* disk drive dengan alkohol isopropil murni sebelum memasukkan disket asing. Ia menemukan disket itu, berdebu dan sedikit lengket karena tumpahan kopi masa lalu. Dengan hati-hati, ia kembali ke terminal.

Komputer itu, untungnya, masih memiliki drive 5.25 inci. Dengan bunyi *ker-chunk* yang memuaskan, disket itu masuk.

`C:\>A:`
`A:\>DIR`

Layar menampilkan daftar file yang aneh:
`INSTALL.BAT`
`RECOVER.EXE`
`PASSWORD.TXT`
`RAHASIA.DOC`
`PANDUAN_ANEH.HLP`
`JANGAN_BUKA.COM`

Jantung Agnes berdegup sedikit lebih kencang. Ini bisa jadi sesuatu. Atau bisa juga hanya berisi *game* Digger versi *shareware*.

"Coba jalankan `RECOVER.EXE`!" seru Profesor Ziggle dari belakangnya.

"Bagaimana kalau kita lihat `PASSWORD.TXT` dulu?" usul Agnes.

`A:\>TYPE PASSWORD.TXT`

Layar menampilkan satu baris teks: `Kata sandinya adalah 'password'. Jangan bilang siapa-siapa.`

Agnes memutar matanya. Ia mencoba membuka `RAHASIA.DOC`. Editor teks internal DOS menampilkan pesan: "Dokumen ini ditulis menggunakan QuirkWord v1.2. Anda memerlukan program tersebut untuk membukanya." Tentu saja.

Rasa penasarannya memuncak pada `JANGAN_BUKA.COM`. Logika sederhana mengatakan untuk tidak membukanya. Tapi ini ByteBites, tempat logika seringkali mengambil cuti panjang.

`A:\>JANGAN_BUKA.COM`

Layar menjadi hitam selama beberapa detik. Lalu, teks hijau muncul kembali:

`SELAMAT! ANDA TELAH MENEMUKAN PROGRAM DIAGNOSTIK DARURAT BYTEBITES.`
`SISTEM INI SENGAJA DIKUNCI PADA DOS UNTUK MENJAGA KESEIMBANGAN KOSMIK LOKAL.`
`(DAN JUGA KARENA SAYA, SI PERANCANG ASLI, BENCI WINDOWS ME)`
`MASALAH PESANAN HILANG? ITU FITUR KEAMANAN.`
`JIKA PELANGGAN TERLALU TIDAK SABAR, PESANAN AKAN DIALIHKAN KE DIMENSI SAKU UNTUK PENDINGINAN.`
`UNTUK MENGEMBALIKAN PESANAN MEJA 5, KETIK: RESTORE DIMENSI_SAKU:\MEJA05.TXT C:\PESANAN\`
`JANGAN GUNAKAN PERINTAH INI JIKA ANDA TIDAK YAKIN. EFEK SAMPING DAPAT MENCAKUP PERUBAHAN SEMENTARA PADA HUKUM TERMODINAMIKA DI SEKITAR MEJA TERSEBUT.`
`PROGRAM INI AKAN MENGHANCURKAN DIRI DALAM 5 DETIK.`
`SEMOGA HARIMU MENYENANGKAN (ATAU TIDAK, SAYA TIDAK PEDULI).`

Layar kembali ke `A:\>_`.

Agnes, Pak Lurbo, dan Profesor Ziggle berdiri terdiam, mencerna apa yang baru saja mereka baca.

## C:\> REBOOT KEKACOAN

"Dimensi saku?" Pak Lurbo bertanya pelan, senyumnya sedikit goyah. "Apakah itu... item menu baru?"

"Saya rasa tidak, Pak," kata Agnes, jarinya melayang di atas keyboard. "Jadi... haruskah saya mengetik perintah itu?"

"Tentu saja!" seru Profesor Ziggle. "Ini penemuan ilmiah! Kita harus melihat apa yang terjadi pada hukum termodinamika!"

"Tapi bagaimana dengan pelanggan di Meja Lima?" tanya Pak Lurbo cemas. "Apa supnya akan kembali... berbeda?"

Agnes menarik napas dalam-dalam. "Hanya ada satu cara untuk mengetahuinya."

Ia mengetik perintah itu dengan hati-hati: `RESTORE DIMENSI_SAKU:\MEJA05.TXT C:\PESANAN\`

Komputer berderit sejenak. Lalu pesan muncul: `File MEJA05.TXT berhasil dipulihkan dari dimensi saku. Peringatan: Entropi lokal mungkin sedikit tidak stabil selama beberapa menit.`

Tepat pada saat itu, dari arah Meja Lima terdengar seruan kaget. Pelanggan yang tadi marah sekarang menatap mangkuk supnya dengan takjub. Sup Alfabet Kuantumnya tidak hanya muncul entah dari mana, tetapi huruf-huruf pasta di dalamnya kini membentuk kalimat: "MAAF ATAS KETERLAMBATANNYA. ADA SEDIKIT TURBULENSI ANTAR-DIMENSI."

Beberapa pelanggan lain melihat ke arah Meja Lima. Gelas air di meja itu tampak sedikit membeku di bagian atas, sementara serbet di sebelahnya sedikit berasap. Hukum termodinamika memang sedang sedikit bingung.

Pak Lurbo menatap Agnes, lalu ke Profesor Ziggle, lalu kembali ke terminal DOS yang berkedip tenang. "Baiklah," katanya pelan. "Mungkin... mungkin kita biarkan saja sistem ini apa adanya."

Agnes mengangguk lelah. "Selama kita punya disket pemulih dimensi saku ini, Pak."

Profesor Ziggle tampak sedikit kecewa karena tidak ada ledakan atau pelanggaran hukum fisika yang lebih dramatis, tetapi ia segera terhibur ketika menemukan file `PANDUAN_ANEH.HLP` di disket itu, yang ternyata berisi dokumentasi lengkap tentang cara menggunakan perintah `DEBUG` untuk menggambar bendera bajak laut menggunakan karakter ASCII.

Hari itu berjalan seperti biasa di ByteBites – yaitu, tidak biasa sama sekali. Pesanan kadang hilang ke dimensi saku jika pelanggan terlalu cerewet, Agnes menjadi semakin mahir dalam menavigasi direktori DOS dan memulihkan data dari kehampaan kuantum, dan Pak Lurbo mulai memasarkan "Pengalaman Bersantap dengan Entropi Tidak Stabil" sebagai fitur unik restorannya. Disket 5.25 inci itu kini disimpan di brankas, bukan lagi sebagai tatakan gelas, melainkan sebagai artefak kunci yang menjaga kewarasan (atau ketiadaan warasan) ByteBites tetap berjalan. Dan di suatu tempat, mungkin di dimensi lain atau hanya di file log sistem yang terhapus, perancang asli sistem itu tersenyum puas. Atau mungkin hanya menjalankan `CHKDSK` lagi. Siapa tahu?

---
**Illustration:** "A stressed female waitress with messy hair frantically typing MS-DOS commands onto an old beige CRT monitor displaying green text on a black screen (C:\>_). The command prompt shows 'RESTORE DIMENSI_SAKU:\MEJA05.TXT C:\PESANAN\'. Behind her, inside a hyper-futuristic restaurant with glowing holographic menus and floating chairs, an overly optimistic man in a shiny silver suit (the owner) gives a thumbs-up, while an eccentric old professor with wild white hair and thick glasses excitedly points at the screen. A nearby table has a steaming bowl of alphabet soup where the pasta letters spell 'SORRY FOR THE DELAY', and a glass of water next to it is slightly frozen. The overall style should be absurdist humor, reminiscent of sci-fi comedy illustrations, capturing the contrast between the outdated tech and the futuristic setting."