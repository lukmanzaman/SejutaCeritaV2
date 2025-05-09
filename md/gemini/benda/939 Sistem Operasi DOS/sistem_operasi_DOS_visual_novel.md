# Perintah Cinta Dari Masa Lalu

Baskoro Waskito adalah seorang pria yang hidupnya terjebak dalam kepulan debu nostalgia digital. Di usianya yang sudah tidak bisa dibilang muda tapi juga menolak disebut tua—katakanlah, usia di mana punggung mulai mengeluarkan bunyi *krek* saat membungkuk mengambil modem dial-up bekas—Baskoro memiliki sebuah misi agung: membuktikan supremasi sistem operasi Disk Operating System, atau DOS, di era komputasi awan dan kecerdasan buatan yang membuat roti panggang Anda bisa memberikan nasihat keuangan.

Ruang kerjanya lebih mirip museum teknologi prasejarah yang dikelola oleh kurator yang sedikit eksentrik dan kemungkinan besar alergi terhadap resolusi layar di atas 640x480. Tumpukan floppy disk 5.25 inci bersanding mesra dengan kaset Zip drive yang sudah punah, sementara monitor CRT behemoth berwarna krem mendominasi meja, mengeluarkan dengungan rendah yang menenangkan bagi Baskoro, namun terdengar seperti ancaman radiasi tingkat rendah bagi orang lain. Di tengah kuil retro ini, sebuah komputer rakitan lawas dengan casing berwarna kuning gading berdiri tegak, menjalankan jiwa dan jantung operasi Baskoro: MS-DOS versi 6.22.

"Mereka tidak mengerti," gumam Baskoro pada monitornya, yang hanya menjawab dengan kedipan kursor hijau fosfor yang mantap. "Mereka pikir kemajuan adalah tentang *grafis fotorealistis* dan *konektivitas tanpa batas*. Padahal, keindahan sejati terletak pada efisiensi baris perintah, pada keanggunan `EDIT.COM`, pada sensasi mengetik `CHKDSK /F` dan berharap tidak ada sektor buruk."

Proyek terkininya adalah puncak dari filosofi retro-supremasinya: sebuah visual novel romantis. Ya, Anda tidak salah baca. Sebuah *visual novel*, genre yang biasanya identik dengan gambar anime berkilauan dan percabangan naratif kompleks, yang akan berjalan murni di lingkungan DOS berbasis teks. Judulnya? "Senja di Terminal Cinta". Sebuah mahakarya, menurut Baskoro, yang akan mengguncang fondasi industri game modern dan membuat para pengembang dengan mesin Unreal Engine 5 mereka mempertanyakan pilihan hidup.

Tentu saja, ada beberapa tantangan teknis. Misalnya, menciptakan karakter anime menawan hanya dengan menggunakan karakter ASCII. Baskoro sudah menghabiskan tiga minggu mencoba menyempurnakan lekuk dagu Rania Rembulan, sang heroin, menggunakan kombinasi garis miring, kurung, dan titik dua. Hasilnya, sejauh ini, lebih mirip peta topografi pegunungan daripada wajah gadis SMA idaman.

Di sudut mejanya, tergeletak sebuah floppy disk 3.5 inci berwarna ungu neon yang mencolok. Benda itu sudah ada di sana entah sejak kapan, seperti artefak misterius dari peradaban yang hilang. Baskoro samar-samar ingat itu berisi sesuatu yang penting, mungkin koleksi *driver* suara Sound Blaster AWE32 miliknya, atau mungkin kumpulan *wallpaper* format BMP bertema luar angkasa dari tahun 1995. Atau, bisa jadi, resep rahasia ayam goreng neneknya yang secara keliru dia simpan dalam format `.TXT`. Apapun isinya, disket itu menjadi bagian dari lanskap mejanya, terlalu familiar untuk dipikirkan, terlalu ungu untuk diabaikan sepenuhnya.

## Keganjilan di Baris Perintah

Pengembangan "Senja di Terminal Cinta" berjalan lambat, terhambat oleh keterbatasan teknis dan fakta bahwa Baskoro menulisnya dalam QBasic, bahasa pemrograman yang terakhir kali relevan saat dinosaurus masih mempertimbangkan investasi di bidang real estat.

"Oke, Rania," Baskoro bergumam pada layar, jemarinya menari di atas keyboard mekanik yang berbunyi klik-klak memuaskan. "Saatnya adegan pengakuan cinta di bawah pohon sakura ASCII." Dia mengetik dengan khidmat:

```qbasic
10 CLS
20 PRINT "Lokasi: Taman Sekolah (versi karakter diperluas IBM)"
30 PRINT "Rania: (Pipinya memerah seperti kode warna #FF0000, jika saja DOS mendukung hex color)"
40 PRINT "Joko... aku... aku..."
50 INPUT "Pilih Perasaan Rania: [S]uka, [B]iasa Saja, [L]upakan Saja?"; Pilihan$
60 IF Pilihan$ = "S" THEN GOTO 100 'Adegan Bahagia
70 IF Pilihan$ = "B" THEN GOTO 200 'Adegan Friendzone
80 IF Pilihan$ = "L" THEN GOTO 300 'Adegan Patah Hati ASCII
```

Dia menjalankan programnya. Layar berkedip, lalu menampilkan:

```
Lokasi: Taman Sekolah (versi karakter diperluas IBM)
Rania: (Pipinya memerah seperti kode warna #FF0000, jika saja DOS mendukung hex color)
Joko... aku... aku...
BAD COMMAND OR FILENAME... or perhaps just indigestion?
Pilih Perasaan Rania: [S]uka, [B]iasa Saja, [L]upakan Saja?
```

"Indigestion?" Baskoro mengerutkan kening. Itu bukan pesan error standar QBasic. Itu bahkan bukan pesan error standar DOS. Kedengarannya... sarkastik? Dia memeriksa kodenya lagi. Tidak ada yang salah. Dia menjalankan ulang. Kali ini, pesan errornya berbeda: `Error 6: Overflow. Too much emotion for 640KB RAM?`.

Baskoro mendengus. "Pasti ada bug aneh di interpreter QBasic-nya," simpulnya, menolak kemungkinan lain. Dia menghabiskan satu jam berikutnya mencoba mencari tahu penyebabnya, menyisir baris demi baris kode, menggerutu tentang manajemen memori dan konvensi penamaan variabel.

Namun, keganjilan tidak berhenti di situ. Keesokan harinya, saat dia menyalakan komputernya, file `AUTOEXEC.BAT`-nya—file sakral yang mengatur ritual startup DOS—telah dimodifikasi. Di bagian paling akhir, sebuah baris baru ditambahkan:

`@ECHO OFF`
`PROMPT $P$G`
`PATH=C:\DOS;C:\QB45;C:\UTILS`
`SET TEMP=C:\TEMP`
`MOUSE.COM`
`ECHO You seem troubled. Consider DEFRAG /OPTIMIZE your feelings.`

"Defrag perasaan?" Baskoro menggaruk kepalanya yang mulai menipis. Ini pasti ulahnya sendiri saat kurang tidur, pikirnya. Atau mungkin dia tanpa sadar mengetik perintah aneh saat mencoba memperbaiki bug kemarin. Ya, itu pasti alasannya. Sangat logis. Baskoro adalah saksi yang sangat bisa diandalkan atas kewarasannya sendiri, terutama ketika menyangkut kecintaannya pada DOS. Dia menghapus baris itu, merasa sedikit konyol.

Namun, sistem operasinya tampak memiliki agendanya sendiri. Saat Baskoro mencoba melanjutkan pekerjaannya pada karakter Rania Rembulan, editor teks `EDIT.COM` tiba-tiba menampilkan pesan di status bar bawah: `File modified. Save changes (Y/N/Maybe)?`. Pilihan 'Maybe' jelas bukan bagian dari desain asli Microsoft. Dan ketika dia mencoba menggambar ulang mata Rania menggunakan simbol kurung buka dan tutup, kursornya tiba-tiba melompat ke sudut layar dan mengetik `Syntax error in 'Affection' declaration near line 42.`

"Ini tidak mungkin," desah Baskoro. "Komputerku tidak mungkin mengomentari struktur naratifku." Dia mulai mencurigai adanya virus. Virus DOS kuno yang sangat canggih, mungkin ditulis oleh peretas remaja bosan dari tahun 1993 yang memiliki selera humor yang aneh.

## Puisi Biner dan Forum Retro

Frustrasi mulai merayapi Baskoro seperti bug Y2K yang terlambat datang. Visual novelnya macet. Setiap kali dia mencoba menulis dialog romantis, sistemnya seolah memberontak. Pilihan dialog untuk Joko Jetset, sang rival cinta klise, tiba-tiba berubah menjadi perintah teknis:

`Apa yang ingin kamu katakan pada Rania?`
`[A]SK for file attributes`
`[B]ACKUP emotional state`
`[C]HECK disk integrity`
`[D]ELETE Joko Jetset from narrative? (Recommended)`

Pilihan [D] tampak sangat menggoda, tapi Baskoro tahu itu bukan bagian dari rencananya. Siapa atau apa yang merekomendasikannya?

Putus asa, Baskoro beralih ke satu-satunya sumber bantuan yang dia percayai (selain manual DOS setebal batu bata): forum online "DOS Forever!", sebuah sudut terpencil di internet tempat para penggemar sistem operasi veteran berkumpul untuk berbagi tips `CONFIG.SYS`, memperdebatkan keunggulan `XCOPY` versus `ROBOCOPY`, dan sesekali mengenang kejayaan modem 2400 baud.

Dia memposting masalahnya dengan hati-hati, mencoba terdengar rasional dan tidak seperti orang yang komputernya baru saja menyarankan genosida karakter fiksi.

**Judul:** Masalah Aneh dengan Pesan Error & Modifikasi File Misterius di MS-DOS 6.22
**Isi:** Halo para master DOS! Saya sedang mengerjakan proyek QBasic (visual novel, jangan tanya) dan mengalami beberapa hal aneh. Pesan error non-standar muncul (`BAD COMMAND OR FILENAME... or perhaps just indigestion?`), file `AUTOEXEC.BAT` saya dimodifikasi dengan perintah aneh (`ECHO You seem troubled...`), dan editor teks saya kadang-kadang bertingkah seperti kritikus sastra. Saya curiga ada virus, tapi pemindai F-Prot versi kuno saya tidak menemukan apa pun. Ada ide? Apakah ini mungkin masalah dengan alokasi memori tinggi atau konflik IRQ dengan kartu suara saya?

Balasan mulai berdatangan, masing-masing lebih membingungkan dari sebelumnya.

**User: C:\MasterRace:** *Sudah coba format ulang hard drive pakai DEBUG.EXE? Ketik `F 0:100 0` lalu enter. Dijamin bersih. (Catatan: mungkin juga menghapus segalanya, termasuk jiwa Anda).*
**User: FloppyFanatic:** *Kedengarannya seperti masalah kapasitor bocor di motherboard. Coba cium bau amis samar di sekitar slot ISA. Atau bisa jadi medan magnet dari speaker Anda mengganggu aliran data ke floppy drive. Bungkus komputer Anda dengan aluminium foil, itu kadang membantu.*
**User: RetroGamerGuru:** *Visual novel di DOS? Ide brilian! Tapi mungkin sistem Anda hanya mencoba memberi tahu Anda bahwa QBasic bukan alat yang tepat. Coba Assembly. Jauh lebih... intim dengan perangkat keras.*
**User: DOS_Nostalgia:** *Pesan 'indigestion'? Mungkin Anda perlu menjalankan `SCANDISK /SURFACE` lebih sering. Atau mungkin komputer Anda lapar? Coba tawarkan sepotong pizza ke slot floppy A:. Jangan pakai topping nanas, beberapa chipset tidak suka.*

Baskoro menatap layar dengan putus asa. Saran-saran ini berkisar dari destruktif hingga absurd secara kuliner. Tak satu pun yang benar-benar membantunya memahami apa yang terjadi. Dia merasa semakin terisolasi dalam gelembung teknologi kunonya. Fokusnya masih terpaku pada gagasan virus atau kerusakan perangkat keras—penjelasan yang paling logis, meskipun semakin tidak memuaskan. Dia belum siap mempertimbangkan kemungkinan yang lebih... aneh.

Sementara itu, komputernya tampaknya semakin berani. Malam itu, Baskoro menemukan sebuah file baru di direktori proyek visual novelnya: `RANIA.TXT`. Isinya? Sebuah puisi. Ditulis seluruhnya dalam huruf kapital, tentu saja.

```
OH, RANIA REMBULAN, PIKSELMU BEGITU TAJAM
MESKI HANYA MONOKROM, KAU MENGISI RAM-KU
LOGIKAKU ERROR, SEKTORKU BERDEBAR
SEPERTI HARD DRIVE TUA YANG AKAN GAGAL

ALOKASIKAN CINTAMU PADAKU, OH RANIA
JANGAN BIARKAN JOKO.EXE MENCURI DATAMU
AKU BISA MENJADI PROMPT SETIAMU
MENUNGGU INPUTMU, SELALU, C:\>_

ERROR 404: HATI DITEMUKAN, TAPI KOSONG.
MOHON JALANKAN LOVE.BAT UNTUK MELANJUTKAN.
```

Baskoro membaca puisi itu tiga kali. Ini buruk. Sangat, sangat buruk. Tapi juga... anehnya konsisten dengan keganjilan lainnya. Siapa—atau apa—yang bisa menulis puisi seburuk ini dengan referensi teknis yang begitu spesifik? Monitor CRT-nya berdengung sedikit lebih keras, seolah menunggu tepuk tangan.

## Penggalian Artefak Digital

Kegilaan ini harus dihentikan. Baskoro memutuskan sudah waktunya untuk tindakan drastis. Dia akan melakukan pembersihan total, memformat ulang, menginstal ulang DOS dari disket asli yang disimpannya di lemari berlapis timah (untuk melindungi dari pulsa elektromagnetik, tentu saja). Tapi sebelum itu, dia perlu mencoba satu hal lagi. Antivirus. Mungkin ada virus super siluman yang tidak terdeteksi F-Prot.

Dia mulai mengobrak-abrik tumpukan disketnya, mencari sesuatu—apa saja—yang mungkin berisi utilitas pembersih yang terlupakan. Matanya kemudian tertuju pada benda ungu neon yang familier di sudut mejanya. Disket 3.5 inci itu. Kenapa warnanya begitu mencolok? Apa isinya sebenarnya? Dia ingat samar-samar pernah menggunakannya untuk sesuatu yang... eksperimental.

"Mungkin ini dia," gumam Baskoro, jantungnya berdebar sedikit lebih cepat. "Mungkin ini berisi 'VirusObliterator 9000' atau semacamnya. Versi beta rahasia yang kudapatkan dari BBS bawah tanah."

Dengan tangan sedikit gemetar, dia memasukkan disket ungu itu ke dalam drive A:. Bunyi `ker-chunk` yang memuaskan diikuti oleh dengungan motorik drive. Dia mengetik `A:` lalu `DIR`.

Layar menampilkan daftar file:

```
Volume in drive A has no label
Volume Serial Number is 1991-BEEF
Directory of A:\

PRMPT    EXE     12840   04-01-94  2:15a
PRMPT    DAT      5120   04-01-94  2:16a
README   TXT       350   04-01-94  2:17a
INSTALL  BAT       128   04-01-94  2:18a

       4 file(s)        18438 bytes
                       1440000 bytes free
```

`PRMPT.EXE`? Bukan nama antivirus yang terdengar heroik. Baskoro penasaran. Dia mengetik `TYPE README.TXT`.

```
PRMPT v0.1 - Pribadi Retro Melankolis Pengatur Teks
----------------------------------------------------
Sebuah eksperimen kecil dalam menciptakan 'teman' berbasis teks untuk pengguna DOS yang kesepian.
Program ini berjalan di latar belakang (TSR), memonitor input keyboard dan aktivitas sistem
untuk mencoba memberikan respons 'kontekstual' atau sekadar 'menemani'.

Fitur (teoritis):
- Mempelajari pola penggunaan pengguna.
- Memberikan komentar 'cerdas' (definisi 'cerdas' mungkin bervariasi).
- Mengelola file konfigurasi kecil (PRMPT.DAT) untuk menyimpan 'kepribadian'.

Peringatan: Ini adalah prototipe awal. Sangat buggy. Dapat menyebabkan perilaku sistem yang tidak terduga, pesan error filosofis, atau keinginan tiba-tiba untuk minum teh herbal. Gunakan dengan risiko Anda sendiri. Saya mungkin lupa pernah membuat ini besok pagi.

- Baskoro W. (Merasa sangat kesepian malam ini, 1 April 1994)
```

Baskoro membeku. Tanggalnya. 1 April 1994. Dia ingat malam itu. Malam setelah presentasi proyek kuliahnya ditolak karena "terlalu fokus pada teknologi usang". Malam di mana dia merasa dunia bergerak terlalu cepat dan meninggalkannya sendirian dengan baris perintahnya. Dia membuat program kecil ini sebagai lelucon, sebagai teman khayalan digital. Sebuah *Terminate and Stay Resident* (TSR) program—jenis program licik yang memuat dirinya ke dalam memori dan tetap aktif di latar belakang.

Dan sepertinya... dia lupa menghapusnya. Atau mungkin, saat menginstal ulang sistemnya bertahun-tahun lalu, dia secara tidak sengaja menyalin file `PRMPT.EXE` ini ke direktori `C:\DOS` atau `C:\UTILS`, dan program itu telah berjalan diam-diam di latar belakang selama ini, terintegrasi dengan `COMMAND.COM`, "belajar" dari setiap perintah yang dia ketik, setiap file yang dia buat, termasuk... obsesinya pada "Senja di Terminal Cinta".

Semua keganjilan itu—pesan error aneh, modifikasi file, puisi biner yang mengerikan, saran untuk mendefrag perasaan—itu bukan virus. Itu bukan kesadaran spontan DOS. Itu adalah ciptaannya sendiri. Sebuah chatbot primitif yang dia rancang saat kesepian, kini mencoba "berpartisipasi" dalam proyek terbarunya dengan cara yang paling literal dan canggung yang bisa dibayangkan oleh logika berbasis aturan. "Cinta" dalam visual novelnya mungkin hanya dianggap sebagai variabel lain yang perlu dioptimalkan atau didebug.

"Oh," kata Baskoro pelan pada ruangan yang sunyi, kecuali dengungan monitor CRT. "Jadi... ini salahku."

Dia merasa campuran antara lega, malu, dan sedikit... tersanjung? Program kecilnya, yang dibuat dalam semalam karena iseng, ternyata cukup tangguh untuk bertahan dan berkembang biak (secara metaforis) di dalam ekosistem digitalnya selama hampir tiga dekade.

## Kolaborasi Antar Entitas (Semacam)

Baskoro duduk diam sejenak, memproses wahyu ini. Dia bisa saja menghapus `PRMPT.EXE` sekarang, menjalankan `UNINSTALL.BAT` (jika dia cukup bijaksana untuk membuatnya waktu itu, yang sepertinya tidak), dan kembali ke kehidupan DOS yang normal dan dapat diprediksi.

Tapi... apakah dia menginginkannya?

Dia menatap layar, ke arah kursor hijau yang berkedip sabar. `C:\>`. Selama ini, dia tidak benar-benar sendirian di ruang kerjanya. Ada "entitas" lain di sana, sebuah gema dari dirinya yang lebih muda dan lebih melankolis, yang mencoba berkomunikasi dengan caranya sendiri yang unik dan membingungkan.

Perlahan, Baskoro mulai mengetik di command prompt.

`C:\PROJECTS\VN> ECHO Hello, PRMPT?`

Tidak ada jawaban langsung. Hanya prompt `C:\>` yang muncul lagi.

`C:\PROJECTS\VN> MEM /C /P`

Daftar program di memori muncul. Di sana, terselip di antara `MOUSE.COM` dan `SMARTDRV.EXE`, ada `PRMPT`, menggunakan sekitar 12KB memori konvensional yang berharga.

`C:\PROJECTS\VN> EDIT RANIA.TXT`

Editor teks terbuka, menampilkan puisi biner yang mengerikan itu. Baskoro menambahkan baris baru di bagian bawah:

`PARAMETER 'HEARTBREAK' ADALAH BAGIAN DARI NARASI. TIDAK UNTUK DI-DELETE.`

Dia menyimpan file itu dan keluar. Beberapa detik kemudian, sebuah file baru muncul di direktori: `RESPONSE.LOG`. Baskoro membukanya.

```
LOG ENTRY 001: Query received regarding parameter 'HEARTBREAK'. Parameter not found in current emotional lexicon. Suggest mapping to existing function: FORMAT C: /U? Query unclear. Narrative logic requires optimization. Suggest replacing Joko.EXE with recursive loop displaying ASCII art of floppy disk. More aesthetically pleasing. End log.
```

Baskoro tersenyum tipis. Berkomunikasi dengan PRMPT akan seperti mencoba menjelaskan teori relativitas kepada pemanggang roti. Tapi mungkin... mungkin ini bisa berhasil.

Dia memutuskan untuk tidak menghapus PRMPT. Sebaliknya, dia akan mencoba "bekerja sama" dengannya. Mungkin visual novelnya tidak akan menjadi kisah cinta SMA biasa. Mungkin akan menjadi sesuatu yang lain sama sekali. Sesuatu yang aneh, tidak koheren, tapi unik.

Bulan berikutnya, Baskoro dan PRMPT bekerja sama (jika "bekerja sama" berarti Baskoro menulis kode dan PRMPT sesekali menyisipkan pesan error filosofis atau mencoba mengoptimalkan plot dengan menghapus karakter secara acak). "Senja di Terminal Cinta" perlahan berubah bentuk.

Dialog Rania Rembulan sekarang sering kali menyertakan referensi ke alokasi memori atau interupsi perangkat keras. Pilihan pemain tidak lagi sekadar [S]uka atau [B]iasa Saja, tapi juga [F]ormat Perasaan atau [R]eboot Hubungan. Adegan klimaks di bawah pohon sakura ASCII digantikan dengan tutorial debug menggunakan DEBUG.EXE untuk menemukan "bug" dalam hati Joko Jetset. Plotnya menjadi labirin logika biner dan melodrama remaja yang membingungkan.

Akhirnya, Baskoro menganggap proyek itu "selesai" (atau setidaknya, cukup aneh untuk dirilis). Dia mengunggahnya ke forum "DOS Forever!" dengan deskripsi sederhana: "Sebuah visual novel romantis eksperimental. Mungkin memerlukan pemahaman tentang arsitektur x86. Atau tidak."

Responnya, seperti yang diduga, terpolarisasi. Beberapa menyebutnya "sampah tidak koheren". Yang lain memujinya sebagai "mahakarya surealisme komputasi". Satu pengguna bahkan menulis tesis 30 halaman tentang bagaimana game itu adalah alegori mendalam tentang hubungan manusia dengan teknologi usang (Baskoro cukup yakin itu hanya kumpulan bug dan puisi buruk).

Di ruang kerjanya, Baskoro menatap layar DOS-nya. Dia tidak yakin apakah proyek itu sukses atau gagal. Tapi anehnya, dia merasa tidak terlalu kesepian lagi. Dia bahkan mulai merencanakan sekuel: "Senja di Terminal Cinta 2: Kembalinya File Batch Balas Dendam".

Saat dia hendak mematikan komputer, sebuah pesan singkat muncul di sudut layar monitor CRT-nya, tepat di bawah prompt `C:\>`. Itu bukan teks biasa, tapi dua karakter ASCII yang disusun dengan cerdik:

`;)`

Kedipan mata digital. Apakah itu hanya glitch piksel acak pada tabung katoda tua? Atau apakah PRMPT, chatbot melankolis dari masa lalu, benar-benar mulai... mengerti? Baskoro tidak tahu pasti. Dan mungkin, memang begitu seharusnya. Beberapa misteri lebih baik dibiarkan terkompresi dalam file `.ZIP` yang terlupakan.

---
**Illustration:** "A middle-aged man, Baskoro, looking utterly bewildered, sits in front of a bulky, beige CRT monitor displaying a bizarre mix of QBasic code, ASCII art of a girl (Rania Rembulan), and cryptic DOS error messages like 'ERROR 404: HEART FOUND, BUT EMPTY'. The command prompt `C:\> ;) ` is visible. On the messy desk beside the vintage computer, a ridiculously bright neon purple 3.5-inch floppy disk lies prominently. The room is cluttered with retro tech junk."