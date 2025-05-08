# Piksel Perenang Tanpa Badan

## Bab Satu: Di Mana Spesifikasi Bertemu Absurditas

Sigit Pranoto adalah seorang *Rendering Engineer* di sebuah perusahaan rintisan dengan nama yang optimis secara berlebihan, "Kilau Digital Abadi". Pekerjaannya, secara sederhana, adalah membuat hal-hal yang tidak nyata terlihat senyata mungkin di layar komputer. Ini adalah pekerjaan yang membutuhkan ketelitian tinggi, pemahaman mendalam tentang fisika cahaya, dan kesabaran setingkat biksu Shaolin ketika menghadapi *bug* yang muncul tepat lima menit sebelum tenggat waktu.

Suatu Senin pagi yang cerah, yang ironisnya tidak berpengaruh pada cahaya buatan di kantor bawah tanah mereka, Sigit menerima tugas baru. Proyek ini datang dari Ibu Ratna Puspita Menggala, seorang sosialita yang kekayaannya konon bisa membeli negara kecil, atau setidaknya pulau pribadi yang dilengkapi Wi-Fi berkecepatan tinggi. Permintaannya terdengar cukup standar pada awalnya: sebuah simulasi kolam ikan digital *ultra-realistis* untuk dipajang di layar raksasa di *penthouse*-nya. Kata "ultra-realistis" digarisbawahi tiga kali dalam emailnya, seolah-olah realisme biasa adalah konsep rendahan bagi orang sekelasnya.

Namun, di lampiran spesifikasi teknis, di antara daftar panjang jenis ikan tropis dengan nama Latin yang sulit diucapkan, terselip satu permintaan yang membuat alis Sigit bertaut hingga nyaris menyatu. Item nomor 7: "Satu (1) ekor Ikan Kepala."

"Ikan Kepala?" gumam Sigit pada monitornya. "Itu... bahkan bukan spesies."

Dia memeriksa ulang email, mencari kemungkinan salah ketik atau lelucon aneh dari departemen pemasaran. Tidak ada. Hanya "Ikan Kepala". Tanpa deskripsi lebih lanjut. Hanya dua kata itu, melayang di lautan jargon teknis seperti... yah, seperti kepala ikan tanpa badan di tengah kolam.

Sigit membawa kebingungannya ke hadapan bosnya, Pak Hardiman, seorang pria yang senyumnya tampak di-render dengan *low polygon count*. "Pak, ini spesifikasi dari Ibu Ratna... ada permintaan 'Ikan Kepala'. Maksudnya apa ya, Pak?"

Pak Hardiman menyesap kopinya, yang aromanya mengingatkan Sigit pada ban bekas terbakar. "Ah, Sigit. Ingat motto kita: 'Klien Adalah Raja, Bahkan Jika Rajanya Meminta Naga Berkepala Bebek'." (Motto perusahaan berubah setiap minggu, tergantung suasana hati Pak Hardiman). "Kalau Ibu Ratna minta Ikan Kepala, kita buatkan Ikan Kepala. Jangan banyak tanya, kerjakan saja. *Ultra-realistis*, ingat!"

Sigit kembali ke kubikelnya dengan perasaan campur aduk antara geli dan putus asa. Membuat simulasi ikan biasa saja sudah rumit; bagaimana caranya membuat simulasi *ultra-realistis* dari sesuatu yang definisinya saja sudah tidak realistis?

## Bab Dua: Pergulatan Sengit dengan Vertebra Virtual yang Hilang

Memodelkan Ikan Kepala ternyata adalah mimpi buruk algoritmik. Pertama, bentuknya. Apakah itu kepala ikan mas? Kepala hiu? Kepala ikan buntal yang sedang tidak mengembang? Sigit memutuskan mengambil jalan tengah: kepala ikan kakap merah generik, tapi tanpa badan sama sekali. Hasilnya adalah objek 3D yang melayang canggung di ruang virtual, tampak seperti korban kecelakaan tragis di pabrik pengalengan ikan.

Masalah berikutnya: pergerakan. Bagaimana entitas tanpa sirip ekor, sirip perut, atau bahkan badan untuk melakukan gerakan undulasi bisa berenang? Sigit mencoba menerapkan *physics engine* standar, berharap AI akan menemukan cara. Hasilnya? Ikan Kepala itu hanya berputar-putar di tempat seperti gasing mabuk sebelum akhirnya tenggelam ke dasar kolam virtual dengan kecepatan yang mengkhawatirkan.

Frustrasi, Sigit berkonsultasi dengan K.O.P.I. (Kompilator Optimalisasi Proses Iteratif), AI internal perusahaan yang dirancang untuk membantu para *engineer* tapi lebih sering memberikan jawaban yang benar secara teknis namun sama sekali tidak berguna.

"K.O.P.I.," tik Sigit, "bagaimana cara mensimulasikan pergerakan renang objek akuatik tanpa struktur propulsi posterior atau median?"

Layar berkedip sejenak sebelum K.O.P.I. menjawab dengan suara monoton sintetis: `Analisis: Objek yang dideskripsikan tidak memiliki mekanisme standar untuk menghasilkan daya dorong dalam medium cair. Gaya apung mungkin berlaku, namun vektor pergerakan akan acak dan dipengaruhi arus eksternal. Saran: Tambahkan struktur propulsi. Contoh: Badan dan ekor.`

"Terima kasih, K.O.P.I.," gumam Sigit sinis. "Sangat membantu."

Dia mencoba berbagai pendekatan gila. Algoritma kibasan insang dipercepat hingga seribu kali lipat? Hasilnya Ikan Kepala itu melesat tak terkendali dan menabrak dinding virtual berulang kali. Menggunakan medan gaya psikokinetik imajiner? *Physics engine* langsung *crash*. Mencoba memprogramnya untuk "berenang dengan kekuatan tekad"? Model 3D itu hanya diam, seolah sedang merenungkan makna keberadaannya yang absurd.

Sigit menghabiskan tiga hari berikutnya bereksperimen dengan *shader* yang bisa membengkokkan ruang-waktu lokal di sekitar Ikan Kepala, teknik *ray tracing* yang dimodifikasi untuk mencari "jalur renang paling tidak masuk akal", dan bahkan mencoba mengimplementasikan teori konspirasi internet tentang "frekuensi vibrasi kepala ikan". Komputernya mulai mengeluarkan suara mendengung aneh, dan Sigit curiga pendingin cairannya sudah menyerah dan memutuskan untuk menguap saja.

## Bab Tiga: Debugging Sebuah Eksistensi (atau Ketiadaannya)

Seolah masalah pergerakan belum cukup, Ikan Kepala mulai menunjukkan perilaku yang lebih aneh dari sekadar menolak berenang. Kadang, ia menghilang begitu saja dari kolam, hanya untuk muncul beberapa detik kemudian di dalam model 3D sebuah teko teh antik yang secara tidak sengaja tertinggal di *scene* oleh tim aset. Di lain waktu, hanya sepasang mata ikan digital yang melotot dari balik batu karang virtual, seolah sedang bermain petak umpet yang mengerikan.

"Ini bukan *bug*," kata Sigit pada Wati, rekan kerjanya yang terkenal sinis dan memiliki koleksi mug dengan tulisan-tulisan pesimis seperti "Gravitasi: Menjatuhkanmu Sejak Awal Waktu".

Wati melirik layar Sigit dari balik kubikelnya. "Oh ya? Mungkin dia hanya malu karena tidak punya badan. Aku juga akan bersembunyi di teko teh kalau aku hanya kepala."

Sigit mencoba menjalankan *debugger* paling canggih yang dimiliki perusahaan. Hasilnya adalah ribuan baris kode eror yang tampaknya tidak berhubungan satu sama lain, seolah Ikan Kepala itu secara aktif merusak logika program dari dalam. Ada eror pembagian dengan nol di modul kalkulasi insang (yang seharusnya tidak aktif), *null pointer exception* di bagian tulang belakang (yang tidak ada), dan bahkan peringatan tentang potensi *buffer overflow* di tekstur sisik (yang juga tidak ada).

"Mungkin... mungkin Ikan Kepala ini sadar?" bisik Sigit pada dirinya sendiri, sebelum buru-buru menggelengkan kepala. Terlalu banyak begadang dan kafein jelas tidak baik untuk kewarasannya.

Pak Hardiman mulai menanyakan kemajuan proyek. "Bagaimana Ikan Kepala kita, Sigit? Sudah *ultra-realistis*?"

"Sedang proses, Pak," jawab Sigit, berusaha terdengar meyakinkan. "Kami sedang menyempurnakan... uh... dinamika fluida non-tradisionalnya." Jawaban yang cukup ambigu untuk terdengar canggih tanpa benar-benar berarti apa-apa, keahlian yang penting di dunia startup.

## Bab Empat: Pertemuan Krusial dengan Sang Visioner Kepala Ikan

Hari demo akhirnya tiba. Dengan perut mulas dan kantung mata yang bisa menampung koin receh, Sigit berangkat ke *penthouse* Ibu Ratna. Tempat itu lebih mirip museum seni modern daripada tempat tinggal, lengkap dengan patung-patung abstrak dan layar-layar digital di setiap dinding.

Kolam ikan digital diproyeksikan ke dinding seluas lapangan tenis. Ikan-ikan tropis virtual berenang dengan anggun, terumbu karang bergoyang lembut, efek riak air tampak begitu nyata hingga Sigit hampir ingin mencelupkan kakinya. Lalu, muncullah sang bintang utama: Ikan Kepala.

Ia bergerak dengan cara yang... unik. Tersendat-sendat, kadang maju, kadang mundur sedikit, kadang miring tanpa alasan yang jelas. Gerakannya sama sekali tidak terlihat alami, lebih mirip animasi *stop-motion* yang dibuat oleh anak kecil yang kelebihan gula. Sigit menahan napas, siap menerima semprotan kemarahan dari klien super kayanya.

Namun, Ibu Ratna justru bertepuk tangan dengan gembira. Matanya berbinar. "Luar biasa! Persis! Persis seperti Piko!"

Sigit mengerjap. "Piko?"

"Iya, Piko!" Ibu Ratna menunjuk ke sebuah foto berbingkai emas di meja terdekat. Di dalamnya, seekor ikan mas koki dengan kepala yang luar biasa besar dan badan yang sangat kecil menatap kamera dengan ekspresi datar. "Piko kesayanganku. Dia sudah tiada, tapi cara berenangnya... ah, sangat unik! Selalu terlihat seperti sedang bingung mau ke mana. Persis seperti ini!"

Sebuah bola lampu imajiner meledak di atas kepala Sigit, menyinari sudut-sudut gelap kebingungannya selama berminggu-minggu. *Ultra-realistis* bukan berarti simulasi fisika sempurna. *Ultra-realistis* berarti meniru *keanehan* spesifik dari ikan peliharaan Ibu Ratna yang memang sudah aneh dari sananya! Permintaan "Ikan Kepala" bukanlah metafora atau kesalahan, tapi deskripsi literal dari Piko. Semua kerumitan algoritma, semua teori fisika aneh, semua *bug* misterius... tidak ada gunanya.

## Bab Lima: Epifani Algoritmik dan Kedamaian Piksel

Sigit merasa seperti baru saja menemukan kunci alam semesta, atau setidaknya kunci untuk menyelesaikan proyek aneh ini. Dia meminta izin Ibu Ratna untuk meminjam beberapa video lama Piko. Kembali ke kantor dengan semangat baru, dia menghapus semua kode simulasi renang yang rumit.

Sebagai gantinya, dia dengan telaten membuat serangkaian *keyframe animation* manual, meniru setiap gerakan canggung, setiap putaran bingung, setiap momen diam Piko yang terekam dalam video. Dia bahkan menambahkan sedikit *glitch* acak pada pergerakannya, meniru saat Piko tampak "tersangkut" di sudut akuarium aslinya.

Hasilnya? Sebuah Ikan Kepala digital yang bergerak persis sama tidak logis dan tidak efisiennya dengan Piko asli. Ketika Sigit mengirimkan versi finalnya, Ibu Ratna menelepon sambil menangis terharu. Proyek dinyatakan sukses besar. Bonus dijanjikan (meskipun Sigit curiga jumlahnya hanya cukup untuk membeli obat sakit kepala grosir).

Malam itu, Sigit duduk sendirian di kantor yang remang-remang, menatap layar di mana Ikan Kepala digital berenang dengan absurditasnya yang sempurna. Dia menyadari pelajaran penting: terkadang, puncak kemajuan teknologi bukanlah menciptakan realitas sempurna, tetapi dengan setia mereplikasi ketidaksempurnaan yang mengharukan dari dunia nyata.

Di sudut layar, K.O.P.I. menampilkan pesan terakhir untuk hari itu: `Peringatan: Pergerakan objek 'Ikan_Kepala_Final_v3_Revisi_Benar_Benar_Terakhir' terdeteksi sebagai anomali probabilistik tingkat Omega. Merekomendasikan pemformatan ulang seluruh server untuk mencegah potensi keruntuhan logika komputasional. Apakah Anda ingin melanjutkan? (Y/N)`

Sigit tersenyum masam dan mematikan komputernya. Biarlah logika runtuh. Setidaknya Ikan Kepala itu bahagia, dengan caranya sendiri yang tanpa badan.

---
**Illustration:** "A hyper-realistic 3D rendering of just a large, slightly confused-looking fish head (like a goldfish or carp) swimming awkwardly inside a complex wireframe digital grid representing a computer simulation. Tiny binary code (0s and 1s) seem to be flaking off the fish head like digital dandruff. The overall mood should be sterilely technical yet deeply absurd."