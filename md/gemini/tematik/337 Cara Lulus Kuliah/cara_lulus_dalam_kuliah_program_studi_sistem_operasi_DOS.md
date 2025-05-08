# Elegi Sebuah Kursor Berkedip

## Di Mana Mimpi Digital Pergi untuk Mati (Perlahan)

Bambang 'Bram' Suparwoto tidak pernah bercita-cita menjadi pakar sistem operasi pra-milenial. Cita-citanya sebenarnya cukup sederhana: mendapatkan pekerjaan kantoran yang lumayan, mungkin dengan AC sentral yang berfungsi baik dan mesin kopi yang tidak memerlukan ritual pemanggilan arwah teknisi setiap pagi. Namun, takdir, dalam kemurahan hatinya yang membingungkan dan seringkali ironis, membawanya ke koridor remang-remang Fakultas Teknologi Antik, Universitas Tekno-Retro Purbakala (UTeRP), terdaftar—melalui serangkaian kesalahpahaman birokrasi yang melibatkan formulir karbon rangkap tujuh dan cap stempel kentang—di Program Studi Tunggal: Penguasaan Fundamental Disk Operating System.

Kuliah perdana terasa seperti perjalanan waktu tanpa DeLorean. Ruang kelas, yang lebih mirip museum daripada fasilitas pendidikan abad ke-21, berbau debu elektronik yang khas dan keputusasaan laten. Deretan komputer beige kekuningan memenuhi meja-meja reyot, monitor CRT mereka yang cembung memancarkan cahaya hijau atau kuning redup, masing-masing menampilkan kursor berkedip yang sama hipnotisnya dengan pendulum seorang hipnoterapis yang terlalu banyak bekerja. Di depan kelas, berdiri sesosok figur yang tampak seperti baru saja melangkah keluar dari sampul majalah komputer tahun 1987: Profesor Doktor Emeritus Ignatius Kertorejonegoro IV.

Profesor Kertorejonegoro, atau "Prof Iggy" sebagaimana ia lebih suka dipanggil dalam momen-momen langka ketika ia tampaknya menyadari kehadiran makhluk hidup lain di sekitarnya, adalah legenda di UTeRP. Bukan karena kontribusi akademisnya yang gemilang—yang terakhir tercatat adalah sebuah makalah tentang optimalisasi memori upper memory block untuk menjalankan spreadsheet Lotus 1-2-3 di bawah DOS 3.3, diterbitkan dalam jurnal yang kini hanya ada dalam bentuk mikrofilm di arsip universitas—melainkan karena keeksentrikannya yang monumental. Ia berkomunikasi dalam campuran Bahasa Indonesia baku, jargon teknis usang, dan sintaks baris perintah. Pakaiannya selalu sama: jas lab putih yang di sakunya terselip berbagai macam floppy disk 5.25 inci dan obeng presisi, serta dasi kupu-kupu yang sedikit miring.

"Selamat pagi, para calon sysadmin masa lalu!" sapanya, suaranya serak seperti speaker PC internal yang mencoba memainkan file WAV. "Hari ini, kita akan memulai perjalanan epik ke jantung komputasi sejati. Lupakan GUI licin Anda, lupakan tetikus manja itu. Di sini, kita berbicara dengan mesin sebagaimana mestinya: melalui perintah teks murni, efisien, dan tanpa basa-basi!"

Bram menelan ludah. Di sebelahnya, seorang mahasiswi bernama Cantika Dewi Larasati sedang mengetik dengan kecepatan kilat di keyboard mekanis yang berisik, terminalnya menampilkan serangkaian perintah DEBUG yang tampak mengerikan. Di sisi lain, seorang pria bernama Guntur Perkasa—yang menurut rumor adalah keturunan langsung dari teknisi yang pernah secara tidak sengaja memformat hard drive utama server sensus nasional pada tahun 1992—sedang menatap layar kosong dengan intensitas seorang filsuf yang merenungkan makna terdalam dari perintah CHKDSK /F.

Kuliah pertama membahas sejarah DOS, dari QDOS (Quick and Dirty Operating System) hingga MS-DOS 6.22, yang menurut Prof Iggy adalah puncak evolusi perangkat lunak yang tak tertandingi. Setiap versi dibahas dengan detail yang menyakitkan, lengkap dengan daftar bug terkenal, patch tidak resmi, dan anekdot pribadi Prof Iggy tentang bagaimana ia pernah menggunakan EDLIN untuk menulis puisi cinta kepada istrinya (yang, menurut legenda kampus, segera meminta cerai setelah membacanya).

"Perhatikan baik-baik," kata Prof Iggy, menunjuk ke layar proyektor yang menampilkan diagram alir struktur direktori. "Organisasi adalah kunci! Sebuah sistem file yang berantakan adalah cerminan dari pikiran yang berantakan! MKDIR, CHDIR, RMDIR... ini bukan sekadar perintah, ini adalah filosofi hidup!"

Bram mencoba mencatat, tetapi penanya terasa kikuk di dunia keyboard dan kursor ini. Ia merasa seperti seorang ksatria abad pertengahan yang mencoba memahami cara kerja pemanggang roti listrik.

## Labirin Batch dan Mimpi Buruk Memori

Minggu-minggu berlalu dalam kabut perintah COPY, XCOPY, dan DISKCOPY. Tugas-tugas kuliah berkisar dari yang membosankan (membuat struktur direktori kompleks untuk perpustakaan fiksi) hingga yang benar-benar absurd (menulis batch file yang memainkan melodi "Happy Birthday" menggunakan perintah BEEP internal PC dengan durasi dan frekuensi yang tepat).

Tantangan terbesar, bagaimanapun, adalah memahami manajemen memori DOS. Prof Iggy tampaknya memiliki obsesi khusus dengan conventional memory, expanded memory (EMS), extended memory (XMS), dan high memory area (HMA). Kuliah-kuliahnya dipenuhi dengan penjelasan rumit tentang CONFIG.SYS dan AUTOEXEC.BAT, file-file konfigurasi keramat yang, menurutnya, memegang kunci untuk membuka potensi penuh mesin DOS.

"Anda harus membebaskan setiap byte memori konvensional!" serunya suatu hari, matanya bersinar fanatik. "Setiap kilobyte di bawah 640KB adalah tanah suci! HIMEM.SYS adalah pemandu Anda, EMM386.EXE adalah tongkat sihir Anda! Gunakan parameter RAM, NOEMS, HIGHSCAN! Bereksperimenlah! Jangan takut untuk melihat pesan 'Bad or missing command interpreter'!"

Bram menghabiskan malam-malam tanpa tidur di lab komputer yang pengap, ditemani suara dengungan monoton kipas pendingin dan klik-klak keyboard Cantika yang tak kenal lelah. Ia mencoba berbagai kombinasi DEVICE= dan DEVICEHIGH=, memuat driver ke upper memory block, berjuang untuk mendapatkan beberapa KB ekstra hanya untuk menemukan bahwa program tes konyol yang diberikan Prof Iggy—sebuah simulator kalkulator berbasis teks yang membutuhkan 638KB memori bebas—masih menolak untuk berjalan.

Di tengah keputusasaannya, Bram memperhatikan sebuah detail kecil yang tampak tidak penting: salah satu komputer di sudut lab, sebuah mesin tua bermerek "KompuMax Turbo XT", selalu menampilkan pesan error aneh saat booting: Keyboard error - Press F1 to continue, DEL to enter SETUP, or CTRL+ALT+ESC for Diagnostic Bovine Simulation. Bram selalu mengabaikannya, menganggapnya sebagai lelucon internal dari teknisi lab sebelumnya atau sekadar glitch acak. Ia bahkan pernah mencoba menekan CTRL+ALT+ESC, tetapi tidak terjadi apa-apa selain bunyi beep panjang.

Di sisi lain lab, Guntur Perkasa tampak mengembangkan teorinya sendiri. "Ini bukan tentang memori, Bram," bisiknya suatu malam, matanya menyipit. "Ini tentang interrupt request. IRQ! Konflik! Hantu di dalam mesin! Aku yakin IRQ7 bentrok dengan port LPT1, menyebabkan kebocoran data kuantum minor yang hanya bisa dideteksi oleh DOS!"

Cantika, tanpa mengalihkan pandangan dari layarnya, hanya menggumamkan sesuatu yang terdengar seperti, net send prof_iggy "Syntax Error near 'teori konspirasi'. Aborting."

Bram juga membawa sebuah jimat keberuntungan kecil ke lab setiap hari: sebuah penjepit kertas (paperclip) logam yang sedikit bengkok, yang ia temukan di hari pertama kuliah terselip di buku manual DOS tebal yang diwarisinya dari pamannya. Ia sering memainkannya saat sedang berpikir, membengkokkannya menjadi bentuk-bentuk aneh atau menggunakannya untuk menekan tombol reset tersembunyi di komputer-komputer tua itu ketika mereka benar-benar macet. Itu adalah jangkar kecil kewarasan di lautan absurditas digital ini.

## Proyek Akhir: Simfoni Floppy Disk dan Kegilaan Kopi

Menjelang akhir semester, suasana di Fakultas Teknologi Antik menjadi semakin tegang. Ujian akhir diumumkan, dan itu bukanlah ujian tulis atau presentasi biasa. Prof Iggy, dalam kebijaksanaannya yang tak terbatas, memutuskan bahwa ujian akhir akan berupa tantangan praktis: memecahkan "Masalah Komputasi Klasik Kertorejonegoro".

Masalahnya, seperti yang dijelaskan dalam memo setebal dua halaman yang dicetak dengan printer dot matrix yang nyaris kehabisan pita, melibatkan debugging sistem multi-boot DOS/Windows 3.1 yang korup pada mesin 386SX, mengoptimalkan file CONFIG.SYS dan AUTOEXEC.BAT untuk menjalankan game Wing Commander dengan sound dan joystick berfungsi penuh sambil menyisakan setidaknya 580KB memori konvensional, DAN—sebagai puncak tantangan—menulis batch file yang dapat secara otomatis mendiagnosis dan memperbaiki masalah pada mesin kopi otomatis model lama di ruang dosen, yang dikenal rewel dan sering menghasilkan cairan yang lebih mirip lumpur panas daripada kopi.

"Ini bukan sekadar ujian!" gembar-gembor Prof Iggy saat pengumuman. "Ini adalah pembaptisan api! Hanya mereka yang benar-benar memahami jiwa DOS yang akan berhasil! Dan ya, bagian mesin kopi itu dinilai paling tinggi. Seorang sysadmin sejati harus serbaguna!"

Keputusasaan melanda para mahasiswa. Guntur mulai bergumam tentang medan elektromagnetik yang dipancarkan oleh mesin kopi yang mengganggu cache L2 prosesor 386. Cantika, untuk pertama kalinya, terlihat sedikit panik, jemarinya mengetik perintah HELP berulang kali seolah mencari jawaban ilahi.

Bram merasa kalah sebelum memulai. Ia bisa sedikit memahami DEBUG, ia bisa meraba-raba MEMMAKER, tetapi memperbaiki mesin kopi dengan batch script? Itu melampaui batas kewajaran. Ia menghabiskan hari-hari terakhir belajar dengan panik, tumpukan buku manual DOS menggunung di sekelilingnya, matanya perih karena menatap layar hijau terlalu lama. Penjepit kertasnya yang setia menjadi semakin bengkok karena terus dimainkan.

Ia terus kembali ke komputer KompuMax Turbo XT yang aneh itu. Pesan error Diagnostic Bovine Simulation terus mengganggunya. Apa artinya? Apakah itu petunjuk? Lelucon? Kode rahasia? Ia mencoba mencari informasi online, tetapi tidak menemukan apa pun. Itu seperti easter egg pribadi yang ditinggalkan oleh hantu digital.

## Hari Penghakiman: Bau Kopi Basi dan Kemenangan Tak Terduga

Hari ujian tiba. Lab komputer terasa seperti ruang operasi darurat. Prof Iggy mondar-mandir dengan jas labnya, sesekali mengeluarkan perintah acak seperti VER atau VOL C:. Para mahasiswa duduk tegang di depan terminal mereka, disket boot di tangan.

Bram mendapatkan mesin 386SX yang tampaknya paling bermasalah. Windows 3.1 menolak loading, Wing Commander mengeluarkan serangkaian beep protes saat dijalankan, dan memori konvensionalnya macet di 450KB. Ia mulai bekerja, tangannya sedikit gemetar. Ia mencoba mengedit SYSTEM.INI, menjalankan SCANDISK, memuat ulang driver EMM386 dengan parameter berbeda. Tidak ada yang berhasil secara signifikan.

Ia melirik ke arah mesin kopi di sudut ruangan. Itu tampak mengancam, mengeluarkan suara mendesis aneh. Ia tahu ia harus menulis batch script itu, tetapi bagaimana caranya? Bagaimana sebuah skrip DOS bisa mendiagnosis pompa air yang tersumbat atau elemen pemanas yang rusak?

Waktu berjalan cepat. Guntur sudah menyerah dan mulai menggambar diagram konspirasi di buku catatannya. Cantika masih mengetik dengan panik, tetapi ekspresinya menunjukkan frustrasi yang mendalam.

Dalam keputusasaan, pikiran Bram kembali ke pesan error aneh di KompuMax Turbo XT: CTRL+ALT+ESC for Diagnostic Bovine Simulation. Mungkin... mungkin itu bukan lelucon? Mungkin itu semacam backdoor? Atau kunci untuk sesuatu? Ia melirik ke arah Prof Iggy, yang sedang asyik membersihkan head drive sebuah floppy disk 5.25 inci dengan kapas dan alkohol.

Dengan gerakan impulsif, Bram bangkit dan berjalan ke arah KompuMax Turbo XT di sudut. Ia menyalakannya. Pesan error yang sama muncul. Ia menekan F1 untuk melanjutkan booting normal. Layar DOS muncul. C:>. Jantungnya berdebar. Ia menarik napas dalam-dalam dan menekan kombinasi tombol keramat: CTRL+ALT+ESC.

Tidak ada bunyi beep kali ini. Sebaliknya, layar menjadi hitam sesaat, lalu menampilkan teks hijau terang:
    
    
          --- KERTOGOREJONEGORO DIAGNOSTIC SUITE V1.0 (INTERNAL USE ONLY) ---
    ENTER TARGET SYSTEM IP (OR 'COFFEE' FOR OFFLINE BREWER DIAGNOSTICS):
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).

IGNORE_WHEN_COPYING_END

Bram terbelalak. Ini dia! Ini bukan simulasi sapi! Ini semacam alat diagnostik tersembunyi yang ditinggalkan (atau mungkin dibuat?) oleh sang profesor sendiri! Ia mengetik COFFEE dan menekan Enter.

Serangkaian teks mulai bergulir di layar, menampilkan status sensor suhu, tekanan pompa, level air (rendah), dan bahkan perkiraan usia ampas kopi di filter (sangat tua). Di bagian bawah, ada pilihan: [1] Run Cleaning Cycle, [2] Adjust Grinder Settings, [3] Initiate Emergency Filter Flush (Requires Manual Intervention - Use Standard Issue Paperclip on Jumper JP7), [4] Exit.

Pilihan 3! Penjepit kertas! Jimat keberuntungannya! Bram mengeluarkan penjepit kertasnya yang bengkok. Ia berlari ke mesin kopi, membuka panel samping kecil yang selalu ia abaikan, dan di sana, di antara kabel-kabel kusut, ada sebuah motherboard kecil dengan jumper berlabel JP7. Dengan tangan gemetar, ia menggunakan penjepit kertasnya untuk menghubungkan kedua pin JP7 selama beberapa detik.

Terdengar suara klik keras dari dalam mesin kopi, diikuti suara air mengalir deras dan semburan uap. Lampu indikator mesin kopi berubah dari merah berkedip menjadi hijau stabil.

Kembali ke terminal KompuMax, Bram melihat pesan baru: Emergency Filter Flush Complete. Brewer Status: OPTIMAL. Generating Repair Batch File: C:\COFFEE.BAT.

Ia segera menyalin file COFFEE.BAT ke disket menggunakan perintah COPY A:\COFFEE.BAT C:\, membawanya kembali ke mesin ujian 386SX-nya, dan menjalankannya. Skrip itu tidak benar-benar memperbaiki apa pun secara digital, tetapi ia menghasilkan laporan status palsu yang tampak sangat meyakinkan, lengkap dengan rekomendasi untuk "membersihkan filter secara manual" (yang baru saja ia lakukan) dan "menggunakan biji kopi yang lebih segar".

Pada saat yang sama, ia menyadari sesuatu. Saat ia menghubungkan jumper JP7, ia secara tidak sengaja menyenggol kabel daya monitor 386SX-nya. Ketika ia menyambungkannya kembali, Windows 3.1 tiba-tiba booting dengan sempurna. Dan ketika ia menjalankan MEM /C, memori konvensionalnya kini menunjukkan 610KB! Rupanya, masalah utamanya adalah koneksi daya monitor yang longgar yang menyebabkan semacam gangguan aneh pada motherboard. Semua usahanya dengan CONFIG.SYS dan AUTOEXEC.BAT sama sekali tidak relevan.

Ia dengan cepat menjalankan Wing Commander. Berfungsi sempurna, lengkap dengan suara ledakan yang memekakkan telinga dari sound card AdLib.

Ketika waktu habis, Prof Iggy mengumpulkan disket hasil pekerjaan. Ia memeriksa mesin kopi, mengendus aromanya yang kini sedikit lebih baik (meskipun masih jauh dari enak), dan mengangguk puas. Ia memeriksa mesin 386SX Bram, melihat Windows berjalan, memori optimal, dan laporan COFFEE.BAT.

"Hmm," gumamnya, menatap Bram dengan tatapan yang sulit diartikan. "Penggunaan penjepit kertas yang inovatif. Pendekatan out-of-the-box. Anda... lulus."

## Epilog di Garis Perintah

Bram tidak percaya. Ia lulus. Ia berhasil melewati neraka DOS. Ia merasa lega, bingung, dan sedikit kotor karena harus menyentuh bagian dalam mesin kopi tua.

Beberapa minggu kemudian, ia menerima transkrip nilainya melalui sistem email internal universitas (yang, tentu saja, berbasis teks dan memerlukan klien PINE). Di bawah mata kuliah "Penguasaan Fundamental Disk Operating System", tertera nilai "A". Namun, ada catatan kaki kecil di bagian bawah email, sesuatu yang tampak seperti komentar internal yang tidak sengaja terkirim:

//Log Dosen: Kertorejonegoro, I. - Mahasiswa Suparwoto, B. - Menunjukkan kemampuan problem-solving non-konvensional tingkat tinggi (insiden penjepit kertas/mesin kopi). Pemahaman teknis DOS: di bawah standar. Pemahaman kafein dosen: sangat baik. Kelulusan disetujui berdasarkan Kriteria Kelangsungan Hidup Departemen Pasal 7 Ayat 3b (Kemampuan Membuat Kopi Dosen Berfungsi). Abaikan skor teknis. END OF LINE.

Bram menatap layar. Jadi, semua perjuangannya dengan HIMEM.SYS dan EMM386 sia-sia? Kunci kelulusan sebenarnya adalah penjepit kertas dan mesin kopi? Seluruh program studi ini... apakah ini lelucon raksasa? Atau mungkin, hanya mungkin, Prof Iggy benar-benar percaya bahwa kemampuan memperbaiki mesin kopi adalah keterampilan sysadmin yang paling penting?

Ia tidak pernah tahu pasti. Ia mengambil ijazahnya (dicetak pada kertas continuous form dengan lubang-lubang di sampingnya), mengucapkan selamat tinggal pada kursor berkedip dan bau debu elektronik, dan melangkah keluar dari Universitas Tekno-Retro Purbakala untuk terakhir kalinya, membawa serta pengetahuan yang mungkin tidak berguna tentang perintah FDISK dan apresiasi baru yang aneh terhadap kekuatan penjepit kertas yang sederhana. Kadang-kadang, ia masih terbangun di malam hari, berkeringat dingin, mendengar gema samar perintah Bad command or file name di kepalanya.

---

**Illustration:** "A wide-angle, slightly distorted view of a dimly lit, cluttered 1980s computer lab. In the center, a relieved but bewildered student (Bambang 'Bram' Suparwoto, average Indonesian look, glasses slightly askew) stands holding a bent paperclip triumphantly next to a sputtering, steaming, ancient automatic coffee machine with a side panel open revealing messy wires and a small circuit board with jumper pins. Nearby, an old beige 386SX computer displays a perfectly running Wing Commander game screen and a text file named COFFEE.BAT. Piles of floppy disks, thick manuals, and dusty CRT monitors fill the background. In the corner, an eccentric old professor (Prof. Kertorejonegoro IV, wild grey hair, lab coat adorned with floppy disks) watches with a cryptic, knowing smile. The style is humorous, slightly surreal, detailed, retro-tech aesthetic."
