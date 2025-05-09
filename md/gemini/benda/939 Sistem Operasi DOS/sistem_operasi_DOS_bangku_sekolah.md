# Perintah Aneh di Atas Kayu Jati

Di sudut paling belakang Kelas III Cendrawasih, Sekolah Dasar Negeri Kayu Manis 03 Pagi, berdiri sebuah artefak pendidikan yang lebih mirip monumen ketimbang perabot: sebuah bangku sekolah tunggal, terbuat dari kayu jati solid yang sudah menghitam karena usia dan tinta pulpen generasi terdahulu. Bangku ini adalah domain Purnomo Aji, seorang murid yang lebih akrab dipanggil Pungky, bocah dengan kacamata tebal dan imajinasi yang tampaknya berjalan pada frekuensi berbeda dari kawan-kawannya. Pungky mendapati bangkunya aneh, tapi baru belakangan ini keanehannya mencapai level yang memerlukan intervensi logika, atau paling tidak, penerimaan absurditas total.

## C:\> Berkedip di Permukaan Amplas Kasar

Semua bermula pada suatu Senin pagi yang gerahnya minta ampun. Kipas angin langit-langit di kelas berputar dengan kecepatan lesu, lebih mirip dekorasi daripada pendingin. Pungky sedang menatap kosong ke permukaan mejanya, mencoba memahami penjelasan Bu Laksmi Wulandari tentang perkalian dua digit yang entah kenapa terasa lebih rumit dari teori relativitas. Saat itulah ia melihatnya. Di sudut kanan atas permukaan meja, tempat sinar matahari dari jendela membentuk persegi panjang hangat, muncul sebentuk tulisan samar dari debu kapur halus: `C:\>_`

Kursor balok kecil itu bahkan berkedip pelan, seirama dengan denyut nadi Pungky yang tiba-tiba bertambah cepat. Ia mengucek matanya. Pasti ilusi optik, efek samping dari sarapan nasi uduk yang terlalu pedas. Ia mengusap tulisan itu dengan telapak tangannya. Hilang. Tapi beberapa detik kemudian, tulisan itu muncul lagi, persis di tempat yang sama: `C:\>_`

Pungky menoleh ke kiri dan kanan. Tidak ada yang memperhatikan. Gandrung Wicaksono, si jenius kelas yang merasa tahu segalanya tentang teknologi (meskipun pengetahuannya terbatas pada cara memasang nada dering polifonik di ponsel ayahnya), sedang asyik menggambar robot di buku tulisnya. Bu Laksmi masih berjuang dengan spidol papan tulis yang tintanya hampir habis.

Dengan jantung berdebar, didorong oleh rasa penasaran yang mengalahkan rasa takut dianggap gila, Pungky mengambil pensil 2B-nya. Ia ragu sejenak, lalu dengan hati-hati, ia menggoreskan tiga huruf di permukaan meja, tepat setelah kursor berkedip itu: `DIR`

Tidak terjadi apa-apa selama beberapa detik. Lalu, permukaan meja itu bergetar halus. Sangat halus, nyaris tak terasa. Debu kapur mulai berkumpul lagi, kali ini membentuk daftar di bawah perintah `DIR` yang tadi ia tulis:

```
Volume in drive C has no label
Volume Serial Number is 1988-ABCD

Directory of C:\

KOMPUTER   <DIR>      08-15-92  8:01a
BUKU       <DIR>      08-15-92  8:02a
PERMAINAN  <DIR>      08-15-92  8:03a
AUTOEXEC   BAT       128       08-15-92  8:00a
COMMAND    COM     54619       05-31-94  6:22a
CONFIG     SYS        42       08-15-92  8:00a
        6 File(s)      54789 bytes
                     0 bytes free
```

Mata Pungky membelalak di balik kacamatanya. Nol bytes free? Meja ini tidak hanya menjalankan semacam sistem operasi kuno, tapi juga kehabisan ruang penyimpanan! Absurditas situasi ini begitu pekat hingga hampir terasa seperti bau kapur barus dari lemari buku di sudut kelas.

## Eksplorasi Direktori Kayu Jati

Hari-hari berikutnya menjadi petualangan pribadi Pungky. Pelajaran sekolah menjadi latar belakang kabur bagi eksplorasinya di dunia `Meja-DOS 3C`, begitu ia menjuluki bangkunya. Ia mencoba berbagai perintah dasar yang samar-samar ia ingat dari cerita pamannya tentang komputer pertama beliau.

`CLS`? Permukaan meja langsung bersih dari tulisan debu kapur, menyisakan `C:\>_` yang setia berkedip. `VER`? Meja itu menampilkan `MS-DOS Version 6.22` (Bagaimana mungkin? Versi ini rilis tahun 1994, sementara meja ini terlihat lebih tua dari kemerdekaan). `TYPE AUTOEXEC.BAT`? Meja itu menampilkan beberapa baris perintah aneh:

```
@ECHO OFF
PROMPT $p$g
PATH C:\DOS;C:\BUKU\UTILITIES
SET TEMP=C:\TEMP
LH MOUSE.COM /S75
REM SETBLASTER=A220 I5 D1 H5 P330 T6
ECHO Selamat Datang di Meja Belajar 3C!
```

Perintah `LH MOUSE.COM` membuatnya tergelitik. Apakah meja ini punya mouse? Ia meraba-raba seluruh permukaan, mencari port serial atau PS/2. Tentu saja tidak ada. Lalu ia teringat sesuatu. Di sisi kanan meja, ada sebuah lubang bekas simpul kayu yang copot, seukuran kelereng. Iseng, ia memasukkan ujung penghapus pensilnya ke lubang itu dan menggerak-gerakkannya. Ajaib! Sebuah panah kecil berwarna putih kapur muncul di permukaan meja dan bergerak mengikuti arah penghapusnya. Mouse-nya adalah lubang kayu!

Penemuan terbesar datang ketika ia mencoba mengakses drive A:. Perintah `A:` menghasilkan pesan `Not ready reading drive A. Abort, Retry, Fail?`. Pungky mengetik `R` (Retry) beberapa kali tanpa hasil. Lalu ia memperhatikan laci meja. Laci tua yang selalu macet dan hanya bisa dibuka jika ditarik dengan sudut dan kekuatan yang pas. Ia menarik laci itu hingga terbuka separuh. Lalu ia mengetik `A:` lagi. Kali ini berhasil! Kursor berubah menjadi `A:\>_`. Laci itu berfungsi sebagai floppy disk drive! Entah bagaimana cara kerjanya, tapi itulah logika internal Meja-DOS 3C.

Di dalam laci, selain remah-remah roti dan beberapa kelereng peninggalan penghuni sebelumnya, ia menemukan secarik kertas kumal bertuliskan `BATIK.EXE - Program Menggambar Pola`. Sebuah program? Di dalam laci?

## Intervensi Gandrung dan Krisis Sistem

Keasyikan Pungky dengan bangku ajaibnya tidak luput dari perhatian Gandrung Wicaksono. Gandrung, yang selalu merasa perlu membuktikan superioritas teknologinya (yang sebenarnya hanya sebatas mengganti wallpaper ponsel), mulai curiga dengan gumaman Pungky dan goresan-goresan aneh di mejanya.

Suatu hari saat jam istirahat, ketika Pungky sedang ke toilet, Gandrung menyelinap ke bangku Pungky. Ia melihat bekas tulisan `C:\>_` yang samar. Dengan senyum penuh kemenangan, ia mengeluarkan senjata rahasianya: sebuah USB flash drive 16GB berwarna pink menyala dengan gantungan kunci boneka beruang (warisan dari kakaknya). Di dalamnya, ia menyimpan sesuatu yang ia anggap puncak peradaban digital: installer `Jendela 3.11 untuk Kelompok Kerja`, yang ia salin dari komputer lama di gudang rumahnya.

Tentu saja, meja itu tidak punya port USB. Tapi Gandrung tidak kehabisan akal. Dengan percaya diri, ia menancapkan ujung USB drive itu ke lubang kayu 'mouse' yang ditemukan Pungky. Ia kemudian mengambil paku payung dari papan pengumuman dan mulai menggoreskan perintah di meja: `SETUP.EXE`

Meja itu bergetar hebat. Lebih hebat dari biasanya. Debu kapur beterbangan seperti badai salju mini. Lalu muncul pesan error besar-besar di seluruh permukaan meja:

`Bad command or file name`
`General failure reading drive C`
`Insert system disk and press any key`

Pungky kembali dari toilet dan melihat pemandangan horor itu. "Gandrung! Apa yang kau lakukan pada mejaku?!" serunya panik.

"Aku hanya mencoba meng-upgrade-nya, Pungky!" balas Gandrung defensif, sambil buru-buru mencabut USB drive-nya. "Sistem operasimu kuno sekali. Ini Jendela 3.11! Jauh lebih canggih!"

"Tapi meja ini tidak dirancang untuk Jendela!" pekik Pungky. Ia mencoba mengetik `DIR`, tapi meja itu hanya menampilkan pesan `Invalid drive specification`. Meja-DOS 3C telah crash.

## Bu Laksmi Menjadi Administrator Sistem Dadakan

Keributan antara Pungky dan Gandrung akhirnya menarik perhatian Bu Laksmi. "Ada apa ini ribut-ribut? Purnomo, Gandrung, kenapa meja ini penuh coretan kapur?" tegur Bu Laksmi dengan nada lelah.

"Bu, Gandrung merusak meja saya!" adu Pungky.
"Saya cuma mau membantu, Bu! Meja Pungky aneh, kayak komputer jadul!" sahut Gandrung.

Bu Laksmi menghela napas. Anak-anak zaman sekarang. Ia mendekati meja itu, hendak membersihkannya dengan penghapus papan tulis. Tapi saat ia menyentuh permukaan meja, ia merasakan getaran halus. Dan ia melihat pesan `Insert system disk...` yang masih terpampang samar.

"Meja apa ini sebenarnya, Purnomo?" tanya Bu Laksmi, alisnya terangkat.

Pungky, dengan sedikit gugup, menjelaskan penemuannya tentang Meja-DOS 3C. Awalnya Bu Laksmi skeptis, menganggapnya hanya imajinasi Pungky yang berlebihan. Tapi ketika Gandrung, untuk membuktikan dirinya benar, mencoba mengetik `FORMAT C: /S` (perintah berbahaya yang ia baca di majalah komputer bekas), meja itu tiba-tiba menampilkan pesan yang sangat jelas:

`WARNING: ALL DATA ON NON-REMOVABLE DISK DRIVE C: WILL BE LOST!`
`Proceed with Format (Y/N)?`

Gandrung hendak mengetik `Y`, tapi Pungky menjerit dan Bu Laksmi, entah didorong oleh insting atau rasa penasaran, menekan telapak tangannya di atas huruf `N` yang tergores samar. Meja itu menampilkan `Format terminated.`

Bu Laksmi terdiam. Ia menatap meja itu, lalu menatap Pungky, lalu Gandrung. Logikanya sebagai guru sains memberontak, tapi bukti di depan matanya tak terbantahkan. Meja ini... merespon.

Beberapa hari kemudian, setelah Pungky berhasil 'memperbaiki' sistem dengan mengetikkan perintah `CHKDSK /F` (yang secara fisik ia lakukan dengan menggosok permukaan meja dengan sikat ijuk pinjaman Pak Bejo, sang penjaga sekolah, sambil membayangkan proses pengecekan sektor disk), Bu Laksmi mulai melihat potensi aneh dari meja ini.

Menjelang akhir bulan, ia kewalahan mengurus administrasi kelas. Daftar hadir sering tercecer. Nilai ulangan tercampur. Dalam momen putus asa yang dibumbui sedikit rasa ingin tahu ilmiah (atau mungkin sekadar kelelahan), Bu Laksmi mencoba sesuatu. Ia meletakkan buku absen di atas laci meja (drive A:), lalu mengetik di permukaan meja: `COPY A:\DAFTAR.HAD C:\ABSENSI\NOV`. Meja bergetar. Laci berdengung pelan. Lalu muncul pesan: `1 file(s) copied`.

Bu Laksmi membuka direktori `C:\ABSENSI` (dengan mengetik `CD ABSENSI` lalu `DIR`). Dan di sana, dalam bentuk tulisan debu kapur, terdaftar nama-nama murid dan status kehadiran mereka, persis seperti di buku absen, tapi dalam format teks digital monokrom yang kaku. Bu Laksmi mendapati dirinya menjadi administrator sistem untuk sebuah perabot sekolah. Dunia memang sudah terbalik.

## Hari Inspeksi dan BATIK.EXE yang Menegangkan

Kabar mengenai inspeksi mendadak dari Bapak Kepala Sekolah datang seperti petir di siang bolong. Pak Kepala Sekolah, Drs. Hardiman Kertonegoro, M.Pd (Magister Pendidikan yang Meragukan), terkenal menyukai hal-hal yang berbau 'inovasi' dan 'teknologi', meskipun definisinya tentang kedua kata itu sangat fleksibel. Bu Laksmi tiba-tiba teringat program `BATIK.EXE` yang diceritakan Pungky. Mungkin ini bisa jadi 'inovasi' dadakan untuk mengesankan Pak Hardiman?

"Pungky," panggil Bu Laksmi dengan nada serius setelah jam pelajaran usai. "Program batik di mejamu itu... bisa dijalankan?"

Pungky mengangguk ragu. "Seharusnya bisa, Bu. Tapi setelah Gandrung mencoba menginstall Jendela, Meja-DOS jadi sering 'hang'. Kadang perintahnya tidak mau jalan."

"Kita harus mencobanya. Besok Pak Kepala Sekolah datang. Kita tunjukkan padanya... 'Instalasi Seni Digital Retro-Aktif'," kata Bu Laksmi, mencoba terdengar meyakinkan meskipun istilah itu baru saja ia ciptakan.

Keesokan harinya, suasana di Kelas III Cendrawasih tegang. Pak Hardiman dijadwalkan datang setelah jam istirahat kedua. Bu Laksmi, Pungky, dan bahkan Gandrung (yang merasa bersalah dan ingin menebus kesalahannya) berkumpul di sekitar Meja-DOS 3C.

"Baik, Pungky, coba jalankan," perintah Bu Laksmi.

Pungky membuka laci (drive A:), memastikan kertas kumal `BATIK.EXE` ada di sana. Lalu ia mengetik `A:` dan menekan 'Enter' imajiner. Kursor berubah menjadi `A:\>_`. Ia mengetik `BATIK.EXE`.

Meja itu berderit. Layar debu kapur berkedip-kedip. Lalu muncul pesan: `Runtime error 200 at 0FAB:011A. Divide overflow.`

"Astaga! Error!" seru Gandrung. "Mungkin registry-nya korup!" (Ia tidak tahu apa itu registry, tapi kedengarannya keren).

"Tidak ada registry di DOS, Gandrung," desah Pungky. "Ini pasti karena sistemnya tidak stabil. Coba `CHKDSK` lagi!"

Bu Laksmi segera menyambar sikat ijuk Pak Bejo yang kini jadi inventaris tidak resmi kelas. Mereka berdua mulai menggosok permukaan meja dengan pola melingkar, seolah sedang melakukan ritual pemanggilan arwah teknisi komputer. `CHKDSK C: /F`

Setelah beberapa menit menggosok dengan penuh semangat, diiringi bunyi 'krosak-krosak' yang memecah kesunyian, meja itu menampilkan: `Errors found, F parameter not specified. Corrections will not be written to disk.`

"Kita lupa `/F`!" kata Pungky panik. Mereka mengulang ritual `CHKDSK C: /F` dengan lebih teliti. Kali ini, setelah proses gosok-menggosok yang lebih intens, muncul pesan: `Lost clusters found in chains. Convert lost chains to files (Y/N)?`

"Pilih Y!" instruksi Bu Laksmi, sambil menekan jempolnya ke huruf 'Y' imajiner.

Meja itu memproses sebentar, lalu `C:\>_` muncul kembali. "Coba lagi, Pungky!"

Pungky mengetik ulang `A:` lalu `BATIK.EXE`. Kali ini, meja itu merespon berbeda. Permukaannya menjadi gelap sesaat, lalu lampu meja belajar tua di sudut kelas (yang entah bagaimana terhubung ke meja ini) menyala dan memproyeksikan sesuatu ke langit-langit.

Di langit-langit kelas yang penuh sarang laba-laba, muncul sebuah gambar. Itu adalah pola batik Parang Rusak, tapi digambar dengan garis-garis kaku, monokrom, dan sangat pixelated, seolah dibuat dengan program Paint versi paling purba. Resolusinya mungkin hanya 16x16 piksel.

Tepat pada saat itu, pintu kelas terbuka. Pak Hardiman masuk, diikuti beberapa guru lain. Ia menatap pola batik aneh di langit-langit, lalu ke lampu meja yang menyala, lalu ke Bu Laksmi dan murid-murid yang berdiri tegang di sekitar meja tua.

"Ini... apa ini, Bu Laksmi?" tanya Pak Hardiman, matanya menyipit.

Bu Laksmi menarik napas dalam-dalam. "Ini, Pak... adalah Instalasi Seni Digital Retro-Aktif berbasis Meja Cerdas Ramah Lingkungan. Menggunakan teknologi... *legacy*... untuk menampilkan warisan budaya bangsa."

Pak Hardiman mengangguk-angguk pelan, tampak bingung tapi berusaha terlihat paham. "Hmm... Retro-Aktif... Inovatif sekali. Meskipun resolusinya agak... klasik, ya? Tapi bagus, Bu Laksmi, bagus. Teruskan 'eksplorasi' ini." Ia kemudian beralih ke topik lain, menanyakan tentang program penghijauan sekolah.

Bu Laksmi, Pungky, dan Gandrung saling pandang, mengembuskan napas lega secara bersamaan.

## Epilog di Gudang Berdebu

Meskipun berhasil mengesankan (atau setidaknya membingungkan) Pak Kepala Sekolah, Bu Laksmi memutuskan bahwa Meja-DOS 3C terlalu merepotkan untuk penggunaan sehari-hari. Risiko sistem crash saat sedang menampilkan daftar perkalian atau menyalin data absen terlalu tinggi.

Dengan berat hati, Pungky dipindahkan ke meja lain yang normal, membosankan, dan sama sekali tidak merespon perintah `DIR`. Meja-DOS 3C, sang artefak komputasi kayu jati, dipindahkan ke gudang sekolah oleh Pak Bejo, yang masih bergumam tentang 'fluktuasi kuantum dalam pernis'.

Meja itu diletakkan di sudut gudang yang gelap, di antara bangku-bangku rusak lainnya dan tumpukan buku pelajaran usang. Namun, jika Anda kebetulan masuk ke gudang itu pada malam hari, saat sunyi senyap, Anda mungkin bisa melihat secercah cahaya samar dari sudut gelap itu. Cahaya dari debu kapur halus yang membentuk tulisan:

`C:\>_`

Berkedip pelan, sabar, menunggu perintah berikutnya. Mungkin `CHKDSK`, mungkin `BATIK.EXE`, atau mungkin hanya sekadar `TIME` untuk mengetahui sudah berapa lama ia tertidur di sana.

---
**Illustration:** "A whimsical, slightly eerie illustration of an old, dark wooden school desk in a dimly lit classroom corner. On the surface of the desk, glowing faintly, are chalk dust writings forming a classic MS-DOS prompt: `C:\>_`. A pair of thick glasses rests near the prompt. A small hole on the side of the desk subtly hints at being a 'mouse port'. The style should be slightly cartoonish but detailed, capturing the absurdity of a DOS-powered desk."