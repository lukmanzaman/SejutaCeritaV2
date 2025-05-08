# Deklarasi Gaya Mengguncang Fondasi Kota

Di kota Kotakoding, sebuah tempat yang sebelumnya terkenal hanya karena produksi massal penjepit kertas berwarna pastel dan festival tahunan adu cepat mengetik resep masakan, sebuah revolusi sunyi namun fundamental sedang terjadi. Bukan revolusi politik atau sosial, melainkan revolusi gaya—secara harfiah. Walikota Hyperlink, seorang visioner dengan kacamata tebal yang lensanya menampilkan refleksi kode heksadesimal, mengumumkan bahwa seluruh elemen kota harus, mulai detik itu, tunduk pada aturan Cascading Style Sheets (CSS) yang didefinisikan dalam struktur HyperText Markup Language (HTML). Pengumuman ini, awalnya dianggap sebagai lelucon April Mop yang terlambat beberapa bulan, ternyata sangat serius, mengubah realitas fisik Kotakoding menjadi kanvas digital yang aneh dan seringkali tidak praktis.

## ## Pengumuman Besar dan Kebingungan Massal

Pengumuman Walikota Hyperlink disiarkan melalui semua layar publik, mulai dari televisi di warung kopi hingga papan iklan digital raksasa di alun-alun. "Saudara-saudara warga Kotakoding!" suaranya menggelegar, sedikit terdistorsi oleh efek audio-filter: echo(0.5s); yang tampaknya ia terapkan pada mikrofon. "Masa depan adalah keteraturan! Masa depan adalah gaya yang konsisten! Mulai hari ini, setiap aspek kehidupan kita—bangunan, jalan, taman, bahkan posisi awan di langit—akan didefinisikan menggunakan CSS dalam struktur HTML yang semantik! Tidak ada lagi inkonsistensi visual! Tidak ada lagi elemen tanpa class atau id yang jelas!"

Reaksi publik beragam. Ada yang langsung panik, membayangkan rumah mereka tiba-tiba memiliki border: 5px dotted hotpink;. Ada kelompok early adopters yang langsung berdebat di forum daring kota tentang keunggulan menggunakan display: flex; versus display: grid; untuk tata letak pasar tradisional. Sebagian besar, seperti Pak Argo, penjual ketoprak legendaris di tikungan Jalan <Div> Utama, hanya bisa menggaruk kepala.

"CSS? HTML?" gumam Pak Argo pada gerobaknya, sebuah struktur kayu mahoni tua yang kokoh. "Apakah itu bumbu baru? Lebih pedas dari cabai rawit setan?" Gerobaknya, yang selama ini hanya butuh minyak pelumas untuk roda dan lap bersih, kini, menurut edaran baru dari Dinas Tata Kota (yang sekarang berganti nama menjadi Departemen Validasi Markup & Styling), harus memiliki DOCTYPE yang benar dan stylesheet terlampir.

Keesokan harinya, kekacauan mulai terlihat. Beberapa bangunan apartemen murah di pinggir kota tiba-tiba menjadi semi-transparan karena seseorang salah menerapkan properti opacity: 0.7; pada <section class="pemukiman-padat-penduduk">. Sebuah jembatan penyeberangan ambruk sedikit di bagian tengah karena tag penutup </span> untuk pagar pembatasnya hilang, menyebabkan rendering error struktural. Lampu lalu lintas tidak lagi berganti warna, melainkan melakukan transisi fade-in-out selama 2 detik, lengkap dengan ease-in-out timing function, membuat pengendara bingung kapan harus berhenti atau jalan.

## ## Pak Argo dan Gerobak <div> Ketoprak

Pak Argo menatap gerobaknya dengan nanar. Pagi itu, seorang inspektur dari Departemen Validasi Markup & Styling (lengkap dengan seragam abu-abu #CCCCCC dan lencana berlogo kurung sudut < >) mendatanginya.

"Pak," kata inspektur bernama Mas Selector itu datar, sambil memegang tablet yang menampilkan struktur DOM gerobak Pak Argo (yang entah bagaimana sudah terdeteksi). "Gerobak Anda ini secara struktural tidak valid. Tidak ada <div> pembungkus utama. Atribut alt pada gambar cobek Anda kosong. Dan yang paling parah," Mas Selector bergidik sedikit, "Anda menggunakan inline style untuk posisi botol kecap!"

Pak Argo hanya bisa melongo. "Inline... apa, Mas? Saya cuma taruh botolnya di situ biar gampang diambil."

"Tidak bisa, Pak! Itu melanggar prinsip separation of concerns! Semua gaya harus didefinisikan di stylesheet eksternal atau minimal di dalam tag <style> di <head>. Gerobak Bapak ini perlu di-refactor total. Kami beri waktu 24 jam, atau gerobak ini akan kami beri display: none !important;." Ancamannya terasa dingin dan absolut.

Dengan bantuan cucunya, Bita, seorang remaja yang lebih paham soal gawai daripada bumbu kacang, Pak Argo mencoba memahami dunia baru ini. Bita menjelaskan dengan sabar, "Jadi, Kek, gerobak ini ibarat halaman web. Bagian tempat Kakek ngulek bumbu itu <div id="area-ulek">. Terus, tempat lontong itu <ul class="bahan-pokok"> dengan setiap lontong sebagai <li>."

"Lalu kecap manis ini apa, Cu?" tanya Pak Argo sambil memegang botol.

"Itu... mungkin <span class="kondimen-penting" style="position: absolute; top: 10px; left: 50px;">... eh, jangan inline style! Harus masuk CSS!" Bita meralat cepat. "Kita buatkan file gerobak-argo.css, Kek. Nanti kita definisikan di situ: .kondimen-penting { position: absolute; top: 10px; left: 50px; z-index: 10; }."

Pak Argo menghela napas panjang. Menjual ketoprak kini terasa seperti merancang aplikasi perbankan. Malam itu, di bawah sinar lampu jalan yang kini memiliki box-shadow: 0px 0px 15px rgba(255, 255, 0, 0.8);, Pak Argo dan Bita bekerja keras "men-debug" gerobak ketopraknya. Mereka menempelkan label <tag> kertas ke setiap bagian, mencoba memutuskan apakah etalase kaca lebih cocok sebagai <aside> atau <figure>, dan berdebat sengit tentang padding yang tepat untuk tumpukan kerupuk.

## ## Konflik Gaya dan Perang Spesifisitas

Sementara Pak Argo berjuang dengan gerobaknya, seluruh Kotakoding mengalami pergolakan serupa. Konflik mulai muncul bukan karena perbedaan ideologi atau perebutan sumber daya, tapi karena perbedaan stylesheet. Di kompleks perumahan mewah "Kelas Atas Estates" (sekarang <section id="zona-premium-grid">), terjadi perang dingin antara Blok A dan Blok B. Blok A menerapkan stylesheet blok-a-style.css yang mendefinisikan semua pagar harus berwarna lime dengan border-style: dashed;. Blok B, yang merasa warna itu norak, merilis blok-b-override.css yang menyatakan * { border-color: navy !important; }.

Akibatnya, setiap pagi, pagar-pagar di perbatasan kedua blok berkedip-kedip antara lime dashed dan navy solid karena browser realitas kota (sebuah entitas kuantum misterius yang disebut "Render Engine Realitas" atau RER) kesulitan menentukan gaya mana yang menang. Pertemuan warga berlangsung tegang, penuh dengan teriakan seperti "Selector Anda terlalu umum!" dan "Beraninya Anda menggunakan !important pada elemen universal?!"

Di pusat kota, alun-alun utama yang didesain ulang sebagai <main class="pusat-interaksi-publik flex-center"> mengalami masalah z-index. Patung pendiri kota, Jenderal Markup von Taggenheim, tiba-tiba tampak berada di belakang air mancur karena stylesheet baru untuk air mancur (#fountain-utama { z-index: 1000; }) memiliki prioritas lebih tinggi daripada patung (#patung-jenderal { z-index: 999; }). Warga yang ingin berfoto dengan patung kini hanya bisa memotret semburan air dengan latar belakang samar-samar berupa topi sang jenderal.

Bahkan alam pun tak luput. Departemen Pertamanan dan Kehutanan (kini "Divisi Vegetasi & Pseudo-Elemen") mengeluarkan aturan bahwa semua pohon harus memiliki class="pohon" dan dedaunan harus diatur dengan ::before dan ::after untuk efisiensi visual. Beberapa pohon mahoni tua yang menolak diberi class secara misterius mulai kehilangan daunnya, seolah-olah RER menerapkan visibility: hidden; pada mereka. Awan di langit kini bergerak mengikuti @keyframes cloud-drift, menghasilkan pola pergerakan yang aneh dan repetitif, terkadang menyebabkan hujan lokal tepat di atas satu rumah selama berjam-jam karena properti animation-iteration-count: infinite; diterapkan secara keliru.

## ## Eksperimen Gila Walikota Hyperlink

Di balik semua kekacauan ini, Walikota Hyperlink tampak tenang, bahkan gembira. Di kantornya, yang sekarang didesain ulang menyerupai Integrated Development Environment (IDE) raksasa dengan dinding yang menampilkan sintaks kode real-time, ia menjelaskan visinya kepada ajudannya yang tampak pucat, Nona Atribut.

"Lihat, Nona Atribut!" seru Walikota sambil menunjuk ke luar jendela, ke arah taman kota di mana bunga-bunga kini berubah warna setiap 5 detik mengikuti transisi CSS. "Keindahan keteraturan! Efisiensi! Bayangkan, jika kita bisa menerapkan framework CSS yang benar-benar kuat, seperti 'Sol Sepatu' atau 'Materi Desain', ke seluruh kota! Semuanya akan responsif, modular, dan accessible!"

"Tapi, Pak Walikota," Nona Atribut memberanikan diri, "Laporan dari Departemen Validasi menunjukkan tingkat error 404—'Elemen Tidak Ditemukan'—meningkat drastis. Banyak warga melaporkan pintu rumah mereka tiba-tiba menghilang atau tangga berubah menjadi list tak berurut."

"Ah, itu hanya bug minor dalam proses deployment!" Walikota Hyperlink mengibaskan tangan. "Itu sebabnya saya sedang mengerjakan Proyek 'Kotakoding Versi 2.0: The Refactoring'! Kita akan beralih sepenuhnya ke CSS Grid untuk tata letak kota dan menggunakan Web Components untuk elemen berulang seperti halte bus dan bangku taman."

Ia kemudian membisikkan rencananya yang lebih radikal. "Dan ini bagian terbaiknya, Nona Atribut. Saya sedang bereksperimen dengan JavaScript. Bayangkan... kota yang interaktif! Mengklik tombol di balai kota bisa mengubah warna seluruh distrik! Meng-hover di atas jembatan bisa memicu animasi kembang api! Kita bisa membuat API publik untuk warga agar mereka bisa memanipulasi lingkungan mereka sendiri!"

Nona Atribut menelan ludah. Membayangkan ribuan warga Kotakoding dengan akses API untuk memanipulasi realitas fisik kota terdengar seperti resep bencana skala <H1>. Ia samar-samar teringat peringatan dari seorang filsuf jalanan eksentrik beberapa minggu lalu, yang bergumam tentang bahaya memberikan kekuatan document.write() kepada massa.

## ## Gerobak Ketoprak yang Sepenuhnya Valid

Kembali ke tikungan Jalan <Div> Utama, Pak Argo dan Bita akhirnya berhasil. Gerobak ketopraknya kini sepenuhnya "valid". Setiap komponen memiliki id atau class yang tepat. Sebuah file gerobak-argo.css sebesar 5 kilobyte mendefinisikan setiap aspek visual, mulai dari border-radius pada mangkuk bumbu hingga font-family pada daftar harga (yang sekarang harus ditulis dalam <span> terpisah). Mereka bahkan menambahkan sedikit animasi halus: ketika pelanggan memesan, lampu kecil di atas gerobak akan berkedip lembut menggunakan @keyframes order-received.

Mas Selector datang kembali untuk inspeksi. Ia memeriksa struktur DOM gerobak melalui tabletnya, menjalankan validator W3C (versi Kotakoding: Konsorsium Jejaring Jagat Jembar), dan mengangguk-angguk puas.

"Luar biasa, Pak Argo!" katanya, nada datarnya kini mengandung sedikit kekaguman. "Markup semantik, CSS terstruktur rapi, tidak ada inline style, bahkan ada accessibility dasar dengan aria-label untuk cobek Anda. Ini... ini adalah contoh sempurna dari elemen kota yang well-styled." Ia memberikan stiker hijau bertuliskan "W3C Validated" untuk ditempel di gerobak.

Pak Argo tersenyum tipis, meskipun sedikit bingung. Ketopraknya rasanya masih sama, tetapi proses pembuatannya kini terasa lebih... terstruktur. Pelanggan pertama datang. "Pak Argo, ketoprak satu, pedas sedang," kata pelanggan itu.

Secara naluriah, Pak Argo menekan tombol kecil yang baru dipasang Bita di sisi gerobak (diberi label <button id="trigger-pesanan">). Lampu di atas gerobak berkedip lembut (animation: blink 1s ease-in-out;). Pelanggan itu tampak sedikit terkesan.

Namun, ada efek samping yang tidak terduga. Saat lampu berkedip, entah bagaimana RER salah menginterpretasikan event listener yang terkait. Tiba-tiba, semua kerupuk di dalam etalase kaca (<div id="etalase-kerupuk" class="container-transparan">) mulai mengambang perlahan ke atas, seolah-olah properti transform: translateY(-50px); diterapkan pada setiap <img> kerupuk di dalamnya.

"Wah, kerupuknya melayang!" seru pelanggan.

Pak Argo dan Bita saling pandang dengan panik. "Astaga, Kek! Kayaknya ada JavaScript conflict dengan global scope kota!" bisik Bita.

## ## Cascade Menuju Kekacauan (atau Keteraturan Baru?)

Insiden kerupuk terbang Pak Argo hanyalah awal dari serangkaian kejadian aneh yang dipicu oleh interkonektivitas CSS dan (sekarang mulai merayap) JavaScript di Kotakoding. Sebuah konser musik di taman kota secara tidak sengaja memicu fungsi toggleDarkMode() global, membuat seluruh kota tiba-tiba berubah menjadi skema warna gelap selama tiga jam. Seseorang mencoba menerapkan filter: blur(5px); pada jendela tetangganya yang berisik, tetapi karena selector-nya terlalu luas (.rumah), seluruh blok menjadi kabur.

Walikota Hyperlink, alih-alih khawatir, malah melihat ini sebagai bukti potensi interaktivitas kota. Ia mempercepat implementasi Proyek Kotakoding Versi 2.0. Kabel-kabel serat optik (yang kini berfungsi sebagai stylesheet link tags fisik) dipasang di mana-mana. Server-server RER di-upgrade untuk menangani lebih banyak request gaya dan skrip.

Kota Kotakoding kini berada di persimpangan jalan. Apakah ini adalah langkah menuju utopia digital yang teratur dan efisien, ataukah sebuah eksperimen gila yang akan berakhir dengan Blue Screen of Death skala kota? Pak Argo, sambil mencoba menangkap kembali kerupuknya yang melayang dengan galah bambu (yang kini harus diberi id="penangkap-kerupuk"), hanya bisa berharap bahwa apapun yang terjadi, bumbu kacangnya tidak akan tiba-tiba di-override menjadi #FF00FF (magenta). Dunia mungkin telah berubah menjadi kode dan gaya, tetapi rasa ketoprak yang enak, harapnya, akan tetap menjadi konstanta universal yang tak tergoyahkan. Atau setidaknya, memiliki specificity yang cukup tinggi untuk menahan cascade kegilaan yang melanda Kotakoding.

---

**Illustration:** "A slightly chaotic Indonesian street scene. In the center, an old man (Pak Argo) looking worriedly at his traditional wooden food cart ('gerobak'). The cart has paper labels with HTML tags like <div>, <ul>, <li> stuck onto its various parts. Several large, white crackers are slowly floating upwards out of the cart's glass display case, defying gravity. In the background, city buildings have unnaturally rounded corners (border-radius), one building is slightly transparent (opacity), and a street lamp emits a visible yellow glow effect (box-shadow). A stern-looking official in a grey uniform with < > logo is observing the floating crackers with a clipboard."
