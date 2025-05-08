# Komputasi Dorong Balik dan Secangkir Kopi Pahit

Di sudut paling berdebu dan paling sering diabaikan di Bandara Udara Internasional Kipas Angin Berputar, sebuah eksperimen yang menentang akal sehat dan hukum termodinamika sedang berlangsung. Eksperimen ini melibatkan sebuah mesin jet terbaru, berkilauan dan mengancam, serta sebuah sistem operasi yang wanginya seperti nostalgia dan plastik yang sedikit meleleh. Tujuan mulianya? Membuat mesin jet tersebut beroperasi penuh hanya dengan perintah-perintah teks di layar hitam kehijauan. Sebuah gagasan yang hanya bisa lahir dari benak Profesor Adiratna Ketipung.

## Babak Pertama: Inisialisasi dan Ketidakpastian Disk Drive

"Ujang, coba `FORMAT A: /S /Q` dulu. Siapa tahu sektor boot-nya korup lagi," ujar Profesor Adiratna Ketipung, mengelap kacamata tebalnya dengan ujung jas laboratorium yang bernoda oli dan saus kacang.

Montir Ujang Flopi menghela napas panjang, suara yang sudah terlalu sering ia keluarkan sejak ditugaskan ke Proyek Turbo-DOS ini. Di hadapannya, terpasang pada sebuah dudukan tes improvisasi yang terbuat dari rak buku baja bekas dan beberapa ban truk, adalah Mesin Jet Heksagon-Magnifiko 7X-DOS Edition. Sebuah keajaiban teknik penerbangan modern, kecuali satu hal: port serial besar dan sebuah drive floppy disk 3.5 inci tertanam canggung di sisi casing titaniumnya. Sebuah layar CRT monokrom kecil, yang diselamatkan dari komputer era Perang Dingin, menempel di sebelahnya, menampilkan kursor hijau yang berkedip sabar: `C:\>`.

"Tapi, Prof," Ujang mencoba berargumen, tangannya memegang disket berlabel 'Sistem Inti Jet v.3.11 rev B - JANGAN DITIMPA!'. "Ini disket sistemnya. Kalau diformat, ya... hilang semua, Prof. Kita harus mulai lagi dari menyalin `COMMAND.COM`."

Profesor Ketipung melambaikan tangannya dengan gaya seorang konduktor orkestra yang baru saja mendengar nada fals. "Justru itu intinya, Ujang! Mungkin ada file residu dari tes kemarin yang menyebabkan *pointer stack overflow* pada injektor bahan bakar virtual. Fomat cepat (`/Q`) lalu salin ulang pakai `SYS A:` dari disket master cadangan. Logis, kan?"

Ujang tidak melihat sisi logisnya sama sekali. Ia lebih khawatir tentang kemungkinan *pointer stack overflow* yang sesungguhnya, yaitu oli muncrat ke matanya jika mesin ini tiba-tiba bersin karena salah ketik perintah. Tapi ia dibayar bukan untuk berdebat logika dengan Profesor Ketipung, melainkan untuk memastikan disket tidak meleleh di dalam drive karena panas mesin—sebuah kejadian yang sudah terjadi dua kali minggu ini.

Dengan enggan, Ujang memasukkan disket master cadangan ke drive A: (yang terhubung ke mesin jet via kabel pita lebar yang tampak rapuh), mengetik `FORMAT A: /S /Q`, dan menekan Enter. Layar monokrom menampilkan pesan konfirmasi. Ujang mengonfirmasi. Drive floppy berderak-derak dengan suara yang tidak meyakinkan.

"Nah, bagus!" seru Profesor Ketipung. "Sekarang, kita coba boot lagi. Masukkan disket Sistem Inti yang baru diformat itu."

Ujang menukar disket. Ia menekan Ctrl+Alt+Del pada keyboard Cherry MX Blue antik yang terhubung ke port serial mesin jet. Layar menjadi hitam sejenak, lalu menampilkan logo energi startup minimalis: sebuah gambar ASCII sederhana dari turbin jet. Di bawahnya muncul teks:

`Memulai MS-DOS Jet Propulsion Edition 6.22...`
`HIMEM.SYS Terinstalasi.`
`EMM386.EXE Terinstalasi dengan Bingkai Halaman di D000.`
`Memuat Driver Turbin Kustom... TURBINE.SYS OK.`
`Memuat Driver Afterburner... AFTERBURN.DRV Gagal Memuat. Kesalahan: File tidak ditemukan.`
`Konfigurasi Sistem Jet Selesai dengan 1 Kesalahan.`

`C:\>`

"Nah, kan!" Profesor Ketipung menunjuk layar dengan jari telunjuk gemetar karena antusiasme. "Driver Afterburner gagal dimuat. Ini pasti karena file `AUTOEXEC.BAT` belum kita edit untuk menghapus parameter `/IGNITE_IMMEDIATELY`. Coba `EDIT C:\AUTOEXEC.BAT`."

Ujang membuka editor teks biru legendaris itu. Di dalamnya terdapat baris-baris perintah yang tampak seperti campuran resep masakan rahasia dan mantra pemanggilan kuno:

```
@ECHO OFF
PROMPT $P$G
PATH C:\DOS;C:\JETUTIL;C:\ENGCTRL
SET TEMP=C:\TEMP
LH MOUSE.COM /Y
LH SMARTDRV.EXE /X
REM LH AFTERBURN.DRV /IGNITE_IMMEDIATELY /MAYBE_LATER /CHECK_FUEL:LOW
LH AFTERBURN.DRV /TEST_MODE_ONLY /VERBOSE
CALL JETSTART.BAT /SEQUENCE:ALPHA
```

"Hapus REM di depan baris LH AFTERBURN.DRV yang pertama itu, dan tambahkan REM di depan yang kedua. Jangan lupa `/CHECK_FUEL:LOW` diganti `/CHECK_FUEL:FULL`, kita baru isi tangki kemarin," instruksi Profesor Ketipung.

Ujang melakukan perubahan, menyimpan file, dan me-reboot mesin jet (lagi). Kali ini, semua driver berhasil dimuat. Kursor `C:\>` berkedip dengan angkuh.

"Sempurna!" pekik Profesor Ketipung. "Sekarang, Ujang, momen kebenaran. Ketik `JETSTART`."

Ujang menelan ludah. Ia mengetik `J-E-T-S-T-A-R-T` dan menekan Enter.

## Babak Kedua: Bunyi Bip yang Meragukan dan Aroma Ozon

Alih-alih suara deru turbin yang memekakkan telinga, yang terdengar adalah serangkaian bunyi bip dari speaker PC internal mesin jet tersebut. Polanya aneh: Bip-bip-bip... biiiiiip... bip.

Layar menampilkan:
`Memulai Urutan Pengapian Alpha...`
`Menganalisis Komposisi Udara... OK.`
`Memeriksa Tekanan Oli... 78 PSI (Optimal).`
`Memutar Bilah Kompresor Awal... Kode Bip 3-1-1. Memori VGA Internal Tidak Merespon.`
`Urutan Dibatalkan. Kesalahan 0xFA: Kegagalan Subsistem Grafis Turbin.`

`C:\>`

Profesor Ketipung mengernyit. "Subsistem grafis turbin? Sejak kapan turbin perlu VGA? Ini pasti ulah driver `SMARTDRV.EXE` yang terlalu agresif melakukan caching. Coba `EDIT C:\CONFIG.SYS`."

Ujang, dengan kesabaran seorang biksu yang sedang bermeditasi di tengah pasar malam, membuka file konfigurasi.

"Tambahkan parameter `/L` setelah `SMARTDRV.EXE` di `AUTOEXEC.BAT`. Itu akan memaksanya memuat di memori konvensional, bukan UMB. Mungkin ada konflik alamat memori dengan chip grafis imajiner turbin ini," jelas Profesor Ketipung, seolah itu hal paling wajar di dunia.

Ujang melakukan perubahan, menyimpan, dan me-reboot. Lagi.

Kali ini, setelah mengetik `JETSTART`, tidak ada bunyi bip aneh. Yang ada adalah suara mendengung rendah, seperti kulkas tua yang sedang berjuang. Perlahan, bilah-bilah di depan mesin jet mulai berputar. Sangat pelan.

Layar menampilkan log:
`Memulai Urutan Pengapian Alpha...`
`Menganalisis Komposisi Udara... OK.`
`Memeriksa Tekanan Oli... 79 PSI (Optimal).`
`Memutar Bilah Kompresor Awal... Kecepatan: 5 RPM.`
`Meningkatkan Kecepatan... 10 RPM.`
`Meningkatkan Kecepatan... 15 RPM.`
`Memeriksa Suhu Ruang Bakar... 28 Derajat Celsius (Ambient).`
`Mencoba Injeksi Bahan Bakar Awal...`

Terdengar suara 'klik' pelan dari dalam mesin, diikuti desisan halus. Bau samar minyak tanah tercium, bercampur dengan aroma ozon khas dari peralatan elektronik tua yang bekerja keras.

`Injeksi Berhasil. Memulai Pengapian Plasma...`

Layar tiba-tiba dipenuhi artefak grafis aneh, karakter-karakter ASCII acak berkedip-kedip seperti sedang disko. Lalu muncul pesan besar:

`╔═════════════════════════════════════════════════════════╗`
`║ Peringatan! Ketidakstabilan Medan Plasma Terdeteksi! ║`
`║                Saran: Jalankan SCANDISK? (Y/N)          ║`
`╚═════════════════════════════════════════════════════════╝`

"SCANDISK?!" Ujang berseru, setengah panik, setengah tidak percaya. "Prof, mesin jet minta di-Scandisk!"

Profesor Ketipung justru tampak gembira. "Brilian! Ini menunjukkan sistem operasinya memiliki kesadaran diri akan potensi korupsi data pada medan plasma! Tentu saja kita jalankan Scandisk! Tekan 'Y', Ujang!"

Ujang menekan 'Y'. Layar berubah menjadi antarmuka Scandisk biru klasik, lengkap dengan representasi blok-blok data yang sedang diperiksa.

`Memeriksa Drive C (Unit Propulsi Utama)...`
`Pemeriksaan Direktori... OK.`
`Pemeriksaan Alokasi File... OK.`
`Pemeriksaan Permukaan Medan Plasma...`
`Blok ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░`
`Blok █████████████████░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░`
`Blok ███████████████████████████████░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░`
`Blok ████████████████████████████████████████B░░░░░░░░░░░░░░░░░░░░░░`
`Menemukan Sektor Buruk pada Medan Plasma. Tandai sebagai Buruk? (Y/N)`

"Tandai saja, tandai!" kata Profesor Ketipung tak sabar. "Sektor buruk kecil tidak akan memengaruhi daya dorong secara signifikan. Paling hanya sedikit cegukan saat kecepatan Mach 1."

Ujang menekan 'Y'. Scandisk menyelesaikan pemeriksaannya dan melaporkan satu sektor buruk telah ditandai. Layar kembali ke prompt `C:\>`.

"Oke, coba `JETSTART` lagi. Kali ini pasti berhasil," ujar Profesor Ketipung penuh keyakinan.

Ujang mengetik perintah itu sekali lagi, jarinya sedikit gemetar.

## Babak Ketiga: Perintah Rahasia dan Turbulensi Tak Terduga

Mesin kembali mendengung, kali ini lebih mantap. Putaran bilah kompresor meningkat lebih cepat: 50 RPM, 100 RPM, 500 RPM. Suara mendengung berubah menjadi siulan rendah.

`Memulai Urutan Pengapian Alpha (Percobaan ke-3)...`
`Memeriksa Integritas Medan Plasma (Pasca-Scandisk)... OK.`
`Memutar Bilah Kompresor... 1000 RPM.`
`Injeksi Bahan Bakar Stabil.`
`Memulai Pengapian Plasma... BERHASIL.`

Terdengar suara 'WHOOSH' lembut dari dalam mesin, seperti naga yang baru bangun tidur dan menguap. Suhu di sekitar mesin mulai terasa hangat. Siulan berubah menjadi raungan rendah yang bergetar.

`Pengapian Berhasil. Ruang Bakar Stabil pada 800 Derajat Celsius.`
`Meningkatkan Daya Dorong ke Idle... 15% Thrust.`

Raungan mesin semakin keras, getarannya mulai terasa di lantai beton hanggar. Debu-debu beterbangan. Ujang mundur beberapa langkah, matanya terpaku pada layar monokrom.

`Daya Dorong Idle Tercapai. Sistem Stabil.`
`Menunggu Perintah Selanjutnya.`
`C:\ENGCTRL\THRUST>`

"Berhasil! BERHASIL!" Profesor Ketipung melompat-lompat kecil, hampir menjatuhkan disket berlabel 'GAME ULAR CADANGAN - JIKA BOSAN'. "Aku tahu DOS bisa melakukannya! Efisien, stabil, tanpa GUI yang memakan memori!"

Ujang hanya bisa menggelengkan kepala, meskipun sedikit lega karena mesin itu tidak meledak atau meminta diformat ulang lagi. "Sekarang apa, Prof?"

"Sekarang kita uji daya dorongnya! Coba ketik `SET THRUST=50%`," perintah Profesor.

Ujang mengetik perintah tersebut. Raungan mesin meningkat drastis, suaranya memantul di dinding hanggar. Rak buku baja yang menjadi bagian dari dudukan tes mulai bergetar hebat. Baut-bautnya tampak meregang.

`Meningkatkan Daya Dorong... 25%... 35%... 45%...`
`ERROR: Parameter Gaya Gravitasi Tidak Valid. Harap Jalankan 'GRAVUTIL /CALIBRATE'.`
`Mengurangi Daya Dorong ke Mode Aman (10%).`

Raungan mesin mereda kembali. Layar menampilkan prompt `C:\ENGCTRL\THRUST>`.

Profesor Ketipung menepuk dahinya. "Ah, benar! Utilitas kalibrasi gravitasi! Aku lupa menjalankannya setelah kita memindahkan mesin ke dudukan tes baru ini. Cepat, Ujang, ketik `CD \JETUTIL` lalu `GRAVUTIL /CALIBRATE /AUTO`."

Ujang mengetik perintah-perintah itu. Program kalibrasi berjalan, menampilkan serangkaian angka dan grafik ASCII yang bergerak-gerak. Setelah sekitar satu menit, program selesai.

`Kalibrasi Gravitasi Lokal Selesai. Konstanta G = 9.801 m/s² (Sedikit di bawah standar, mungkin karena kualitas kopi pagi ini).`

"Kopi?" Ujang bergumam. "Sejak kapan mesin jet peduli kualitas kopi?"

"Itu hanya... quirk pemrograman," jawab Profesor Ketipung cepat. "Sentuhan personal. Sekarang kembali ke direktori `ENGCTRL` dan coba `SET THRUST=50%` lagi."

Ujang kembali ke direktori kontrol dan mengetik perintah daya dorong. Kali ini, raungan mesin meningkat tanpa interupsi. Angin kencang menerpa bagian belakang hanggar, meniupkan kalender dinding bergambar pemandangan Danau Toba tahun 1998.

`Daya Dorong Stabil pada 50%. Suhu: 1100 C. Tekanan: Stabil.`
`C:\ENGCTRL\THRUST>`

"Luar biasa!" seru Profesor. "Coba 75%!"

Ujang mengetik `SET THRUST=75%`. Raungan menjadi memekakkan telinga. Getaran semakin kuat. Salah satu ban truk di dudukan tes mulai kempes perlahan.

`Daya Dorong Stabil pada 75%. Suhu: 1350 C. Afterburner Siaga.`
`C:\ENGCTRL\THRUST>`

"Sekarang, Ujang," mata Profesor Ketipung berbinar liar. "Momen puncak! Aktifkan afterburner! Ketik `AFTERBURN ENGAGE /MAX`!"

"Prof, yakin?" tanya Ujang ragu. Dudukan tes itu tampak semakin tidak stabil. "Hanggar ini mungkin tidak cukup besar..."

"Omong kosong! Ini sains!" balas Profesor. "Ketik!"

Dengan perasaan pasrah, Ujang mengetik perintah itu dan segera menekan Enter, lalu refleks menutup telinganya.

`Mengaktifkan Afterburner... Tahap 1... Tahap 2...`
`Injeksi Bahan Bakar Sekunder...`
`ERROR 404: NOZZLE.SYS Not Found.`
`Pembakaran Tidak Sempurna Terdeteksi.`
`Memulai Prosedur Darurat... FLUSH MEMORY AND REBOOT? (Y/N)_`

Sebelum Ujang bisa bereaksi, terdengar suara 'POP' keras dari belakang mesin, diikuti semburan api berwarna oranye kehijauan yang tidak terkendali, bukan dari nosel utama, tapi dari... drive floppy disk. Disket Sistem Inti yang ada di dalamnya terlontar keluar dengan kecepatan tinggi, terbakar seperti miniatur komet, dan menancap di dinding hanggar, meninggalkan bekas hangus berbentuk kotak.

Mesin jet terbatuk beberapa kali, mengeluarkan asap hitam pekat dari lubang drive floppy, lalu mati total. Layar monokrom menjadi gelap. Hening. Hanya suara desisan ban truk yang kempes mengisi keheningan hanggar.

Profesor Ketipung menatap disket yang menancap di dinding, lalu ke mesin yang mati. Wajahnya tidak menunjukkan kekecewaan, melainkan pencerahan.

"Eureka!" serunya tiba-tiba. "Aku tahu kesalahannya! Kita lupa memuat driver `ANSI.SYS` di `CONFIG.SYS`! Bagaimana mungkin afterburner bisa menampilkan grafik api yang benar di layar tanpa dukungan kode escape ANSI?"

Ujang tidak berkata apa-apa. Ia hanya berjalan perlahan ke arah dispenser air di sudut hanggar. Ia merasa sangat, sangat perlu minum. Mungkin secangkir kopi pahit, seperti yang disebutkan dalam kalibrasi gravitasi tadi. Atau mungkin, ia hanya perlu mencari pekerjaan baru. Menjadi teknisi mesin fotokopi terdengar sangat menarik saat ini. Di suatu tempat yang jauh dari `C:\>` dan bau ozon campur minyak tanah. Mungkin di Lembah Kursor Berkedip, ia mendengar di sana udaranya segar.

---
**Illustration:** "An absurd scene inside a dusty hangar: a sleek, modern jet engine rests awkwardly on a makeshift stand made of old metal bookshelves and truck tires. A small, old monochrome CRT screen attached to the engine displays a blue DOS SCANDISK interface checking 'Plasma Field Surface'. A mechanic in a greasy uniform looks horrified as the screen shows 'Bad Sector Found on Plasma Field'. Beside him, an eccentric professor with wild hair and thick glasses beams with excitement, pointing enthusiastically at the screen. A faint smell of ozone and burnt plastic seems to emanate from the scene."