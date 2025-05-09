# Elemen Mengambang di Koridor Tiga

## Prolog yang Sama Sekali Tidak Perlu

SMA Negeri 13¾ Gerbang Utara bukanlah sekolah biasa. Tentu saja, setiap sekolah mengklaim dirinya tidak biasa, biasanya karena prestasi olimpiade matematika yang diraih murid bernama Kevin (selalu ada Kevin) atau karena tim basketnya pernah hampir masuk final tingkat kecamatan pada tahun 1998. Tapi SMA 13¾ Gerbang Utara berbeda dalam artian yang… lebih fundamental. Gedungnya, misalnya, dibangun dengan kemiringan 2,3 derajat ke arah barat daya, bukan karena kesalahan arsitektur, melainkan karena pendirinya percaya feng shui miring lebih hoki. Kantinnya hanya menjual makanan berwarna oranye pada hari Selasa. Dan yang paling relevan dengan kisah ini, mata pelajaran Teknologi Informatika diajarkan oleh seorang mantan peramal cuaca yang percaya bahwa kode HTML adalah bahasa kuno untuk berkomunikasi dengan roh leluhur digital.

Saya, Barnabas Pringgodigdo – jangan tanya soal nama, ini warisan kakek buyut yang kalah taruhan saat menamai saya – adalah salah satu penghuni ekosistem aneh ini. Sejujurnya, saya tidak terlalu peduli dengan kemiringan gedung atau menu kantin. Fokus saya adalah hierarki sosial sekolah yang rumitnya mengalahkan struktur folder proyek website pemerintah yang baru setengah jadi. Dan percayalah, hierarki di sini lebih cair dan membingungkan daripada properti `float: left;` tanpa `clear: both;`.

Semua ini, tentu saja, perspektif saya. Beberapa orang mungkin akan menceritakan kisah yang berbeda. Mereka mungkin akan bilang saya terlalu dramatis atau bahwa obsesi saya pada analogi web development sedikit… berlebihan. Tapi hei, siapa yang lebih tahu tentang struktur dan gaya sebuah cerita kalau bukan seseorang yang menghabiskan waktu luangnya mencoba membuat tombol *submit* formulir terlihat *sedikit* lebih menonjol dengan `box-shadow` yang kompleks? Justru karena pemahaman mendalam saya inilah, saya merasa paling kompeten untuk menceritakan Tragedi Selektor Kelas `.primadona` yang mengguncang sekolah kami semester lalu.

## Munculnya Konflik: Padding dan Margin Antarpribadi

Semua berawal dari audisi drama tahunan sekolah. Tahun ini, naskahnya adalah adaptasi modern dari legenda Malin Kundang, dengan Malin sebagai *influencer* yang dikutuk menjadi *feature phone* karena tidak mau *endorse* produk ibunya. Peran utama, Malin Milenial, diperebutkan oleh dua kubu utama di kelas kami: Geng Estetika Minimalis yang dipimpin oleh Adinda "div.utama" Lestari, dan Kelompok Brutalis Fungsional yang dikomandoi oleh Rahmat "<span>penting" Hidayat.

Adinda adalah definisi berjalan dari `#FFFFFF` dengan `border-radius: 50%;` – sempurna, halus, dan disukai semua orang (kecuali, tentu saja, Kelompok Brutalis). Dia percaya bahwa akting, seperti desain web yang baik, haruslah bersih, intuitif, dan memiliki banyak *whitespace* emosional. Rahmat, di sisi lain, adalah perwujudan dari `* { background-color: red !important; color: yellow; font-family: 'Comic Sans MS'; }` – mencolok, agak norak, tapi tak bisa diabaikan. Baginya, akting adalah tentang ekspresi mentah, *hard-coded*, tanpa perlu *styling* berlebihan.

Saya? Saya terjebak di tengah. Secara teknis, saya lebih condong ke estetika Adinda, tapi saya harus mengakui, energi Rahmat memang memiliki *z-index* yang tinggi. Masalahnya, persaingan mereka mulai merembet ke area lain. Di kantin, mereka duduk berjauhan seolah ada `margin: 100px;` tak terlihat di antara meja mereka. Di koridor, mereka saling menghindari seolah-olah yang satu memiliki `position: absolute;` dan yang lain `position: relative;` dalam *container* yang sama, menciptakan *layout* sosial yang kacau.

"Barnabas," desah Adinda suatu hari, menyeruput jus jeruknya (hari itu Selasa), "Aku tidak tahan lagi. Rahmat itu seperti `<div>` kosong tanpa *styling*. Mengganggu aliran dokumen... maksudku, aliran sosial."

"Dia itu `inline-block` yang mengganggu!" balas Rahmat di kesempatan lain, hampir menumpahkan es tehnya (yang secara misterius berwarna oranye juga). "Selalu mencoba mengambil ruang lebih dari yang seharusnya! Butuh `display: none;` segera!"

Saya hanya bisa mengangguk prihatin, sambil diam-diam mencatat penggunaan metafora mereka. Ini menarik. Seolah-olah logika CSS yang mengatur tampilan halaman web, entah bagaimana, mulai merasuki dan mengatur interaksi sosial di sekolah kami. Atau mungkin hanya saya yang terlalu banyak begadang mengurus *bug* *cross-browser*. Sulit dibedakan akhir-akhir ini. Yang jelas, saya mulai merasa ada sesuatu yang lebih besar sedang bermain di sini, sesuatu di luar persaingan biasa. Ada semacam *script* tak terlihat yang berjalan di latar belakang, memanipulasi *event listener* sosial kami.

Oh, dan ada satu detail kecil yang mungkin penting, mungkin juga tidak. Pak Bronto, guru TI kami yang mantan peramal cuaca itu, belakangan ini sering terlihat menggumamkan sesuatu tentang "konflik elemen induk" dan "warisan properti yang tidak diinginkan" sambil memegang sebuah remot TV universal berwarna ungu kusam yang selalu dibawanya ke mana-mana. Saya pikir itu tidak relevan saat itu. Tentu saja saya salah.

## Eskalasi: !important dan Sabotase Digital-Analog

Ketegangan memuncak saat gladi resik. Properti panggung mulai menunjukkan keanehan. Batu besar tempat Malin berdiri sebelum dikutuk, yang seharusnya kokoh (`position: static;`), tiba-tiba menjadi `position: fixed;` relatif terhadap proyektor, membuatnya tampak melayang aneh setiap kali ada perubahan *slide* latar belakang. Mikrofon Adinda tiba-tiba memiliki *gain* setinggi langit (`font-size: 300%;` dalam istilah audio), sementara mikrofon Rahmat malah seperti disetel ke `opacity: 0.1;`.

Kecurigaan langsung tertuju pada masing-masing kubu. Geng Estetika menuduh Kelompok Brutalis melakukan sabotase kasar. Kelompok Brutalis balas menuduh Geng Estetika menggunakan trik licik yang tersembunyi (`visibility: hidden;` tapi masih memakan ruang).

"Ini pasti ulah Rahmat!" seru Adinda, hampir menangis di balik panggung. "Dia menempelkan `!important` pada semua properti buruk ini!"

"Bohong!" bentak Rahmat, wajahnya merah seperti warna *error* validasi W3C. "Justru Adinda yang menggunakan `pseudo-element ::before` dan `::after` untuk menyisipkan kesialan di mana-mana!"

Di tengah kekacauan itu, saya menemukan secarik kertas catatan di bawah kursi penonton. Isinya hanya satu baris kode aneh: `.drama-sekolah * { transition: all 0.5s ease-in-out; filter: hue-rotate(180deg); }`. Entah kenapa, kode ini terasa familiar, seperti pernah saya lihat di suatu tempat… mungkin di layar monitor Pak Bronto saat dia sedang 'meramal' cuaca *bandwidth* sekolah? Saya simpan catatan itu, berpikir ini mungkin hanya sampah. Lagi-lagi, saya salah.

Pak Bronto sendiri tampak tenang di tengah badai. Dia hanya mondar-mandir sambil sesekali mengarahkan remot ungunya ke arah panggung atau ke arah siswa yang sedang berdebat, seolah sedang mengganti *channel* realitas. "Tenang, anak-anak," katanya dengan nada datar, "Semua ini hanyalah *bug rendering* minor dalam *layout* kehidupan. Coba *refresh* perspektif kalian."

Saya mulai curiga. Sangat curiga. Tapi siapa yang akan percaya kalau guru TI mereka adalah dalang di balik kekacauan drama sekolah menggunakan remot TV universal? Kedengarannya seperti plot film komedi kelas B yang ditulis oleh AI yang baru belajar humor.

## Klimaks Selektor dan Resolusi Mengambang

Malam pementasan tiba. Udara di aula terasa tegang, seperti server yang kelebihan beban permintaan HTTP. Adinda dan Rahmat berdiri di sisi panggung yang berlawanan, saling melirik tajam, siap untuk pertarungan final mereka – bukan dengan dialog, tapi dengan tatapan penuh kode kebencian tersembunyi.

Saat adegan puncak hampir tiba – momen Malin akan dikutuk – lampu panggung tiba-tiba berkedip-kedip liar, proyektor menampilkan *screensaver* pipa-pipa 3D klasik Windows, dan sistem suara mengeluarkan bunyi *dial-up modem* yang menyayat hati. Kekacauan total.

Di tengah kepanikan, saya melihatnya. Pak Bronto berdiri di balkon teknisi, tidak panik sama sekali. Dia mengangkat remot ungu itu tinggi-tinggi, menekantombbol merah besar dengan senyum tipis. Dan tiba-tiba… semuanya berhenti. Lampu normal, proyektor mati, suara hening.

Semua mata tertuju padanya.

"Baiklah, baiklah," kata Pak Bronto melalui mikrofon yang entah bagaimana sekarang berfungsi sempurna. "Eksperimen sosial saya tampaknya sedikit… di luar kendali *container*."

Dia turun ke panggung, remot masih di tangan. "Kalian lihat," jelasnya kepada audiens yang bingung, "Saya hanya ingin membuktikan teori saya. Bahwa prinsip-prinsip *Cascading Style Sheets* tidak hanya berlaku untuk halaman web, tapi juga untuk interaksi manusia. Hirarki, spesifisitas, warisan… semuanya ada di sini."

"Jadi… Bapak yang menyebabkan semua ini?" tanya Adinda, tidak percaya.

"Secara teknis, ya," jawab Pak Bronto. "Saya hanya memberikan sedikit 'styling' eksternal pada dinamika kalian. Sedikit `margin` di sana, `padding` di sini, beberapa properti `transform` untuk melihat bagaimana kalian bereaksi. Remot ini? Ini bukan remot TV biasa. Ini adalah Antarmuka Dinamis Universal. Saya memodifikasinya untuk memanipulasi… yah, sebut saja 'properti elemen' di sekitar kita. Termasuk properti panggung dan emosi remaja yang mudah berubah."

Rahmat melongo. "Jadi… persaingan kami… mikrofon rusak… batu melayang… itu semua… CSS Bapak?"

"Tepat!" kata Pak Bronto bangga. "Dan kalian semua adalah elemen dalam *Document Object Model* sosial saya! Saya ingin melihat apakah konflik antara `.estetika-minimalis` dan `.brutalis-fungsional` bisa diselesaikan dengan menerapkan *selector* universal yang tepat."

Saat itulah saya teringat catatan yang saya temukan. `.drama-sekolah * { transition: all 0.5s ease-in-out; filter: hue-rotate(180deg); }`. Itu adalah kode yang dia gunakan untuk kekacauan terakhir tadi! Transisi dan perubahan warna total! Remot itu adalah alat untuk 'menyuntikkan' CSS ke realitas!

"Tapi kenapa, Pak?" tanya saya, mengeluarkan catatan itu. "Kenapa melakukan ini?"

Pak Bronto menatap remot ungunya dengan pandangan menerawang. "Karena saya bosan," jawabnya enteng. "Dan karena warna oranye di kantin pada hari Selasa benar-benar mengganggu `color-scheme` visual saya. Saya pikir sedikit kekacauan akan… menyeimbangkan palet warna kehidupan sekolah."

Motifnya ternyata sesederhana dan seabsurd itu. Bukan konspirasi besar, bukan dendam kesumat. Hanya seorang guru TI yang bosan dan terlalu banyak berpikir tentang CSS, ditambah akses ke teknologi yang seharusnya tidak ada.

Bagaimana akhirnya? Anehnya, setelah pengakuan Pak Bronto, ketegangan antara Adinda dan Rahmat menguap begitu saja. Mungkin karena absurditas situasi membuat persaingan mereka terasa konyol. Atau mungkin Pak Bronto menekan tombol `reset-styles.css` pada remotnya. Siapa tahu?

Pementasan dibatalkan, tentu saja. Pak Bronto diskors selama dua minggu (hukuman yang anehnya ringan, mungkin karena kepala sekolah tidak mengerti penjelasannya dan hanya menganggapnya stres). Remot ungunya disita, meskipun saya punya firasat dia punya cadangan.

Dan saya? Saya kembali ke dunia saya, mencoba menerapkan `display: grid;` pada jadwal pelajaran saya dan memberikan `border: 1px solid black;` pada batasan kesabaran saya. Kisah ini mungkin terdengar tidak masuk akal. Mungkin saya salah mengingat detailnya. Mungkin Pak Bronto hanya bercanda dan kekacauan itu murni kebetulan teknis. Tapi setiap kali saya melihat elemen `<div>` yang posisinya aneh di halaman web, atau ketika dua orang berdebat sengit tentang spasi antar baris, saya tidak bisa tidak teringat pada Tragedi Selektor Kelas `.primadona` dan remot ungu misterius itu. Realitas, seperti CSS, terkadang memang sangat, sangat aneh dan sulit di-debug. Dan mungkin, hanya mungkin, naratornya memang tidak sepenuhnya bisa dipercaya.

---
**Illustration:** "An eccentric, middle-aged Indonesian IT teacher (Pak Bronto) standing triumphantly on a chaotic school stage, holding aloft a bizarre purple universal remote control. Below him, two teenagers (Adinda, elegant and minimalist; Rahmat, bold and clashing) look stunned. Stage props are behaving weirdly: a large styrofoam rock is floating mid-air (`position: fixed`), stage lights flicker erratically, and a projector displays the classic Windows 3D Pipes screensaver. The overall style is humorous, absurd, slightly surreal, reminiscent of quirky indie comics."