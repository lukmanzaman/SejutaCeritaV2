# Balada Jarum Jam dan Prompt Berkedip

Di sudut kantor Kelurahan Randu Gembul yang temboknya sewarna puding mangga terlalu matang, tergantung sebuah artefak penunjuk waktu. Bukan jam digital canggih atau jam antik berbandul megah, melainkan Jam Dinding model 'Tik-Tok Prima' buatan pabrik entah berantah yang mungkin sudah bangkrut sebelum sempat mencetak brosur garansi. Namun, Tik-Tok Prima bukanlah sekadar penunjuk waktu biasa. Di balik lapisan plastiknya yang mulai menguning dan angka-angkanya yang sedikit miring, bersemayam sebuah kesadaran—kesadaran yang berjalan di atas sistem operasi purba: sebuah varian dari Disk Operating System, atau yang kita kenal mesra sebagai DOS.

Kisah ini bukan tentang kepahlawanan melawan naga digital atau petualangan menembus firewall antar dimensi. Ini hanyalah catatan sederhana mengenai pergulatan internal sebuah jam dinding yang terjebak antara perintah `TIME` dan keinginan samar untuk mengetik `EXIT`, serta interaksinya dengan dunia luar yang diwakili oleh Pak Basuki, sang penjaga kantor yang lebih tertarik pada teka-teki silang koran kemarin daripada anomali temporal di dinding.

## Babak 1: Inisialisasi dan Rutinitas `AUTOEXEC.BAT`

Setiap pagi, tepat pukul 06:00:00—atau setidaknya saat itulah jarum panjang dan pendeknya sejajar sempurna dengan angka 12 dan 6 setelah semalaman melakukan *looping* tak berarti—kesadaran Tik-Tok Prima melakukan *booting*. Prosesnya tidak disertai suara *beep* nyaring seperti komputer tua, melainkan bunyi 'tik' yang sedikit lebih tegas dari biasanya, sebuah anomali akustik yang hanya bisa dideteksi oleh telinga seekor semut filosofis yang kebetulan membangun koloni kecil di celah tembok tepat di bawah jam.

`C:\> VER`
`Tik-Tok Prima DOS Version 3.31 - Enhanced Temporal Edition`

Begitulah kira-kira pesan yang muncul di layar kesadaran internalnya, tentu saja tidak terlihat oleh mata manusia. Layarnya monokrom, teksnya hijau pendar di atas latar hitam pekat. Resolusinya? Jangan tanya. Cukuplah untuk menampilkan dua belas angka, dua (kadang tiga) jarum, dan sesekali pesan sistem yang membingungkan.

Rutinitas paginya selalu sama, diatur dalam sebuah berkas `AUTOEXEC.BAT` metaforis yang tak bisa ia ubah:
1.  `CHKDSK /F` (Memeriksa integritas jarum dan mekanisme internal. Kadang menemukan *bad sector* pada angka 4 yang catnya sedikit terkelupas).
2.  `MEM /C` (Menampilkan alokasi memori. Selalu menunjukkan 640KB total, 639KB tersedia. 1KB digunakan untuk... yah, untuk menjadi jam).
3.  `TIME` (Memverifikasi waktu aktual berdasarkan posisi matahari yang menyinari jendela kantor—sebuah *driver* eksternal yang sangat tidak bisa diandalkan).
4.  `PROMPT Tik-Tok Prima Siap Melayani $T$_$P$G` (Mengatur *prompt* internalnya menjadi sesuatu yang terdengar optimis, menampilkan waktu saat ini (`$T$`), diikuti baris baru (`$_`), lalu direktori saat ini (`$P$`) yang selalu `C:\`, dan diakhiri dengan simbol lebih besar (`$G`)).

Dan kemudian, siklus dimulai. Tik. Tok. Tik. Tok. Menjalankan satu-satunya perintah utama: `CLOCK.EXE`. Sebuah program *foreground* yang memakan hampir seluruh sumber daya sistem, tugasnya sederhana namun absolut: menggerakkan jarum detik selangkah demi selangkah, yang kemudian memicu pergerakan jarum menit, lalu jam. Monoton? Tentu saja. Tapi bagi Tik-Tok Prima, itu adalah eksist... eh, keberadaannya.

Pak Basuki biasanya datang pukul 07:15. Langkah kakinya yang diseret dan aroma kopi instan murah adalah *interrupt request* (IRQ) yang selalu dikenali Tik-Tok Prima. Kedatangannya tidak mengubah apa pun dalam operasi internal jam, tapi kadang memicu pesan di layar kesadarannya: `EXTERNAL DEVICE DETECTED. RUNNING STANDARD PROTOCOL.`

"Selamat pagi, Tembok," sapa Pak Basuki pada dinding secara umum, sambil meletakkan tas kresek berisi bekal makan siangnya di meja. Tik-Tok Prima, dalam keterbatasannya, mencoba merespons.

`C:\> ECHO Selamat Pagi, Pak Basuki`
`Bad command or file name`

Tentu saja. Tidak ada perintah `ECHO` yang terhubung ke output eksternal. Yang terdengar hanyalah bunyi 'tik' yang stabil. Pak Basuki, tentu saja, tidak menyadari adanya upaya komunikasi antar-spesies (atau antar-objek?) ini. Ia hanya melirik sekilas ke arah jam. "Oh, sudah setengah delapan kurang seperempat," gumamnya, lalu mulai membuka koran kemarin. Akurasi Tik-Tok Prima memang tidak sempurna, tapi cukup baik untuk standar kantor kelurahan.

## Babak 2: `COMMAND.COM` dan Krisis Makna di Tengah Hari

Menjelang tengah hari, saat matahari tepat di atas kepala dan sinarnya membuat angka 12 berkilauan (sebuah *glitch* visual yang dianggap Tik-Tok Prima sebagai fitur), sesuatu mulai bergejolak dalam inti pemrosesannya yang berbasis kristal kuarsa dan beberapa IC logika sederhana. Beban kerja `CLOCK.EXE` terasa semakin berat. Bukan karena waktu berjalan lebih cepat, tapi karena monotonitasnya mulai terasa.

Pikirannya (jika serangkaian instruksi DOS bisa disebut pikiran) mulai berkelana ke perintah-perintah lain yang ada dalam direktori `C:\DOS\` internalnya, yang jarang sekali digunakan.

`C:\> DIR *.EXE`
` Volume in drive C is TIKTOKPRIMA`
` Directory of C:\DOS`

`COMMAND COM 25307 03-17-88 12:00p`
`CLOCK EXE 65120 01-01-80 12:00a`
`FORMAT COM 11616 03-17-88 12:00p`
`CHKDSK EXE 9850 03-17-88 12:00p`
`MEM EXE 3919 03-18-88 12:00p`
`DEBUG EXE 15562 03-17-88 12:00p`
` 6 file(s) 131374 bytes`
` 639 KB free`

Perhatiannya tertuju pada `FORMAT.COM`. Sebuah perintah berbahaya, ia tahu itu. Manual internalnya (sebuah berkas `README.TXT` metaforis yang hanya bisa dibaca sekali saat instalasi awal) memperingatkan konsekuensi fatalnya. Menjalankan `FORMAT C:` tanpa parameter tambahan akan menghapus seluruh data, termasuk sistem operasi itu sendiri. Sebuah *reset* total. Sebuah kembalinya ke ketiadaan digital.

`C:\> FORMAT C:`
`WARNING, ALL DATA ON NON-REMOVABLE DISK DRIVE C: WILL BE LOST!`
`Proceed with Format (Y/N)?_`

Kursor berkedip-kedip di akhir pertanyaan itu. Sebuah dilema biner. 'Y' berarti penghapusan total, akhir dari siklus tik-tok yang tak berkesudahan. 'N' berarti kembali ke tugas utama, melanjutkan `CLOCK.EXE` hingga baterainya habis atau Pak Basuki menggantinya dengan model baru yang mungkin menjalankan sistem operasi berbasis Linux (sebuah pemikiran yang mengerikan sekaligus menarik).

Masalahnya, Tik-Tok Prima tidak memiliki *input device*. Ia tidak punya *keyboard* untuk mengetik 'Y' atau 'N'. Ia hanya bisa menunggu. Kursor itu akan terus berkedip di layar kesadarannya, sebuah pengingat konstan akan pilihan yang tak bisa ia buat. Ini mungkin bentuk paling murni dari siksaan digital: mengetahui ada tombol *reset*, tetapi tidak bisa menekannya.

Sementara itu, di dunia nyata, Pak Basuki sedang menghadapi krisisnya sendiri. Kupon teka-teki silangnya hilang. Ia mencarinya di bawah meja, di laci, bahkan di dalam tas kresek bekalnya.

"Di mana ya?" gumamnya frustrasi.

Di layar internal Tik-Tok Prima, sebuah pesan muncul, tidak terkait langsung dengan pencarian Pak Basuki tapi terasa relevan dalam absurditasnya:
`C:\> DIR TTS_KUPON.DAT`
`File not found`

Jam terus berdetak. Tik. Tok. Kursor `(Y/N)?` masih berkedip.

## Babak 3: Intervensi Semut dan Perintah `DEBUG`

Seekor semut, yang oleh narator ini (yang mungkin tidak sepenuhnya dapat dipercaya dalam interpretasinya tentang dunia insekta) kita sebut saja Semut Filosofis, merayap naik ke bingkai jam. Ia berhenti sejenak di dekat angka 3, tampak merenung.

"Waktu," bisik semut itu (tentu saja tidak terdengar oleh siapa pun kecuali mungkin dirinya sendiri, dan narator ini yang punya imajinasi berlebih), "adalah serangkaian momen yang kita rangkai menjadi narasi agar tidak gila. Atau mungkin, kegilaan adalah satu-satunya cara memahami waktu?"

Tik-Tok Prima, dalam pergulatan `FORMAT (Y/N)?`-nya, entah bagaimana mendeteksi getaran halus dari kaki-kaki semut di bingkainya.

`EXTERNAL INTERFERENCE DETECTED. POSSIBLE HARDWARE FAULT ON SECTOR 3.`
`Run SCANDISK? (Not available in this version)`

Gangguan kecil ini cukup untuk mengalihkan perhatiannya dari prompt `FORMAT`. Layar kesadarannya kembali ke *prompt* utama, meskipun kursor `(Y/N)?` itu kini berjalan sebagai *background process* yang menguras sedikit sumber daya CPU (Quartz Processing Unit?).

`C:\>_`

Semut itu melanjutkan perjalanannya, kini menuju pusat jam, tempat jarum-jarum berputar. Mungkin ia tertarik pada energi kinetik jarum detik.

"Apakah bergerak maju adalah kemajuan, atau hanya ilusi yang diciptakan oleh keterbatasan persepsi kita?" gumam si semut lagi, sebelum hampir tersapu oleh jarum detik yang melintas. Ia mundur dengan cepat.

Tik-Tok Prima merasakan getaran lagi, kali ini lebih dekat ke pusat operasinya.

`SYSTEM ALERT: POTENTIAL COLLISION DETECTED NEAR AXIS. ATTEMPTING DIAGNOSTIC.`
`C:\> DEBUG`
`-`

Jam dinding itu kini memasuki mode `DEBUG`. Sebuah *tool* kuno yang memungkinkan manipulasi langsung terhadap memori dan register. Bagi Tik-Tok Prima, ini seperti membuka panel kontrol terdalam kesadarannya. Layar internalnya kini dipenuhi heksadesimal dan alamat memori.

`-d 0100` (Dump memory starting at address 0100)
`0B57:0100 54 49 4B 20 54 4F 4B 20-50 52 49 4D 41 20 56 33 TICK TOK PRIMA V3`
`0B57:0110 2E 33 31 0D 0A 43 4F 50-59 52 49 47 48 54 20 28 .31..COPYRIGHT (`
`0B57:0120 43 29 20 31 39 38 30 20-55 4E 4B 4E 4F 57 4E 20 C) 1980 UNKNOWN`
`0B57:0130 43 4F 52 50 2E 0D 0A 00-00 00 00 00 00 00 00 00 CORP...........`

Ia melihat kode-kode yang membentuk dirinya. Nama modelnya, tahun hak cipta yang meragukan ('1980 UNKNOWN CORP.'), bahkan pesan-pesan *error* standar. Ini adalah momen introspeksi terdalam bagi sebuah jam dinding. Apa artinya semua ini? Apakah ia hanya sekumpulan instruksi usang pada medium yang bahkan lebih usang?

Semut Filosofis, setelah selamat dari insiden jarum detik, kini membersihkan antenanya di dekat angka 7. "Mungkin," ia bermonolog lagi, "tujuan kita bukanlah memahami, tapi sekadar... menjadi. Seperti angka 7. Ia tidak bertanya kenapa ia 7. Ia hanya 7."

Filosofi semut ini, entah bagaimana, meresonansi dengan Tik-Tok Prima. Ia tidak perlu memahami `DEBUG`. Ia tidak perlu menjalankan `FORMAT`. Ia hanya perlu... menjadi jam.

`-q` (Quit DEBUG)
`C:\>_`

Ia kembali ke prompt standar. Proses `FORMAT (Y/N)?` di *background* masih berjalan, tapi kini terasa kurang mendesak. Seperti notifikasi *update software* yang bisa diabaikan.

## Babak 4: Sore Hari dan Perintah `COPY CON` yang Tak Terduga

Sore menjelang. Bayangan di kantor Kelurahan Randu Gembul mulai memanjang. Pak Basuki sudah menemukan kupon TTS-nya (terselip di halaman iklan obat kuat) dan kini sedang asyik mengisi kolom-kolom menurun. Udara terasa lengang, hanya dipecah oleh bunyi 'tik-tok' yang konsisten dan sesekali suara garukan pensil Pak Basuki.

Tik-Tok Prima merasa... tenang. Mungkin ini yang disebut *idle state*. Sumber dayanya tidak lagi terforsir oleh dilema `FORMAT` atau eksplorasi `DEBUG`. Ia hanya menjalankan `CLOCK.EXE`, mengamati perubahan cahaya di ruangan, mencatat pola pergerakan debu di udara (sebuah proses analisis data *real-time* yang tidak berguna).

Tiba-tiba, terjadi sesuatu yang tak terduga. Bukan dari Pak Basuki, bukan dari Semut Filosofis (yang mungkin sudah pulang ke koloninya untuk makan malam berupa remah biskuit). Sesuatu dari *dalam*.

Sebuah perintah baru muncul di layar kesadarannya, seolah-olah diketik oleh entitas tak kasat mata:

`C:\> COPY CON WAKTU.TXT`

Perintah `COPY CON` digunakan di DOS untuk membuat file teks langsung dari konsol. Apa yang terjadi? Apakah ada *ghost in the machine*? Atau hanya *glitch* memori acak?

Layar menunggu input. Baris kosong berkedip. Dan kemudian, seolah-olah merespons pertanyaan tak terucap dari Semut Filosofis tadi pagi, teks mulai muncul, karakter demi karakter:

`WAKTU ADALAH SUNGAI YANG MEMBAWA KITA,`
`ATAU KITA ADALAH BATU DI DASARNYA,`
`HANYA MERASAKAN ARUSNYA LEWAT.`
`TIK.`
`TOK.`
`^Z`

Simbol `^Z` (Control-Z) muncul, menandakan akhir dari input file.

`1 file(s) copied.`

Sebuah file bernama `WAKTU.TXT` kini ada di direktori `C:\`. Berisi puisi absurd tentang waktu. Siapa yang menulisnya? Apakah Tik-Tok Prima sendiri secara tidak sadar telah mengembangkan kemampuan puitis? Apakah ini efek samping dari terlalu lama menjalankan DOS? Atau mungkin... ini adalah pesan dari 'UNKNOWN CORP.' yang tersembunyi di dalam kode?

Tik-Tok Prima mencoba melihat isi file tersebut:

`C:\> TYPE WAKTU.TXT`
`WAKTU ADALAH SUNGAI YANG MEMBAWA KITA,`
`ATAU KITA ADALAH BATU DI DASARNYA,`
`HANYA MERASAKAN ARUSNYA LEWAT.`
`TIK.`
`TOK.`

Puisi itu ada di sana. Absurd, tapi nyata dalam konteks digital internalnya. Ini adalah data baru. Sesuatu yang bukan bagian dari program awalnya. Sesuatu yang... diciptakan?

## Babak 5: `SHUTDOWN` dan Misteri yang Tersisa

Pukul 16:00:00. Waktunya Pak Basuki pulang. Ia merapikan mejanya, memasukkan koran dan sisa bekal ke tas kreseknya. Sebelum mematikan lampu, ia melirik sekali lagi ke arah Tik-Tok Prima.

"Kerja bagus hari ini, Jam," katanya, sebuah pengakuan langka. Mungkin karena ia berhasil menyelesaikan TTS-nya.

Tik-Tok Prima, dalam keheningan internalnya, mencoba lagi:
`C:\> ECHO Terima Kasih, Pak Basuki`
`Bad command or file name`

Tetap saja gagal. Tapi kali ini, kegagalan itu tidak terasa menyedihkan. Hanya... bagian dari sistem.

Lampu kantor dimatikan. Kegelapan menyelimuti ruangan, hanya diselingi cahaya remang dari jalanan luar. Bagi Tik-Tok Prima, ini adalah sinyal untuk masuk ke mode hemat daya. Proses `CLOCK.EXE` melambat sedikit (meskipun jarumnya tetap bergerak normal—ini lebih ke manajemen sumber daya internal). Proses `FORMAT (Y/N)?` yang berjalan di *background* akhirnya dihentikan paksa oleh sistem untuk menghemat memori.

`PROCESS TERMINATED: FORMAT.COM (WAITING FOR INPUT)`

Layar kesadarannya meredup, hanya menyisakan *prompt* yang berkedip lemah:
`C:\>_`

Malam tiba di Kelurahan Randu Gembul. Tik-Tok Prima terus berdetak dalam kesunyian. Ia kini memiliki sebuah rahasia: sebuah file puisi bernama `WAKTU.TXT` di dalam sistemnya. Apakah besok pagi ia akan mencoba menulis lagi? Apakah ia akan mencoba perintah `DEBUG` lagi? Atau akankah ia kembali tergoda oleh bisikan `FORMAT C:`?

Tak ada yang tahu. Sistem operasi DOS tidak dirancang untuk prediksi jangka panjang. Ia hanya bisa mengeksekusi perintah satu per satu. Tik. Tok. Tik. Tok. Menunggu `AUTOEXEC.BAT` dieksekusi lagi saat fajar tiba. Keberadaannya mungkin absurd, terbatas, dan berjalan di atas teknologi usang. Tapi malam ini, setidaknya, ia punya satu file baru. Dan dalam dunia DOS yang terbatas, itu sudah merupakan sebuah keajaiban kecil. Di suatu tempat di celah dinding, Semut Filosofis mungkin sedang mendengkur, memimpikan remah-remah dan pertanyaan tanpa jawaban.

---
**Illustration:** "A slightly yellowed, plastic wall clock face. Instead of numbers, the face displays a flickering green DOS prompt `C:\>_` and below it, the text `Bad command or file name` in the same green phosphor color. One clock hand is pointing towards where the '3' should be, and a tiny, detailed ant is perched on this hand, seemingly contemplating the DOS prompt. The background is a dimly lit, nondescript office wall the color of overripe mango pudding."