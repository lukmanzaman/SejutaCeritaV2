# Insiden Tak Terduga Simpul Pandan Digital

## Prolog Mengenai Keputusasaan dan Secangkir Kopi Dingin

Budi menatap layar monitornya dengan intensitas yang biasanya hanya diperuntukkan bagi orang yang mencoba membaca tanggal kedaluwarsa pada kemasan yogurt diskon di supermarket remang-remang. Masalahnya, yang ini jauh lebih buruk. Ini bukan sekadar yogurt basi; ini adalah *bug* CSS. Lebih spesifik lagi, sebuah `div` terkutuk yang menolak untuk berada di tempat yang seharusnya, melayang seenaknya seperti balon helium yang kehilangan tuannya di taman hiburan yang sudah bangkrut. `z-index: 9999 !important;` telah diketik dengan jari gemetar, namun elemen sialan itu tetap tertindih oleh gambar kucing berformat GIF yang bahkan tidak relevan dengan konten halaman.

"Ini tidak mungkin," gumam Budi, menyeruput kopi paginya yang kini sudah mencapai suhu ruangan dan rasa yang mengingatkan pada air bekas cucian kaos kaki. "Logika CSS tidak seharusnya bekerja seperti ini. Ini menentang hukum alam digital!"

Dia sudah mencoba segalanya. Memvalidasi HTML (bersih). Mengecek *specificity* (sudah benar). Mengutak-atik `position: relative;`, `absolute;`, bahkan `fixed;` dengan harapan putus asa. Tidak ada. Elemen `div` itu, yang seharusnya menjadi tombol "Beli Sekarang Sangat Penting Sekali", malah bersembunyi malu-malu di belakang GIF kucing yang sedang mengejar titik laser merah imajiner. Kliennya, sebuah perusahaan rintisan yang menjual kaus kaki dengan pola konstelasi bintang yang (katanya) akurat secara astronomis, mulai tidak sabar. Tenggat waktu menjulang seperti awan mendung pembawa tagihan kartu kredit.

## Intervensi Tak Terduga dari Masa Lalu Analog

Dalam keputusasaannya, Budi memutuskan untuk melakukan sesuatu yang radikal: berjalan-jalan di sekitar rumahnya. Bukan sekadar mondar-mandir di depan komputer, tapi benar-benar berjalan, menggerakkan kaki, menghirup udara yang tercemar tipis. Langkahnya membawanya ke gudang belakang, tempat barang-barang peninggalan leluhur teronggok dalam keheningan berdebu. Di sanalah matanya tertumbuk pada sebuah gulungan besar yang bersandar di sudut, tampak lelah menunggu kiamat atau tukang loak, mana saja yang datang lebih dulu. Itu adalah sebuah tikar anyaman pandan tua milik Kakek Buyutnya, almarhum Mbah Sastro, seorang pria yang dikenal karena kemampuannya menganyam apa saja, mulai dari keranjang ayam hingga teori konspirasi tentang cuaca.

Iseng, Budi membuka gulungan tikar itu. Polanya rumit, geometris, dan entah bagaimana... menenangkan. Ada simetri yang aneh, perulangan yang logis, hampir seperti... kode? Di ujung tikar, terselip secarik kertas vergeeld yang ditulis tangan dengan pensil tumpul: "Struktur adalah Kunci. Semua Terhubung. Jangan Lupakan Simpul Ganda di Sudut Barat Daya."

"Simpul ganda di sudut barat daya?" Budi bergumam. Itu nasihat yang aneh untuk sebuah tikar. Dia hampir menggulungnya kembali ketika matanya menangkap sesuatu pada pola anyaman itu. Susunan garis vertikal dan horizontal, blok-blok warna alami daun pandan yang berbeda... itu samar-samar mengingatkannya pada struktur DOM pohon HTML yang sedang ia kerjakan. Garis tebal sebagai `div` utama, anyaman lebih rapat sebagai elemen *nested*, dan beberapa simpul yang tampak janggal... seperti `span` yang salah tempat.

Sebuah ide gila, absurd, dan mungkin dipicu oleh kafein murahan mulai terbentuk di benaknya. Bagaimana jika... bagaimana jika pola tikar ini bukan sekadar dekorasi? Bagaimana jika ini adalah representasi fisik dari struktur visual yang harmonis? Bagaimana jika Kakek Buyutnya, tanpa sengaja atau mungkin dengan sengaja (siapa yang tahu isi kepala orang tua yang suka bicara dengan pot tanamannya?), telah menganyam solusi untuk masalah *layout* digital modern?

## Teori Konspirasi Anyaman dan CSS

Budi membawa tikar itu ke ruang kerjanya, membentangkannya di lantai di sebelah mejanya. Dia mulai membandingkan pola tikar dengan kode CSS-nya. Semakin lama dia melihat, semakin banyak "koneksi" yang muncul, meskipun mungkin hanya karena otaknya sudah terlalu lelah. Pola zig-zag di tengah tikar? Mirip dengan `float: left;` yang dia gunakan untuk galeri produk. Area kosong yang aneh di satu sisi? Mungkin representasi dari `margin` yang salah hitung?

Dan kemudian dia melihatnya. Di bagian yang kira-kira setara dengan posisi `div` tombol terkutuknya di layar, ada sebuah simpul anyaman yang tampak... salah. Sedikit longgar, sedikit keluar jalur, seolah-olah Mbah Sastro sedang mengantuk atau terdistraksi oleh cicak yang jatuh saat menganyam bagian itu. Simpul itu, secara visual, tampak "tenggelam" di bawah lapisan anyaman lain di dekatnya. Persis seperti tombolnya yang tenggelam di bawah GIF kucing.

"Tidak mungkin," bisik Budi lagi, kali ini dengan nada takjub bercampur ngeri. Dia berlutut, mengamati simpul longgar itu. Mengikuti instruksi samar di kertas, dia mencari "sudut barat daya" tikar (dengan asumsi bagian atas adalah utara) dan menemukan simpul ganda yang dimaksud. Simpul itu tampak kokoh, terkunci rapat.

Dengan jari ragu-ragu, meniru logika visual tikar, Budi kembali ke editor kodenya. Dia tidak menyentuh `z-index`. Sebaliknya, dia melihat elemen *parent* dari tombol `div` tersebut. Mungkin masalahnya bukan pada kedalaman tumpukan, tapi pada konteks penumpukannya? Dia menambahkan `position: relative;` dan `z-index: 1;` pada elemen *parent* tersebut – sebuah perubahan yang secara teori seharusnya tidak berpengaruh banyak pada elemen anak dengan `z-index` setinggi langit.

Dia menekan F5. Halaman di-refresh.

Tombol "Beli Sekarang Sangat Penting Sekali" kini duduk manis *di atas* GIF kucing, bersinar dengan keangkuhan digital yang baru ditemukan.

Budi ternganga. Dia menatap tikar, lalu ke layar, lalu kembali ke tikar. Kebetulan? Halusinasi akibat kurang tidur? Atau apakah Kakek Buyutnya adalah seorang peramal CSS avant-garde yang menyamarkan pengetahuannya dalam kerajinan tangan tradisional?

Dia teringat kata-kata Mbah Sastro yang sering diulang-ulang semasa hidupnya, biasanya sambil mengunyah sirih, "Semua ini, Le, cuma soal menempatkan helai yang benar di tempat yang benar. Mau itu daun pandan, mau itu nasib, sama saja."

Mungkin, pikir Budi, Mbah Sastro juga akan menambahkan "...atau properti CSS," jika beliau hidup di zaman sekarang. Sejak hari itu, Budi tidak pernah lagi memandang rendah kerajinan anyaman. Bahkan, dia mulai curiga bahwa pola taplak meja rajutan Neneknya mungkin menyimpan kunci untuk memperbaiki *query* database yang lambat. Dunia tiba-tiba terasa jauh lebih terhubung, dan jauh lebih aneh.

---
**Illustration:** "A bewildered web developer wearing glasses, kneeling on the floor and staring intently at an old, intricately woven pandan mat. Lines of CSS code (`z-index: 9999 !important;`, `position: relative;`) are floating ethereally around his head like confused fireflies. In the background, through an open window, a curious old man in a traditional cap peeks in, holding a bundle of pandan leaves. The scene has a slightly surreal, humorous, and overly analytical vibe."