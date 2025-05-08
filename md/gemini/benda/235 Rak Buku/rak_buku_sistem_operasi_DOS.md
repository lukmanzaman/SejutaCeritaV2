# Balada Layar Hitam dan Sampul Kusam

Di sudut paling berdebu Perpustakaan Aksara Kuno, Kota Kertas Kusut, berdirilah sebuah entitas yang menentang logika arsitektur dan teknologi informasi sekaligus: Raksa Pustaka 386SX. Ini bukan rak buku biasa. Ia terbuat dari kayu jati purba yang entah bagaimana disuntik dengan silikon dan kabel-kabel pipih berwarna pelangi kusam, dilengkapi sebuah papan ketik QWERTY berwarna krem yang menguning dan sebuah layar monokrom kecil yang menampilkan kursor berkedip-kedip menantang (`C:\>_`). Raksa Pustaka 386SX adalah satu-satunya rak buku di dunia, sejauh yang diketahui Pak Tikno Ketik Cepat, yang beroperasi menggunakan sistem operasi Disk Operating System, atau DOS, versi modifikasi khusus perpustakaan.

## ## Bab I: Panggilan Pagi dan Perintah `DIR`

Pagi itu dimulai seperti pagi-pagi lainnya bagi Pak Tikno. Ia meniup debu dari papan ketik Raksa Pustaka 386SX, menyeduh kopi tubruk yang lebih kental dari oli gardan, lalu duduk di kursi reyotnya. Layar monokrom berkedip menyambutnya.

"Selamat pagi, Raksa," gumam Pak Tikno, jemarinya mulai menari di atas tuts yang agak lengket.

`C:\> DATE`
Ia menekan Enter. Layar menampilkan tanggal yang salah—selalu salah tiga bulan dan dua hari. Pak Tikno menghela napas. Mengatur tanggal di Raksa Pustaka 386SX adalah perjuangan sia-sia; rak itu sepertinya memiliki kalendernya sendiri, mungkin berdasarkan siklus migrasi rayap atau fase bulan kertas.

`C:\> TIME`
Enter. Waktu juga salah, tertinggal sekitar tujuh belas menit. "Sudah kuduga," gumamnya lagi. Ia tidak pernah benar-benar tahu mengapa rak buku membutuhkan informasi waktu dan tanggal, tapi manual pengguna setebal batu bata (yang tersimpan *di dalam* rak itu sendiri, tentu saja, dan hanya bisa diakses dengan perintah `TYPE MANUAL.TXT | MORE`) bersikeras itu penting.

Tugas pertama hari ini: menemukan sebuah buku langka pesanan seorang kolektor eksentrik dari seberang samudra yang berkomunikasi hanya melalui kartu pos bergambar capung. Judulnya: "Panduan Merajut Kaus Kaki untuk Flamingo".

Pak Tikno mulai mengetik.
`C:\> CD BUKU\LANGKA\FAUNA_ANEH`
Enter. Terdengar suara *klik* mekanis dari dalam rak, diikuti bunyi *zrrrt* pelan seolah sebuah lengan robot mini sedang menggeser sesuatu.

`C:\BUKU\LANGKA\FAUNA_ANEH> DIR KAUSKAKI*.TXT /P`
Enter. Pak Tikno menggunakan wildcard `*` dan ekstensi `.TXT` karena begitulah cara Raksa Pustaka 386SX mengindeks judul buku—setiap buku dianggap sebagai file teks. `/P` ditambahkan agar daftar buku ditampilkan halaman per halaman, karena terkadang daftarnya bisa sepanjang Sungai Kapuas versi digital.

Layar berkedip.
`Mencari KAUSKAKI*.TXT di C:\BUKU\LANGKA\FAUNA_ANEH...`
`KAUSKAKI_FLAMINGO_RAJUTAN.TXT 1.2MB 03-11-1992`
`KAUSKAKI_UNGGAS_AIR_POLA.TXT 850KB 01-01-1990`
`KAUSKAKI_BURUNG_UNTUK_PEMULA.TXT 2.1MB 15-07-1993`

`Tekan sembarang tombol untuk melanjutkan...`

"Aha! Itu dia!" seru Pak Tikno. `KAUSKAKI_FLAMINGO_RAJUTAN.TXT`. Ukuran 1.2MB itu mencurigakan besar untuk sebuah buku panduan merajut, tapi di dunia Raksa Pustaka 386SX, ukuran file lebih sering mencerminkan berat fisik buku atau tingkat kerumitan plotnya daripada jumlah kata sebenarnya.

Ia mengetik perintah berikutnya untuk mengetahui lokasi fisik buku tersebut.
`C:\BUKU\LANGKA\FAUNA_ANEH> ATTRIB +R KAUSKAKI_FLAMINGO_RAJUTAN.TXT`
Perintah ini seharusnya membuat buku itu "Read-Only", yang dalam bahasa Raksa Pustaka berarti "Jangan dipindahkan atau dipinjamkan tanpa otorisasi tingkat tinggi". Tapi efek samping yang lebih berguna adalah Raksa Pustaka biasanya akan mengeluarkan bunyi *bip* khusus dari lokasi buku itu berada.

Namun, kali ini tidak ada bunyi *bip*. Layar malah menampilkan pesan aneh:
`File not found - KAUSKAKI_FLAMINGO_RAJUTAN.TXT`
`C:\BUKU\LANGKA\FAUNA_ANEH>_`

Pak Tikno mengerutkan kening. "Tidak ditemukan? Tapi `DIR` tadi menemukannya?" Ia mencoba lagi.
`C:\BUKU\LANGKA\FAUNA_ANEH> DIR KAUSKAKI_FLAMINGO_RAJUTAN.TXT`
Enter.
`Volume in drive C is RAKSA_PUSTAKA`
`Volume Serial Number is 1992-0817`
`File Not Found`

Ini aneh. Sangat aneh. Seolah buku itu ada dalam direktori tapi tidak ada saat dicari spesifik. Seperti Schrödinger's Book. Pak Tikno mulai curiga. Jangan-jangan... ini ada hubungannya dengan Ibu Retno?

## ## Bab II: Modernisasi Paksa dan Ancaman GUI

Ibu Retno Digitari adalah kepala divisi "Transformasi Digital dan Pengalaman Pengguna Holistik" di Perpustakaan Aksara Kuno. Posisinya baru diciptakan tiga bulan lalu, dan target utamanya adalah Raksa Pustaka 386SX. Bagi Ibu Retno, rak buku yang dijalankan dengan DOS adalah sebuah aib teknologi, sebuah fosil digital yang harus segera "di-Windows-kan", atau lebih baik lagi, "di-Cloud-kan".

"Pak Tikno!" Suara melengking Ibu Retno memecah keheningan perpustakaan yang biasanya hanya diusik oleh suara ketikan Pak Tikno dan desahan lembut halaman buku yang dibalik. Ibu Retno muncul dari balik rak ensiklopedia, membawa sebuah tablet mengkilap dan senyum yang terlalu lebar.

"Selamat pagi, Ibu Retno," jawab Pak Tikno, berusaha menyembunyikan kekesalannya. "Ada yang bisa saya bantu? Mungkin mencari direktori `/WINDOWS` di Raksa Pustaka? Saya jamin tidak ada."

Ibu Retno mengabaikan sindiran itu. "Pak Tikno, saya hanya ingin mengabarkan kemajuan proyek 'Raksa Reborn'. Tim saya sudah berhasil membuat *emulator* antarmuka grafis yang bisa berjalan di atas sistem kuno rak itu! Bayangkan, Pak Tikno, *drag and drop* untuk mencari buku! Ikon folder yang lucu! Tidak perlu lagi mengetik perintah kriptik!"

Pak Tikno bergidik. Membayangkan ikon keranjang sampah untuk menghapus buku secara permanen membuatnya mual. "Ibu Retno, dengan segala hormat, Raksa Pustaka ini punya caranya sendiri. Perintah DOS itu bukan sekadar instruksi, itu... percakapan. Rak ini merespons nuansa perintah. `COPY`, `XCOPY`, `DISKCOPY`—semuanya punya efek berbeda pada bagaimana buku itu disalin atau dipindahkan. Antarmuka grafis hanya akan membuatnya bingung."

"Bingung?" Ibu Retno tertawa kecil. "Pak Tikno, ini rak buku, bukan filsuf pemurung. Ini soal efisiensi! Saya sudah mengajukan proposal untuk instalasi besok pagi. Kita akan mulai dengan mem-backup seluruh 'hard drive'-nya."

Pak Tikno memucat. "Mem-backup? Maksud Ibu... menyalin semua buku?"

"Tentu saja! Ke server Cloud Kertas Awan kita. Lalu kita format ulang 'drive C:' milik Raksa Pustaka dan instal sistem baru."

`C:\> FORMAT C:`
Pesan itu tiba-tiba muncul di layar Raksa Pustaka, seolah rak itu mendengar percakapan mereka dan menyuarakan ketakutannya. Kursor berkedip menunggu konfirmasi `(Y/N)?`.

Pak Tikno buru-buru menekan `N` dan Enter. "Lihat? Dia tidak setuju!"

Ibu Retno mendengus. "Itu pasti hanya glitch acak, Pak Tikno. Atau mungkin... Anda yang mengetiknya?" Ia menatap curiga pada jari-jari Pak Tikno yang melayang di atas keyboard.

"Saya tidak..." Pak Tikno memulai, tapi Ibu Retno sudah berbalik.

"Besok pagi, Pak Tikno. Siapkan diri Anda untuk masa depan!" Ia melangkah pergi, meninggalkan Pak Tikno dengan Raksa Pustaka yang layarnya kini menampilkan pesan baru yang sama sekali tidak membantu: `Bad command or file name`.

Pak Tikno menghela napas panjang. Buku Flamingo hilang dari indeks, dan ancaman format C: mengintai. Ini akan jadi hari yang panjang. Ia harus menemukan buku itu sebelum Ibu Retno mengubah Raksa Pustaka menjadi sekadar pajangan furnitur pintar yang membosankan. Mungkin buku Flamingo itu sendiri kuncinya? Legenda mengatakan buku itu berisi lebih dari sekadar pola rajutan. Ada yang bilang isinya kode cheat untuk Raksa Pustaka. Ada juga yang bilang isinya resep sambal terasi paling legendaris se-Kota Kertas Kusut.

## ## Bab III: Penyelidikan Berbasis Teks dan Rayap Literer

Pak Tikno memutuskan untuk melakukan penyelidikan mendalam. Jika `DIR` dan `ATTRIB` gagal, mungkin ada cara lain. Ia teringat sebuah perintah obskur yang jarang digunakan: `CHKDSK`. Biasanya digunakan untuk memeriksa integritas disket atau hard drive, tapi pada Raksa Pustaka, perintah ini kadang bisa mengungkap anomali fisik.

`C:\> CHKDSK /F`
Enter. Parameter `/F` berarti "Fix errors on the disk". Pak Tikno tidak yakin apa artinya "memperbaiki eror" pada rak buku fisik, tapi ia berharap yang terbaik. Mungkin mengencangkan sekrup yang kendor atau meluruskan buku yang miring.

Raksa Pustaka mulai berderak dan bergemeletuk lebih keras dari biasanya. Layar menampilkan serangkaian pesan yang bergerak cepat:
`Checking file allocation table...`
`Lost allocation unit found in chain 14578.`
`Convert lost chain to file (Y/N)?`

Pak Tikno ragu. "Lost chain"? Rantai yang hilang? Apa ini terkait dengan buku Flamingo? Ia mengetik `Y` dan Enter.

`Checking directory structure...`
`Invalid entry found in \BUKU\LANGKA\FAUNA_ANEH.`
`Entry points to cluster 0. Truncate entry (Y/N)?`

"Cluster 0? Entri tidak valid?" gumam Pak Tikno. Ini semakin aneh. Ia mengetik `Y` lagi.

Proses berlanjut dengan serangkaian pesan serupa, memperbaiki "cross-linked files" (yang mungkin berarti dua buku saling menempel halamannya?) dan "invalid sub-directory entries" (mungkin sekat rak yang posisinya salah?). Akhirnya, proses selesai.

`CHKDSK found errors and fixed them.`
`1,258,496 bytes total disk space` (Ini mungkin kapasitas total rak dalam satuan buku?)
`88,450 bytes in 3 hidden books` (Buku tersembunyi? Menarik.)
`45,056 bytes in 12 directories`
`1,115,670 bytes in 587 user books`
`9,320 bytes available on disk` (Hanya tersisa ruang untuk beberapa buku tipis?)

`C:\>_`

Pak Tikno mencoba lagi mencari buku Flamingo.
`C:\> CD BUKU\LANGKA\FAUNA_ANEH`
`C:\BUKU\LANGKA\FAUNA_ANEH> DIR KAUSKAKI*.TXT`
Enter.

Layar menampilkan hasil yang sama seperti sebelumnya. Buku itu terdaftar.
`C:\BUKU\LANGKA\FAUNA_ANEH> ATTRIB +R KAUSKAKI_FLAMINGO_RAJUTAN.TXT`
Enter.

Kali ini, terdengar bunyi *bip* lembut, tapi bukan dari dalam rak. Bunyi itu datang dari... bawah rak. Pak Tikno membungkuk, menyingkirkan tumpukan majalah teknologi lawas (dengan sampul bergambar disket 5.25 inci). Di sana, terjepit di antara kaki rak dan lantai ubin yang retak, ada sebuah buku bersampul merah muda pudar dengan gambar flamingo memakai kaus kaki berpola aneh.

"Astaga! Dia... jatuh?" Pak Tikno mengambil buku itu. Sampulnya sedikit lecet, dan ada jejak seperti serbuk kayu halus di dekatnya. Ia membuka halaman pertama. Judulnya memang "Panduan Merajut Kaus Kaki untuk Flamingo". Tapi di bawah judul, ada tulisan tangan kecil menggunakan pensil: `P.S. Jika indeks rusak, coba perintah FDISK /MBR`.

`FDISK /MBR`? Perintah itu untuk memperbaiki Master Boot Record! Apa hubungannya dengan rak buku? Pak Tikno menggelengkan kepala. Ini pasti lelucon dari pustakawan sebelumnya, yang terkenal eksentrik dan suka meninggalkan catatan aneh di dalam buku. Konon, pustakawan itu menghilang secara misterius setelah mencoba menghubungkan Raksa Pustaka ke mesin faksimili. Ada rumor ia berubah menjadi serangkaian bunyi *bip* modem dan kini menghantui saluran telepon perpustakaan (yang ini mungkin menjelaskan mengapa tagihan telepon selalu membengkak).

Tapi kemudian Pak Tikno melihat sesuatu yang lain di dekat tempat buku itu jatuh. Lubang kecil di kaki kayu rak, dan jejak serbuk kayu yang lebih banyak. Ia berlutut, mengamati lebih dekat. Ada jalur kecil serbuk kayu mengarah ke bawah rak.

"Jangan-jangan..." Ia teringat pesan `CHKDSK` tentang "lost allocation units" dan "invalid entries". Mungkinkah penyebabnya bukan glitch digital, tapi... biologis?

Dengan hati-hati, Pak Tikno menggeser sedikit bagian bawah rak. Dan di sanalah ia melihatnya. Seekor rayap gemuk berwarna pucat sedang menggerogoti kabel pipih berwarna abu-abu yang terhubung ke salah satu papan sirkuit di dasar rak. Di sebelahnya, ada tumpukan kecil serbuk kayu yang bentuknya samar-samar menyerupai... disket 3.5 inci?

"Rayap Literer!" bisik Pak Tikno. Spesies langka yang konon hanya memakan selulosa dari kertas buku *dan* silikon dari komponen elektronik tua. Rayap ini tidak hanya merusak struktur fisik rak, tapi sepertinya juga mengganggu aliran data, menyebabkan "kerusakan" pada sistem file Raksa Pustaka. Buku Flamingo tidak hilang dari indeks secara digital, tapi secara fisik terlepas dari sistem karena koneksi datanya (entah bagaimana itu bekerja) terputus oleh aktivitas sang rayap.

## ## Bab IV: Konfrontasi Final dan Perintah `COPY CON`

Tepat saat Pak Tikno merenungkan cara terbaik menangani hama tekno-biologis ini (semprotan serangga atau perintah `DEBUG`?), Ibu Retno kembali, kali ini bersama dua teknisi berseragam biru membawa laptop dan sekotak kabel jaringan.

"Waktunya upgrade, Pak Tikno!" seru Ibu Retno riang. "Kami akan mulai dengan proses backup sekarang."

"Tunggu!" cegah Pak Tikno, berdiri sambil memegang buku Flamingo. "Masalahnya bukan pada DOS-nya, Ibu Retno. Masalahnya ada di sini!" Ia menunjuk ke arah rayap yang kini tampak kekenyangan dan bergerak lamban.

Ibu Retno mendekat, mengernyit. "Apa itu? Kecoa?"

"Bukan. Itu Rayap Literer. Dia menggerogoti kabel data internal Raksa Pustaka. Itulah penyebab glitch dan buku yang 'hilang'."

Salah satu teknisi mencondongkan tubuh. "Wah, ini jenis *Isoptera Siliconivora*? Langka sekali! Terakhir terlihat di gudang arsip Museum Komputer Antik."

Ibu Retno tampak tidak terkesan. "Rayap atau bukan, sistem ini tetap kuno. Justru ini membuktikan kerentanannya! Dengan sistem cloud kami, rayap tidak akan jadi masalah."

"Tapi Ibu tidak mengerti!" balas Pak Tikno. "Raksa Pustaka ini unik. Dia punya kepribadian. Dia merespons perintah dengan cara yang tak terduga. Menghapus DOS-nya sama saja dengan lobotomi!"

"Kepribadian?" Ibu Retno mendengus. "Pak Tikno, ini tumpukan kayu dan sirkuit. Mari kita realistis."

Pak Tikno menatap layar Raksa Pustaka yang masih menampilkan `C:\>_`. Ia mendapat ide gila. Mungkin satu-satunya cara meyakinkan Ibu Retno adalah dengan menunjukkan kemampuan unik Raksa Pustaka, sesuatu yang tidak bisa dilakukan oleh sistem GUI mana pun.

Ia kembali ke keyboard, tangannya bergerak cepat.
`C:\> COPY CON PUISI_RAYAP.TXT`
Enter. Kursor turun ke baris baru, menunggu input. Perintah `COPY CON` adalah cara kuno untuk membuat file teks langsung dari konsol.

Pak Tikno mulai mengetik, bukan sekadar teks, tapi sebuah puisi pendek yang baru saja terlintas di benaknya:

`Wahai Rayap Literer nan mungil,`
`Menggerogoti bit dan bait stabil.`
`Dari DOS kutitipkan pesan,`
`Jangan makan kabel, makanlah resensi koran.`
`^Z` (Pak Tikno menekan Ctrl+Z untuk menandai akhir file)

Enter.
`1 file(s) copied.`

"Apa yang Anda lakukan, Pak Tikno?" tanya Ibu Retno, tidak sabar.

"Saya baru saja 'menyimpan' puisi ini ke dalam Raksa Pustaka," jawab Pak Tikno. "Sekarang, perhatikan."

Ia mengetik perintah lain.
`C:\> TYPE PUISI_RAYAP.TXT > LPT1`
Enter. Perintah ini berarti "tampilkan isi file PUISI_RAYAP.TXT dan arahkan outputnya ke port printer LPT1". Masalahnya, Raksa Pustaka tidak pernah terhubung ke printer. Port LPT1-nya terhubung ke... sesuatu yang lain. Sesuatu yang ditambahkan oleh pustakawan eksentrik sebelumnya.

Terdengar bunyi *klik*, lalu suara statik lembut. Dan kemudian, dari sebuah speaker kecil tersembunyi di bagian atas rak—speaker yang biasanya hanya mengeluarkan bunyi *bip* sistem—terdengar suara. Suara monoton, sedikit mekanis, seperti program pembaca teks awal tahun 90-an, membacakan puisi yang baru saja diketik Pak Tikno.

"Wa-hai Ra-yap Li-te-rer nan mu-ngil..."

Semua orang terdiam. Ibu Retno menatap rak buku itu dengan mulut sedikit terbuka. Para teknisi saling pandang. Bahkan sang Rayap Literer sejenak berhenti mengunyah kabel.

"...ma-kan-lah re-sen-si ko-ran." Suara itu berhenti. Layar kembali menampilkan `C:\>_`.

"Bagaimana... bagaimana itu bisa?" bisik Ibu Retno.

Pak Tikno tersenyum tipis. "Raksa Pustaka punya caranya sendiri, Bu. Dia tidak hanya menyimpan buku, dia... berinteraksi. Dia punya 'jiwa' DOS-nya sendiri. Apakah sistem cloud Ibu bisa membacakan puisi spontan tentang rayap?"

Ibu Retno terdiam lama. Ia menatap rak buku itu, lalu ke tabletnya, lalu kembali ke rak. Akhirnya, ia menghela napas. "Baiklah, Pak Tikno. Mungkin... mungkin kita bisa menunda instalasi GUI itu. Sementara waktu." Ia memberi isyarat kepada para teknisi. "Kita batalkan backup untuk hari ini. Tapi," ia menambahkan dengan tegas, "tolong bereskan masalah rayap itu. Dan pastikan buku Flamingo itu aman. Kolektor capung itu membayar mahal."

Para teknisi tampak sedikit kecewa tapi juga lega. Mereka mengemasi peralatan mereka. Ibu Retno memberikan anggukan kaku pada Pak Tikno sebelum pergi.

## ## Bab V: Epilog Berbasis Prompt

Pak Tikno ditinggal sendirian lagi bersama Raksa Pustaka 386SX dan seekor Rayap Literer yang tampaknya sedang merenungkan pilihan menu makan malamnya. Ia mengambil buku "Panduan Merajut Kaus Kaki untuk Flamingo" dan meletakkannya dengan hati-hati di tempat yang aman di mejanya. Catatan `FDISK /MBR` itu masih membuatnya penasaran, tapi itu masalah untuk lain hari.

Ia kembali ke keyboard.
`C:\> CD \`
`C:\> EDIT CONFIG.SYS`
Enter. Layar editor teks biru muncul. Pak Tikno menambahkan satu baris: `DEVICE=C:\DOS\ANTI_RAYAP.SYS`. Tentu saja, file `ANTI_RAYAP.SYS` itu belum ada. Ia harus membuatnya nanti. Mungkin isinya hanya perintah `REM Jangan dimakan!` atau mungkin suara ultrasonik berfrekuensi rendah yang hanya bisa didengar rayap (dan mungkin lumba-lumba).

Ia menyimpan perubahan dan keluar dari editor.
`C:\> REBOOT`
Pak Tikno menekan Enter, meskipun tahu perintah itu tidak berfungsi. Raksa Pustaka tidak bisa di-reboot seperti komputer biasa. Satu-satunya cara me-restart adalah dengan mencabut stekernya selama lima menit, sebuah prosedur yang selalu terasa sedikit biadab.

Tapi saat ia hendak berdiri, layar berkedip dan menampilkan pesan yang belum pernah ia lihat sebelumnya:
`Memproses ANTI_RAYAP.SYS...`
`Optimalisasi Algoritma Pengusiran Hama Silikon... Selesai.`
`Sistem Siap.`
`C:\>_`

Pak Tikno menoleh ke bawah rak. Rayap Literer itu tampak gelisah, membersihkan antenanya dengan panik, lalu bergegas pergi menyusuri retakan di lantai, menjauh dari Raksa Pustaka seolah baru saja mendengar gosip paling tidak enak tentang kualitas insulasi kabel.

Pak Tikno tersenyum. Raksa Pustaka 386SX, dengan segala keanehannya, baru saja mengeksekusi file konfigurasi yang bahkan belum ia tulis isinya. Mungkin rak buku ini memang lebih dari sekadar kayu dan silikon. Mungkin DOS benar-benar memiliki keajaibannya sendiri.

Ia meraih cangkir kopinya yang sudah dingin, menyesapnya, dan mulai mengetik perintah `DIR /W /O:N` untuk melihat daftar buku yang terorganisir rapi berdasarkan nama dalam format lebar. Hari di Perpustakaan Aksara Kuno kembali normal, setidaknya senormal mungkin di tempat di mana rak buku menjalankan DOS dan rayap memiliki preferensi diet teknologi. Dan di suatu tempat di Kota Kertas Kusut, seekor Rayap Literer sedang mencari ensiklopedia tua yang membosankan untuk dikunyah, merindukan cita rasa kabel pipih yang gurih.

---
**Illustration:** "A dusty, ancient-looking wooden bookshelf with visible, slightly glowing circuit boards and flat rainbow cables integrated into its structure. A yellowed QWERTY keyboard sits before it on a rickety desk next to a steaming mug. On a small monochrome screen embedded in the shelf, the classic `C:\>_` prompt glows green. At the base of the bookshelf, a single, fat, pale termite is nibbling on a grey ribbon cable, leaving a trail of sawdust shaped vaguely like a floppy disk. In the foreground, slightly out of focus, is an open book titled 'Panduan Merajut Kaus Kaki untuk Flamingo' showing intricate diagrams of bird socks."