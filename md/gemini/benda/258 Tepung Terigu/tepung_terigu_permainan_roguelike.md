# Manual Pengadukan Kode Sumber

## Orientasi Tepung dan Piksel

Budi menatap karung tepung terigu seberat lima kilogram di atas mejanya dengan tatapan yang biasanya diperuntukkan bagi laporan bug kritis atau permintaan fitur mendadak dari klien pukul lima sore pada hari Jumat. Di sebelahnya, berdampingan dengan canggung, tergeletak sebuah timbangan digital presisi tinggi yang tampak lebih cocok di laboratorium farmasi daripada di meja seorang pengembang perangkat lunak junior.

"Ini... paket sambutan saya?" tanya Budi kepada Pak Herman, Kepala Divisi Inovasi Adonan (atau setidaknya itulah yang tertera di kartu namanya yang anehnya beraroma vanili samar).

Pak Herman, seorang pria dengan antusiasme berlebihan dan dasi kupu-kupu yang sedikit miring, mengangguk penuh semangat. "Tepat sekali, Budi! Selamat datang di Adonan Digital! Itu adalah perangkat pengembangan inti untuk proyek unggulan kita: 'Labirin Ragi: Kebangkitan Gluten'."

Budi mengerjap. "Maaf, Pak. Saya pikir saya melamar untuk posisi pengembang game roguelike?"

"Benar sekali!" seru Pak Herman, menepuk karung tepung itu seolah-olah itu adalah anak anjing yang berprestasi. "Dan inilah alatnya! Tepung terigu premium Tipe 00, langsung dari penggilingan terbaik di Cilegon. Perhatikan struktur proteinnya, Budi. Kuncinya ada di situ."

Budi mencoba menghubungkan titik-titik di kepalanya, tetapi yang muncul hanyalah gambar peta dungeon yang terbuat dari roti tawar dan bos terakhir berupa croissant raksasa. "Jadi... bagaimana tepung ini berhubungan dengan... kode?"

"Ah, pertanyaan bagus!" Pak Herman mendekat, menurunkan suaranya seolah berbagi rahasia negara. "Kau tahu generator angka acak, Budi? Yang dipakai untuk membuat level, menentukan loot drop, menempatkan monster? Itu semua kuno! Terlalu deterministik! Di Adonan Digital, kami menggunakan sesuatu yang jauh lebih... organik." Dia menepuk karung tepung lagi. "Entropi kuliner! Struktur mikro gluten yang tidak dapat diprediksi dalam suspensi cair—itulah sumber keacakan sejati kami. Tugas pertamamu adalah 'mengkalibrasi' generator level prosedural kita menggunakan batch tepung ini. Timbang 237.5 gram, larutkan dalam 150ml air demineralisasi suhu 28°C, aduk selama tepat 7 menit dengan kecepatan 60 RPM, lalu masukkan hasilnya ke slot input 'Bio-Algoritmik' di server A-01."

Budi hanya bisa mengangguk pelan, otaknya berusaha keras memproses instruksi yang terdengar seperti resep roti sourdough yang terlalu rumit dicampur dengan jargon teknis yang membingungkan. Mungkin ini semacam tes inisiasi yang aneh? Metafora yang sangat dalam tentang proses pengembangan?

## Debugging dengan Ayakan

Hari-hari berikutnya tidak membuat segalanya menjadi lebih jelas. Kantor Adonan Digital adalah tempat di mana logika konvensional tampaknya mengambil cuti panjang dan tidak pernah kembali. Ruang server berdengung dengan suara yang familier, tetapi juga mengeluarkan aroma roti panggang yang konstan. Dispenser air kadang-kadang mengeluarkan cairan yang sedikit keruh, yang menurut Tini dari bagian QA (Quality Assurance), adalah "limbah pendingin bio-organik" dan sebaiknya tidak diminum, meskipun dia sendiri terlihat sesekali mencicipinya dengan ekspresi serius.

Tugas Tini, Budi segera mengetahui, bukanlah menguji bug dalam game, melainkan menguji "profil rasa" dari setiap batch tepung yang digunakan dalam "kompilasi". Dia akan mengambil sejumput tepung, mencicipinya dengan khidmat, lalu menulis catatan seperti, "Batch #734: Nada dasar bersahaja, sedikit asam di akhir, potensi keacakan moderat-tinggi. Direkomendasikan untuk generasi bioma 'Rawa Roti Basi'."

Rekan kerja Budi yang lain, Joko, sang Lead Programmer, adalah seorang pertapa modern yang berkomunikasi terutama melalui komentar kode. Budi pernah mengintip kodenya dan menemukan baris-baris seperti:

```c++
// TODO: Refactor this using sourdough starter for better memory management.
// WARNING: Do not compile after midnight, may cause spontaneous fermentation.
// Add precisely 1 pinch of salt here to stabilize the physics engine flutter.
if (gluten_strength < MIN_THRESHOLD) {
    // Initiate emergency proofing sequence!
    panic("Dough structure collapsed!");
}
```

Budi mencoba melakukan tugasnya. Dia menimbang tepung, mengaduknya sesuai instruksi (menggunakan mixer kecil yang disediakan), dan menuangkannya ke slot di server yang lebih mirip lubang di mesin pembuat roti daripada port data. Anehnya, setelah dia melakukan ini, game "Labirin Ragi" di komputernya memang menghasilkan level baru. Level itu aneh—koridornya tampak berkelok-kelok seperti adonan yang mengembang, dan musuh berbentuk seperti pretzel ganas dan donat bergigi tajam. Itu berfungsi, entah bagaimana.

Suatu sore, Budi menemukan bug aneh: beberapa dinding di level bisa ditembus. Dia melapor ke Joko melalui sistem pesan internal. Balasan Joko datang beberapa jam kemudian: `Coba ayak tepung input batch #736 sebelum dimasukkan. Mungkin ada penggumpalan partikel alfa yang tidak diinginkan. Gunakan ayakan mesh 0.2mm.`

Budi menemukan ayakan tersebut di laci mejanya, di antara kabel USB dan sticky notes. Dengan perasaan absurditas yang semakin dalam, dia mengayak tepung sebelum memasukkannya ke server. Anehnya, bug dinding tembus itu hilang di kompilasi berikutnya.

## Pencerahan di Ruang Pembakaran

Keingintahuan Budi akhirnya memuncak. Suatu malam, dia menyelinap ke area terlarang berlabel "R&D - Ruang Pembakaran". Alih-alih laboratorium canggih, ruangan itu berisi oven industri raksasa dan rak-rak penuh karung tepung dengan label yang semakin aneh: "Terigu Cakra Kembar Edisi Quantum", "Segitiga Biru Antimateri", "Bogasari Varian Lubang Cacing".

Di tengah ruangan, Pak Herman berdiri di depan sebuah diagram alir yang sangat rumit, digambar di papan tulis menggunakan kapur berwarna-warni. Diagram itu menghubungkan konsep seperti "Viskositas Adonan", "Teori String", "Resonansi Ragi", dan "Kesadaran Buatan".

"Budi!" seru Pak Herman, tidak terkejut melihatnya. "Bergabunglah! Aku baru saja mencapai terobosan dalam memahami bagaimana lipatan protein gluten dapat mensimulasikan komputasi kuantum skala rendah!"

Saat itulah Budi menyadari. Ini bukan metafora. Ini bukan tes. Pak Herman *benar-benar* percaya bahwa dia sedang membuat AI super canggih menggunakan tepung terigu, dan game roguelike itu hanyalah cara untuk memvisualisasikan dan menguji proses "pemikiran" adonan tersebut. Tepung itu *adalah* komputernya. Bau roti panggang dari server? Itu bukan kebetulan, itu adalah *output panas* dari proses komputasi bio-termal.

"Jadi... game ini..." Budi memulai.

"Oh, itu?" Pak Herman melambaikan tangannya dengan acuh. "Itu hanya produk sampingan yang menarik. Representasi visual dari proses internal Roti Kesadaran Tertinggi yang sedang kita kembangkan! Tapi potensi sebenarnya, Budi, potensi sebenarnya ada pada pemahaman dasar tentang alam semesta melalui medium yang paling fundamental: karbohidrat kompleks!"

Tepat pada saat itu, Budi menyadari bahwa dia telah salah membawa kantong tepung dari mejanya. Dia baru saja menuangkan 237.5 gram "Segitiga Biru Antimateri" ke dalam server A-01, bukan Tipe 00 biasa.

Di layar monitor terdekat, game "Labirin Ragi" berkedip liar. Level baru muncul—geometrinya mustahil, warnanya berputar-putar, dan di tengahnya ada entitas yang tampak seperti bagel bercahaya yang memancarkan persamaan matematika kompleks.

Pak Herman menatap layar, lalu ke kantong tepung yang salah di tangan Budi, lalu kembali ke layar. Wajahnya pucat pasi. "Oh tidak," bisiknya. "Profil rasa komputasionalnya... semuanya kacau! Ini bisa memundurkan Proyek Roti Kesadaran selama berbulan-bulan!"

Budi mengira dia akan dipecat. Sebaliknya, keesokan harinya, dia mendapat jabatan baru: Kepala Divisi Kontaminasi Silang Tepung Prosedural dan Manajemen Krisis Gluten. Gajinya naik. Dia masih tidak mengerti apa pun, tetapi setidaknya sekarang dia punya jabatan mentereng dan persediaan tepung terigu eksotis yang tak terbatas. Dia mulai curiga bahwa di Adonan Digital, 'karir' adalah konsep yang sama cair dan tidak dapat diprediksi seperti adonan yang difermentasi dengan buruk.

---
**Illustration:** "A bewildered office worker named Budi, wearing a formal shirt and tie, awkwardly pouring flour from a large sack labeled 'Type 00 Quantum Entanglement Blend' into a server rack that has a bread slot instead of a drive bay. Tiny, delicious-looking pixelated monsters are escaping from the server screen behind him. The office has subtle baking elements mixed with typical tech startup clutter. Style should be humorous, slightly chaotic, cartoonish realism."