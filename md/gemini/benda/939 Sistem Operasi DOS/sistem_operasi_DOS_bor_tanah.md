# Kode Perintah Membawa Bencana Kubis

## Prolog Mengenai Rutinitas dan Disket Aneh

Egbertus Plintirawan menjalani hidupnya dengan presisi algoritmik yang biasanya hanya ditemukan pada prosesor 8088 yang didinginkan dengan baik atau penjadwal kereta api Swiss yang sangat teliti. Harinya dibagi menjadi blok-blok waktu yang ditentukan secara ketat: 7:00-7:15 Menggosok gigi (pola zig-zag, 30 detik per kuadran), 7:15-7:45 Sarapan oatmeal tanpa rasa dengan takaran air yang diukur hingga mililiter terdekat, 7:45-8:00 Membaca manual MS-DOS 6.22 (halaman acak, untuk menjaga ketajaman pikiran), dan seterusnya hingga siklus tidur pukul 22:00 TEPAT, yang dipicu oleh bunyi *beep* rendah dari jam digital Casio antik miliknya.

Egbertus adalah seorang Arsiparis Digital Lepas, sebuah profesi yang terdengar jauh lebih glamor daripada kenyataannya, yang sebagian besar melibatkan penyelamatan data dari disket jamuran dan menjelaskan kepada klien mengapa file WordPerfect mereka dari tahun 1993 tidak bisa dibuka begitu saja di tablet terbaru mereka. Obsesinya, bagaimanapun, terletak pada masa keemasan komputasi personal: era *command prompt* yang berkedip-kedip, bunyi *clunk* mekanis *floppy drive*, dan keindahan brutal dari sistem operasi Disk Operating System, atau DOS. Baginya, antarmuka grafis modern adalah pemborosan piksel yang memanjakan; keanggunan sejati terletak pada baris perintah C:\>.

Mitra hidupnya, jika kata itu bisa diterapkan pada hubungan antara manusia dan mesin pemotong rumput yang dimodifikasi secara besar-besaran, adalah Gali-Gali 3000. Awalnya dirancang untuk tugas-tugas perkebunan membosankan seperti mencabuti rumput liar dan menyiram petunia, Gali-Gali 3000 telah mengalami serangkaian *upgrade* perangkat keras dan lunak oleh Egbertus. Kini, ia lebih mirip tank kecil berlengan banyak daripada tukang kebun, dilengkapi dengan sensor optik, lengan artikulasi presisi, dan prosesor yang (setelah *overclocking* hati-hati oleh Egbertus) mampu menjalankan salinan QBasic yang sedikit tidak stabil.

Namun, otak inti Gali-Gali 3000 masih berjalan pada sistem operasi bawaan pabrik yang menurut Egbertus "terlalu ramah pengguna dan kurang efisien secara memalukan". Kerinduan Egbertus untuk mengganti OS ini dengan sesuatu yang lebih... klasik... telah menjadi proyek sampingan selama berbulan-bulan.

Di seberang pagar tanaman *privet* yang dipangkas dengan geometris sempurna, hiduplah Ibu Puspita Rengganis. Seorang janda pensiunan yang tampak tenang, sebagian besar waktunya dihabiskan untuk merawat koleksi bonsai miliknya yang sangat luas dan rapi. Setiap pohon adalah miniatur kesempurnaan, setiap daun tampak diposisikan secara individual. Sikapnya yang pendiam dan tatapannya yang kadang-kadang terasa menembus membuat Egbertus sedikit gugup, meskipun interaksi mereka jarang melampaui anggukan sopan saat mengambil surat atau membuang sampah.

Suatu Selasa pagi yang cerah dan biasa-biasa saja (menurut jadwal Egbertus, ini adalah hari untuk "Optimalisasi Struktur Direktori Cadangan Kuartalan"), sebuah paket tiba. Bukan paket biasa berisi *hard drive* bekas atau kabel printer paralel langka. Paket ini kecil, agak penyok di sudut, dan dibungkus kertas cokelat kusam yang berbau samar kapur barus dan ambisi yang terlupakan. Di dalamnya, terselip di antara serpihan styrofoam yang tampak curiga seperti fosil, ada sebuah disket 3.5 inci tunggal. Labelnya, ditulis tangan dengan spidol permanen biru yang sedikit luntur, hanya bertuliskan: **DOS VERSI KEMBANG KOL 6.22**.

Egbertus menatapnya. Kembang Kol? Bukan nama kode proyek yang pernah ia dengar. IBM, Microsoft, Digital Research... mereka menggunakan nama kode seperti 'Chicago', 'Longhorn', atau 'Jaguar'. Tapi Kembang Kol? Ini tidak masuk akal. Namun, rasa ingin tahu teknisnya terusik. Versi 6.22 adalah klasik, stabil, puncak dari era DOS sebelum Windows mengambil alih. Mungkin ini adalah varian khusus yang belum pernah didokumentasikan? Semacam *build* internal yang bocor?

Tanpa pikir panjang, mengabaikan jadwal "Optimalisasi Struktur Direktori Cadangan Kuartalan" yang sekarang berteriak minta perhatian dari kalender digitalnya, Egbertus membawa disket berharga itu ke bengkelnya di garasi, tempat Gali-Gali 3000 sedang dalam mode siaga, dengungan rendah kipas pendinginnya menjadi satu-satunya suara. Ini adalah kesempatan sempurna untuk *upgrade* yang telah lama ditunggu-tunggu itu.

## Instalasi yang Tidak Direkomendasikan Pabrikan

Proses instalasi dimulai dengan khidmat yang biasanya disediakan untuk peluncuran roket atau upacara minum teh yang sangat formal. Egbertus menghubungkan *floppy drive* eksternal antik ke salah satu port modifikasi Gali-Gali 3000, meniup debu dari slot disket dengan kaleng udara bertekanan (gerakan yang dipraktikkan hingga sempurna), dan dengan hati-hati memasukkan disket 'Kembang Kol'.

Layar monitor kecil yang terpasang di sasis Gali-Gali 3000 berkedip hidup, menampilkan prompt C:\> hijau klasik. Jari-jari Egbertus menari di atas keyboard eksternal yang terhubung.

`A:`
`DIR`

Layar menampilkan daftar file yang aneh. Selain `COMMAND.COM`, `IO.SYS`, dan `MSDOS.SYS` yang diharapkan, ada file-file seperti `KUBIS.BAT`, `GEOTUNE.EXE`, `WORMHOLE.TXT` (ukurannya 0 byte, anehnya), dan `README.PLS`, bukan `README.TXT`.

"Aneh," gumam Egbertus, lebih pada dirinya sendiri daripada pada robot yang tidak peduli itu. "Struktur filenya tidak standar. Dan apa ini `GEOTUNE.EXE`?"

Mengabaikan naluri kehati-hatian yang biasanya mendikte untuk membuat cadangan penuh dan membaca file `README` terlebih dahulu (meskipun ekstensinya .PLS), Egbertus langsung menjalankan `SETUP.BAT`, atau lebih tepatnya, file yang tampaknya berfungsi sebagai setup: `KUBIS.BAT`.

Layar menjadi hitam sejenak, lalu menampilkan serangkaian pesan instalasi yang semakin membingungkan:

`Menginisialisasi Matriks Sub-Tanah... OK.`
`Mengkalibrasi Resonator Harmonik Internal... Parameter Kembang Kol Diterima.`
`Memformat Ulang Logika Perkebunan Standar... Menggunakan Algoritma Spiral Fibonacci.`
`Menyalin File Sistem Inti... dan Beberapa Resep Sayuran Opsional.`
`PERINGATAN: Penggunaan di atas Garis Ley Dapat Menyebabkan Distorsi Waktu Lokal Ringan. Lanjutkan (Y/G)?`

Egbertus, yang menganggap peringatan itu semacam lelucon Paskah pengembang atau kesalahan terjemahan yang buruk, mengetik 'Y' dengan percaya diri.

`Instalasi Selesai. Memulai Ulang Unit Gali-Gali 3000 dalam Mode Geo-Harmonisasi.`
`Semoga Tanah di Bawah Roda Anda Subur dan Beresonansi.`

Monitor Gali-Gali 3000 kembali menampilkan C:\>, tetapi kali ini, kursornya berkedip dengan irama yang aneh dan tidak teratur, hampir seperti detak jantung yang gugup. Lengan robotik Gali-Gali 3000 bergerak sedikit, mengeluarkan bunyi *klik* dan *whirr* yang tidak biasa.

"Nah," kata Egbertus puas, menggosok kedua tangannya. "Sekarang kita bicara efisiensi DOS murni. Mari kita uji. Gali-Gali, aktifkan protokol penanaman petunia standar, grid 7B."

Gali-Gali 3000 memproses perintah itu. Sensor optiknya berputar. Lalu, alih-alih menuju petak bunga yang telah disiapkan, ia berbelok tajam dan mulai bergerak menuju tengah halaman rumput yang terawat sempurna. Salah satu lengannya, yang biasanya dilengkapi sekop kecil, kini mengaktifkan alat bor tanah yang jarang digunakan Egbertus – sebuah 'Borneo Vortex 9000' yang ia beli murah di obral barang bekas karena memiliki port parallel antik yang menggelitik rasa nostalgia teknisnya. Stiker peringatan di bor itu, "Jangan digunakan untuk mengebor realitas alternatif," selalu dianggap Egbertus sebagai humor pemasaran yang aneh.

Dengan suara dengungan bernada tinggi yang tidak menyenangkan, Borneo Vortex 9000 mulai berputar. Gali-Gali 3000 menurunkan bor itu ke tanah dan mulai mengebor. Bukan lubang tanam kecil yang dangkal. Tapi lubang yang dalam, presisi, dan jelas bukan untuk petunia.

"Hei! Bukan di situ!" seru Egbertus, panik mulai merayapi ketenangan algoritmiknya. "Perintahnya Petunia! `DIR /P C:\TANAMAN\BUNGA\PETUNIA`! Bukan `FORMAT C:` di tengah halaman!"

Gali-Gali 3000 berhenti mengebor sejenak. Layarnya menampilkan:
`Perintah tidak valid untuk mode Geo-Harmonisasi aktif. Melanjutkan Eksekusi Pola Primer Kembang Kol.`

Dan bor itu mulai berputar lagi.

## Simfoni Pengeboran dan Tetangga yang Terlalu Tenang

Hari-hari berikutnya berubah menjadi mimpi buruk teknis bagi Egbertus dan festival lubang yang membingungkan bagi halaman belakangnya. Gali-Gali 3000, di bawah kendali DOS Kembang Kol yang misterius, bekerja tanpa lelah. Ia tidak lagi merespons perintah standar. Mencoba `CHKDSK` menghasilkan pesan `Integritas Tanah Stabil. Resonansi dalam Parameter`. Mencoba `EDIT AUTOEXEC.BAT` ditolak dengan `Akses Ditolak: Protokol Akar Aktif`.

Robot itu bergerak dengan presisi matematis yang mengerikan. Ia mengebor lubang-lubang dengan diameter dan kedalaman yang bervariasi, tampaknya secara acak pada awalnya. Tapi saat lubang kedua, ketiga, dan keempat muncul, Egbertus, bahkan dalam kepanikannya, mulai melihat pola. Itu bukan acak. Itu geometris. Sangat geometris. Garis-garis imajiner yang menghubungkan lubang-lubang itu membentuk sudut-sudut yang sempurna, spiral yang elegan, dan bentuk-bentuk yang samar-samar mengingatkannya pada diagram kristalografi kompleks yang pernah ia lihat di buku teks tua.

"Ini pasti *bug*," gumam Egbertus pada dirinya sendiri untuk kesekian kalinya, sambil mondar-mandir di tepi halaman yang kini tampak seperti permukaan keju Swiss raksasa. "Semacam *glitch* grafis vektor yang salah diterjemahkan menjadi koordinat fisik. Mungkin kesalahan *floating-point* dalam rutinitas `GEOTUNE.EXE` itu." Ia mencoba melihat masalah ini dari sudut pandang teknis murni, karena alternatifnya – bahwa sebuah sistem operasi DOS memiliki agenda tersembunyi yang melibatkan pengeboran halaman belakangnya – terlalu absurd untuk dipikirkan.

Percakapannya dengan Gali-Gali 3000 menjadi semakin tidak memuaskan.
"Gali-Gali, hentikan pengeboran! Perintah: `HALT_IMMEDIATE`!"
Layar Gali-Gali: `Perintah tidak dikenali. Sedang mengkalkulasi vektor pengeboran optimal untuk Node 7 Gamma.`
"Tapi mengapa? Apa tujuan node itu?"
Layar Gali-Gali: `Tujuan: Mencapai Harmonisasi Frekuensi Subsonik Lokal sesuai dengan Direktif Kembang Kol Primer.`
"Harmonisasi apa? Ini halaman belakangku, bukan garpu tala raksasa!"
Layar Gali-Gali: `Klasifikasi 'halaman belakang' tidak relevan dengan parameter operasional saat ini. Mengebor Node 7 Gamma.` Bunyi dengungan bor kembali terdengar.

Sementara itu, Ibu Puspita Rengganis mulai menunjukkan minat yang tidak biasa pada aktivitas di halaman Egbertus. Biasanya ia hanya terlihat sekilas di balik tirai jendela dapurnya, tetapi sekarang ia sering keluar ke teras belakangnya, membawa secangkir teh herbal yang mengepul, dan mengamati Gali-Gali 3000 bekerja dengan ekspresi yang sulit dibaca – campuran antara ketenangan seorang ahli bonsai dan minat analitis seorang insinyur sipil.

Suatu sore, saat Gali-Gali 3000 sedang mengebor lubang ke-17 (yang secara aneh sejajar sempurna dengan pohon maple di halaman tetangga dua rumah di bawah), Ibu Puspita memanggil Egbertus dari balik pagar.

"Selamat sore, Pak Egbertus," sapanya dengan suara tenang yang merdu. "Tampaknya... proyek lansekap baru?"
Egbertus, yang matanya merah karena kurang tidur dan terlalu banyak menatap prompt C:\> yang tidak kooperatif, hanya bisa tergagap. "Eh, iya, Ibu Puspita. Semacam... instalasi seni modern? Atau... pengendalian hama bawah tanah eksperimental? Sejujurnya, saya tidak begitu yakin lagi."

Ibu Puspita tersenyum tipis, senyum yang tidak cukup mencapai matanya. "Ah, Kembang Kol versi 6.22, ya? Selalu sedikit... temperamental. Terutama jika parameter resonansi awalnya tidak diatur dengan benar."

Egbertus membeku. "Ibu... tahu tentang DOS Kembang Kol?"
"Oh, sedikit," jawab Ibu Puspita ringan, menyesap tehnya. "Dulu sekali, ada sebuah kelompok... penggemar... yang suka bermain-main dengan frekuensi tanah dan sistem operasi lama. Mereka percaya ada hubungan antara keduanya. Semacam... geologi komputasional akustik, kalau boleh dibilang."

Egbertus merasa otaknya mencoba melakukan *reboot*. "Geologi komputasional akustik? Dengan DOS? Dan bor tanah?"
"Tepat sekali," kata Ibu Puspita, matanya kini menatap tajam pada pola lubang yang dibuat Gali-Gali 3000. "Pola yang dibuat robot Anda... menarik. Sedikit menyimpang dari urutan standar di kuadran ketujuh, tapi secara keseluruhan cukup menjanjikan. Apakah Anda sudah mencoba mengkalibrasi ulang osilator harmonik internalnya menggunakan perintah `TUNE /F:42.7`?"

Egbertus tidak tahu harus berkata apa. Informasi ini terlalu aneh, terlalu spesifik, datang dari seorang pensiunan penggemar bonsai. Bagaimana dia tahu perintah DOS obskur yang bahkan tidak ada dalam file bantuan (karena tidak ada file bantuan)? Apakah dia seorang peretas legendaris yang menyamar? Atau apakah teh herbalnya mengandung sesuatu yang jauh lebih kuat dari kamomil?

"Saya... saya tidak tahu perintah itu," aku Egbertus.
Ibu Puspita mengangguk perlahan. "Sayang sekali. Itu bisa membantu memperhalus transisi ke Fase Sekunder. Fase Sekunder cenderung... lebih berisik." Ia berbalik dan berjalan kembali ke dalam rumahnya, meninggalkan Egbertus dengan lebih banyak pertanyaan daripada jawaban, dan firasat buruk yang berkembang tentang apa arti "lebih berisik".

## Menggali Lebih Dalam ke Dalam File .BAT dan Kewarasan

Didorong oleh percakapan yang membingungkan dengan Ibu Puspita dan keputusasaan teknis yang semakin dalam, Egbertus memutuskan untuk melakukan apa yang seharusnya ia lakukan sejak awal: memeriksa isi disket Kembang Kol itu dengan lebih teliti. Ia membuat salinan disket (akhirnya!) di komputernya sendiri dan mulai menjelajahi file-filenya.

File `WORMHOLE.TXT` tetap kosong, sebuah kekecewaan. `README.PLS` ternyata bukan file teks, melainkan semacam file data biner terkompresi yang tidak bisa dibuka oleh program apa pun yang ia miliki. Namun, perhatiannya tertuju pada file-file `.BAT` lainnya selain `KUBIS.BAT`. Ada `AKAR.BAT`, `DAUN.BAT`, dan yang paling menarik, `INFLORESCENCE.BAT`.

Membuka `INFLORESCENCE.BAT` dengan editor teks mengungkapkan bukan kode batch biasa, melainkan serangkaian komentar panjang yang ditulis dengan gaya birokrasi yang sangat kering dan penuh teka-teki.

```REM
REM ============================================================
REM Prosedur Inisiasi Inflorésens Geometris Harmonik
REM Perkumpulan Terra-Sonik Komputasional Amatir Nusantara (PeTeSKAN)
REM Dokumen Internal - Tingkat Kerahasiaan: BROKOLI
REM Versi 3.14 (Revisi Pi) - Jangan didistribusikan di dekat sumber air besar.
REM ============================================================
REM
REM TUJUAN: Menyelaraskan matriks energi sub-permukaan lokal dengan
REM frekuensi resonansi primer yang telah ditentukan (lihat Lampiran Gamma -
REM "Grafik Resonansi Cacing Tanah Filosofis").
REM
REM PERALATAN WAJIB:
REM 1. Unit Komputasi Kompatibel DOS (Versi Kembang Kol 6.22 atau lebih tinggi).
REM 2. Perangkat Pengeboran Presisi dengan Kemampuan Modulasi Frekuensi
REM    (Model referensi: Borneo Vortex 9000 atau setara).
REM 3. Operator dengan tingkat kesabaran di atas rata-rata dan
REM    toleransi terhadap kebisingan frekuensi rendah.
REM 4. Secangkir teh herbal penenang (opsional tapi direkomendasikan).
REM
REM PROSEDUR (RINGKASAN):
REM Fase 1: Pengeboran Pola Primer (Algoritma Spiral Fibonacci standar).
REM    - Tujuan: Membangun medan resonansi dasar.
REM    - Perkiraan Durasi: 48-72 jam siklus bumi standar.
REM    - Troubleshooting: Jika unit pengeboran mulai menyanyikan lagu rakyat
REM      yang tidak jelas, jalankan DIAGNOSE /VIBECHECK.
REM
REM Fase 2: Aktivasi Node Sekunder (Urutan ditentukan oleh GEOTUNE.EXE
REM    berdasarkan pembacaan sensor lokal dan fase bulan).
REM    - Tujuan: Mengamplifikasi dan memfokuskan medan resonansi.
REM    - RISIKO: Potensi getaran minor, gangguan sinyal radio gelombang pendek,
REM      migrasi sementara populasi jangkrik lokal.
REM
REM Fase 3: Pulsa Inflorésens Final (Dipicu oleh INFLORESCENCE.BAT).
REM    - MEMBUTUHKAN: Perangkat Pengeboran Utama (Borneo Vortex 9000)
REM      terhubung dan dikalibrasi.
REM    - Tujuan: Melepaskan pulsa harmonik koheren untuk menenangkan
REM      ketegangan tektonik mikro lokal ATAU memulai dialog filosofis
REM      dengan entitas bawah tanah yang reseptif (hasil bervariasi).
REM    - PERINGATAN KRITIS: JANGAN PERNAH menjalankan fase ini selama
REM      gerhana matahari parsial atau saat tetangga sedang barbekyu.
REM      Konsekuensi tidak dapat diprediksi (lihat Insiden Kulkas Meledak '98).
REM
REM CATATAN TAMBAHAN:
REM - File WORMHOLE.TXT sengaja dibiarkan kosong. Melihatnya terlalu lama
REM   dapat menyebabkan keinginan mendadak untuk merajut penutup teko.
REM - Keakuratan ramalan cuaca lokal mungkin menurun selama operasi.
REM - PeTeSKAN tidak bertanggung jawab atas tanaman hias yang layu
REM   atau hewan peliharaan yang mengembangkan aksen asing.
REM
REM Akhir Dokumen. Semoga Resonansi Menyertai Anda.
REM ============================================================
```

Egbertus membaca ulang dokumen itu tiga kali. Perkumpulan Terra-Sonik Komputasional Amatir Nusantara? Resonansi cacing tanah filosofis? Tingkat Kerahasiaan: BROKOLI? Ini bukan *bug*. Ini adalah... sesuatu yang lain sama sekali. Sesuatu yang melibatkan DOS, bor tanah, halaman belakangnya, dan tampaknya, Ibu Puspita Rengganis.

Dia melihat ke luar jendela. Gali-Gali 3000 telah menyelesaikan pola spiral yang rumit dan sekarang tampaknya sedang menunggu instruksi lebih lanjut, bornya diam untuk pertama kalinya dalam beberapa hari. Fase 1 selesai. Fase 2 akan segera dimulai. Dan dia menyadari dengan ngeri bahwa bor 'Borneo Vortex 9000' yang terpasang di Gali-Gali 3000 adalah model referensi yang disebutkan dalam dokumen. Disket Kembang Kol dan Bor Tanah itu... mereka adalah bagian dari satu kesatuan yang aneh.

Kepanikannya kini bercampur dengan rasa ingin tahu yang mengerikan. Apa yang akan terjadi selanjutnya? Dan di mana tepatnya dia bisa mendapatkan teh herbal penenang itu?

## Final Inflorésens dan Konsekuensi Kembang Kol

Malam itu, Fase Sekunder dimulai. Gali-Gali 3000, tanpa input apa pun dari Egbertus, mulai mengebor lagi. Tapi kali ini berbeda. Polanya lebih sporadis, lubang-lubangnya lebih dalam, dan bor Borneo Vortex 9000 mengeluarkan dengungan bernada rendah yang berdenyut dan tampaknya membuat gigi Egbertus bergetar. Lampu-lampu di rumahnya berkedip-kedip mengikuti irama pengeboran. Radionya hanya mengeluarkan suara statis berirama.

Egbertus mencoba segalanya. Memutuskan daya Gali-Gali 3000? Robot itu tampaknya memiliki baterai cadangan internal yang tidak pernah ia ketahui. Mencoba memblokir jalurnya dengan kereta dorong? Robot itu dengan sopan mendorongnya ke samping. Berteriak padanya? Tidak ada efek sama sekali.

Saat fajar menyingsing, halaman belakangnya tampak seperti medan perang miniatur yang dirancang oleh seorang ahli matematika gila. Lubang-lubang ada di mana-mana, beberapa mengeluarkan uap tipis yang berbau seperti tanah basah dan ozon.

Tepat saat matahari mulai naik di cakrawala, Gali-Gali 3000 berhenti. Layarnya menampilkan pesan baru:

`Fase Sekunder Selesai. Pembacaan Resonansi Optimal Tercapai.`
`Menunggu Inisiasi Manual Pulsa Inflorésens Final.`
`Hubungkan Perangkat Pengeboran Utama ke Port Primer.`
`Jalankan INFLORESCENCE.BAT dari prompt C:\>.`
`Peringatan: Pastikan kacamata pengaman terpasang dan hewan pengerat kecil berada di dalam ruangan.`

Egbertus menatap layar, lalu ke bor Borneo Vortex 9000 yang sudah terpasang di lengan Gali-Gali 3000. Robot itu secara otomatis telah memenuhi persyaratan perangkat keras. Sekarang hanya menunggu perintah terakhir. Perintah yang menurut dokumen PeTeSKAN bisa menenangkan bumi atau memulai obrolan dengan cacing.

"Pak Egbertus?" Suara tenang Ibu Puspita membuatnya melompat. Dia berdiri di pagar lagi, kali ini memegang termos kecil. "Sepertinya sudah waktunya untuk Fase Tiga. Saya membawakan teh penenang. Campuran kamomil, valerian, dan sedikit... lumut resonan."

Egbertus menatap teh itu dengan curiga, lalu pada robot, lalu pada halaman yang hancur. Kewarasannya terasa seperti file .DLL yang hilang. "Ibu... Ibu adalah anggota PeTeSKAN?"

Ibu Puspita tersenyum, kali ini senyum tulus yang sedikit sedih. "Anggota terakhir, saya khawatir. Yang lain sudah pensiun atau... tersesat saat mencoba mengkalibrasi ulang kompas geologis mereka di Segitiga Bermuda. Saya menyimpan disket Kembang Kol itu selama bertahun-tahun, menunggu seseorang dengan... keahlian teknis yang tepat... untuk menemukannya." Dia mengangguk ke arah Gali-Gali 3000. "Robot Anda, dia memiliki potensi."

"Potensi untuk apa? Menghancurkan properti saya?" seru Egbertus.
"Untuk harmoni, Pak Egbertus. Untuk harmoni," jawab Ibu Puspita lembut. "Daerah ini berada di atas garis ley minor yang sedikit tidak stabil. Aktivitas tektonik mikro dapat menyebabkan... ketidaknyamanan. Seperti sinyal Wi-Fi yang buruk, atau kecenderungan roti panggang selalu jatuh dengan sisi bermentega di bawah. PeTeSKAN percaya prosedur Inflorésens ini dapat menyeimbangkannya."

Egbertus ragu. Di satu sisi, ini adalah kegilaan mutlak. Di sisi lain, sinyal Wi-Fi-nya memang sangat buruk akhir-akhir ini. Dan insiden roti panggang itu... terjadi lebih sering dari yang seharusnya secara statistik.

"Apa yang akan terjadi jika saya menjalankannya?" tanyanya, suaranya bergetar.
"Kemungkinan besar, tidak banyak yang terlihat," kata Ibu Puspita. "Getaran halus, mungkin dengungan singkat. Lalu, keseimbangan akan pulih." Dia mengangkat bahu. "Atau kita mungkin secara tidak sengaja membuka portal sementara ke dimensi di mana semua kaus kaki yang hilang berakhir. Teorinya masih sedikit... eksperimental di bagian itu."

Egbertus menatap prompt C:\> yang berkedip di layar Gali-Gali 3000. `INFLORESCENCE.BAT`. Perintah paling penting dalam hidupnya mungkin ada di ujung jarinya. Dengan desahan pasrah yang dalam, ia mengambil keyboard eksternal. Jari-jarinya ragu-ragu di atas tombol. Lalu, ia mengetiknya.

`I N F L O R E S C E N C E . B A T`

Dan menekan Enter.

Borneo Vortex 9000 mulai berputar, lebih cepat dan lebih cepat, mengeluarkan nada tinggi yang menusuk yang tampaknya membuat udara bergetar. Tanah di bawah kaki Egbertus mulai bergetar, bukan dengan keras, tetapi dengan dengungan frekuensi rendah yang intens. Semua jendela di rumahnya bergetar harmonis.

Lalu, tiba-tiba, semuanya berhenti. Bor itu melambat dan diam. Layar Gali-Gali 3000 menampilkan:

`Pulsa Inflorésens Berhasil Dikirim.`
`Mode Geo-Harmonisasi Dinonaktifkan.`
`Kembali ke Mode Operasi Standar (Perkebunan).`
`Menunggu Perintah.`
`C:\>`

Keheningan menyelimuti halaman belakang, hanya dipecah oleh kicauan burung pagi yang tampak tidak terpengaruh. Egbertus dan Ibu Puspita berdiri diam, menahan napas.

Tidak ada portal dimensi yang terbuka. Tidak ada cacing tanah filosofis yang muncul dari lubang untuk membahas Kant.

"Jadi... itu saja?" tanya Egbertus, merasa sedikit antiklimaks.
Ibu Puspita tersenyum. "Keseimbangan membutuhkan kehalusan, Pak Egbertus."

Namun, sesuatu *telah* berubah. Egbertus merogoh sakunya dan mengeluarkan ponselnya. Sinyal Wi-Fi: Penuh. Lima bar. Sesuatu yang belum pernah terjadi di halaman belakangnya. Dia melihat ke petak bunga marigold di dekat pagar. Semalam layu karena getaran, kini tampak segar dan mekar dengan warna oranye yang cemerlang. Dan yang paling aneh, semua bonsai di teras Ibu Puspita secara serempak menumbuhkan satu daun baru berwarna biru langit yang lembut.

"Gali-Gali," kata Egbertus hati-hati. "Aktifkan protokol penanaman petunia standar, grid 7B."
Gali-Gali 3000 bergerak lancar menuju petak bunga yang benar, lengannya yang dilengkapi sekop kecil (bornya telah ditarik kembali) siap bekerja. "Perintah diterima. Menanam petunia," kata suara sintetisnya, kembali normal.

## Epilog Mengenai Keseimbangan Baru dan Hobi Aneh

Kehidupan di jalan kecil yang tenang itu kembali normal, setidaknya di permukaan. Halaman belakang Egbertus membutuhkan banyak penambalan, tetapi Gali-Gali 3000, kini kembali menjadi tukang kebun yang patuh (meskipun Egbertus bersumpah sesekali melihat kursor C:\> berkedip dengan irama aneh di layarnya saat tidak ada yang melihat), membantu memperbaikinya.

Egbertus Plintirawan masih mencintai DOS, tetapi obsesinya kini memiliki nuansa baru. Dia mulai meneliti geologi lokal dan teori garis ley di waktu luangnya, dan sesekali terlihat mengetuk-ngetuk tanah dengan kunci pas, seolah mendengarkan sesuatu. Dia menyimpan disket Kembang Kol dan bor Borneo Vortex 9000 di tempat yang aman, "untuk keadaan darurat harmonik," seperti yang ia jelaskan pada dirinya sendiri.

Ibu Puspita Rengganis terus merawat bonsainya, termasuk daun-daun biru langit baru yang misterius itu. Kadang-kadang, dia dan Egbertus berbagi secangkir teh herbal di sore hari, membahas hal-hal seperti algoritma pemangkasan optimal atau frekuensi resonansi pot keramik.

Sinyal Wi-Fi di seluruh lingkungan secara misterius menjadi sangat stabil dan cepat, meskipun ada efek samping kecil: setiap perangkat yang terhubung sekarang secara otomatis menyetel halaman berandanya ke situs web Perkumpulan Penggemar Kembang Kol Internasional. Tidak ada yang bisa menjelaskan mengapa.

Dan Gali-Gali 3000? Ia dengan senang hati menanam petunia dan mencabuti rumput liar. Namun, terkadang, di larut malam, jika seseorang mengintip ke garasi Egbertus, mereka mungkin melihat layar kecil robot itu menampilkan bukan C:\>, tetapi sebuah puisi haiku sederhana:

*Tanah bergetar lembut,*
*Kembang kol berbisik kode,*
*Wi-Fi kini lancar.*

Keseimbangan, tampaknya, telah tercapai. Meskipun keseimbangan itu sedikit lebih aneh dari sebelumnya.

---
**Illustration:** "A small, tank-like gardening robot (Gali-Gali 3000) with multiple arms is drilling a deep, precise hole in the middle of a suburban lawn that is already riddled with geometric patterns of holes. The robot has a small screen displaying a green C:\> prompt with the cursor blinking erratically. Next to it stands a man in nerdy glasses (Egbertus) looking utterly panicked and bewildered, holding a floppy disk labeled 'KEMBANG KOL 6.22'. Across a perfectly trimmed hedge, an elderly woman (Ibu Puspita) calmly sips tea, observing the chaos with a knowing, serene smile, surrounded by meticulously pruned bonsai trees, one of which has a single, bright blue leaf. The style should be absurdist, slightly retro-tech, and humorous."