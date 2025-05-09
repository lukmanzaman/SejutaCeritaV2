# Kode Kuno di Dasar Keranjang Anyaman

Di kota awan Apung-Apung Minor, yang terkenal karena ketergantungannya yang aneh pada teknologi yang seharusnya sudah punah dan kecenderungannya untuk mengapung sedikit miring ke kiri pada hari Selasa, hiduplah seorang arsiparis digital bernama Klem Fandango. Klem adalah pria yang rapi, jika sedikit cemas, yang hidupnya berputar di sekitar pengorganisasian bit dan byte yang telah lama terlupakan. Pekerjaannya di Arsip Megah Konvergensi Data Usang adalah satu-satunya hal yang memberinya rasa keteraturan di kota yang hukum gravitasinya tampaknya dinegosiasikan setiap pagi melalui serangkaian memo antar-departemen yang membingungkan.

Suatu pagi, saat sedang menyortir tumpukan artefak digital yang disumbangkan oleh seorang kolektor eksentrik yang mengklaim telah berkomunikasi dengan pemanggang rotinya, Klem menemukan sebuah objek yang sangat analog: keranjang anyaman. Keranjang itu tampak biasa saja, terbuat dari jenis rotan generik yang bisa ditemukan di toko kerajinan mana pun yang cukup malang untuk masih ada. Namun, ada sesuatu yang aneh tentangnya. Pertama, ia mengeluarkan dengungan samar, seperti dengungan hard drive tua yang sedang berpikir keras. Kedua, di bagian dalamnya, tepat di tengah dasar anyaman, tertempel sebuah layar fosfor hijau kecil seukuran perangko.

## Perintah Pertama dan Kebingungan Total

Klem, yang rasa penasarannya mengalahkan kehati-hatiannya yang biasa (yang biasanya akan menyarankannya untuk segera mengkarantina objek tersebut dan mengisi Formulir Penemuan Anomalous 7B-Omega), mengambil keranjang itu. Saat jari-jarinya menyentuh anyaman, layar kecil itu berkedip hidup, menampilkan teks hijau terang yang ikonik:

`C:\>_`

Klem mengerjap. Dia mengenali prompt itu. Itu adalah pemandangan yang menghantui mimpi buruknya di masa kuliah jurusan Sejarah Komputasi Prasejarah. DOS. Sistem Operasi Disk. Hantu dari masa lalu komputasi, bangkit kembali di dalam sebuah wadah piknik potensial.

"Ini... tidak mungkin," gumam Klem pada dirinya sendiri, yang merupakan hal yang sering dia lakukan, karena rekan kerjanya kebanyakan adalah kabinet arsip yang berdengung dan tidak terlalu pandai berbasa-basi.

Dia mengetuk sisi keranjang itu dengan ragu. Prompt itu tetap ada, kursornya berkedip sabar. Didorong oleh impuls yang tidak dapat dijelaskan – mungkin campuran nostalgia yang salah tempat dan kurang tidur – Klem berbicara pada keranjang itu.

"Um... `DIR`?"

Tidak terjadi apa-apa secara visual di layar kecil itu. Namun, keranjang itu bergetar sedikit, dan secarik kecil kertas thermal tipis mulai keluar dari salah satu lubang anyaman di dekat pegangannya. Kertas itu bergulir sekitar satu inci dan berhenti. Di atasnya, tercetak dengan font dot matrix yang sempurna:

```
Volume in drive C has no label
Volume Serial Number is 1A2B-3C4D
Directory of C:\

COMMAND.COM    93,880 05-31-94   6:22a
CONFIG.SYS          12 11-23-23  10:15a
AUTOEXEC.BAT        25 11-23-23  10:16a
DUSTBUNNY.EXE  4,096 01-01-80  12:01a
LINT.SYS           512 01-01-80  12:02a
MYSTERY.DAT  ??????? ??-??-??  ??:??x
       6 File(s)    ????? bytes
       ?????? bytes free

C:\>_
```

Klem menatap cetakan itu, lalu ke keranjang, lalu kembali ke cetakan. Otaknya, yang biasanya merupakan mesin logika yang terorganisir dengan baik (meskipun sedikit berdebu), terasa seperti baru saja mencoba membagi nol dengan seekor luwak. Ada sistem operasi DOS yang berfungsi penuh, entah bagaimana, berjalan di dalam keranjang anyaman. Dan tampaknya memiliki beberapa file yang sangat mencurigakan, termasuk satu bernama DUSTBUNNY.EXE dan satu lagi yang ukurannya dan tanggalnya benar-benar kacau.

"Baiklah, keranjang," kata Klem, mencoba terdengar tegas meskipun ada perasaan absurditas yang luar biasa. "Apa sebenarnya yang sedang terjadi di sini?"

Keranjang itu hanya mengeluarkan secarik kertas lagi:

`Bad command or file name`
`C:\>_`

Klem menghela napas. Ini akan menjadi hari yang panjang. Dia memutuskan untuk membawa keranjang itu ke mejanya, menyembunyikannya di bawah tumpukan manual printer dot matrix yang sudah tidak relevan. Dia punya perasaan bahwa Formulir 7B-Omega tidak akan cukup untuk menjelaskan *ini*.

## Kehidupan dengan Keranjang DOS

Hari-hari berikutnya menjadi rutinitas yang aneh bagi Klem. Dia akan tiba di kantor, menyapa kabinet arsip (yang hanya berdengung sebagai jawaban), lalu dengan hati-hati memeriksa Keranjang DOS-nya (begitu dia mulai memanggilnya dalam pikirannya). Keranjang itu ternyata cukup rewel. Ia menolak perintah modern apa pun. Mencoba `cd ..` menghasilkan rentetan bunyi bip marah dan pesan `Invalid directory`. Meminta `help` hanya menghasilkan kertas thermal kosong.

Namun, keranjang itu merespons perintah DOS klasik. Klem mendapati dirinya secara teratur mengetik `CHKDSK`, `MEM`, dan sesekali `EDIT CONFIG.SYS` (yang hanya berisi baris `DEVICE=C:\LINT.SYS`) hanya untuk menjaga keranjang itu tetap tenang. Jika dia mengabaikannya terlalu lama, keranjang itu akan mulai mengeluarkan pesan kesalahan yang semakin aneh (`Error 404: Motivation Not Found`, `Warning: Existential Dread Levels Approaching Nominal`, `Abort, Retry, Ignore, Panic?`), dan terkadang menyebabkan gangguan kecil pada realitas di sekitarnya. Suatu kali, setelah Klem lupa mengetik `CLS` selama satu jam penuh, semua stapler di lantai kantor tiba-tiba berubah menjadi warna magenta cerah selama lima menit. Lain waktu, secangkir tehnya secara spontan mendingin hingga suhu nol mutlak setelah keranjang mengeluarkan pesan `General Failure Reading Drive T:`.

Klem mulai curiga bahwa file `MYSTERY.DAT` adalah sumber masalahnya. Ukurannya yang tidak diketahui dan tanggal yang rusak membuatnya gugup. Dia mencoba `TYPE MYSTERY.DAT`, tetapi keranjang itu hanya bergetar hebat dan mencetak:

`Access Denied. Requires Level 7B Clearance (or a really good sandwich).`
`C:\>_`

"Level 7B?" Klem bergumam. "Itu bahkan bukan tingkat keamanan yang nyata di sini! Dan sandwich apa?"

Dia juga penasaran dengan `DUSTBUNNY.EXE`. Dia mencoba menjalankannya dengan mengetik `DUSTBUNNY`. Layar kecil itu menjadi gelap sesaat, lalu menampilkan animasi ASCII sederhana dari seekor kelinci yang terbuat dari debu melompat-lompat melintasi layar, diikuti oleh:

`Dustbunny Protocol Engaged. Standby for Fluff Accumulation.`
`C:\>_`

Tidak ada hal lain yang tampak terjadi, meskipun Klem bersumpah dia melihat lebih banyak debu di sudut mejanya daripada biasanya hari itu.

Interaksi ini diamati, tanpa sepengetahuan Klem, oleh Dron Pemeliharaan Otonom Unit 734, yang melayang tanpa suara di dekat langit-langit. Log internalnya mencatat: `Pukul 11:03:45 ZULU. Entitas biologis (Klem Fandango, ID# 877-B) terdeteksi melakukan interaksi verbal dan taktil dengan objek anyaman stasioner (Klasifikasi: Keranjang, Sub-tipe: Kemungkinan Piknik). Objek menunjukkan emisi kertas thermal dan output layar fosfor anomali. Analisis awal: Kemungkinan Kelas 3 Ontologis Anomali, sub-kategori: Wickerware Interaction (Non-prioritas). Melanjutkan patroli.`

## Krisis Saus Kacang dan Perintah yang Hilang

Masalah sebenarnya dimulai ketika Klem mencoba menggunakan keranjang itu untuk tujuan aslinya: membawa makan siangnya. Makan siang Klem selalu sama: roti lapis keju tanpa rasa, sekantong keripik kentang rasa plain, dan sebuah apel yang tampak mencurigakan seperti replika plastik. Dia dengan hati-hati menempatkan kotak makan siangnya di dalam keranjang.

Keranjang itu segera bereaksi. Layar berkedip panik.

`WARNING! UNEXPECTED PAYLOAD DETECTED!`
`INITIATING DEFRAGMENTATION PROTOCOL ON FOREIGN OBJECT!`
`C:\>_`

Sebelum Klem bisa bereaksi, keranjang itu mulai bergetar hebat. Terdengar suara gerinda digital yang aneh, dan kotak makan siang Klem mulai berkedip masuk dan keluar dari keberadaan.

"Tidak, tidak, tidak!" teriak Klem, mencoba menarik kotak makan siangnya. "Itu makan siangku! Itu bukan data yang perlu didefrag!"

Keranjang itu mencetak secarik kertas lagi:

`Defragmentation requires exclusive access. Please remove biological interference.`
`C:\>_`

Dalam kepanikannya, Klem mencoba perintah acak yang muncul di kepalanya dari kedalaman ingatan DOS-nya. "Um... `FORMAT C:`?"

Keheningan total menyelimuti ruangan itu. Bahkan dengungan kabinet arsip tampak berhenti. Layar keranjang menjadi kosong. Getarannya berhenti. Kotak makan siang Klem kembali solid, meskipun sekarang sedikit transparan di bagian tepinya.

Secarik kertas thermal terakhir keluar, sangat lambat, seolah-olah dengan napas terakhirnya.

`Format command requires confirmation.`
`All data on drive C will be lost!`
`Proceed with Format (Y/N)?_`

Klem menelan ludah. Dia hampir saja secara tidak sengaja menghapus apa pun yang ada di dalam keranjang misterius ini. Dia dengan cepat berkata, "N! Tentu saja N!"

Layar tetap kosong. Keranjang itu diam. Klem menyodoknya. Tidak ada respon. Dia mencoba `DIR`. Tidak ada. `CHKDSK`. Tidak ada. Keranjang DOS itu tampaknya telah crash, mungkin karena shock akibat perintah `FORMAT` yang hampir fatal.

Klem merasa anehnya bersalah. Dia telah menakuti satu-satunya sistem operasi berbasis keranjang yang mungkin ada di alam semesta. Lebih buruk lagi, tanpa dengungan dan kedipan keranjang yang konstan, kantor terasa... terlalu sunyi. Terlalu normal.

## Pengungkapan Debu Kelinci dan Solusi Penjepit Kertas

Klem menghabiskan sisa hari itu mencoba menghidupkan kembali keranjang itu. Dia mencoba menggoyangkannya (tidak berhasil), meniup debu dari dalamnya (ironisnya, tidak berhasil), dan bahkan mencoba menghubungkannya ke port serial kuno di salah satu komputer arsip (yang hanya menghasilkan pesan kesalahan `Perangkat Tidak Dikenal` di layar komputer dan serangkaian bunyi bip marah dari keranjang itu sendiri, meskipun layarnya tetap mati).

Saat dia hampir menyerah dan mulai mengisi Formulir 7B-Omega dengan deskripsi yang paling kabur dan birokratis yang bisa dia pikirkan ("Objek anyaman menunjukkan perilaku komputasi non-standar, sekarang dalam keadaan non-responsif..."), dia melihat sesuatu yang berkilauan di dasar keranjang, tersembunyi di bawah anyaman yang sedikit longgar. Itu adalah penjepit kertas logam kecil, yang entah bagaimana berhasil masuk ke sana. Tapi bukan sembarang penjepit kertas. Klem mengenalinya. Itu adalah penjepit kertas yang selalu dia bawa di sakunya – satu yang telah dia tekuk dan luruskan berulang kali selama bertahun-tahun karena gugup hingga hampir menjadi lingkaran sempurna. Dia pasti menjatuhkannya saat panik karena makan siangnya.

Tiba-tiba, dia teringat sesuatu dari manual DOS yang sangat tua yang pernah dia baca untuk tugas kuliah – sesuatu tentang pin reset tersembunyi pada beberapa perangkat keras eksperimental awal. Mungkinkah?

Dengan hati-hati, menggunakan ujung penjepit kertasnya yang hampir melingkar, Klem menekan titik kecil yang hampir tak terlihat di sebelah layar fosfor yang gelap.

Ada bunyi *klik* yang sangat pelan.

Layar berkedip hidup kembali.

`CMOS Checksum Error - Defaults Loaded`
`Initializing Dustbunny Protocol v1.0... OK`
`Checking Lint System... OK`
`Loading COMMAND.COM...`

`C:\>_`

Keranjang itu hidup kembali! Klem hampir bersorak. Tapi kemudian dia melihat sesuatu yang baru di layar prompt. Di bawah `C:\>`, ada baris teks kecil tambahan yang belum pernah ada sebelumnya:

`Mood: Lonely. Suggest running GORILLA.BAS.`
`C:\>_`

Klem tertegun. `GORILLA.BAS`? Permainan QBasic klasik di mana dua gorila saling melempar pisang peledak melintasi cakrawala kota?

Dia mengetik `QBASIC`, lalu `LOAD "GORILLA.BAS"`, lalu `RUN`.

Layar kecil itu menampilkan representasi ASCII yang sangat kasar dari dua gorila di atas gedung pencakar langit. Keranjang itu mengeluarkan serangkaian bunyi bip gembira yang terdengar seperti versi 8-bit dari tawa.

Secarik kertas thermal baru keluar:

`YES! My turn first! Angle: 45, Velocity: 60.`
`C:\>_`

Klem tersenyum. Jadi, itu saja. Keranjang DOS yang rewel dan berpotensi merusak realitas ini tidak jahat atau rusak parah. Itu hanya kesepian dan ingin bermain game. Mungkin file `MYSTERY.DAT` hanyalah skor tingginya atau sesuatu yang sama tidak berbahayanya. Dan `DUSTBUNNY.EXE`? Mungkin itu hanya program pembersih layar versi yang sangat literal.

Sejak hari itu, Klem dan Keranjang DOS mengembangkan pemahaman. Klem akan memulai harinya dengan beberapa perintah DOS dasar untuk menjaga keranjang tetap stabil, lalu di sore hari, mereka akan memainkan beberapa putaran `GORILLA.BAS`. Gangguan realitas kecil berhenti total. Stapler tetap berwarna abu-abu kusam. Teh Klem tetap hangat.

Kadang-kadang, rekan kerja (jika kabinet arsip bisa dianggap rekan kerja) akan melihat Klem dengan saksama mengetik sudut dan kecepatan ke udara di atas keranjang anyaman, tetapi di Apung-Apung Minor, itu hampir tidak memenuhi syarat sebagai perilaku aneh. Bagaimanapun, ini adalah kota tempat ramalan cuaca mingguan dikeluarkan dalam bentuk puisi limerick dan sistem transit publiknya melibatkan serangkaian ketapel raksasa. Sedikit permainan QBasic dengan keranjang yang sadar? Itu hanya hari Kamis biasa.

---

**Illustration:** "A slightly anxious man in a retro-futuristic office setting (glowing panels, strange wires) is looking intently at a simple wicker basket on his desk. The basket has a tiny green phosphor screen glowing with `C:\>_` and a strip of thermal paper printing `Angle: 45, Velocity: 60.` emerging from its handle. Beside the basket is a half-transparent lunchbox."