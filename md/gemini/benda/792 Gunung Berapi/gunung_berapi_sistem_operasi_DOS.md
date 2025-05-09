# Algoritma Purba di Kawah Membara

Di Desa Perintah Lama, yang terletak di kaki Gunung Letup Command yang terkenal temperamental, kehidupan berjalan dengan ritme yang aneh. Bukan aneh dalam artian tarian kodok massal setiap purnama atau hujan mi instan setiap Selasa Kliwon—meskipun hal-hal itu pernah dipertimbangkan dalam rapat desa—tetapi aneh dalam cara yang lebih… terstruktur. Gunung Letup Command, menurut kepercayaan turun-temurun dan dokumentasi usang yang disimpan di balai desa (di sebelah resep sambal terasi legendaris), beroperasi menggunakan sistem operasi kuno: DOS, atau lebih tepatnya, GunungDOS versi 3.1.

## Kedatangan Teknisi Geologi Digital

Profesor Budi Pijar tiba di Desa Perintah Lama bukan dengan helikopter geologi canggih atau tim peneliti berseragam hazmat, melainkan dengan gerobak sapi yang ditarik oleh seekor kerbau bernama "Prompt". Di belakang gerobak, terbungkus kain batik motif *error message*, adalah sebuah komputer desktop *beige* antik, monitor CRT seberat batu nisan, dan sebuah keyboard mekanik yang setiap ketukannya menghasilkan bunyi KLAK yang memuaskan sekaligus mengganggu.

"Saya di sini untuk melakukan *diagnostics*," ujar Profesor Budi kepada Kepala Desa Kursor Berkedip, seorang pria paruh baya yang tatapan matanya memang sering tampak berkedip-kedip seolah menunggu input. "Gunung Letup Command menunjukkan aktivitas anomali akhir-akhir ini. Ada laporan tentang kepulan asap berbentuk *syntax error*?"

Kepala Desa Kursor Berkedip mengangguk pelan. "Benar, Profesor. Tiga hari lalu, ada pesan `Bad command or file name` muncul di bibir kawah. Kemarin lebih parah, `Abort, Retry, Fail?` muncul dalam tiga bahasa: Indonesia, Inggris, dan bahasa burung pipit lokal. Kami memilih 'Retry', tentu saja. Tidak ada yang mau mengambil risiko 'Abort' pada sebuah gunung berapi."

Profesor Budi Pijar mengeluarkan buku catatan bersampul kulit imitasi. "Menarik. Ini mengindikasikan masalah pada *command interpreter*, atau mungkin *file* `LAVA.EXE` mengalami korupsi. Jangan khawatir, saya membawa *boot disk* darurat." Ia menepuk sebuah kotak berisi disket 5.25 inci dengan penuh percaya diri.

Penduduk desa, yang telah berkumpul dengan rasa ingin tahu bercampur pasrah, saling berbisik. Mereka sudah terbiasa dengan keanehan gunung mereka. Dulu, seorang dukun mencoba menenangkan gunung dengan mantra `format c: /u`, yang untungnya gagal karena gunung itu rupanya tidak memiliki drive C yang bisa diformat begitu saja.

"Apakah Profesor yakin ini akan berhasil?" tanya Mbok Ranti Retry, seorang wanita tua yang terkenal suka mengulang pertanyaannya tiga kali. "Apakah Profesor yakin ini akan berhasil? Apakah Profesor yakin ini akan berhasil?"

"Keyakinan adalah variabel opsional dalam persamaan ilmiah, Mbok," jawab Profesor Budi sambil mulai merakit peralatannya di dekat pos pengamatan gunung, sebuah gubuk reyot yang untungnya memiliki colokan listrik tunggal, warisan program listrik masuk desa tahun 1987. "Yang penting adalah *syntax* yang benar dan *driver* yang kompatibel."

## Menjalankan Diagnostik Tingkat Kawah

Komputer Profesor Budi berdengung hidup, layar CRT berkedip hijau sebelum menampilkan *prompt* `C:\>` yang familiar. Profesor Budi dengan cekatan mengetikkan serangkaian perintah.

`MODE CON: RATE=32 DELAY=1`
`KEYB GR,,C:\DOS\KEYBOARD.SYS`
`VOL G:`

Layar menampilkan: `Volume in drive G is LETUPCMD`.

"Aha! Terdeteksi!" seru Profesor Budi. "Sekarang, mari kita lihat direktorinya."

`DIR G:\`

Layar mulai menampilkan daftar *file* yang aneh, terproyeksi samar melalui uap belerang yang keluar dari puncak gunung, terlihat jelas melalui teropong khusus Profesor Budi yang terhubung ke monitor via kabel serial.

```
LAVA.EXE      12,345,678 bytes
MAGMA.SYS       8,008,135 bytes
ERUPTION.BAT      1,024 bytes
CONFIG.SYS           512 bytes
AUTOEXEC.BAT         256 bytes
README.TXT           128 bytes
DEBUGSCRIPT.LOG  999,999,999 bytes (growing...)
SMOKE.COM             64 bytes
RUMBLE.DLL        456,789 bytes
```

"Hmm, `DEBUGSCRIPT.LOG` ukurannya membengkak. Ini tidak normal," gumam Profesor Budi. "Sepertinya ada proses *looping* yang tidak terkendali. Mari kita coba lihat isi `README.TXT`."

`TYPE G:\README.TXT`

Asap di puncak gunung sejenak membentuk tulisan: `GunungDOS 3.1 - Hak Cipta Alam Semesta. Jangan di-reboot saat erupsi primer. Untuk bantuan, ketik HELP ERUPSI.`

"Instruksi standar," komentar Profesor Budi, sedikit kecewa. "Bagaimana dengan `AUTOEXEC.BAT`?"

`TYPE G:\AUTOEXEC.BAT`

Kali ini, asap membentuk baris-baris kode:
```
@ECHO OFF
PROMPT $P$G
PATH=G:\DOS;G:\UTILITIES
SET TEMP=G:\TEMP
LOADHIGH RUMBLE.DLL /FREQ=LOW
LOADHIGH SMOKE.COM /PATTERN=NORMAL
CALL ERUPTION.BAT /SCHEDULED=03:00
```

"Jadwal erupsi pukul 03:00?" Profesor Budi mengerutkan kening. "Tapi sekarang sudah hampir tengah hari. Dan erupsi terakhir terjadi minggu lalu, sekitar pukul sepuluh pagi. Ada yang aneh."

Kepala Desa Kursor Berkedip mendekat. "Profesor, apakah... apakah gunungnya terkena virus?"

Profesor Budi mengelus dagunya. "Virus komputer di gunung berapi? Secara teknis mungkin saja, jika ada yang berhasil mentransfer *file* terinfeksi melalui, katakanlah, sambaran petir yang membawa muatan data atau burung dara pos yang membawa disket terinfeksi. Tapi kemungkinan besar ini masalah konfigurasi atau kerusakan *hardware* internal."

"Kerusakan *hardware*?" tanya Mbok Ranti Retry. "Kerusakan *hardware*? Kerusakan *hardware*?"

"Ya, Mbok. Mungkin ada semacam... *bad sector* di inti magma? Atau *RAM*-nya—Ruang Aliran Magma—perlu di-*upgrade*?" Profesor Budi tampak berpikir keras. "Kita perlu menjalankan `CHKDSK`."

`CHKDSK G: /F`

Gunung Letup Command bergemuruh keras. Tanah sedikit bergetar. Asap di puncak membentuk pesan: `CHKDSK cannot run because the volume is in use by another process. Would you like to schedule this volume to be checked the next time the system restarts? (Y/N)`

Profesor Budi mengetik `Y` dengan cepat. "Kita tidak bisa me-*restart* gunung sekarang. Terlalu berisiko. Tapi setidaknya kita tahu ada proses yang mengunci volume. Mungkin `DEBUGSCRIPT.LOG` itu?"

Tiba-tiba, gunung bergemuruh lagi, lebih keras. Asap di puncak berubah menjadi gambar tengkorak dan tulang bersilang versi *pixelated* rendah resolusi, diikuti pesan: `WARNING: Core Temperature Exceeding Safe Limits. Initiate Emergency Venting Sequence? (Y/N)`

## Perintah Kritis dan Disket Keramat

Kepulan asap panik mulai terlihat dari rumah-rumah penduduk Desa Perintah Lama. Kepala Desa Kursor Berkedip mencengkeram sarungnya erat-erat. "Profesor! Apa yang harus kita lakukan?"

Profesor Budi tampak tenang, meskipun dahinya berkilat oleh keringat dingin. "Pilihan 'Y' akan membuka katup darurat. Ini bisa mengurangi tekanan, tapi bisa juga memicu letusan kecil yang tidak terkendali. Pilihan 'N'... yah, kita tidak tahu batas aman suhu intinya."

"Bagaimana jika kita coba perintah lain?" usul seorang pemuda desa yang ternyata seorang penggemar komputer retro, namanya Bejo Byte. "Bagaimana kalau `EDIT G:\CONFIG.SYS` dan kita beri komentar pada baris yang mencurigakan?"

"Terlalu berisiko mengedit *file* sistem saat suhu kritis!" bantah Profesor Budi. "Kita perlu tindakan cepat dan pasti. Mungkin... mungkin ini waktunya."

Ia membuka kotak disketnya dan mengeluarkan sebuah disket 5.25 inci berwarna kuning mencolok dengan label tulisan tangan yang sedikit pudar: `FORMAT G: - HANYA DARURAT EKSTRIM!!!`.

Mata Kepala Desa Kursor Berkedip terbelalak. "For... Format?"

"Ini pilihan terakhir," kata Profesor Budi. "Memformat Gunung Letup Command akan menghapus semuanya—konfigurasi, *log*, mungkin bahkan jadwal erupsinya. Ini seperti mengembalikannya ke setelan pabrik. Tapi ada risiko besar: proses format bisa saja gagal di tengah jalan, atau lebih buruk, memicu *full system crash* yang manifestasinya... yah, kita tidak ingin membayangkannya."

Gunung kembali bergemuruh, pesan `Initiate Emergency Venting Sequence? (Y/N)` berkedip-kedip semakin cepat di puncak.

"Kita tidak punya waktu!" seru Bejo Byte. "Suhu inti pasti terus naik!"

Mbok Ranti Retry mulai menangis. "Jangan format gunung kami! Jangan format gunung kami! Jangan format gunung kami!"

Profesor Budi Pijar mengambil napas dalam-dalam. Ia teringat catatan kaki di buku manual GunungDOS yang ia temukan di perpustakaan universitas: *"Dalam kondisi kritis tak terduga, perintah `FDISK /MBR` kadang kala dapat me-reset Master Boot Record geologis tanpa menghapus data utama, namun efek sampingnya belum terdokumentasi secara penuh."*

"Tunggu!" seru Profesor Budi. "Ada satu opsi lagi. Kurang destruktif dari `FORMAT`, tapi tetap berisiko."

Ia memasukkan disket lain, yang berlabel `UTILITAS GEODOS`.

`A:`
`FDISK /MBR`

Ia menekan Enter.

Selama beberapa detik yang terasa seperti keabadian, tidak terjadi apa-apa. Komputer berdengung pelan. Gunung diam. Asap di puncak membeku pada pesan `(Y/N)`. Penduduk desa menahan napas. Prompt si kerbau berhenti mengunyah rumput.

Kemudian, terdengar bunyi *klik* keras dari arah puncak gunung, seperti suara *head* disket yang kembali ke posisi nol. Pesan `(Y/N)` menghilang. Asap kembali normal, mengepul tenang. Komputer Profesor Budi menampilkan: `Fixed MBR for drive G:. System may need reboot to take effect.`

"Tidak perlu *reboot*, terima kasih," gumam Profesor Budi lega. "Sepertinya berhasil me-reset *pointer* yang bermasalah tanpa memicu bencana."

Gunung Letup Command mengeluarkan bunyi gemuruh rendah yang panjang, kali ini terdengar lebih seperti dengkuran puas daripada ancaman. Di puncaknya, melalui teropong, terlihat asap tipis membentuk *prompt* klasik: `G:\>_`

## Era Baru Perintah Lama

Kehidupan di Desa Perintah Lama perlahan kembali normal, atau setidaknya, normal menurut standar mereka. Gunung Letup Command kini tampak lebih stabil, meskipun sesekali masih mengeluarkan kepulan asap berbentuk *screensaver* bintang-bintang terbang atau pesan `Insert disk into drive A: and press any key` saat kabut tebal turun.

Profesor Budi Pijar memutuskan untuk menetap sementara di desa, mendirikan "Laboratorium Diagnostik Vulkano-Digital Kaki Gunung". Ia menghabiskan hari-harinya mencoba mengoptimalkan kinerja Gunung Letup Command. Ia berhasil menjalankan `DEFRAG` pada suatu malam (yang menyebabkan gempa tektonik minor tapi membuat aliran lava lebih lancar menurut sensornya), dan bahkan mencoba menginstal salinan *shareware* permainan *Tetris* versi teks, meskipun gunung itu tampaknya tidak tertarik dan terus menampilkan `Bad command or file name` setiap kali ia mencoba menjalankan `TETRIS.EXE`.

Kepala Desa Kursor Berkedip kini lebih tenang, tatapan matanya tidak lagi berkedip secepat dulu, mungkin karena gunungnya tidak lagi mengirimkan pesan-pesan error yang mengkhawatirkan. Bejo Byte menjadi asisten tidak resmi Profesor Budi, belajar seluk-beluk perintah DOS dan bermimpi suatu hari bisa membuat *batch file* untuk menjadwalkan hujan lokal (proyek ini masih dalam tahap riset).

Mbok Ranti Retry masih suka mengulang pertanyaannya, tapi kini lebih sering bertanya, "Apakah kopinya sudah siap? Apakah kopinya sudah siap? Apakah kopinya sudah siap?" yang dijawab Profesor Budi dengan sabar sambil memantau *logfile* gunung di monitor CRT-nya.

Pada suatu sore yang cerah, ketika Profesor Budi sedang mencoba perintah `TREE /F` untuk memetakan struktur direktori internal kawah, ia melihat sesuatu yang aneh. Di antara daftar *file* sistem dan utilitas, ada satu *file* baru: `TERIMAKASIH.TXT`.

Dengan penasaran, ia mengetik: `TYPE G:\TERIMAKASIH.TXT`

Asap di puncak Gunung Letup Command membentuk satu kalimat sederhana: `Terima kasih telah memperbaiki MBR saya. Lain kali, coba Ctrl+Alt+Del dulu. -GLC`

Profesor Budi Pijar tersenyum tipis. Mungkin gunung berapi ini punya selera humor yang kering juga. Atau mungkin, hanya *cache* memorinya yang butuh dibersihkan. Apapun itu, setidaknya untuk saat ini, sistem berjalan stabil. Ia menutup buku catatannya, mematikan monitor CRT-nya (setelah mengetik `PARK` untuk memarkir *head* hard disk gunung, tentu saja), dan pergi untuk menikmati kopi sore bersama warga Desa Perintah Lama, di bawah bayang-bayang tenang Gunung Letup Command yang kini menampilkan *prompt* `G:\>` yang damai.

---
**Illustration:** "A slightly bewildered Indonesian professor in retro glasses tinkering with an ancient beige PC connected via absurdly long cables to the smoking crater of a volcano. The volcano's smoke plume clearly forms a pixelated DOS error message like 'Abort, Retry, Fail?'. In the foreground, villagers look on with a mix of fear and resignation, one old lady repeating herself, while a water buffalo named 'Prompt' grazes nearby."