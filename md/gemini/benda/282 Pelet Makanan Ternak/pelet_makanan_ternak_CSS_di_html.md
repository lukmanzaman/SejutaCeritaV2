# Kode Warna untuk Pencernaan Dodo

Pak Kodingo menatap hamparan pasir Pulau Sebaris dengan pandangan mata yang sama kosongnya dengan *cache browser* yang baru dibersihkan. Karirnya di metropolis sebagai *frontend developer* handal runtuh gara-gara insiden kecil—salah menempatkan sebuah *div* pada website klien penting, yang mengakibatkan logo perusahaan tampil terbalik dan sedikit miring ke kiri selama 24 jam penuh. Dipecat dan dipermalukan, ia melarikan diri ke pulau terpencil ini, membawa serta laptop usangnya, obsesi pada *Cascading Style Sheets* (CSS), dan sebuah teori absurd: bahwa prinsip-prinsip desain web bisa diterapkan pada... pakan ternak.

Pulau Sebaris adalah tempat yang aneh. Segala sesuatu tampak diatur dalam satu garis lurus atau kolom tunggal. Rumah-rumah berjejer rapi tanpa belokan, jalan setapak hanya cukup untuk satu orang berjalan lurus, bahkan awan di langit tampak enggan membentuk formasi selain garis-garis tipis memanjang. Penduduknya pun memiliki kecenderungan berpikir linear, sulit memahami konsep tikungan atau persimpangan. Di pulau inilah Pak Kodingo berharap menemukan kedamaian, dan mungkin, membuktikan teorinya yang revolusioner mengenai pelet ternak berbasis CSS untuk hewan endemik pulau itu: Dodo Dodol, burung gempal tak bisa terbang yang terkenal karena ekspresi wajahnya yang permanent bingung.

## Kedatangan Sang Ahli Struktur Pakan

"Jadi, Anda ingin membuat pelet?" Ibu Fontina, pemilik satu-satunya "Warung Pakan Berkah" di Pulau Sebaris, menatap Pak Kodingo dengan alis terangkat. Tangannya yang kapalan berhenti mengaduk adonan pelet beraroma dedak dan ikan teri fermentasi. "Pelet biasa, atau...?"

"Bukan sembarang pelet, Ibu," sahut Pak Kodingo, menggeser kacamatanya. "Saya ingin merancang pelet. Dengan struktur. Dengan *styling*." Ia membuka laptopnya, menampilkan sebuah presentasi sederhana yang dibuatnya semalam. Judulnya: "CSS: *Cascading Style Sheets* untuk Sistem Pencernaan Unggas - Sebuah Pendekatan Revolusioner."

Ibu Fontina memicingkan mata. "CSS? Apa itu? Semacam bumbu baru? Singkatan dari 'Cukup Sedap Sekali'?"

"Bukan, Ibu. CSS itu... yah, anggap saja seperti aturan berpakaian untuk elemen-elemen di halaman web. Saya yakin, dengan mengatur komposisi, bentuk, warna, dan bahkan *margin* antar pelet, kita bisa mengoptimalkan penyerapan nutrisi dan memicu potensi terpendam Dodo Dodol!" jelas Pak Kodingo berapi-api. "Bayangkan pelet dengan *class* 'protein-tinggi' memiliki warna `#336699` dan bentuk heksagonal, sementara pelet *class* 'serat-kasar' berwarna `#996633` berbentuk kubus dengan *border-radius* 2 piksel... eh, milimeter."

Ibu Fontina menghela napas panjang, aroma dedak terasa semakin pekat. "Nak Kodingo, Dodo Dodol itu makannya pelet. Dikasih, ditelan, dicerna, selesai. Mereka tidak peduli peletnya heksagonal atau punya *border-radius*. Mereka cuma peduli rasanya enak dan bikin kenyang."

"Tapi Ibu belum melihat potensinya! Bagaimana jika kita bisa membuat Dodo Dodol berlari lebih cepat dengan pelet yang diatur menggunakan `float: left`? Atau membuat bulu mereka lebih mengkilap dengan menerapkan *gradient* warna pada komposisi pelet?" Pak Kodingo menunjuk seekor Dodo Dodol yang sedang mematuk-matuk tanah dengan pandangan kosong di luar warung. "Mereka bukan sekadar unggas, Bu. Mereka adalah *user* dengan *interface* biologis yang kompleks!"

"Interface biologis?" Ibu Fontina menggeleng. "Sudahlah. Kalau mau beli bahan baku, silakan. Dedak kualitas super, jagung giling, konsentrat lokal. Mau dibentuk bulat, lonjong, terserah. Tapi jangan bicara soal *border-radius* pada Dodo Dodol saya. Kasihan mereka, sudah bingung, jangan ditambah bingung."

Pak Kodingo tidak patah semangat. Ia membeli sekarung bahan baku standar, lalu kembali ke gubuk sewanya di ujung garis pantai. Misinya baru saja dimulai. Ia akan membuktikan bahwa CSS bukan hanya untuk layar monitor, tapi juga untuk usus dua belas jari Dodo Dodol.

## Eksperimen `.dodo-dodol { display: block; }`

Hari-hari berikutnya diisi Pak Kodingo dengan eksperimen. Ia mengubah dapurnya menjadi laboratorium pakan ternak dadakan. Dengan alat tumbuk batu dan cetakan kue bekas yang dimodifikasi, ia mulai membuat prototipe pelet CSS-nya.

Pelet pertamanya sederhana: ia mencoba menerapkan konsep `padding` dan `margin`. Ia membuat dua jenis pelet: satu pelet inti bernutrisi tinggi (elemen `div` utama), dan pelet-pelet kecil hambar (elemen `span` sebagai `padding`) yang mengelilinginya. Teorinya, ini akan memperlambat proses makan dan meningkatkan penyerapan nutrisi utama.

Ia memilih seekor Dodo Dodol bernama Selektor—karena burung itu sering terlihat memilih-milih makanan—sebagai subjek uji coba pertamanya. Pak Kodingo meletakkan pelet `padding`-nya di depan Selektor. Dodo itu memiringkan kepalanya, menatap tumpukan pelet aneh itu, lalu dengan hati-hati mematuk pelet-pelet kecil hambar di pinggir. Setelah semua `padding` habis, barulah ia memakan pelet inti di tengah.

"Berhasil!" seru Pak Kodingo, mencatat hasilnya di laptopnya. `#selektor .pakan { padding: 5px; /* asumsi 1 pelet hambar = 1px */ }`.

Eksperimen berikutnya lebih ambisius: `float: left`. Ia membuat pelet berbentuk panah kecil menunjuk ke kiri, dicampur dengan pelet biasa. Ia memberikannya pada sekawanan Dodo Dodol di dekat pantai. Ajaibnya, setelah beberapa saat, Dodo-dodo itu mulai bergerak berkelompok ke arah kiri secara serentak, seolah-olah ada gaya tak terlihat yang mendorong mereka. Mereka berjalan lurus ke kiri sampai menabrak pohon kelapa, lalu berhenti dengan ekspresi sama bingungnya seperti biasa.

"Luar biasa!" gumam Pak Kodingo. "Properti `float` bekerja! Meskipun perlu *clear: both* alami dari pohon kelapa."

Ibu Fontina, yang kebetulan lewat, hanya bisa mengurut dada melihat kelakuan Dodo-dodo yang berjalan miring menabrak pohon. "Nak Kodingo, apa lagi yang kau lakukan pada burung-burung malang itu?"

"Ini revolusi pakan ternak, Bu! Saya baru saja membuktikan bahwa Dodo Dodol merespon properti `float`!"

"Mereka hanya kebetulan jalan ke kiri karena silau matahari dari arah sana," balas Ibu Fontina skeptis, meskipun dalam hati ia sedikit penasaran. Tingkah Dodo-dodo itu memang agak aneh dari biasanya.

Pak Kodingo tidak peduli dengan skeptisisme Ibu Fontina. Ia semakin yakin dengan teorinya. Tantangan berikutnya adalah warna. Ia mencoba mencampur pewarna alami dari bunga sepatu (`#FF0000`), daun suji (`#00FF00`), dan kunyit (`#FFFF00`) ke dalam pelet berbeda. Ia ingin melihat apakah bisa mengubah warna bulu Dodo Dodol menggunakan properti `background-color`. Hasilnya kurang memuaskan. Bulu Dodo Dodol tetap berwarna coklat kusam, meskipun kotoran mereka jadi berwarna-warni seperti pelangi—sebuah efek samping yang tidak terdokumentasi di W3Schools.

"Mungkin aku perlu selector yang lebih spesifik," gumam Pak Kodingo. "Atau mungkin... aku perlu resep legendaris itu."

## Legenda Pelet Pelangi Digital

Di Pulau Sebaris, beredar sebuah legenda turun-temurun tentang "Pelet Pelangi Digital". Konon, resep ini diciptakan oleh seorang leluhur eksentrik yang terdampar di pulau itu berabad-abad lalu—seorang yang, menurut cerita, bisa berbicara dengan angka dan garis. Resep ini dikatakan mampu membuat Dodo Dodol tidak hanya lebih sehat dan cepat, tetapi juga mampu "merender" warna-warna cemerlang pada bulu mereka, bahkan memahami konsep kompleks seperti heksadesimal dan *alpha transparency*.

Resep ini, kata legenda, tidak ditulis di daun lontar atau kulit kayu, melainkan "dikodekan" dalam bentuk ukiran aneh pada batok kelapa keramat yang hilang entah ke mana. Kebanyakan penduduk menganggapnya dongeng pengantar tidur. Tapi bagi Pak Kodingo, ini terdengar seperti deskripsi sempurna untuk sebuah... *stylesheet* kuno.

"Pelet Pelangi Digital," gumam Pak Kodingo pada Ibu Fontina suatu sore di warungnya. "Apakah Ibu pernah mendengarnya?"

Ibu Fontina sedang menimbang tepung ikan. "Ah, dongeng itu. Katanya bisa bikin Dodo lari secepat kilat dan bersinar seperti kunang-kunang raksasa. Omong kosong, Nak."

"Tapi bagaimana jika itu nyata? Bagaimana jika resep itu adalah kunci untuk membuka potensi penuh Dodo Dodol menggunakan prinsip... yah, prinsip saya?"

"Prinsip *border-radius* itu?" Ibu Fontina mendengus. "Sudahlah. Lebih baik fokus pada Lomba Lari Dodo Dodol tahunan. Itu nyata. Kepala Desa Sibelius sudah mulai menyiapkan trek lurusnya."

Lomba Lari Dodo Dodol adalah acara puncak di Pulau Sebaris. Seluruh penduduk berkumpul untuk menyaksikan Dodo-dodo andalan mereka berlari (atau lebih tepatnya, berjalan cepat sambil terhuyung-huyung) di trek lurus sepanjang 100 meter. Pemenangnya akan mendapat kehormatan dan sekarung jagung pipil kualitas terbaik.

Pak Kodingo melihat peluang. Jika ia bisa menemukan Pelet Pelangi Digital sebelum lomba, atau setidaknya menyempurnakan pelet CSS-nya, ia bisa membuktikan kehebatan teorinya di depan seluruh pulau.

Pencariannya dimulai. Ia bertanya pada tetua adat (yang hanya memberinya jawaban lurus dan ambigu), memeriksa gua-gua di sepanjang garis pantai (hanya menemukan kepiting dan kelelawar yang tampak terorganisir dalam barisan), bahkan mencoba mendekripsi pola sisik ikan yang dijual di pasar (yang ternyata hanya pola sisik ikan biasa).

Suatu hari, saat sedang meratapi kebuntuannya di bawah pohon kelapa (yang batangnya lurus sempurna, tentu saja), Pak Kodingo memperhatikan sesuatu yang aneh pada batok kelapa tua yang tergeletak di dekatnya. Batok itu penuh ukiran garis-garis dan simbol-simbol aneh. Bukan ukiran biasa, tapi tampak seperti... komentar kode?

```/*
Pelet Pelangi Digital v.0.1-alpha
Author: Leluhur Linear
License: GPL (Gratis Pake Logika)

WARNING: Highly experimental. May cause unexpected rendering on avian subjects.
Use precisely measured natural pigments. Order matters. Specificity is key.
*/

.dodo-utama {
  kecepatan: +20%; /* Bubuk jahe merah, takaran sejumput */
  kilau-bulu: true; /* Ekstrak alga berpendar, jemur dulu */
  navigasi: linear; /* Wajib! Jangan coba-bikin belok! */
}

#dodo-juara.kondisi-prima:hover { /* Efek aktif saat semangat tinggi? */
  transform: scale(1.1); /* Sedikit euforia? Bubuk lada hitam? */
  background: linear-gradient(to right, #FF0000, #FFFF00, #00FF00, #00FFFF, #0000FF, #FF00FF); /* INI DIA! Kombinasi pigmen! */
  /* Takaran: Bunga sepatu:Kunyit:Daun Suji:Bunga Telang:Indigofera:Buah Bit = 2:1:2:1:1:0.5 */
  /* Campur dengan adonan dasar (dedak+ikan teri) saat lembab */
}

/* TODO: Add responsiveness for different dodo sizes? Maybe later. */
/* Note: Jangan pakai !important, nanti susah di-override leluhur lain. */
```

Pak Kodingo terbelalak. Ini bukan sekadar ukiran. Ini adalah *pseudo-CSS*! Komentar, selector (`.dodo-utama`, `#dodo-juara`), properti (`kecepatan`, `kilau-bulu`, `background`), bahkan nilai (`+20%`, `true`, `linear-gradient`) dan komentar teknis! Legenda itu nyata! Pelet Pelangi Digital adalah sebuah *stylesheet* untuk Dodo Dodol!

Ia segera menyalin "kode" itu ke laptopnya, jantungnya berdegup kencang. Ia punya resepnya. Sekarang tinggal masalah implementasi dan... debugging.

## Final Render di Arena Lomba

Hari Lomba Lari Dodo Dodol tiba. Udara Pulau Sebaris terasa lebih tegang dari biasanya, meskipun ketegangan itu diekspresikan dalam bentuk barisan penonton yang lebih lurus dan rapi dari tahun-tahun sebelumnya. Kepala Desa Sibelius berdiri di garis start, memegang peluit dari tulang ikan.

Di satu sisi, Ibu Fontina berdiri dengan Dodo Dodol andalannya, Si Gembul, yang diberi makan pelet tradisional terbaiknya. Di sisi lain, Pak Kodingo berdiri dengan Selektor, yang paginya sudah diberi sarapan Pelet Pelangi Digital versi 1.0 hasil dekripsi batok kelapa keramat. Bulu Selektor tampak sedikit lebih... bersemangat? Atau mungkin hanya imajinasi Pak Kodingo.

"Peserta siap?" seru Kepala Desa Sibelius. "Satu... Dua... Tiga!" Peluit ditiup.

Si Gembul langsung melesat (menurut standar Dodo Dodol), berlari terhuyung-huyung dengan kecepatan impresif. Selektor tampak ragu sejenak, memiringkan kepalanya, lalu mulai berlari. Awalnya lambat, namun semakin lama semakin cepat.

"Ayo, Selektor! Ingat properti `kecepatan: +20%`!" bisik Pak Kodingo tegang.

Di tengah lintasan, Selektor mulai menyusul Si Gembul. Dan saat itulah hal aneh terjadi. Bulu Selektor yang tadinya coklat kusam, perlahan mulai berubah warna. Bukan sekadar mengkilap, tapi menampilkan gradasi warna pelangi lembut yang bergerak dari leher ke ekornya, persis seperti properti `linear-gradient` dalam resep!

Penonton ternganga. Ibu Fontina mengucek matanya, tak percaya. Kepala Desa Sibelius hampir menjatuhkan peluitnya.

"Itu... itu `background: linear-gradient(to right, #FF0000, ...)`!" pekik Pak Kodingo penuh kemenangan. "Berhasil! CSS bekerja pada sistem biologis!"

Selektor, kini dengan bulu pelanginya yang berkilauan, melintasi garis finis beberapa senti di depan Si Gembul yang kelelahan. Kemenangan diraih oleh Dodo Dodol bergaya CSS.

Namun, kehebohan belum berakhir. Tiba-tiba, Selektor berhenti, tubuhnya sedikit membesar (`transform: scale(1.1)`?), lalu ia mengeluarkan suara aneh, bukan kokokan Dodo biasa, tapi lebih mirip bunyi *error beep* modem *dial-up* zaman dulu. Setelah itu, gradasi warna di bulunya berkedip-kedip tak menentu sebelum akhirnya kembali ke warna coklat kusam. Selektor kemudian berjalan lunglai ke arah Pak Kodingo dan mematuk-matuk sepatunya, seolah meminta *cache*nya dibersihkan.

## Penjelasan (yang Sama Absurdnya)

Malam itu, di Warung Pakan Berkah yang kini ramai oleh penduduk penasaran, Pak Kodingo mencoba menjelaskan penemuannya, dibantu oleh Ibu Fontina yang kini tampak lebih percaya (atau setidaknya, lebih bingung dengan cara baru).

"Jadi," Pak Kodingo memulai, menggambar diagram di serbet. "Saya salah selama ini. CSS bukan *diterapkan* pada pelet. Pelet itu *adalah* CSS-nya!"

Ia mengangkat sebutir Pelet Pelangi Digital sisa. "Lihat? Bentuk heksagonal ini bukan sekadar bentuk. Ini adalah *selector* untuk jenis sel tertentu di usus Dodo. Warna `#FF0000` dari bunga sepatu ini bukan sekadar pewarna, ini adalah *value* untuk properti `metabolisme-gula`. Komposisi kimia dari alga berpendar itu adalah properti `kilau-bulu` dengan *value* `true`!"

"Tunggu," potong Ibu Fontina. "Jadi, Dodo Dodol itu... semacam *browser* biologis?"

"Tepat! Sistem pencernaan mereka, sistem saraf mereka, adalah *rendering engine*! Mereka tidak hanya mencerna nutrisi, mereka menginterpretasikan 'kode' kimia dari pelet sebagai instruksi biologis! Pelet Pelangi Digital adalah *stylesheet* yang sangat spesifik dan kompleks yang menargetkan 'elemen-elemen' dalam tubuh Dodo!"

Penduduk saling pandang, mencoba memproses informasi itu dalam kerangka berpikir linear mereka. Kepala Desa Sibelius mengangguk pelan. "Jadi... kalau kita ingin Dodo lebih gemuk, kita beri pelet `font-weight: bold`?"

"Secara metaforis, ya, Pak Kades! Mungkin dengan menambahkan lemak ikan kod sebagai properti `padding` atau `width`?" jawab Pak Kodingo. "Intinya, kita bisa 'mendesain' performa ternak kita seperti mendesain website!"

Ibu Fontina berpikir keras. "Kalau begitu... resep tradisional saya selama ini mungkin tanpa sadar sudah mengandung semacam 'kode' dasar? Seperti HTML tanpa CSS?"

"Bisa jadi, Bu! Pakan alami adalah struktur dasarnya, HTML-nya. Dan Pelet Pelangi Digital adalah CSS-nya, yang memberikan *style* dan fungsi tambahan!"

Pulau Sebaris memasuki era baru: era peternakan berbasis kode. Pak Kodingo dan Ibu Fontina berkolaborasi, menciptakan "Kerangka Kerja Kandang v1.0", sebuah sistem pakan modular yang menggabungkan kearifan lokal Ibu Fontina dengan prinsip CSS Pak Kodingo. Mereka mulai merancang pelet untuk berbagai kebutuhan: `.dodo-telur { border-color: #FFFFFF; /* Kalsium tinggi */ }`, `#ayam-kampung.lari-pagi { animation: sprint 0.5s linear infinite; /* Energi instan */ }`, bahkan `.kambing-tenang:focus { box-shadow: none; /* Efek relaksasi? */ }`.

Pulau Sebaris mungkin masih lurus dan linear, tapi setidaknya, Dodo Dodol mereka sekarang bisa menampilkan gradasi warna pelangi saat berlari, meskipun kadang masih suka *crash* dan butuh *reboot* dengan cara dielus-elus kepalanya. Dan Pak Kodingo? Ia akhirnya menemukan kepuasan kerja, bukan lagi sebagai *frontend developer* biasa, tapi sebagai *Full-Stack Farmer* pertama di dunia.

---
**Illustration:** "An absurd scene on a tropical island beach track (Pulau Sebaris, houses in a straight line in background). A chubby, dodo-like bird (Selektor the Dodo Dodol) is crossing a finish line, its feathers displaying a vibrant, slightly glitchy rainbow gradient (`linear-gradient`). Its expression is utterly confused. An excited man in glasses (Pak Kodingo) cheers, holding a laptop showing CSS code. An older woman (Ibu Fontina) stares in disbelief, holding a bag of normal brown pellets. Other dodos look on with blank stares."