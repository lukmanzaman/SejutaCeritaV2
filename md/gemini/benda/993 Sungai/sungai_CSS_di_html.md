# Aliran yang Tak Kunjung Tengah

## Pergeseran Paradigma Basah

Sungai Serangga, yang namanya berasal bukan dari banyaknya serangga (meskipun ada cukup banyak, terutama jenis capung air berwarna aneh yang baru-baru ini muncul dan berkedip seperti lampu disko murahan), melainkan dari bentuknya yang berkelok-kelok seperti usus serangga raksasa di peta topografi skala 1:Entahlah, tidak ada yang pernah benar-benar mengukurnya dengan benar, pagi itu memutuskan untuk melakukan sesuatu yang agak tidak biasa. Airnya, yang biasanya mengalir lurus ke depan kecuali saat menikung (sebagaimana sifat air sungai pada umumnya), kini terlihat mengalir dengan kemiringan yang jelas ke kiri. Bukan sekadar arus yang lebih kuat di satu sisi, tapi seluruh permukaan airnya miring, seolah-olah seseorang telah memutar level gravitasi lokal beberapa derajat berlawanan arah jarum jam, tetapi hanya untuk air di sungai itu.

Bebek-bebek setempat, makhluk yang biasanya anggun di atas air, tampak berjuang keras, berenang dengan satu sisi tubuh lebih tinggi dari yang lain, menghasilkan gerakan maju yang lebih mirip gaya kupu-kupu mabuk. Perahu nelayan kecil yang ditambatkan di dermaga reyot Pak Sobirin kini miring dengan sudut yang mengkhawatirkan, isinya (sekeranjang ikan lele yang tampak pasrah dan satu termos kopi yang sudah dingin) terancam tumpah ke sisi kiri perahu.

"Ini pasti ulah properti `transform: skewX()` yang diaplikasikan secara global ke elemen `<sungai id='serangga'>`," gumam Profesor Agripinus Kodenur, sambil mengamati fenomena aneh itu dari tepi sungai. Kacamata tebalnya bertengger di ujung hidungnya, memantulkan cahaya matahari pagi dengan cara yang membuatnya tampak seperti memiliki empat mata yang berbinar antusias. Profesor Kodenur adalah satu-satunya dosen (dan mungkin satu-satunya penganut) di departemen Hidrolinguistik Terapan di Universitas Lokal Terdekat Tapi Tidak Terlalu Bergengsi, sebuah bidang studi yang ia ciptakan sendiri, yang berhipotesis bahwa semua badan air alami diatur oleh sintaks yang sangat mirip, jika tidak identik, dengan Cascading Style Sheets.

Di sebelahnya berdiri Waskito Perbawajaring, seorang pria paruh baya dengan ekspresi wajah yang permanen lelah, seolah-olah ia telah menghabiskan sebagian besar hidupnya mengisi formulir rangkap tiga yang tidak perlu. Waskito adalah petugas lapangan senior dari Balai Pengelola Aliran Siber (BPAS), sebuah lembaga pemerintah yang tugasnya, secara teori, adalah memastikan sungai-sungai di wilayah tersebut berfungsi sesuai "spesifikasi desain asli" – sebuah konsep yang semakin kabur setiap tahunnya.

"Profesor," kata Waskito dengan nada datar, sambil menyesuaikan letak peci hitamnya yang sedikit miring (entah karena kebiasaan atau efek anomali sungai di dekatnya), "Regulasi BPAS Bab IV Pasal 17 Ayat 3b jelas menyatakan bahwa 'intervensi kode sumber air' hanya boleh dilakukan setelah pengajuan Formulir BPAS-AIR-007-Rev.9 dan mendapat persetujuan dari setidaknya dua kepala seksi yang berbeda, yang salah satunya sedang cuti melahirkan dan satunya lagi sedang mengikuti pelatihan 'Optimalisasi Kinerja Melalui Meditasi Bersama'."

Profesor Kodenur mendengus. "Birokrasi! Sementara kalian sibuk dengan stempel dan tanda tangan basah, struktur DOM sungai ini bisa rusak permanen! Lihat saja bebek-bebek itu! `vertical-align: middle;` mereka jelas-jelas tidak berfungsi! Ini darurat, Waskito! Kita perlu melakukan *hotfix*!"

"Istilah 'hotfix' tidak ada dalam glosarium resmi BPAS, Profesor," balas Waskito, mengeluarkan buku saku tebal berjilid kulit imitasi coklat. "Yang ada adalah 'Prosedur Penyesuaian Parameter Aliran Darurat Skala Mikro', yang memerlukan Formulir BPAS-AIR-008-Patch-SEGERA."

Narator cerita ini, yang kebetulan sedang duduk di bangku taman tak jauh dari situ sambil mencoba memahami mengapa roti tawarnya terasa sedikit miring pagi itu, hanya bisa menghela napas. Sejujurnya, penjelasan Profesor Kodenur tentang CSS yang mengatur sungai terdengar sama masuk akalnya dengan gagasan bahwa awan terbuat dari permen kapas raksasa yang lupa dipanen. Tapi, melihat air sungai yang benar-benar miring, siapa yang bisa menyalahkan Profesor? Mungkin saja alam semesta ini memang ditulis dengan kode yang buruk oleh programmer kosmik yang sedang magang.

## Debugging di Tepi Air

Diskusi antara sang akademisi eksentrik dan sang birokrat pragmatis berlanjut selama hampir satu jam, diiringi suara kecipak air yang miring dan kuakan protes dari bebek-bebek yang mulai pusing. Profesor Kodenur bersikeras bahwa mereka perlu segera "menginspeksi elemen" sungai menggunakan perangkat Hidro-Debugger Mark II miliknya (yang tampak mencurigakan seperti laptop tua yang dimodifikasi dengan antena TV rusak dan beberapa kabel warna-warni). Waskito, di sisi lain, terus mengutip pasal dan ayat dari buku pedoman BPAS, sesekali melirik cemas ke arah capung-capung aneh yang berkedip-kedip di atas permukaan air yang miring.

"Capung-capung itu," kata Waskito tiba-tiba, mengalihkan pembicaraan dari Formulir BPAS-AIR-009-Lampiran-C. "Mereka baru muncul beberapa hari yang lalu. Warnanya berubah-ubah terus. Aneh."

Profesor Kodenur melirik sekilas. "Ah, itu? Mungkin hanya `animation: color-flicker 0.1s infinite;` pada *pseudo-element* `::before` serangga air. Tidak relevan dengan masalah utama kita, yaitu properti `transform` pada kontainer utama sungai!"

Narator (masih di bangku taman, kini mencoba menyeimbangkan cangkir kopinya yang juga terasa miring) berpikir, "Bagaimana Profesor tahu itu *pseudo-element*? Apakah dia pernah bertanya langsung pada capungnya?" Tapi pertanyaan itu hanya bergema di dalam kepalanya sendiri, karena bertanya pada Profesor Kodenur tentang logika di balik teorinya seringkali hanya menghasilkan penjelasan yang lebih membingungkan, melibatkan metafora tentang ikan lele sebagai variabel global dan lumut sebagai komentar kode.

Akhirnya, setelah perdebatan sengit yang melibatkan ancaman halus dari Profesor untuk "memvalidasi ulang" seluruh ekosistem sungai menggunakan W3C (Wadah Warga Welasasih Ciliwung, sebuah kelompok pecinta lingkungan lokal yang sering disalahpahami Profesor sebagai World Wide Web Consortium), Waskito menyerah. Dengan enggan, ia mengeluarkan sebuah perangkat dari tas kerjanya yang tampak seperti keyboard komputer raksasa, terbuat dari bambu dan batu, dengan tombol-tombol berukir simbol-simbol aneh yang samar-samar mirip karakter Jawa kuno dan tag HTML.

"Baiklah, Profesor," desah Waskito. "Ini 'Antarmuka Penyesuaian Lokal' BPAS. Sesuai Prosedur Darurat Bab V, kita bisa mencoba 'mengembalikan ke pengaturan pabrik' untuk properti `display` dan `position`. Tapi jika ini tidak berhasil, saya harus melaporkannya ke pusat dan menunggu Tim Reaksi Cepat Kode Air, yang jadwalnya penuh sampai kuartal depan karena insiden 'Air Terjun Berulang' di Cisarua."

Mereka berdua berlutut di tepi sungai, di depan keyboard bambu raksasa itu. Profesor Kodenur mulai mengetik dengan antusias, meneriakkan perintah-perintah yang terdengar seperti campuran mantra dukun dan dokumentasi CSS.

"Coba tambahkan `!important` pada `text-align: center;`!" seru Profesor.
"Tidak bisa, Profesor," balas Waskito, menunjuk salah satu tombol batu. "Tombol `!` macet sejak insiden 'Banjir Bandang Tag Tidak Tertutup' tahun lalu."
"Kalau begitu, coba `margin: 0 auto;` pada elemen induknya!"
"Elemen induknya apa, Profesor? Langit? Atau Dinas Pekerjaan Umum?" tanya Waskito, tampak semakin putus asa.

Air sungai tetap miring. Bebek-bebek mulai terlihat mual. Capung-capung aneh berkedip semakin cepat, seolah mencoba memberi tahu sesuatu.

## Penyebab Sebenarnya yang Berbulu

Saat Profesor Kodenur dan Waskito sedang sibuk berdebat apakah sebaiknya menggunakan `float: none;` atau `clear: both;` (konsep yang terasa sangat absurd ketika diterapkan pada air mengalir), sebuah suara mencicit datang dari balik rumpun bambu di dekat mereka.

Sesosok makhluk kecil berbulu coklat, dengan gigi depan yang besar dan ekor pipih, muncul sambil menyeret sebuah benda pipih mengkilap. Itu adalah seekor berang-berang, yang tampak sangat fokus pada layar tablet tahan air yang retak di beberapa bagian. Jari-jari kecilnya dengan cekatan menggeser dan mengetuk layar.

"Piko!" seru Waskito, mengenali hewan itu. "Berang-berang dari Proyek Reintroduksi Satwa BPAS! Apa yang kamu lakukan dengan... tunggu, itu kan tablet inventarisasi aset sungai yang hilang minggu lalu!"

Piko si berang-berang mendongak, matanya yang bulat berkedip polos. Di layar tablet, terlihat antarmuka yang tampak seperti editor visual WYSIWYG (What You See Is What You Get) yang sangat disederhanakan, dengan gambar skematis Sungai Serangga. Sebuah *slider* dengan label `Kemiringan Aliran (Derajat)` terlihat disetel ke angka -15. Di sebelahnya, ada tombol besar bertuliskan "Terapkan Gaya".

Profesor Kodenur ternganga. "Jadi... bukan masalah CSS? Tapi... antarmuka pengguna grafis?"

Waskito menepuk dahinya. "Saya ingat sekarang! Tablet itu punya aplikasi beta 'Pengelola Sungai untuk Pemula' yang sedang kami uji coba. Seharusnya terkunci dengan kata sandi, tapi Piko ini cerdas sekali kalau soal mencari kacang... atau mem-bypass keamanan digital."

Piko mencicit lagi, lalu mengetuk tombol "Undo" di layar tablet. Seketika, air Sungai Serangga kembali normal. Alirannya lurus, permukaannya datar. Bebek-bebek, setelah beberapa saat kebingungan, kembali berenang dengan anggun. Perahu Pak Sobirin tegak kembali, meskipun termos kopinya kini mengapung pelan di sampingnya.

"Jadi," kata Profesor Kodenur pelan, tampak sedikit kecewa karena teorinya tidak sepenuhnya benar, tapi juga terpesona. "Penyebabnya adalah seekor berang-berang yang secara tidak sengaja mengubah properti `transform: skewX(-15deg);` melalui GUI?"

"Sepertinya begitu, Profesor," jawab Waskito, sambil dengan hati-hati mengambil kembali tablet dari Piko, yang kini perhatiannya teralih pada seekor capung warna-warni yang hinggap di hidungnya.

Capung itu, salah satu dari jenis yang berkedip-kedip tadi, kini warnanya stabil menjadi hijau terang. Profesor Kodenur mengamati capung itu dengan seksama. "Tunggu sebentar... capung ini... kedipannya berhenti saat properti sungai kembali normal. Jangan-jangan..."

"Jangan-jangan apa, Profesor?" tanya Waskito.

"Jangan-jangan capung itu bukan sekadar `animation`! Mungkin mereka semacam *linter* alami! Indikator visual untuk 'kesalahan sintaks' atau anomali properti dalam struktur hidrolinguistik sungai!" Mata Profesor Kodenur kembali berbinar. "Ini penemuan yang luar biasa! Saya harus menulis makalah tentang ini! 'Capung Pelangi sebagai Debugger Semiotik dalam Ekosistem Aliran Kode Air Tawar'!"

Waskito hanya bisa menggelengkan kepala. Ia mengambil bola karet kecil dari sakunya dan melemparkannya pada Piko, yang langsung melupakan capung dan tabletnya, mengejar bola itu dengan riang ke dalam air.

"Baiklah, Profesor," kata Waskito, mulai mengemasi keyboard bambu raksasa. "Saya akan mencatat ini dalam laporan sebagai 'Insiden Kesalahan Pengguna Non-Manusia Tingkat Rendah, diselesaikan dengan Pengalihan Perhatian Menggunakan Objek Sferis Elastis'. Formulir BPAS-LAP-BERANG2-001."

Narator, yang kopinya sudah tumpah karena perubahan kemiringan yang tiba-tiba tadi, memutuskan bahwa mungkin sudah waktunya pindah ke kedai teh di seberang jalan. Setidaknya teh disajikan dalam cangkir, yang tampaknya tidak terlalu terpengaruh oleh anomali CSS atau berang-berang iseng. Dunia ini, pikirnya, jauh lebih aneh dan jauh lebih spesifik secara teknis daripada yang pernah ia bayangkan. Dan entah bagaimana, itu membuatnya sedikit terhibur.

---
**Illustration:** "A humorous scene on a riverbank. A river's water surface is visibly tilted sideways at a comical angle, causing ducks to swim awkwardly, half-submerged. On the bank, an eccentric, bespectacled professor (Prof. Kodenur) and a tired-looking, uniformed official (Waskito) are kneeling before a giant, primitive-looking keyboard made of bamboo and stone, trying to 'type' commands. Nearby, a cute beaver (Piko) is innocently tapping on a waterproof tablet displaying a simple interface with sliders and buttons labeled 'River Tilt'. Strange, colorful dragonflies flicker erratically above the skewed water. The style should be absurd and slightly cartoonish, capturing the feel of Douglas Adams."