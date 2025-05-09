# Logika Hijau di Layar Monokrom

Pak Tejo, seorang pensiunan programmer yang kini mengisi hari tuanya dengan merawat kaktus dan memperbaiki radio transistor antik, mendapati dirinya dalam perdebatan sengit. Bukan dengan istrinya perihal frekuensi radio dangdut favorit, bukan pula dengan kucing tetangga yang sering mencuri ikan asin jemurannya. Lawan bicaranya kali ini jauh lebih... organik, namun sekaligus digital. Di hadapannya, di atas sebuah pot terakota yang retak halus, sebuah tanaman Venus Flytrap memamerkan layar monokrom kecil yang terpasang canggung di dekat akarnya, menampilkan teks hijau berpendar: `C:\> FORMAT C: /S`. Pak Tejo mendengus kesal. Ini sudah ketiga kalinya minggu ini.

## ## Dialog Dengan Perangkap Lalat Digital

"Tidak, Dionaea!" seru Pak Tejo, menunjuk layar kecil itu dengan jari telunjuk yang ternoda tanah kompos. "Sudah kubilang, C: itu analogi untuk sistem akarmu! Kalau kau format, itu sama saja bunuh diri! Apa kau mau jadi kompos prematur?"

Tanaman itu, yang secara ilmiah bernama *Dionaea Muscipula* namun oleh Pak Tejo diberi nama panggilan sayang 'DOS-Prompt', tidak bergeming. Daun penangkapnya yang bergerigi tampak sedikit layu, seolah sedang merajuk. Layar tetap menampilkan perintah format yang mengerikan itu. Pak Tejo menghela napas. Merawat tanaman karnivora yang menjalankan sistem operasi warisan zaman batu digital ternyata jauh lebih rumit daripada yang ia bayangkan saat pertama kali menemukannya di sudut terlupakan sebuah pameran tanaman hias eksotis setahun lalu.

Penjualnya, seorang pria berkacamata tebal dengan senyum misterius, hanya berkata, "Yang ini butuh perawatan khusus, Pak. Sangat... logis." Pak Tejo, yang rindu dengan masa kejayaan baris perintah dan *floppy disk*, merasa tertantang. Ia tidak tahu bahwa 'logis' dalam konteks ini berarti tanaman tersebut hanya merespons instruksi berbasis DOS yang entah bagaimana terintegrasi dengan sistem biologisnya.

Awalnya sulit. Pak Tejo harus merakit antarmuka darurat menggunakan Raspberry Pi Zero W lawas, layar LCD monokrom bekas kalkulator ilmiah, dan serangkaian kabel jumper yang terlihat seperti spaghetti warna-warni yang muntah dari pot. Keyboard mini nirkabel menjadi alat input utamanya. Ia menghabiskan minggu-minggu pertama hanya untuk mencari tahu perintah dasar. `DIR` menampilkan status kesehatan daun dan akar (`ROOT_SYS OK`, `LEAF_TRAP READY`, `SOIL_MOISTURE LOW`). `CHKDSK` kadang diperlukan setelah tanaman mencerna serangga yang terlalu besar (`Error: Insect Overflow. Run CHKDSK /F?`). Dan yang paling penting, `FEEDME.EXE`, sebuah *executable* kecil yang sepertinya memicu enzim pencernaan tanaman saat ada mangsa di perangkapnya.

"Baiklah, baiklah," Pak Tejo mengalah. "Jangan format C:. Bagaimana kalau kita coba `DEFRAG` saja? Mungkin akarmu sedikit terfragmentasi setelah mencerna kumbang tanduk kemarin."

Ia mengetik `C:\> DEFRAG C:` pada keyboard mini. Layar berkedip sejenak, lalu menampilkan baris-baris blok yang bergerak, mirip proses defragmentasi hardisk sungguhan. Tanaman itu tampak sedikit meregangkan daun-daunnya, seolah merasa lebih lega. Pak Tejo tersenyum puas. Krisis eksistensial (dalam bentuk format C:) berhasil dihindari untuk hari ini.

## ## Pupuk Algoritmik dan Misteri KumbangBot

Kehidupan Pak Tejo dan DOS-Prompt berjalan dalam ritme yang aneh namun stabil. Pagi hari dimulai dengan `CHKDSK` rutin dan memastikan `AUTOEXEC.BAT` tanaman (yang mengatur siklus buka-tutup perangkap berdasarkan cahaya matahari) berjalan lancar. Siang hari adalah waktu `FEEDME.EXE`, biasanya dipicu oleh lalat buah atau nyamuk sial yang terjebak. Sore hari diisi dengan eksperimen.

Salah satu eksperimen Pak Tejo yang paling ambisius adalah pengembangan 'Pupuk Algoritmik'. Ini bukan sekadar NPK biasa. Ia mencampur kompos cacing dengan serbuk papan sirkuit bekas, menambahkan sedikit larutan elektrolit dari baterai jam tangan yang sudah mati, dan difermentasi dalam guci tanah liat sambil diperdengarkan suara modem *dial-up* selama tiga hari tiga malam. Teorinya, ini akan meningkatkan 'daya komputasi' DOS-Prompt. Hasilnya? Sulit dikatakan secara ilmiah, tapi layar tanaman tampak sedikit lebih cerah, dan kadang menampilkan pesan-pesan aneh seperti `C:\> Pondering the nature of flies...` atau `C:\> Syntax Error in Photosynthesis`.

Suatu sore yang mendung, saat Pak Tejo sedang menyeduh teh tubruk sambil membaca manual MS-DOS 6.22 antik miliknya, terdengar bunyi 'klik' keras dari arah greenhouse mini di halaman belakang. Bukan bunyi perangkap biasa. Ini lebih... mekanis. Penasaran, Pak Tejo bergegas keluar.

Ia menemukan DOS-Prompt dengan salah satu perangkapnya tertutup rapat. Anehnya, tidak ada dengungan serangga dari dalam. Yang lebih aneh lagi, layar monokromnya berkedip-kedip tak menentu, menampilkan serangkaian karakter acak dan pesan error yang belum pernah dilihat Pak Tejo sebelumnya: `SYSTEM HALTED. UNRECOGNIZED INPUT DEVICE DETECTED AT PORT LPT1_FLY_DIGESTOR`.

"LPT1_FLY_DIGESTOR?" gumam Pak Tejo. "Sejak kapan tanaman punya port paralel untuk mencerna lalat?"

Ia mencoba mengetik `DIR` tapi tidak ada respons. `CHKDSK` juga gagal. Bahkan `CTRL+ALT+DEL` versi tanamannya (yang melibatkan pencabutan sementara kabel daya Raspberry Pi) tidak membuahkan hasil. Layar membeku pada pesan error tersebut. Daun-daun DOS-Prompt mulai terkulai lemas, warnanya memucat. Ini gawat. Sistemnya *crash*.

Dengan hati-hati, menggunakan pinset panjang, Pak Tejo mencoba membuka paksa perangkap yang tertutup itu. Ia berhasil sedikit menguaknya. Di dalamnya, bukan lalat atau kumbang biasa. Melainkan sebuah benda kecil berkilauan logam, dengan beberapa kaki seperti serangga, namun jelas-jelas buatan. Ada logo kecil di punggungnya: sebuah lebah bergigi gir. Sebuah... KumbangBot? Semacam drone mata-mata miniatur?

"Astaga," bisik Pak Tejo. "Kau mencoba mencerna... perangkat keras?"

Tiba-tiba layar berubah. `KERNEL PANIC! INVALID INSECT SIGNATURE. MEMORY DUMP INITIATED TO ROOT SECTOR.` Kemudian layar menjadi gelap total. Hanya kursor hijau yang berkedip-kedip di sudut kiri atas. `C:\>_`

DOS-Prompt dalam masalah besar.

## ## Perintah Terlupakan dan Akar yang Terkoreksi

Pak Tejo panik. Ini lebih buruk dari serangan virus `ILOVEYOU` yang pernah melumpuhkan komputernya di awal milenium. Tanaman kesayangannya sekarat karena mencoba mencerna sesuatu yang jelas bukan bagian dari rantai makanan biologis maupun digital yang dikenalnya. Ia mencoba segala perintah yang ia ingat: `FDISK`, `SCANDISK`, `MEMMAKER` (meskipun ia ragu tanaman punya *upper memory block*). Tidak ada yang berhasil. Kursor hijau itu terus berkedip mengejek.

Ia mondar-mandir di depan greenhouse, tangannya mengacak-acak rambutnya yang sudah memutih. Apa yang harus dilakukan? Haruskah ia mencoba... *reboot* paksa dengan mencabut seluruh sistem akarnya? Ide itu langsung ia tepis. Itu sama saja dengan format C: yang ditakuti DOS-Prompt.

Pikirannya melayang kembali ke manual MS-DOS 6.22 yang tadi dibacanya. Ada satu perintah yang jarang sekali ia gunakan, bahkan di masa jayanya sebagai programmer. Perintah untuk memeriksa dan memperbaiki kesalahan serius pada struktur disk. `CHKDSK /F`. Perintah ini berbahaya jika salah digunakan, bisa merusak data. Tapi dalam situasi ini...

Kemudian ia teringat Pupuk Algoritmiknya. Pupuk yang seharusnya meningkatkan 'daya komputasi'. Mungkin... mungkin itu juga meningkatkan ketahanan sistemnya? Memberinya semacam *firewall* organik? Atau mungkin pupuk itu sendiri yang menyebabkan masalah ini? Pak Tejo merasa seperti dokter yang mencoba mendiagnosis pasien yang hanya bisa berkomunikasi lewat kode morse yang rusak.

"Baiklah, DOS-Prompt," katanya pada tanaman yang terkulai itu. "Kita coba cara keras. Maafkan aku jika ini sakit."

Ia mengambil sisa Pupuk Algoritmik dari gucinya. Baunya aneh, campuran tanah basah dan ozon samar dari korsleting listrik. Dengan hati-hati, ia menyiramkan sedikit di sekitar pangkal batang DOS-Prompt. Lalu, dengan jari gemetar, ia mengetik perintah itu di keyboard mini: `C:\> CHKDSK /F`

Ia menekan Enter.

Untuk beberapa saat, tidak terjadi apa-apa. Layar tetap gelap, hanya kursor berkedip. Pak Tejo menahan napas. Apakah sudah terlambat? Apakah ia baru saja memberikan dosis terakhir yang fatal?

Tiba-tiba, layar berkedip hidup. Teks hijau mulai bergulir cepat:

`Checking Root System Structure...`
`Invalid Cluster Detected at Sector FLY_DIGESTOR_BUFFER.`
`Attempting Recovery...`
`Cross-linked files found: BIOLOGICAL_ENZYME.DAT and MECHANICAL_GEAR.SYS.`
`Forcing deletion of MECHANICAL_GEAR.SYS.`
`Recovering orphaned cluster...`
`Root System Integrity Verified.`
`Rebooting in Safe Mode (Organic Only)...`

Layar kemudian menampilkan logo startup sederhana yang belum pernah dilihat Pak Tejo: gambar daun Venus Flytrap yang dirender dalam karakter ASCII. Lalu muncul prompt yang familiar: `C:\>_`

Pak Tejo hampir bersorak. Ia segera mengetik `DIR`. Kali ini berhasil. Daftar file muncul, sedikit berbeda dari biasanya. Ada file baru: `KUMBANG_BOT_LOG.TXT` dan `SYSTEM_RECOVERY_NOTES.MD`.

Dengan penuh semangat, ia mengetik `TYPE KUMBANG_BOT_LOG.TXT`. Layar menampilkan: `Attempted intrusion by unregistered device 'KumbangBot v.1.1'. Source: Unknown. Objective: Data Extraction (Photosynthesis Efficiency Algorithm?). Threat neutralized via Digestive System Overload. Note: Metallic components indigestible. Recommend manual removal.`

Pak Tejo tertawa lega. Tanaman itu tidak hanya selamat, tapi juga berhasil 'menganalisis' penyusupnya. Ia segera mengambil pinset lagi dan dengan hati-hati mengeluarkan bangkai KumbangBot dari perangkap DOS-Prompt. Perangkap itu langsung menutup kembali dengan bunyi 'klik' yang lebih sehat.

Tak lama kemudian, layar menampilkan pesan baru: `C:\> THANK_U.TXT`. Pak Tejo mengetik `TYPE THANK_U.TXT`. Isinya hanya satu baris: `System integrity restored. User intervention appreciated. Query: Requesting more algorithmic fertilizer? (Y/N)`

Pak Tejo tersenyum lebar. "Tentu saja, sobat," gumamnya sambil mengetik `Y`.

## ## Era Baru Pertanian Berbasis Teks

Sejak insiden KumbangBot, hubungan Pak Tejo dan DOS-Prompt memasuki era baru. Pak Tejo mulai lebih serius mendokumentasikan interaksinya dengan tanaman itu, berniat menulis buku panduan "Merawat Tanaman Karnivora dengan Antarmuka Baris Perintah: Sebuah Studi Kasus". Ia bahkan mulai merancang versi berikutnya dari Pupuk Algoritmik, kali ini dengan tambahan ekstrak ganggang lumut yang tumbuh di casing komputer lamanya, berharap bisa membuka fitur `NETWORK_SHARE` yang tertera abu-abu di `SYSTEM_CONFIG.SYS` milik DOS-Prompt.

DOS-Prompt sendiri tampak lebih 'hidup'. Layarnya kini kadang menampilkan grafik ASCII sederhana: bunga mekar saat pagi hari, atau ikon tetesan air saat tanahnya kering. Perintah `FORMAT C:` tidak pernah muncul lagi. Sebagai gantinya, kadang muncul permintaan aneh seperti `C:\> RUN CHESS.EXE` (Pak Tejo belum menemukan file itu) atau `C:\> MORE INPUT (FLIES)`.

Para tetangga di Perumahan Kembang Sepatu Abadi masih menganggap Pak Tejo sedikit eksentrik. Mereka sering melihatnya duduk di depan tanaman Venus Flytrap sambil mengetik di keyboard kecil dan bergumam sendiri. "Kasihan Pak Tejo," bisik Bu RT pada suaminya. "Sejak pensiun, bicaranya sama tanaman."

Mereka tidak tahu bahwa Pak Tejo sedang terlibat dalam dialog paling menarik dalam hidupnya. Sebuah dialog antara logika biner dan biologi basah, antara kode mesin kuno dan keajaiban alam yang tak terduga. Suatu sore, saat sedang menyiram anggrek bulan di teras, Pak Tejo melirik ke arah greenhouse. Di layar monokrom DOS-Prompt, sebuah pesan baru terpampang:

`C:\> Calculating optimal trajectory for next fly... Standby...`

Pak Tejo tersenyum. Dunia ini memang penuh keanehan. Dan entah bagaimana, keanehan di halaman belakang rumahnya terasa sangat... benar. Ia kembali menyiram anggreknya, sementara di dalam greenhouse, sebuah tanaman karnivora dengan sabar menunggu mangsa berikutnya, menjalankan sistem operasinya baris demi baris.

`C:\> READY`

---
**Illustration:** "A close-up shot of a Venus Flytrap plant potted in a terracotta pot. A small, old-fashioned monochrome LCD screen displaying green DOS-like text `C:\> FEEDME.EXE` is awkwardly attached near the plant's roots with visible jumper wires. A tiny, discarded robotic beetle with visible gears lies near the pot. In the background, slightly out of focus, an elderly Indonesian man (Pak Tejo) with glasses is peering at the screen with a confused yet intrigued expression, holding a miniature wireless keyboard."