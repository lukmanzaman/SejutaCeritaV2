# Proyek Kopi Kuantum Komando Prompt

## Pagi yang Berderit

Di sudut paling remang dan paling sering diabaikan di Kantor Urusan Produktivitas Absolut (KUPA), berdirilah sebuah artefak dari zaman purbakala digital: KOMPUTRON 3000. Monitornya yang berwarna kuning gading memancarkan cahaya kehijauan yang redup, menampilkan kursor berkedip yang ikonik di depan `C:\>`. Di depannya, duduk Barnaby Blenkinsop, seorang pria yang antusiasmenya terhadap efisiensi hanya dilampaui oleh ketidakmampuannya yang monumental dalam bidang teknologi praktis.

Pagi itu, Barnaby memiliki misi mulia: mengotomatisasi ritual paling sakral di KUPA, yaitu pembuatan kopi instan. Bukan sembarang otomatisasi, tentu saja. Barnaby membayangkan sebuah sistem cerdas berbasis DOS yang akan mengalkulasi rasio sempurna antara granul kopi "Kilat Bangun!" dan air panas, disesuaikan secara *real-time* dengan tingkat kelembapan udara, tekanan atmosfer (diukur dengan mengetuk barometer antik di dinding), dan – ini bagian jeniusnya – *mood* Manajer Kantor, Agnes Periwinkle, yang akan diinput secara manual oleh Agnes sendiri melalui prompt khusus.

"Sedikit lagi, KOMPUTRON," gumam Barnaby, jemarinya menari kikuk di atas keyboard yang berbunyi *clack-clack* memuakkan. "Skrip `KOPIFY.BAT` ini akan merevolusi asupan kafein kita."

Di layar, baris-baris kode aneh muncul:
```batch
@ECHO OFF
CLS
PROMPT $P$G
SET /P MOOD_AGNES=Masukkan Tingkat Keruwetan Pagi Ini (1-10):
REM Kalkulasi Granulasi Berbasis Mood - Algoritma Rahasia Blenkinsop
IF %MOOD_AGNES% GTR 5 GOTO KOPI_KUAT
IF %MOOD_AGNES% LSS 3 GOTO KOPI_LEMAH
:KOPI_SEDANG
ECHO Menyiapkan Dosis Standar...
COPY C:\KOPI\GRANUL_STD.DAT LPT1:
GOTO REBUS_AIR
:KOPI_KUAT
ECHO Tingkatkan Kafein! Bahaya Tenggat Waktu!
COPY C:\KOPI\GRANUL_XT.DAT LPT1:
GOTO REBUS_AIR
:KOPI_LEMAH
ECHO Mode Santai... Mungkin Teh Saja? Tidak, Tetap Kopi.
COPY C:\KOPI\GRANUL_LT.DAT LPT1:
:REBUS_AIR
REM Placeholder untuk Antarmuka Ketel Elektrik Kuantum (Sedang Dikembangkan)
ECHO MEMANASKAN AIR... SUHU OPTIMAL: 92.7C
PAUSE
ECHO Kopi Siap! (Secara Teoretis)
```

"Brilian!" seru Barnaby, mengabaikan fakta bahwa perintah `COPY` ke `LPT1:` biasanya digunakan untuk mengirim data ke printer paralel, bukan untuk menakar granul kopi secara ajaib ke dalam cangkir. Detail teknis semacam itu hanyalah kerikil kecil di jalan raya menuju efisiensi total.

## Interupsi Kemanusiaan

Pintu kantor berderit terbuka. Agnes Periwinkle masuk, membawa aura kepasrahan yang dipoles selama bertahun-tahun bekerja di KUPA. Matanya langsung tertuju pada Barnaby dan KOMPUTRON 3000.

"Barnaby," desah Agnes, suaranya datar seperti permukaan disket 5.25 inci. "Jangan bilang kau sedang mencoba 'mengoptimalkan' ketel air lagi. Yang terakhir kali berakhir dengan asap ungu dan bau sirkuit terbakar yang aneh."

"Ah, Agnes! Tepat waktu!" sahut Barnaby ceria. "Aku hampir selesai dengan Prototipe Sistem Manajemen Kafein Terpadu! Hanya perlu sedikit *debugging*. KOMPUTRON tampaknya sedikit... rewel pagi ini."

Di layar, tepat setelah Barnaby menekan Enter untuk menjalankan `KOPIFY.BAT`, muncul pesan galat berwarna hijau terang:
`KESALAHAN GRANULASI FATAL: Parameter Cairan Tidak Valid.`

"Lihat?" kata Barnaby, menunjuk layar dengan bangga yang keliru. "Dia tahu ada yang tidak beres dengan 'parameter cairan'. Mungkin kelembapannya terlalu tinggi hari ini?"

Agnes mengucek pelipisnya. "Barnaby, aku hanya ingin secangkir kopi. Biasa saja. Dengan sendok. Bisakah kita melakukan itu?"

"Tapi Agnes, pikirkan potensinya! Tidak ada lagi kopi yang terlalu lemah atau terlalu kuat! Setiap cangkir akan disesuaikan dengan kebutuhan psikologis dan atmosferik saat itu! Ini adalah... Kopi 4.0!"

"Aku lebih suka Kopi 1.0, yang berarti aku menuangkan air panas ke bubuk kopi," balas Agnes. "Ngomong-ngomong, kenapa kau memegang disket 'RESEP LODEH NENEK' itu? Jangan bilang kau mencoba menginstalnya ke KOMPUTRON."

Barnaby melihat ke tangannya. Benar saja, ia memegang sebuah disket tua berlabel tulisan tangan yang pudar. "Oh, ini? Kurasa tercampur. Aku mencari disket programku." Ia meletakkan disket resep itu sembarangan di atas tumpukan kertas lain dan mengambil disket lain berlabel "KOPIFIKASI V.0.1 ALPHA - JANGAN DISENTUH!".

Ia memasukkan disket itu ke dalam drive A:, mengetik `A:`, lalu `KOPIFY.BAT`, dan menekan Enter dengan penuh keyakinan.

Layar berkedip. Kursor berhenti. Lalu muncul pesan yang lebih membingungkan:
`BAD COMMAND OR COFFEE NAME`

"Aneh," gumam Barnaby. "Kemarin ini berfungsi... setidaknya sampai tahap 'PARAMETER CAIRAN TIDAK VALID'. Jangan-jangan..." Matanya melebar ngeri. "...Virus?"

## Perburuan Virus Digital (dan Kafein)

Agnes mendesah lagi, kali ini lebih panjang dan penuh keputusasaan. Ia berjalan menuju pantry kecil di sudut lain ruangan, tempat ketel listrik biasa dan stoples kopi instan "Kilat Bangun!" berdiri dengan tenang, tidak menyadari drama teknologi tinggi yang terjadi beberapa meter jauhnya.

Sementara itu, Barnaby telah memasuki mode paranoia penuh. "Pasti virus! Mungkin tersembunyi di `COMMAND.COM`! Atau mungkin *worm* yang merambat melalui kabel LPT1: yang belum kupasang! Jenius jahat!"

Ia mulai mengetikkan serangkaian perintah DOS dengan kecepatan panik. `CHKDSK /F`, `SCANDISK`, `MEM /C /P`. KOMPUTRON 3000 merespons dengan bunyi *beep* dan laporan yang menyatakan bahwa semuanya baik-baik saja, tidak ada sektor buruk, memori konvensional cukup lega, dan tidak ada tanda-tanda infeksi digital apa pun.

"Dia menyembunyikannya dengan baik," bisik Barnaby. "Virus ini cerdas. Mungkin kuantum?"

Agnes kembali dengan secangkir kopi mengepul, dibuat dengan teknologi revolusioner sendok-dan-air-panas. "Barnaby, komputermu mungkin hanya... tua. Dan skripmu mungkin... tidak masuk akal?"

"Tidak mungkin!" bantah Barnaby. "Aku mengikuti semua prinsip *structured programming* terbaik dari majalah komputer tahun 1988! Ini pasti sabotase eksternal. Mungkin dari divisi sebelah? Mereka iri dengan potensi efisiensi kita!"

Ia menatap layar, lalu ke tumpukan disket di mejanya. Matanya menyipit. Ia mengambil kembali disket "RESEP LODEH NENEK". "Mungkinkah... virusnya menyamar sebagai resep sayur?"

Dengan tangan gemetar, ia memasukkan disket itu lagi. `DIR A:`, Enter.

Layar menampilkan daftar file:
`LODEH.TXT`
`SAMBAL.DOC`
`CARABUAT.BAT`
`KOPI.BAT`

Barnaby terdiam. `KOPI.BAT`. Bukan `KOPIFY.BAT`.

## Epifani di Tengah Aroma Lodeh (dan Kopi)

Perlahan, sangat perlahan, kepingan-kepingan puzzle yang absurd itu mulai tersusun di benak Barnaby. Ia ingat pernah begadang minggu lalu, mencoba membuat *batch file* sederhana untuk mengingatkannya menyiram tanaman kaktusnya (yang dinamainya "Kaktus Prime"). Dalam keadaan setengah tidur dan terhipnotis oleh kedipan kursor DOS, ia mungkin secara tidak sengaja telah mengetikkan dasar-dasar skrip kopinya ke dalam file `KOPI.BAT` di disket yang salah, lalu menyimpannya di antara resep-resep warisan neneknya.

Skrip `KOPIFY.BAT` yang ia kerjakan dengan susah payah pagi ini adalah versi yang lebih rumit, tetapi ia secara konsisten mengetik nama file yang salah saat mencoba menjalankannya atau saat memanggil bagian lain dari skrip itu sendiri. Pesan `BAD COMMAND OR COFFEE NAME` bukanlah serangan virus canggih, melainkan keluhan jujur dari sistem operasi tua yang tidak dapat menemukan file bernama `KOPIFY.BAT` (atau mungkin mengira 'COFFEE' adalah nama perintah yang tidak valid).

Dan `KESALAHAN GRANULASI FATAL: Parameter Cairan Tidak Valid`? Itu mungkin muncul karena ia mencoba menjalankan `KOPI.BAT` dari disket resep lodeh, yang tidak memiliki file `GRANUL_STD.DAT`, `GRANUL_XT.DAT`, atau `GRANUL_LT.DAT` yang dirujuk oleh skrip tersebut. KOMPUTRON tidak tahu cara menakar sesuatu yang tidak ada datanya. Logis, dalam keabsurdannya.

"Jadi..." gumam Barnaby, menatap kosong ke layar. "Selama ini... masalahnya adalah... salah ketik?"

Agnes, yang telah menghabiskan kopinya, meletakkan cangkirnya. "Bagaimana kalau kita sepakat untuk tidak pernah membicarakan ini lagi, Barnaby? Dan kau berjanji tidak akan mendekati ketel atau stoples kopi dengan disket apa pun?"

Barnaby mengangguk pelan, masih sedikit linglung oleh wahyu tersebut. Ia mengetik `A:`, lalu `KOPI.BAT`, dan menekan Enter.

Layar menampilkan:
```
Masukkan Tingkat Keruwetan Pagi Ini (1-10):
```

Barnaby menoleh ke Agnes. "Jadi, Agnes... skala 1 sampai 10?"

Agnes menatapnya tajam. "Sebelas," katanya, lalu berjalan keluar ruangan, meninggalkan Barnaby sendirian dengan KOMPUTRON 3000, kursor yang berkedip, dan aroma samar kopi instan yang bercampur dengan bayangan digital resep lodeh. Proyek Kopi Kuantum Komando Prompt mungkin belum mati, hanya sedang... di-debug.

---
**Illustration:** "An anxious, slightly mad-looking office worker in a retro office setting, frantically typing on an old beige DOS computer (green text on screen showing `BAD COMMAND OR COFFEE NAME`). Next to the computer is a steaming mug, a jar of instant coffee labeled 'Kilat Bangun!', and a floppy disk clearly labeled 'RESEP LODEH NENEK'. The office manager stands nearby, facepalming with an empty mug in her other hand. Absurd, slightly chaotic, humorous, detailed retro tech style."