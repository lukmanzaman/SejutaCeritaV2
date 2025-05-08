# Resep Warisan Gaya Lembar

## Prolog: Tentang Kunyit dan Selector Universal

Di sebuah gang sempit yang aromanya merupakan perpaduan kompleks antara jahe geprek, knalpot bajaj, dan misteri urban, hiduplah Mbah Sutinah. Usianya, seperti resep jamu kunyit asam andalannya, adalah rahasia yang dijaga ketat, namun energinya setara dengan pemuda yang baru saja menenggak segelas Beras Kencur `!important`. Mbah Sutinah adalah maestro jamu gendong terakhir di wilayahnya, benteng pertahanan terakhir melawan gempuran minuman boba dan kopi *cold brew* yang kian merajalela.

Namun, beberapa minggu terakhir, ada yang aneh dengan jamu Mbah Sutinah. Bukan rasanya—rasanya tetap otentik, menusuk lidah dengan kejujuran herbal yang brutal—melainkan efek sampingnya. Seorang pelanggan melaporkan bahwa setelah minum jamu *Pegel Linu Spesial*, punggungnya memang terasa enteng, tetapi seluruh perabotan di ruang tamunya tampak memiliki `padding` ekstra sebesar 15 piksel. Pelanggan lain, seorang akuntan yang stres, bersumpah bahwa *Temulawak Anti-Galau* racikan Mbah Sutinah membuat semua angka di laporan keuangannya tampil dengan `font-family: "Comic Sans MS"`.

Pusat dari anomali ini bukanlah ilmu hitam atau kontaminasi silang dengan deterjen, melainkan Bambang. Cucu Mbah Sutinah, seorang pemuda kurus berkacamata tebal yang menghabiskan sebagian besar waktunya berdebat di forum online tentang keunggulan `flexbox` dibandingkan `grid`. Dalam upaya mulianya untuk "mengoptimalkan workflow neneknya", Bambang memperkenalkan sebuah konsep yang ia yakini revolusioner: menerapkan prinsip Cascading Style Sheets (CSS) pada proses pembuatan jamu.

"Gini lho, Mbah," jelas Bambang suatu sore, sambil menunjuk diagram alir acak-acakan yang ia gambar di belakang kalender bekas bergambar politisi tersenyum. "Anggap saja semua bahan jamu ini elemen HTML. Kunyit itu `<kunyit>`, jahe itu `<jahe>`, gula aren itu `<gula-aren>`. Nah, CSS ini gunanya buat *styling* elemen-elemen itu, Mbah. Biar tampilannya bagus dan kerjanya efisien!"

Mbah Sutinah, yang pemahamannya tentang teknologi terbatas pada kemampuan membedakan remot TV dan remot AC, hanya mengangguk-angguk dengan tatapan yang sama seperti saat ia mencoba memahami mengapa harga asam jawa bisa naik turun seenaknya. "Jadi, kalau Mbah mau kunyitnya lebih kuning, Mbah tinggal kasih `color: yellow`, gitu, Cung?"

"Bukan gitu konsepnya, Mbah!" seru Bambang frustrasi. "Lebih ke... strukturnya. Misalnya, kalau Mbah mau semua bahan yang sifatnya 'pahit' diproses duluan, kita bisa kasih *class* `.pahit` terus di CSS-nya kita atur `order: 1;`. Atau kalau Mbah mau efek jamunya terasa lebih 'mengambang' di perut, kita bisa coba `position: absolute;` pada elemen utama!"

Entah bagaimana, melalui serangkaian kesalahpahaman linguistik dan analogi yang dipaksakan, Mbah Sutinah mulai menerapkan "aturan gaya" ini. Ia tidak mengerti *mengapa* menempelkan catatan bertuliskan `display: block;` pada karung kencur atau `margin-bottom: 20px;` di antara tumpukan daun sirih bisa berpengaruh, tapi Bambang bilang begitu, dan Bambang sekolah tinggi. Maka, ia melakukannya.

## Bab Satu: Debugging Ramuan Pahit

Masalah pertama muncul dengan jamu Pahitan, ramuan super pahit yang konon bisa membersihkan dosa-dosa kuliner penikmatnya. Biasanya, jamu ini berwarna coklat gelap pekat. Namun, setelah Mbah Sutinah (atas saran Bambang untuk "menegaskan kepahitan visualnya") menerapkan `background-color: #000;` dan `opacity: 1;` pada resep catatannya, jamu yang dihasilkan menjadi hitam legam. Bukan sekadar hitam, tapi hitam yang menyerap cahaya, hitam yang membuat lubang hitam tampak seperti lampu disko murahan.

Pelanggan pertama yang mencobanya, Pak Bejo, seorang satpam kompleks, melaporkan bahwa setelah minum, pandangannya menjadi hitam putih selama tiga jam. Bukan kiasan. Ia benar-benar melihat dunia seperti film noir tahun 1940-an. "Semua warna hilang, Nduk," keluhnya pada Mbah Sutinah keesokan harinya. "Untung saya lagi nggak jaga malam, bisa dikira hantu nanti."

Bambang mencoba melakukan *debugging*. "Mungkin ada *conflict* properti, Mbah. Coba kita cek *specificity*-nya. Apakah Mbah pakai *selector* ID `#pahitan-utama` atau cuma *class* `.bahan-pahit`?"

Mbah Sutinah hanya menatap cucunya, lalu menunjuk selembar daun sambiloto. "Ini lho, Cung, yang bikin pahit. Bukan kelas, bukan ide."

Upaya *debugging* berlanjut dengan Bambang mencoba "menginspeksi elemen" menggunakan sendok kayu dan kacamata pembesar, sementara Mbah Sutinah menenangkan Pak Bejo dengan memberinya Galian Singset gratis (yang untungnya belum di-CSS-kan).

## Bab Dua: Hierarki Herbal dan Warisan Tak Terduga

Kekacauan berikutnya melibatkan Kunyit Asam, minuman sejuta umat. Bambang menyarankan agar Mbah Sutinah menerapkan struktur hierarki yang jelas pada bahan-bahannya, menggunakan prinsip *parent-child relationship* dalam HTML DOM (Document Object Model), atau dalam kasus ini, Jamu Object Model (JOM).

"Jadi, `<div>` utamanya itu air rebusan, Mbah. Di dalamnya ada `<kunyit class='rempah-utama'>` dan `<asam-jawa class='perasa-dominan'>`. Gula aren itu mungkin bisa jadi `<span>` di dalam `<asam-jawa>`, karena dia memodifikasi rasa asamnya."

Mbah Sutinah, dengan setia, menuliskan struktur ini di buku resepnya yang sudah menguning, lengkap dengan tag-tag aneh dan indentasi yang rapi. Hasilnya? Jamu Kunyit Asam generasi baru ini memiliki efek yang membingungkan. Rasa kunyit dan asamnya terasa terpisah secara aneh di lidah, seolah-olah mereka menolak untuk bercampur dalam satu *div* yang sama. Beberapa pelanggan melaporkan sensasi di mana rasa kunyit terasa di sisi kiri mulut, sementara rasa asam mendominasi sisi kanan, seperti ada `float: left;` dan `float: right;` yang diterapkan pada molekul rasa.

Yang lebih aneh, efek "warisan" CSS mulai berlaku. Seorang ibu yang rutin minum Kunyit Asam ini melaporkan bahwa bayinya yang baru lahir memiliki semburat warna kuning alami yang sehat, namun anehnya, hanya di bagian pipi kiri (`kunyit` floated left?), sementara sisi kanan wajahnya tampak sedikit lebih masam (`asam-jawa` floated right?). Dokter anak dibuat bingung, menyarankan tes alergi dan mengurangi paparan sinar matahari, tidak menyadari bahwa masalahnya terletak pada struktur DOM jamu sang ibu.

## Bab Tiga: Konflik Properti dan Resolusi `!important`

Puncak kekacauan terjadi ketika Pak RT, seorang pria tambun yang percaya pada aturan dan formulir, datang untuk inspeksi kebersihan rutin. Ia melihat catatan-catatan aneh yang ditempel Mbah Sutinah di mana-mana: `border-radius: 5px;` di gentong tanah liat, `z-index: 99;` di atas tumpukan jahe merah, `text-transform: capitalize;` di label botol Beras Kencur.

"Ini apa-apaan, Bu Sutinah?" tanya Pak RT, menunjuk label `font-weight: bold;` pada seikat sereh. "Standar kebersihan macam apa ini? Kode rahasia teroris?"

Bambang, yang kebetulan sedang mampir untuk "refactoring" resep Wedang Jahe, mencoba menjelaskan. Penjelasannya tentang *box model*, *pseudo-elements*, dan pentingnya *responsive design* dalam pembuatan jamu hanya membuat dahi Pak RT semakin berkerut.

"Jadi, Anda bilang," kata Pak RT pelan, mencoba memproses, "bahwa gentong ini perlu *border-radius* agar... lebih ramah pengguna?"

"Secara estetika dan mungkin... ergonomis?" sahut Bambang ragu.

Situasi memanas. Pak RT mengancam akan mencabut izin usaha Mbah Sutinah. Mbah Sutinah, panik, teringat satu "jurus pamungkas" yang diajarkan Bambang untuk situasi darurat ketika ada aturan yang saling bertabrakan. Ia mengambil spidol permanen terbesar yang ia miliki, berjalan ke arah buku resep utamanya yang tergeletak di meja, dan dengan mantap menuliskan di halaman depan: `* { rules: traditional !important; }`.

Selector universal (`*`) yang menargetkan segalanya, dipaksa dengan direktif `!important`. Sebuah upaya putus asa untuk mengembalikan segalanya ke aturan tradisional, mengabaikan semua *styling* CSS yang telah diterapkan.

Ajaibnya, atau mungkin karena logika pemrograman kosmik yang aneh, itu berhasil. Perlahan, efek-efek aneh dari jamu CSS mulai memudar. Perabotan pelanggan kembali ke ukuran normal, angka-angka di laporan keuangan berhenti menari-nari dengan font konyol, dan bayi-bayi yang baru lahir tidak lagi memiliki pipi dengan *layout* asimetris.

Mbah Sutinah kembali meracik jamu dengan cara lama, mengandalkan intuisi, pengalaman, dan sesekali bisikan dari leluhur (yang jelas tidak pernah dengar soal CSS). Bambang, sedikit trauma, memutuskan untuk fokus pada proyek sampingannya: membuat website untuk komunitas pecinta batu akik, sebuah bidang yang dirasanya jauh lebih logis dan terstruktur daripada dunia jamu neneknya.

Meski begitu, kadang-kadang, jika Anda memesan jamu dari Mbah Sutinah di hari yang sangat lembab, Anda mungkin masih merasakan sedikit efek `opacity: 0.9;` pada pandangan Anda. Sekadar pengingat lembut tentang eksperimen singkat nan absurd ketika kode bertemu kunyit.

---
**Illustration:** "A slightly frazzled old Indonesian woman (Mbah Sutinah) wearing a traditional kebaya and jarik, standing behind her jamu stall. She's angrily pointing a large wooden spoon at her grandson (Bambang), a skinny young man with thick glasses wearing a t-shirt with `<HTML>` printed on it. Around them, jamu ingredients like ginger and turmeric have little paper notes stuck to them with CSS properties like `margin: 10px;` and `display: inline-block;`. A customer in the background looks confusedly at his own hand, which appears slightly transparent (`opacity: 0.8;`). The overall style is colorful, slightly chaotic, and humorous."