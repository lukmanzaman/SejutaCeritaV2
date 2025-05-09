# Perkara Gradien Apel Malang dan Validasi Semantik Tangkainya

Kliwon Wibisono menatap objek di depannya dengan tatapan yang biasa ia pasang ketika berhadapan dengan teka-teki silang yang kolom menurunnya hanya berisi huruf vokal dan kolom mendatarnya ditulis dalam bahasa Linear B yang diterjemahkan buruk dari bahasa Klingon. Objek itu adalah sebuah Apel Malang. Bukan sembarang Apel Malang, tentu saja. Ini adalah Apel Malang Spesimen 7-Gamma-Kilo, produk unggulan terbaru dari Divisi Fito-Genetika Terapan yang, menurut memo terakhir, "siap merevolusi pengalaman sarapan pagi dengan tingkat kerenyahan terukur dan *mouthfeel* yang dapat diprogram."

Masalahnya bukan pada kerenyahan atau *mouthfeel*-nya. Masalahnya, seperti biasa, datang dari Departemen Tata Letak Pektin dan Validasi Vitamin (DTLPVV), sebuah entitas birokrasi yang keberadaannya saja sudah merupakan argumen kuat mendukung teori kekacauan universal. Departemen ini, yang dipimpin oleh sosok legendaris dalam ketidakjelasan, Pak Broto, baru saja mengirimkan Spesifikasi Desain Final (Versi 3.14_revisi_urgente_sekali_FINAL_banget) untuk Spesimen 7-Gamma-Kilo.

"Jadi," gumam Kliwon sambil mengusap pelipisnya yang mulai berdenyut, membaca ulang dokumen setebal buku telepon kota kecil itu. "Dia ingin `border-radius: 50%;` absolut. Sempurna bulat. Bukan oval, bukan lonjong, bukan ‘hampir bulat tapi ada lekukan lucu di dekat tangkai’. Bulat. Seperti bola biliar kosmik."

Ia menyeruput kopi paginya yang kini sudah mendingin hingga mencapai suhu yang secara termodinamika tidak menarik. Cangkir kopinya meninggalkan cincin cokelat samar di atas meja kerjanya yang terbuat dari bahan komposit aneh yang tampak seperti kayu tapi berbau seperti ozon dan sedikit penyesalan. Kebiasaan minum kopi ini adalah satu-satunya jangkar kewarasannya di tengah lautan absurditas pekerjaannya sebagai Penata Kode Kuliner Senior.

"Dan..." lanjutnya, matanya menyipit membaca baris berikutnya. "`background-image: linear-gradient(to right top, #ff0000, #ffa500, #ffff00, #008000);` Tapi," jeda Kliwon, menarik napas dalam-dalam, "...gradiennya harus bersifat `liquid` dan beradaptasi secara *real-time* dengan intensitas dan sudut datang cahaya ambien. Plus, transisinya harus *easing* `cubic-bezier(0.42, 0, 0.58, 1)`."

Ini bukan sekadar permintaan. Ini adalah deklarasi perang terhadap fisika, optik, dan akal sehat. Bagaimana mungkin sebuah apel, sebuah benda biologis yang mulia dalam kesederhanaannya, diharapkan mematuhi fungsi *easing* CSS?

Seolah itu belum cukup, ada catatan kaki yang ditulis tangan dengan tinta ungu mencolok khas Pak Broto: "NB: Pastikan *semantic markup* tangkai mematuhi standar W3C (Wadah Wit-witan Wangi Cetha) terbaru. `<div>` tidak diperbolehkan untuk struktur utama tangkai! Gunakan tag `<tangkai>` dan `<helai-sisa-bunga>` yang sesuai. Validasi akan dilakukan secara manual menggunakan Penggaris Semantik™ model terbaru."

Kliwon menatap Apel Malang Spesimen 7-Gamma-Kilo yang duduk manis di atas piringan anti-gravitasi mini di mejanya. Apel itu tampak... polos. Hijau dengan semburat merah muda malu-malu. Jauh dari gradien pelangi cair yang diminta Pak Broto. Dan tangkainya? Kliwon berani bertaruh seratus kredit republik bahwa tangkai itu tidak tahu menahu soal *semantic markup*. Tangkai itu mungkin hanya sibuk menjadi... tangkai.

"Baiklah, apel," desah Kliwon. "Mari kita lihat apa yang bisa kita lakukan dengan 'stylesheet'-mu."

## Debugging Warna dan Pergulatan Sintaksis Buah

Proses "men-style" buah di Divisi Fito-Genetika Terapan bukanlah perkara mengoleskan cat atau memoles lilin. Itu adalah proses rumit yang melibatkan manipulasi medan bio-elektrik halus, penyetelan frekuensi resonansi seluler, dan sesekali, penggunaan paksa perintah `!important` pada level molekuler. Alat utama Kliwon adalah Konsol Penata Gaya Universal (KPGU) Mark IV, sebuah mesin yang tampak seperti persilangan antara mesin kasir era disko dan gurita kromium.

Kliwon mengenakan sarung tangan haptik dan mulai mengetikkan perintah ke antarmuka KPGU yang melayang di udara.

```css
/* Apel Malang Spesimen 7-Gamma-Kilo - Stylesheet Utama v0.1 */
#spesimen-7-gamma-kilo {
  display: block; /* Tentu saja block, memangnya inline? Absurd. */
  position: relative; /* Agar gradiennya nanti tidak lari ke semangka sebelah. */
  width: 8.5cm; /* Ukuran standar apel premium. */
  height: 8.5cm; /* Harus sama persis dengan width! */
  border-radius: 50%; /* Ini dia... Semoga berhasil. */
  /* ... properti lain menyusul ... */
}
```

Ia menekan tombol 'Render'. Apel di depannya bergetar sedikit. Perlahan, bentuknya mulai... membundar. Tapi tidak sempurna. Ada sedikit tonjolan di "kutub selatan" apel, seolah-olah ia menolak keras untuk mematuhi perintah `border-radius`.

"Ah, klasik," gerutu Kliwon. "Konflik dengan properti `natural-shape-tendency`. Harus di-*override*."

Ia menambahkan baris baru: `natural-shape-tendency: none !important;`. Tombol 'Render' ditekan lagi. Kali ini, apel itu mengembang sedikit lalu menyusut kembali menjadi bola yang hampir sempurna. Nyaris. Masih ada lekukan minor di dekat tangkai.

"Mungkin masalah *inheritance* dari `core-structure`?" gumamnya. Ia membuka inspektur elemen biologis apel itu, sebuah diagram rumit yang menampilkan jaringan pembuluh pektin dan matriks selulosa. "Atau mungkin... Pak Broto lupa mendefinisikan `box-sizing: border-box;` di level genom?"

Sambil bergumam tentang kebiasaan buruk pengembang inti buah yang tidak pernah me-reset CSS bawaan, Kliwon mencoba beberapa *hack*. Ia mengoleskan sedikit gel konduktif berbasis madu murni ke area lekukan (`/* Hack untuk position: sticky; sementara */`), lalu mencoba memanipulasi medan gravitasi mikro di sekitar tangkai menggunakan pinset sonik. Apel itu merespons dengan mengeluarkan bunyi 'plop' lirih dan sedikit bergeser ke kiri.

"Bukan itu maksudku!" seru Kliwon. "Kembali ke `position: relative;`!"

Masalah gradien lebih pelik lagi. KPGU Mark IV tampaknya kesulitan menerjemahkan `linear-gradient` CSS menjadi instruksi pigmentasi biologis *real-time*. Percobaan pertama menghasilkan apel dengan belang-belang merah, oranye, kuning, dan hijau yang kaku seperti bendera negara yang baru disetrika.

"Tidak, tidak, tidak! Harus *liquid*! Cair! Mengalir!" Kliwon mengutak-atik parameter `gradient-flow-rate` dan `pigment-viscosity`. Hasilnya lebih buruk: warna-warna itu mulai berputar acak seperti layar TV rusak, membuat Kliwon sedikit mual.

Ia memutuskan untuk berkonsultasi dengan satu-satunya entitas di departemen yang mungkin memiliki wawasan (atau setidaknya, simpati): Komputron Pelunak Alpukat, sebuah AI purba yang menghuni mainframe di sudut ruangan. Komputron ini awalnya dirancang untuk mengoptimalkan kematangan alpukat, tapi setelah pembaruan firmware yang serampangan beberapa dekade lalu, ia mengembangkan kepribadian yang agak melankolis dan obsesi pada puisi Vogon (untungnya, ia hanya membacanya, tidak menuliskannya).

"Komputron," panggil Kliwon ke mikrofon interkom. "Aku punya masalah dengan `linear-gradient` pada Spesimen 7-Gamma-Kilo."

Keheningan sesaat, lalu suara statik disusul suara monoton yang terdengar seperti kerikil digiling di dasar sumur. "Ah... gradien. Fana. Seperti embun pagi di kelopak bunga plutonium. Apakah Anda sudah mencoba... me-refresh *cache* klorofilnya?"

"Sudah, Komputron. Tiga kali. Hasilnya tetap belang kaku," jawab Kliwon, menahan keinginan untuk membenturkan kepalanya ke KPGU.

"Hmm... menarik. Bagaimana dengan properti `color-interpolation-method`? Apakah sudah diatur ke `perceptual` atau masih `chromatic-aberration-prone`?"

"Sudah `perceptual`!"

"Mungkin... mungkin masalahnya bukan di kode. Mungkin apelnya... sedih?" saran Komputron. "Coba putarkan lagu keroncong. Spesimen alpukat seri Beta dulu merespon baik terhadap Bengawan Solo."

Kliwon menghela napas. Ini akan jadi hari yang panjang. Ia melirik cangkir kopinya yang kosong. Mungkin ia butuh isi ulang. Saat ia beranjak dari kursinya, sikunya tak sengaja menyenggol cangkir itu. Cangkir terpelanting, dan sisa-sisa kopi dingin yang terakhir—ampasnya yang pahit dan beberapa tetes cairan cokelat pekat—tumpah mengenai gulungan perkamen aneh yang terhubung ke KPGU, yang berfungsi sebagai *stylesheet* fisik sekunder untuk kasus-kasus bandel.

"Sial!" umpat Kliwon, meraih tisu dengan panik.

Tapi sebelum ia sempat membersihkannya, sesuatu yang aneh terjadi. Lampu indikator gradien pada KPGU berkedip liar. Apel di depannya mulai bersinar lembut. Warna-warna kaku tadi melebur, mengalir, membentuk gradien pelangi cair yang indah, persis seperti yang diminta Pak Broto. Merah menyala di puncak, berangsur menjadi oranye cerah, kuning keemasan, lalu hijau segar di bagian bawah. Transisinya mulus, cair, dan benar-benar beradaptasi dengan cahaya lampu neon di atas mejanya.

Kliwon terpaku. "Bagaimana...?"

Kemudian ia mendengarnya. Suara berdendang lirih, nyaris tak terdengar, datang dari arah apel. Melodi dangdut lawas yang samar-samar familiar.

"...*Kopi dangdut... bikin kupenat... lalala...*\~"

Apel Malang Spesimen 7-Gamma-Kilo, dengan gradien cairnya yang sempurna, kini sedang menyanyikan lagu dangdut.

## Inspeksi Tangkai dan Validasi Tak Terduga

Memo dari Pak Broto datang lebih cepat dari perkiraan, dibawa oleh seekor kumbang mekanik yang berdengung dan mendarat dengan presisi menyebalkan tepat di tengah diagram *semantic markup* tangkai yang sedang coba digambar Kliwon. Isinya singkat dan lugas: "Inspeksi pukul 14.00. Pastikan semua properti sesuai spesifikasi. Kegagalan akan mengakibatkan *rollback* ke versi Buah Pir Standar (tidak enak). Ttd, Broto."

Kliwon melirik jam. Pukul 13.45. Ia melirik apelnya. Gradiennya masih sempurna cair, berkilauan indah. Nyanyian dangdutnya sudah sedikit lebih keras, kini diiringi getaran bass halus yang membuat piringan anti-gravitasinya sedikit bergoyang.

"Oke, apel," bisik Kliwon. "Fase kritis. Apapun yang terjadi, tetaplah tampak... normal. Normal dalam artian memenuhi spesifikasi. Jangan terlalu banyak bass, oke?"

Apel itu seolah mengerti, getarannya sedikit mereda, meski nyanyiannya terus berlanjut pada volume latar yang sopan.

Tepat pukul 14.00, pintu laboratorium mendesis terbuka dan Pak Broto masuk. Sosoknya kurus tinggi, mengenakan setelan safari berwarna khaki yang tampaknya satu ukuran terlalu kecil, memberinya aura penjaga kebun binatang yang tersesat di kantor pemerintahan. Di tangannya tergenggam Penggaris Semantik™ model terbaru, alat yang tampak mencurigakan seperti penggaris logam biasa tapi dengan lampu LED berkedip-kedip dan antena kecil.

"Wibisono," sapa Pak Broto tanpa basa-basi, matanya langsung tertuju pada apel. "Bagaimana progres Spesimen 7-Gamma-Kilo?"

"Sudah siap untuk inspeksi, Pak Broto," jawab Kliwon, berusaha terdengar percaya diri sambil berdoa dalam hati agar Pak Broto sedikit tuli atau setidaknya tidak punya selera musik dangdut.

Pak Broto mendekati meja, mengabaikan Kliwon sepenuhnya dan fokus pada apel. Ia mengitari meja, matanya menyipit menilai kebulatan apel. "Hmm... `border-radius`... Tampaknya... bisa diterima." Ia mengeluarkan kaca pembesar seukuran piring kecil dari sakunya. "Transisi gradiennya?"

Ia mengamati permukaan apel dengan saksama. "Ya, ya... `cubic-bezier(0.42, 0, 0.58, 1)`. Saya bisa lihat *easing*-nya. Cukup memuaskan, Wibisono. Tidak buruk untuk percobaan ketiga."

Kliwon menahan napas. Sejauh ini bagus. Nyanyian apel masih lirih, tenggelam oleh suara dengungan samar dari ventilasi udara dan detak jantung Kliwon sendiri yang berdegup kencang.

Kemudian, Pak Broto mengangkat Penggaris Semantik™-nya. "Sekarang... bagian terpenting. Validasi *markup* tangkai."

Inilah momennya. Kliwon tahu persis apa yang harus dilakukan. Ia telah menghabiskan satu jam terakhir dengan panik mencoba berbagai *pseudo-tag* HTML5 pada tangkai apel menggunakan pinset sonik, berharap salah satunya akan dikenali oleh Penggaris Semantik™ yang terkenal rewel itu. Fokus Pak Broto pada detail teknis yang nyaris tidak relevan ini adalah satu-satunya harapannya.

Pak Broto menempelkan ujung penggaris ke pangkal tangkai apel. Lampu LED di penggaris berkedip-kedip merah, kuning, lalu hijau. "Membaca struktur DOM batang..." gumamnya. "Tag `<tangkai>`... atribut `id='tangkai-utama'`... Kelas `.kelas-serat-primer`... Ya, ya..."

Kliwon memperhatikan Pak Broto dengan saksama. Pria itu begitu terhanyut dalam analisis struktur tangkai, memeriksa setiap milimeter seolah mencari cacat tersembunyi dalam kode sumber alam semesta. Ia sama sekali tidak memperhatikan bahwa apel di bawah tangkai itu kini mulai sedikit bergoyang mengikuti irama, dan volume nyanyiannya perlahan naik.

"...*yang jantung hati... berdebar-debar...*\~" nyanyi apel itu, sedikit lebih jelas sekarang.

Pak Broto mengerutkan kening, tapi bukan karena suara itu. "Tunggu sebentar... Ada elemen `<helai-sisa-bunga>` tanpa atribut `alt`. Ini pelanggaran aksesibilitas minor, Wibisono! Bagaimana jika ada pengguna dengan pembaca layar khusus tumbuhan yang mencoba mengidentifikasi bagian ini?"

"Akan segera saya perbaiki, Pak!" sahut Kliwon cepat, berpura-pura mencatat di tabletnya.

"Bagus. Pastikan itu dilakukan sebelum *deployment* ke keranjang buah konsumen." Pak Broto menarik penggarisnya. Lampu hijau menyala stabil. "Secara struktural... valid. Dengan catatan kecil tadi."

Ia meluruskan badan, menatap apel itu sekali lagi, kali ini dengan ekspresi yang hampir bisa disebut puas. Gradiennya masih berkilauan sempurna. Bentuknya bulat mulus. Tangkainya... valid secara semantik.

Nyanyian apel mencapai crescendo lirih: "...*aduhai asyiknya...*\~"

Pak Broto tampak tidak terpengaruh. Mungkin ia mengira itu suara dari AC atau dengungan dari Komputron di sudut. Atau mungkin, di dunianya yang penuh aturan CSS dan tag HTML, sebuah apel bernyanyi dangdut adalah anomali yang terlalu biologis untuk diproses oleh otaknya yang terstruktur rapi.

"Baiklah, Wibisono," kata Pak Broto sambil menyelipkan kembali Penggaris Semantik™ ke dalam saku safarinya. "Spesimen 7-Gamma-Kilo lolos inspeksi. Lanjutkan ke tahap berikutnya: integrasi dengan *widget* kalender kedaluwarsa."

Ia berbalik dan berjalan keluar pintu, meninggalkan Kliwon yang lemas karena lega bercampur bingung.

Kliwon menatap apel yang kini bernyanyi dengan lebih bebas. "Kau berhasil, sobat," katanya pada apel itu. "Entah bagaimana caranya."

Apel itu hanya menjawab dengan lanjutan reff lagu dangdutnya.

Saat Kliwon mulai membersihkan sisa-sisa kekacauan di mejanya, termasuk noda kopi yang kini mengering di *stylesheet* perkamen, sebuah memo baru melayang masuk melalui slot pneumatik. Dari Pak Broto, tentu saja.

Isinya: "Tugas Prioritas Tinggi: Spesimen Nanas Madu seri Delta-9. Implementasikan *layout* Flexbox adaptif untuk setiap 'mata' nanas. Pastikan `justify-content: space-between;` dan `align-items: center;` pada sumbu visual utama. Deadline: Besok pagi. Ttd, Broto."

Kliwon membaca memo itu dua kali. Flexbox. Untuk setiap mata nanas. Ratusan mata. Ia menoleh ke arah lemari pendingin tempat Spesimen Nanas Madu Delta-9 disimpan, membayangkan kerumitan geometris dan sintaksis CSS yang menantinya.

Ia menghela napas panjang, meraih cangkir kopinya yang kosong, lalu menatap nanas imajiner di depannya dengan tatapan kosong. Mungkin... mungkin sedikit kopi yang tumpah lagi bisa membantu? Atau mungkin kali ini ia perlu mencoba teh melati dan lagu qasidah? Dunia penataan kode kuliner memang penuh misteri.

---
**Illustration:** `A stressed man in a lab coat (Kliwon) staring in bewildered relief at a large, perfectly round Malang apple that glows with a beautiful liquid rainbow gradient. The apple is subtly vibrating on its anti-gravity plate and faint musical notes are visibly drifting from it. In the foreground, oblivious, a stern, skinny bureaucrat (Pak Broto) in an ill-fitting khaki safari suit is meticulously inspecting the apple's stem with a ridiculously large magnifying glass and a metal ruler covered in blinking LEDs. The background is a sterile, slightly cluttered lab filled with bizarre gadgets, wires, and other fruits exhibiting odd behaviors (like a slightly blurry pear or a lemon emitting static sparks). Style: Whimsical, retro-futuristic illustration, humorous, detailed.`