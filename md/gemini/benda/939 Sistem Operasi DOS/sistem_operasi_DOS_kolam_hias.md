# Fragmentasi File di Dasar Kolam Koi

Pak Purnomo menatap layar CRT 14 inci berwarna kehijauan fosfor dengan intensitas yang biasanya hanya diperuntukkan bagi peramal yang mencoba membaca masa depan di dalam semangkuk bubur sumsum dingin. Layar itu, terbungkus dalam kotak akrilik tebal yang diklaim sang penjual 'tahan gerimis sedang hingga lebat', menampilkan kursor berkedip yang paling menyebalkan di alam semesta: `C:\AQUADOS>`. Di bawahnya, terpampang pesan kesalahan yang telah menghantuinya selama tiga jam terakhir: `Bad command or file name: FILTER.BAT`.

"Tidak mungkin," gumam Pak Purnomo, jemarinya yang keriput melayang ragu di atas keyboard mekanik IBM Model M tua yang juga dilindungi lapisan plastik bening. "FILTER.BAT selalu ada di sana. Di direktori `UTIL`. Aku sendiri yang menaruhnya di sana tiga belas tahun lalu."

Ini bukan sembarang prompt `C:\>`. Ini adalah jantung dari AquaDOS 3.11, sistem operasi legendaris (setidaknya di kepala Pak Purnomo) yang dengan susah payah ia modifikasi untuk mengendalikan seluruh ekosistem kolam hias di halaman belakang rumahnya. Pompa air, lampu bawah air ultraviolet pembasmi alga, dispenser pakan otomatis, bahkan aerator gelembung mikro—semuanya berjalan di bawah perintah MS-DOS versi *custom* yang tersimpan dalam sebuah komputer Pentium II reyot di dalam gudang, terhubung ke kolam melalui jaringan kabel serial RS-232 dan beberapa relay aneh yang dirakitnya dari suku cadang radio transistor bekas. Setup ini adalah mahakaryanya, puncak dari karirnya setelah pensiun dari dunia pemrograman COBOL yang membosankan di sebuah bank BUMN yang kini sudah merger tiga kali dan mungkin sudah lupa pernah mempekerjakannya.

Di kolam itu sendiri, kehidupan berjalan seperti biasa, setidaknya di permukaan. Koi-koi beraneka warna—termasuk Kripton, si primadona jenis Sanke Ginrin yang harganya setara motor bebek baru—berenang malas di antara tanaman air Vallisneria dan batu-batu hias yang ditata apik. Airnya jernih, terlalu jernih mungkin, pertanda filter tidak bekerja optimal. Sebuah kabel data abu-abu kusam yang tampak sedikit lebih tebal dari kabel telepon biasa terlihat menjuntai agak mencurigakan di dekat rumah pompa mini, ujungnya menghilang ke dalam kotak sambungan kedap air yang bautnya mulai berkarat. Pak Purnomo selalu berniat merapikannya, tapi niat baik seringkali tersesat di antara direktori `TEMP` kehidupan.

"FILTER.BAT," ulang Pak Purnomo, kali ini mengetiknya dengan hati-hati. `ENTER`.
Hasilnya sama: `Bad command or file name`.

"Ini bencana," desisnya. Tanpa `FILTER.BAT`, siklus pembersihan air tidak akan berjalan otomatis. Ia bisa menjalankannya manual dengan mengetik serangkaian perintah rumit yang melibatkan `COPY CON AUX` yang diarahkan ke port serial tertentu, tapi itu melelahkan dan mengurangi keanggunan sistem. AquaDOS diciptakan untuk otomatisasi, untuk efisiensi digital di tengah ketidakpastian biologis.

Ketukan sopan terdengar di pagar bambu rendah yang memisahkan tamannya dari taman Bu Retno, tetangga sebelah yang memandang proyek AquaDOS Pak Purnomo dengan campuran antara kasihan dan curiga.

"Pak Pur? Lagi main komputer di kebon lagi?" Suara Bu Retno melengking ceria, menyiratkan bahwa aktivitas Pak Purnomo setara dengan mencoba menanam pohon uang atau melatih tupai bermain catur.

Pak Purnomo mendesah. Gangguan eksternal. "Iya, Bu Retno. Sedang ada sedikit... eh... optimalisasi parameter alga," jawabnya, mencoba terdengar sibuk dan ilmiah.

"Oh," sahut Bu Retno, jelas tidak mengerti tapi terlalu sopan untuk bertanya. "Saya cuma mau kasih tahu, tadi pagi saya lihat ada katak ijo belang duduk di atas keyboard Bapak. Lama banget. Kayak lagi ngetik novel."

Pak Purnomo membeku. Katak? Di atas keyboard Model M kesayangannya? Mungkinkah...? Tidak, itu terlalu absurd. Seekor amfibi tidak mungkin secara tidak sengaja menghapus file batch penting. Meskipun, ia pernah membaca artikel di majalah *Komputek* tahun 1994 tentang bug aneh yang disebabkan oleh listrik statis dari bulu kucing yang tidur di atas monitor. Mungkin lendir katak memiliki efek serupa pada tombol `DELETE`?

"Terima kasih infonya, Bu Retno," kata Pak Purnomo dengan nada kaku. "Akan saya... periksa log sistemnya nanti."

Bu Retno terkekeh. "Log sistem katak? Ada-ada saja Bapak ini. Ya sudah, saya cuma mau bilang itu. Kolam saya sih, pakai filter biasa saja, yang penting airnya bening." Ada nada bangga terselubung dalam kalimat terakhirnya, sebuah tusukan halus pada kompleksitas teknologi Pak Purnomo.

Setelah Bu Retno pergi, Pak Purnomo menatap keyboardnya dengan curiga. Tidak ada jejak lendir. Tapi gagasan itu sudah tertanam. Bagaimana jika katak itu, dalam kebosanannya sebagai seekor katak, secara acak menekan kombinasi tombol yang tepat untuk masuk ke `EDIT.COM`, membuka `FILTER.BAT`, menghapus isinya, menyimpannya, lalu keluar? Probabilitasnya astronomis, tentu saja. Tapi dalam dunia AquaDOS, di mana perintah `CHKDSK` bisa secara teoritis melaporkan 'sektor buruk' pada ikan koi yang sakit, segala sesuatu mungkin terjadi.

## Diagnostik Tingkat Lanjut dan Disket Keramat

Pak Purnomo memutuskan untuk melakukan pendekatan sistematis. Pertama, ia harus memastikan file itu benar-benar hilang, bukan sekadar salah ketik atau berada di direktori yang salah.

`DIR C:\UTIL\F*.*`

Layar menampilkan daftar file. Ada `FEEDER.EXE`, `FLOATER_VALVE.SYS`, tapi `FILTER.BAT` memang raib. Lenyap. Hilang seperti kaus kaki di mesin cuci alam semesta.

"Oke, Purnomo, tenang," katanya pada diri sendiri. "Pikirkan seperti programmer COBOL. Apa langkah logis berikutnya? Periksa *backup*."

Masalahnya, *backup* terakhir AquaDOS dibuat enam bulan lalu, pada setumpuk disket 3.5 inci yang disimpannya di dalam kaleng biskuit Khong Guan tua untuk melindunginya dari kelembaban dan medan magnet jahat. Mengembalikan dari *backup* berarti kehilangan semua penyesuaian parameter musiman yang telah ia lakukan dengan susah payah.

Sebelum mengambil langkah drastis itu, ia mencoba beberapa diagnostik DOS klasik.

`CHKDSK C: /F`

Komputer di gudang berderak sejenak, lampu hard drive berkedip-kedip oranye. Layar menampilkan laporan: `Volume AQUA_POND created 15-08-1998 11:32a`. `Volume Serial Number is BEEF-04D2`. `Errors found, F parameter not specified. Corrections will not be written to disk.` Sial, dia lupa mode `/F`. Dia menjalankannya lagi dengan benar. Setelah beberapa saat, `CHKDSK` melaporkan tidak ada *lost clusters* atau *cross-linked files*. Hard drive itu, sebuah Quantum Fireball 2GB yang perkasa di masanya, tampaknya sehat secara struktural.

Mungkin masalahnya bukan file hilang, tapi sesuatu yang lebih halus? Korupsi data? Interferensi elektromagnetik dari pompa tetangga yang baru dipasang? Atau... sabotase? Ia melirik ke arah kolam. Koi Kripton berenang mendekati tepi, menatapnya dengan mata bulat emasnya yang tampak penuh pemahaman kuno. Atau mungkin hanya lapar. Sulit dibedakan pada ikan.

Pak Purnomo pernah curiga Kripton lebih dari sekadar ikan hias. Kadang-kadang, ketika ia sedang melakukan *debugging* larut malam di tepi kolam, ia merasa Kripton bereaksi terhadap perintah yang muncul di layar. Ketika ia mengetik `CLS` (Clear Screen), Kripton akan berenang berputar cepat seolah ikut membersihkan 'layar' air kolam. Ketika terjadi `General Protection Fault` (yang jarang terjadi di DOS, tapi bisa dipicu oleh driver buatannya yang ceroboh), Kripton akan diam membeku di dasar kolam seolah sistemnya ikut *hang*. Pak Purnomo menganggapnya sebagai kebetulan atau proyeksi dari pikirannya yang lelah. Tapi bagaimana jika...?

Tidak. Itu lebih absurd dari katak penulis novel. Fokus, Purnomo. Fokus.

Ia mencoba mengakses direktori `UTIL` lagi. `CD C:\UTIL`. `DIR`. Tetap tidak ada `FILTER.BAT`.

Frustrasi mulai merayapinya. Ia menendang pelan kotak akrilik monitor. Layar berkedip sejenak, menampilkan artefak grafis acak sebelum kembali ke prompt `C:\UTIL>`.

"Jangan sentuh aku!" seolah monitor itu berkata.

Dalam keputusasaan, Pak Purnomo mulai mempertimbangkan teori konspirasi. Mungkinkah Bu Retno, dengan senyum manisnya, menyelinap malam-malam dan mengetik `DEL FILTER.BAT`? Tidak mungkin, dia bahkan tidak tahu cara menyalakan komputer. Mungkinkah ini ulah virus komputer? Tapi AquaDOS berjalan di lingkungan yang terisolasi, tidak terhubung ke internet atau jaringan manapun. Satu-satunya cara virus masuk adalah melalui disket, dan ia sangat berhati-hati dengan disketnya.

Tunggu. Disket.

Matanya tertumbuk pada sesuatu yang tergeletak di bawah bangku kecil tempat ia biasa duduk. Sebuah disket 5.25 inci berwarna krem, labelnya ditulis tangan dengan spidol permanen yang mulai pudar: "PROTOKOL_DARURAT_LUMUT.SYS". Ia ingat disket ini. Dibuat bertahun-tahun lalu saat kolamnya pernah diserang wabah alga hijau parah. Isinya adalah versi *override* darurat dari sistem filter dan kontrol UV, dirancang untuk berjalan dengan parameter agresif untuk memberantas alga secepat mungkin. Ia belum pernah menggunakannya lagi sejak itu.

Mungkinkah ini solusi sementaranya? Menjalankan protokol lumut untuk sekadar mengaktifkan filter, meskipun dengan risiko air kolam berubah menjadi hijau neon?

Ia ragu. Disket 5.25 inci itu sangat tua. Dan ia bahkan tidak yakin apakah drive 5.25 inci di komputernya masih berfungsi. Tapi pilihan lain semakin menipis.

## Operasi Penyelamatan dengan Floppy Disk Renta

Dengan hati-hati, Pak Purnomo mengambil disket "PROTOKOL_DARURAT_LUMUT.SYS". Rasanya ringan dan rapuh di tangannya, sebuah artefak dari zaman digital yang terlupakan. Ia berjalan ke gudang, tempat menara komputer Pentium II berdengung pelan di sudut ruangan yang lembap, dikelilingi oleh tumpukan majalah *Info Komputer* lama dan kaleng-kaleng cat kosong.

Ia membuka slot drive 5.25 inci yang berdebu, meniupnya sedikit (sebuah ritual yang mungkin lebih berbahaya daripada membantu), dan memasukkan disket itu dengan bunyi `klik-keretek` yang memuaskan sekaligus mengkhawatirkan.

Kembali ke monitor di tepi kolam, ia mengetik:
`A:`
`ENTER`

Lampu drive A: di gudang menyala merah. Terdengar bunyi geraman mekanis yang serak, seolah drive itu sedang batuk setelah tidur panjang. Layar menampilkan: `Not ready reading drive A. Abort, Retry, Fail?`

"Sial," desis Pak Purnomo. Ia memilih `R` (Retry). Drive itu mengerang lagi, kali ini sedikit lebih lama. Akhirnya, keajaiban terjadi. Prompt `A:\>` muncul di layar.

Ia mengetik `DIR`.
Daftar isi disket muncul:
`LUMUTKIL.SYS 18,765 03-11-1999 14:01`
`README.TXT 512 03-11-1999 14:05`
`INSTALL.BAT 256 03-11-1999 14:08`

Jantung Pak Purnomo berdebar sedikit lebih cepat. Disket itu masih bisa dibaca! Ia melirik file `README.TXT`. Mungkin ada instruksi penting di sana.

`TYPE README.TXT`

Teks yang muncul sederhana: `Jalankan INSTALL.BAT untuk mengaktifkan Protokol Darurat Lumut. PERINGATAN: Dapat menyebabkan pertumbuhan alga tak terkendali jika parameter tidak direset manual setelah krisis teratasi. Gunakan dengan risiko sendiri. Purnomo '99.`

"Purnomo '99... aku dulu lebih optimis," gumamnya. Risiko pertumbuhan alga tak terkendali terdengar tidak menyenangkan, tapi lebih baik daripada filter mati total.

Ia mengambil napas dalam-dalam. `INSTALL.BAT`
`ENTER`

Layar berkedip. Teks mulai bergulir cepat:
`Copying LUMUTKIL.SYS to C:\AQUADOS\DRIVERS...`
`1 file(s) copied`
`Modifying CONFIG.SYS... Backing up old CONFIG.SYS to CONFIG.BAK...`
`Modifying AUTOEXEC.BAT... Backing up old AUTOEXEC.BAT to AUTOEXEC.BAK...`
`Protokol Darurat Lumut Terinstal.`
`Harap REBOOT sistem untuk menerapkan perubahan.`

"Reboot..." Pak Purnomo menelan ludah. Me-reboot AquaDOS selalu sedikit menegangkan. Kadang-kadang ia tidak mau hidup lagi tanpa dibujuk dengan kombinasi `Ctrl+Alt+Del` berkali-kali dan sedikit doa kepada dewa silikon.

Ia mengetik `REBOOT` (sebuah utilitas kecil yang ia tulis sendiri). Layar menjadi hitam. Komputer di gudang terdiam sejenak, lalu berbunyi `BEEP` tunggal yang merdu—tanda POST (Power-On Self Test) berhasil. Syukurlah.

Layar mulai menampilkan teks boot DOS yang familier. Memori diperiksa (64MB, sebuah kemewahan di tahun '98), driver `HIMEM.SYS` dan `EMM386.EXE` dimuat. Kemudian, baris baru muncul:
`Loading AquaDOS Kernel v3.11... OK.`
`Loading Driver Darurat LUMUTKIL.SYS...`

Ada jeda yang menegangkan. Lampu hard drive berkedip-kedip liar. Lalu...
`LUMUTKIL.SYS loaded successfully. WARNING: Aggressive Algae Annihilation Mode ACTIVE.`
`Executing AUTOEXEC.BAT...`
`PATH=C:\DOS;C:\AQUADOS;C:\UTIL`
`PROMPT $P$G`
`MOUSE.COM loaded.`
`Starting AquaDOS Interface...`

Prompt `C:\AQUADOS>` muncul kembali. Tapi kali ini, terdengar suara dengungan rendah dari arah kolam. Pompa filter mulai hidup! Pak Purnomo bersorak lega.

Ia berjalan ke tepi kolam. Air mulai bergerak lebih deras melalui pipa-pipa filter. Gelembung-gelembung udara dari aerator tampak lebih banyak dan lebih bersemangat. Sistemnya hidup kembali!

Namun, ada sesuatu yang aneh. Koi Kripton, yang biasanya tenang, tampak gelisah. Ia berenang mondar-mandir dengan cepat di dekat dasar kolam, tepat di area di mana kabel data abu-abu yang mencurigakan itu masuk ke dalam kotak sambungan. Kripton sesekali menyenggol-nyenggol kotak itu dengan moncongnya, perilaku yang tidak pernah ia tunjukkan sebelumnya.

"Ada apa, Kripton?" tanya Pak Purnomo, merasa sedikit konyol berbicara pada ikan. "Filter sudah jalan lagi. Seharusnya kau senang."

Kripton mengabaikannya, terus menyenggol kotak sambungan.

Pak Purnomo mengernyit. Perilaku ikan itu aneh. Dan sekarang setelah filter berjalan lagi, ia menyadari sesuatu yang lain. Suara pompanya... sedikit berbeda. Lebih kasar. Dan lampu UV bawah air, yang seharusnya menyala redup, kini bersinar dengan intensitas ungu yang menyilaukan, membuat air di sekitarnya berpendar aneh. Protokol Darurat Lumut ini benar-benar agresif.

Ia kembali ke monitor. Mungkin ia harus memeriksa parameter `LUMUTKIL.SYS`. Tapi bagaimana caranya? Tidak ada dokumentasi. Ia memutuskan untuk mencoba perintah filter standar lagi, hanya untuk melihat apa yang terjadi.

`FILTER.BAT`
`ENTER`

Anehnya, kali ini tidak ada pesan `Bad command or file name`. Sebaliknya, layar menampilkan:
`Executing LUMUTKIL Protocol Override... Filter Cycle Forced. UV Intensity: MAX. Aeration: TURBO. Estimated Algae Kill Rate: 98.7% per hour.`
`WARNING: May affect non-algae lifeforms. Monitor fish behavior closely.`

"Mempengaruhi makhluk hidup non-alga?" Pak Purnomo merasa dingin menjalari punggungnya. Ia melirik Kripton, yang kini tampak lesu, mengambang diam di dekat senggolan terakhirnya pada kotak sambungan.

## Misteri Kabel Abu-abu dan Sabotase Amfibi (atau Ikan?)

Perasaan tidak enak menyelimuti Pak Purnomo. Protokol darurat ini mungkin terlalu kuat. Ia harus menghentikannya dan mencari tahu apa yang sebenarnya terjadi pada `FILTER.BAT` yang asli.

Ia memutuskan untuk melakukan sesuatu yang seharusnya ia lakukan dari awal: inspeksi fisik menyeluruh. Dengan membawa senter (meskipun hari masih sore, tapi sudut-sudut taman bisa gelap) dan obeng, ia mendekati area rumah pompa dan kotak sambungan tempat kabel data abu-abu itu masuk.

Saat ia berjongkok untuk melihat lebih dekat, ia memperhatikan sesuatu yang tidak ia lihat sebelumnya. Kabel abu-abu itu, tepat sebelum masuk ke kotak sambungan, terlihat sedikit terkoyak. Ada bekas gigitan kecil di lapisan isolasi luarnya, memperlihatkan serabut kawat halus di dalamnya.

"Bekas gigitan?" gumamnya. Mungkinkah...? Tikus? Atau... katak? Katak tidak biasanya menggigit kabel. Tapi katak Bu Retno tadi pagi tampak mencurigakan.

Dengan hati-hati, ia membuka kotak sambungan kedap air. Bautnya memang berkarat dan agak sulit dibuka. Di dalamnya, papan sirkuit kecil menghubungkan kabel data serial ke relay yang mengontrol pompa dan lampu. Dan di sanalah ia melihatnya. Salah satu pin konektor serial DB9 tampak sedikit bengkok dan ada residu kehijauan samar di sekitarnya. Bukan korosi biasa. Lebih seperti... lendir kering?

"Katak sialan!" seru Pak Purnomo. Teorinya yang paling absurd ternyata benar! Katak itu pasti melompat ke atas kabel, mungkin tertarik pada dengungan listrik samar atau getarannya, dan entah bagaimana menyebabkan korsleting sesaat atau gangguan sinyal yang cukup untuk membuat AquaDOS tidak bisa membaca direktori `UTIL` dengan benar. Atau mungkin saat katak itu duduk di keyboard, ia tidak menekan `DELETE`, tapi menekan kombinasi tombol aneh (`Ctrl+Alt+SysRq` mungkin?) yang memicu mode diagnostik tersembunyi yang mengacaukan tabel alokasi file untuk sementara? Logika DOS memang terkadang seperti labirin cermin.

Tapi tunggu. Jika masalahnya adalah gangguan fisik pada kabel atau akibat ulah katak di keyboard, kenapa `CHKDSK` tidak menemukan error? Dan kenapa setelah me-reboot dengan protokol darurat, sistem bisa membaca drive `C:` lagi (meskipun `FILTER.BAT` tetap hilang)?

Ia menatap Kripton lagi. Ikan itu masih tampak lesu, tapi kini ia berenang pelan ke arah lain, ke sudut kolam di mana sebuah batu hias besar berbentuk kura-kura tergeletak. Kripton menyenggol batu itu beberapa kali.

Pak Purnomo mengernyit. Kenapa Kripton tertarik pada batu itu? Mungkinkah...? Ia mendekati batu kura-kura itu. Batu itu berat, tapi ia berhasil menggesernya sedikit. Di bawahnya, tersembunyi di antara lumpur halus dasar kolam, ada sebuah benda kecil berwarna krem.

Sebuah disket 3.5 inci.

Jantung Pak Purnomo serasa berhenti berdetak. Ia mengambil disket itu. Labelnya kosong, tapi ia mengenali disket itu. Itu adalah salah satu disket *backup* AquaDOS yang ia simpan di kaleng Khong Guan! Bagaimana bisa ada di dasar kolam?

Lalu ia teringat. Sekitar seminggu yang lalu, ia sedang melakukan pemeliharaan rutin di dekat gudang, membawa setumpuk disket *backup*. Seekor kucing liar tiba-tiba melompat keluar dari semak-semak, membuatnya kaget dan menjatuhkan beberapa disket. Ia pikir ia sudah memungut semuanya. Rupanya, satu terjatuh tanpa ia sadari, dan entah bagaimana terguling atau tertendang hingga masuk ke dalam kolam.

Dan Kripton... mungkinkah Kripton yang menemukannya? Dan menyembunyikannya di bawah batu? Tapi kenapa?

Sebuah teori baru yang lebih aneh mulai terbentuk di benak Pak Purnomo. Mungkinkah Kripton, dengan kecerdasannya yang misterius, tahu bahwa disket itu penting? Mungkinkah Kripton yang *menyebabkan* masalah dengan `FILTER.BAT` (mungkin dengan menyenggol sensor tertentu yang terhubung ke sistem input, meniru perintah `DEL` atau `REN`?) agar Pak Purnomo terpaksa mencari solusi lain, dan dalam prosesnya, menemukan disket *backup* yang hilang itu?

Itu benar-benar gila. Tapi perilaku Kripton hari ini... senggolannya pada kotak sambungan (mungkin mencoba menunjukkan kabel yang rusak *akibat* ulah katak), lalu senggolannya pada batu kura-kura... seolah-olah ikan itu sedang memberinya petunjuk. Sebuah *breadcrumb trail* versi akuatik.

Pak Purnomo menatap disket basah di tangannya, lalu ke Kripton yang kini berenang lebih tenang, lalu ke monitor yang masih menampilkan peringatan mengerikan dari `LUMUTKIL.SYS`.

Masalahnya mungkin kombinasi dari beberapa hal: gangguan fisik pada kabel (mungkin karena katak), yang menyebabkan sistem salah membaca direktori, dan kebetulan file `FILTER.BAT` menjadi 'korban' dari kesalahan pembacaan itu (seolah-olah terhapus, padahal mungkin hanya tidak terindeks dengan benar untuk sementara). Dan Kripton... entah bagaimana mencoba 'membantu' dengan cara yang hanya bisa dipahami oleh logika seekor ikan koi yang mungkin terlalu banyak terpapar radiasi monitor CRT dan perintah DOS.

"Baiklah, Kripton," kata Pak Purnomo pelan. "Mari kita coba cara ini."

Ia kembali ke gudang, mengeringkan disket *backup* itu dengan hati-hati menggunakan pengering rambut istrinya (di setelan paling rendah), lalu memasukkannya ke drive A:. Kali ini, ia menyalin file `FILTER.BAT` dari disket *backup* itu ke direktori `C:\UTIL`.

Kemudian, ia me-reboot sistem sekali lagi, kali ini memastikan `CONFIG.SYS` dan `AUTOEXEC.BAT` kembali ke versi asli (non-LUMUTKIL).

Setelah proses boot selesai, dengan sedikit ketegangan, ia mengetik:
`FILTER.BAT`
`ENTER`

Layar menampilkan: `AquaDOS Filter Cycle Initiated. Parameters: Normal. UV Intensity: Low. Aeration: Standard.`

Suara pompa kembali normal. Lampu UV meredup ke tingkat wajar. Kripton berenang dengan anggun di tengah kolam. Semuanya kembali seperti semula.

Pak Purnomo tersenyum lega. Ia menatap kabel abu-abu yang terkoyak itu. Besok ia akan menggantinya. Ia juga akan memasang pagar kecil di sekitar keyboard untuk mencegah invasi amfibi di masa depan. Dan ia akan lebih memperhatikan Kripton. Mungkin memberinya pakan ekstra berkualitas tinggi malam ini. Siapa tahu, mungkin ikan itu memang layak mendapatkannya.

Di sudut taman, seekor katak hijau belang mengintip dari balik pot bunga aglaonema, matanya berkedip lambat. Ia tampak puas. Atau mungkin hanya kenyang setelah makan serangga. Sulit dibedakan pada katak.

---

**Illustration:** "An old, slightly weathered IBM Model M keyboard sits precariously on the edge of a beautiful koi pond. Next to it, a bulky, water-resistant acrylic case houses a glowing green monochrome CRT monitor displaying a `C:\AQUADOS>` prompt and a 'Bad command or file name' error. An elderly Indonesian man (Pak Purnomo) wearing a perplexed expression is kneeling beside it, screwdriver in hand, peering suspiciously at a thick, slightly gnawed grey serial cable snaking towards a rusty junction box near the water pump. In the pond, a large, elegant Sanke Ginrin koi fish (Kripton) seems to be intelligently nudging the junction box with its snout. Nearby, a green striped frog nonchalantly sits on a lily pad, looking smug. The scene is absurdly technical yet serene, set in a lush backyard garden. Style: Whimsical, slightly cartoonish realism."