# Stilasi Internal Yang Gagal Total

## Konsultasi Kode Sumber Manusia

Barnaby Klump duduk di kursi plastik yang agak lengket di ruang tunggu dokter, merasakan sensasi aneh yang menjalar di lengan kirinya. Rasanya bukan seperti kesemutan biasa, lebih mirip properti `float: left;` yang diterapkan secara keliru pada elemen `<div>` yang seharusnya tetap `static`. Ini, tentu saja, adalah cara Barnaby memahami sebagian besar fenomena di alam semesta. Sebagai seorang web developer yang hidupnya berkisar pada tag HTML, aturan CSS, dan jeritan frustrasi saat Internet Explorer 6 masih menjadi standar klien, dunia biologis terasa seperti markup yang ditulis dengan buruk.

"Barnaby Klump?" Suara perawat memanggil, nadanya datar seperti halaman web tanpa CSS sama sekali.

Barnaby bangkit, lengannya masih terasa 'mengambang' dengan aneh. Di dalam ruang praktik, Dr. Amelia Quibble menyambutnya dengan senyum profesional yang tampak sedikit dipaksakan, seolah browsernya sedang berjuang merender ekspresi wajah yang kompleks.

"Jadi, Tuan Klump," Dr. Quibble memulai sambil membuka rekam medis digital Barnaby, "Apa yang bisa saya bantu hari ini?"

"Dok," kata Barnaby, bersandar ke depan dengan cemas. "Saya pikir ada *bug* serius dalam *rendering* fisik saya."

Dr. Quibble mengangkat alis. "Bug rendering?"

"Ya. Sejak saya mulai minum Optimor Forte itu," Barnaby menunjuk resep di layar Dr. Quibble, "elemen-elemen tubuh saya mulai tidak beres. Lengan kiri saya ini, misalnya, rasanya punya `z-index` yang salah. Kadang terasa di depan dada saya, padahal jelas-jelas ada di samping."

Dr. Quibble mengerjap. "Z-index?"

"Indeks tumpukan, Dok. Urutan elemen di layar," jelas Barnaby sabar, seolah berbicara pada klien yang meminta tombol 'buat hujan uang'. "Dan itu belum semuanya. Kemarin, kulit di punggung tangan saya tiba-tiba memiliki `border: 2px dashed red;`. Tidak sakit, tapi jelas-jelas ada garis putus-putus merah."

Dr. Quibble mencondongkan tubuhnya, memeriksa punggung tangan Barnaby yang sekarang tampak normal. "Garis putus-putus merah?"

"Hilang setelah saya coba menerapkan `border: none !important;`," gumam Barnaby, "Maksud saya, setelah saya mengoleskan krim hidrokortison. Tapi intinya, Dok, *layout* saya kacau."

## Investigasi Gaya dan Struktur

Dr. Quibble, seorang profesional medis yang telah melihat banyak hal aneh (termasuk pasien yang yakin telinganya adalah stasiun radio AM), memutuskan untuk mengikuti alur pemikiran pasiennya. Mungkin ini semacam metafora.

"Baiklah, Tuan Klump. Mari kita anggap tubuh Anda sebagai... halaman web," katanya hati-hati. "Gejala spesifik apa lagi yang Anda alami? Selain 'elemen mengambang' dan 'border putus-putus'?"

"Oh, banyak," sahut Barnaby lega karena merasa dipahami. "Kadang-kadang, persepsi kedalaman saya kacau, seolah ada yang bermain dengan properti `perspective` di CSS. Lalu ada sensasi aneh di perut saya setelah makan, seperti `padding` internal saya tidak diatur dengan benar, semuanya terasa terlalu sesak di satu sisi."

"Mual?" tanya Dr. Quibble.

"Bukan, lebih ke... *layout shift*," koreksi Barnaby. "Dan jangan mulai bicara soal warna. Kemarin pagi, pantulan saya di cermin tampak memiliki `filter: sepia(80%);` selama beberapa menit."

Dr. Quibble menghela napas pelan. "Tuan Klump, Optimor Forte adalah obat untuk mengatasi kecemasan ringan. Efek samping yang tercatat biasanya mengantuk, mulut kering, atau pusing. Bukan... properti CSS."

"Tapi itulah yang saya rasakan!" protes Barnaby. "Mungkin ini bukan efek samping obatnya, tapi bagaimana obat itu *berinteraksi* dengan *platform* saya?"

"Platform Anda?"

"Tubuh saya, Dok! Mungkin ada *konflik stylesheet* antara Optimor Forte dan *default browser style*... maksud saya, biologi dasar saya?"

Dr. Quibble melakukan pemeriksaan fisik standar. Tekanan darah normal. Suhu normal. Tidak ada tanda-tanda ruam *dashed red*. Lengan kiri Barnaby tampak kokoh di tempatnya, tidak mengambang sama sekali. Semuanya tampak seperti halaman HTML dasar tanpa gaya yang aneh.

"Secara fisik, Anda tampak baik-baik saja, Tuan Klump," kata Dr. Quibble. "Mungkin ini hanya manifestasi kecemasan Anda?"

"Tidak mungkin!" sergah Barnaby. "Kecemasan saya biasanya terasa seperti *infinite loading spinner*, bukan *layout grid* yang rusak!"

## Menemukan Kesalahan dalam Kode Kapsul

Frustrasi, Barnaby pulang ke apartemennya yang dipenuhi tumpukan buku pemrograman dan mug kopi kosong. Dia memutuskan untuk melakukan apa yang selalu dia lakukan ketika menghadapi masalah kode yang membingungkan: dia akan memeriksa *source code*. Dalam hal ini, berarti meneliti Optimor Forte dan pembuatnya, PharmaCorp Solutions Inc. – nama yang sangat generik hingga terasa seperti *placeholder*.

Dia membuka situs web PharmaCorp. Desainnya bersih, korporat, dan membosankan, penuh dengan jargon pemasaran tentang "solusi sinergis" dan "paradigma kesehatan proaktif". Namun, satu bagian menarik perhatiannya di halaman produk Optimor Forte, di bawah bagian "Teknologi Pengiriman Lanjutan".

Tertulis: *"Optimor Forte menggunakan teknologi enkapsulasi Kapsul™ Bio-Render™ generasi terbaru kami. Matriks bio-polimer canggih ini dirancang untuk memastikan pelepasan bahan aktif yang optimal dengan melakukan 'rendering adaptif' di lingkungan mikro saluran pencernaan. Struktur kapsul secara dinamis menyesuaikan permeabilitasnya berdasarkan pH lokal, memastikan bioavailabilitas maksimum tanpa mengorbankan integritas struktural."*

Barnaby membacanya ulang. *Rendering adaptif? Struktur kapsul menyesuaikan?* Biasanya dia akan mengabaikan ini sebagai omong kosong marketing, seperti ketika klien meminta "website yang *pop*". Tapi sekarang...

Sebuah gagasan absurd, namun sangat cocok dengan pengalamannya, mulai terbentuk. Bagaimana jika masalahnya bukan pada *obat* di dalam kapsul, tetapi pada *kapsul* itu sendiri? Bagaimana jika Kapsul™ Bio-Render™ ini, dalam upayanya melakukan "rendering adaptif", secara harfiah mencoba menerapkan semacam... *gaya* pada lingkungan internalnya? Dan bagaimana jika tubuh Barnaby, sebagai "browser" biologis, menginterpretasikan instruksi gaya ini dengan cara yang paling literal dan kacau?

Bagaimana jika kapsul itu sendiri adalah semacam *stylesheet* yang buruk?

Lengan kirinya yang terasa `float: left;`? Mungkin kapsul itu mencoba mengatur posisi isinya di perutnya, dan sinyalnya entah bagaimana merambat ke sistem saraf perifer. `border: 2px dashed red;`? Mungkin reaksi lokal kulit terhadap upaya kapsul untuk "memvisualisasikan batas"-nya. `filter: sepia(80%);`? Entah bagaimana kapsul itu mengganggu pemrosesan visualnya.

Itu adalah teori yang gila, tidak ilmiah, dan benar-benar tidak masuk akal. Tapi itu satu-satunya penjelasan yang terasa *pas* dengan sensasi `div` melayang dan `padding` yang salah.

## Resolusi Tanpa Pembaruan Patch

Barnaby berhenti minum Optimor Forte hari itu juga. Ajaibnya (atau mungkin, logisnya, dalam kerangka berpikir Barnaby), dalam dua hari, semua gejala "CSS" aneh itu lenyap. Lengan kirinya kembali `static`. Tidak ada lagi `border` tak terduga. Pantulannya di cermin kembali ke `filter: none;`. *Layout* tubuhnya kembali normal.

Pada kunjungan berikutnya, dia mencoba menjelaskan teorinya tentang kapsul Bio-Render™ kepada Dr. Quibble. Sang dokter mendengarkan dengan sabar, membuat beberapa catatan yang tampak samar-samar seperti coretan `<!-- Komentar: Pasien memiliki teori menarik tentang CSS internal. Pantau terus. -->`, dan menyarankan agar Barnaby mencoba teknik relaksasi atau mungkin yoga.

Barnaby meninggalkan klinik, merasa sedikit menang tapi juga sedikit terisolasi. Dia telah men-debug masalahnya, tetapi tidak ada yang benar-benar mengerti solusinya. Dunia terus berputar, tidak menyadari betapa berbahayanya kapsul obat dengan ambisi *styling* yang berlebihan. Setidaknya, pikir Barnaby sambil berjalan pulang, *margin* antara dia dan tiang lampu di depannya tampak sudah benar sekarang.

---
**Illustration:** "A man sitting on a doctor's examination table, looking confused, while pointing at his arm which has faint, red, dashed lines forming a border around it. The doctor, looking equally perplexed, is holding a giant, translucent pill capsule labeled 'Bio-Render™ CSS Inside'. The background is a sterile doctor's office, but with subtle website elements like scrollbars on the walls and a cursor arrow hovering near the man's head."