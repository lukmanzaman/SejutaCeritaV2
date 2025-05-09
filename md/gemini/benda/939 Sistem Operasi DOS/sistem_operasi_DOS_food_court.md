# Kudeta Prompt di Terminal Rasa

Joko "Format" Pramudio adalah pria yang hidupnya dijalankan dengan prinsip efisiensi yang membosankan. Jadwalnya terstruktur seperti *spreadsheet* yang dirancang oleh akuntan yang sangat, sangat terorganisir dan mungkin sedikit sedih. Makan siangnya, biasanya, adalah sebuah rutinitas yang diprediksi: nasi kotak dari kantin kantor, disantap sambil menatap layar komputernya yang menampilkan lebih banyak *spreadsheet*. Namun, hari itu, kantin kantor sedang direnovasi—sebuah peristiwa yang dalam skema besar hidup Joko setara dengan invasi alien skala kecil. Terpaksa mencari alternatif, ia mengikuti rekomendasi samar dari seorang kolega tentang sebuah *food court* baru bernama "Terminal Rasa". Nama itu terdengar cukup modern, mungkin sedikit *techy*, pikir Joko naif.

Betapa salahnya dia.

Memasuki Terminal Rasa seperti melangkah mundur ke era geologi komputer yang berbeda. Udara berbau samar ozon dari monitor CRT tua dan minyak goreng kemarin. Alih-alih layar LCD berwarna-warni yang menampilkan gambar makanan menggiurkan, yang ada hanyalah monitor-monitor *monochrome* hijau atau kuning gading yang berkedip-kedip menampilkan teks kaku. Di tengah ruangan, sebuah layar besar yang tergantung di langit-langit menampilkan satu baris teks hijau terang yang berkedip stabil:

`C:\FOODCOURT>`

Suara dominan bukanlah obrolan ceria atau dentingan alat makan, melainkan paduan suara *beep* komputer yang sporadis, ketukan ritmis keyboard mekanik yang keras, dan desisan samar dari apa yang terdengar seperti *drive* disket raksasa yang sedang bekerja keras di suatu tempat di belakang dinding. Lantainya adalah keramik putih kusam dengan beberapa ubin pecah, yang—Joko bersumpah dalam hati—tampak membentuk pola ASCII art yang samar jika dilihat dari sudut tertentu. Mungkin itu hanya efek lapar, pikirnya, sambil mengabaikan perasaan bahwa salah satu pola ubin itu mirip logo perusahaan antivirus yang sudah bangkrut.

## Perintah Pertama yang Fatal

Joko mendekati konter utama, sebuah benteng formika berwarna krem ​​yang dijaga oleh seorang pria muda dengan ekspresi wajah seolah-olah sedang menunggu perintah `SHUTDOWN` permanen. Nametag di seragam abu-abunya yang sedikit lusuh bertuliskan "Mas Gugun 'CMD' Saputra - Command Interpreter". Di depannya tergeletak sebuah keyboard IBM Model M klasik yang tampak lebih berat dari laptop Joko.

"Selamat siang, Mas," sapa Joko, berusaha terdengar ceria meskipun atmosfer tempat itu mulai menggerogoti optimismenya seperti *file allocation table* yang korup.

Mas Gugun tidak mengangkat kepalanya. Jarinya melayang di atas tombol Enter. "Sebutkan perintah," jawabnya datar, suaranya monoton seperti suara *speaker* PC internal tahun 1988.

"Eh?" Joko bingung. "Saya mau pesan makan."

"Perintah tidak valid. `MAKAN` bukan perintah internal atau eksternal, program yang dapat dieksekusi, atau *batch file*." Mas Gugun akhirnya mengangkat kepalanya sedikit, menatap Joko dengan tatapan kosong. "Ketik `HELP` untuk daftar perintah yang tersedia."

Joko menoleh. Tidak ada keyboard untuk pelanggan. "Bagaimana cara saya mengetik?"

Mas Gugun menunjuk ke sebuah mikrofon tua model angsa yang terpasang di konter. "Gunakan antarmuka suara. Edisi Beta. Toleransi kesalahan sintaks: rendah."

Merasa konyol, Joko membungkuk ke mikrofon. "Oke... `HELP`."

Layar besar di tengah ruangan berkedip, lalu menampilkan daftar teks hijau:

```
PERINTAH YANG TERSEDIA:

DIR /MENU             : Menampilkan daftar kategori menu (Kios).
DIR [NAMA_KIOS]       : Menampilkan daftar menu di kios spesifik.
TYPE [NAMA_MENU].TXT  : Menampilkan deskripsi dan harga menu.
COPY [NAMA_MENU] TO KERANJANG.DAT : Menambahkan menu ke pesanan.
VIEW KERANJANG.DAT    : Melihat isi pesanan saat ini.
DEL KERANJANG.DAT     : Mengosongkan keranjang pesanan.
EXECUTE PESANAN       : Mengirim pesanan untuk diproses.
CHKDSK /F             : Memeriksa integritas meja Anda (jika ada error).
EXIT                  : Membatalkan sesi dan keluar dari food court.

CATATAN: NAMA_KIOS dan NAMA_MENU harus diketik persis. Case sensitive.
Spasi dianggap sebagai pemisah argumen. Gunakan '_' untuk spasi dalam nama.
```

Joko menghela napas panjang. Ini lebih rumit dari mengisi laporan pengeluaran bulanan. Dia memutuskan untuk mencoba sesuatu yang tampak familiar. "Oke... `DIR /MENU`."

Layar menampilkan:

```
Volume di drive C adalah TERMINAL_RASA
Nomor Seri Volume adalah 1985-B00B

Direktori dari C:\FOODCOURT\MENU

NASGOR.EXE       <DIR>      Nasi Goreng "Kilat" v2.1 (beta)
MIEAYAM.COM      <DIR>      Mie Ayam "Pangsit Emas" v1.0
SOTO.BAT         <DIR>      Soto Ayam "Lamongan Klasik" (requires HIMEM.SYS)
ESCAMPUR.BAT     <DIR>      Es Campur "Pelangi Tropis" v3.0a
AYAMBAKAR.COM    <DIR>      Ayam Bakar "Madu Menyengat" (stable release)
       5 File(s)        0 bytes
       0 Dir(s)   640 KB free
```

"Oke, Nasi Goreng sepertinya pilihan aman," gumam Joko. "Mas Gugun, saya mau..."

"Sebutkan perintah," potong Mas Gugun tanpa emosi.

"Baiklah," Joko menghela napas lagi, membungkuk ke mikrofon. "`DIR NASGOR.EXE`."

Layar berkedip. `DIRECTORY ACCESS DENIED. REQUIRES HIGHER PRIVILEGE LEVEL.`

Joko mengerutkan kening. "Kenapa ditolak?"

"Mungkin Anda belum `LOGIN`?" saran Mas Gugun datar. "Atau mungkin kios NASGOR.EXE sedang menjalankan proses *defragmentasi* internal. Coba lagi nanti."

Rasa lapar Joko mulai berubah menjadi iritasi level `IRQ CONFLICT`. "Bagaimana cara `LOGIN`?"

"Perintah `LOGIN` tidak ditemukan. Mungkin Anda maksud `SET USER=PELANGGAN`?"

"Ya, mungkin! Lakukan itu!" seru Joko.

Mas Gugun mengetik sesuatu dengan kecepatan kilat di keyboard mekaniknya yang berisik. Layar menampilkan `USER variable set to PELANGGAN`.

"Oke, coba lagi," kata Joko ke mikrofon. "`DIR NASGOR.EXE`."

Kali ini berhasil. Layar menampilkan daftar menu nasi goreng dengan nama file yang aneh: `NASGOR_BIASA.DAT`, `NASGOR_SEAFOOD.DAT`, `NASGOR_SPESIAL_KERNEL_PANIC.DAT`. Joko memutuskan untuk tidak bertanya tentang yang terakhir.

"Saya mau Nasi Goreng Biasa," kata Joko. "Jadi... `COPY NASGOR_BIASA.DAT TO KERANJANG.DAT`?"

`COMMAND ACCEPTED. 1 file(s) copied.`

"Bagus!" Joko merasa sedikit bangga. "Sekarang... `EXECUTE PESANAN`!"

Mas Gugun mengetik lagi. Terdengar suara *beep* konfirmasi dari suatu tempat. Sebuah struk tercetak dari printer dot matrix di samping kasir dengan suara berisik yang menusuk telinga. Mas Gugun merobeknya dan menyerahkannya pada Joko.

Struk itu bertuliskan:

```
TERMINAL RASA FOOD COURT - ORDER #486
====================================
USER: PELANGGAN
TIMESTAMP: 12:35:17

ITEM:
  C:\FOODCOURT\MENU\NASGOR.EXE\NASGOR_BIASA.DAT ...... 1 QTY

PROCESSING... PLEASE WAIT.
ESTIMATED TIME: UNKNOWN (SYSTEM LOAD HIGH)

WARNING: POSSIBLE BAD SECTOR DETECTED IN QUEUE.
ORDER MAY BE CORRUPTED. RUN CHKDSK /F ON YOUR TABLE? (Y/N)_
```

"Apa maksudnya *corrupted*?" tanya Joko cemas.

"Data pesanan mungkin tidak konsisten," jawab Mas Gugun. "Bisa jadi nasi Anda kurang satu butir, atau malah dapat tambahan komponen tak terduga. Seperti baut. Atau sekrup. Pernah kejadian."

Joko menelan ludah. "Bagaimana cara saya `CHKDSK /F` meja saya?" Meja-meja di Terminal Rasa tampak seperti meja food court biasa, meskipun sedikit lengket.

"Anda harus menemukan *prompt* meja Anda. Biasanya terukir di bawah lapisan permen karet bekas," jelas Mas Gugun. Joko memutuskan untuk mengambil risiko korupsi data daripada harus mengorek permen karet tua.

## Kernel Panic di Sektor Makanan

Joko duduk di sebuah meja yang relatif bersih, menunggu pesanannya dengan cemas. Ia memperhatikan pelanggan lain. Seorang wanita paruh baya sedang berdebat sengit dengan mikrofon di kios Soto Ayam, tampaknya terjebak dalam *infinite loop* permintaan klarifikasi bumbu. Seorang remaja mencoba mengetik `CHEATCODE /FREE_FOOD` di konter utama dan langsung mendapat pesan `ACCESS DENIED. SECURITY PROTOCOL ACTIVATED. YOUR IP (INTERNAL PRESENCE) HAS BEEN LOGGED.`

Tiba-tiba, layar utama mulai berkedip-kedip liar. Suara *beep* dari berbagai penjuru food court berubah menjadi sirene digital yang kacau. Teks di layar berubah menjadi pesan-pesan error yang menakutkan:

`KERNEL PANIC: UNABLE TO MOUNT /DEV/SDA1 (NASI_GORENG_QUEUE)`
`FATAL ERROR: STACK OVERFLOW IN ESCAMPUR.BAT PROCESS`
`GENERAL PROTECTION FAULT AT ADDRESS 0xDEADBEEF IN MIEAYAM.COM`

Kekacauan meletus. Dari kios Es Campur "Pelangi Tropis", semburan es serut berwarna pelangi mulai menyemprot tak terkendali, mengenai langit-langit dan beberapa pelanggan yang malang. Kios Ayam Bakar tiba-tiba mulai mencetak struk panjang yang berisi karakter ASCII acak yang membentuk gambar ayam jago raksasa. Di kios Nasi Goreng, seorang koki yang panik terlihat memukul-mukul wajannya seolah mencoba me-*reboot* secara manual.

Di tengah kekacauan itu, sesosok wanita tegap berjalan keluar dari pintu bertanda "RUANG KONTROL (SYSADMIN ONLY)". Dia mengenakan blazer abu-abu kaku dan membawa sebuah *floppy disk* 5.25 inci raksasa yang digunakannya seperti kipas atau mungkin senjata tumpul darurat. Nametag-nya berkilauan di bawah cahaya lampu neon yang berkedip: "Ibu Ratih 'Kernel' Wulandari - System Administrator".

"Tenang semuanya!" suaranya menggelegar, memotong kebisingan. "Ini hanya *minor system instability*! Kemungkinan disebabkan oleh *user error* yang berlebihan atau *cosmic ray* yang mengenai *memory bank* utama! Gugun! Jalankan `MEMTEST86` pada antrian pesanan!"

"Tidak bisa, Bu Kernel!" balas Mas Gugun dari balik konternya yang kini setengah tertutup longsoran es serut. "Keyboard tidak merespon! Sepertinya ada *driver conflict* dengan modul Es Campur!"

Joko, yang pesanannya kini terlupakan, merasa terjebak dalam mimpi buruk digital. Dia mulai merasa pusing. Apakah ini nyata? Atau apakah kopi paginya tadi mengandung semacam *malware* psikoaktif? Narasi di kepalanya mulai tidak konsisten. Mungkin Mas Gugun bukan sekadar kasir, tapi *daemon* sistem yang menyamar. Mungkin Ibu Ratih adalah *firewall* berjalan. Mungkin food court ini adalah simulasi yang gagal.

## Mencari Tombol Reset dan Disket Penyelamat

"Kita butuh *hard reboot*!" teriak seorang pelanggan berkacamata tebal yang tampak seperti programmer veteran. "Di mana tombol `RESET` sistem ini?"

Semua mata tertuju pada Ibu Ratih. "Manual operasional menyatakan prosedur *reboot* memerlukan disket `RESCUE.DSK` yang dimasukkan ke *drive* A: pusat, diikuti perintah `SYS A: C:`," jelas Ibu Ratih dengan tenang, sambil mengipasi dirinya dengan *floppy disk* raksasa yang dibawanya. "Sayangnya, lokasi *drive* A: pusat bersifat *classified*. Dan disket `RESCUE.DSK`... keberadaannya saat ini sedang dalam audit internal." Dia menepuk-nepuk disket di tangannya seolah itu hanya properti biasa. Joko menyipitkan mata. Di label disket besar itu, di bawah coretan spidol, samar-samar terbaca: `R_SC_E.D_K v1.0 - JGN HLG!`. Mungkinkah?

Joko tiba-tiba teringat sesuatu. Ia merogoh tas kerjanya, melewati kalkulator, setumpuk kertas, dan bekal darurat (sebatang coklat yang sudah agak meleleh). Di bagian bawah tas, terselip sebuah artefak dari masa lalunya: sebuah *floppy disk* 3.5 inci berwarna biru kusam. Labelnya bertuliskan "DOOM II - Shareware". Mungkinkah ini bisa membantu? Tentu saja tidak, itu ide bodoh. Tapi dalam situasi segila ini, ide bodoh tampak seperti pilihan rasional.

Ia melihat sekeliling dengan panik. Matanya menangkap sesuatu yang selama ini dia abaikan karena terlalu mencolok: sebuah tombol merah besar berbentuk jamur, seukuran piring makan, tertanam di salah satu pilar penyangga di tengah ruangan. Di bawahnya ada plakat kecil bertuliskan: `TEKAN HANYA DALAM KONDISI DARURAT SISTEM KELAPARAN EKSTREM`. Semua orang tampaknya menganggapnya sebagai hiasan kitsch atau tombol pemadam kebakaran palsu.

Di saat yang sama, Joko tanpa sengaja menyepak selembar kertas kusut di lantai—struk pesanan orang lain yang sudah dibuang. Ia membungkuk untuk membuangnya, tetapi matanya menangkap tulisan tangan kecil di baliknya, ditulis dengan bolpoin biru yang hampir habis:

`PS: Kalau sistem error parah & Bu Ratih lupa lagi, tombol MERAH BESAR di pilar itu bukan reset biasa. Itu bypass darurat ke ruang kontrol asli. Semoga beruntung. - Mantan Teknisi (yang dipecat karena mencoba install Linux)`

Joko ternganga. Solusinya ada di depan mata, tersembunyi di tempat terbuka dan di secarik sampah. Disket Ibu Ratih adalah disket penyelamat yang hilang. Tombol merah besar itu bukan tombol reset biasa. Dan disket *game*-nya? Sama sekali tidak berguna, seperti yang sudah ia duga.

## Kudeta Tombol Merah

"Ibu Ratih!" teriak Joko, mencoba mengatasi kebisingan. "Disket yang Ibu pegang! Itu `RESCUE.DSK`!"

Ibu Ratih menatap disket di tangannya, lalu ke Joko, lalu kembali ke disket. "Oh, ini? Ini hanya... eh... *clipboard* digital saya. Sangat efisien untuk mencatat pelanggaran protokol." Wajahnya sedikit memerah. Jelas dia tidak tahu atau lupa fungsi sebenarnya.

"Kita tidak punya waktu!" seru pelanggan berkacamata. "Tekan tombol merah itu!"

Ibu Ratih tampak ragu. "Tapi protokol..."

"Persetan dengan protokol!" teriak wanita yang tadi berdebat dengan mikrofon soto. "Saya sudah lapar sejak era `EDLIN`!"

Situasi memanas. Beberapa pelanggan mulai bergerak menuju pilar, mata mereka tertuju pada tombol merah besar. Ibu Ratih, terbelah antara protokol dan tekanan massa yang lapar, tampak membeku.

Joko, didorong oleh kombinasi adrenalin, kelaparan akut, dan keinginan kuat untuk keluar dari neraka *command-line* ini, mengambil keputusan sepersekian detik. Ia berlari menuju pilar, menyelinap di antara pelanggan lain yang ragu-ragu. Dengan sekuat tenaga, ia menekan tombol merah besar itu.

Tidak ada suara *reboot*. Tidak ada layar yang menjadi gelap. Sebaliknya, terdengar bunyi *klik* mekanis yang keras, diikuti suara gemuruh pelan. Bagian dinding di belakang Kios Es Campur yang kini sunyi—kehabisan es serut dan mungkin mengalami *blue screen of death* internal—bergeser ke samping, memperlihatkan sebuah pintu rahasia.

Dari dalam pintu, menguar bau debu tua dan listrik statis. Cahaya redup dari dalam menyorot sesosok figur yang duduk di depan konsol komputer mainframe antik yang besarnya seperti lemari es dua pintu. Sosok itu adalah seorang pria tua renta dengan rambut putih acak-acakan dan headphone besar menutupi telinganya. Di layar terminal di depannya, balok-balok berwarna jatuh dengan kecepatan tinggi. Dia sedang asyik bermain *Tetris*.

Pria tua itu menoleh, tampak terkejut oleh gangguan mendadak. "Oh, halo?" katanya, melepas headphone. Suara *chiptune* klasik terdengar samar dari earphone yang tergantung. "Ada yang bisa dibantu? Maaf kalau agak berisik tadi, sepertinya *mainframe* sedikit kepanasan saat saya hampir memecahkan rekor pribadi di level 29."

Semua orang terdiam, menatap pemandangan absurd di depan mereka. Seluruh kekacauan food court, *kernel panic*, *error message*, semburan es campur—semuanya disebabkan oleh seorang kakek yang terlalu bersemangat bermain *Tetris* di komputer yang mengendalikan seluruh operasi.

Ibu Ratih menjatuhkan *floppy disk* raksasanya dengan bunyi *clack* di lantai. "Pak... Pak Hardiman?" bisiknya ngeri. "Jadi... selama ini?"

Pak Hardiman, sang pendiri eksentrik Terminal Rasa yang seharusnya sudah pensiun bertahun-tahun lalu, tersenyum lebar. "Ah, Ratih! Kejutan yang menyenangkan! Mau coba main? Tapi hati-hati, *joystick*-nya agak lengket di tombol kiri."

## Kembali ke Prompt Awal

Tidak ada resolusi yang jelas. Pak Hardiman, setelah dibujuk (dan mungkin disogok dengan janji pasokan kopi tak terbatas), setuju untuk "menurunkan beban sistem" dengan berhenti bermain *Tetris* sejenak. Layar-layar kembali normal, menampilkan `C:\FOODCOURT>` yang stabil. Kios-kios mulai beroperasi kembali, meskipun dengan sedikit *glitch* sisa. Kios Es Campur sekarang hanya menawarkan rasa "Data Corrupted Berry".

Joko akhirnya kembali ke konter Mas Gugun. Ia mengambil napas dalam-dalam, membungkuk ke mikrofon.

"`COPY NASGOR_SPESIAL_KERNEL_PANIC.DAT TO KERANJANG.DAT`," katanya dengan tekad baru. Kalau sudah begini gila, sekalian saja coba yang paling aneh.

`COMMAND ACCEPTED. 1 file(s) copied.`

"`EXECUTE PESANAN`."

Mas Gugun mengetik. Printer dot matrix berderit mencetak struk baru.

```
TERMINAL RASA FOOD COURT - ORDER #487
====================================
USER: PELANGGAN
TIMESTAMP: 13:15:42

ITEM:
  C:\FOODCOURT\MENU\NASGOR.EXE\NASGOR_SPESIAL_KERNEL_PANIC.DAT ...... 1 QTY

PROCESSING... PLEASE WAIT.
SYSTEM LOAD: NORMAL

WARNING: MENU ITEM MAY CAUSE UNPREDICTABLE SIDE EFFECTS.
CONSUME AT YOUR OWN RISK. HAVE A NICE DAY._
```

Joko mengambil struknya, berjalan kembali ke mejanya yang masih sedikit lengket, dan duduk menunggu. Ia menatap layar besar yang menampilkan `C:\FOODCOURT>`. Entah kenapa, kali ini *prompt* itu tidak terasa mengintimidasi. Rasanya... seperti tantangan. Mungkin besok ia akan mencoba mencari tahu cara mengakses direktori `HIDDEN` itu. Atau mungkin ia hanya akan membawa bekal. Sulit memutuskan ketika perut Anda baru saja selamat dari *system crash* skala penuh. Yang pasti, makan siangnya tidak akan pernah membosankan lagi.

---
**Illustration:** "An absurdly chaotic food court resembling an old DOS computer interface. Green monochrome text screens flicker error messages like 'KERNEL PANIC'. An elderly man plays Tetris on a massive, dusty mainframe computer hidden behind a secret door. A woman in a stern grey blazer (Ibu Ratih) looks shocked, dropping a giant 5.25-inch floppy disk labeled 'RESCUE.DSK'. A young man (Joko) stands bewildered amidst the digital chaos, holding a tiny 3.5-inch floppy disk labeled 'DOOM II'. Another employee (Mas Gugun) sits stoically behind a counter with a giant IBM Model M keyboard, partially buried in an avalanche of rainbow-colored shaved ice erupting from a malfunctioning 'ESCAMPUR.BAT' kiosk. The style should be humorous, slightly retro-tech, and chaotic, reminiscent of Douglas Adams' descriptions."