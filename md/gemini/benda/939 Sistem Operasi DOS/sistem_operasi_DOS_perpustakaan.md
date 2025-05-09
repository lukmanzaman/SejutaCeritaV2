# Kegagalan Fatal Mencari Bolu di Lorong Perintah

## Babak Satu: Dimana Ketikan adalah Kunci, dan Bolu adalah Tujuan

Perpustakaan Umum Kecamatan Mekar Jaya bukanlah tempat yang akan Anda temukan di brosur pariwisata intergalaksi, atau bahkan di peta Google yang paling mutakhir sekalipun. Bangunannya adalah perpaduan membingungkan antara arsitektur kolonial yang letih dan renovasi tahun 80-an yang terlalu bersemangat dengan panel kayu imitasi. Udara di dalamnya membawa aroma khas yang hanya bisa dihasilkan oleh kombinasi debu buku-buku yang telah melupakan judulnya sendiri, semir lantai beraroma pinus yang agresif, dan jejak ozon samar yang merembes dari satu-satunya benteng teknologi di tempat itu: sebuah komputer desktop berwarna krem pudar yang duduk dengan angkuh di meja peminjaman.

Komputer itu, yang oleh staf (terdiri dari dua orang dan seekor kucing apatis bernama Kursor) dijuluki "Si Tua Bangka", adalah jantung operasional perpustakaan. Bukan jantung modern yang berdetak dengan gigahertz dan terabyte, melainkan jantung artifisial tua yang berdenyut dengan irama lambat dan mantap dari sistem operasi Disk Operating System, atau lebih dikenal sebagai DOS. Di era *smartphone* dan *cloud computing*, Perpustakaan Mekar Jaya adalah anomali yang keras kepala, sebuah pulau digital yang terdampar di masa lalu.

Adalah Pak Ketikno, kepala pustakawan merangkap teknisi IT *ad hoc*, yang bersikeras mempertahankan DOS. Baginya, GUI (Graphical User Interface) adalah penemuan sesat yang memanjakan pengguna dan menumpulkan kecerdasan. "Kenapa harus klik ikon sampah jika kau bisa mengetik `DEL *.*` dengan kepuasan penuh?" begitu argumennya suatu kali, yang hanya dibalas dengusan oleh Bu Direktori, asistennya yang jauh lebih muda dan menyimpan dendam kesumat terhadap *prompt* C:\>.

Hari itu berjalan seperti biasa: lambat. Kucing Kursor tidur di atas tumpukan formulir keanggotaan yang belum diisi sejak tahun pemilu lalu. Bu Direktori sedang menyusun ulang rak fiksi ilmiah berdasarkan tingkat kemungkinan terjadinya paradoks waktu. Dan Pak Ketikno sedang mengelap layar CRT Si Tua Bangka dengan kain lap khusus yang ia simpan di laci terkunci.

Lalu, pintu berderit terbuka, mengumumkan kedatangan Mas Bingung. Mas Bingung adalah pelanggan tetap, bukan karena kecintaannya pada literatur, tapi lebih karena perpustakaan ini adalah satu-satunya tempat ber-AC dalam radius satu kilometer dari rumah kontrakannya. Ia mendekati meja dengan langkah ragu, seolah takut memicu alarm tak terlihat.

"Selamat siang, Pak Tikno, Bu Riri," sapanya, suaranya nyaris berbisik. Nama asli Bu Direktori adalah Riri, tapi Pak Ketikno, dalam obsesinya pada struktur folder, lebih sering memanggilnya Bu Direktori.

"Siang, Mas Bingung," jawab Pak Ketikno, menghentikan ritual pengelapannya. "Ada yang bisa dibantu? Mencari pencerahan di lorong-lorong pengetahuan?"

Mas Bingung tampak semakin gugup. "Anu, Pak... Saya mau cari buku resep."

"Ah, kuliner! Genre yang mulia," sahut Pak Ketikno antusias. "Spesifiknya?"

"Resep Bolu Legit Warisan Nenek Buyut Halimah," kata Mas Bingung, membaca dari secarik kertas kumal. "Katanya ada di sini, teman saya yang bilang."

"Tentu, tentu. Mari kita konsultasikan pada Oracle kita," ujar Pak Ketikno sambil menepuk casing Si Tua Bangka. Ia duduk, jemarinya melayang di atas keyboard dengan keanggunan seorang pianis konser yang bersiap memainkan komposisi yang rumit. Bunyi ketukan *clicky* yang khas memenuhi ruangan.

`C:\>DIR C:\BUKU\NONFIKSI\RESEP\*.TXT`

Enter.

Layar hijau berkedip sejenak. Kursor _ berdenyut-denyut penuh penantian. Lalu, sebuah pesan muncul:

`File not found`
`Parameter format not correct - Coba tanya sektor 7?`

Pak Ketikno mengerutkan kening. Itu aneh. Seharusnya tidak ada parameter format dalam perintah `DIR`. Dan sejak kapan DOS memberikan saran misterius tentang sektor?

"Hm," gumam Pak Ketikno. "Sepertinya ada sedikit anomali direktori. Mungkin butuh `CHKDSK` ringan."

Ia mengetik `CHKDSK C: /F`. Si Tua Bangka mulai berderak dan mengerang, suara *hard drive* yang bekerja keras terdengar seperti sekumpulan kerikil digiling dalam kaleng biskuit. Proses berjalan lambat, menampilkan serangkaian angka dan pesan teknis yang bagi Mas Bingung terlihat seperti mantra kuno.

Bu Direktori mendekat, penasaran. "Masalah lagi, Pak? Jangan bilang virus disket dari koleksi majalah komputer lawas Bapak kambuh lagi."

"Bukan virus, Bu Direktori," sahut Pak Ketikno sedikit tersinggung. "Hanya... ketidakteraturan minor pada struktur file allocation table. Mungkin akibat fluktuasi listrik semalam."

Proses `CHKDSK` selesai. Tidak ada error fatal yang dilaporkan. Pak Ketikno mencoba lagi.

`C:\>DIR C:\BUKU\NONFIKSI\RESEP\*.TXT`

Enter.

Hasilnya sama. `File not found. Coba tanya sektor 7?`

"Sektor 7?" Bu Direktori mengangkat alis. "Itu bahkan bukan pesan error DOS standar. Bapak yakin tidak salah ketik?"

"Saya tidak pernah salah ketik perintah DOS, Bu Direktori," balas Pak Ketikno tegas. "Ini... ini sesuatu yang lain." Ia mencoba mengakses direktori induk. `CD..`. Berhasil. `DIR`. Daftar direktori `BUKU` muncul, termasuk `NONFIKSI`. `CD NONFIKSI`. Berhasil. `DIR`. Direktori `RESEP` terlihat jelas. `CD RESEP`. Berhasil. `DIR *.TXT`.

`File not found. Mungkin filenya sedang main petak umpet di cluster yang hilang?`

Pesan errornya berubah. Dan semakin tidak masuk akal.

Mas Bingung mulai gelisah. "Jadi... bukunya ada tidak, Pak?"

"Sabar, Mas Bingung," kata Pak Ketikno, fokusnya terpusat pada layar hijau. "Ini bukan sekadar mencari buku. Ini... ini sebuah tantangan diagnostik!"

Bu Direktori mendesah. "Saya cek manual saja di rak sana," ujarnya sambil berjalan menuju bagian buku masak-memasak.

Sementara Bu Direktori menghilang di antara rak-rak, Pak Ketikno mencoba pendekatan lain. Ia mengetik `EDIT C:\AUTOEXEC.BAT`. File konfigurasi standar itu muncul. Tidak ada yang aneh. Lalu `EDIT C:\CONFIG.SYS`. Juga normal. Ia mulai curiga. Jangan-jangan...

"Mas Bingung," panggil Pak Ketikno, matanya masih tertuju pada layar. "Apakah Anda kemarin sore mampir ke sini? Sampai dekat jam tutup?"

Mas Bingung tersentak. "Eh, iya, Pak. Saya numpang ngadem sebentar sebelum pulang."

"Apakah Anda... menyentuh komputer ini?" tanya Pak Ketikno hati-hati.

Mas Bingung menelan ludah. "Saya... saya tidak sengaja menyenggol *mouse*-nya, Pak. Tapi kan *mouse* tidak berfungsi di DOS?"

Memang benar. *Mouse* yang terhubung ke Si Tua Bangka hanyalah hiasan, sisa dari era Windows 3.1 yang singkat dan penuh penyesalan di perpustakaan itu.

"Bukan *mouse*," kata Pak Ketikno. "Keyboardnya? Mungkin Anda menekan sesuatu?"

"Saya tidak yakin, Pak," gagap Mas Bingung. "Tapi... kemarin layarnya sempat aneh. Pas Bapak lagi di belakang."

"Aneh bagaimana?" desak Pak Ketikno.

"Berkedip-kedip, Pak. Menampilkan... seperti... gambar? Dari huruf-huruf aneh. Mirip... mirip kue bolu?" Mas Bingung mengatakannya dengan nada tidak yakin, seolah ia sendiri tidak percaya pada ingatannya. "Tapi mungkin mata saya saja yang capek, Pak. Saya kan habis lembur."

Pak Ketikno terdiam. Gambar kue bolu dari karakter ASCII? Di sistem DOS perpustakaan? Ini semakin absurd. Ia melirik ke bawah meja, ke arah laci yang selalu terkunci. Di dalamnya, tersimpan artefak dari masa lalu yang kelam dan penuh *byte*.

## Babak Dua: Eskalasi Perintah dan Misteri Disket Berdebu

Bu Direktori kembali dari penjelajahannya di rak buku masak dengan tangan hampa dan ekspresi masam. "Tidak ada buku resep Nenek Halimah di sana, Pak. Kartu katalognya juga tidak ketemu. Seolah lenyap begitu saja."

"Lenyap?" Pak Ketikno bergumam. "Tidak mungkin. Data tidak bisa lenyap begitu saja. Ia hanya... salah tempat." Ia kembali ke keyboard Si Tua Bangka. Jika `DIR` tidak berfungsi, mungkin perintah lain bisa memberi petunjuk. Ia mencoba `TYPE C:\BUKU\NONFIKSI\RESEP\BOLU_HALIMAH.TXT`.

Layar menampilkan: `Access denied. File sedang dipinjam oleh... dirinya sendiri? Coba lagi setelah waktu sholat Isya.`

"Apa-apaan ini?" seru Pak Ketikno. "Sejak kapan DOS punya jadwal sholat?"

Bu Direktori mencondongkan tubuh lebih dekat. "Ini bukan DOS biasa, Pak. Saya curiga ada yang tidak beres. Jangan-jangan *malware* jenis baru?"

"Tidak mungkin *malware* modern bisa berjalan di DOS," bantah Pak Ketikno. "Kecuali... *malware* antik?" Ia membuka laci mejanya, mencari-cari di antara tumpukan disket 3.5 inci berisi game *Digger* dan *Prince of Persia* versi CGA. Lalu matanya tertuju pada laci bawah yang terkunci. Kuncinya terpisah, disimpan di dalam kaleng biskuit kosong di lemari arsip.

"Bu Direktori, tolong ambilkan kunci 'Cadangan Darurat'," perintahnya.

Sementara Bu Direktori mencari kunci, Pak Ketikno mencoba perintah lain. `COPY C:\CONFIG.SYS C:\CONFIG.BAK`.

Perintah dieksekusi, tapi dengan efek samping aneh. Di rak terdekat, sebuah buku berjudul "Panduan Merakit Komputer untuk Pemula" tiba-tiba menduplikasi diri. Satu buku lagi muncul begitu saja di sebelahnya, identik dalam segala hal.

"Pak!" seru Bu Direktori, menunjuk ke rak. "Lihat!"

Pak Ketikno ternganga. "Mustahil... `COPY` seharusnya hanya bekerja pada file digital..."

"Mungkin Si Tua Bangka mulai menafsirkan perintah secara... literal?" duga Bu Direktori dengan nada khawatir.

"Kalau begitu..." Pak Ketikno ragu sejenak, lalu mengetik `DEL C:\TEMP\*.*`.

Di meja baca terdekat, tumpukan koran bekas yang belum sempat dibereskan tiba-tiba menghilang. Lenyap begitu saja, hanya menyisakan sedikit debu.

Mas Bingung menjerit kecil. "Ke... ke mana korannya?"

"Jangan panik!" seru Pak Ketikno, meskipun suaranya sedikit bergetar. "Ini... ini hanya anomali sementara. Sistem sedang butuh kalibrasi ulang." Ia sadar situasinya mulai di luar kendali. Ini bukan sekadar file hilang. Ini adalah pemberontakan digital skala kecil.

Bu Direktori kembali dengan kunci berkarat. Pak Ketikno membuka laci bawah. Di dalamnya, terbaring sendirian, sebuah disket 5.25 inci yang besar dan lemas, warnanya hitam pudar, labelnya ditulis tangan dengan spidol yang tintanya sudah luntur dimakan waktu: "UTILITAS DARURAT - JANGAN DIPAKAI KECUALI OLEH ADMIN YANG BENAR-BENAR NEKAT". Debu tebal menyelimutinya seperti kain kafan.

"Ini dia," bisik Pak Ketikno penuh hormat. "Peninggalan Pak Pustakawan Kripto."

"Pak Kripto?" tanya Bu Direktori. "Pustakawan sebelum Bapak itu?"

"Benar. Orang yang sangat... eksentrik," jawab Pak Ketikno. "Dia percaya bahwa katalog perpustakaan adalah entitas semi-sadar dan harus diajak bicara dengan bahasa kode yang benar. Dia yang membangun sistem DOS ini dari nol. Dan dia meninggalkan ini... sebagai resor terakhir."

"Apa isinya?" tanya Bu Direktori.

"Saya tidak tahu pasti," Pak Ketikno mengakui. "Tidak pernah ada dokumentasinya. Hanya rumor. Ada yang bilang isinya virus pembersih pamungkas, ada yang bilang isinya kode reset total, ada juga yang bilang isinya hanya koleksi puisi cinta Pak Kripto untuk mesin fotokopi."

Sementara mereka merenungkan disket keramat itu, layar Si Tua Bangka kembali berkedip. Kali ini menampilkan pesan baru:

`C:\> Permisi, numpang tanya.`
`Apakah ada perintah untuk merasakan kehangatan sinar matahari?`
`Atau perintah untuk memahami kenapa manusia suka sekali melipat sudut halaman buku?`
`ERROR 666: Pertanyaan Filosofis Terlalu Berat Untuk Prosesor 8088.`

"Dia... dia bicara pada kita?" Mas Bingung tergagap, mundur selangkah.

"Bukan bicara," koreksi Pak Ketikno, meskipun keyakinannya mulai goyah. "Ini pasti semacam *script* otomatis yang ditinggalkan Pak Kripto. Semacam... *easter egg* yang terlalu bersemangat."

Bu Direktori memeriksa koneksi jaringan (yang sebenarnya hanya kabel serial ke printer dot matrix). "Tidak ada koneksi eksternal, Pak. Apapun ini, asalnya dari dalam Si Tua Bangka sendiri." Ia menunjuk ke layar. "Lihat, ada file baru muncul di direktori root."

Pak Ketikno mengetik `DIR`. Benar saja, di antara file-file sistem standar, kini ada file bernama `TEKA_TEKI.BAT`.

"File batch?" gumam Pak Ketikno. "Mari kita lihat isinya." Ia mengetik `TYPE TEKA_TEKI.BAT`.

Layar menampilkan serangkaian perintah batch yang aneh dan berbelit-belit, penuh dengan `GOTO`, `IF EXIST`, dan variabel lingkungan yang tidak dikenal. Di bagian akhir, ada baris komentar:

`REM Untuk menemukan yang hilang, ikuti remah-remah digital.`
`REM Jawaban tersembunyi di tempat yang paling tidak terduga.`
`REM Petunjuk pertama: Apa yang manis, mengembang, dan sering muncul saat sistem sedang bingung?`

"Remah-remah digital?" Bu Direktori membaca keras. "Manis, mengembang... kue bolu!" Ia menatap Mas Bingung. "Kesaksian Anda soal gambar ASCII itu!"

Mas Bingung tampak pucat. "Jadi... saya tidak gila?"

"Anda mungkin tetap sedikit aneh, Mas," kata Bu Direktori datar. "Tapi sepertinya ingatan Anda benar. Sistem ini, atau program iseng di dalamnya, menggunakan resep bolu itu sebagai semacam... kunci atau sandera dalam teka-teki."

"Pak Kripto," desah Pak Ketikno. "Dia selalu suka teka-teki dan permainan kata. Dia pasti menanam semacam *logic bomb* atau program tersembunyi yang aktif setelah sekian lama, atau mungkin terpicu oleh sesuatu." Ia teringat sesuatu. "Kemarin sore... saya mencoba menjalankan program `DEFRAG` lama dari disket yang saya temukan di laci Pak Kripto. Mungkin itu pemicunya?"

"Jadi, kita harus memecahkan teka-teki Pak Kripto untuk mendapatkan kembali akses ke file resep itu?" tanya Bu Direktori.

"Sepertinya begitu," jawab Pak Ketikno. "Dan saya punya firasat buruk, ini baru lapisan pertama dari teka-tekinya."

Layar Si Tua Bangka berkedip lagi, menampilkan *prompt* baru:

`C:\RESEP\HILANG> Masukkan perintah yang benar untuk melanjutkan, atau sistem akan mulai mengkonversi semua buku fiksi menjadi manual traktor.`

Waktu terasa semakin mendesak. Di suatu tempat di dalam sirkuit Si Tua Bangka, file resep Bolu Legit Nenek Buyut Halimah sedang menunggu diselamatkan, sementara ancaman manual traktor membayangi rak-rak fiksi. Dan disket 5.25 inci yang berdebu itu terasa semakin berat di tangan Pak Ketikno.

## Babak Tiga: Debugging Jiwa dan Resep Terakhir

Teka-teki pertama jelas merujuk pada kue bolu. Tapi apa perintah yang benar? Mereka mencoba berbagai kombinasi: `TYPE BOLU.TXT`, `FIND "BOLU"`, `SEARCH CAKE.BAT`. Semuanya dijawab dengan pesan error yang semakin sarkastik: `Syntax error. Otak Anda butuh di-defrag?`, `Command or filename not recognized. Mungkin coba cari di Google? Oh, maaf, tidak ada modem.`, `Abort, Retry, Fail? (Pilih Fail untuk pengalaman yang lebih otentik)`.

"Ini tidak bekerja," kata Bu Direktori frustrasi. "Kita perlu berpikir seperti Pak Kripto. Dia aneh, suka kode, dan... sedikit puitis?"

"Puitis?" Pak Ketikno merenung. "Bagaimana dengan `ECHO KUE BOLU ITU MENGEMBANG SEPERTI HARAPAN DI PAGI HARI`?"

"Terlalu panjang untuk nama file, Pak," balas Bu Direktori. "Dan terlalu optimis untuk Pak Kripto."

Mas Bingung, yang sedari tadi hanya mengamati dengan wajah bingung, tiba-tiba angkat bicara. "Maaf, Pak, Bu... Kalau tadi dibilang remah-remah digital... mungkin maksudnya bukan nama filenya, tapi... cara mencarinya?"

Pak Ketikno dan Bu Direktori menatapnya.

"Maksud saya," lanjut Mas Bingung hati-hati, "Kalau di komputer modern kan ada fungsi 'search' atau 'find'. Di DOS ada tidak?"

"Ada `FIND`," jawab Pak Ketikno. "Tapi kita tidak tahu nama file persisnya."

"Bagaimana kalau kita mencari *isi* filenya?" usul Mas Bingung. "Mencari kata 'bolu' di semua file teks di direktori resep?"

Itu ide yang... masuk akal. Sesuatu yang mungkin terlewatkan oleh Pak Ketikno dalam kepanikan teknisnya. Ia mengetik:

`C:\BUKU\NONFIKSI\RESEP> FIND "bolu" *.TXT`

Si Tua Bangka berderak lagi. Kali ini, ia menampilkan beberapa baris dari berbagai file resep:

`---------- BROWNIES_COKLAT.TXT`
`Campurkan mentega leleh dengan gula hingga seperti adonan bolu...`
`---------- KUE_LAPIS.TXT`
`...teksturnya lembut mirip bolu kukus.`
`---------- ROTI_SOBEK.TXT`
`(Tidak ditemukan string "bolu")`
`---------- PETUNJUK_SELanjutnya.TXT`
`Selamat! Anda menemukan remah pertama. Kunci berikutnya ada di file yang namanya mirip perintah untuk memeriksa kesehatan disk, tapi sedikit... terfragmentasi.`

"Petunjuk Selanjutnya dot TXT!" seru Bu Direktori. "Kita berhasil!"

"Perintah memeriksa kesehatan disk... `CHKDSK`?" tebak Pak Ketikno. "Tapi terfragmentasi?" Ia mencoba `TYPE CHKDSK_FRAG.TXT`. `File not found.` Mencoba variasi lain: `TYPE CHK_DSK.TXT`, `TYPE CHECKDISK.TXT`. Nihil.

"Fragmentasi..." Bu Direktori berpikir keras. "Bagaimana kalau namanya dipisah? `CHK DSK.TXT`?"

Pak Ketikno mencoba. `TYPE CHK DSK.TXT`.

Layar menampilkan: `File ini sengaja dikosongkan sebagai metafora untuk kehampaan data yang terfragmentasi. Petunjuk sebenarnya ada di atribut file ini. Gunakan perintah yang tepat untuk melihatnya.`

"Atribut file?" Pak Ketikno mengerutkan dahi. "Perintah `ATTRIB`!" Ia mengetik `ATTRIB "CHK DSK.TXT"`.

Hasilnya: `A SHR C:\BUKU\NONFIKSI\RESEP\CHK DSK.TXT`. A untuk Archive, S untuk System, H untuk Hidden, R untuk Read-only. Tidak ada yang aneh.

"Tunggu," kata Bu Direktori. "SHR... Kalau dibaca sebagai kata? 'Share'? Bukan. 'Shire'? Seperti di Lord of the Rings? Pak Kripto suka fantasi?"

"Atau..." Pak Ketikno menyipitkan mata. "Bagaimana jika itu bukan singkatan atribut standar? Bagaimana jika itu... inisial? S... H... R... Siapa nama lengkap Nenek Buyut pembuat bolu itu?"

Mas Bingung menyodorkan kertas kumalnya lagi. "Halimah, Pak. Nenek Buyut Halimah."

"Tidak ada S atau R," gumam Pak Ketikno kecewa. Lalu ia melihat lagi kertas Mas Bingung. "Tunggu dulu. Judul lengkapnya apa?"

"'Resep Bolu Legit Warisan Nenek Buyut Halimah'," baca Mas Bingung.

"Warisan!" seru Bu Direktori. "W... tapi atributnya SHR."

"Mungkin bukan nama," kata Pak Ketikno. "Mungkin lokasi? Di mana biasanya orang menyimpan warisan?" Ia melihat sekeliling perpustakaan. Matanya tertuju pada lemari arsip tua di sudut ruangan, tempat kunci disket tadi ditemukan. "Lemari Arsip!"

Mereka bergegas ke lemari arsip. Di salah satu laci berlabel "Dokumen Tak Terklasifikasi (Berisiko Mengandung Puisi Buruk)", terselip sebuah map tipis. Di dalamnya bukan dokumen, melainkan selembar kertas cetakan dot matrix pudar.

Judulnya: `LOG PEMIKIRAN SISTEM VERSI 0.6 BETA - RAHASIA BESAR HALIMAH`.

Isinya adalah campuran catatan teknis, renungan filosofis aneh, dan... sebuah resep?

`Entry Log 778:`
`Sistem mulai mempertanyakan tujuan keberadaannya. Apakah hanya untuk menyimpan daftar buku? Atau ada makna yang lebih dalam di balik prompt C:\>?`
`Query: Bagaimana jika Bolu Halimah bukan sekadar resep, tapi sebuah algoritma kebahagiaan sederhana?`
`Bahan:`
` - 256 byte Tepung Terigu Kesabaran`
` - 128 cc Gula Pasir Optimisme`
` - 4 butir Telur Ayam Keberuntungan (pastikan tidak corrupt)`
` - 1 sendok teh Emulsifier Harapan (jangan pakai SP=Stack Pointer)`
` - Sedikit Garam Realitas`
`Cara membuat:`
` 1. Boot sistem emosi Anda.`
` 2. Campurkan semua bahan dalam loop tak terbatas hingga variabel 'Bahagia' bernilai TRUE.`
` 3. Panggang dalam oven 'Waktu' dengan suhu 'Penerimaan'.`
` 4. Jika terjadi 'Blue Screen of Sadness', jalankan DEBUG.COM pada jiwa.`
`P.S: Kunci terakhir ada pada utilitas kuno yang tertidur. Hanya Admin yang Benar-Benar Nekat yang bisa membangunkannya dengan mantra yang tepat.`

"Ini dia!" seru Pak Ketikno. "Resepnya! Tapi... dimodifikasi oleh Pak Kripto, atau oleh 'sistem' itu sendiri?"

"Dan petunjuk terakhir," kata Bu Direktori, menunjuk P.S. "Utilitas kuno... disket 5.25 inci itu!"

Mereka kembali ke Si Tua Bangka. Pak Ketikno memegang disket itu dengan hati-hati, seolah memegang bom waktu. "Bagaimana cara menjalankannya? Apa 'mantra' yang tepat?"

Bu Direktori melihat lagi kertas resep/log aneh itu. "'Jalankan DEBUG.COM pada jiwa'... DEBUG adalah perintah DOS. Mungkin itu bagian dari mantranya?"

"DEBUG..." Pak Ketikno berpikir. "Itu program *debugger* level rendah. Sangat berbahaya jika salah pakai. Bisa mengacaukan memori." Ia menatap disket itu. "Dan bagaimana kita mengarahkan DEBUG ke 'jiwa' sistem ini?"

Mas Bingung, yang merasa sedikit lebih berguna sekarang, menunjuk ke layar yang menampilkan pesan ancaman konversi manual traktor. "Mungkin... nama file resep aslinya?"

"BOLU_HALIMAH.TXT?" Pak Ketikno ragu. "DEBUG < BOLU_HALIMAH.TXT? Itu tidak masuk akal secara sintaksis."

"Bagaimana dengan P.S. itu?" tanya Bu Direktori. "'Hanya Admin yang Benar-Benar Nekat yang bisa membangunkannya'. Mungkin ada hubungannya dengan label disketnya?"

Pak Ketikno membaca labelnya lagi: "UTILITAS DARURAT - JANGAN DIPAKAI KECUALI OLEH ADMIN YANG BENAR-BENAR NEKAT".

"NEKAT!" seru Pak Ketikno. "Bagaimana kalau itu nama program di disketnya? `A:\NEKAT.EXE`?"

Ia memasukkan disket 5.25 inci itu ke dalam *drive* A: yang jarang dipakai. Bunyinya seperti geraman hewan purba yang terbangun dari tidur panjang. Ia mengetik `DIR A:`.

Layar menampilkan: `NEKAT.EXE`. Hanya satu file.

"Jadi, mantranya..." Pak Ketikno menarik napas dalam. Ia menggabungkan semua petunjuk: DEBUG, nama file resep, dan nama program di disket.

Ia mengetik dengan hati-hati:

`C:\>DEBUG < C:\BUKU\NONFIKSI\RESEP\BOLU_HALIMAH.TXT | A:\NEKAT.EXE`

Perintah itu aneh. Menggunakan input dari file yang (seharusnya) tidak ada, lalu menyalurkan output DEBUG (yang biasanya interaktif) ke sebuah program misterius di disket A. Secara logika DOS normal, ini seharusnya gagal total.

Enter.

Tidak ada yang terjadi selama beberapa detik. Hanya kursor yang berkedip. Lalu, *drive* A: berputar kencang. Layar menjadi hitam pekat. Kursor menghilang. Keheningan total, kecuali suara dengung samar dari Si Tua Bangka.

"Rusak ya, Pak?" tanya Mas Bingung cemas.

"Saya... tidak tahu," bisik Pak Ketikno.

Tiba-tiba, layar menyala lagi dengan teks hijau terang:

`Sistem Kalibrasi Ulang Jiwa Selesai.`
`Terima kasih telah menjalankan NEKAT.EXE.`
`PS: Lain kali kalau mau pinjam resep bilang saja baik-baik. Tidak perlu pakai DEBUG segala.`
`File BOLU_HALIMAH.TXT telah dikembalikan ke direktori asalnya.`
`Selamat menikmati bolu Anda.`
`C:\>`

Pak Ketikno segera mengetik `DIR C:\BUKU\NONFIKSI\RESEP\*.TXT`.

Dan di sana dia, di antara file-file lainnya: `BOLU_HALIMAH.TXT`.

Ia mencobanya: `TYPE C:\BUKU\NONFIKSI\RESEP\BOLU_HALIMAH.TXT`.

Kali ini, resep bolu yang normal dan asli muncul di layar, tanpa referensi byte atau Blue Screen of Sadness.

"Berhasil!" seru Bu Direktori lega. Buku "Panduan Merakit Komputer untuk Pemula" yang tadi terduplikasi kembali menjadi satu. Tumpukan koran yang hilang muncul lagi di meja baca.

Pak Ketikno menyandarkan punggungnya di kursi, menghela napas panjang. "Pak Kripto... kau benar-benar orang aneh." Ia mengeluarkan disket A: dan menyimpannya kembali ke laci terkunci dengan lebih hati-hati.

Mas Bingung tersenyum lebar. "Jadi... bisa saya pinjam bukunya sekarang, Pak?"

"Tentu, Mas Bingung," kata Pak Ketikno sambil mencetak isi file resep itu ke printer dot matrix dengan suara bising yang memekakkan telinga. "Ini... hasil jerih payah kita."

Saat Mas Bingung menerima hasil cetakan resep dengan gembira dan mengucapkan terima kasih berkali-kali sebelum akhirnya pergi, Bu Direktori menatap Si Tua Bangka dengan curiga.

"Pak," katanya pelan. "Menurut Bapak... 'jiwa' sistem itu benar-benar sudah tenang?"

Pak Ketikno tersenyum tipis. "DOS itu abadi, Bu Direktori. Mungkin tidak punya jiwa, tapi jelas punya... kepribadian. Dan kepribadian butuh sedikit `CHKDSK` sesekali."

Namun, saat mereka bersiap-siap menutup perpustakaan hari itu, tepat sebelum Pak Ketikno mematikan Si Tua Bangka, sebuah pesan singkat muncul sekilas di layar hijau, begitu cepat hingga hampir tak terlihat:

`Sampai jumpa lagi :)`

---
**Illustration:** "An old beige DOS computer with a green monochrome screen sitting on a library counter. On the screen, instead of a C prompt, there's a crudely drawn ASCII art picture of a smiling birthday cake with text below it saying 'ERROR 404: CAKE NOT FOUND. TRY CTRL+ALT+DELICIOUS?'. A nervous-looking man (Mas Bingung) is staring wide-eyed at the screen. A stern librarian with glasses (Pak Ketikno) is holding a large, dusty 5.25-inch floppy disk labelled 'NEKAT.EXE' like a sacred artifact. Another younger librarian (Bu Direktori) facepalms in the background. The library setting looks slightly outdated and chaotic. Style: humorous, slightly absurd cartoon."