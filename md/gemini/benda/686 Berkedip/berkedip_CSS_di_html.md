# Entropi Estetika Entitas Elektronik

## Di Ambang Batas Pikselasi Kewarasan

Kurniawan "Wawan" Perdana menatap layar monitornya dengan intensitas yang biasanya hanya diperuntukkan bagi penampakan ilahi, konspirasi tingkat tinggi, atau diskon besar-besaran kopi sachet rasa alpukat mentega di minimarket seberang kantor. Namun, kali ini, fokusnya tertuju pada sebuah tombol. Bukan sembarang tombol, melainkan tombol maha penting bertuliskan "Pesan Sambal Sekarang!" yang seharusnya duduk manis di sudut kanan atas *landing page* terbaru Piksel Dinamis Nusantara (PDN), perusahaan rintisan yang berambisi merevolusi dunia persambalan nasional melalui teknologi *blockchain* dan analisis sentimen berbasis *Artificial Intelligence* (yang sebenarnya hanyalah serangkaian pernyataan `if-else` yang ditulis oleh seorang intern bernama Bejo).

Masalahnya, tombol itu tidak duduk manis. Tombol itu ber миграция (migrasi – kata ini muncul begitu saja di benak Wawan, mungkin efek samping kopi oplosan durian-terasi pagi tadi) ke posisi-posisi acak di layar setiap kali *mouse* digerakkan dalam radius lima piksel darinya. Kadang ia muncul di bawah *footer*, kadang menyelinap di balik logo perusahaan, dan sekali waktu, Wawan bersumpah, ia melihat tombol itu mengintip dari *tab browser* lain seolah sedang bermain petak umpet digital.

"Ini pasti gara-gara `z-index`," gumam Wawan, jemarinya menari liar di atas keyboard yang beberapa hurufnya sudah pudar menjadi misteri arkeologis. "Atau mungkin `position: absolute` yang bersekongkol dengan `float: left` dalam dimensi yang berbeda? Sialan kau, CSS!"

CSS, atau Cascading Style Sheets, bagi Wawan, bukanlah sekadar bahasa untuk mempercantik halaman web. Ia adalah entitas jahat yang hidup di antara kurung kurawal dan titik koma, sebuah labirin sintaksis yang sengaja dirancang oleh dewa-dewa pemrograman yang bosan untuk menguji batas kesabaran umat manusia, khususnya para *front-end developer* yang kurang tidur dan terlalu banyak mengonsumsi karbohidrat olahan.

Di seberang kubikel Wawan, Bapak Wijatmoko, sang Manajer Proyek Merangkap Kepala Divisi Motivasi Intrinsik (gelar yang ia ciptakan sendiri setelah membaca satu artikel LinkedIn), sedang mempraktikkan teknik *power posing* di depan cermin saku. Ia percaya pose ini meningkatkan aura kepemimpinannya dan, entah bagaimana, mempercepat *loading time* server.

"Wawan!" suara Pak Wijatmoko memecah keheningan kantor yang hanya diisi dengungan server dan suara samar Divi, kucing kantor semi-legendaris yang konon bisa melakukan *debugging* dengan cara tidur di atas laptop yang bermasalah. "Bagaimana progres tombol sambal kita? Investor dari Koperasi Simpan Pinjam 'Maju Mundur Jaya' akan datang besok pagi! Mereka ingin melihat sinergi antara pedasnya sambal dan mulusnya pengalaman pengguna!"

Wawan menelan ludah, yang terasa seperti campuran kopi basi dan keputusasaan. "Sedang diusahakan, Pak! Ada sedikit... anomali visual minor pada interaktivitas tombol."

"Anomali visual minor?" Pak Wijatmoko mendekat, mengernyitkan dahi. "Maksudmu seperti... *glitch*? Aku tidak suka kata *glitch*. Kedengarannya tidak profesional. Bisakah kita menyebutnya 'Fitur Kejutan Dinamis Tak Terduga'?"

Wawan hanya bisa mengangguk lemah. Di dunianya, *glitch* adalah *glitch*. Di dunia Pak Wijatmoko, *glitch* adalah peluang untuk menciptakan akronim baru yang membingungkan.

Sambil menahan keinginan untuk membanting keyboard ke layar atau mencoba menjelaskan konsep *specificity* CSS kepada manajernya (dua hal yang sama-sama sia-sia), Wawan kembali ke kode. Matanya yang perih tertumbuk pada sebuah komentar yang ia tulis jam 3 pagi tadi:

```css
/* TODO: INI FIX SEMENTARA BANGET, JANGAN LUPA DIGANTI SEBELUM KE NERAKA CSS */
.tombol-pesan-sambal-sekarang-biar-cepet-kaya {
  position: relative; /* Atau absolute? Atau fixed? Atau sticky? Mungkin static aja cukup? Coba lempar dadu nanti */
  z-index: 9999; /* Lebih tinggi dari ego kolega sebelah? */
  background-color: #FF0000; /* Merah membara seperti amarahku */
  /* Oke, ini bagian gilanya, jangan tanya kenapa */
  animation: goyang-ngebor 0.5s infinite alternate ease-in-out, sedikit-geser-biar-penasaran 1s infinite linear;
  /* Tambahan iseng biar kelihatan sibuk */
  box-shadow: 0 0 10px 5px rgba(255, 255, 0, 0.8); /* Kuning menyala seperti lampu disko murahan */
  /* INI YANG PENTING BANGET, JANGAN DIHAPUS SAMPAI AKU DAPAT PROMOSI */
  transform: perspective(500px) rotateY(calc(var(--mouse-x, 0.5) * 30deg)) rotateX(calc(var(--mouse-y, 0.5) * -30deg));
  /* Dan ini... entah kenapa aku nulis ini... mungkin karena kurang tidur? */
  border-style: dotted dashed solid double; /* Kenapa tidak? Lebih meriah! */
  text-decoration: blink; /* Ini bahkan masih didukung nggak sih? Ah, bodo amat! */
  will-change: transform, opacity, filter, visibility; /* Berubah segalanya! Biar pusing! */
}

/* Keyframes biar makin rame */
@keyframes goyang-ngebor {
  from { transform: translateX(-2px) rotate(-1deg); }
  to { transform: translateX(2px) rotate(1deg); }
}

@keyframes sedikit-geser-biar-penasaran {
  0%, 100% { margin-left: 0; }
  50% { margin-left: 3px; }
}
```

Melihat kode itu lagi, Wawan merasa mual. Itu bukan kode, itu adalah jeritan jiwa yang diterjemahkan ke dalam sintaks CSS. Terutama baris `text-decoration: blink;`. Itu adalah properti purba, peninggalan era GeoCities, sebuah dosa desain yang sudah lama ditinggalkan oleh peradaban web modern. Kenapa ia menambahkannya? Mungkin otaknya sudah berubah menjadi agar-agar rasa kopi.

"Oke, fokus, Wan," katanya pada diri sendiri. "Hapus yang tidak perlu. Mulai dari `blink` ini."

Ia memblok baris `text-decoration: blink;` dan menekan tombol `Delete`. Lalu ia menekan `Ctrl+S` dengan penuh harapan, seperti seorang alkemis yang baru saja mencampur belerang dengan doa. Ia me-*refresh* halaman *browser*.

Tombol "Pesan Sambal Sekarang!" berhenti ber миграция. Ia sekarang diam, terpaku di sudut kanan atas. Warnanya masih merah menyala, bayangannya masih kuning norak, tapi setidaknya ia diam.

"Berhasil!" seru Wawan, nyaris melompat dari kursinya.

Lalu ia mendengar suara *klik* aneh dari mejanya. Bukan suara keyboard atau *mouse*. Ia menoleh. Stapler merah marun kesayangannya, yang selalu setia menemaninya melewati *deadline* demi *deadline*, baru saja... menghilang. Lalu muncul lagi. Menghilang. Muncul. Menghilang. Muncul.

Berkedip.

Stapler itu berkedip masuk dan keluar dari eksistensi visual.

Wawan mengucek matanya. Mungkin efek kopi oplosan durian-terasi-plus-micin tadi pagi lebih kuat dari perkiraannya. Ia menatap stapler itu lagi. Masih berkedip. Frekuensinya cepat, sekitar dua kali per detik. `animation: blink-stapler 0.5s infinite;` seolah-olah tertulis di udara di atasnya.

"Tidak mungkin," bisik Wawan. Ia melirik kode di layarnya. Baris `blink` sudah dihapus. Ini tidak ada hubungannya. Ini pasti halusinasi. Atau gangguan listrik lokal yang hanya memengaruhi stapler. Atau mungkin stapler itu sedang mencoba berkomunikasi dengannya tentang beban kerjanya yang berlebihan. Stapler juga punya perasaan, kan?

## Eskalasi Absurditas Staplerial

"Pak Wijatmoko!" Wawan memanggil, suaranya sedikit bergetar.

Pak Wijatmoko, yang sedang mencoba menyelaraskan *chakra* keuangan perusahaan dengan posisi bulan (berdasarkan artikel motivasi lain yang ia baca), menoleh dengan enggan. "Ya, Wawan? Sudah berhasilkah sinergi tombolnya?"

"Tombolnya sudah, Pak. Tapi... stapler saya..."

Pak Wijatmoko mendekat, alisnya terangkat. Ia melihat stapler yang berkedip itu. Matanya menyipit, lalu melebar. "Luar biasa! Inovatif! Ini... ini pasti fitur baru dari departemen R&D kita!"

"R&D?" Wawan bingung. "Setahu saya R&D kita cuma Bejo si anak intern yang kemarin mencoba membuat *server* dari tumpukan kentang."

"Justru itu!" seru Pak Wijatmoko, matanya berbinar. "Mungkin Bejo berhasil! Ini teknologi kamuflase kuantum untuk peralatan kantor! Bayangkan implikasinya, Wawan! Kita bisa menyembunyikan aset kantor dari auditor pajak! Atau membuatnya berkedip untuk menarik perhatian saat rapat penting! Kita harus mematenkannya! Namanya... 'Stapler Dinamis Tak Terlihat Periodik'! Bagaimana?"

Wawan ingin sekali menjelaskan bahwa kemungkinan besar ini adalah bug realitas yang disebabkan oleh kode CSS yang ditulisnya saat setengah sadar, tapi melihat antusiasme Pak Wijatmoko, ia merasa itu seperti mencoba menjelaskan teori string kepada seekor marmut.

Tiba-tiba, dari sudut ruangan, terdengar suara gemerisik aneh diikuti desahan pelan. Ferdinand, tanaman hias jenis *Monstera Deliciosa* yang dirawat oleh seluruh kantor (artinya: disiram seminggu sekali kalau ada yang ingat), mulai melakukan hal yang sama. Daun-daunnya yang lebar dan berlubang itu berkedip-kedip, hijau lalu transparan, hijau lalu transparan.

"Wow!" pekik Pak Wijatmoko. "Bahkan flora kantor kita ikut berpartisipasi dalam disrupsi inovatif ini! Ini bukan sekadar fitur, Wawan! Ini ekosistem! Ekosistem Kedipan Dinamis Nusantara!"

Wawan mulai merasa pusing. Dunia di sekelilingnya terasa seperti halaman web yang *rendering*-nya gagal total. Ia melirik ke bawah mejanya, mencari ketenangan pada Divi si kucing yang biasanya tidur pulas di sana.

Divi tidak tidur. Divi sedang... berkedip. Bulu oranye-putihnya muncul dan menghilang seirama dengan stapler dan Ferdinand. Satu-satunya yang konsisten adalah dengkuran samar yang terdengar bahkan ketika ia sedang dalam fase 'tidak terlihat'.

"Oke, ini tidak benar," kata sebuah suara tenang dan metodis dari belakang Wawan. Debora Simanjuntak, sang *QA Tester* andalan PDN, berdiri di sana dengan tablet di tangan dan ekspresi wajah yang mengatakan "Sudah kuduga ini akan terjadi".

Debora adalah anomali di PDN. Di tengah kekacauan start-up yang didorong oleh kafein dan jargon kosong, Debora adalah pulau ketenangan logis. Ia bisa menemukan bug dalam kode yang bahkan penulisnya sendiri tidak tahu ada, dan ia memiliki koleksi *spreadsheet* yang bisa membuat auditor paling berpengalaman pun menangis.

"Aku sudah melacak anomali ini sejak lima menit yang lalu," kata Debora, matanya menatap tajam ke layar Wawan. "Log sistem menunjukkan lonjakan aktivitas *rendering* yang tidak biasa tepat setelah kau menyimpan perubahan terakhirmu pada file `gaya_utama_yang_bikin_stres.css`."

"Tapi aku sudah menghapus properti `blink` itu!" bela Wawan. "Aku bersumpah!"

"Properti `blink` memang sudah usang dan seharusnya tidak berpengaruh signifikan," Debora mengakui. "Tapi CSS itu seperti tumpukan piring kotor di wastafel kosan. Kau tidak pernah tahu interaksi aneh apa yang terjadi di lapisan paling bawah. Mungkin ada kombinasi properti lain dalam kode spaghetti-mu itu yang, ketika `blink` dihapus, secara tidak sengaja menciptakan... efek samping realitas."

"Efek samping realitas?" ulang Pak Wijatmoko, tampak tertarik. "Apakah itu bisa dimasukkan dalam KPI kuartal depan?"

Debora mengabaikannya. "Wawan, coba tampilkan kode yang kau tulis sekitar jam 3 pagi tadi. Semuanya."

Dengan enggan, Wawan membuka *history* editor kodenya. Baris-baris kode yang memalukan itu terpampang jelas. Debora mengamatinya dengan seksama, jarinya men-scroll perlahan.

"Hmm," gumam Debora. "`position: relative`, `z-index: 9999`, `animation` ganda, `box-shadow` menyilaukan, `transform` tiga dimensi yang bergantung pada posisi *mouse*, `border-style` campur aduk, dan `will-change` untuk hampir segalanya... Ini bukan kode, Wawan. Ini adalah doa minta ampun kepada *browser rendering engine*."

"Aku panik, oke!" Wawan membela diri.

"Dan kau menghapus `blink`..." Debora terus bergumam. "Mungkin penghapusan `blink` itu menyebabkan *cascade* yang tidak terduga. Seperti mencabut satu benang dari sweater jelek, lalu seluruh sweater itu terurai dan mengubah kucingmu menjadi hantu periodik."

"Jadi, bagaimana cara memperbaikinya?" tanya Wawan putus asa. Stapler, Ferdinand, dan Divi masih berkedip serempak, menciptakan efek strobo yang membingungkan di kantor.

"Cara paling logis adalah mengembalikan properti `blink` itu, lalu mencari akar masalah yang sebenarnya," kata Debora. "Tapi..."

"Tapi apa?"

"Aku tidak yakin mengembalikan properti `blink` akan membalikkan efeknya pada objek fisik," kata Debora. "Kita mungkin sudah melewati batas di mana CSS hanya memengaruhi piksel. Kita mungkin sudah masuk ke ranah... fisika kuantum yang ditulis dengan buruk."

## Misteri Mousepad Capybara dan Pulpen Alkemis

Pak Wijatmoko berdehem. "Tim," katanya dengan nada serius yang dibuat-buat. "Saya melihat ini sebagai peluang. Peluang untuk *pivot*. Lupakan sambal! Kita akan menjadi pemimpin global dalam teknologi visibilitas intermiten! Bayangkan presentasi PowerPoint yang elemennya berkedip! Kontrak kerja yang klausul pentingnya hanya muncul sesekali! Kemungkinannya tak terbatas!"

Wawan dan Debora saling pandang. Pak Wijatmoko jelas sudah terlanjur menganggap ini sebagai fitur, bukan krisis ontologis skala mikro.

"Pak," kata Debora hati-hati. "Dengan segala hormat, saya pikir kita harus fokus mengembalikan stapler, tanaman, dan kucing ke kondisi non-berkedip sebelum kita merencanakan dominasi pasar global."

"Ah, detail teknis," Pak Wijatmoko melambaikan tangan. "Wawan, coba... eh... tambahkan properti `!important` pada sesuatu? Saya dengar itu bisa memperbaiki segalanya."

Wawan meringis. Menambahkan `!important` pada kode yang sudah kacau balau ini seperti mencoba memadamkan api unggun dengan bensin. Tapi ia putus asa. Ia mengetik:

```css
* {
  animation: none !important;
  visibility: visible !important;
  opacity: 1 !important;
  /* Semoga berhasil, wahai dewa CSS */
}
```

Ia menekan `Ctrl+S`. Tidak terjadi apa-apa. Stapler, Ferdinand, dan Divi terus berkedip dengan riang. Bahkan, frekuensi kedipan mereka terasa sedikit meningkat.

"Lihat?" seru Pak Wijatmoko. "Peningkatan performa! `!important` memang manjur!"

Wawan menundukkan kepalanya ke meja, nyaris membentur *mousepad* edisi terbatas bergambar capybara memakai kacamata hitam yang selalu menemaninya. *Mousepad* itu adalah hadiah dari mantannya, seorang mahasiswi Teknik Material Eksotis yang putus dengannya karena Wawan lebih sering bicara tentang *JavaScript framework* daripada tentang perasaannya. Wawan ingat mantannya pernah bilang *mousepad* itu terbuat dari "polimer memori bentuk yang direkayasa ulang dengan nanopartikel piezoelektrik responsif frekuensi". Wawan hanya mengangguk waktu itu, menganggapnya sebagai cara keren untuk mengatakan "plastik mahal".

Sementara itu, Debora masih meneliti kode Wawan di tabletnya. "Ada yang aneh di sini," gumamnya. "Komentar ini... `/* INI YANG PENTING BANGET, JANGAN DIHAPUS SAMPAI AKU DAPAT PROMOSI */`... tepat di atas deklarasi `transform` tiga dimensi. Apa maksudnya ini, Wawan?"

Wawan mengangkat kepalanya. "Oh, itu... saya tidak tahu. Mungkin saya hanya... sangat menginginkan promosi?"

"Tapi kenapa di situ? Dan kenapa properti `transform` ini bergantung pada posisi *mouse* (`var(--mouse-x, 0.5)`)?" Debora menatap Wawan. "Logika ini biasanya digunakan untuk efek paralaks atau interaksi 3D halus. Tapi kau menerapkannya pada tombol sederhana. Dan nilai `perspective(500px)` itu..."

Saat Debora berbicara, Pak Wijatmoko sedang mondar-mandir sambil mengetuk-ngetukkan pulpen antik berlapis krom ke dagunya. Pulpen itu adalah warisan kakek buyutnya, seorang apoteker Belanda eksentrik yang juga menekuni alkimia sebagai hobi sampingan. Konon, tinta pulpen itu dicampur dengan serbuk batu filsuf berkualitas rendah.

Tiba-tiba, Wawan menyadari sesuatu. Setiap kali stapler, Ferdinand, atau Divi 'menghilang' dalam kedipannya, ada dengungan samar berfrekuensi sangat tinggi yang hampir tak terdengar. Dan setiap kali dengungan itu muncul, *mousepad* capybaranya terasa sedikit hangat di bawah telapak tangannya.

"Tunggu sebentar," kata Wawan, otaknya yang dipenuhi kafein tiba-tiba membuat koneksi yang aneh. "Debora, properti `transform` itu... apakah mungkin ia menghasilkan semacam... frekuensi?"

Debora mengerutkan dahi. "Secara teori, animasi CSS yang kompleks, terutama yang melibatkan `transform` 3D dan `will-change`, bisa memaksa GPU bekerja keras dan menghasilkan artefak atau bahkan noise elektronik frekuensi tinggi. Tapi seharusnya tidak cukup kuat untuk..."

"...beresonansi dengan polimer memori bentuk yang direkayasa ulang dengan nanopartikel piezoelektrik responsif frekuensi?" potong Wawan, mengulangi kalimat yang pernah didengarnya dari sang mantan.

Debora terdiam. "Material apa?"

"Mousepad saya," kata Wawan, mengangkat *mousepad* capybara itu.

Di saat yang sama, Pak Wijatmoko, dalam perenungan mendalam tentang potensi pasar stapler berkedip, tanpa sengaja menjatuhkan pulpen antik kromnya. Pulpen itu menggelinding di lantai dan berhenti tepat di bawah meja Wawan, menyentuh kabel power supply komputer Wawan.

Seketika, kedipan berhenti.

Stapler kembali solid. Ferdinand kembali hijau sepenuhnya. Divi si kucing meregangkan tubuh dengan malas, seolah baru bangun dari tidur siang yang sangat singkat dan membingungkan secara kuantum. Hening.

Wawan, Debora, dan Pak Wijatmoko menatap pulpen itu, lalu saling pandang.

"Pulpen saya!" seru Pak Wijatmoko. "Pulpen saya yang menghentikannya! Pasti karena kandungan logam mulianya menetralisir... eh... gelombang kedipan dinamis itu!"

Debora berjongkok, mengamati pulpen dan kabel. "Atau," katanya pelan, "Pulpen ini, yang terbuat dari logam konduktif, secara tidak sengaja meng-ground-kan kebocoran arus frekuensi tinggi aneh yang dihasilkan oleh komputermu, yang diperkuat oleh *mousepad* eksperimentalmu, dan dipicu oleh kode CSS gilamu itu."

Wawan menatap *mousepad* capybaranya, lalu ke komputernya, lalu ke kode di layar. Semuanya tampak begitu jelas sekarang, dalam kacamata absurditas pasca-kejadian. Kombinasi dari kode CSS yang terlalu ambisius, *hardware* yang aneh (*mousepad* piezoelektrik?), dan mungkin sedikit kebocoran listrik dari *power supply* murahan kantor, telah menciptakan fenomena lokal yang melanggar beberapa hukum fisika dasar dan hampir mengubah kucing kantor menjadi partikel virtual.

"Jadi," kata Wawan perlahan, "Solusinya bukan memperbaiki CSS?"

"Solusinya," kata Debora sambil berdiri dan menepuk-nepuk debu dari celananya, "Adalah memastikan pulpen Pak Wijatmoko selalu menyentuh kabel *power supply*-mu. Atau, kau tahu, menulis kode yang lebih waras dan membuang *mousepad* itu."

Pak Wijatmoko mengambil pulpennya dengan bangga. "Tentu saja pulpen ini kuncinya! Warisan leluhur! Mungkin kakek buyut saya sudah meramalkan era disrupsi digital ini!"

## Epilog: Kembali ke Normalitas (yang Relatif)

Beberapa jam kemudian, kantor Piksel Dinamis Nusantara kembali tenang. Tombol "Pesan Sambal Sekarang!" sudah berfungsi normal, meskipun warnanya masih sedikit terlalu merah dan bayangannya masih agak norak (Wawan terlalu trauma untuk menyentuhnya lagi). Stapler tetap diam di meja Wawan, tidak menunjukkan tanda-tanda keinginan untuk berkedip atau bermeditasi. Ferdinand si tanaman tampak sedikit lebih hijau dari biasanya, seolah baru saja menjalani spa fotosintesis kuantum. Divi si kucing tidur pulas di atas tumpukan dokumen laporan bug Debora yang kini setebal kamus, sesekali menggerakkan kumisnya seolah sedang memimpikan persamaan Schrödinger.

Pak Wijatmoko sedang sibuk menyusun proposal untuk "Teknologi Pembumian Aset Berbasis Logam Mulia Antik" yang akan ia presentasikan ke investor Koperasi Simpan Pinjam 'Maju Mundur Jaya' besok. Ia yakin ini akan lebih laku daripada platform manajemen resep sambal.

Debora sedang menulis email panjang kepada bagian IT (yang terdiri dari satu orang bernama Agus yang lebih sering main game online) tentang pentingnya memeriksa grounding seluruh instalasi listrik kantor.

Dan Wawan? Ia sedang menatap *mousepad* capybaranya. Ia tidak membuangnya. Sebaliknya, ia membungkusnya dengan beberapa lapis aluminium foil, berharap itu akan cukup untuk menahan potensi gangguan realitas berikutnya. Ia juga memutuskan untuk mengurangi konsumsi kopi oplosan durian-terasi dan mungkin mencoba teh kamomil.

Tepat sebelum ia mematikan komputernya untuk pulang, sebuah notifikasi muncul di layarnya. Email dari Bejo si anak intern.

Subjek: Penemuan Baru!

Isi:
"Pak Wawan, saya tadi iseng menghubungkan server kentang saya ke printer kantor via Bluetooth (jangan tanya kenapa). Anehnya, sekarang setiap kali saya print dokumen, lampu neon di toilet lantai 3 jadi disko! Keren kan? Mungkin bisa jadi fitur baru?"

Wawan menutup laptopnya perlahan. Besok adalah hari yang baru. Dan kemungkinan besar, sama anehnya.

---
**Illustration:** "A stressed-out Indonesian programmer (Wawan) in a messy office cubicle stares in horror at his maroon stapler, which is blinking rapidly in and out of existence. On his desk, a quirky mousepad featuring a capybara wearing sunglasses emits a faint yellow glow. In the background, a clueless manager (Pak Wijatmoko) excitedly gestures at a potted plant (Ferdinand) whose leaves are also blinking green and transparent. A ginger and white cat (Divi) under the desk is similarly blinking. The office vibe is chaotic yet mundane. Style: Absurdist cartoon, Douglas Adams-esque humor."