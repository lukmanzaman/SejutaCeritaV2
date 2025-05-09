# Misteri Stik Bambu dan Prompt C yang Keras Kepala

Pak Komputa Sanjaya menatap monitor CRT kecil yang tertancap—agak janggal, memang—di tengah sebatang bambu kuning setinggi orang dewasa. Monitor itu, entah bagaimana caranya mendapat daya, menampilkan kedipan kursor hijau yang familier di samping `C:\>`. Di bawahnya, berulang kali muncul pesan: `Bad command or file name`. Pak Komputa baru saja mengetik `CHKDSK /F` untuk kesekian kalinya pada keyboard antik yang terhubung ke pangkal bambu melalui serabut-serabut akar yang dimodifikasi. Bambu itu sendiri, yang oleh penduduk Desa Rumpun Digital disebut sebagai "Bambu Bitung OS", hanya diam membisu, kecuali suara *bip* pelan setiap kali perintah gagal dieksekusi.

Ini adalah hari ke-93 Pak Komputa di desa terpencil yang namanya terdengar seperti lelucon departemen IT ini. Setelah karirnya yang 'gemilang' (baca: penuh frustrasi) dengan jaringan Novell NetWare dan migrasi ke Windows NT 4.0 di sebuah perusahaan tekstil di kota yang kini bangkrut, ia pikir masa tuanya akan dihabiskan dengan memancing atau mengeluh tentang generasi muda. Nyatanya, ia malah berakhir di sini, menjadi satu-satunya 'teknisi' untuk sebatang bambu yang menjalankan MikroLembut DOS versi 3.3. Bagaimana bambu itu bisa menjalankan sistem operasi? Jangan tanya Pak Komputa. Ia sudah menyerah mencari penjelasan logis sejak minggu pertama.

## Babak Satu: Diagnosa Akar Serabut dan Kearifan Lokal

"Dia sedang tidak berkenan, Pak Komputa," suara Mbah Runcing terdengar dari belakang. Lelaki tua itu, dengan ikat kepala batik dan sarung yang sedikit melorot, mendekat perlahan. Tangannya membawa sesajen kecil berisi bunga kamboja dan sepotong singkong rebus. "Bambu Bitung OS ini punya perasaan. Mungkin perintah Bapak terlalu kasar."

Pak Komputa menghela napas, mencoba menahan keinginan untuk menjelaskan konsep *command-line interface* dan betapa tidak masuk akalnya menganggap `CHKDSK /F` sebagai tindakan ofensif. "Mbah, ini bukan soal perasaan. Ini soal *file system*. Mungkin ada *bad sector* di ruas ketiga dari bawah," katanya sambil menunjuk bagian bambu yang dimaksud. "Atau mungkin... yah, saya tidak tahu apa padanan *cluster* yang hilang dalam terminologi perbambuan."

Mbah Runcing meletakkan sesajen di dekat pangkal bambu. "Tidak ada yang hilang, Pak. Semuanya tersimpan dalam serat kebijaksanaan alam. Bambu Bitung OS sedang mencoba memberitahu kita sesuatu. Pesan `Bad command or file name` itu pasti punya makna tersembunyi."

"Maknanya adalah perintahnya salah ketik atau *file* `CHKDSK.EXE`-nya tidak ada di *path* yang benar, Mbah!" sergah Pak Komputa, sedikit terlalu keras. Ia segera menyesalinya saat melihat Mbah Runcing tersentak.

"Justru itu," kata Mbah Runcing dengan mata berbinar. "Perintahnya salah. Nama *file*-nya tidak ditemukan. Ini pertanda bahwa jalan yang kita tempuh mungkin keliru. Kita harus mencari nama yang benar, jalan yang lurus. Mungkin ini petunjuk untuk panen raya tahun ini!"

Pak Komputa memijat pelipisnya. Berdebat logika komputasi dengan Mbah Runcing sama efektifnya dengan mencoba memformat disket menggunakan batu apung. Ia memutuskan untuk mencoba pendekatan lain. "Baiklah, Mbah. Bagaimana kalau kita coba perintah yang lebih 'sopan'? Seperti `DIR`?"

Ia mengetik `DIR` pada keyboard. Keyboard itu sendiri adalah artefak aneh, terbuat dari bilah-bilah kayu dengan huruf-huruf yang diukir kasar, namun entah bagaimana terhubung secara fungsional ke bambu. Setelah beberapa saat, layar berkedip, dan daftar direktori muncul:

```
 Volume in drive C has no label
 Directory of C:\

COMMAND  COM    25307   03-17-88   12:00p
CONFIG   SYS       12   11-23-91    1:11a
AUTOEXEC BAT       23   11-23-91    1:12a
BAMBU    EXE   102400   01-01-80    0:01a
WEJANGAN BAT       55   04-01-92    3:03p
RAMALAN  TXT      780   12-12-90   11:59p
       6 file(s)     128600 bytes
                      10240 bytes free
```

"Nah! Ini baru respons!" seru Pak Komputa, merasa sedikit lega. Setidaknya sistem dasarnya masih berfungsi.

Mbah Runcing mendekat, menyipitkan matanya ke layar. "Ah, lihat! `WEJANGAN.BAT` dan `RAMALAN.TXT`! Ini pasti pesan penting! Coba buka, Pak Komputa!"

Pak Komputa ragu. Ia pernah mencoba menjalankan `WEJANGAN.BAT` sebelumnya. Isinya hanya serangkaian perintah `ECHO` yang menampilkan peribahasa Sunda kuno yang tidak ia mengerti, diakhiri dengan perintah `PAUSE` yang menjengkelkan. Dan `RAMALAN.TXT` berisi prediksi cuaca generik dan saran pertanian yang tampaknya ditulis oleh seseorang yang hanya tahu musim kemarau dan hujan. Tapi demi menjaga perdamaian antar-dimensi (dimensi logika komputer dan dimensi kearifan bambu), ia mengetik: `TYPE RAMALAN.TXT`.

Layar menampilkan teks:
`LANGIT CERAH BERAWAN, POTENSI HUJAN LOKAL DI SORE HARI. TANAMLAH PADI PADA WAKTU YANG TEPAT. HINDARI UTANG. SEMOGA BERUNTUNG.`

Mbah Runcing mengangguk-angguk puas. "Tuh kan! Pesan mendalam! Langit cerah berawan... itu artinya hidup ini penuh ketidakpastian, tapi masih ada harapan. Hujan lokal di sore hari... artinya berkah kecil akan datang tak terduga. Tanam padi... jelas soal kesuburan. Hindari utang... nasihat finansial yang bijak! Luar biasa!"

Pak Komputa hanya bisa bergumam. Ia lebih tertarik pada `BAMBU.EXE` yang ukurannya aneh (tepat 100KB) dan tanggalnya yang absurd (1 Januari 1980, tanggal *default* BIOS jika baterai CMOS mati, yang mana bambu ini jelas tidak punya). Ia pernah mencoba menjalankannya, tapi hanya menghasilkan serangkaian bunyi *bip* aneh dan pola geometris sederhana di layar sebelum kembali ke prompt `C:\>`. Mungkin itu semacam *screensaver* versi bambu.

Saat Pak Komputa merenungkan misteri `BAMBU.EXE`, seekor kumbang kecil berwarna hijau metalik merayap keluar dari salah satu lubang kecil di ruas bambu, dekat tempat kabel keyboard terhubung. Kumbang itu berjalan mondar-mandir sejenak di permukaan bambu yang halus, lalu kembali masuk ke lubangnya. Pak Komputa tidak terlalu memperhatikannya; desa itu penuh dengan serangga aneh.

## Babak Dua: Kumbang di dalam Mesin dan Krisis `File Not Found`

Beberapa hari kemudian, masalah Bambu Bitung OS semakin parah. Bukan hanya `CHKDSK` yang gagal, kini hampir semua perintah dasar menghasilkan respons `File not found` atau `Bad command or file name`. Bahkan `DIR` pun kadang gagal, atau hanya menampilkan sebagian isi direktori. Penduduk desa mulai resah. Bambu Bitung OS bukan hanya pusat data (meskipun data apa yang disimpannya masih jadi misteri), tapi juga semacam oracle dan ikon desa. Jika bambu itu 'sakit', dianggap pertanda buruk.

"Ini pasti karena kumbang itu!" kata Mbah Runcing suatu pagi, saat mereka kembali berkumpul di depan bambu yang semakin 'bungkam'. "Saya melihatnya lagi kemarin. Dia keluar masuk lubang dekat 'akar input' itu. Pasti dia membawa pesan atau... atau mencuri data!"

Pak Komputa mengerutkan dahi. Mencuri data? Data apa? `RAMALAN.TXT`? Atau mungkin resep rahasia singkong rebus Mbah Runcing yang kebetulan disimpan di file `RESEP.DOC` (yang juga sering `File not found`)? Tapi Mbah Runcing menyebut kumbang itu lagi. Kumbang hijau metalik yang sama yang ia lihat beberapa hari lalu.

"Mbah, kumbang itu hanya serangga," kata Pak Komputa, mencoba sabar. "Mana mungkin dia mempengaruhi sistem operasi?"

"Alam punya caranya sendiri, Pak," balas Mbah Runcing penuh keyakinan. "Dulu, kakek saya pernah cerita, ada tupai yang bisa meramal cuaca dengan cara menyusun kacang. Kenapa kumbang tidak bisa mengacaukan MikroLembut DOS?"

Argumen Mbah Runcing memang absurd, tapi Pak Komputa mulai kehabisan ide. Ia sudah mencoba mengganti keyboard (dengan keyboard kayu cadangan), membersihkan monitor (dengan kain lap dan air doa dari Mbah Runcing), bahkan mencoba mengetik perintah `FORMAT C:` dalam keputusasaan (untungnya, perintah itu juga gagal). Ia mulai mempertimbangkan hipotesis kumbang, bukan sebagai pencuri data mistis, tapi sebagai... gangguan fisik.

"Mungkin... mungkin saja," gumam Pak Komputa, "cangkang metalik kumbang itu menyebabkan hubungan pendek atau interferensi pada... yah, pada apa pun yang berfungsi sebagai 'motherboard' di dalam bambu ini." Itu adalah penjelasan paling masuk akal yang bisa ia pikirkan dalam situasi yang sepenuhnya tidak masuk akal ini.

Ia mendekati bambu, mengamati lubang kecil tempat kumbang itu terlihat. Benar saja, saat ia mengintip, ia bisa melihat kilatan hijau metalik di dalamnya. Kumbang itu ada di sana.

"Mbah, saya rasa saya harus mencoba mengeluarkan kumbang itu," kata Pak Komputa. "Bukan karena dia mencuri data, tapi mungkin dia mengganggu 'jalur sinyal'."

Mbah Runcing tampak khawatir. "Jangan disakiti, Pak! Mungkin dia hanya menyampaikan pesan. Bagaimana kalau pesannya belum selesai?"

"Pesan apa, Mbah? `File not found`?" tanya Pak Komputa retoris. "Kita coba cara halus."

Pak Komputa teringat sesuatu. Teknisi komputer zaman dulu sering menggunakan kuas kecil untuk membersihkan debu dari komponen elektronik. Ia tidak punya kuas, tapi ia melihat sehelai daun talas di dekatnya. Ia mengambilnya, lalu dengan hati-hati mencoba 'menggelitik' lubang tempat kumbang itu bersembunyi menggunakan ujung tangkai daun.

Setelah beberapa saat, kumbang itu perlahan merayap keluar. Warnanya memang hijau metalik mengkilap. Ia tampak sedikit bingung, lalu terbang menjauh dan hinggap di pohon nangka di dekat situ.

Pak Komputa menahan napas, lalu kembali ke keyboard. Ia mengetik `DIR` lagi. Jari-jarinya terasa kaku.

Layar berkedip. Dan...

```
 Volume in drive C has no label
 Directory of C:\

COMMAND  COM    25307   03-17-88   12:00p
CONFIG   SYS       12   11-23-91    1:11a
AUTOEXEC BAT       23   11-23-91    1:12a
BAMBU    EXE   102400   01-01-80    0:01a
WEJANGAN BAT       55   04-01-92    3:03p
RAMALAN  TXT      780   12-12-90   11:59p
RESEP    DOC     1234   06-15-93    2:22p
       7 file(s)     129834 bytes
                       8906 bytes free
```

"Berhasil!" seru Pak Komputa tanpa sadar. Daftar direktorinya lengkap! Bahkan `RESEP.DOC` yang hilang muncul kembali! Ia mencoba mengetik `CHKDSK`.

Layar menampilkan:
`138740 bytes total disk space`
` 129834 bytes in 7 user files`
`   8906 bytes available on disk`
`   1024 bytes in each allocation unit`
`    136 total allocation units on disk`
`      9 available allocation units on disk`

`655360 total bytes memory`
`634880 bytes free`

Tidak ada *bad sector*. Tidak ada *lost cluster*. Sistemnya sehat walafiat! Ternyata benar, kumbang itulah penyebabnya. Bukan sebagai agen mistis, tapi sebagai pengganggu koneksi fisik yang entah bagaimana bisa terjadi di dalam sebatang bambu yang menjalankan DOS.

Mbah Runcing tersenyum lebar. "Sudah saya bilang, Pak! Kumbang itu membawa pesan! Setelah pesannya tersampaikan (yaitu membuat kita lebih perhatian pada Bambu Bitung OS), dia pergi. Dan lihat, bambunya sehat kembali! Bahkan resep singkong saya kembali!"

Pak Komputa ingin membantah, menjelaskan teorinya tentang hubungan pendek, tapi ia terlalu lelah. Dan, sejujurnya, sedikit lega. Ia menatap Bambu Bitung OS, yang kini menampilkan `C:\> READY` dengan mantap. Mungkin memang ada sedikit 'keajaiban' di desa ini. Atau mungkin hanya kebetulan kosmik yang sangat, sangat aneh.

## Babak Tiga: Kehidupan Normal (Versi Rumpun Digital)

Sejak insiden kumbang metalik, kehidupan di Desa Rumpun Digital kembali ke ritme normalnya yang absurd. Bambu Bitung OS berfungsi sebagaimana mestinya—atau setidaknya, sebagaimana sebuah bambu yang menjalankan DOS 3.3 diharapkan berfungsi. Ia menyediakan ramalan cuaca generik, menampilkan peribahasa Sunda kuno, dan sesekali menjalankan `BAMBU.EXE` yang menampilkan pola geometris aneh diiringi bunyi *bip*.

Pak Komputa masih menjadi teknisinya. Tugasnya kini lebih ringan: memastikan tidak ada serangga lain yang mencoba 'menyampaikan pesan' di dekat 'akar input', sesekali mengetik `TYPE RESEP.DOC` untuk Mbah Runcing, dan merenungkan betapa anehnya jalur karirnya. Ia bahkan mulai terbiasa dengan penjelasan Mbah Runcing yang menginterpretasikan pesan `Insert diskette for drive A and strike any key when ready` (yang kadang muncul tanpa alasan jelas) sebagai pertanda untuk memulai musim tanam baru.

Ia juga menemukan file tersembunyi bernama `RAHASIA.TXT` setelah secara iseng mencoba perintah `ATTRIB -H RAHASIA.TXT`. Isinya ternyata bukan konspirasi tingkat tinggi atau kode nuklir, melainkan catatan pribadi yang tampaknya ditulis oleh 'pencipta' Bambu Bitung OS. Catatan itu ditulis dalam bahasa Indonesia campur aduk dengan istilah teknis Inggris dan Jawa Kuno, menjelaskan eksperimen menggabungkan 'energi bio-alamiah' dengan 'arsitektur logika biner kuno'. Penulisnya menyebut dirinya 'Sang Perakit Serat'. Catatan itu terputus di tengah kalimat yang membahas potensi 'upgrade ke versi 5.0 dengan dukungan memori EMS bambu'. Pak Komputa memutuskan untuk menyembunyikan kembali file itu (`ATTRIB +H RAHASIA.TXT`). Beberapa misteri lebih baik dibiarkan saja.

Suatu sore, saat sedang duduk di bawah pohon nangka (tempat kumbang metalik dulu hinggap), Pak Komputa melihat anak-anak desa bermain. Mereka tidak bermain kelereng atau petak umpet. Mereka duduk melingkar, menatap sepotong ranting kecil yang ditancapkan di tanah. Salah satu anak memegang dua batu kecil, mengetuk-ngetukkannya ke tanah di depan ranting itu sambil berkata, "C... kolon... backslash... D... I... R... Enter!"

Anak-anak lain menunggu dengan napas tertahan. Lalu anak yang memegang batu itu berkata, "Wah, `File not found`! Rantingnya lagi ngambek!"

Pak Komputa tersenyum tipis. Mungkin Rumpun Digital bukanlah desa yang terbelakang. Mungkin mereka hanya... beroperasi pada sistem yang berbeda. Sistem di mana bambu bisa menjalankan DOS, kumbang bisa menjadi pesan, dan `File not found` adalah bagian dari kearifan lokal. Dan mungkin, hanya mungkin, itu tidak sepenuhnya buruk. Ia mengeluarkan ponsel jadulnya (yang sinyalnya hanya satu bar di desa ini), membuka aplikasi catur, dan mulai bermain melawan AI level mudah. Setidaknya, logika di ponselnya masih bisa ia pahami. Untuk saat ini.

Di kejauhan, dari arah Bambu Bitung OS, terdengar bunyi *bip* panjang, diikuti beberapa *bip* pendek. Mbah Runcing pasti sedang mencoba menjalankan `BAMBU.EXE` lagi. Pak Komputa menutup matanya sejenak, menikmati sore yang tenang di desa paling aneh yang pernah ia tinggali. Prompt `C:\>` masih menunggu, selalu siap dengan kejutan berikutnya.

---
**Illustration:** "A whimsical scene in a rustic Indonesian village: a tall, yellow bamboo stalk stands prominently, with an old, small CRT monitor inexplicably embedded in its middle displaying a green `C:\> BAD COMMAND OR FILE NAME` prompt. An ancient-looking keyboard made of carved wood connects to the bamboo's base via visible, root-like tendrils. A grumpy, middle-aged man in a technician's vest (Pak Komputa) stares exasperatedly at the screen, while a wise-looking village elder in batik (Mbah Runcing) calmly places offerings of flowers and cassava near the bamboo's base. A tiny, shiny metallic green beetle is subtly crawling near the keyboard connection point on the bamboo."