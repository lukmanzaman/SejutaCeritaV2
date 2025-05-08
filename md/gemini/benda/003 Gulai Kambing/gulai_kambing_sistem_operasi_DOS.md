# Perintah Gulai di Persimpangan Kursor Berkedip

Warung Gulai Kambing Pak Raden Progo, yang terselip di gang sempit Kota Karet yang terkenal akan kelenturan hukum fisika dan jadwal angkotnya, sedang mengalami krisis operasional. Bukan karena kehabisan daging kambing muda atau lonjakan harga bawang merah, melainkan karena sistem manajemen dapurnya, sebuah entitas digital bernama DOS-Gulai v3.11, sedang menampilkan pesan galat yang membingungkan di layar monitor CRT berwarna kuning gading yang sesekali berdesis seperti penggorengan. Pak Progo sendiri sedang menatap layar itu dengan campuran antara kepasrahan dan keinginan kuat untuk melempar CPU Komputer Kuno XT-Turbo itu ke kali terdekat yang airnya berwarna teh susu.

## Bab Satu: Krisis Kursor dan Kelaparan Pelanggan

"C:\GULAI> MASAK /P:PEDASSEDANG /Q:BANYAK" Pak Progo baru saja mengetik perintah itu dengan susah payah, menggunakan dua jari telunjuknya yang lebih terbiasa memegang pisau daging daripada keyboard QWERTY model lama yang tombolnya keras seperti batu kali. Ia menekan Enter dengan harapan samar.

Monitor berkedip sesaat, lalu menampilkan respons yang dingin dan tak berperasaan:
`BAD COMMAND OR SPICE NAME.`
`C:\GULAI>_`

Kursor persegi itu berkedip-kedip mengejek. Di belakang Pak Progo, antrean pelanggan mulai gelisah. Aroma harum rempah gulai yang biasanya memenuhi warung kini digantikan oleh bau ozon samar dari monitor tua dan desahan kolektif orang-orang lapar.

"Astaga, Naga Komodo makan ketupat!" gerutu Pak Progo, menggaruk kepalanya yang tidak gatal. "Apa lagi maunya komputer usang ini? Kemarin minta format ulang partisi C hanya karena santannya kurang kental sedikit. Sekarang bumbu apa lagi yang dia permasalahkan?"

Komputer Kuno XT-Turbo itu sendiri adalah sebuah artefak. Warisan dari paman jauh Pak Progo yang seorang insinyur eksentrik yang percaya bahwa kecerdasan buatan terbaik hanya bisa berjalan di lingkungan sistem operasi 16-bit dan ditenagai oleh semangat rempah-rempah nusantara. Di dalam casing beige-nya yang menguning, konon bukan hanya terdapat motherboard dan RAM 640 KB, tapi juga miniatur ekosistem bumbu yang rumit dan dijaga oleh driver perangkat keras bernama `BUMBU.SYS`. Floppy disk drive 5.25 inci di bagian depannya sesekali mengeluarkan suara aneh, seperti sedang mengunyah, dan terkadang, sangat terkadang, melontarkan disket yang permukaannya agak berminyak dan beraroma jintan. Fakta ini selalu membuat Pak Progo bergidik.

"Sudah coba `CHKDSK /F`?" Suara tenang namun tegas memecah kebuntuan. Bu Retno Logaritma, pensiunan guru matematika dan pelanggan setia, telah tiba. Beliau selalu datang tepat pukul 11:30, membawa buku catatan berisi algoritma dan terkadang mistar hitung.

"Sudah, Bu Retno," sahut Pak Progo lesu. "Katanya `Volume GULAI_REMPAH has no errors.` Tapi tetap saja tidak mau masak. Saya curiga dia sedang ngambek karena kemarin saya salah ketik `DEL *.REM` padahal maksud saya `DEL *.TMP`."

Bu Retno mendekat, matanya yang tajam meneliti layar. Kacamata bacanya bertengger di ujung hidung. "Coba tampilkan isi `AUTOEXEC.BAT` dan `CONFIG.SYS`. Mungkin ada *path* bumbu yang salah konfigurasi atau *driver* kemiri yang perlu di-*load high*."

Pak Progo, yang hanya mengerti `CONFIG.SYS` sebagai sesuatu yang sebaiknya jangan disentuh kecuali ingin melihat layar biru berisi tulisan putih yang lebih membingungkan dari resep rendang warisan neneknya, hanya bisa pasrah. "Monggo, Bu. Saya sudah pusing tujuh keliling Samudera Hindia."

Bu Retno duduk di kursi reyot di depan komputer, jemarinya yang keriput menari lincah di atas keyboard. `TYPE AUTOEXEC.BAT`, `TYPE CONFIG.SYS`. Layar menampilkan baris-baris kode yang bagi Pak Progo tampak seperti mantra pemanggil jin, tapi bagi Bu Retno adalah puisi logika.

"Hmm," gumam Bu Retno setelah beberapa saat. "Semuanya tampak normal. `DEVICE=C:\DOS\HIMEM.SYS`, `DEVICE=C:\GULAI\BUMBU.SYS /SANTAN=GRADE_A /KUNYIT=IMPORT`, `FILES=40`, `BUFFERS=20`... standar sekali. Coba kita lihat direktori bumbu."

Beliau mengetik `DIR C:\GULAI\BUMBU /P`. Daftar file muncul perlahan, baris per baris. `BAWANGMERAH.DAT`, `BAWANGPUTIH.EXE`, `CABE.RAW`, `JAHE.IDX`, `KEMIRI.DLL`, `KUNYIT.CFG`...

"Tunggu sebentar," kata Bu Retno, menyipitkan mata. "Di mana file untuk ketumbar?"

## Bab Dua: Pencarian Ketumbar Digital dan Analog

Pak Progo tertegun. "Ketumbar? Ya ampun, saya baru ingat! Stok ketumbar bubuk saya habis tadi pagi! Saya belum sempat beli lagi!"

"Bukan itu masalahnya, Pak," potong Bu Retno sabar. "Sistem ini tidak peduli dengan stok fisik Anda. Dia peduli dengan representasi digitalnya. Seharusnya ada file seperti `KETUMBAR.SYS` atau `CORIANDER.LIB` di sini. Tanpa itu, fungsi `MASAK` tidak akan bisa mengeksekusi parameter rempah lengkap."

"Jadi... komputernya tahu kalau saya belum beli ketumbar?" tanya Pak Progo, separuh takjub, separuh ngeri.

"Secara teknis, tidak. Tapi prosedur `MASAK` internalnya membutuhkan referensi ke semua komponen bumbu utama yang terdaftar dalam konfigurasinya. Jika file `KETUMBAR` hilang atau rusak, perintah `MASAK` gagal karena dependensinya tidak terpenuhi. Ini seperti mencoba menjalankan program FORTRAN tanpa *subroutine* yang diperlukan," jelas Bu Retno, sambil sesekali mengetuk layar monitor seolah sedang menegur murid yang bandel.

Layar masih menampilkan `BAD COMMAND OR SPICE NAME.` Kursor berkedip tanpa henti, simbol ketidakpedulian digital.

"Lalu bagaimana, Bu? Apa kita harus install ulang DOS-Gulai ini? Terakhir kali install ulang, dia minta disket *bootable* berisi ekstrak serai wangi dan doa selamat tujuh bahasa!" keluh Pak Progo.

"Jangan gegabah," kata Bu Retno. "Mungkin filenya tidak hilang, hanya... terselip. Coba kita cari di direktori lain. Atau mungkin namanya tidak standar." Beliau mulai mengetikkan perintah pencarian yang lebih canggih: `DIR C:\*TUMBAR*.* /S /A`.

Komputer Kuno XT-Turbo mengerang pelan. Hard drive berputar dengan suara seperti gerinda kopi tua. Beberapa detik kemudian, layar menampilkan:
`File Not Found`

"Aneh," gumam Bu Retno. "Sangat tidak efisien jika sistem sepenting ini tidak memiliki fail-safe untuk bumbu krusial. Coba kita periksa file `RESEP.HID`."

"File apa itu, Bu?"

"Itu file tersembunyi. Biasanya berisi konfigurasi inti atau data penting yang tidak boleh diubah sembarangan. Mungkin ada petunjuk di sana." Bu Retno mengetik `ATTRIB -H -S -R C:\GULAI\RESEP.HID`, lalu `TYPE RESEP.HID`.

Layar menampilkan serangkaian karakter aneh dan simbol-simbol, namun di antaranya terbaca beberapa baris teks:
`...`
`// Parameter Ketumbar Khusus`
`// Nama File: KTB_VAR7.SYS`
`// Sumber: Varietas Langka Dataran Tinggi Dieng`
`// Hash MD5 Aroma: e4d909c290d0fb1ca068ffaddf22cbd0`
`// Catatan: Membutuhkan input via Floppy Port A dengan protokol GULAI_SPICE_TRANSFER v1.2`
`...`

"Nah, ini dia!" seru Bu Retno. "Sistem ini tidak menggunakan file ketumbar standar. Dia membutuhkan varietas langka tertentu, dan datanya harus dimasukkan melalui floppy drive!"

Pak Progo menatap floppy drive 5.25 inci yang menganga di bawah monitor. "Floppy drive? Yang itu? Yang kadang meludahkan disket berminyak?"

"Tepat sekali," konfirmasi Bu Retno. "Dan kita butuh Ketumbar Varietas Langka dari Dataran Tinggi Dieng."

Ini adalah masalah baru. Mencari ketumbar biasa saja sudah repot di tengah jam makan siang, apalagi varietas langka dari Dieng. Pak Progo merasa pusingnya kini sudah mencapai dua belas keliling Benua Antartika.

"Tenang, Pak," kata Bu Retno, melihat keputusasaan di wajah Pak Progo. "Saya kebetulan punya sedikit. Untuk koleksi pribadi saya. Saya simpan di stoples kedap udara dengan label 'Sampel Botani #42'. Mari kita coba selamatkan warung ini."

## Bab Tiga: Operasi Diskette Berminyak dan Protokol Aroma

Bu Retno bergegas pulang ke rumahnya yang hanya beberapa gang jauhnya, meninggalkan Pak Progo untuk menenangkan pelanggan yang semakin resah dengan janji gulai terenak yang pernah mereka cicipi, jika mereka bersedia menunggu sedikit lebih lama untuk proses "kalibrasi ulang bumbu kuantum". Untungnya, reputasi gulai DOS-Gulai v3.11 cukup legendaris sehingga sebagian besar pelanggan memilih menunggu sambil bermain tebak kata atau merenungkan makna hidup di Kota Karet.

Tak lama kemudian, Bu Retno kembali membawa sebuah stoples kecil berisi biji ketumbar yang tampak sedikit lebih gelap dan beraroma lebih tajam dari biasanya, serta sebuah kotak berisi disket 5.25 inci baru yang masih terbungkus plastik.

"Ini ketumbarnya," kata Bu Retno, meletakkan stoples di meja. "Dan ini disketnya. Sekarang, bagaimana cara kita mentransfer 'data' ketumbar ini ke disket sesuai protokol GULAI_SPICE_TRANSFER v1.2?"

Mereka berdua menatap komputer, lalu stoples ketumbar, lalu disket. Protokol itu tidak dijelaskan lebih lanjut di file `RESEP.HID`.

"Mungkin... mungkin kita harus..." Pak Progo ragu-ragu. "Mungkin kita harus... menggosokkan ketumbarnya ke disket?"

Bu Retno mengangkat alis. "Secara logika, itu tidak masuk akal, Pak. Disket menyimpan data secara magnetik. Menggosokkan biji ketumbar tidak akan..." Beliau berhenti, lalu menatap floppy drive yang terkenal suka meludahkan disket berminyak. "...kecuali jika sistem ini tidak bekerja berdasarkan logika standar. Mungkin 'protokol' itu bersifat... fisiko-kimia?"

Pak Progo mengambil sejumput biji ketumbar Dieng. Aromanya menusuk hidung, kompleks dan sedikit berbau tanah basah setelah hujan. "Di file resep tadi ada 'Hash MD5 Aroma', kan Bu? Mungkin sistem membaca... aromanya?"

"Itu absurd," kata Bu Retno, tapi seulas senyum tipis muncul di bibirnya. "Tapi kita berada di Kota Karet, di depan komputer yang memasak gulai dengan DOS. Mari kita coba yang absurd."

Dengan hati-hati, Pak Progo membuka plastik disket baru. Kemudian, ia mengambil beberapa butir ketumbar Dieng dan dengan sangat perlahan, menggosokkannya pada permukaan magnetik disket yang terbuka di jendela kecilnya. Aroma ketumbar yang khas kini menempel samar pada plastik hitam disket.

"Sekarang... kita masukkan?" tanya Pak Progo, menatap Bu Retno untuk konfirmasi.

Bu Retno mengangguk. "Masukkan ke drive A:. Lalu kita coba perintah `MASAK` lagi."

Dengan tangan sedikit gemetar, Pak Progo memasukkan disket beraroma ketumbar itu ke dalam drive A:. Drive berputar dengan suara yang berbeda dari biasanya, lebih halus, hampir seperti mendengkur puas. Lampu drive menyala redup.

Pak Progo kembali ke keyboard. Jari-jarinya kini lebih mantap.
`C:\GULAI> MASAK /P:PEDASSEDANG /Q:BANYAK`
Ia menekan Enter.

Selama beberapa detik, tidak terjadi apa-apa. Hanya kursor yang berkedip. Pelanggan menahan napas. Pak Progo mulai berkeringat dingin. Bu Retno memegang tepi meja.

Lalu, layar berkedip. Pesan `BAD COMMAND OR SPICE NAME` tidak muncul. Sebaliknya, serangkaian teks baru bergulir cepat:
`INITIATING GULAI PROTOCOL V4.0...`
`READING SPICE DATA FROM A:\KTB_VAR7.SYS...`
`AROMA HASH VERIFIED: e4d909c290d0fb1ca068ffaddf22cbd0`
`KETUMBAR DIENG VARIETY ACCEPTED.`
`CALCULATING OPTIMAL SIMMERING TIME...`
`OPTIMIZING SANTAN CONSISTENCY...`
`WARNING: LOW ON BAWANG GORENG. SUGGEST REPLENISHMENT.`
`EXECUTING COMMAND: MASAK /P:PEDASSEDANG /Q:BANYAK`
`GULAI PREPARATION IN PROGRESS. ESTIMATED TIME: 45 MINUTES.`
`PLEASE WAIT...`
`C:\GULAI>_`

Dari arah dapur, terdengar suara mesin penggiling bumbu otomatis berputar, diikuti desisan lembut dari panci presto raksasa yang terhubung ke komputer via kabel serial port yang aneh. Aroma gulai yang kaya dan kompleks mulai menguar, lebih harum dari biasanya, dengan nuansa ketumbar yang lebih dalam dan memikat.

Pak Progo terduduk lemas di kursinya. "Berhasil..." bisiknya.

Bu Retno tersenyum puas. "Luar biasa. Ternyata transfer data aroma adalah hal yang nyata di dunia DOS-Gulai." Beliau mengeluarkan buku catatannya dan mulai menulis: "Protokol GSPT v1.2: Aplikasi fisik partikel botani pada media penyimpanan magnetik 5.25". Perlu penelitian lebih lanjut mengenai pengaruh kelembaban udara dan fase bulan."

## Bab Empat: Era Baru Gulai Berbasis Disket Aroma

Empat puluh lima menit kemudian, gulai kambing pesanan pertama pasca-krisis siap disajikan. Warnanya lebih keemasan, kuahnya sedikit lebih kental, dan aromanya... oh, aromanya sungguh surgawi. Pelanggan pertama yang mencicipinya terdiam sesaat, matanya melebar, lalu ia berseru, "Ini... ini bukan gulai biasa! Ini adalah simfoni rasa dalam mangkuk!"

Segera saja, warung Pak Progo kembali ramai, bahkan lebih ramai dari sebelumnya. Kabar tentang "gulai ajaib" yang dimasak oleh komputer tua dengan resep ketumbar langka menyebar secepat perintah `COPY *.*` di Kota Karet. Pak Progo, meskipun masih sedikit trauma dengan tingkah polah DOS-Gulai v3.11, kini merasa sedikit bangga. Ia bahkan mulai menyimpan stok beberapa varietas ketumbar lain, jaga-jaga jika komputernya suatu hari nanti ingin bereksperimen.

Bu Retno menjadi konsultan tidak resmi warung tersebut. Beliau membantu Pak Progo membuat katalog "disket aroma" untuk berbagai jenis bumbu opsional, seperti kapulaga India atau lada putih Muntok, masing-masing dengan Hash MD5 Aroma uniknya sendiri. Mereka bahkan menemukan cara untuk 'memformat' disket bekas dengan campuran air mawar dan cuka encer untuk menghilangkan aroma lama sebelum 'ditulisi' aroma baru.

Komputer Kuno XT-Turbo itu sendiri tampak lebih tenang setelah insiden ketumbar. Pesan galatnya menjadi lebih jarang, meskipun kadang-kadang masih menampilkan pesan aneh seperti `INSERT SANTAN DISK IN DRIVE B: AND STRIKE ANY KEY WHEN READY` atau `ERROR 0xDEADBEEF: GOAT MATRIX CORRUPTION. REBOOT UNIVERSE? (Y/N)`. Pak Progo belajar untuk mengabaikan sebagian besar pesan tersebut, kecuali jika disertai bunyi 'beep' yang sangat nyaring atau asap beraroma kayu manis dari ventilasi CPU.

Floppy drive 5.25 inci itu kini menjadi bagian penting dari ritual memasak. Pak Progo bahkan membuat rak khusus di sebelahnya untuk koleksi disket aroma, masing-masing diberi label tulisan tangan yang rapi: "Ketumbar Dieng V.L.", "Kapulaga Super", "Jintan Emas", "Pala Banda Grade AAA". Sesekali, drive itu masih meludahkan disket berminyak, tapi sekarang Pak Progo menganggapnya sebagai tanda bahwa sistem butuh 'pelumasan bumbu'.

Kehidupan di Warung Gulai Kambing Pak Raden Progo kembali normal, atau setidaknya, senormal mungkin di Kota Karet, di mana gulai kambing lezat dimasak oleh sistem operasi DOS yang berkomunikasi melalui aroma pada disket floppy. Di layar monitor kuning gading itu, kursor persegi masih berkedip di bawah prompt `C:\GULAI>_`, menunggu perintah berikutnya, sebuah entitas digital kuno yang menjaga warisan kuliner dengan caranya sendiri yang absurd dan tak terduga. Kadang, di malam hari yang sunyi, Pak Progo bersumpah mendengar suara samar dari speaker internal komputer, bukan 'beep' biasa, tapi lebih seperti gumaman puas, "Gulai... format complete... good sector..."

---
**Illustration:** "An old, beige DOS computer from the 80s sits on a wooden table in a humble Indonesian eatery kitchen. Steam smelling faintly of spices rises from its vents. On its monochrome CRT screen, the text `C:\GULAI> MASAK /P:PEDASSEDANG /Q:BANYAK` is visible above a `BAD COMMAND OR SPICE NAME` error. Next to the computer, a middle-aged Indonesian man in an apron (Pak Progo) looks utterly exasperated, scratching his head. Beside him, an elderly woman wearing glasses (Bu Retno) points logically at the screen. A small, open jar labelled 'Ketumbar Dieng Langka' sits nearby, along with a greasy 5.25-inch floppy disk lying ominously next to the disk drive."