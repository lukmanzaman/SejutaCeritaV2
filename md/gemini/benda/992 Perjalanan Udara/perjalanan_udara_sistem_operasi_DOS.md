# Kisah Terbang Rendah di Atas Keyboard

Maskapai Angkasa Disk bangga dengan sistem operasinya. Sementara pesaingnya tergoda oleh antarmuka grafis yang mewah dan tetikus yang genit, Angkasa Disk tetap setia pada keandalan AeroDOS, sistem operasi berbasis teks yang, menurut brosur mereka, "sekuat paku dan sejelas malam tanpa bulan di padang pasir". Perjalanan dari Kota Kernel menuju Pelabuhan Port USB biasanya lancar, selama tidak ada yang tidak sengaja menekan Ctrl+Alt+Del di kokpit. Ini adalah kisah salah satu penerbangan tersebut, Penerbangan AD-640, yang sedikit lebih berkesan dari biasanya.

## Perintah Pagi: `CLS` dan Kopi

Kapten Prompt memulai harinya seperti biasa. Duduk di kursi pilot yang dilapisi kulit sintetis yang sedikit retak di beberapa bagian, ia menatap layar CRT hijau berpendar di depannya. Jari-jarinya menari di atas keyboard mekanis yang kokoh, mengeluarkan bunyi klik-klak yang memuaskan.

`C:\> WAKE_PILOT.EXE`
`Pilot system initiated. Caffeine level: LOW. Please standby...`
`C:\> COPY KopiPanas.cup A:\COFFEE`
`1 file(s) copied.`

Seorang petugas darat, Pak Sandisk, mengetuk jendela kokpit. Kapten Prompt menekan tombol khusus berlabel "INTERKOM_KETIK". Sebuah jendela teks kecil muncul di layar.

`Pak Sandisk: Siap dorong mundur, Kapten?`
`Kapten Prompt: > AFFIRMATIVE. EXEC PUSHBACK.BAT`
`Pak Sandisk: Roger. Mohon konfirmasi rem parkir: OFF?`
`Kapten Prompt: > SET PARKBRAKE=OFF`
`System variable PARKBRAKE updated.`

Pesawat Boeing 737-200 yang dimodifikasi khusus itu—dijuluki 'Si Floppy Raksasa' oleh para teknisi—mulai didorong mundur dari gerbang B:\ di Bandara Format Cepat. Suara mesin jet yang menderu bercampur dengan bunyi *beep* sistematis dari konsol utama. Di kabin, Pramugari Direktori memulai pengumumannya.

"Selamat pagi, para penumpang terhormat," suaranya yang tenang dan terstruktur terdengar melalui pengeras suara. "Selamat datang di Penerbangan AD-640 Angkasa Disk dengan tujuan Pelabuhan Port USB. Saya adalah kepala pramugari Anda, Direktori. Mohon pastikan direktori barang bawaan Anda tersimpan rapi di kompartemen atas atau di bawah kursi di depan Anda. Setiap file atau folder yang tidak pada tempatnya dapat menyebabkan error sistem selama penerbangan."

Seorang penumpang di baris 3, Tuan Sektor Rusak, mengangkat tangan. "Permisi, Mbak Direktori," katanya dengan gugup. "Saya rasa... saya salah partisi koper saya. Apakah saya bisa `FDISK` ulang sebelum lepas landas?"

Pramugari Direktori tersenyum tipis. "Tentu saja, Pak. Tekan saja tombol `ESC` di sandaran tangan Anda, pilih 'Opsi Penyimpanan', dan ikuti petunjuk `FORMAT`. Ingat, opsi `QUICK FORMAT` tidak akan memeriksa bad sector secara menyeluruh."

## `CHKDSK` Ketinggian dan Turbulensi Tak Terduga

Pesawat mencapai ketinggian jelajah. Lampu tanda `PATH=SAFE` menyala. Kapten Prompt mengetikkan perintah untuk mengaktifkan autopilot.

`C:\AERO> NAVIGATE AUTO /ALT:35000 /DEST:PORT_USB /SPEED:OPTIMAL`
`Autopilot engaged. Route loaded from CONFIG.SYS. Estimated time of arrival: 11:35 ZULU.`

Di kabin, Pramugari Direktori mulai menjalankan layanan. Ia mendorong troli yang dimodifikasi. Alih-alih minuman dan makanan ringan biasa, troli itu memiliki beberapa slot disket dan pembaca kartu memori.

"Ada yang ingin `COPY` camilan atau `DOWNLOAD` minuman?" tanyanya sambil berjalan di lorong. "Kami punya `KACANG.ZIP`, `KERIPIK.RAR`, dan jus `APEL.EXE`. Untuk minuman panas, tersedia `KOPI.BAT` dan `TEH.COM`."

Seorang wanita di baris 7, Ibu Cache Memori, memesan teh. Pramugari Direktori mengambil sebuah disket 3.5 inci berlabel "TEH_HANGAT_V2.1", memasukkannya ke slot di sandaran tangan Ibu Cache, dan mengetik beberapa perintah di keypad kecil di trolinya. Cangkir di sandaran tangan Ibu Cache perlahan terisi teh hangat.

"Terima kasih," kata Ibu Cache. "Semoga tidak ada *buffer overflow*."

"Kami selalu memastikan alokasi memori yang cukup untuk setiap layanan, Bu," jawab Pramugari Direktori dengan nada datar.

Tiba-tiba, pesawat berguncang hebat. Lampu `PATH=SAFE` berkedip-kedip sebelum berubah menjadi `WARNING: UNSTABLE_SECTOR`. Di kokpit, layar Kapten Prompt menampilkan pesan error.

`Disk read error at altitude 35000 ft. Possible turbulence cluster.`
`CHKDSK recommended.`

"Kopilot ReadOnly, ambil alih kemudi manual sebentar," perintah Kapten Prompt, kali ini dengan suara sungguhan, sedikit tegang. Kopilot ReadOnly, seorang pria pendiam yang hanya diizinkan membaca instrumen dan tidak boleh mengubah konfigurasi tanpa izin eksplisit, mengangguk patuh.

Kapten Prompt mengetik dengan cepat.
`C:\AERO> CHKDSK /F`
Layar menampilkan serangkaian teks yang bergerak cepat:
`Checking file allocation table... OK.`
`Checking directory structure... POSSIBLE CROSS-LINKED CLUSTERS DETECTED IN ATMOSPHERE_LAYER_7.`
`Attempting to repair...`

Pesawat berguncang lagi. Di kabin, beberapa penumpang mulai panik. Pramugari Direktori segera membuat pengumuman. "Para penumpang yang terhormat, kita sedang memasuki area `BAD SECTOR` cuaca. Mohon kembali ke tempat duduk Anda dan pastikan sabuk pengaman terpasang. Sistem sedang menjalankan prosedur `SCANDISK` untuk memastikan integritas jalur penerbangan. Harap jangan mencoba menjalankan program atau mengakses data pribadi Anda saat ini untuk menghindari fragmentasi data penerbangan."

Tuan Sektor Rusak terlihat pucat. "Saya harap `CHKDSK`-nya tidak menemukan terlalu banyak *lost clusters*," gumamnya.

## Serangan Burung Camar Digital dan `Abort, Retry, Fail?`

Setelah beberapa menit yang menegangkan, `CHKDSK` selesai.
`Repair complete. 15 bad sectors marked as unusable airspace. Flight path rerouted.`
`C:\AERO> _`

Kapten Prompt menghela napas lega. "Kembali ke autopilot, ReadOnly."
`C:\AERO> NAVIGATE AUTO /RESUME`

Namun, ketenangan itu tidak berlangsung lama. Tiba-tiba, alarm berbunyi nyaring di kokpit. Di layar utama muncul peringatan besar berwarna merah:

`WARNING! UNEXPECTED OBJECTS DETECTED!`
`Object type: AVIAN_DIGITAL_PIGEON`
`Quantity: LARGE_FLOCK`
`Collision imminent. Evasive maneuver required.`

"Burung Camar Digital?" Kapten Prompt mengerutkan kening. "Itu seharusnya hanya mitos urban di kalangan programmer jaringan Kepulauan Bitbyte!"

Melalui jendela kokpit, mereka bisa melihatnya. Sekawanan burung berwarna biru kehijauan yang tampak seperti terbuat dari *wireframe* poligon rendah, terbang dalam formasi yang aneh, langsung menuju pesawat. Mereka tidak terlihat seperti burung sungguhan, lebih seperti *glitch* grafis dari game komputer era 90-an.

"Mereka mengganggu sinyal navigasi!" seru Kopilot ReadOnly, menunjuk ke arah layar radar yang kini dipenuhi artefak visual aneh.

Kapten Prompt mencoba mengambil alih kendali manual.
`C:\AERO> MANUAL_OVERRIDE NOW`
`System unresponsive. High CPU load due to PIGEON_PROCESS.`
`Abort, Retry, Fail? _`

"Sial!" Kapten Prompt memukul keyboard. Pilihan 'Abort' tidak akan melakukan apa-apa. 'Retry' hanya akan mencoba perintah yang sama. 'Fail' akan menyebabkan sistem berhenti total. Ini adalah dilema klasik DOS, tapi kali ini terjadi di ketinggian 35.000 kaki.

"Kita harus melakukan sesuatu!" kata Kopilot ReadOnly. "Mereka semakin dekat!"

Di kabin, Pramugari Direktori mencoba menenangkan penumpang yang kini benar-benar panik melihat kilatan-kilatan biru kehijauan di luar jendela. "Tenang, Bapak dan Ibu! Ini hanya... uhm... fenomena `SCREEN_SAVER` atmosferik yang langka. Tidak berbahaya. Silakan `UNDELETE` kepanikan Anda."

Tuan Sektor Rusak mencengkeram sandaran tangannya. "Saya tahu ini akan terjadi! Saya seharusnya `DEFRAG` jadwal perjalanan saya!"

## `DARURAT.BAT` dan Disket Keramat

Kapten Prompt mencoba berbagai perintah: `DEBUG`, `KILL PIGEON*.EXE`, bahkan sempat terpikir mengetik `FORMAT C:` tapi segera mengurungkan niatnya. Tidak ada yang berhasil. Sistem benar-benar macet oleh proses burung camar digital itu.

"Tunggu," kata Kapten Prompt tiba-tiba. "Aku ingat sesuatu. Di `AUTOEXEC.BAT` instalasi AeroDOS awal, ada referensi ke sebuah file batch darurat. Sesuatu yang sangat kuno." Ia mengetik dengan harapan tipis:

`C:\> DIR DARURAT.BAT`
`File not found.`

"Tentu saja tidak ada di hard drive utama," gumamnya frustrasi. "Itu pasti hanya ada di disket instalasi asli! ReadOnly, periksa kompartemen `A:\DRIVE`!"

Kopilot ReadOnly membuka sebuah laci kecil di bawah panel instrumen. Di dalamnya ada beberapa disket 5.25 inci yang sudah usang. Ia mulai memeriksanya satu per satu. "Ada `PONG.EXE`, `SPACE_INVADERS_DEMO.COM`, `BACKUP_MENU_MAKAN_SIANG_1998.DAT`... Ah, ini dia! `AERO_INSTALL_DISK_1_RESCUE`!"

Dengan tangan sedikit gemetar, ia memasukkan disket besar dan lemas itu ke dalam drive A: yang mengeluarkan bunyi *kerr-chunk* yang khas.

"Cepat!" desak Kapten Prompt. Burung-burung digital itu kini hanya beberapa meter dari pesawat.

`C:\> A:`
`A:\> DIR DARURAT.BAT`
`DARURAT   BAT     128  04-01-92  12:00p`
`1 file(s)       128 bytes`
`        1.2MB free`

"Ada!" seru Kapten Prompt. "Sekarang, jalankan!"

`A:\> DARURAT.BAT`

Layar menjadi hitam sesaat, lalu muncul teks hijau terang:
`Executing Emergency Protocol Omega...`
`Flushing all temporary buffers...`
`Ejecting non-essential ballast...`

Tiba-tiba, dari bagian bawah pesawat, terdengar suara *whoosh* yang keras. Di kabin, semua kompartemen penyimpanan kacang dan keripik terbuka secara bersamaan, menyemburkan isinya ke lorong. Ratusan bungkus kecil `KACANG.ZIP` dan `KERIPIK.RAR` beterbangan di dalam kabin seperti konfeti aneh.

"Apa yang terjadi?" teriak Ibu Cache Memori sambil menepis sebungkus kacang dari kepalanya.

Pramugari Direktori, meskipun terkejut, tetap mempertahankan ketenangannya. "Ini... ini bagian dari prosedur `CACHE CLEARING` darurat, Ibu. Untuk meringankan beban sistem. Mohon tetap tenang dan jangan mencoba `SAVE` camilan yang berterbangan."

Di luar, burung-burung camar digital itu tampak bingung oleh semburan kacang dan keripik. Mereka berhenti sejenak, seolah-olah mencoba memproses data baru yang tak terduga ini. Beberapa dari mereka bahkan mencoba 'mematuk' bungkus keripik yang melayang, menyebabkan mereka berkedip-kedip dan kemudian menghilang dengan bunyi *pop* digital yang samar.

Layar di kokpit berkedip lagi.
`PIGEON_PROCESS terminated due to unexpected snack data collision.`
`System recovering...`
`Autopilot re-engaged.`
`C:\AERO> _`

Kapten Prompt dan Kopilot ReadOnly saling pandang, lalu tertawa lega. "Aku tidak percaya itu berhasil," kata ReadOnly.

"Protokol Omega," kata Kapten Prompt sambil menyeka keringat di dahinya. "Rupanya 'non-essential ballast' itu maksudnya persediaan makanan ringan kita. Aku harus ingat untuk `REM` baris itu lain kali."

## `PARK` yang Sempurna dan Pesan Penutup

Sisa penerbangan berjalan lancar, meskipun kabin pesawat kini seperti medan perang setelah pesta ulang tahun anak-anak yang kacau balau, penuh dengan remah keripik dan bungkus kacang. Pramugari Direktori dengan tabah mulai menjalankan `CLEANUP.EXE` secara manual, memunguti sampah satu per satu.

Saat mendekati Pelabuhan Port USB, Kapten Prompt mempersiapkan pendaratan.
`C:\AERO> PREPARE_LANDING /RWY:08R /FLAPS:30`
`Landing sequence initiated. Gear deployment pending command.`

"Siap untuk perintah `PARK` roda?" tanya Kopilot ReadOnly. Pendaratan dengan AeroDOS memerlukan perintah `PARK` yang waktunya tepat untuk mengunci roda pendaratan pada posisi yang benar. Salah sedikit saja bisa berakibat fatal, atau setidaknya sangat memalukan.

"Tunggu aba-aba," kata Kapten Prompt, matanya fokus pada landasan pacu yang semakin dekat dan baris angka ketinggian yang menurun di layar. "Sekarang!"

`C:\AERO> PARK LANDING_GEAR`
`Landing gear parked successfully. Locked and ready.`

Pesawat mendarat dengan mulus di landasan pacu Pelabuhan Port USB. Setelah berhenti sempurna di gerbang C:\>, Kapten Prompt mengetikkan perintah terakhir.

`C:\AERO> SHUTDOWN /SAFE`
`System shutting down. Thank you for flying with AeroDOS.`

Layar CRT hijau itu pun padam.

Saat para penumpang turun, Tuan Sektor Rusak mendekati Pramugari Direktori. "Terima kasih, Mbak Direktori. Itu pengalaman yang... cukup mengfragmentasi. Tapi setidaknya saya tidak perlu `FDISK` ulang koper saya."

"Sama-sama, Pak," jawab Pramugari Direktori sambil tersenyum tipis. "Angkasa Disk selalu berusaha memberikan pengalaman komputasi terbang yang tak terlupakan. Mohon `DELETE` kenangan buruk dan `SAVE` yang baik. Dan jangan lupa `BACKUP` barang bawaan Anda."

Di kokpit, Kapten Prompt sedang meregangkan jarinya. "Lain kali," katanya pada Kopilot ReadOnly, "kita mungkin harus mempertimbangkan upgrade ke AeroDOS 6.22. Kudengar manajemen memorinya sedikit lebih baik."

Kopilot ReadOnly hanya mengangguk, mengeluarkan sebuah kaset pita dari sakunya, dan mulai memutar musik chiptune pelan. Di luar, matahari Kepulauan Bitbyte bersinar cerah, seolah tidak menyadari kekacauan digital yang baru saja terjadi di langit di atasnya. Penerbangan AD-640 telah tiba, membuktikan sekali lagi bahwa dengan perintah yang tepat dan sedikit keberuntungan, bahkan sistem operasi paling kuno pun bisa mengantarkan Anda (kurang lebih) dengan selamat.

---
**Illustration:** "A chaotic airplane cabin interior where hundreds of small snack bags (`KACANG.ZIP`, `KERIPIK.RAR`) are flying everywhere like confetti. Passengers look bewildered, trying to dodge the snacks. A calm flight attendant, Pramugari Direktori, is trying to sweep them up with a broom that has a floppy disk icon on it. Outside the window, faint, glitchy, wireframe digital pigeons are visible, looking confused by the flying snacks."