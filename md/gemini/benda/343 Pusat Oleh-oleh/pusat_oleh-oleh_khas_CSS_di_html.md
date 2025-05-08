# Kode Keripik Kentang Yang Hilang

## Sebuah Toko Bernama Kebingungan Visual

Barnaby Button, seorang pria yang menganggap tag `<div>` yang tidak ditutup dengan benar sebagai bentuk kejahatan terhadap kemanusiaan, mendapati dirinya terdampar. Bukan terdampar di pulau tropis atau di tengah badai salju antargalaksi—meskipun itu mungkin akan lebih bisa diprediksi—melainkan terdampar di depan sebuah bangunan berwarna jingga menyakitkan mata yang mengklaim sebagai "Pusat Oleh-Oleh Khas Rona Senja". Nama itu sendiri sudah merupakan sebuah kontradiksi; Rona senja biasanya diasosiasikan dengan warna-warna lembut yang menenangkan, bukan warna yang membuat retina ingin mengajukan surat pengunduran diri.

Barnaby ada di sini karena serangkaian peristiwa yang melibatkan ban mobil kempes, sinyal ponsel yang memutuskan untuk berlibur lebih awal, dan peta digital yang bersikeras bahwa satu-satunya peradaban dalam radius 50 kilometer adalah toko ini. Dia butuh bantuan, atau setidaknya tempat berteduh dari terik matahari yang seolah memiliki dendam pribadi padanya. Tapi begitu melangkah masuk, dia menyadari bahwa masalahnya mungkin baru saja dimulai.

Interior toko itu adalah sebuah serangan visual yang terkoordinasi dengan buruk. Rak-rak kayu reyot dijejali barang-barang yang definisinya tentang "khas" tampaknya sangat longgar. Ada gantungan kunci berbentuk terong dengan topi koboi, asbak keramik yang dilukis menyerupai brokoli marah, dan serangkaian T-shirt dengan slogan seperti "Saya Mengunjungi [Nama Kota yang Tidak Jelas Ini] dan Yang Saya Dapat Hanyalah Kaus Ini dan Ruam Misterius". Semuanya tampak salah tempat, seolah seorang kurator museum yang sedang mabuk berat mencoba menata ulang gudang barang bekas.

Tapi bukan sekadar ketidakserasian estetika yang mengganggu Barnaby. Sebagai seseorang yang menghabiskan sebagian besar hidupnya memastikan elemen-elemen di layar komputer sejajar dengan presisi piksel, dia merasakan ada *sesuatu* yang secara aktif salah dengan tata letak fisik toko ini. Misalnya, setiap kali pintu depan berderit terbuka, seluruh baris patung kucing pembawa nanas di rak dekat jendela akan bergeser sekitar 3 piksel—maaf, 3 *milimeter*—ke kiri, sebelum kembali ke posisi semula dengan sentakan kecil yang nyaris tak terlihat. Ini bukan getaran biasa; ini terlalu presisi, terlalu… *terprogram*.

## Ketika Padding Bertemu Batik

"Ada yang bisa dibantu, Mas?" Suara serak bernada datar memecah lamunan Barnaby tentang properti `transform: translateX(-3mm);`.

Di belakang meja kasir yang terbuat dari drum minyak bekas yang dicat motif batik (sebuah pilihan desain yang menimbulkan lebih banyak pertanyaan daripada jawaban), berdiri seorang pria paruh baya dengan kumis lebat yang tampaknya menentang gravitasi. Dia mengenakan kemeja batik yang warnanya bersaing dengan dinding toko dalam hal potensi menyebabkan migrain. Nametagnya bertuliskan "Sardi - Penata Gaya Kenangan".

"Eh, ya," Barnaby tergagap, mencoba mengabaikan sensasi bahwa kumis Pak Sardi mungkin memiliki *z-index* yang lebih tinggi dari bagian wajah lainnya. "Mobil saya mogok di luar. Apa ada telepon atau bengkel di sekitar sini?"

Pak Sardi memiringkan kepalanya, tatapannya kosong sejenak, seolah sedang memproses *query*. "Telepon? Tentu. Tapi sinyalnya agak… *erratic*. Tergantung *viewport*-nya, Mas. Kalau Mas berdiri di dekat jendela sana," dia menunjuk ke arah rak kucing pembawa nanas, "kadang *bandwidth*-nya lebih bagus. Tapi hati-hati, *padding* rak itu agak sempit. Jangan sampai *overflow*."

Barnaby mengerjap. *Viewport? Padding? Overflow?* Apakah pria ini baru saja menjelaskan masalah sinyal telepon menggunakan terminologi CSS?

"Maaf?"

"Bengkel terdekat ada di kota sebelah," lanjut Pak Sardi, mengabaikan kebingungan Barnaby. "Sekitar 20 kilometer. Mungkin Mas mau lihat-lihat dulu? Kami punya koleksi magnet kulkas terbaru. *Grid layout*-nya baru kami perbarui minggu lalu. Lebih *responsive* sekarang." Dia menunjuk ke papan logam di mana magnet-magnet aneka bentuk (termasuk satu yang berbentuk seperti diagram alir database) tertempel dengan kerapian yang mencurigakan.

Barnaby merasa pusing. Dia mendekati rak T-shirt, mencoba mencari sesuatu yang normal. Dia menyentuh salah satu kaus (yang bergambar capung mengendarai sepeda motor), dan tiba-tiba merasakan sengatan listrik statis kecil. Seketika, warna kaus itu berubah dari biru pudar menjadi hijau limau terang.

"Ah, maaf, Mas," kata Pak Sardi tanpa terkejut. "Itu *hover effect*-nya agak sensitif. Mungkin *transition duration*-nya perlu diatur ulang. Kami masih dalam tahap *beta testing* untuk koleksi garmen interaktif."

Barnaby mundur selangkah. Ini tidak mungkin nyata. Toko ini bukan sekadar aneh; toko ini beroperasi berdasarkan prinsip-prinsip desain web yang entah bagaimana diterapkan pada dunia fisik. Kegilaan macam apa ini?

## Inspeksi Elemen Tingkat Lanjut

Obsesi Barnaby terhadap keteraturan, yang biasanya diarahkan pada kode, kini tersulut oleh kekacauan terstruktur di sekelilingnya. Dia *harus* tahu apa yang terjadi. Mengabaikan tujuan awalnya mencari bantuan, dia mulai "menginspeksi elemen" toko tersebut.

Dia memperhatikan bahwa lampu di atas rak kerajinan tangan dari batok kelapa akan meredup sedikit setiap kali seseorang menyebut kata "diskon"—sebuah *event listener* yang aneh. Dia juga melihat bahwa pola pada taplak meja batik di meja dekat pintu berubah warna tergantung pada jumlah pelanggan di dalam toko—mungkin semacam *selector* `:nth-child` yang diterapkan pada manusia?

"Pak Sardi," kata Barnaby, mencoba terdengar setenang mungkin, "Bagaimana… bagaimana semua ini bekerja?"

Pak Sardi tersenyum tipis, senyum seseorang yang menyimpan rahasia teknologi yang absurd. "Pendiri toko ini, almarhum Pak Budiman, dulunya seorang *frontend developer* legendaris," jelasnya. "Ketika pensiun, dia bosan membuat website yang hanya ada di layar. Dia ingin menciptakan sesuatu yang *tangible*, sesuatu yang bisa disentuh, tapi tetap mempertahankan keindahan dan keteraturan kode."

Dia memberi isyarat agar Barnaby mengikutinya ke belakang toko, melewati tirai manik-manik yang mengeluarkan suara *bloop* lembut saat dilewati (efek suara yang tidak perlu, pikir Barnaby). Di sana, di dinding belakang, terdapat sebuah panel besar yang tampak seperti instalasi seni modern yang gagal. Alih-alih kabel listrik, panel itu dipenuhi untaian benang berwarna-warni yang terhubung ke kristal-kristal kecil yang berkilauan redup. Di samping beberapa untaian benang, tertempel label-label kecil tulisan tangan.

Barnaby mendekat dan membaca salah satunya: `#rak-kucing-nanas { position: relative; left: 0; transition: left 0.1s ease-out; } #rak-kucing-nanas:door-open-event { left: -3mm; }`. Di label lain: `.kaos-capung-bermotor { background-color: #bada55; transition: background-color 0.3s; } .kaos-capung-bermotor:hover { background-color: #lime; }`.

Ini benar-benar *Cascading Style Sheets* fisik. Benang-benang itu adalah *selectors* dan *properties*, kristal-kristal itu adalah *values*, dan entah bagaimana semua ini terhubung ke setiap objek di toko, mengatur penampilan dan bahkan perilaku mikro mereka. Ini adalah perpaduan paling gila antara kerajinan tangan, elektronika aneh, dan obsesi pemrograman web yang pernah Barnaby bayangkan.

## Debugging Dengan Benang dan Kristal

"Luar biasa," gumam Barnaby, campuran antara ngeri dan kagum.

"Ya, sampai ada *bug*," desah Pak Sardi, ekspresinya muram. "Masalahnya ada di sini." Dia menunjuk ke bagian panel yang tampak sedikit lebih kusut dari yang lain. "Properti untuk rak keripik kentang andalan kami. Tiba-tiba saja properti `display: none;` aktif secara acak untuk beberapa pelanggan. Terutama yang pakai kacamata bulat, entah kenapa. Mungkin ada konflik dengan *user agent stylesheet* kacamata mereka?"

Barnaby menatap label yang ditunjuk Pak Sardi: `.rak-keripik:user-has-round-glasses { display: none !important; /* Kenapa ini ada di sini?! - SB */ }`. Komentar di kodenya bahkan ditulis oleh Pak Sardi sendiri.

"Omzet kami anjlok, Mas!" keluh Pak Sardi. "Keripik kentang rasa rendang itu sumber pendapatan utama kami! Kalau Mas bisa memperbaikinya… saya beri diskon seumur hidup untuk gantungan kunci terong bertopi koboi?"

Tawaran itu sama sekali tidak menarik, tapi tantangan teknisnya? Itu adalah panggilan jiwa bagi Barnaby. Memperbaiki CSS yang rusak, bahkan jika CSS itu terbuat dari benang dan kristal di toko oleh-oleh paling aneh di dunia, adalah sesuatu yang tidak bisa dia tolak.

Maka, dimulailah sesi *debugging* paling aneh dalam sejarah pemrograman. Barnaby, berbekal pinset dan diagram alir yang digambar Pak Sardi di belakang nota penjualan lama, mulai mengurai benang-benang properti `display`. Dia harus hati-hati mengganti kristal `none` dengan kristal `block` (yang anehnya terasa sedikit lebih hangat saat disentuh). Setiap kali dia menyentuh untaian yang salah, dia merasakan sengatan listrik statis dan salah satu boneka monyet di rak sebelah akan berkedip genit padanya.

Setelah sekitar satu jam yang terasa seperti selamanya, diiringi komentar Pak Sardi tentang pentingnya *code commenting* yang baik dan bahaya menggunakan `!important` secara sembarangan, Barnaby berhasil mengisolasi dan menghapus aturan CSS yang bermasalah itu. Terdengar bunyi *klik* lembut dari arah rak keripik, seolah rak itu baru saja menghela napas lega.

## Margin Kesadaran yang Bergeser

"Berhasil!" seru Pak Sardi, matanya berbinar (atau mungkin itu hanya pantulan cahaya dari kristal `block` yang baru dipasang). "Rak keripiknya sekarang *visible* secara konsisten! Terima kasih, Mas! Hutang budi saya *render* selamanya!"

Barnaby hanya bisa mengangguk lemas, otaknya terasa seperti baru saja mencoba mem-parse seluruh internet melalui sedotan. Dia menerima gantungan kunci berbentuk kurung kurawal `{}` sebagai tanda terima kasih (dia berhasil menawar dari terong bertopi koboi).

Saat dia akhirnya melangkah keluar dari Pusat Oleh-Oleh Khas Rona Senja—mobilnya secara misterius sudah diperbaiki oleh "mekanik panggilan otomatis berbasis *geolocation API*" yang dipanggil Pak Sardi—Barnaby merasa dunianya sedikit bergeser. Bukan pergeseran fisik seperti rak kucing pembawa nanas, tapi pergeseran dalam kesadarannya.

Dia mungkin tidak akan pernah bisa melihat properti `margin` atau `padding` tanpa membayangkan benang berwarna dan kristal berkilauan. Dia mungkin akan selamanya curiga setiap kali sebuah objek di dunia nyata tampak sedikit tidak sejajar. Dan dia pasti tidak akan pernah meremehkan kekuatan destruktif dari deklarasi `!important` yang ditempatkan dengan buruk, baik di dunia digital maupun di toko oleh-oleh paling aneh di pinggiran peradaban. Dunia, tampaknya, jauh lebih terstruktur—dan jauh lebih mudah rusak—daripada yang pernah ia bayangkan.

---
**Illustration:** "A frantic looking man (Barnaby) wearing a slightly singed programmer t-shirt, tangled in colorful yarn and tiny glowing crystals spilling from an open wall panel inside a bizarrely decorated souvenir shop. Around him, absurd souvenirs like eggplants with cowboy hats and angry broccoli ashtrays look on. The shopkeeper (Pak Sardi) with an impossibly large mustache offers him a curly brace `{}` keychain with a deadpan expression."