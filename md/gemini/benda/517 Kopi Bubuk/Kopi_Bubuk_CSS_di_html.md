# Realitas dengan Padding Lima Piksel

Purnomo Wibisono, atau Purwo sebagaimana ia lebih suka dikenal—meskipun beberapa pelanggan bandel (yang jumlahnya bisa dihitung dengan jari tangan yang sedang tidak memegang cangkir) bersikeras memanggilnya "Mas Purwoceng" akibat kesalahpahaman fonetik di masa lalu yang melibatkan pesanan jamu dan koneksi internet yang buruk—menatap nanar ke arah toples kaca berisi biji kopi berwarna aneh di sudut rak paling atas kedainya. Toples itu berlabel tulisan tangan miring yang hampir tak terbaca: "Floatea Leftenan". Ia tidak ingat dari mana mendapatkannya. Mungkin hadiah dari pelanggan eksentrik, atau mungkin ia menemukannya terselip di antara karung goni berisi biji robusta Sidikalang murah yang ia beli grosiran minggu lalu. Yang jelas, warnanya hijau pucat kebiruan, seperti lumut yang baru saja menyerah pada musim kemarau, dan mengeluarkan aroma samar seperti ozon bercampur vanili dan kaus kaki basah. Ia belum pernah berani menyeduhnya. Kedai kopinya, "Titik Koma Kopi", lebih sering menjadi tempat persinggahan lalat daripada pelanggan, jadi eksperimen berisiko tinggi tidak ada dalam daftar prioritasnya. Prioritasnya saat ini adalah bagaimana membayar tagihan listrik tanpa harus menjual mesin *espresso* tua yang bunyinya mirip traktor sedang batuk.

Di belahan kota lain, di dalam sebuah kubikel berwarna *beige* yang menyedihkan di lantai 17 Gedung Menara Angkasa Pura-Pura Megah, Tiara Lestari—atau TL, singkatan yang melekat karena kebiasaannya menyerahkan laporan *selalu* mendekati *deadline*—sedang berperang dengan musuh bebuyutannya: Cascading Style Sheets. Bukan sembarang CSS, tapi CSS yang mengatur tampilan antarmuka sistem manajemen inventaris internal perusahaan penjual staples dan penjepit kertas, PT Klip Jaya Sentosa. Sistem ini, yang dibangun oleh seorang *intern* musim panas lima tahun lalu yang kemudian menghilang secara misterius (rumornya ia bergabung dengan sirkus keliling sebagai penyeimbang bola), memiliki kode yang lebih menyerupai tumpahan spageti digital daripada struktur logis. Hari ini, masalahnya adalah sebuah `div` berisi daftar staples ukuran jumbo yang secara konsisten menolak untuk ditampilkan. Setelah berjam-jam melotot ke layar, TL menemukan baris kode biang keroknya: `margin-top: -9999px;`. Sebuah solusi elegan untuk menyembunyikan elemen, jika saja elemen itu memang dimaksudkan untuk disembunyikan.

"Siapa yang waras menulis kode seperti ini?" gumam TL pada monitornya, yang hanya membalas dengan dengungan rendah kipas pendingin. Dengan frustrasi, ia mengetikkan solusi cepat dan kotor, sebuah deklarasi `!important` yang terasa seperti mengakui kekalahan intelektual: `#daftarStaplesJumbo { margin-top: 0 !important; visibility: visible !important; }`. Ia menekan Ctrl+S, lalu F5 untuk me-refresh halaman *staging*. Daftar staples jumbo muncul dengan gagah berani. TL menghela napas lega, tidak menyadari bahwa di sisi lain kota, di kedai "Titik Koma Kopi", sebuah pot bunga berisi kaktus mini tiba-tiba menjadi transparan selama 0.7 detik sebelum kembali normal. Purwo, yang saat itu sedang menghitung jumlah semut di meja nomor tiga, hanya mengedipkan mata, mengira itu hanya efek dari kurang tidur atau terlalu banyak menghirup aroma kopi basi.

## Kegelisahan Kafein dan Kode

Rasa lega TL hanya bertahan sebentar. Lima belas menit kemudian, email masuk dari bagian gudang. "Mbak TL, sistemnya error lagi. Sekarang semua tombol 'Tambah Stok' warnanya jadi magenta terang dan font-nya Comic Sans. Tolong segera diperbaiki, kami tidak bisa membedakan mana tombol asli mana tombol mainan."

TL mengerang. Ia bersumpah tidak menyentuh *styling* tombol. Ini pasti efek samping tak terduga dari deklarasi `!important`-nya tadi. CSS memang seperti rumah kartu; sentuh satu, yang lain ikut bergoyang. Merasa butuh kafein dosis tinggi untuk menghadapi kekacauan ini, TL memutuskan untuk mencari kedai kopi terdekat yang bukan berasal dari jaringan waralaba global yang kopinya terasa seperti air cucian baterai. Pencarian cepat di peta digital membawanya ke sebuah nama yang aneh: "Titik Koma Kopi". "Setidaknya namanya relevan dengan pekerjaanku," pikir TL getir.

Kedai itu kecil, terjepit di antara toko reparasi ponsel dan warung makan Padang. Aromanya kuat, campuran antara kopi yang baru digiling dan sesuatu yang samar-samar mengingatkan TL pada bau debu di perpustakaan tua. Di balik konter, seorang pria kurus dengan kacamata tebal tampak sedang berdebat sengit dengan seekor lalat.

"Permisi," kata TL ragu.

Pria itu, Purwo, tersentak kaget. Lalat itu memanfaatkan momen untuk kabur. "Oh, eh, selamat datang! Mau pesan apa? Kami punya... kopi." Ia menunjuk ke daftar menu tulisan tangan yang sebagian tertutup oleh noda kopi berbentuk seperti peta pulau Sulawesi.

"Saya butuh kopi paling kuat yang Mas punya," ujar TL, mengempaskan tas laptopnya ke salah satu meja kayu reyot. "Hari ini kode saya rasanya mau meledakkan alam semesta."

Purwo manggut-manggut penuh simpati. "Kode, ya? Saya tidak terlalu paham soal itu, tapi saya paham soal ledakan. Pernah sekali saya salah mengatur tekanan mesin *espresso*, hasilnya buih susunya menempel di langit-langit selama tiga hari. Ngomong-ngomong soal aneh," lanjut Purwo, matanya melirik ke toples "Floatea Leftenan" di rak atas, "Saya baru saja iseng mencoba menggiling sedikit biji kopi aneh ini. Aromanya... unik." Ia mengangkat bahu. "Mungkin hanya imajinasi saya, tapi setelah menghirup debunya, pot kaktus saya tadi seperti berkedip."

TL, yang otaknya sudah terlalu penuh dengan properti CSS dan *selector* aneh, hanya setengah mendengarkan. "Mungkin kaktusnya butuh `opacity: 0.5; transition: opacity 0.5s ease-in-out;`," gumamnya tanpa sadar.

Purwo memiringkan kepala. "Opacity? Transisi? Itu jenis pupuk baru?"

"Bukan, itu... ah, sudahlah. Americano saja, Mas. Dobel shot."

Sambil menunggu kopinya, TL membuka laptopnya lagi, mencoba melacak sumber masalah tombol magenta dan Comic Sans. Ia membuka *developer tools* di browsernya, memeriksa *computed styles* untuk tombol sialan itu. Tidak ada properti `color: magenta` atau `font-family: 'Comic Sans MS'` yang dideklarasikan secara eksplisit. Ini semakin aneh. Rasanya seperti ada *stylesheet* tak terlihat yang meng-override gayanya.

Saat Purwo meletakkan cangkir Americano panas di depannya, TL iseng mengetikkan sesuatu di konsol JavaScript browsernya, sebuah eksperimen kecil untuk menguji hipotesis gilanya: `document.querySelector('.cangkir-kopi-saya').style.border = '1px solid red';`

Tidak terjadi apa-apa di layar laptopnya. Tentu saja tidak, pikir TL, itu kan hanya kode di browser lokal. Tapi kemudian, ia menunduk ke cangkir kopinya. Di sekeliling bibir cangkir keramik putih itu, kini terukir sebuah garis merah tipis yang presisi. Sangat tipis, nyaris tak terlihat, tapi jelas ada di sana.

"Mas," kata TL pelan, suaranya bergetar. "Cangkir ini... tadi ada garis merahnya?"

Purwo mendekat, menyipitkan mata di balik kacamatanya. "Hah? Garis merah? Tidak, ini cangkir standar dari Koperasi Pemasok Perlengkapan Kafe 'Margin Otomatis'. Selalu putih polos, kecuali kalau kena noda kopi tentunya." Ia menggosok bibir cangkir itu dengan ibu jarinya. Garis merah itu tetap ada. "Lho? Kok aneh?"

Jantung TL berdegup kencang. Ia melihat ke layar laptopnya, lalu ke cangkir, lalu ke Purwo, lalu ke toples kopi hijau kebiruan di rak atas. Sebuah gagasan yang sangat tidak masuk akal, sangat absurd, mulai terbentuk di benaknya. "Mas... kopi yang Mas giling tadi... yang warnanya aneh itu..."

Purwo mengikuti arah pandang TL. "Oh, yang Floatea Leftenan? Kenapa memang?"

"Boleh saya lihat?"

## Manual Mesin Kopi dan Departemen yang Tidak Perlu

Purwo menurunkan toples itu dengan hati-hati. Aroma ozon-vanili-kaus kaki basah kini lebih kuat. TL membuka laptopnya lagi. "Coba, Mas, dekatkan kopinya ke laptop saya."

Dengan ragu, Purwo mendekatkan toples terbuka itu. TL mengetikkan perintah CSS lain di konsolnya, kali ini menargetkan elemen abstrak: `.toples-kopi-aneh { box-shadow: 5px 5px 15px rgba(0,0,0,0.5); }`

Seketika, bayangan halus namun jelas muncul di permukaan meja kayu di bawah toples itu, seolah-olah ada sumber cahaya tak terlihat yang menyorotnya dari sudut tertentu. Bayangan itu persis seperti yang diharapkan dari properti `box-shadow` yang ia ketik.

Purwo ternganga. "I-itu... bagaimana?"

"Saya tidak tahu," bisik TL. "Tapi sepertinya... kopi ini... entah bagaimana... terhubung dengan CSS."

Mereka menghabiskan satu jam berikutnya melakukan eksperimen hati-hati. Hasilnya konsisten dan membingungkan. Kode CSS yang diketik TL di laptopnya, ketika berada dalam 'radius pengaruh' bubuk kopi Floatea Leftenan (sekitar satu meter, mereka menyimpulkan setelah beberapa kali mencoba), mampu memodifikasi properti visual objek nyata di sekitarnya. `.meja:hover { background-color: lightblue; }` membuat permukaan meja berubah warna menjadi biru muda saat disentuh. `img.logo-kedai { filter: blur(3px); }` membuat logo "Titik Koma Kopi" yang dicat di dinding tampak kabur.

"Ini gila," kata Purwo, memijat pelipisnya. "Jadi selama ini, kalau saya menyeduh kopi yang salah, saya bisa saja tidak sengaja mengubah warna kucing tetangga jadi kuning neon?"

"Secara teori... mungkin?" jawab TL, sama bingungnya. "Tapi bagaimana caranya? Dan kenapa hanya kopi ini? Kopi biasa tidak berefek apa-apa."

Saat itulah TL teringat sesuatu. Mesin kopi otomatis di kantornya. Mesin yang sama yang terhubung dengan sistem inventaris yang CSS-nya bermasalah. Ia pernah iseng mengunduh manual digitalnya saat bosan menunggu *update* Windows. Ia membuka file PDF itu di laptopnya. Sebagian besar isinya standar: cara mengisi air, cara membersihkan filter, peringatan agar tidak memasukkan tangan ke penggiling biji. Tapi di bagian akhir, ada beberapa halaman apendiks yang aneh, ditulis dalam format yang mirip dokumentasi teknis, tetapi dengan istilah-istilah yang tidak masuk akal.

**APENDIKS C: Konfigurasi Parameter Realitas Dasar**

```css
/* PERINGATAN: Modifikasi parameter berikut dapat menyebabkan
   ketidakstabilan estetika lokal. Hanya untuk teknisi Koperasi
   Kopi 'Margin Otomatis' yang bersertifikat. */

@media (reality-stability: stable) {
  body.physical-object {
    object-gravity: 9.80665ms2; /* Jangan diubah! */
    texture-roughness: variable;
    default-color-palette: #F5F5DC, #A0522D, #FFFFFF, #000000;
    ambient-light-level: auto;
  }

  .container.liquid#kopi {
    viscosity: low-medium;
    temperature-range: 85degC - 96degC;
    aroma-profile: complex; /* Lihat Apendiks D untuk daftar profil */
  }

  /* Kelas Khusus untuk Biji Varian Langka */
  .bean.type-FloateaLeftenan {
    reality-parsing-engine: active;
    css-binding-radius: 1.15m +/- 0.05m;
    dom-structure-sensitivity: high;
    potential-side-effects: [visual_flickering, minor_hue_shift, spontaneous_box_shadow];
  }
}
```

"Koperasi Kopi 'Margin Otomatis'," baca TL keras-keras. "Itu kan nama pemasok cangkir Mas?"

Purwo mengangguk. "Iya, mereka monopoli hampir semua perlengkapan kafe non-mesin di kota ini. Birokrasinya minta ampun."

"Dan lihat ini," TL menunjuk ke baris `.bean.type-FloateaLeftenan`. "Kopi Mas. Tertulis 'reality-parsing-engine: active' dan 'css-binding-radius'. Ini... ini manual untuk memanipulasi realitas menggunakan kopi dan CSS?"

Sebelum mereka bisa mencerna implikasi yang absurd ini, pintu kedai terbuka dengan sedikit terlalu bersemangat. Seorang pria paruh baya berperawakan gempal, mengenakan seragam petugas parkir yang sedikit kebesaran dan kacamata hitam meskipun di dalam ruangan, melangkah masuk.

"Selamat siang," katanya dengan nada datar yang berusaha keras terdengar ramah. "Saya Broto, dari... uh... Dinas Pengawasan Tata Ruang dan Estetika Lingkungan. Ada laporan mengenai anomali visual di area ini. Apakah Anda berdua melihat sesuatu yang... tidak pada tempatnya? Seperti, katakanlah, cangkir yang tiba-tiba memiliki border merah atau bayangan aneh?"

Purwo dan TL saling pandang. Keberadaan Dinas Pengawasan Tata Ruang dan Estetika Lingkungan saja sudah cukup aneh, apalagi petugasnya tahu persis apa yang baru saja mereka lakukan.

"Tidak, Pak," jawab Purwo cepat, berusaha menyembunyikan toples Floatea Leftenan di bawah meja. "Semuanya normal di sini. Mungkin hanya pantulan cahaya atau... lalat besar."

Pak Broto menyipitkan mata di balik kacamata hitamnya. "Lalat besar, ya? Menarik." Ia mengeluarkan sebuah buku catatan kecil dan pulpen multi-warna. "Bisa Anda deskripsikan ukuran dan... *font*... lalat tersebut?"

Sementara itu, di sebuah kantor bawah tanah tanpa jendela yang hanya diterangi oleh cahaya monitor dan lampu neon yang berkedip-kedip, seorang analis di Departemen Penyelarasan Estetika Benda Mati (DPEBM)—nama asli dari 'Dinas' yang disebutkan Pak Broto—menunjuk ke sebuah grafik di layarnya.

"Pak Kepala," katanya pada sosok bayangan di sudut ruangan. "Terdeteksi lonjakan penggunaan properti `box-shadow` dan `border` secara anomali di Sektor 7G. Bertepatan dengan aktivasi sementara `visibility: visible !important` pada entitas PT Klip Jaya Sentosa. Dan ada... konsentrasi tinggi partikel Floatea Leftenan."

Sosok bayangan itu menghela napas panjang, suara napasnya terdengar seperti kertas amplas digosokkan ke beton. "Kirim tim intervensi lapis kedua. Formulir B-7a, rangkap tujuh. Pastikan mereka membawa stempel 'URGENT tapi Tidak Terlalu Mendesak'."

## Z-Index di Bawah Nol dan Kopi Terakhir

Situasi di "Titik Koma Kopi" menjadi tegang. Pak Broto, yang jelas bukan sekadar tukang parkir gadungan, mulai mengajukan pertanyaan-pertanyaan yang semakin spesifik dan aneh.

"Jadi, Anda *tidak* secara sengaja mencoba menerapkan `pseudo-class :hover` pada perabotan bergerak?" tanyanya pada TL, sambil mencatat sesuatu dengan pulpen warna hijau neon.

"Tentu saja tidak!" sergah TL. "Itu kan... tidak mungkin!"

"Menurut Peraturan Penyelarasan Realitas No. 7 ayat 3b, hal itu memang dilarang keras," kata Pak Broto dengan nada puas. "Sanksinya berat. Bisa berupa pemformatan ulang preferensi warna pribadi atau wajib mengikuti kursus apresiasi seni minimalis selama tiga bulan."

Purwo menelan ludah. "Kami hanya... bereksperimen sedikit. Untuk ilmu pengetahuan?"

Pak Broto mendengus. "Ilmu pengetahuan yang tidak disetujui oleh Komite Etika Penyelarasan Estetika adalah vandalisme realitas, Bapak."

Di tengah perdebatan absurd ini, TL, yang masih memegang laptopnya, tanpa sadar jarinya mengetikkan sesuatu di keyboard saat ia mencoba mencari argumen balasan. Ia tidak sadar bahwa kursornya masih berada di dalam *developer tools*, dan ia baru saja secara tidak sengaja mengetikkan perintah CSS global yang sangat berbahaya:

`* { z-index: -1 !important; }`

Perintah itu, dalam dunia web, akan mencoba memaksa semua elemen di halaman untuk berada di lapisan paling bawah, di belakang elemen induknya. Dalam konteks realitas yang dimodifikasi oleh kopi Floatea Leftenan, efeknya jauh lebih dramatis.

Gedung Menara Angkasa Pura-Pura Megah, tempat kantor PT Klip Jaya Sentosa berada, tiba-tiba tampak 'tenggelam'. Bukan secara fisik—fondasinya masih kokoh tertanam di bumi—tetapi secara visual. Gedung itu seolah menjadi lapisan latar belakang, tembus pandang terhadap jalanan, mobil, dan bangunan lain di depannya. Orang-orang di jalanan mulai panik, menunjuk-nunjuk ke arah 'lubang' di lanskap kota tempat gedung itu seharusnya berdiri tegak. Di dalam gedung, para karyawan PT Klip Jaya Sentosa mendapati jendela mereka kini menampilkan pemandangan lapisan tanah dan pipa bawah tanah, meskipun mereka tahu mereka masih berada di lantai 17.

"Apa yang kamu lakukan?!" pekik Purwo saat melihat berita heboh di ponselnya.

TL membelalak ngeri ke arah layar laptopnya. "Aku... aku tidak sengaja... `z-index`..."

Pak Broto menghela napas panjang. "Baiklah. Ini sudah masuk kategori Insiden Kelas Tiga. Saya harus mengisi Formulir K-12 rangkap dua belas." Ia duduk di salah satu kursi, mengeluarkan setumpuk formulir dari tasnya, dan mulai menulis dengan khusyuk, mengabaikan kepanikan yang mulai melanda kota.

"Kita harus memperbaikinya!" seru TL. "Bagaimana caranya?"

"Floatea Leftenan!" sahut Purwo. "Manual itu bilang kopi ini bisa mem-parsing struktur DOM dunia nyata. Mungkin kita bisa menargetkan gedung itu secara spesifik!" Ia meraih toples kopi, yang isinya tinggal sedikit. "Tapi bagaimana kita 'menyeduh' kode CSS?"

TL berpikir cepat. "Kita tidak menyeduhnya. Kita 'mengaplikasikannya' saat kopi ini dalam kondisi paling aktif. Kapan itu? Saat digiling? Saat diseduh?"

"Manual mesin kopi!" Purwo menunjuk ke laptop TL. "Lihat lagi bagian kopi itu!"

TL cepat-cepat mencari. `.bean.type-FloateaLeftenan { ... dom-structure-sensitivity: high; potential-side-effects: [...] }` Tidak ada petunjuk soal aktivasi. Tapi kemudian matanya menangkap sesuatu di bagian lain, deskripsi properti CSS aneh: `@rule reality-rendering { trigger-event: precise-heat-application(94.7degC, 240s); catalyst: ground-particle-size(medium-fine); }`

"Panas! Kita butuh suhu dan waktu yang presisi! Dan ukuran gilingan!" seru TL. "Mas, bisa siapkan air 94.7 derajat Celcius tepat dan giling sisa kopi ini sampai medium-fine?"

Purwo, meskipun panik, naluri baristanya mengambil alih. "Bisa! Mesin *espresso*-ku mungkin batuk, tapi termometernya akurat!" Ia bergegas menyiapkan air panas dengan ketel listriknya yang memiliki pengatur suhu digital, sambil menggiling sisa biji Floatea Leftenan dengan hati-hati menggunakan penggiling tangan manualnya.

Sementara Purwo menyiapkan 'katalis', TL mengetikkan kode CSS penyelamat dengan jari gemetar:

```css
#GedungMenaraAngkasaPuraPuraMegah {
  z-index: 9999 !important; /* Bawa ke depan! */
  position: relative !important; /* Pastikan konteks stacking benar */
  opacity: 1 !important; /* Tidak transparan lagi! */
  visibility: visible !important; /* Terlihat jelas! */
  animation: kembalikanGedung 3s ease-out forwards; /* Animasi biar halus */
}

@keyframes kembalikanGedung {
  from { transform: translateY(5px) scale(0.98); } /* Efek sedikit naik dari 'bawah' */
  to { transform: translateY(0) scale(1); }
}
```

"Siap!" seru Purwo, membawa teko berisi air panas dan penggiling berisi bubuk kopi halus berwarna hijau kebiruan. Bubuk itu sekarang tampak sedikit berkilauan.

"Oke, sekarang!" kata TL. "Arahkan corong teko ke laptop! Aku akan tekan Enter saat Mas menuangkan air tepat selama... tunggu, manual bilang 240 detik? Empat menit?!"

"Kita coba saja!" Purwo mulai menuangkan air panas dengan sangat perlahan ke atas bubuk kopi di dalam filter kertas yang ia letakkan di atas cangkir kosong, tepat di depan layar laptop TL yang menampilkan kode CSS penyelamat.

TL menekan Enter.

Selama empat menit yang terasa seperti selamanya, mereka menunggu. Aroma ozon-vanili-kaus kaki basah memenuhi kedai. Pak Broto masih sibuk mengisi formulirnya. Di luar, kepanikan sedikit mereda, digantikan kebingungan.

Perlahan, sangat perlahan, Gedung Menara Angkasa Pura-Pura Megah mulai 'muncul' kembali. Seperti efek *fade-in* yang sangat lambat, gedung itu kembali mendapatkan opasitasnya, mendorong dirinya kembali ke lapisan visual terdepan. Ada sedikit goyangan saat animasi `translateY` berjalan, membuat beberapa orang di jalanan merasa mual, tapi akhirnya, gedung itu kembali berdiri kokoh (meskipun tampak sedikit miring ke kiri, mungkin efek samping dari `ease-out`).

Purwo dan TL ambruk di kursi, kelelahan. Kopi Floatea Leftenan terakhir kini menjadi ampas basah di filter kertas.

Pak Broto akhirnya selesai menulis. "Baik. Laporan awal selesai." Ia menatap Purwo dan TL. "Berdasarkan observasi saya, Anda berdua menunjukkan bakat alami dalam Penyelarasan Estetika Realitas, meskipun metodenya agak... serampangan. Departemen mungkin punya posisi untuk Anda. Konsultan Tingkat Pratama. Tunjangannya lumayan. Kopi gratis seumur hidup."

"Jenis kopinya apa?" tanya Purwo curiga.

Pak Broto memeriksa catatannya. "Robusta standar DPEBM. Agak pahit, tapi kafeinnya tinggi. Bagus untuk lembur mengisi formulir."

Purwo dan TL saling pandang, lalu serempak menggeleng. "Terima kasih, tapi tidak," kata TL. "Saya lebih suka berurusan dengan CSS biasa, serumit apapun itu."

"Dan saya," tambah Purwo, "lebih suka kopi yang rasanya seperti kopi, bukan seperti konspirasi interdimensional."

Pak Broto mengangkat bahu. "Baiklah. Tapi jika Anda berubah pikiran, atau tidak sengaja membuat semua lampu lalu lintas berkedip dengan pola polka dot, hubungi nomor ini." Ia memberikan kartu nama dengan logo DPEBM yang aneh (mata melotot memegang kuas cat) dan menghilang begitu saja, meninggalkan aroma samar ozon dan tinta formulir.

Kedai "Titik Koma Kopi" kembali sepi, kecuali suara dengungan mesin *espresso* tua. Purwo menatap ampas Floatea Leftenan. Realitas mungkin telah kembali normal, setidaknya untuk saat ini. Tapi saat ia membersihkan rak kopinya, tangannya menyentuh sebuah toples lain yang tersembunyi di belakang, berlabel tulisan tangan yang berbeda, lebih rapi: "Javaskrip Instantaneo: Menambahkan Interaktivitas pada Pagi Anda". Purwo buru-buru mendorongnya lebih jauh ke belakang. Hari ini sudah cukup aneh.

---
**Illustration:** "An absurdly chaotic coffee shop scene. A thin man with thick glasses (Purwo) frantically pours precisely heated water from a kettle onto coffee grounds in a filter placed directly in front of a glowing laptop screen displaying CSS code. A woman (TL) stares intently at the screen, fingers poised over the keyboard. In the background, a slightly overweight man in an ill-fitting parking attendant uniform (Pak Broto) sits calmly filling out enormous stacks of bureaucratic forms with a multi-colored pen, oblivious to the chaos. Outside the window, a massive office building is slightly tilted and shimmering as if phasing back into reality. The coffee grounds in the filter have a strange greenish-blue hue and seem to faintly sparkle. The overall style is whimsical, slightly cartoonish, capturing a sense of bureaucratic absurdity mixed with technological magic."