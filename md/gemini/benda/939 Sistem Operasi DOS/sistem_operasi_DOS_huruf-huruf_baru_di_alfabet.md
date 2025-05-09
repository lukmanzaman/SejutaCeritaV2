# Perintah Aneh di Layar Kusam

Paimo Sastrodirjo adalah seorang pria yang hidup di antara dua zaman, meskipun ia tidak pernah benar-benar menyadarinya. Zaman pertama adalah era keemasan komputasi personal awal, sebuah masa ketika disket floppy masih berkuasa dan bunyi *beep* dari *speaker* internal PC adalah simfoni kemajuan teknologi. Zaman kedua adalah… yah, sekarang. Dan Paimo terjebak di zaman pertama, bukan karena pilihan nostalgia, melainkan karena anggaran departemennya yang lebih tipis dari kertas tisu bekas. Ia bekerja sebagai Arsiparis Digital Senior (gelar yang terdengar jauh lebih megah daripada kenyataannya) di Kantor Urusan Standardisasi Aksara dan Komputasi Retro Nasional, atau KUSAKORN, sebuah lembaga pemerintah yang tujuannya sejelas lumpur di musim hujan. Tugas utamanya: mendigitalkan tumpukan dokumen berdebu menggunakan satu-satunya alat yang disediakan kantor untuk pekerjaan sepenting itu – sebuah komputer desktop berwarna krem kusam, bermerek lokal yang sudah lama bangkrut, dengan prosesor 486DX2 yang gagah berani dan sistem operasi MS-DOS 6.22 yang asli bin orisinal. Komputer itu dijulukinya "Si Tua Bangka".

## Pagi yang Normal (Sebelum Keanehan Dimulai)

Hari itu dimulai seperti 5.783 hari kerja Paimo sebelumnya. Ia datang tepat pukul 7.29 pagi, menyeduh kopi instan yang rasanya seperti harapan yang pupus, dan duduk di depan Si Tua Bangka. Layar CRT kuno itu butuh waktu sekitar lima menit untuk memanas, menampilkan serangkaian teks putih di atas latar belakang hitam pekat yang mengingatkan Paimo pada lubang hitam mini yang mengancam menelan semangat kerjanya.

Setelah serangkaian bunyi *beep* merdu yang menandakan Si Tua Bangka berhasil melewati *self-test* tanpa meledak (prestasi yang patut dirayakan setiap pagi), Paimo disambut oleh kedipan kursor yang familiar di prompt `C:\>`. Ini adalah dunianya. Dunia perintah-perintah singkat, direktori-direktori bersarang, dan file-file dengan nama maksimal delapan karakter plus tiga karakter ekstensi. Dunia tanpa ikon warna-warni, tanpa *mouse* yang mulus (meskipun ada *mouse* bola yang terhubung, Paimo jarang menggunakannya karena lebih sering macet daripada berfungsi), dan tanpa gangguan notifikasi media sosial. Surga analog dalam cangkang digital.

"Baiklah, Si Tua," gumam Paimo sambil meretakkan buku-buku jarinya. "Mari kita lihat daftar pekerjaan hari ini."

Ia mengetik perintah klasiknya: `dir /w`. Perintah sederhana untuk menampilkan isi direktori saat ini dalam format lebar. Jemarinya menari di atas keyboard mekanik yang berat dan berisik, menghasilkan suara ketukan yang memuaskan, seperti hujan deras di atap seng. Ia menekan Enter.

Layar berkedip sejenak. Daftar file dan direktori mulai bergulir. `AUTOEXEC.BAT`, `CONFIG.SYS`, `COMMAND.COM`, `ARSIP`, `SURATMASUK`, `RESEP_IBU` (Paimo bersumpah bukan dia yang membuatnya), lalu… sesuatu yang aneh.

Di antara nama-nama file yang familiar, muncul dua simbol yang sama sekali tidak Paimo kenali. Bukan bagian dari set karakter ASCII standar, bukan pula karakter grafis aneh yang kadang muncul jika disket rusak. Simbol pertama tampak seperti huruf S ganda yang aneh dengan garis horizontal melintang di tengahnya (₪). Simbol kedua terlihat seperti tanda tanya terbalik yang canggung (<0xC2><0xBF>). Keduanya berkedip-kedip dengan intensitas yang sedikit berbeda dari teks lainnya.

`C:\>dir /w`
`Volume in drive C has no label`
`Volume Serial Number is 1A2B-3C4D`
`Directory of C:\`

`COMMAND.COM AUTOEXEC.BAT CONFIG.SYS ARSIP [.] [..]`
`SURATMASUK RESEP_IBU HIMBAUAN.TXT LAPORAN`
`₪ <0xC2><0xBF> DATA_PENTING README.DOC KUSAKORN.INI`
` 14 File(s) 5,123,456 bytes`
` 2 Dir(s) 12,345,678 bytes free`

`C:\>`

Paimo mengerjap. Ia membersihkan kacamatanya dengan ujung kemeja batiknya yang sedikit lusuh. Dilihatnya lagi layar itu. Simbol-simbol itu masih di sana, berkedip dengan tenang seolah-olah mereka adalah bagian alami dari ekosistem DOS.

"Error grafis," gumam Paimo pada dirinya sendiri, mencoba menenangkan logikanya yang mulai panik. "Pasti kartu VGA-nya mulai lelah. Sudah tua, sama sepertiku." Ia menekan Ctrl+C untuk membatalkan perintah, lalu mengetik `cls` untuk membersihkan layar. Prompt `C:\>` kembali muncul, bersih dan rapi. Paimo menarik napas lega.

Ia mencoba lagi. `dir /p`. Kali ini, hasilnya ditampilkan halaman per halaman. Dan di sana, di halaman pertama, simbol ₪ dan <0xC2><0xBF> muncul lagi, kali ini tercantum sebagai nama file tanpa ekstensi.

"Ini tidak mungkin," bisik Paimo. "Sejak kapan DOS mendukung nama file aneh seperti itu? Dan siapa yang membuatnya?"

Ia mencoba mengaksesnya. `cd ₪`. Pesan error muncul: `Invalid directory`. Ia mencoba lagi: `type ₪`. `File not found`. Ia mencoba `ren ₪ TEST.TXT`. `Invalid filename`.

Si Tua Bangka mengeluarkan bunyi *beep* panjang yang melengking, seolah-olah ikut bingung atau mungkin sedikit terhina karena perintah yang tidak masuk akal itu. Paimo merasakan keringat dingin mulai membasahi pelipisnya. Ini bukan sekadar error grafis. Ini sesuatu yang lain. Sesuatu yang… baru.

## Invasi Simbol Asing

Keesokan harinya, keanehan itu tidak hilang. Malah bertambah parah. Simbol ₪ dan <0xC2><0xBF> mulai muncul secara acak di dalam file teks yang Paimo buka menggunakan editor `EDIT.COM` bawaan DOS. Sebuah memo internal tentang penghematan penggunaan staples tiba-tiba memiliki kalimat: "Diharapkan semua staf dapat mengurangi penggunaan staples seminimal mungkin ₪ demi efisiensi anggaran <0xC2><0xBF>."

Awalnya Paimo mengira itu ulah iseng rekannya, mungkin seorang *hacker* amatir yang bosan. Tapi tak ada seorang pun di KUSAKORN yang punya kemampuan teknis sejauh itu. Mayoritas staf masih menganggap *double-click* sebagai bentuk olahraga ekstrem.

Lalu, efek aneh mulai terasa. Kalimat yang mengandung simbol ₪, ketika dibacakan (atau bahkan hanya dibaca dalam hati), entah bagaimana terdengar sangat sarkastis. Memo penghematan staples itu kini terdengar seperti sindiran pedas terhadap kondisi keuangan kantor. Seorang staf bernama Joko mencoba membacakan pengumuman rapat yang secara misterius disisipi simbol ₪, dan tanpa sadar ia menyampaikannya dengan nada mengejek yang membuatnya ditegur keras oleh atasannya.

Simbol <0xC2><0xBF>, di sisi lain, memiliki efek yang berbeda. Kalimat yang mengandung <0xC2><0xBF> menyebabkan disorientasi ringan dan kebingungan sesaat bagi pembacanya. Seperti membaca peta jalan yang digambar oleh seekor bekicot mabuk. Beberapa staf melaporkan keinginan mendadak untuk makan rujak cingur setelah membaca dokumen yang terkontaminasi <0xC2><0xBF>, sebuah fenomena yang membuat Pak Udin, penjaga kantin, sangat gembira sekaligus curiga.

Berita tentang "huruf hantu" ini akhirnya sampai ke telinga Bu Retno Wulandari, Kepala KUSAKORN. Bu Retno adalah tipe pemimpin yang mengukur kesuksesan berdasarkan jumlah inovasi yang bisa dilaporkan ke pusat, tidak peduli seberapa tidak masuk akal inovasi tersebut. Mendengar tentang huruf baru yang muncul entah dari mana, matanya berbinar seperti lampu sorot stadion.

"Paimo!" panggilnya suatu pagi, suaranya menggema di koridor sepi KUSAKORN. Paimo, yang sedang mencoba menghapus simbol <0xC2><0xBF> dari file `AUTOEXEC.BAT` (yang secara misterius membuat komputernya menyanyikan lagu "Potong Bebek Angsa" dengan suara *beep* setiap kali dinyalakan), tersentak kaget.

"Ya, Bu?" jawab Paimo sambil tergopoh-gopoh menghampiri ruangan Bu Retno yang didekorasi dengan poster-poster motivasi berisi kutipan yang salah atribusi.

"Saya dengar ada… fenomena linguistik baru di departemen Anda?" tanya Bu Retno, senyumnya lebar. "Huruf-huruf baru? Inovasi aksara?"

"Bu, itu bukan inovasi," Paimo mencoba menjelaskan dengan hati-hati. "Itu… anomali. Gangguan. Mungkin virus, atau kerusakan hardware. Simbol-simbol itu menyebabkan masalah, Bu. Kalimat jadi sarkastis ₪, orang jadi bingung <0xC2><0xBF>…" Paimo terdiam. Sial, simbol itu menular lewat ucapan juga rupanya. Ia baru saja mengatakannya.

Bu Retno tidak tampak terganggu. "Sarkastis? Bingung? Paimo, itu bukan masalah, itu fitur! Bayangkan potensi komunikasinya! Kita bisa menciptakan bentuk baru ekspresi digital! Sebuah revolusi linguistik yang lahir dari rahim KUSAKORN! Saya sudah siapkan nama untuk huruf-huruf ini. Yang seperti S itu kita sebut 'Glerp'. Yang seperti tanda tanya terbalik itu 'Fnord'."

Paimo ingin membantah, ingin berteriak bahwa nama-nama itu terdengar seperti penyakit pencernaan alien, tapi tatapan Bu Retno yang penuh ambisi membuatnya bungkam.

"Tugas Anda sekarang, Paimo," lanjut Bu Retno, "adalah mempelajari huruf Glerp (₪) dan Fnord (<0xC2><0xBF>) ini. Cari tahu cara kerjanya, cara menggunakannya secara efektif. Buat panduan penggunaannya! Saya ingin KUSAKORN menjadi pionir dalam standardisasi aksara digital abad ke-21, meskipun kita menggunakan teknologi abad ke-20!"

Paimo kembali ke mejanya dengan perasaan campur aduk antara putus asa dan ingin tertawa histeris. Mempelajari huruf hantu yang muncul di sistem operasi purba untuk dijadikan standar nasional? Ini lebih absurd daripada mencoba menjalankan aplikasi *virtual reality* di kalkulator.

## Teori Sambal Terasi dan Linguistik Kuantum

Sementara Paimo bergulat dengan tugas mustahilnya, teori-teori liar mulai berkembang di KUSAKORN. Pak Udin, sang penjaga kantin, adalah penyebar teori yang paling gigih.

"Ini pasti kerjaan intelijen asing, Mas Paimo," bisik Pak Udin suatu sore sambil menyodorkan sepiring pisang goreng yang agak gosong. "Mereka mau mengacaukan bahasa kita lewat komputer jadul. Kenapa komputer jadul? Supaya tidak terlacak! Licik!"

"Atau mungkin," lanjutnya dengan mata menyipit, "ini ada hubungannya dengan resep rahasia sambal terasi saya. Mungkin frekuensi pedasnya memancarkan gelombang aneh yang ditangkap sama Si Tua Bangka itu ₪." Pak Udin berhenti sejenak, tampak kaget dengan nada sarkastis yang keluar dari mulutnya sendiri. "Nah, kan! Kena juga saya!"

Paimo hanya bisa menghela napas. Ia mencoba pendekatan yang lebih metodis. Ia memeriksa semua disket floppy yang pernah digunakan di Si Tua Bangka, mencari petunjuk. Kebanyakan berisi arsip-arsip membosankan tentang peraturan tata ruang kantor tahun 1997 atau notulen rapat tentang warna map yang ideal.

Namun, di dasar laci mejanya yang paling bawah, terselip sebuah disket 3.5 inci berwarna biru pudar yang labelnya ditulis tangan dengan spidol permanen yang hampir luntur: **"Eksperimen Linguistik Gagal - Proyek Chimera - JANGAN BUKA (SERIUS!)"**.

Paimo menatap disket itu dengan curiga. Ia tidak ingat pernah melihatnya sebelumnya. Mungkinkah ini sumber masalahnya? Tangannya gemetar saat memasukkan disket itu ke dalam *drive* A: Si Tua Bangka. Bunyi geraman mekanis yang khas terdengar, diikuti serangkaian bunyi klik-klik-krotok yang tidak meyakinkan.

Ia mengetik `dir a:`. Layar berkedip.

`Directory of A:\`

`CHIMERA.EXE GLERP.DAT FNORD.SYS READ_ME.PLS`
`WARNING.!!! KONSEKUENSI.TXT JANGAN_COBA.COBA`
` 7 File(s) 666,666 bytes`
` 0 Dir(s) 0 bytes free`

Jantung Paimo berdegup kencang. Nama-nama file itu saja sudah cukup membuatnya merinding. Ia mencoba membuka `READ_ME.PLS` menggunakan `EDIT.COM`. Isinya adalah serangkaian teks kacau, campuran kode program, simbol-simbol aneh (termasuk ₪ dan <0xC2><0xBF>), dan catatan-catatan pribadi yang ditulis dengan gaya panik.

"…eksperimen lepas kendali… prototipe aksara psikoaktif… Glerp menginduksi ironi paksa… Fnord menyebabkan disasosiasi kognitif ringan dan keinginan ngidam aneh… tidak bisa dinonaktifkan… hanya bisa 'ditenangkan' dengan urutan perintah paradoks… sistem operasi target: hanya kompatibel dengan arsitektur pra-Pentium berbasis DOS… sialan, kenapa aku memilih DOS <0xC2><0xBF>… mereka hidup… mereka belajar… ₪…"

Tangan Paimo mendingin. Jadi, ini bukan virus biasa. Ini semacam… program linguistik kuno yang sengaja dirancang untuk menciptakan huruf dengan efek psikologis, dan entah bagaimana program itu aktif kembali di komputernya. "Urutan perintah paradoks?" gumam Paimo. Apa maksudnya?

Si Tua Bangka tiba-tiba mengeluarkan serangkaian bunyi *beep* yang membentuk melodi singkat dan sumbang, mirip lagu tema film horor murahan. Di layar, kursor prompt `C:\>` mulai berkedip lebih cepat, seolah tidak sabar.

## Pertarungan Melawan Autoexec.bat

Situasi di KUSAKORN semakin kacau. Dokumen resmi penuh dengan sarkasme tak sengaja dan kebingungan massal. Rapat-rapat menjadi ajang miskomunikasi absurd. Bu Retno, bukannya khawatir, malah semakin antusias. Ia bahkan mulai merancang logo baru KUSAKORN yang menyertakan simbol Glerp dan Fnord.

"Paimo, bagaimana perkembangannya?" tanya Bu Retno suatu hari. "Sudah siap kita luncurkan 'Aksara KUSAKORN' ke publik?"

"Bu, ini berbahaya," kata Paimo, suaranya tegang. "Huruf-huruf ini bukan sekadar simbol. Mereka… aktif. Mereka mempengaruhi cara kita berpikir dan berkomunikasi ₪. Kita harus menghentikannya, bukan menyebarkannya <0xC2><0xBF>." Sial, lagi-lagi kena.

"Menghentikan inovasi? Paimo, Anda terdengar seperti… seperti orang yang terjebak di masa lalu!" seru Bu Retno. "Saya sudah jadwalkan konferensi pers minggu depan! Kita akan umumkan Glerp dan Fnord sebagai kontribusi terbesar Indonesia pada linguistik global abad ini!"

Paimo tahu ia harus bertindak cepat. Ia kembali ke Si Tua Bangka, disket "Proyek Chimera" masih di dalamnya. Ia mempelajari lagi file `READ_ME.PLS` yang kacau itu, mencari petunjuk tentang "urutan perintah paradoks". Ia menemukan sebuah baris tersembunyi di antara kode-kode sampah:

`// Untuk menidurkan Chimera: Jalankan CHIMERA.EXE dengan parameter /paradox:"DELETE C:\*.* /Y"`
`// PERINGATAN: Jangan pernah benar-benar menjalankan perintah DELETE setelahnya! Paradoksnya penting!`

Paimo tercengang. Menjalankan program utama dengan parameter yang menyuruhnya menghapus seluruh isi hard disk? Tapi tidak benar-benar menghapusnya? Ini gila. Tapi mungkin ini satu-satunya cara.

Ia mengambil napas dalam-dalam. Diketiknya perintah itu dengan hati-hati:
`A:\>CHIMERA.EXE /paradox:"DELETE C:\*.* /Y"`

Ia menekan Enter.

Layar menjadi hitam pekat selama beberapa detik. Sunyi senyap. Bahkan kipas pendingin Si Tua Bangka yang biasanya berisik pun tampak berhenti sejenak. Lalu, serangkaian bunyi *beep* aneh terdengar, bukan melodi seram seperti sebelumnya, tapi lebih seperti suara kertakan gigi digital yang diikuti desahan lega.

Teks mulai muncul di layar, kali ini berwarna hijau redup:

`CHIMERA LINGUISTIC ENGINE V.0.1 (BETA)`
`STATUS: PARADOXICAL HIBERNATION INITIATED.`
`GLERP MODULE: STANDBY (SARCASM LEVEL MINIMAL).`
`FNORD MODULE: STANDBY (COGNITIVE DISORIENTATION REDUCED TO MILD APPETITE FOR PICKLES).`
`WARNING: DO NOT ATTEMPT SYSTEM REBOOT WITHOUT PROPER DEACTIVATION SEQUENCE (SEE MANUAL PAGE 789 - NOT INCLUDED).`
`ENGINE HIBERNATING... HAVE A NICE DAY ₪? <0xC2><0xBF>`

Paimo menatap layar, tidak yakin apakah ia berhasil atau justru memperburuk keadaan. Simbol Glerp dan Fnord masih muncul di akhir pesan, tapi kali ini terasa… jinak? Sarkasmenya terasa lebih seperti pertanyaan ragu, dan kebingungannya lebih seperti saran kuliner yang spesifik.

Ia mencoba mengetik `dir`. Simbol ₪ dan <0xC2><0xBF> tidak lagi muncul sebagai nama file. Ia membuka beberapa dokumen yang sebelumnya terkontaminasi. Simbol-simbol itu masih ada, tapi efeknya jauh berkurang. Kalimat sarkastis kini hanya terdengar sedikit masam, dan keinginan makan rujak cingur tergantikan oleh keinginan samar untuk makan acar timun.

"Berhasil?" bisik Paimo pada dirinya sendiri. "Sepertinya… berhasil?"

## Resolusi yang Tidak Terlalu Rapi

Konferensi pers Bu Retno tetap berjalan, namun menjadi antiklimaks yang monumental. Saat ia mencoba mendemonstrasikan kekuatan revolusioner Glerp dan Fnord, efeknya hampir tidak terasa. Pidatonya yang seharusnya penuh sarkasme tersembunyi hanya terdengar sedikit datar, dan audiens yang diharapkan bingung hanya merasa sedikit lapar acar. "Aksara KUSAKORN" menjadi bahan tertawaan di media sosial selama beberapa hari, sebelum akhirnya dilupakan, terkubur di bawah berita tentang kucing selebgram terbaru.

Bu Retno sangat kecewa, tapi Paimo merasa lega luar biasa. Huruf Glerp dan Fnord tidak hilang sepenuhnya. Mereka tetap ada, mengintai di sudut-sudut sistem operasi kuno Si Tua Bangka, sesekali muncul di dokumen Paimo, tapi kini lebih seperti catatan kaki yang aneh daripada gangguan mental. Paimo belajar untuk hidup berdampingan dengan mereka, menganggapnya sebagai keunikan kantornya yang sudah aneh.

Ia bahkan menemukan kegunaan tak terduga untuk mereka. Jika ia ingin menulis email keluhan yang sopan tapi menyiratkan ketidakpuasan mendalam, ia akan menyelipkan satu atau dua Glerp (₪). Jika ia ingin membuat alasan yang membingungkan tapi tidak berbahaya untuk menolak undangan rapat, beberapa Fnord (<0xC2><0xBF>) terbukti efektif.

Pak Udin, di sisi lain, tetap yakin bahwa semua ini adalah konspirasi sambal terasi, dan kini ia sedang bereksperimen dengan menambahkan acar timun ke dalam resepnya, berharap bisa menetralkan efek Fnord.

Paimo Sastrodirjo kembali ke rutinitasnya, mendigitalkan arsip diiringi bunyi ketukan keyboard mekanik dan sesekali bunyi *beep* dari Si Tua Bangka. Komputer itu tampak lebih tenang sekarang, meskipun kadang-kadang, di tengah malam ketika kantor sepi, Paimo bersumpah ia mendengar serangkaian *beep* pelan yang terdengar seperti tawa kecil yang sangat, sangat kering. Dan di layarnya, untuk sesaat, kursor prompt `C:\>` akan berkedip dengan pola yang aneh, seolah mengedipkan sebelah mata. Mungkin Si Tua Bangka tahu lebih banyak daripada yang terlihat. Atau mungkin Paimo hanya perlu tidur lebih banyak ₪ <0xC2><0xBF>.

---
**Illustration:** "A dimly lit, cluttered Indonesian government office cubicle from the 1990s. Center focus is an old, beige CRT monitor displaying green MS-DOS text (`C:\>_`). Two strange, faintly glowing symbols (a stylized S with a bar ₪, and an inverted question mark <0xC2><0xBF>) hover subtly within the text. A middle-aged man (Paimo) with glasses and a batik shirt stares intently at the screen, one hand hovering over a clunky keyboard, a mix of confusion and resignation on his face. A lone, dusty floppy disk labeled 'Proyek Chimera - JANGAN BUKA!' sits precariously on top of the monitor."