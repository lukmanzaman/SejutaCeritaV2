# Hari Ketika Kursor Berkedip Mengatur Jadwal Terbang

Agus Piranha, seorang pria paruh baya dengan kecintaan berlebih pada sambal terasi dan kemeja batik motif ikan cupang, hanya punya satu tujuan sederhana hari itu: terbang dari kota metropolis tempatnya bekerja lembur tanpa henti ke Pulau Bumbu Rujak untuk reuni keluarga yang melibatkan acara bakar ikan skala masif. Namun, takdir, atau lebih tepatnya sistem penjadwalan tiket promo yang serampangan, membawanya ke Bandara Internasional Rengasdengklok Utara Extensi 3B, sebuah fasilitas yang namanya saja sudah menyiratkan kerumitan birokrasi dan kemungkinan tersesat di antara terminal ekstensi. Agus tak tahu bahwa kerumitan sesungguhnya bukan terletak pada denah bandara, melainkan pada sistem operasinya yang tampak terawetkan dari zaman batu komputasi.

## Selamat Datang di Rengasdengklok Utara Extensi 3B, Mohon Ketik `LOGIN`

Begitu melangkah masuk melalui pintu geser otomatis yang bergerak dengan kecepatan glasial sambil mengeluarkan bunyi *beep* monoton khas speaker internal PC XT, Agus langsung disambut pemandangan ganjil. Tidak ada layar LCD warna-warni yang menampilkan jadwal penerbangan atau iklan parfum terbaru. Sebagai gantinya, di dinding utama tergantung monitor CRT raksasa berwarna hijau fosfor, menampilkan teks berkedip:

`C:\BANDARA\UTAMA>`
`MASUKKAN NAMA PENGGUNA:`

Di bawahnya, sebuah keyboard mekanik besar dengan tombol-tombol menguning terpasang di dinding. Beberapa calon penumpang lain tampak kebingungan, mencoba menekan tombol acak atau sekadar menatap layar dengan pandangan kosong. Seorang ibu-ibu mencoba memasukkan kartu kredit ke slot disket 5.25 inci yang entah kenapa ada di samping keyboard.

"Permisi," Agus menyapa seorang petugas berseragam biru pudar yang sedang menyapu lantai dengan sapu lidi sambil bersiul lagu tema permainan *Tetris*. Nama di seragamnya terbaca "Slamet Gundul". Kepala Pak Slamet memang mencerminkan namanya, berkilau seperti bola biliar di bawah lampu neon bandara yang berkedip-kedip tak teratur.

"Ya, Mas?" sahut Slamet Gundul, berhenti menyapu sejenak.

"Ini... bagaimana cara lihat jadwal penerbangan atau cari konter check-in?" tanya Agus, menunjuk monitor hijau itu.

Slamet Gundul manggut-manggut penuh pengertian. "Oh, gampang, Mas. Ketik saja `LOGIN` terus tekan Enter. Nanti kalau ditanya *password*, ketik `TAMU123`. Terus kalau sudah masuk *prompt* `C:\>`, ketik `DIR /P` untuk lihat daftar direktorinya pelan-pelan. Nanti cari direktori `PENERBANGAN`, masuk pakai perintah `CD PENERBANGAN`. Di dalamnya, ada file `JADWAL.TXT`. Buka pakai `TYPE JADWAL.TXT | MORE` biar nggak langsung *scroll* ke bawah."

Agus mengerjap. "Pakai... perintah DOS?"

"Lho iya, Mas. Ini kan bandara modern," jawab Slamet Gundul dengan bangga. "Pakai Sistem Operasi Bandara Handal, disingkat SOBH. Stabil, efisien, anti-virus, soalnya virus zaman sekarang mana kenal sama sistem beginian." Ia kembali menyapu, meninggalkan Agus yang termangu di depan keyboard antik itu.

Dengan ragu, Agus mengetikkan perintah-perintah yang disebutkan Slamet. Tangannya terasa kaku di atas keyboard yang responsnya mirip mesin ketik manual itu. Setelah beberapa kali salah ketik (`BAD COMMAND OR FILE NAME`, keluh monitor hijau itu), Agus berhasil masuk ke direktori `PENERBANGAN` dan menemukan `JADWAL.TXT`.

File itu berisi daftar penerbangan dalam format teks sederhana, dipisahkan oleh tabulasi yang tidak rata. Penerbangannya ke Pulau Bumbu Rujak, Maskapai Merpati Kertas nomor penerbangan MK-086, terdaftar di Konter C, Sektor `DISK03`. Untuk menuju ke sana, Agus harus mengetik `CD ..\KONTER\SEKTOR03` dari *prompt* saat ini. Rasanya seperti sedang melakukan navigasi *file system* daripada mencari konter check-in.

## Check-in Dengan Perintah `COPY A:\TIKET.TXT C:\PENERBANGAN\TERJADWAL`

Konter C ternyata tidak lebih modern. Di belakang meja panjang berwarna krem pudar, duduklah Slamet Gundul, yang rupanya merangkap sebagai petugas check-in. Tidak ada komputer layar sentuh atau pemindai barcode. Yang ada hanyalah sebuah monitor CRT hijau lagi, sebuah keyboard, dan tumpukan disket 5.25 inci serta 3.5 inci dalam berbagai warna.

"Lho, Mas Agus Piranha, ya? Yang tadi tanya `LOGIN`?" sapa Slamet Gundul ramah. "Mau check-in ke Pulau Bumbu Rujak? Sebentar, saya cek dulu partisinya."

Ia mengetik beberapa perintah dengan kecepatan mengagumkan. `CHKDSK C: /F`. Monitor menampilkan serangkaian teks tentang pemeriksaan *cluster* dan alokasi *file*. "Aman," gumamnya puas. "Silakan tiket dan KTP-nya, Mas."

Agus menyerahkan KTP dan bukti pemesanan tiket yang sudah ia cetak di kertas HVS biasa. Slamet Gundul mengambilnya, lalu meletakkannya di samping keyboard. Ia mengambil sebuah disket 5.25 inci berwarna biru langit.

"Ini tiketnya formatnya apa ya, Mas? `.TXT`, `.DOC`, atau `.WPS`?" tanya Slamet.

"Ini... kertas, Pak," jawab Agus bingung.

"Oh, manual input berarti," kata Slamet tanpa terkejut. Ia mulai mengetik data diri Agus dan detail penerbangan ke dalam sebuah *interface* mirip editor teks `EDIT.COM`. "Nama: Agus Piranha. Tujuan: Pulau Bumbu Rujak. Kode bandara tujuan... sebentar, saya `LOOKUP` dulu di `BANDARA.DAT`." Ia mengetik lagi. `TYPE BANDARA.DAT | FIND "Bumbu Rujak"`. "Ah, ketemu. Kodenya `PBR`. Oke. Jumlah bagasi?"

"Satu koper, Pak. Sekitar 15 kilo," kata Agus.

Slamet Gundul mengambil disket biru tadi. "Baik. Ini disket untuk bagasinya, Mas. Tolong dijaga baik-baik. Nanti pas ambil bagasi di tujuan, serahkan disket ini ke petugas. Data kopernya sudah saya `COPY`-kan ke sini." Ia menyerahkan disket rapuh itu pada Agus. Di label disket tertulis tangan: `AGUS_P.KPR`.

"Pakai disket?" tanya Agus tak percaya. "Kalau rusak atau kena magnet bagaimana?"

"Tenang, Mas. Disketnya sudah di-`FORMAT` dengan *bad sector check* menyeluruh. Dan kita selalu simpan *backup* di *tape drive* LTO-Generasi Minus Dua," jelas Slamet dengan nada menenangkan. "Untuk bagasi kabin, ada tas ransel ya? Mau di-`ATTRIB +H` (Hidden) atau `+R` (Read-Only)?"

"Maksudnya?"

"Kalau di-`ATTRIB +H`, nanti tidak terlalu kelihatan mencolok di kabin. Kalau `+R`, tidak bisa sembarangan dimasuki atau dikeluarkan barangnya sama orang lain tanpa perintah khusus," terang Slamet.

Agus hanya bisa pasrah. "Yang biasa saja, Pak."

"Oke, standar `ARCHIVE` saja berarti," putus Slamet sambil mengetik `ATTRIB A:\TAS_KABIN.DAT +A`. Ia kemudian mencetak boarding pass Agus menggunakan printer dot-matrix yang berisik. Kertasnya panjang, bersambung, dengan lubang-lubang di pinggirnya. Tulisannya samar-samar dan menggunakan font Courier New. Di bagian bawah tertera: `Waktu Boarding: C:\>TIME 14:30:00.00`.

## Kopi `MODE CON COLS=40 LINES=25` dan Pengumuman `BEEP BEEP`

Setelah melewati proses check-in yang terasa seperti sesi tutorial MS-DOS, Agus merasa butuh kafein. Ia mencari kedai kopi dan menemukan sebuah tempat bernama "Kafe ASCII". Menunya benar-benar ditampilkan dalam seni ASCII di monitor hijau lainnya. Kopi Hitam digambarkan dengan karakter `#` dan `~`, sementara Teh Manis memakai karakter `|` dan `-`.

Agus memesan Kopi Hitam. Barista, seorang pemuda dengan rambut gaya *mullet* yang ironis, mengetik `ORDER KOPI_HITAM QTY=1 CUSTOMER=AGUS_P` pada terminalnya. Beberapa saat kemudian, secangkir kopi disajikan. Rasanya... standar. Mungkin sedikit terasa seperti ozon dari monitor CRT.

Sambil menyeruput kopinya, Agus memperhatikan papan pengumuman penerbangan utama. Alih-alih layar digital, bandara ini menggunakan printer dot-matrix raksasa yang tergantung di langit-langit. Setiap ada pembaruan status penerbangan, printer itu akan berderak berisik mencetak baris baru di gulungan kertas besar, diikuti bunyi `BEEP` keras dari speaker PC yang terhubung entah ke mana.

Tiba-tiba, terdengar serangkaian bunyi `BEEP-BEEP-BEEP` yang agak panik, diikuti derak printer yang mencetak:

`Penerbangan XY-777 ke Kota Angin Puyuh - STATUS: DELAYED (Reason: File SYSTEM.IO not found)`
`Penerbangan ZQ-101 ke Lembah Gema - STATUS: CANCELLED (Reason: Disk Full. Please run CLEANUP.BAT)`

Lalu, untuk penerbangan Agus:
`Penerbangan MK-086 ke Pulau Bumbu Rujak - STATUS: ON SCHEDULE (Memory available: 512 KB Free)`

Agus menghela napas lega, meski sedikit khawatir dengan sisa memori sistem yang tampaknya pas-pasan itu. Beberapa penumpang yang penerbangannya bermasalah mulai terlihat gelisah, mendekati meja informasi yang dijaga oleh—siapa lagi kalau bukan—Slamet Gundul, yang kini sedang menjelaskan cara menggunakan perintah `UNDELETE` untuk mencari tiket yang hilang.

Seorang pria bule tampak frustrasi. "Tapi... tapi pesawat saya batal karena disk penuh? Apa itu artinya?"

Slamet Gundul menjawab dengan sabar, "Artinya *hard drive* partisi `D:\PENERBANGAN\TERJADWAL` sudah penuh, Pak Bule. Perlu dijalankan `CLEANUP.BAT` untuk menghapus file `.TMP` dan log lama. Mungkin butuh waktu satu-dua jam. Bapak mau coba kompresi data penerbangan Bapak pakai `PKZIP`? Siapa tahu masih muat."

Pria bule itu hanya bisa memegangi kepalanya.

## Pemeriksaan Keamanan `CHKDSK /F` dan Gerbang `PASSWORD:`

Waktu boarding semakin dekat. Agus menuju pemeriksaan keamanan. Alih-alih mesin X-Ray modern, terdapat sebuah konveyor belt yang mengarah ke sebuah 'gerbang' aneh yang terbuat dari rangkaian kabel dan beberapa lampu indikator hijau dan merah. Di sampingnya, seorang petugas keamanan—lagi-lagi mirip Slamet Gundul, mungkin saudaranya?—memegang sebuah keyboard.

"Silakan letakkan tas kabin di konveyor, Mas," perintah petugas itu. Nama di seragamnya "Selamat Sentosa". Kembar identik, sepertinya.

Agus meletakkan ranselnya. Saat ransel melewati 'gerbang', lampu-lampu berkedip acak dan terdengar bunyi *clack-clack* dari dalam mesin. Di monitor petugas, muncul teks: `Running CHKDSK /F on D:\TAS_KABIN\AGUS_P.DAT...`

"Wah, ada beberapa *lost cluster* di sektor pakaian dalam sama *cross-linked file* antara charger hape dan buku catatan," komentar Selamat Sentosa sambil mengamati layar. "Mau coba diperbaiki otomatis, Mas?"

"Eh... iya?" jawab Agus ragu.

Selamat mengetik `Y` dan menekan Enter. Terdengar bunyi *beep* puas. `Scan complete. No major errors found.` "Aman, Mas. Silakan lewat gerbang."

Agus melangkah menuju gerbang detektor logam. Tidak ada bunyi alarm. Sebagai gantinya, sebuah layar kecil di atas gerbang menyala, menampilkan: `PASSWORD:`

"Kata sandinya apa?" tanya Agus pada Selamat.

"Standar saja, Mas. `PASSWORD`," jawab Selamat datar.

Agus agak heran, tapi ia mengucapkan kata "PASSWORD" dengan jelas. Lampu hijau di gerbang menyala. `ACCESS GRANTED.`

"Kok bisa?" gumam Agus sambil berjalan melewati gerbang.

"Itu teknologi pengenal suara *primitive*, Mas," jelas Selamat. "Hanya mengenali satu kata kunci spesifik. Sangat aman, karena siapa yang menyangka kata sandinya adalah `PASSWORD`?" Logika yang... kedap air, pikir Agus.

## Menunggu di Ruang `EDIT CONFIG.SYS`

Ruang tunggu keberangkatan terasa seperti masuk ke dalam file konfigurasi sistem. Dindingnya polos berwarna abu-abu kusam. Kursi-kursinya terbuat dari logam dingin, tersusun rapi dalam barisan lurus. Tidak ada jendela, hanya ventilasi udara yang mengeluarkan desisan pelan. Di beberapa sudut ruangan, terdapat terminal hijau lagi, menampilkan pesan `C:\WAITING_AREA>`.

Seorang penumpang mencoba membuat kursinya lebih nyaman dengan mengetik `SET SEAT=COMFORTABLE /PADDING:MAX` di salah satu terminal, namun hanya mendapat respons `Bad command or file name`. Penumpang lain terlihat panik mencoba menjalankan `FORMAT A:` pada boarding pass-nya, mungkin mengira itu cara untuk meng-upgrade kelas penerbangan. Slamet Gundul (atau salah satu kembarannya) dengan sigap mencegahnya, menjelaskan bahwa `FORMAT` akan menghapus data penerbangan dan kemungkinan besar membuatnya harus kembali ke konter check-in untuk `RECOVER` data dari *backup tape*.

Suasana di ruang tunggu itu anehnya tenang, meski absurd. Orang-orang pasrah menerima kenyataan bahwa mereka terjebak dalam antarmuka berbasis teks raksasa. Agus duduk di salah satu kursi logam, mengeluarkan disket bagasinya, dan mengamatinya seolah itu artefak dari peradaban yang hilang. Ia bertanya-tanya apakah ikan bakar di Pulau Bumbu Rujak sepadan dengan semua ini.

Tiba-tiba, terdengar pengumuman dari speaker internal PC yang dipasang di langit-langit: `BEEP BEEP BEEP! Perhatian penumpang penerbangan MK-086 ke Pulau Bumbu Rujak. Proses boarding akan dimulai. Silakan menuju Gerbang 3B. Mohon siapkan boarding pass dan identitas diri. Ketik Y untuk melanjutkan...` Tidak ada yang mengetik Y, tapi lampu di atas Gerbang 3B menyala hijau.

## Boarding Melalui `XCOPY /S /E` dan Pramugari Mbak Warung

Proses boarding di Gerbang 3B diawasi oleh petugas lain yang lagi-lagi mirip Slamet Gundul (mungkin ini program `CLONE.EXE` yang berjalan?). Petugas ini memeriksa boarding pass dot-matrix Agus dan KTP-nya.

"Oke, Mas Agus Piranha. Silakan masuk," katanya sambil mengetik sesuatu di terminalnya. `XCOPY C:\PENUMPANG\AGUS_P.DAT E:\PESAWAT\KABIN /S /E /V`. Terdengar bunyi *beep* konfirmasi. "Data sudah ditransfer ke sistem pesawat."

Agus berjalan melewati garbarata yang remang-remang, diiringi suara *humming* rendah. Di pintu pesawat, ia disambut oleh seorang pramugari yang penampilannya jauh dari standar maskapai penerbangan. Ia mengenakan kebaya modern berwarna cerah, rambut disanggul rapi, dan senyumnya lebar seperti pedagang di pasar pagi. Di *name tag*-nya tertulis "Mbak Warung".

"Sugeng rawuh, Mas Agus! Selamat datang di Merpati Kertas Air. Mau minum apa? Ada Es Teh `COLOR 0A` atau Kopi Tubruk `DEBUG`?" sapanya dengan logat medok yang kental.

Agus sedikit terkejut. "Nanti saja mungkin, Mbak."

"Oh, monggo. Nanti kalau mau pesan snack juga ada. Keripik Singkong Bad Sector, Pedas Manis Rasa `CHKDSK`, sama Permen Karet `SCANDISK`. Dijamin nagih!" tawarnya sambil mengarahkan Agus ke kursinya.

Interior pesawat itu juga unik. Kursinya standar, tapi di setiap sandaran kepala terdapat layar LCD monokrom kecil yang menampilkan `C:\>`. Tidak ada sistem hiburan dalam penerbangan kecuali mungkin mencoba menjalankan `GORILLA.BAS` jika kebetulan terinstal.

Saat semua penumpang sudah duduk, Mbak Warung berdiri di depan kabin untuk demo keselamatan. Alih-alih peragaan sabuk pengaman dan masker oksigen, ia memegang sebuah keyboard nirkabel.

"Bapak-bapak, Ibu-ibu, Mas-mas, Mbak-mbak," mulainya. "Demi keselamatan penerbangan, mohon perhatikan. Untuk mengencangkan sabuk pengaman, silakan ketik `FASTEN SEATBELT ON`. Untuk melonggarkan, `FASTEN SEATBELT OFF`. Dalam kondisi darurat, masker oksigen akan turun dari kompartemen `C:\SYSTEM\SAFETY`. Tarik masker, pasang menutupi hidung dan mulut, lalu ketik `ENABLE OXYGEN_FLOW`. Baju pelampung ada di bawah kursi Anda, aktifkan dengan perintah `INFLATE VEST`. Pintu darurat ada di `D:\EXIT` dan `E:\EXIT`. Untuk informasi lebih lanjut, silakan ketik `HELP SAFETY` di layar Anda."

Ia kemudian menekan `CLS` di keyboardnya, layar di depan semua penumpang menjadi bersih sesaat, lalu menampilkan diagram pohon direktori keselamatan (`TREE /F C:\SYSTEM\SAFETY`).

## Kapten Udara dan Lepas Landas dengan `AUTOEXEC.BAT`

Dari kokpit terdengar suara interkom. Bukan suara pilot yang tenang dan berwibawa seperti biasanya, melainkan suara yang sedikit serak dan penuh konsentrasi. "Selamat siang, para penumpang terhormat yang berhasil melewati *syntax check* di gerbang. Saya Kapten Udara, bersama Kopilot Data. Penerbangan kita ke Pulau Bumbu Rujak akan memakan waktu sekitar... sebentar saya `CALC` dulu... sekitar 1 jam 15 menit, tergantung *system load*. Cuaca di jalur penerbangan terpantau `STATUS: OK`, tapi mungkin ada sedikit `FRAGMENTATION` udara di ketinggian 30.000 kaki. Silakan duduk, rileks, dan pastikan *buffer cache* Anda dalam kondisi optimal."

Agus melirik ke arah kokpit yang pintunya sedikit terbuka. Ia bisa melihat Kapten Udara dan Kopilot Data duduk di depan deretan monitor hijau, sibuk mengetik di keyboard mekanik. Tidak ada tuas atau *yoke* modern, hanya tombol-tombol berlabel `THRUST_UP`, `THRUST_DOWN`, `FLAPS_DEPLOY`, `GEAR_TOGGLE`.

Mbak Warung kembali ke kursinya. Pesawat mulai bergerak perlahan dari gerbang. Terdengar suara Kapten Udara lagi, "Baik, kita mulai *pre-flight check*. Kopilot, `MEMMAKER`?"
"Sudah, Kapten. Memori konvensional 580 KB, *upper memory* 64 KB. Cukup untuk `KERNEL.SYS` dan `FLIGHT.EXE`."
"Bagus. `SCANDISK` roda?"
"Sedang berjalan... Selesai. Tidak ada *bad sector* di ban depan."
"Oke. Siapkan `AUTOEXEC.BAT` untuk lepas landas."

Pesawat berhenti sejenak di ujung landasan. Terdengar bunyi *beep* panjang dari kokpit, diikuti suara Kapten Udara yang mantap, "Menjalankan `TAKEOFF.BAT`... Sekarang!"

Mesin pesawat menderu keras. Di layar monokrom kecil di depan Agus, teks mulai bergulir cepat:
`Loading engine drivers... OK`
`Setting thrust to MAX... OK`
`Releasing brakes... OK`
`Monitoring airspeed... 80... 100... 120... V1... Rotate!`
`Executing LIFT_OFF.EXE...`
`Gear up command sent.`

Pesawat pun mengudara dengan mulus, meninggalkan Bandara Rengasdengklok Utara Extensi 3B yang absurd di bawah sana. Agus merasa sedikit lega, meski perjalanan ini terasa seperti mimpi demam seorang teknisi komputer tahun 1980-an.

## Krisis Disket dan Solusi Merpati Pos 5.25 Inci

Penerbangan berjalan relatif lancar selama sekitar 45 menit. Mbak Warung berkeliling menawarkan minuman `COLOR 0A` (yang ternyata es teh hijau) dan keripik Bad Sector (yang anehnya enak). Tiba-tiba, pesawat sedikit berguncang, dan lampu kabin berkedip. Di layar monitor Agus muncul pesan: `WARNING: General Protection Fault in module NAVIGASI.DLL at address 0x0F8A:0x00FF.`

Dari kokpit terdengar suara Kapten Udara yang sedikit tegang. "Kopilot, status sistem navigasi?"
"Ada *error*, Kapten! Sepertinya butuh *driver* `NAV_PATCH_PBR.SYS` untuk menyesuaikan dengan medan magnetik Pulau Bumbu Rujak. Saya coba muat dari disket cadangan." Terdengar bunyi drive disket berputar, lalu berhenti dengan bunyi *kreek* yang tidak meyakinkan. "Gagal, Kapten! `Read error on drive A:`. Disketnya korup!"

Suasana di kabin menjadi sedikit tegang, meskipun sebagian besar penumpang hanya menatap layar `C:\>` mereka dengan bingung. Agus mulai berkeringat dingin. Pulau Bumbu Rujak dikenal memiliki medan magnet aneh yang bisa mengacaukan instrumen navigasi modern, apalagi sistem berbasis DOS.

"Tenang semua," suara Kapten Udara berusaha menenangkan, meskipun terdengar sedikit gemetar. "Kita punya prosedur darurat untuk ini. Kopilot, aktifkan Protokol Merpati!"

Kopilot Data tampak mengetik cepat. `EXECUTE MERPATI_RESCUE.BAT`.

Beberapa saat kemudian, terdengar kepakan sayap di luar jendela kokpit. Agus, yang duduk di dekat depan, bisa melihat pemandangan yang luar biasa absurd: seekor merpati pos gemuk dengan tas kecil di punggungnya terbang mendekati jendela kokpit. Kopilot Data membuka jendela kecil di sampingnya (yang entah kenapa ada di pesawat komersial), dan merpati itu dengan patuh hinggap di lengannya.

Kopilot mengambil sebuah disket 5.25 inci dari tas kecil merpati itu. "Disket `NAV_PATCH_PBR.SYS` versi terbaru sudah diterima, Kapten! Dikirim langsung dari pusat data Merpati Kertas via udara."

Merpati itu diberi beberapa butir jagung sebagai upah, lalu terbang menjauh. Kopilot memasukkan disket baru itu ke drive A:. Terdengar bunyi putaran drive yang sehat. "Driver berhasil dimuat, Kapten! Navigasi kembali normal."

Agus hanya bisa menggelengkan kepala tak percaya. Solusi masalah teknologi tinggi dengan merpati pos dan disket 5.25 inci. Bandara dan maskapai ini benar-benar berada di dimensi lain.

## Mendarat Halus dengan `PARK` dan Keluar Melalui `EXIT`

Pendekatan ke Pulau Bumbu Rujak berjalan lancar setelah insiden disket merpati. Kapten Udara mengumumkan persiapan mendarat.

"Para penumpang, kita akan segera mendarat di Bandara Lokal Bumbu Rujak. Mohon kembalikan sandaran kursi ke posisi `DEFAULT`, lipat meja `TRAY.EXE`, dan pastikan semua *file* pribadi Anda sudah di-`SAVE`. Kopilot, jalankan `LANDING.BAT` dan jangan lupa `PARK` *hard drive* setelah roda menyentuh tanah."

Pesawat mendarat dengan guncangan minimal. Saat roda menyentuh landasan, terdengar bunyi *klik* lembut dari arah kokpit. "Head *hard drive* sudah di-*park*, Kapten. Aman untuk *shutdown*," lapor Kopilot Data.

Pesawat meluncur pelan menuju terminal sederhana Pulau Bumbu Rujak. Begitu mesin dimatikan, layar monokrom di depan Agus menampilkan pesan: `It is now safe to turn off your computer.` Lalu berubah menjadi `C:\>`.

Mbak Warung berdiri dan tersenyum. "Terima kasih sudah terbang bersama Merpati Kertas Air. Untuk keluar dari pesawat, silakan ketik `EXIT` di terminal terdekat atau tunggu sampai pintu terbuka secara manual oleh petugas darat."

Beberapa penumpang mencoba mengetik `EXIT`, tapi tidak terjadi apa-apa. Akhirnya, pintu pesawat dibuka dari luar oleh petugas darat yang mengenakan blangkon.

Agus mengambil ranselnya, mengucapkan terima kasih pada Mbak Warung, dan melangkah keluar menuju udara Pulau Bumbu Rujak yang hangat dan beraroma rempah. Ia berhasil. Ia sampai.

Di area pengambilan bagasi, ia menyerahkan disket `AGUS_P.KPR` kepada petugas (yang mirip Slamet Gundul tapi memakai kemeja pantai). Petugas itu memasukkan disket ke sebuah drive eksternal besar yang terhubung ke konveyor. Beberapa saat kemudian, koper Agus muncul. Ajaibnya, utuh.

Agus Piranha akhirnya bisa memulai liburannya. Namun, saat ia mencari taksi, ia melihat kendaraan umum di pulau itu: bemo-bemo tua yang dioperasikan dengan memasukkan kartu pons (punch card) ke sebuah slot di dashboard. Agus hanya bisa tersenyum kecut. Sepertinya petualangan teknologinya belum benar-benar berakhir.

---
**Illustration:** "A bewildered man in a batik shirt with fish patterns (Agus Piranha) stands inside a dimly lit airplane cabin. In front of him, a flight attendant in a bright kebaya (Mbak Warung) is smilingly holding up a large 5.25-inch floppy disk labeled 'Keripik Bad Sector'. The airplane seat in front of Agus has a small, green-text monochrome screen displaying a `C:\>` prompt. Outside the small airplane window, a fat carrier pigeon with a tiny backpack is visible flying alongside the plane."