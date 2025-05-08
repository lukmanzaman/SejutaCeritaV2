# Kekacauan Selektor Universal

Gunadi Wibisono adalah pria yang hidupnya diatur oleh dua pilar fundamental: kerapian kode dan kerapian rak bumbu. Baginya, sebuah `div` yang tidak tertutup dengan benar sama menyebalkannya dengan botol kecap manis yang diletakkan di sebelah saus tiram. Keduanya adalah pelanggaran terhadap tatanan alam semesta yang harmonis, sebuah dosa estetika yang mengganggu tidurnya lebih parah daripada tenggat waktu klien yang mendekat dengan kecepatan asteroid menuju dinosaurus yang naif. Pagi itu, seperti pagi-pagi lainnya selama enam tahun terakhir karirnya sebagai programmer lepas spesialis *front-end* yang terlalu banyak bekerja dan kurang diapresiasi, dimulai dengan ritual sakral: menyeduh kopi hitam pekat tanpa gula (gula merusak `purity` kafein) dan memeriksa integritas struktur direktori proyek terbarunya.

Namun, pagi ini ada anomali. Di atas keyboard mekanikalnya yang berisik namun memuaskan, tergeletak secarik kertas. Bukan kertas biasa, melainkan selembar tisu makan bekas yang sudah agak lecek, jenis yang biasa didapat dari warung nasi uduk pinggir jalan. Dan di atas tisu itu, tertulis sebuah daftar. Daftar belanja. Tapi bukan daftar belanja biasa.

Daftar itu berbunyi:

```css
/* Daftar Belanja Mendesak - Prioritas: Tinggi Sekali! */

item#telur-ayam-kampung {
  quantity: 6;
  origin: "Peternakan Pak Kumis Legit";
  color: #F5F5DC; /* Beige standar, jangan yang pucat! */
  margin-bottom: 10px;
}

item.kebutuhan-pokok[type="beras"] {
  weight: 5kg;
  variant: "Pandan Wangi Super Deluxe";
  padding-left: 5%; /* Pastikan karung tidak penyok sebelah */
}

item#ambiguitas-eksistensial {
  quantity: 1kg; /* Kemasan vakum kalau ada */
  opacity: 0.7; /* Jangan terlalu pekat, nanti pusing */
  display: inline-block;
}

item[data-category="kebersihan"] > span.merek {
  font-weight: bold;
  text-decoration: underline wavy red; /* HARUS MERK ITU! */
}

item#kesunyian-kalengan {
  quantity: 3;
  state: preserved;
  border: 1px dashed rgba(0,0,0,0.2); /* Cek segel! */
}

item.kaus-kaki-flamingo {
  quantity: 1pair;
  target-recipient: "Flamingo Peliharaan Tetangga Sebelah (Yang Merah Jambu Paling Ngejreng)";
  float: right; /* Biar gampang diambil */
}

/* TODO: Refactor nanti kalau sempat, mungkin pakai SASS? */
```

Gunadi membaca ulang daftar itu tiga kali. Matanya menyipit. Otaknya, yang biasanya lihai membedah struktur DOM atau men-debug JavaScript yang membingungkan, kini berusaha memproses kombinasi antara kebutuhan rumah tangga mundane dengan sintaks Cascading Style Sheets. "Ambiguitas eksistensial satu kilo?" gumamnya. "Opacity nol koma tujuh? `display: inline-block`? Apa ini semacam metafora puitis dari programmer depresi?"

Dia melirik Schrödinger, kucing oranye gembrotnya yang sedang tertidur pulas di atas tumpukan buku referensi O'Reilly, perutnya naik turun dengan ritme yang menenangkan. Schrödinger, yang dinamai demikian karena keberadaannya seringkali terasa probabilistik (kadang ada, kadang tidak ada saat dipanggil, terutama saat waktunya makan), tampak tidak peduli.

"Ini kerjaanmu, Yang Mulia?" tanya Gunadi pada si kucing. Schrödinger hanya membuka satu mata, menatap Gunadi dengan pandangan 'apakah-makanan-sudah-siap?', lalu menutupnya lagi. Jelas bukan dia pelakunya. Kucing itu bahkan kesulitan memahami konsep 'jangan menggaruk sofa', apalagi sintaks CSS.

Gunadi menghela napas. Mungkin ini hanya lelucon dari temannya sesama programmer, atau mungkin efek samping dari begadang tiga malam berturut-turut menyelesaikan proyek klien yang *scope*-nya merayap lebih cepat dari inflasi harga bawang merah. Dia memutuskan untuk mengabaikannya sejenak dan fokus pada kopinya.

## Intervensi Gaya yang Tidak Disengaja

Setelah menyeruput setengah cangkir kopinya, rasa penasarannya mengalahkan akal sehatnya. Tangannya gatal. Sebagai seorang perfeksionis *front-end*, dia tidak tahan melihat kode yang, menurutnya, bisa dioptimalkan. Terutama komentar `/* TODO: Refactor nanti kalau sempat... */`. Itu seperti undangan terbuka.

"Oke, mari kita lihat," gumamnya, mengambil pulpen dari mejanya. "Pertama, warna telur ini. Beige? Terlalu membosankan. Kenapa tidak... *chartreuse*?" Dia mencoret `#F5F5DC` dan menggantinya dengan `#7FFF00`, warna hijau kekuningan yang selalu mengingatkannya pada slime di film-film tahun 80-an. Dia melakukannya hanya iseng, sebagai bentuk protes diam-diam terhadap daftar belanja absurd ini.

Dia kemudian melanjutkan ritual paginya: mandi, berpakaian (kaos band indie obskur dan celana kargo), lalu membuka kulkas untuk mengambil telur buat sarapan. Dan di sanalah mereka. Enam butir telur ayam kampung, tergeletak manis di rak telur, semuanya berwarna hijau *chartreuse* terang yang menyilaukan. Bukan dicat. Bukan dibungkus. Warna cangkangnya *memang* hijau chartreuse.

Gunadi membeku. Kopi di tangannya hampir tumpah. Dia mengambil sebutir telur, memutarnya di bawah cahaya lampu dapur. Warnanya solid, merata, dan tampak sangat... nyata. Dia menciumnya. Baunya seperti telur biasa. Dia mengetuknya pelan. Bunyinya seperti telur biasa.

"Oke," katanya pada dirinya sendiri, mencoba terdengar tenang padahal jantungnya mulai memainkan *drum solo* genre *progressive metal*. "Ini pasti halusinasi. Kurang tidur. Terlalu banyak kafein. Atau... mungkin kertas tisu itu terkontaminasi LSD dari warung nasi uduk?" Dia menggelengkan kepala. Pilihan terakhir terdengar paling tidak mungkin, meskipun paling menarik dari sudut pandang naratif.

Dia kembali ke meja kerjanya, menatap daftar belanja di tisu itu dengan pandangan baru. Ini bukan lelucon. Ini bukan halusinasi. Ini... sesuatu yang lain. Sesuatu yang aneh dan berpotensi merepotkan. Dia mengambil pulpennya lagi, kali ini dengan sedikit gemetar.

"Mari kita coba sesuatu yang lebih... signifikan," bisiknya. Matanya tertuju pada baris: `item#ambiguitas-eksistensial { ... opacity: 0.7; ... }`. Dia mencoret `0.7` dan menggantinya dengan `0.1`.

Tidak ada yang terjadi. Setidaknya, tidak ada yang terlihat langsung. Dia merasa sedikit kecewa, sekaligus lega. Mungkin efeknya hanya berlaku untuk objek fisik konkret seperti telur? Dia mengangkat bahu, memutuskan untuk melupakan eksperimen aneh ini dan pergi berbelanja bahan makanan yang *benar-benar* dia butuhkan (yang daftarnya dia tulis di aplikasi *to-do list* canggih di ponselnya, tentu saja).

## Percakapan Kriptik di Lorong Sembako

Warung kelontong Bu Retno adalah institusi lokal. Terletak di sudut jalan, terjepit di antara salon kecantikan "Cetar Membahana" dan bengkel tambal ban "Lancar Jaya Selamanya", warung itu adalah pusat gosip, solusi darurat kebutuhan rumah tangga, dan sumber kebijaksanaan duniawi yang tak terduga. Bu Retno sendiri, seorang wanita paruh baya dengan sanggul kokoh dan senyum penuh teka-teki, adalah penjaga gerbangnya.

"Pagi, Mas Gunadi!" sapa Bu Retno ceria saat Gunadi masuk, bel kecil di atas pintu berbunyi nyaring. "Cari apa hari ini? Mau coba keripik singkong edisi terbatas kami? Baru datang kemarin, punya `box-shadow` yang halus sekali, hasil racikan keponakan saya yang kuliah DKV."

Gunadi tersenyum tipis. "Pagi, Bu. Biasa saja, Bu. Telur, beras..." Dia berhenti sejenak, ragu-ragu. "...dan mungkin... ehm... Ibu kebetulan jual... ambiguitas eksistensial?"

Bu Retno mengedipkan matanya perlahan, seperti reptil purba yang sedang mempertimbangkan mangsa. "Oh, yang itu?" jawabnya santai, seolah Gunadi baru saja menanyakan harga mi instan. "Stok lagi kosong, Mas. Kemarin laku keras. Diborong semua sama bapak-bapak yang pakai dasi kupu-kupu warna neon sama kacamata las. Katanya buat proyek renovasi pemahaman diri."

Gunadi ternganga. "Bapak... pakai dasi kupu-kupu neon dan kacamata las?"

"Iya," Bu Retno mengangguk. "Orangnya agak buru-buru. Sempat tanya juga soal selotip dua sisi warna magenta, tapi saya lagi kehabisan. Aneh ya, zaman sekarang orang cari selotip warna spesifik begitu." Bu Retno mengangkat bahu, lalu mulai menimbang beras untuk Gunadi. "Ngomong-ngomong soal warna, Mas Gunadi, telur ayam kampungnya mau yang warna biasa atau yang lagi promo diskon warna... *chartreuse*?"

Gunadi hampir menjatuhkan keranjang belanjanya. "Ibu... tahu soal telur hijau?"

"Lho, tentu saja," kata Bu Retno sambil menyerahkan sekantong beras. "Itu kan bagian dari Penyesuaian Palet Musiman Sektor 7G. Biasanya sih baru aktif minggu depan, tapi mungkin ada *deployment* lebih awal. Kadang suka gitu, Mas, kalau `caching`-nya belum di-*purge*." Dia mencondongkan tubuh lebih dekat, berbisik, "Saran saya, Mas, perhatikan baik-baik `padding` dalam hidup. Jangan sampai elemen-elemen penting jadi saling tumpang tindih. Repot nanti `debugging`-nya."

Gunadi hanya bisa mengangguk kosong, otaknya berusaha keras memproses informasi yang baru didengarnya. Penyesuaian Palet Musiman? Deployment? Caching? Padding? Bu Retno ini mantan *sysadmin* atau bagaimana? Dan siapa bapak berdasi kupu-kupu neon itu? Kenapa dia butuh ambiguitas eksistensial dan selotip magenta?

Saat membayar, Gunadi melihat setumpuk formulir aneh di dekat kasir. Formulir P-47b: Laporan Keluhan Metafisik Ringan. Di bawahnya ada catatan kecil: "Harap ditempel menggunakan selotip dua sisi warna magenta." Gunadi menelan ludah. Ini semakin aneh.

Dia berjalan pulang dengan pikiran berkecamuk. Efek `opacity` yang dia ubah tadi pagi... apakah itu sebabnya percakapannya dengan Bu Retno terasa agak... transparan? Seolah ada lapisan makna lain yang tidak bisa dia tangkap sepenuhnya?

## Debugging Realitas di Ruang Tamu

Kembali di apartemennya, Gunadi menatap daftar belanja tisu itu dengan campuran antara ketakutan dan ketertarikan seorang ilmuwan gila. Jika mengubah warna telur atau `opacity` ambiguitas bisa terjadi, apa lagi yang mungkin? Bagaimana jika dia mencoba sesuatu yang lebih fundamental?

Dia mengambil pulpennya. Di bawah daftar item, dia menambahkan aturan CSS baru:

```css
#tagihan-listrik {
  display: none;
}
```

Dia menunggu sejenak. Tidak ada efek dramatis. Dia lalu memeriksa tumpukan surat di meja samping pintu masuk. Tumpukan itu masih di sana, tapi... amplop coklat dari perusahaan listrik yang kemarin membuatnya stres, kini lenyap tanpa jejak. Hilang begitu saja. Listrik di apartemennya masih menyala terang. Tagihan itu secara efektif telah dihapus dari eksistensi lokalnya.

Senyum kecil mulai terbentuk di wajah Gunadi. Ini... ini luar biasa! Dia bisa menghilangkan semua masalahnya dengan beberapa baris CSS! Tagihan kartu kredit? `display: none;`. Email dari klien yang rewel? `visibility: hidden;`. Kenangan memalukan dari pesta kantor tahun lalu? `filter: blur(10px); opacity: 0;`.

Tapi kemudian dia teringat flamingo-flamingo di taman kota. Mereka selalu tampak begitu... tidak pada tempatnya. Berdiri dengan satu kaki di tengah taman kota metropolitan, seolah tersesat dalam perjalanan migrasi dari dimensi lain. Mereka juga sering berisik di pagi hari.

Dengan semangat seorang *web developer* yang baru menemukan *framework* baru yang mengkilap, Gunadi menambahkan:

```css
.flamingo-di-taman {
  position: absolute;
  top: -1000vh; /* Jauh ke atas sana */
  left: 500vw; /* Jauh ke samping sana */
  transition: all 0.5s ease-out; /* Biar perginya mulus */
}
```

Dia mengintip keluar jendela yang menghadap taman. Tidak ada perubahan instan. Mungkin perlu waktu untuk *propagation* DNS... atau apapun padanan metafisiknya.

Keesokan paginya, taman kota itu sunyi senyap. Flamingo-flamingo itu lenyap. Hanya beberapa bulu merah muda halus yang tertinggal di rumput, berkilauan tertimpa embun pagi, seperti sisa-sisa mimpi yang aneh. Warga sekitar tampak bingung, berjalan hilir mudik mencari sumber kebisingan pagi yang biasa mereka keluhkan namun kini mereka rindukan.

Gunadi merasa sedikit bersalah, tapi juga sangat berkuasa. Dia adalah penguasa CSS realitas lokal! Dia bisa mengatur ulang dunia sesuai keinginannya! Apa selanjutnya? Mengatur ulang lalu lintas dengan `flexbox`? Memberi `border-radius` pada gedung-gedung pencakar langit?

Tepat saat imajinasinya mulai liar, bel pintunya berbunyi.

## Auditor Properti dengan Meteran Laser

Di depan pintu berdiri seorang pria paruh baya yang mengenakan setelan jas sedikit kusut, dasi kupu-kupu berwarna kuning stabilo (bukan neon, tapi cukup mendekati), dan senyum yang terlalu lebar. Di tangannya tergenggam sebuah meteran laser yang tampak canggih.

"Selamat siang!" sapanya riang. "Saya Tirtayasa, dari Realita Propertindo Sejahtera. Boleh saya masuk sebentar? Saya sedang melakukan audit properti di area ini, memastikan semua elemen struktural memiliki `margin` dan `padding` yang sesuai dengan standar tata ruang kosmik terbaru."

Gunadi, yang masih sedikit pusing karena kekuatan barunya, hanya bisa mengangguk dan mempersilakannya masuk. Pak Tirtayasa segera berkeliling apartemen, mengarahkan meteran lasernya ke berbagai objek. Setiap kali dia menekan tombol, meteran itu mengeluarkan bunyi 'ping!' halus dan menampilkan angka-angka aneh di layarnya: `z-index: 3`, `line-height: 1.5`, `box-sizing: border-box`.

"Hmm, menarik," gumam Pak Tirtayasa saat mengukur sofa Gunadi. "Ada sedikit `overflow` di sini, tapi masih dalam batas toleransi. Dinding Anda, bagus, `position: static;` seperti seharusnya. Tapi rak buku ini..." Dia mengarahkan lasernya ke rak buku. "Wah, `float: left;` tanpa `clear: both;` setelahnya? Ini bisa menyebabkan masalah *layout collapse* pada skala realitas yang lebih besar, Pak!"

Gunadi hanya bisa melongo. "Maaf?"

"Ah, jangan khawatir," kata Pak Tirtayasa sambil menepuk bahu Gunadi. "Ini masalah umum di hunian lama. Saya hanya mencatatnya untuk laporan. Ngomong-ngomong," matanya kini tertuju pada meja kerja Gunadi, tepatnya pada secarik tisu daftar belanja yang tergeletak di sana. "Itu... artefak yang menarik. Boleh saya lihat?"

Sebelum Gunadi bisa menjawab, Pak Tirtayasa sudah mengambil tisu itu dan mengamatinya dengan saksama. Dia mengarahkan meteran lasernya pada tulisan CSS itu. Meteran itu berbunyi 'PING!' lebih keras dari biasanya, layarnya berkedip-kedip menampilkan pesan error: `ERR_INVALID_SELECTOR_TARGET`.

"Aha!" seru Pak Tirtayasa. "Jadi ini dia biang kerok fluktuasi metrik spasial lokal! Interface Beta KPRL yang hilang! Saya sudah mencarinya kemana-mana!"

"Interface... KPRL?" tanya Gunadi bingung.

"Komite Penyesuaian Realitas Lokal," jelas Pak Tirtayasa dengan nada datar, senyum lebarnya lenyap digantikan ekspresi birokrat lelah. "Kami sedang menguji coba sistem baru untuk manajemen lingkungan mikro berbasis *stylesheet*. Lebih efisien daripada sistem lama yang pakai formulir rangkap tujuh dan rapat koordinasi antar dimensi. Tapi sepertinya salah satu *node* uji coba ini... yah... tercampur dengan cucian Anda, mungkin?" Dia menunjuk tisu itu. "Ini seharusnya tidak berada di tangan sipil."

Gunadi menatap tisu itu, lalu ke Pak Tirtayasa, lalu ke telur hijau chartreuse yang masih ada di piring sarapannya yang belum dicuci. Semuanya mulai terasa... masuk akal, dalam cara yang paling tidak masuk akal.

"Jadi... Anda bukan agen real estat?"

"Itu hanya samaran," kata Pak Tirtayasa. "Saya auditor lapangan KPRL. Tugas saya memastikan `compliance` dan mencari anomali seperti ini." Dia mengeluarkan sebuah formulir dari tasnya. Formulir P-47b. "Anda sepertinya sudah cukup banyak 'bermain-main' dengan *stylesheet* ini. Flamingo, telur, tagihan listrik... Anda menyebabkan beberapa *bug* cukup signifikan di *repository* realitas lokal."

Tepat pada saat itu, apartemen Gunadi mulai bergetar hebat. Barang-barang di rak berjatuhan. Dari jendela, Gunadi bisa melihat gedung-gedung di seberang jalan mulai miring perlahan.

"Oh, tidak," gumam Pak Tirtayasa panik. "Anda tidak sengaja menambahkan properti `animation` global, kan?"

Gunadi menelan ludah. Dia memang sempat iseng menambahkan `body { animation: spin 2s linear infinite; transform-origin: center center; }` beberapa menit sebelum Pak Tirtayasa datang, hanya untuk melihat apa yang akan terjadi.

"Mungkin?" jawab Gunadi lemah.

Seluruh kompleks perumahan kini berputar perlahan seperti wahana komidi putar raksasa yang rusak. Orang-orang berlarian keluar rumah sambil berpegangan pada tiang lampu dan pagar, berteriak tentang vertigo dan `transform-origin` yang salah.

## Solusi Selotip Dua Sisi

"Kita harus menghentikannya!" seru Pak Tirtayasa, wajahnya pucat pasi. "Satu-satunya cara adalah mengirimkan laporan *bug critical* melalui formulir P-47b ini! Tapi... saya tidak bawa selotip magenta!"

Gunadi teringat percakapannya dengan Bu Retno. "Selotip dua sisi warna magenta?"

"Ya! Itu protokol keamanan standar! Hanya selotip jenis itu yang bisa melewati *firewall* birokrasi KPRL!"

Saat kekacauan semakin menjadi-jadi, pintu apartemen Gunadi terbuka. Bu Retno berdiri di sana dengan tenang, membawa semprotan air tanaman di satu tangan dan segulung selotip dua sisi berwarna magenta terang di tangan lainnya.

"Sepertinya ada sedikit masalah `rendering` di lingkungan ini," katanya datar. Dia berjalan ke arah daftar belanja tisu dan menyemprotnya dengan air. Tinta pulpen Gunadi dan tinta asli daftar itu luntur, kecuali satu baris di bagian paling bawah, yang tercetak jelas dengan tinta permanen warna magenta:

`/* Dipersembahkan oleh Komite Penyesuaian Realitas Lokal (KPRL) - Uji Coba Beta v0.9. Silakan laporkan bug ke formulir P-47b di kantor kelurahan, bagian 'Keluhan Metafisik Ringan'. Gunakan selotip dua sisi warna magenta untuk menempelkan formulir. */`

"Sudah saya duga," kata Bu Retno sambil menyerahkan selotip itu pada Pak Tirtayasa. "Kalian di KPRL selalu saja terburu-buru melakukan *deployment* tanpa *testing* yang cukup. Dulu waktu saya masih pegang mainframe COBOL untuk sistem irigasi antar-galaksi, tidak pernah ada kejadian seperti ini."

Pak Tirtayasa, yang kini tahu siapa Bu Retno (legenda pensiunan KPRL rupanya), menerima selotip itu dengan hormat bercampur takut. Gunadi, Bu Retno, dan Pak Tirtayasa segera berlari (atau lebih tepatnya, terhuyung-huyung karena putaran kompleks) menuju kantor kelurahan terdekat.

Dengan susah payah, mereka berhasil menempelkan formulir P-47b yang sudah diisi Pak Tirtayasa (dengan keluhan utama: "User tidak sengaja mengaktifkan `infinite spin animation` pada elemen `body`") di papan pengumuman Bagian Keluhan Metafisik Ringan menggunakan selotip magenta sakti itu.

Perlahan, putaran kompleks perumahan melambat, lalu berhenti. Gedung-gedung kembali tegak. Orang-orang berhenti berteriak dan mulai saling pandang dengan bingung. Realitas kembali stabil, meskipun sedikit pusing.

## Epilog: Mode Gelap untuk Matahari Terbenam

Beberapa hari kemudian, Gunadi menerima surat resmi dari KPRL. Isinya permintaan maaf atas "ketidaknyamanan minor akibat `float` yang tidak ter-`clear` dengan baik", ucapan terima kasih atas partisipasinya dalam *beta test* (meskipun tidak disengaja), dan sebuah voucher belanja di warung Bu Retno senilai "harga secangkir kopi yang layak". Mereka juga menawarinya posisi paruh waktu sebagai "Konsultan `Cross-Browser Compatibility` Realitas", yang dengan sopan dia tolak.

Hidup Gunadi kembali normal, atau senormal mungkin setelah mengetahui bahwa realitas diatur oleh CSS yang ditulis dengan buruk. Dia kembali ke pekerjaannya, tetapi sekarang dia selalu memeriksa ulang daftar belanjanya, memastikan tidak ada properti `position: absolute;` atau `z-index` aneh yang menyelinap masuk. Dia juga membelikan Schrödinger mangkuk makanan baru dengan `border-radius: 50%;` yang sempurna, sesuai permintaan non-verbal si kucing.

Namun, kedamaian itu tidak berlangsung lama. Suatu sore, sepulang dari warung Bu Retno (membeli keripik singkong dengan `box-shadow` yang memang luar biasa), dia menemukan secarik memo baru di meja kerjanya. Ditulis tangan dengan tinta magenta di atas kertas formulir P-47b bekas.

"Mas Gunadi Yth, Terima kasih bantuannya tempo hari. Ada permintaan fitur baru dari divisi Tata Surya Lokal: bisakah Anda membantu kami mengimplementasikan `dark mode` untuk matahari terbenam? Anggaran agak terbatas, jadi mungkin bisa pakai *filter* CSS saja? Hormat kami, KPRL (Divisi Estetika Atmosfer)."

Gunadi menatap memo itu lama. Dia menghela napas panjang, memijat pelipisnya. Dia melirik ke luar jendela saat matahari mulai terbenam, warnanya jingga kemerahan biasa. Dia lalu melihat pulpennya. Mungkin sedikit `filter: hue-rotate(180deg);` tidak akan terlalu merepotkan?

---
**Illustration:** "A slightly panicked middle-aged man in a band t-shirt (Gunadi) staring in horror at six bright chartreuse-colored eggs in his refrigerator. Next to the fridge, a fat orange tabby cat (Schrodinger) yawns nonchalantly, seemingly semi-transparent (opacity: 0.7). The kitchen lighting is slightly surreal. Style: Whimsical, absurd, slightly cartoonish realism with vibrant colors."