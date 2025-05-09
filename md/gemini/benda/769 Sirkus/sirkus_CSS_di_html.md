# Kekacauan Piksel di Bawah Tenda Magenta

## Warisan Sintaksis yang Meragukan

Pak Rompal bukanlah orang yang mudah menyerah. Atau mungkin, lebih tepatnya, ia adalah tipe orang yang terlalu keras kepala untuk menyadari kapan ia seharusnya menyerah. Dulunya seorang *frontend developer* dengan ambisi setinggi `max-height: 100vh;`, karirnya di korporasi berakhir prematur setelah insiden yang melibatkan upaya gigihnya menerapkan `border-radius: 50%` pada diagram pai laporan keuangan kuartalan. "Ini tidak efisien secara estetika!" serunya saat itu, tepat sebelum tim keamanan dengan sopan tapi tegas mengantarnya keluar gedung, membawa serta keyboard mekanikal kesayangannya yang tombol *spacebar*-nya sudah aus karena terlalu sering digunakan untuk indentasi.

Kini, Pak Rompal adalah pemilik, direktur, sekaligus kepala *debugger* dari "Kodifikasi Spektakuler", satu-satunya sirkus di dunia—sejauh yang ia tahu, dan ia tidak terlalu peduli untuk memeriksa—yang beroperasi sepenuhnya berdasarkan prinsip-prinsip Cascading Style Sheets. Sebuah ide yang muncul di benaknya suatu malam setelah menenggak tiga cangkir kopi *decaf* (yang ternyata salah label) dan membaca ulang spesifikasi W3C tentang positioning absolut. "Jika CSS bisa mengatur tata letak halaman web yang kompleks," gumamnya pada kucing tetangga yang kebetulan lewat, "mengapa tidak bisa mengatur tata letak kehidupan?" Kucing itu hanya menatapnya dengan pandangan yang menyiratkan keraguan mendalam terhadap sanitasi mentalnya, lalu pergi.

Sirkusnya adalah manifestasi fisik dari obsesinya. Tenda utama bukanlah sekadar kanvas dan tiang; itu adalah sebuah `div` raksasa dengan `id="arenaUtama"`, lengkap dengan `padding` yang cukup untuk menampung penonton dan `border` bergaris putus-putus yang kadang berkedip tanpa alasan jelas (`animation: blink 1s infinite alternate;` yang entah siapa yang menambahkannya). Para penampilnya pun tak kalah unik.

Ada Jingkrak, Si Div Badut. Secara harfiah. Ia adalah sebuah entitas berbentuk kotak fleksibel yang penampilannya ditentukan oleh properti `width`, `height`, dan `background-color` yang ditetapkan Pak Rompal setiap pagi melalui sebuah *remote control* yang tampak mencurigakan mirip *mouse* komputer. Hari ini, Jingkrak berwarna kuning cerah (`#FFFF00`) dengan `border: 2px dashed red;`. Masalah terbesarnya adalah `overflow`. Setiap kali ia mencoba melakukan trik klasik memasukkan selusin balon ke dalam kostumnya, balon-balon itu seringkali menghilang begitu saja, terpotong oleh batas tak terlihat dari `div`-nya. "Pak Rompal! `Overflow`-nya `hidden` lagi!" keluhnya dengan suara yang terdistorsi oleh filter `pitch-shift` yang sepertinya *default*.

Lalu ada Melayang, Si Span Akrobat. Ringan, lincah, dan hampir tidak memiliki massa inheren, ia sempurna untuk peran elemen `span`. Pak Rompal senang sekali mengatur posisinya menggunakan `position: absolute;`. Ini memberinya kebebasan artistik... dan juga sering menyebabkan Melayang tersangkut di langit-langit (`top: -50px;`), terjebak di belakang tiang bendera (`z-index: -1;`), atau, pada suatu kesempatan yang sangat disayangkan, berakhir di dalam saku penonton di baris ketiga (`left: 35vw; top: 80vh;`).

Mengatur semua kekacauan spasial ini adalah tugas Agus 'Flexbox' Kekar, seorang pria berotot dengan kaos ketat bertuliskan `display: flex;`. Tugasnya adalah memastikan semua elemen—dari kandang harimau (`div.kandang.harimau`) hingga kios popcorn (`aside#popcornVendor`)—tertata rapi menggunakan prinsip `flexbox`. Ia sering terlibat perdebatan filosofis sengit dengan Pak Rompal mengenai superioritas `justify-content: space-around;` versus `space-between;` untuk penempatan gajah.

Dan mengawasi jadwal, logistik, dan alokasi ruang adalah Bu Siska 'Grid' Manajer. Meja kerjanya adalah representasi fisik dari `grid-template-areas`, dengan setiap dokumen dan stapler ditempatkan secara presisi dalam `grid-cell`-nya masing-masing. Ia sangat membenci elemen apa pun yang berani keluar dari `grid-column` atau `grid-row` yang telah ditetapkannya. "Elemen mengambang (`float`) adalah warisan masa lalu yang barbar!" sering terdengar teriakannya dari kantornya, sebuah tenda kecil dengan `id="kantorPusatGrid"`.

Aku? Aku hanyalah Kursor. Pengamat tak terlihat, melayang di sekitar sirkus ini, sesekali 'mengklik' sesuatu tanpa sengaja, atau lebih sering, hanya mengamati dan mengomentari pilihan `font-family` pada poster ("Serif? Di abad ke-21? Berani sekali.") atau mengkritik `line-height` pada daftar harga tiket. Pekerjaan yang aneh, tapi setidaknya pemandangannya tidak pernah membosankan. Terutama hari ini.

## Ketika Warna Mengamuk dan Margin Menjadi Musuh

Persiapan untuk pertunjukan malam ini berjalan seperti biasa—artinya, penuh dengan kekacauan kecil yang dianggap normal dalam ekosistem Kodifikasi Spektakuler. Jingkrak sedang berjuang dengan `padding` sepatunya yang baru; entah bagaimana propertinya disetel ke `10em`, membuatnya tampak seperti mengenakan dua perahu karet di kakinya. "Ini tidak proporsional!" serunya, tersandung `margin` karpet merah yang menuju arena.

Melayang, seperti diduga, ditemukan sedang melakukan putaran lambat di dekat puncak tenda utama. "Pak Rompal, saya rasa `transform: rotate(360deg);` saya disetel ke `infinite` lagi!" suaranya terdengar sayup-sayup dari ketinggian. Pak Rompal, yang sedang mencoba men-`debug` mengapa kumisnya sendiri tiba-tiba memiliki `text-shadow: 2px 2px 5px rgba(0,0,0,0.5);`, hanya menggerutu dan berjanji akan 'menginspeksinya' nanti.

Agus 'Flexbox' sedang berkeringat deras, mencoba mengatur barisan lima ekor kuda poni (`ul.kudaPoni > li`) agar `align-items: center;` dan `justify-content: space-evenly;`. Salah satu kuda poni, yang tampaknya memiliki `id="kudaPoniNakal"`, terus-menerus mencoba keluar dari *flow* dengan menerapkan `position: relative; left: 20px;` pada dirinya sendiri.

Semua tampak normal dalam keanehannya, sampai tiba-tiba... *itu* terjadi.

Tanpa peringatan, tanpa suara *deploy* atau notifikasi *commit*, tenda utama (`#arenaUtama`) berubah warna. Dari warna krem yang netral dan membosankan (`background-color: beige;`), menjadi semburat magenta yang menyilaukan dan agresif. `#FF00FF`. Warna yang seharusnya hanya ada dalam mimpi buruk desainer grafis atau pada *placeholder* yang gagal dimuat.

Keheningan melanda sirkus selama beberapa detik, hanya dipecahkan oleh suara *klik* panik dari *mouse* imajiner Pak Rompal. "Tidak! Tidak mungkin! Siapa yang berani menimpa *stylesheet* utama?!" raungnya, matanya melotot ke arah tenda seolah-olah bisa melihat kode sumbernya dengan tatapan laser. "Apakah ada yang menggunakan `!important`? Itu praktik buruk! Sangat tidak semantik!"

Bu Siska 'Grid' keluar dari kantornya, wajahnya lebih kaku dari biasanya. "Pak Rompal! Tenda penjual minuman ringan (`div#minumanSegar`) baru saja melompat dua kolom ke kiri! Ini mengacaukan seluruh `grid-template-areas` saya! Dan warnanya... ya Tuhan, warnanya!"

Kekacauan mulai menyebar. Lampu sorot (`.lampuSorot`) mulai berkedip dengan pola yang tidak beraturan, seolah-olah properti `animation-timing-function` mereka disetel ke `cubic-bezier` yang dibuat oleh orang mabuk. Air mancur di tengah arena (`#airMancurEstetik`) tiba-tiba menyemprotkan air berwarna hijau limau (`#32CD32`), bukan biru laut (`#0077CC`) seperti yang seharusnya.

"Ini sabotase!" teriak Agus 'Flexbox', mengepalkan tinjunya yang besar. "Pasti ulah Sirkus Tradisional sebelah! Mereka iri karena kita menggunakan teknologi layout modern sementara mereka masih terjebak dengan `<table>` untuk segalanya! Primitif!"

Pak Rompal menggeleng. "Tidak, Gus. Ini lebih dalam dari itu. Aku bisa merasakannya di `DOM` jiwaku. Ada sesuatu... atau seseorang... yang sedang bermain-main dengan *cascade*." Ia mulai mondar-mandir, bergumam tentang *specificity*, *inheritance*, dan kemungkinan adanya *rogue inline style* yang disuntikkan entah dari mana.

Aku, sebagai Kursor, melayang mendekati salah satu tiang penyangga tenda utama yang kini berwarna magenta. Aku 'mengarahkan' fokusku padanya, mencoba melakukan 'inspeksi elemen' versiku sendiri. Dan di sana, terukir samar di permukaan tiang yang kini berkilauan aneh, ada sesuatu yang tampak seperti komentar HTML, ditulis dengan gaya yang tergesa-gesa:

`<!-- Hati-hati dengan properti ini. Efeknya melampaui viewport. Tertanda, X -->`

X? Siapa X? Nama itu terasa dingin dan anonim, seperti variabel yang belum diinisialisasi. Sebuah firasat buruk mulai merayap di `padding` kesadaranku. Sesuatu yang lebih dari sekadar *bug* CSS biasa sedang terjadi di Kodifikasi Spektakuler.

## Inspeksi Elemen Menuju Kegilaan

Pak Rompal memutuskan bahwa tindakan drastis diperlukan. "Kita harus melakukan *full-site debug*!" serunya, mengeluarkan sebuah perangkat aneh yang tampak seperti kombinasi *remote control* TV universal dan alat pemindai harga di supermarket. "Aku akan menginspeksi setiap elemen penting di sirkus ini sampai kita menemukan sumber anomali `#FF00FF` ini!"

Maka dimulailah perburuan *bug* paling aneh dalam sejarah sirkus. Pak Rompal, diikuti oleh Agus yang waspada (siap menerapkan `flex-shrink: 0;` jika ada bahaya) dan Bu Siska yang membawa papan klip berisi denah `grid` sirkus, mulai bergerak. Aku, Kursor, melayang di atas mereka, sesekali memberikan komentar yang sama sekali tidak membantu.

"Target pertama: Kandang Singa!" perintah Pak Rompal. Mereka mendekati `div.kandang.harimau` (yang sebenarnya berisi singa, sebuah detail implementasi yang selalu mengganggu Bu Siska). Singa di dalamnya, seekor makhluk megah bernama Leopold, tampak gelisah. Biasanya, Leopold direpresentasikan oleh sebuah elemen `<img src="singa_gagah.jpg" alt="Leopold si Raja Hutan">`. Namun hari ini, sesuatu yang aneh terjadi.

"Lihat!" bisik Pak Rompal, mengarahkan pemindainya. Di tempat gambar singa seharusnya berada, yang muncul malah teks mentah: `Leopold si Raja Hutan`. "Ya Tuhan! Atribut `alt` -nya yang ter-render! Ini... ini masalah aksesibilitas yang menjadi kenyataan!"

"Mungkin `src`-nya rusak atau tidak ditemukan?" saran Agus.
"Tidak mungkin," balas Pak Rompal. "Aku memeriksa *path*-nya kemarin. Ini pasti terkait dengan anomali utama. Seolah-olah... seolah-olah *browser* sirkus ini tiba-tiba memutuskan untuk memprioritaskan konten alternatif."
"Mungkin `font-size` untuk `alt text` disetel terlalu besar?" gumamku, lebih pada diri sendiri. Pak Rompal memberiku tatapan tajam.

Mereka bergerak ke area penonton. Kekacauan baru menunggu. Beberapa kursi (`.kursiPenonton`) tampak kosong, tetapi ketika Pak Rompal mengarahkan pemindainya, ia mengerang. "Mereka tidak kosong! Mereka punya `visibility: hidden;`! Penontonnya ada di sana, tapi tidak terlihat! Bagaimana mereka bisa membeli popcorn?"

"Ini mimpi buruk logistik!" keluh Bu Siska, mencoret-coret denahnya dengan panik. "Bagaimana kita menghitung kapasitas jika penonton bisa menghilang begitu saja?"

"Mungkin ada *class* `.hantu` yang tidak sengaja ditambahkan?" tebak Agus.
"Atau mungkin `opacity: 0;`?" Aku menambahkan. Lagi-lagi tatapan tajam dari Pak Rompal.

Selanjutnya, mereka memeriksa Melayang Si Span Akrobat, yang kini tidak hanya tersangkut di langit-langit tapi juga berputar-putar dengan kecepatan mengkhawatirkan sambil menyusut dan membesar secara acak. Pemindai Pak Rompal berkedip-kedip liar. "Properti `transform`-nya kacau balau! Ada `rotate(1440deg) scale(0.2) skewX(30deg)`! Dan sepertinya nilainya terus berubah! Ini bukan `animation`, ini... ini *runtime styling* yang lepas kendali!"

"Mungkinkah ini ulah JavaScript?" tanya Agus, menyebut kata terlarang itu dengan nada berbisik.
Pak Rompal bergidik. "Jangan sebut bahasa itu di sini, Gus. Terlalu banyak variabel tak terduga. Terlalu banyak *type coercion*. Tidak, ini pasti masih CSS. Mungkin... mungkin ada *pseudo-class* aneh yang aktif? `:random`? `:chaos`?"

Saat itulah Pak Rompal tiba-tiba berhenti, tangannya menutupi wajahnya. "Tunggu... aku ingat sesuatu." Ia merogoh sakunya dan mengeluarkan kunci kecil berkarat. "Kantorku... tombol itu..."

"Tombol apa, Pak?" tanya Bu Siska, alisnya berkerut (`border-bottom: 1px solid black;`).

"Tombol darurat," gumam Pak Rompal. "Aku memasangnya bertahun-tahun lalu saat masih frustrasi dengan *debugging* Internet Explorer 6. Sebuah tombol merah besar, terpasang di bawah meja, berlabel 'RESET SEMESTA CSS'. Tentu saja itu hanya lelucon. Tidak mungkin benda itu benar-benar berfungsi di... di dunia nyata ini, kan?" Ia menatap tombol di tangannya, lalu ke arah kekacauan magenta di sekelilingnya. Keraguan mulai merayap di wajahnya, seperti *gradient* halus dari keyakinan ke keputusasaan.

"Hanya lelucon, Pak?" ulang Agus. "Tapi di dunia ini, lelucon *developer* punya kecenderungan aneh untuk menjadi fitur."

"Itu hanya properti dekoratif!" bantah Pak Rompal, meskipun suaranya kurang yakin. "Tidak ada *event listener* yang terpasang padanya! Setidaknya... aku tidak ingat menambahkannya."

Sementara mereka berdebat tentang potensi tombol reset kosmik, aku, Kursor, memperhatikan sesuatu yang lain. Di dinding tenda penjual minuman ringan (yang masih terjebak di kolom `grid` yang salah), sebuah poster iklan minuman soda terbaru (`div.iklanSoda`) tampak berkedip-kedip. Tapi bukan sekadar berkedip biasa. Itu berkedip setiap kali fokus perhatianku—atau mungkin fokus Pak Rompal?—melintasinya. Seolah-olah... seolah-olah poster itu merespons `:hover`.

`:hover`? Tapi tidak ada *mouse* fisik di sini. Atau... apakah *ada*? Apakah aku, Kursor, secara tidak sengaja memicu efek `:hover` pada skala sirkus? Ide itu begitu absurd, begitu... *frontend*, sehingga hampir masuk akal dalam konteks ini.

Aku mencoba 'mengarahkan' diriku menjauh dari poster itu. Kedipannya berhenti. Aku 'mengarahkan' diriku kembali. Ia berkedip lagi.

Firasat burukku berkembang menjadi kepastian yang mengerikan. Komentar `<!-- Tertanda, X -->` itu... anomali warna... elemen yang bergerak saat diperhatikan... Jangan-jangan...

## Babak Utama: Opera Sabotase Selektor

Pertunjukan harus tetap berjalan. Atau setidaknya, itulah yang tertera dalam *fallback plan* darurat Bu Siska (`@media (max-width: 600px) { #pertunjukan { display: block !important; } }`). Penonton (yang terlihat maupun yang `visibility: hidden`) sudah mulai gelisah. Musik pembuka (`<audio autoplay loop src="musik_sirkus_ceria_tapi_sedikit_salah.mp3">`) mulai mengalun, meskipun temponya terasa sedikit lebih cepat dari biasanya, seolah properti `playbackRate`-nya dinaikkan jadi 1.25.

Pak Rompal, dengan wajah pucat pasi namun bertekad baja (`border: 3px solid determination;`), naik ke tengah arena yang kini bermandikan cahaya magenta yang menusuk mata. "Selamat malam, para pecinta kodifikasi dan keajaiban!" sapanya, suaranya sedikit bergetar. "Malam ini, Kodifikasi Spektakuler akan mempersembahkan... uhm... sebuah pengalaman visual yang... dinamis!"

Penampilan pertama adalah Jingkrak Si Div Badut. Masalah `padding` sepatunya belum teratasi, dan kini ditambah masalah baru: `margin`-nya disetel ke nilai negatif. `-50px` di semua sisi. Hasilnya, setiap kali ia mencoba bergerak, ia secara efektif 'menjorok' ke dalam ruang elemen di sekitarnya. Ia menabrak tiang penyangga (yang mengerang seperti elemen `div` kesakitan), lalu secara tidak sengaja 'masuk' ke barisan penonton pertama, menyebabkan beberapa penonton yang terlihat berteriak kaget sementara yang `visibility: hidden` mungkin hanya merasakan sensasi dingin yang aneh. "Maaf! `Margin`-nya lepas kendali!" teriak Jingkrak dari dalam kerumunan.

Selanjutnya, Melayang Si Span Akrobat. Pak Rompal mencoba memperbaikinya dari jauh dengan *remote control*-nya, tetapi sepertinya ia malah memperburuk keadaan. Properti `position` Melayang tiba-tiba berubah menjadi `fixed`. Dalam konteks *viewport* sirkus, ini berarti ia terpaku pada satu titik relatif terhadap... yah, tidak ada yang tahu persis relatif terhadap apa. Hasilnya, saat tenda sedikit bergoyang karena angin (atau mungkin karena *script* yang berjalan buruk), Melayang melesat keluar melalui celah di atap tenda, menghilang ke langit malam seperti *tooltip* yang salah posisi. Terdengar suara "Whoops!" yang samar dari kejauhan.

Puncaknya adalah parade gajah. Biasanya ini adalah momen keagungan terstruktur, diatur dengan sempurna oleh Agus 'Flexbox'. Tapi malam ini, gajah-gajah (yang secara teknis adalah elemen `<🐘>` custom, sebuah keputusan desain yang masih diperdebatkan standarnya oleh W3C) menolak untuk diatur. Setiap kali Agus mencoba menerapkan `gap: 2em;` di antara mereka, mereka malah merapat atau menjauh secara acak. Salah satu gajah bahkan tiba-tiba menampilkan `border: 5px dotted limegreen;` di sekeliling belalainya.

"Ini tidak mungkin!" seru Agus, frustrasi. "Seolah-olah *specificity* perintahku ditimpa oleh sesuatu yang lebih kuat! Mungkin... mungkin *selector* universal (`*`)?"

Kata-kata Agus memicu sesuatu dalam benak Pak Rompal. *Selector* universal... `:hover` yang aneh... Komentar 'X'... Kekacauan yang terjadi saat elemen *diperhatikan*...

"Kantor Pusat Kode!" teriak Pak Rompal tiba-tiba, matanya membelalak karena sebuah pencerahan yang mengerikan. "Kita harus ke sana! Sekarang!"

Mereka berlari—Pak Rompal, Agus, dan Bu Siska—menerobos kekacauan arena, menuju sebuah tenda kecil tak mencolok di belakang kandang unta (yang ironisnya memiliki `id="camelCaseCorner"`). Di dalamnya, bukan kantor biasa, melainkan sebuah ruangan sempit yang diterangi cahaya redup dari monitor CRT tua yang berdengung. Monitor itu menampilkan apa yang tampak seperti *stylesheet* utama sirkus: `global_styles.css`.

Pak Rompal membungkuk di depan terminal, jemarinya terbang di atas keyboard yang sudah menguning. Ia menggulir turun melewati ratusan baris kode yang mengatur setiap aspek sirkus, dari `font-weight` kumis badut hingga `box-shadow` kandang harimau. Dan di sana, hampir di bagian paling bawah, tersembunyi di antara aturan `@media` dan *vendor prefix*, ia menemukannya.

Sebuah blok kode yang tampak sederhana namun membawa malapetaka:

```css
/* Ditambahkan oleh X - Jangan dihapus! Penting untuk 'interaktivitas'! */
*:hover {
  background-color: #FF00FF !important;
  animation: chaos 0.5s infinite linear;
  transform: rotate(1deg) scale(1.01);
  cursor: wait; /* Sedikit humor teknis */
}

@keyframes chaos {
  0% { filter: hue-rotate(0deg) saturate(100%); }
  50% { filter: hue-rotate(180deg) saturate(200%); }
  100% { filter: hue-rotate(360deg) saturate(100%); }
}
```

"Ya Tuhan..." bisik Pak Rompal. "Ini dia. Sumbernya. Seseorang—si X ini—telah menambahkan aturan `:hover` ke *semua* elemen (`*`)! Setiap kali sesuatu mendapat 'fokus'—mungkin perhatian kita, mungkin Kursor sialan itu!—aturan ini aktif, menimpa semuanya dengan warna magenta, animasi kacau, dan transformasi gila! Dan dia menggunakan `!important`! Monster!"

"Jadi... setiap kali kita melihat sesuatu, kita membuatnya rusak?" tanya Agus, tampak bingung sekaligus ngeri.
"Secara teknis, ya," jawab Pak Rompal. "Ini adalah mimpi buruk *performance* dan estetika sekaligus!"
"Dan `cursor: wait`?" tanya Bu Siska.
"Itu hanya penghinaan," gerutu Pak Rompal.

Si 'X' ini... dalang tak terlihat yang menyuntikkan kekacauan melalui CSS. Seorang *puppet master* yang senjatanya adalah selektor dan properti. Tapi mengapa? Dan bagaimana cara menghentikannya? Menghapus kode itu? Tapi komentar itu bilang 'Penting untuk interaktivitas'. Interaktivitas macam apa yang membutuhkan kekacauan magenta?

Saat itulah mata Pak Rompal tertuju pada tombol merah besar berlabel "RESET SEMESTA CSS" yang masih tergenggam di tangannya. Lelucon *developer* yang mungkin bukan lelucon lagi.

## Solusi Comic Sans dan Akhir yang ambigu::after

"Kita tidak punya pilihan lain," kata Pak Rompal, suaranya berat. Ia mengangkat tombol merah itu. "Kita harus menekan tombol ini."

"Pak! Anda yakin?" seru Agus. "Melakukan reset global seperti ini bisa menyebabkan *layout reflow* besar-besaran! Bisa-bisa seluruh sirkus harus di-render ulang dari awal! Bagaimana jika *cache*-nya tidak valid?"

"Lebih baik daripada sirkus magenta yang berputar tak terkendali!" balas Pak Rompal. "Bu Siska, bagaimana menurut Anda?"

Bu Siska menyesuaikan kacamatanya. "Secara struktural, reset mungkin mengembalikan elemen ke posisi *default* mereka dalam `grid`. Ini bisa memperbaiki masalah kolom tenda minuman. Tapi implikasi pada *styling* lainnya... tidak terduga. Risiko tinggi, potensi hasil tinggi."

"Aku akan menanggung risikonya!" kata Pak Rompal. Dengan tangan gemetar, ia menekan tombol merah besar itu.

*Klik.*

Tidak terjadi apa-apa.

Keheningan yang canggung memenuhi ruangan sempit itu, hanya dipecahkan oleh dengungan monitor CRT dan suara detak jantung Pak Rompal yang terasa seperti `animation: pulse 2s infinite;`.

"Yah," kata Agus datar. "Itu antiklimaks."

Tapi kemudian... perlahan... sesuatu mulai berubah. Warna magenta yang menyilaukan di monitor mulai memudar, kembali ke warna latar belakang editor kode yang normal. Di luar tenda, sorak-sorai samar mulai terdengar.

Mereka bertiga bergegas keluar. Tenda utama tidak lagi magenta, tetapi kembali ke warna krem membosankan. Lampu sorot bersinar stabil. Air mancur menyemprotkan air biru laut. Penonton yang tadinya `visibility: hidden` kini terlihat jelas, berkedip-kedip seolah baru bangun dari tidur singkat. Jingkrak Si Div Badut berdiri tegak, `margin`-nya normal, meskipun sepatunya masih terlalu besar. Melayang Si Span Akrobat mendarat dengan anggun (dan sedikit pusing) di tengah arena. Leopold si Singa kembali menjadi gambar `.jpg` yang gagah, bukan sekadar `alt text`.

"Berhasil!" seru Pak Rompal, air mata kelegaan mengalir di pipinya (tanpa `box-shadow`). "Tombol itu benar-benar berfungsi!"

"Luar biasa," kata Bu Siska, sedikit tersenyum—senyum pertama yang pernah dilihat Agus. "Struktur `grid` kembali stabil."

Agus menepuk punggung Pak Rompal. "Selamat, Pak! Anda menyelamatkan *rendering*!"

Namun, saat kelegaan menyelimuti mereka, aku, Kursor, memperhatikan sesuatu yang aneh. Semua teks di sekitar sirkus—poster-poster, tiket yang berserakan, tanda arah, bahkan tato `display: flex;` di lengan Agus—telah berubah. Semuanya kini tertulis dalam... Comic Sans.

Ya. Comic Sans. Font yang menjadi lelucon universal di kalangan desainer. Reset Semesta CSS rupanya memiliki efek samping yang sangat spesifik dan agak ironis.

Pak Rompal menatap sebuah poster yang mengiklankan "AKSI MENANTANG MAUT!" dalam huruf Comic Sans yang ceria. Wajahnya berubah dari lega menjadi ngeri eksistensial ringan. "Oh, tidak... tidak... *semuanya* tapi ini..."

Sirkus Kodifikasi Spektakuler mungkin telah diselamatkan dari kekacauan magenta, tapi kini ia terjebak dalam purgatorium tipografi yang berbeda. Si X, sang *puppet master*, mungkin telah dikalahkan untuk saat ini, tapi ia meninggalkan jejaknya dengan cara yang paling halus dan paling menyebalkan.

Saat Pak Rompal meratapi nasib tipografis sirkusnya, aku, Kursor, melayang kembali ke Kantor Pusat Kode. Di sudut layar monitor CRT yang kini menampilkan `global_styles.css` versi reset (dan penuh Comic Sans), sebuah baris kode baru tampak muncul perlahan, seolah diketik oleh hantu:

```css
body::after {
  content: "Babak Kedua Segera Dimulai... ;)";
  position: absolute;
  bottom: 10px;
  right: 10px;
  font-family: 'Wingdings'; /* Karena mengapa tidak? */
  color: #FF00FF; /* Aku kembali! */
  opacity: 0.5;
  z-index: 9999;
}
```

Kekacauan mungkin telah di-reset, tapi sepertinya *bug*—atau fitur?—bernama X belum sepenuhnya hilang. Babak kedua mungkin memang akan segera dimulai. Dan kali ini, mungkin melibatkan lebih banyak Wingdings. Aku hanya bisa 'mengamati' dan menunggu. Setidaknya, *kerning* Comic Sans cukup konsisten.

---
**Illustration:** "A chaotic circus scene inside a garishly bright magenta big top tent (`#FF00FF`). A panicked ringmaster (Pak Rompal) stands center stage, holding a giant red button labeled 'RESET CSS'. A bizarre, cube-shaped clown (`div` clown) is halfway phased into the audience seating due to negative margins. A thin, stretchy acrobat (`span` acrobat) is flying uncontrollably towards the roof with a `transform: rotate(1440deg)` effect. A lion's cage shows only the text 'Leopold si Raja Hutan' instead of a lion image. Several audience members are transparent (`visibility: hidden`). A muscular man (Agus 'Flexbox') desperately tries to align a row of elephants (`<🐘>`) that refuse to stay in formation. The overall style is absurd, cartoonish, and slightly nightmarish due to the color and chaos. Text elements in the background (posters) are unexpectedly rendered in Comic Sans font."