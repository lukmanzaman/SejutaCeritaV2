# Ode Mesin Kopi Berbasis Perintah Teks

Di kota Neo-Klaten, sebuah metropolis yang terkenal karena trotoarnya yang selalu miring 3 derajat ke kiri dan populasi burung dara yang fasih berdebat tentang filsafat Stoikisme, berdirilah markas besar Perusahaan Pelestari Format Floppy Disk Internasional (PPFDI). Gedung ini, sebuah keajaiban arsitektur pasca-brutalisme yang terlihat seperti tumpukan kaset VHS raksasa, adalah tempat berkumpulnya para pemikir terdepan dalam bidang pelestarian data usang. Di jantung gedung inilah terletak sebuah ruang istirahat yang menjadi pusat cerita kita, sebuah ruangan yang lantainya dilapisi karpet bermotif *error message* Windows 95 dan udaranya selalu beraroma samar ozon dan kopi basi. Ruang ini adalah medan pertempuran sehari-hari bagi Parto Kliwonder, seorang Teknisi Pemeliharaan Disk Optik Tingkat III, dalam usahanya mendapatkan secangkir kopi dari artefak paling berharga di ruangan itu: sebuah komputer beige uzur yang menjalankan sistem operasi DOS 6.22 dan berfungsi ganda sebagai mesin pembuat kopi.

## ## Babak Pertama: Dialektika Direktori Kopi

Parto Kliwonder mendekati Sang Komputer Tua dengan kekhidmatan seorang peziarah. Monitor CRT berdengung lembut, menampilkan kedipan kursor hijau yang menggoda di sebelah `C:\>`. Di sebelahnya, sebuah *dispenser* kopi model tahun 1988 terhubung melalui serangkaian kabel paralel yang tampak mencurigakan. Untuk mendapatkan kopi, seseorang tidak menekan tombol. Oh, tidak. Itu terlalu mudah, terlalu *user-friendly*. Di PPFDI, efisiensi dikorbankan di altar nostalgia teknologi. Seseorang harus mengetikkan perintah DOS yang benar.

"Selamat pagi, wahai Oracle Disk," gumam Parto, jemarinya melayang di atas keyboard mekanik yang tombolnya sudah menguning seperti gigi perokok berat. Bunyi klik-klak yang dihasilkannya menggema di ruangan yang hening.

"Perintah apa hari ini, Kawan?" tanyanya pada diri sendiri, meskipun ia separuh berharap komputer itu akan menjawab. Ia tahu, secara rasional, bahwa itu tidak mungkin. Tapi harapan, seperti bug Y2K, sulit diberantas sepenuhnya.

Ia memulai dengan klasik: `DIR *.COF`

Komputer berderak sejenak, *floppy drive* 5.25 inci mengeluarkan suara seperti hamster yang tersedak kerupuk. Layar menampilkan:

```
Volume in drive C has no label
Volume Serial Number is 1988-B0BA

Directory of C:\KOPI

KOPI_HITAM   BAT      128  01-01-80  12:01a
KOPI_SUSU    BAT       96  03-15-92  11:30p
KOPI_LUWAK   BAT    15360  04-01-95  08:00a  <-- File ini korup, jangan dijalankan! Menurut Memo Internal #4815162342
GULA         TXT        2  11-11-99  11:11a
        4 file(s)      15586 bytes
                 1024 bytes free
```

"Ah, seperti biasa," desah Parto. Ia sudah mencoba `KOPI_HITAM.BAT` kemarin (hasilnya: air panas berwarna coklat muda dengan rasa logam samar) dan `KOPI_SUSU.BAT` (hasilnya: air panas dengan bubuk putih misterius yang tidak larut). `KOPI_LUWAK.BAT` adalah legenda urban di PPFDI; konon hanya bisa dijalankan saat bulan purnama tepat di atas gedung pusat data dan memerlukan kata sandi yang hanya diketahui oleh pendiri perusahaan yang telah lama menghilang saat mencoba memformat ulang alam semesta menggunakan `DEBUG.EXE`.

Perhatiannya tertuju pada `1024 bytes free`. "Hanya satu kilobyte tersisa?" gumamnya. "Ini tidak masuk akal. Seharusnya cukup untuk membuat *batch file* kopi yang sempurna!"

Ia memutuskan untuk mencoba membuat *script* kopinya sendiri. `EDIT KOPI_SEMPURNA.BAT`

Layar biru editor teks DOS muncul. Parto mulai mengetik dengan penuh semangat.

```dos
@ECHO OFF
CLS
ECHO Memulai Proses Kopi Kliwonder V.1.0...
REM Periksa persediaan biji kopi virtual
IF NOT EXIST C:\BIJI\ARABICA.DAT GOTO ERROR_BIJI
ECHO Menggiling Biji Kopi Virtual...
MEM /C /P > C:\TEMP\GRIND.TMP
REM Seduh dengan air panas digital
TYPE C:\AIR\PANAS.BIN >> C:\KOPI\HASIL.TMP
ECHO Menambahkan sejumput optimisme...
COPY C:\FILSAFAT\STOIK.TXT + C:\KOPI\HASIL.TMP C:\KOPI\FINAL.CUP /B
ECHO Kopi Hampir Siap! Harap bersabar...
TREE C:\ /F | FIND "KEBAHAGIAAN"
IF ERRORLEVEL 1 GOTO KURANG_BAHAGIA
GOTO SELESAI

:ERROR_BIJI
ECHO ERROR: Biji Kopi Virtual Tidak Ditemukan! Coba tanam pohon kopi di direktori C:\BIJI\.
GOTO END

:KURANG_BAHAGIA
ECHO PERINGATAN: Tingkat Kebahagiaan Sistem Rendah. Kopi mungkin terasa sedikit getir.
PAUSE > NUL

:SELESAI
ECHO Kopi Kliwonder Anda Siap! Tekan sembarang tombol untuk mengeluarkan...
PAUSE > NUL
REM Perintah rahasia untuk dispenser kopi model 1988
DEBUG < C:\DRIVERS\KOPI_MAKER.SCR
ECHO Proses Selesai. Semoga harimu menyenangkan (atau setidaknya tidak error).

:END
```

Ia menatap karyanya dengan bangga. Ini adalah mahakarya logika *batch scripting*, sebuah simfoni perintah DOS yang dirancang untuk menghasilkan kopi transendental. Ia menekan `Alt+F`, lalu `X` untuk menyimpan dan keluar.

`C:\>KOPI_SEMPURNA.BAT`

Enter.

Layar berkedip. Komputer mengeluarkan serangkaian bunyi bip yang tidak harmonis. Lalu muncul pesan:

`Bad command or file name... tapi apakah itu benar-benar sebuah kesalahan?`

Parto membeku. Pesan error standar seharusnya hanya `Bad command or file name`. Tambahan filosofis itu baru. Apakah komputernya... berefleksi?

## ## Babak Kedua: Algoritma Kafein dan Kecoa Digital

Pintu ruang istirahat mendesis terbuka, dan masuklah Bu Retno Logaritma, Kepala Pemeliharaan Ruang Istirahat dan Distribusi Kudapan Kuantum. Ia membawa *clipboard* digital yang menampilkan grafik fluktuasi konsumsi biskuit jahe tiga dimensi.

"Parto Kliwonder," sapanya, suaranya datar seperti pembacaan *file* konfigurasi. "Algoritma pemantauan saya mendeteksi upaya pembuatan *batch file* kopi non-standar ke-17 Anda minggu ini. Probabilitas keberhasilan: 0.037%. Probabilitas memicu *blue screen of death* pada dispenser: 12.88%. Mohon kembali ke protokol standar `KOPI_HITAM.BAT` atau `KOPI_SUSU.BAT`."

"Tapi Bu Retno," protes Parto, "Saya hampir berhasil! Komputer ini baru saja memberi saya petunjuk filosofis!"

Bu Retno mengangkat alisnya 0.5 sentimeter, sebuah ekspresi emosi yang liar menurut standarnya. "Parto, sistem ini adalah DOS 6.22. Tingkat kesadarannya setara dengan batu bata. Pesan 'error' yang Anda lihat kemungkinan besar adalah hasil dari *byte* yang tersesat di sektor 42 dari *hard drive* MFM 20 megabyte-nya. Saya sarankan Anda menjalankan `SCANDISK /SURFACE` daripada terlibat dalam interpretasi eks... ehm, interpretasi mendalam."

Parto hendak membantah ketika sesuatu di layar menarik perhatiannya. Sesosok kecil, berkelap-kelip, berlari cepat melintasi teks hijau fosfor. Itu tampak seperti... kecoa? Tapi digital?

"Lihat, Bu Retno! Itu dia! Kecoa Digital! Dia mencoba memberi tahu saya sesuatu!" seru Parto, menunjuk ke layar dengan jari gemetar.

Bu Retno menyipitkan matanya. "Itu adalah artefak visual acak. Kemungkinan disebabkan oleh fluktuasi tegangan minor pada *chip* grafis CGA atau kebocoran memori pada *driver mouse* serial yang belum diinisialisasi. Abaikan saja."

Tapi Parto tidak bisa mengabaikannya. Kecoa digital itu berhenti sejenak di dekat perintah `CLS`, lalu berlari zig-zag menuju kata `DEBUG`. "Dia ingin aku membersihkan layar dan menggunakan DEBUG!" bisik Parto penuh keyakinan.

Mengabaikan tatapan skeptis Bu Retno (yang kini sedang menghitung ulang probabilitas kewarasan Parto), ia mengetik:

`CLS`
Layar bersih.

`DEBUG`
Tanda hubung `-` muncul, menunggu perintah *assembly*.

"Sekarang apa?" gumam Parto. Kecoa digital itu muncul lagi, berlari membentuk pola aneh yang samar-samar terlihat seperti... secangkir kopi? Atau mungkin angka 8? Atau logo PPFDI yang terdistorsi? Interpretasi seni digital memang subjektif.

"Mungkin dia ingin aku memeriksa memori di segmen tertentu?" Parto mencoba mengetikkan beberapa perintah `DEBUG` acak: `D F000:FFF0`, `U 0100`, `E 100 'Kopi'`. Tidak ada yang menghasilkan kopi. Hanya serangkaian heksadesimal dan kode mesin yang membingungkan.

Bu Retno berdeham. "Parto, berdasarkan analisis biometrik Anda—peningkatan denyut nadi sebesar 15%, dilatasi pupil 2mm, dan frekuensi penggunaan kata 'digital' yang melebihi ambang batas normal—saya menyimpulkan Anda mengalami ilusi kafein-defisit. Saya akan mengeluarkan satu paket biskuit marie reguler sebagai tindakan pencegahan." Ia menekan sebuah tombol di *clipboard*-nya, dan sebuah biskuit meluncur keluar dari slot di dinding dengan presisi mekanis.

"Ini bukan ilusi, Bu!" Parto bersikeras. "Ini adalah komunikasi antar-spesies! Antara manusia dan mesin! Melalui medium kecoa digital!"

Saat itu, komputer mengeluarkan bunyi bip panjang dan menampilkan pesan baru:

`Abort, Retry, Fail... pilihan hidupmu?`

"Astaga," bisik Parto. "Dia semakin dalam."

Bu Retno mendesah. "Saya akan mengeskalasi ini ke Departemen Pemeliharaan Perangkat Keras Antik. Mungkin kapasitor di *motherboard*-nya sudah melembung." Ia berbalik untuk pergi.

"Tunggu!" seru Parto. Keputusasaan mulai merayapinya. Kopi. Ia butuh kopi. Mungkin... mungkin perintah yang paling ditakuti? Perintah yang tertera dalam legenda urban IT sebagai jalan pintas menuju kehancuran data total?

`FORMAT C:`

Tidak. Terlalu berbahaya. Tapi bagaimana jika... bagaimana jika itu adalah metafora? Memformat 'Cangkir'?

Ia ragu-ragu. Jari-jarinya melayang di atas tombol `F`, `O`, `R`, `M`, `A`, `T`. Lalu ia melihatnya. Di sudut kanan atas keyboard, sebuah tombol merah besar yang jarang diperhatikan, berlabel "TURBO". Tombol ini konon berfungsi untuk meningkatkan kecepatan prosesor dari 4.77 MHz menjadi 8 MHz yang 'mencengangkan' pada masanya. Parto belum pernah menekannya. Tidak ada yang pernah. Itu seperti tombol nuklir di ruang istirahat.

"Mungkin... mungkin ini kuncinya?" pikir Parto. Sebuah ide gila, lahir dari keputusasaan dan kurang tidur (akibat mencoba mendekompilasi BIOS mesin kopi semalam suntuk), terbentuk di benaknya.

## ## Babak Ketiga: Penekanan Tombol Turbo dan Konsekuensi Kafein Kosmik

"Baiklah, Mesin Tua," kata Parto dengan nada menantang. "Kau ingin bermain filosofis? Mari kita lihat seberapa dalam lubang kelinci DOS ini."

Dengan satu tangan melayang di atas tombol TURBO, tangan lainnya mulai mengetik perintah yang paling gegabah:

`FORMAT C: /U /AUTOTEST`

`/U` untuk *Unconditional format*. `/AUTOTEST`... yah, kedengarannya penting dan otomatis. Pasti ada hubungannya dengan kopi otomatis, bukan? Logika Parto sudah melampaui batas kewarasan standar.

Tepat sebelum ia menekan Enter, dengan gerakan refleks yang terinspirasi oleh campuran kafein imajiner dan adrenalin murni, ia membanting telapak tangannya ke tombol TURBO merah itu.

KLIK! Bunyi tombol TURBO menggema aneh.

Lalu, alih-alih suara mengerikan *hard drive* yang sedang diformat, sesuatu yang sama sekali berbeda terjadi.

Layar tidak menampilkan peringatan format. Malah, teks hijau berubah menjadi warna pelangi psikedelik yang berputar-putar. Komputer mengeluarkan serangkaian nada yang terdengar seperti *chiptune* simfoni Beethoven yang dimainkan mundur oleh modem *dial-up*. Lampu-lampu di ruang istirahat berkedip-kedip mengikuti irama. Dispenser kopi mulai bergetar hebat, mengeluarkan suara dengungan bernada tinggi.

Bu Retno, yang baru saja sampai di pintu, berbalik dengan kecepatan yang tidak sesuai dengan citra birokratisnya. "Parto! Apa yang kau lakukan?! Algoritma saya tidak memprediksi ini! Ini... ini di luar parameter operasional standar!"

Di layar, di tengah pusaran warna, muncul teks baru, ditulis dengan font *gothic* digital yang aneh:

`TURBO MODE ENGAGED. MENGAKTIFKAN PROTOKOL KOPI LUWAK SINTETIS DARI LOG ERROR SISTEM. HARAP TUNGGU... MENGKOMPILASI KEPAHITAN DARI SEKTOR RUSAK... MENGEKSTRAKSI KAFEIN DARI NULL POINTER EXCEPTION...`

"Kopi Luwak... Sintetis?" ulang Parto, matanya terbelalak tak percaya. "Dari *error log*?"

Dispenser kopi mengeluarkan bunyi 'PLOP' yang keras, dan secangkir cairan hitam pekat, beraroma tajam seperti ozon, plastik terbakar, dan sedikit aroma tanah basah setelah hujan petir, tersaji di baki kecilnya.

Kecoa digital muncul sekali lagi di layar. Ia berlari ke baris perintah kosong di bawah teks pelangi dan dengan gesit mengetik:

`C:\>ENJOY`

Lalu ia menghilang dalam kilatan piksel.

Parto menatap cangkir itu, lalu ke layar, lalu ke Bu Retno yang tampak terguncang, *clipboard*-nya menampilkan pesan `ERROR: UNEXPECTED VARIABLE DETECTED. RECALIBRATING REALITY MATRIX... PLEASE WAIT.`

Dengan tangan gemetar, Parto mengambil cangkir itu. Aromanya aneh, tapi... menggoda? Ia menyesapnya sedikit.

Rasanya... tidak bisa dijelaskan. Ada sedikit rasa pahit dari *bad sector*, sentuhan asam dari *memory leak*, kehangatan dari *overclocking* CPU, dan *aftertaste* yang panjang dan kompleks seperti mencoba men-debug kode *assembly* spaghetti. Anehnya... enak? Sangat enak. Kopi terbaik yang pernah ia minum.

"Berhasil..." bisik Parto. "Tombol TURBO... kecoa digital... `FORMAT C:`... semuanya terhubung!"

## ## Babak Keempat: Epilog di Prompt Perintah

Pusaran warna di layar mereda, kembali ke kedipan kursor hijau yang tenang di sebelah `C:\>`. Komputer itu tampak... puas? Jika sebuah kotak beige berisi sirkuit kuno bisa tampak puas.

Bu Retno akhirnya berhasil menenangkan *clipboard*-nya, meskipun grafik fluktuasi biskuit jahe sekarang menunjukkan pola fraktal yang aneh. "Parto Kliwonder," katanya, suaranya sedikit bergetar, "Saya... saya harus mencatat insiden ini. Protokol 'Turbo Kopi Sintetis' ini tidak ada dalam manual. Ini memerlukan memo baru. Mungkin beberapa diagram alir. Dan revisi pada algoritma distribusi kudapan."

"Tentu saja, Bu Retno," jawab Parto, senyum lebar tersungging di wajahnya saat ia menikmati sisa kopi ajaibnya. "Saya akan menulis laporan lengkap. Saya pikir saya baru saja membuka potensi tersembunyi DOS untuk aplikasi kuliner. Ini bisa merevolusi industri minuman berbasis teks!"

Ia duduk di salah satu kursi vinil retak di ruang istirahat, mengeluarkan buku catatan dan pena (karena ia tidak percaya menyimpan ide brilian di perangkat digital yang rentan terhadap *glitch* kecoa). Ia mulai mencatat teorinya: hubungan antara kecepatan clock CPU dan kualitas ekstraksi rasa, peran sektor rusak dalam memberikan 'karakter' pada minuman, dan kemungkinan kecoa digital sebagai antarmuka pengguna biologis-digital tingkat lanjut.

Kehidupan di ruang istirahat PPFDI kembali ke absurditas normalnya. Karyawan lain datang dan pergi, mengambil kopi standar `KOPI_HITAM.BAT` atau `KOPI_SUSU.BAT`, tidak menyadari pencerahan kafein kosmik yang baru saja terjadi. Sang Komputer Tua berdengung seperti biasa, tetapi Parto bersumpah ia melihat kedipan samar di lampu daya hijaunya, seolah-olah mesin itu mengedipkan mata padanya.

Misteri `KOPI_LUWAK.BAT` yang asli mungkin tidak akan pernah terpecahkan, dan `KOPI_SEMPURNA.BAT` versinya masih memerlukan beberapa *debugging*. Tapi Parto Kliwonder sekarang memiliki harapan baru, secangkir kopi sintetis terenak di Neo-Klaten, dan keyakinan teguh bahwa di suatu tempat di antara `COMMAND.COM` dan `HIMEM.SYS`, tersembunyi rahasia alam semesta—atau setidaknya, resep minuman pagi yang sempurna. Yang perlu ia lakukan hanyalah menemukan kombinasi perintah, *glitch*, dan tombol Turbo yang tepat. Dan mungkin sesekali mengobrol dengan kecoa digital itu.

---
**Illustration:** "A beige, clunky 1980s PC with a CRT monitor sits in a drab office break room. The monitor displays swirling psychedelic colors and the text 'C:\>ENJOY' typed by a small, glitchy digital cockroach figure. Next to the PC, a coffee dispenser machine violently vibrates, having just dispensed a cup of steaming black liquid that glows faintly. A man in office attire (Parto Kliwonder) holds the cup with wide, ecstatic eyes. In the background, a stern woman in a uniform (Bu Retno Logaritma) stares in shock at a digital clipboard displaying 'ERROR: REALITY MATRIX RECALIBRATING'. The room's carpet has a Windows 95 error message pattern."