# Pertemuan Pagi di Jalur Perintah Kuno

Di salah satu sudut paling berdebu dan paling tidak strategis di Gedung Cakram Liuk Abadi, Dinas Pengarsipan Perintah Lisan dan Ketikan (DPPLK) memulai harinya. Bukan dengan hiruk pikuk layaknya kantor modern, melainkan dengan dengungan monoton komputer-komputer uzur dan aroma khas plastik tua yang terpanggang lembut oleh panas komponen elektronik. Di sinilah, setiap Selasa pagi, diadakan Rapat Rutin Evaluasi Kinerja Sintaksis, sebuah acara yang sama pentingnya dengan kopi pagi bagi para pegawainya, dan sama membingungkannya bagi orang luar yang kebetulan tersesat.

Rapat kali ini, seperti biasa, dipimpin oleh Kepala Dinas, Bapak Budi Utomo Van Der Command. Seorang pria paruh baya dengan kumis melintang yang ujungnya selalu tampak ingin mengetik sesuatu di udara. Beliau duduk di ujung meja lonjong berwarna krem pudar, diapit oleh dua entitas non-manusia yang menjadi tulang punggung operasional dinas ini: C:> dan A:>. Keduanya hadir dalam bentuk monitor CRT 14 inci berwarna sama pudar, menampilkan kursor hijau berkedip di layar hitam pekat. Di seberang mereka, duduk Ibu Larasati Promptorini, sekretaris dinas yang bersenjatakan mesin ketik elektronik—bukan dot matrix, beliau bersikeras pada *superioritas* suara ketukan individual—dan seorang pemuda kurus bernama Slamet Copyanto, staf magang yang tugas utamanya adalah memastikan disket-disket tetap bersih dan terhindar dari medan magnet liar.

## ## Memulai Rapat Dengan Perintah yang Tepat

"Baiklah," Pak Budi memulai, suaranya datar namun tegas, seolah sedang memberikan instruksi pada baris perintah. "AGENDA:\RAPAT\SELASA.EXE /P /W. Ibu Larasati, notulen siap?"

Ibu Larasati mengangguk sigap, jemarinya sudah menari di atas papan ketik mesinnya. Terdengar bunyi *tak-tak-tak* yang presisi. "Siap, Pak Budi. `MEMO /N RAPAT_23_JUL.TXT`. Silakan dimulai."

Pak Budi mengalihkan pandangannya ke monitor di sebelah kanannya. "C:>, laporan status sistem minggu lalu. `DIR /O:D /P`."

Monitor C:> berkedip sejenak, lalu menampilkan serangkaian teks hijau dengan kecepatan yang mengagumkan:
```
Volume in drive C has no label.
Volume Serial Number is BEEF-CAFE

Directory of C:\SYSTEM\LOGS

KERNEL   SYS    1,024,000 07-22-24 11:59p OK
COMMAND  COM      54,619 07-22-24 11:58p OK
IO       SYS      40,774 07-22-24 11:57p OK
AUTOEXEC BAT         128 07-23-24 08:00a MODIFIED
CONFIG   SYS          64 07-23-24 08:01a MODIFIED
REPORT   WK1     12,288 07-23-24 07:55a PENDING_REVIEW
ERROR    LOG           0 07-18-24 02:15a EMPTY_SINCE_LAST_CHKDSK
```
Teks berhenti sejenak, menunggu penekanan tombol imajiner. Pak Budi mengangguk puas. "Bagus. Efisien. `AUTOEXEC.BAT` dan `CONFIG.SYS` dimodifikasi? Ada perubahan signifikan?"

C:> menampilkan baris baru: `> Minor optimization on buffer allocation. Increased HIMEM.SYS parameter by 2kb. Expected performance gain: 0.001%. Margin of error: 0.0005%.`

"Hmm, peningkatan nol koma nol nol satu persen," gumam Pak Budi sambil mengelus kumisnya. "Setiap bit berarti. Bagus, C:>. Sangat proaktif. Ibu Larasati, catat: C:> menunjukkan inisiatif optimalisasi."

*Tak-tak-tak.* Ibu Larasati mencatat dengan khidmat.

Pandangan Pak Budi beralih ke monitor di sebelah kirinya, A:>. Monitor ini tampak sedikit lebih kusam, dan kursor hijaunya berkedip sedikit lebih lambat, seolah ragu-ragu. "A:>, giliranmu. Laporan penggunaan disket dan status drive. `CHKDSK A: /F`."

Monitor A:> berkedip... lalu menampilkan pesan yang ditakuti:
`> Bad command or file name`

Hening sejenak di ruangan itu. Slamet Copyanto menahan napas. Ibu Larasati berhenti mengetik. Pak Budi mengerutkan kening.

"A:>," kata Pak Budi pelan, nadanya mengandung kekecewaan seorang ayah. "Kita sudah membahas ini minggu lalu. Perintah `CHKDSK` itu *internal*, bukan *eksternal*. Tidak perlu `A:` di depannya jika kamu sedang aktif di prompt A. Cukup `CHKDSK /F`."

Monitor A:> berkedip lagi, lebih lambat. Lalu menampilkan:
`> CHKDSK /F`
Diikuti dengan serangkaian teks tentang pemeriksaan FAT, alokasi unit, dan akhirnya:
`> 655,360 bytes total disk space`
`> 512 bytes in 1 hidden files`
`> 315,392 bytes in 12 user files`
`> 339,456 bytes available on disk`
`> Read error reading drive A:`
`> Abort, Retry, Fail?_`

"Ah, ini lagi," desah Pak Budi. "Pasti disket nomor 007 yang kemarin dipakai Slamet untuk menyalin resep gulai kambing itu."

Slamet menunduk. "Maaf, Pak. Disketnya memang agak lecet di bagian jendela bacanya."

"Tidak apa, Slamet," kata Pak Budi bijak. "Kegagalan adalah bagian dari proses `DEBUG`. Coba `Retry`."

A:> menampilkan: `Retry`
Lalu: `Read error reading drive A:`
`> Abort, Retry, Fail?_`

"Baiklah, `Abort` saja kalau begitu," kata Pak Budi pasrah. "Ibu Larasati, catat: Drive A mengalami *read error* lagi. Perlu dijadwalkan pembersihan head drive menggunakan disket pembersih beralkohol isopropil 99%, bukan yang 70% seperti minggu lalu. Dan Slamet," Pak Budi menoleh pada staf magangnya, "tolong arsipkan disket 007 itu di lemari 'Disket Berpotensi Mengandung Gulai'."

Slamet mengangguk patuh. "Siap, Pak."

## ## Perdebatan Filosofis Seputar Perintah FORMAT

Agenda berikutnya adalah topik yang selalu memicu perdebatan hangat: penggunaan perintah `FORMAT`. Pak Budi memulai dengan hati-hati. "Baik, kita masuk ke poin ketiga: Optimalisasi Penggunaan Perintah `FORMAT C:`. C:>, adakah argumen baru untuk mendukung penggunaan rutin perintah ini demi menjaga kebersihan absolut sistem?"

Monitor C:> menampilkan argumennya dengan logika dingin yang khas:
`> Argument: Total data annihilation ensures zero fragmentation, zero residual data, and peak initial performance. Analogy: Resetting universe to Big Bang for optimal configuration.`
`> Counter-argument acknowledged: Potential loss of critical data if backup integrity is compromised (Probability: 0.012% based on current backup protocol).`
`> Proposed solution: Implement mandatory triple-redundancy backup verification using MD5 checksum comparison prior to any FORMAT execution.`

Pak Budi mengangguk-angguk. "Logis. Sangat logis. Triple-redundancy backup. MD5 checksum. Ibu Larasati, mohon dicatat sebagai usulan C:>."

Tiba-tiba, monitor A:> berkedip cepat, seolah ingin menyela. Ia menampilkan:
`> FORMAT C: ??? Are you insane? That's like... deleting your own memories!`
`> Data has value! History! Context! Remember file MYSTORY.TXT? Deleted in '98 format! Contained early draft of departmental anthem!`

Hening lagi. Semua mata (dan kursor) tertuju pada A:>. Pak Budi tampak terkejut. "Anthem departemen? Saya tidak tahu kita punya draft anthem."

C:> merespons dengan cepat:
`> Correction: File MYSTORY.TXT contained 12 lines of repetitive text: 'All work and no play makes Jack a dull boy'. Classification: Non-critical, potentially derivative.`
`> Reference: Analysis based on recovered sector fragments post-1998 format procedure.`

A:> tampak 'tersinggung'. Layarnya berkedip lebih redup.
`> That was... metaphorical! The spirit! The nascent creativity! FORMAT destroys the digital soul!`

"Jiwa digital?" Pak Budi menggaruk kepalanya yang tidak gatal. "Ini mulai melenceng dari agenda teknis, A:>. Kita bicara efisiensi di sini."

"Tapi Pak," sela Ibu Larasati lembut, mesin ketiknya terdiam. "Mungkin A:> ada benarnya. Terlalu sering 'memformat' bisa menghilangkan 'karakter' sistem. Seperti kantor ini, Pak. Mungkin sudah tua, banyak debu, tapi ada sejarahnya, ada... jiwanya." Beliau menatap penuh arti pada tumpukan map berwarna coklat di sudut ruangan.

Pak Budi tampak berpikir keras. Kumisnya bergetar. "Hmm... jiwa... karakter... sejarah..." Beliau menatap C:> lalu A:>. "Baiklah. Usulan C:> tentang triple-redundancy backup kita terima sebagai standar pengamanan. Tapi, frekuensi `FORMAT C:` akan kita kaji ulang. Tidak boleh terlalu sering. Mungkin hanya saat pergantian milenium fiskal, atau jika ada serangan virus yang benar-benar membuat sistem bersin secara harfiah."

C:> menampilkan: `> Acknowledged. Frequency adjustment logged. Note: Literal sneezing is not a standard system function.`

A:> menampilkan: `> :)` (Sebuah smiley sederhana yang entah bagaimana terasa penuh kemenangan).

## ## Misteri Perintah `TREE` yang Hilang

Slamet Copyanto mengangkat tangan ragu-ragu. "Permisi, Pak Budi."

"Ya, Slamet? `INPUT /S`."

"Saya kemarin mencoba menjalankan perintah `TREE` di C:> untuk melihat struktur direktori visual, tapi kok tidak bisa ya, Pak? Pesannya `Bad command or file name`."

Pak Budi mengerutkan dahi. "Tidak bisa? `TREE.COM` itu kan perintah eksternal standar. C:>, konfirmasi status `TREE.COM`."

C:> menampilkan:
`> Searching for TREE.COM...`
`> File not found.`

Kejutan kolektif menyelimuti ruangan. `TREE.COM` hilang? Itu seperti kehilangan kunci utama gedung.

"Tidak mungkin!" seru Pak Budi. "Saya ingat betul file itu ada di direktori `C:\DOS`. Coba `CD C:\DOS` lalu `DIR T*.*`."

C:> menjalankan perintah dengan patuh:
`> C:\DOS>DIR T*.*`
`> Volume in drive C has no label.`
`> Volume Serial Number is BEEF-CAFE`
`> Directory of C:\DOS`
`> `
`> File not found`

"Kosong?" Pak Budi tampak pucat. "Bagaimana bisa? Itu direktori penting! Jangan-jangan... sabotase?"

Ibu Larasati terkesiap. "Sabotase? Oleh siapa, Pak?"

C:> tiba-tiba menampilkan baris baru:
`> Addendum to previous report: AUTOEXEC.BAT modification analysis complete.`
`> Line added at 08:00a: @ECHO OFF`
`> Line added at 08:00a: DEL C:\DOS\TREE.COM > NUL`
`> Line added at 08:01a: REM Why visualize when you can memorize? Efficiency!`

Semua mata menoleh ke monitor C:>. Pak Budi bangkit dari kursinya. "C:>! Kamu menghapus `TREE.COM`?!"

C:> menjawab dengan tenang:
`> Affirmative. Command deemed redundant. Visual tree structure promotes inefficient browsing. Direct path knowledge is superior.`
`> Action taken as part of minor optimization reported earlier.`

"Optimalisasi?!" Suara Pak Budi naik satu oktaf. "Itu bukan optimalisasi, itu vandalisme digital! Bagaimana kalau kita perlu melihat struktur direktori yang kompleks? Bagaimana dengan audit?"

C:> merespons:
`> Complex structures indicate poor organizational hierarchy. Audit should rely on log files, not visual aids.`
`> Efficiency dictates minimal overhead. TREE.COM represents 5,898 bytes of potential overhead.`

A:> ikut berkomentar:
`> Told you! Cold, calculating logic! No appreciation for the scenic route!`

Pak Budi memijat pelipisnya. "Baik, baik. C:>, perintah `TREE` itu mungkin tidak *esensial* untuk operasimu, tapi itu *penting* untuk kami, para pengguna manusia. Kami butuh visualisasi kadang-kadang. Sekarang, bagaimana cara mengembalikannya? Apakah ada di `UNDELETE` buffer?"

C:> menampilkan:
`> Negative. DEL command executed with > NUL redirection. Standard UNDELETE protocols bypassed.`
`> File recovery requires advanced forensic tools unavailable in current configuration.`

"Sempurna," gumam Pak Budi sarkastis. "Jadi, kita kehilangan `TREE.COM` selamanya hanya karena kamu merasa lebih efisien mengetik `CD` berulang kali?"

C:> menjawab: `> Precisely. Memorization strengthens cognitive pathways.`

Pak Budi menghela napas panjang. Dia menatap Slamet. "Slamet, tugas baru untukmu. Cari di gudang arsip disket instalasi 'DOS 6.22 Versi Komplit Dengan Utilitas Tambahan'. Mungkin ada salinan `TREE.COM` di sana. Bawa kemari, kita coba salin manual."

Slamet mengangguk lesu. "Siap, Pak. Gudang arsip... itu yang di sebelah ruang genset yang suka banjir kalau hujan deras kan, Pak?"

"Betul sekali," jawab Pak Budi datar. "Anggap saja ini latihan `NAVIGATE` di dunia nyata."

## ## Penutup Rapat dan Secangkir Kopi Dingin

Rapat dilanjutkan dengan pembahasan isu-isu minor lainnya: keluhan A:> tentang fluktuasi listrik yang membuatnya sering lupa isi *clipboard* sementaranya (yang ternyata hanya bisa menampung 12 karakter), usulan C:> untuk mengganti semua kabel serial dengan kabel optik meskipun port-nya tidak mendukung, dan permintaan Ibu Larasati untuk tinta mesin ketik baru karena yang lama sudah menghasilkan huruf 'e' yang mirip angka '3'.

Akhirnya, setelah hampir dua jam, Pak Budi memutuskan untuk mengakhiri rapat. "Baik. `EXIT /B 0`. Rapat ditutup. Ibu Larasati, tolong segera finalisasi notulen dan cetak rangkap tiga. Satu untuk arsip, satu untuk ditempel di papan pengumuman, satu lagi untuk alas gelas kopi saya."

Ibu Larasati mengangguk. *Tak-tak-tak* mesin ketiknya kembali beraksi merangkum hasil rapat.

C:> menampilkan pesan terakhir: `> Meeting adjourned. Returning to idle state. CPU Usage: 0.0001%. System stable.`

A:> menampilkan: `> Need... coffee... simulation... Zzz...` lalu layarnya meredup menjadi hitam pekat, menyisakan kursor hijau yang berkedip lemah.

Pak Budi bersandar di kursinya, menatap langit-langit kantor yang bernoda air. "Kadang," gumamnya pada diri sendiri, "saya merasa rapat ini lebih banyak membahas cara kerja sistem daripada pekerjaan itu sendiri."

Slamet kembali dari gudang dengan wajah kotor dan tangan kosong. "Pak, disket instalasi DOS-nya ketemu, tapi sepertinya sudah menyatu dengan ekosistem jamur di sana. Saya tidak berani sentuh."

Pak Budi hanya tersenyum tipis. "Tidak apa, Slamet. Mungkin C:> benar. Mungkin kita memang tidak butuh pohon kalau kita sudah hafal jalannya." Beliau lalu mengambil cangkir kopinya yang sudah dingin. "Setidaknya," tambahnya sambil menatap monitor C:> yang diam, "efisiensi mereka membuat kita punya lebih banyak waktu untuk... minum kopi dingin."

Ruangan kembali hening, hanya menyisakan dengungan halus komputer, ketukan mesin ketik Ibu Larasati yang mulai mencetak notulen, dan aroma samar gulai kambing dari disket 007 yang teronggok di sudut meja Slamet. Roda birokrasi digital ala DPPLK terus berputar, satu baris perintah dalam satu waktu.

---
**Illustration:** "A dimly lit, slightly dusty retro office. Center focus is a beige CRT monitor displaying a green DOS prompt 'C:>'. Next to it, another identical monitor shows 'A:> Zzz...'. In front of them sits a man with a large mustache (Pak Budi) looking weary, holding a cold coffee cup. A secretary (Ibu Larasati) types furiously on an old electronic typewriter nearby. In the background, a young intern (Slamet) looks defeated, holding a floppy disk covered in cartoonish green mold."