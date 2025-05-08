# Kode Merah Untuk Persediaan Biru

## Krisis Stapler yang Tidak Masuk Akal

Pak Budi menatap lemari persediaan dengan tatapan yang biasanya hanya diperuntukkan bagi laporan pajak akhir tahun atau prospek menghabiskan akhir pekan di seminar motivasi wajib. Persoalannya sederhana, namun dampaknya monumental: stapler berwarna merah telah lenyap. Bukan sekadar habis, tapi *lenyap*. Seolah-olah molekul-molekul plastik merah cerah itu memutuskan untuk secara kolektif mengambil cuti tanpa pemberitahuan.

"Tidak mungkin," gumam Pak Budi, mengacak-acak tumpukan map berwarna krem yang nasibnya kini tampak lebih cerah dibandingkan stapler merah. Sebagai Kepala Bagian Logistik dan Pengadaan Barang Habis Pakai PT. Lancar Jaya Abadi Sentosa (nama yang ironisnya semakin terasa setiap hari), Pak Budi menganggap kelangkaan stapler merah bukan sekadar masalah operasional, tapi penghinaan pribadi. Bagaimana mungkin departemen Pemasaran bisa berfungsi tanpa stapler merah andalan mereka untuk menjilid proposal *super-penting-harus-menonjol* itu?

Masalahnya, ini bukan hanya stapler. Seminggu terakhir, fenomena aneh melanda inventaris kantor. Pulpen tinta merah mengering serempak, map snelhecter merah retak secara misterius, bahkan biskuit wafer rasa stroberi di pantry menghilang lebih cepat dari biasanya, meninggalkan hanya remah-remah rasa cokelat dan vanila. Kini, giliran stapler merah. Curiga, Pak Budi memeriksa catatan stok kertas HVS warna biru. Kosong. Padahal baru kemarin ia memesan lima rim. Ini sudah melampaui batas kewajaran logistik; ini mendekati ranah poltergeist birokrasi.

## Tersangka Utama dan Alibi Digitalnya

Setiap misteri membutuhkan tersangka, dan dalam ekosistem kantor modern, tersangka utama untuk segala keanehan yang tidak dapat dijelaskan biasanya jatuh pada Departemen Teknologi Informasi. Lebih spesifik lagi, pada Joko, satu-satunya *web developer* junior yang baru saja melakukan "pembaruan minor" pada portal internal perusahaan.

Pak Budi menyerbu kubikel Joko dengan energi seorang auditor yang mencium bau penggelapan dana. "Joko!" serunya, membuat Joko nyaris menumpahkan kopi instan paginya ke *keyboard* yang penuh remah roti. "Apa yang kamu lakukan pada sistem?!"

Joko, seorang pemuda dengan kacamata tebal dan antusiasme berlebih terhadap *framework* JavaScript terbaru, mengerjap. "Pembaruan portal, Pak? Hanya memperbaiki *bug* tampilan di halaman permintaan cuti dan mengganti warna tombol 'Ajukan'."

"Tombol apa?" tanya Pak Budi, nadanya menuntut.

"Tombol 'Ajukan Persediaan', Pak. Tadinya biru (#0000FF), tapi Bu Retno dari Pemasaran bilang kurang 'greget'. Jadi saya ganti merah (#FF0000), sesuai standar *branding* terbaru," jelas Joko polos, sambil menunjuk layar monitornya. Di sana, di halaman formulir permintaan ATK online, terpampang sebuah tombol merah menyala yang memang tampak lebih bersemangat daripada tombol biru sebelumnya.

Pak Budi menatap tombol itu, lalu kembali menatap Joko. Sebuah ide gila, begitu absurd sehingga mungkin saja benar, mulai terbentuk di benaknya. "Coba... coba kembalikan warnanya ke biru," perintahnya, suaranya sedikit bergetar.

Joko mengangkat bahu, tampak bingung tapi patuh. Jari-jarinya menari di atas *keyboard*, mengubah beberapa baris kode dalam file bernama `style_utama.css`. Ia menekan `Ctrl+S`, lalu me-*refresh* halaman portal. Tombol 'Ajukan Persediaan' kembali berwarna biru teduh.

Hening sejenak. Lalu, dari arah ruang penyimpanan di ujung koridor, terdengar bunyi *klontang* pelan, diikuti seruan kaget dari petugas gudang. Pak Budi dan Joko saling pandang, lalu berlari menuju sumber suara.

Di depan lemari persediaan yang tadi pagi kosong melompong dari stapler merah, kini tergeletak selusin stapler merah baru, berkilauan di bawah lampu neon. Namun, saat petugas gudang menunjuk ke rak kertas HVS biru, mereka melihat tumpukan lima rim yang tadi pagi ada di sana kini lenyap tak berbekas.

## CSS: Cascading Supply Sheet

Butuh waktu sekitar tiga jam, dua galon air mineral, dan satu sesi meditasi darurat di ruang rapat yang pengap bagi Pak Budi dan Joko untuk memahami korelasi mengerikan antara kode CSS portal internal dan ketersediaan fisik barang-barang kantor.

Entah bagaimana, file `style_utama.css`, khususnya bagian yang mengatur tampilan halaman permintaan persediaan, secara literal *mengendalikan* inventaris fisik PT. Lancar Jaya Abadi Sentosa. Perubahan properti `color` pada elemen tombol atau teks secara langsung mempengaruhi jumlah barang dengan warna yang sesuai dengan kode hex tersebut. Mengubah tombol menjadi merah (`#FF0000`) membuat barang merah muncul dan barang biru (`#0000FF`) menghilang. Mengembalikannya ke biru membalikkan efeknya.

Eksperimen lebih lanjut mengungkapkan kengerian yang lebih dalam:
*   Properti `font-weight: bold;` pada deskripsi "Kertas HVS 80gr" secara misterius membuat kertas yang ada di gudang terasa lebih tebal, mendekati 100gr.
*   Mengatur `display: none;` pada item "Penghapus Faber-Castell" di daftar permintaan menyebabkan seluruh stok penghapus di kantor mendadak lenyap, seolah tak pernah ada. Mengembalikannya ke `display: block;` memunculkannya kembali, seringkali di tempat yang aneh seperti di dalam laci meja resepsionis atau di atas dispenser air.
*   Properti `border-radius: 50%;` pada gambar ikon klip kertas membuat semua klip kertas di kantor menjadi berbentuk lingkaran sempurna, membuatnya sama sekali tidak berguna.

"Ini... ini tidak mungkin," bisik Joko, wajahnya pucat pasi. "CSS itu *Cascading Style Sheets*, Pak. Bukan *Cascading Supply Sheet*!"

Pak Budi tidak mendengarkan. Ia sedang sibuk menghitung potensi bencana. Bagaimana jika seseorang secara tidak sengaja mengetik `color: transparent;` pada deskripsi kursi kantor? Apakah semua karyawan akan jatuh ke lantai? Bagaimana jika ada *typo* di kode hex warna kopi? Apakah mereka akan kehabisan kafein selamanya?

## Manajemen Kode dan Manajemen Gudang

Menjelaskan situasi ini kepada jajaran direksi adalah sebuah latihan dalam kesia-siaan yang epik. Direktur Utama, seorang pria tambun yang percaya bahwa "awan" (cloud) benar-benar terbuat dari uap air yang menyimpan data perusahaan, hanya menatap kosong. Direktur Keuangan lebih praktis; ia hanya ingin tahu apakah *bug* CSS ini bisa dimanfaatkan untuk mengurangi biaya pengadaan tinta printer.

Akhirnya, diputuskan bahwa Joko, sang *web developer* junior, kini juga merangkap sebagai Manajer Inventaris Digital-Fisik. Tugasnya adalah menulis dan memelihara file CSS khusus, `inventaris_absolut.css`, yang mendefinisikan setiap item persediaan kantor hingga ke detail terkecil. Satu baris kode salah, satu titik koma hilang, bisa berarti bencana logistik.

Hari-hari Joko kini diisi dengan debugging kode sambil memegang penggaris untuk memastikan `width: 210mm; height: 297mm;` untuk kertas A4 benar-benar menghasilkan kertas A4 di gudang, bukan kertas ukuran kartu pos. Pak Budi, sementara itu, mencetak `inventaris_absolut.css` setiap jam dan menyimpannya di brankas anti-api, menjadikannya dokumen paling berharga di perusahaan, mengalahkan akta pendirian dan resep rahasia kue jahe Bu Direktur.

Suatu pagi Senin, kantor dilanda kepanikan kecil. Semua *mug* kopi keramik berwarna putih solid mendadak menjadi tembus pandang. Karyawan berjalan sempoyongan membawa cairan panas yang seolah melayang di udara. Pak Budi segera menyerbu kubikel Joko.

"Joko! *Mug*! Kenapa *mug*-nya begini?!"

Joko memeriksa kodenya dengan panik. "Astaga, Pak! Saya cuma menambahkan *banner* Selamat Hari Raya Kemerdekaan di portal semalam. Sepertinya ada properti `opacity: 0;` yang bocor dari *banner* ke definisi *mug*!"

Pak Budi menghela napas panjang, mengeluarkan lembaran `inventaris_absolut.css` versi cetak terbaru dari mapnya. "Baiklah," katanya lelah. "Mari kita kembalikan *opacity* kopi pagi kita." Dunia persediaan kantor PT. Lancar Jaya Abadi Sentosa memang aneh, tapi setidaknya, mereka punya dokumentasi CSS yang solid. Mungkin.

---
**Illustration:** "An anxious office worker (Pak Budi) holding a thick printout of CSS code like a sacred text, while another frantic young web developer (Joko) types furiously on a keyboard. In the background, office supplies like red staplers are flickering in and out of existence on shelves, and someone is trying to drink coffee from an invisible mug, spilling it."