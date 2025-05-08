# Sebuah Penyesuaian Gaya Hidup yang Memusingkan

## Kedatangan yang Kurang Mulus di Kota Berwarna Aneh

Budi Perkedel menyeret kopernya yang berwarna oranye menyolok—atau setidaknya, ia *yakin* warnanya oranye ketika ia membelinya. Sekarang, di bawah cahaya neon yang berkedip-kedip aneh di stasiun kereta Farmakopolis, koper itu tampak lebih seperti perpaduan antara ungu terong dan hijau lumut yang sedang berdebat sengit. "Selamat Datang di Farmakopolis: Kota dengan Resep Tepat untuk Hidup Anda!" begitu bunyi spanduk digital di atas pintu keluar, dengan huruf-huruf yang sesekali berganti *font* dari Times New Roman ke Comic Sans, seolah sedang mengalami krisis identitas tipografis.

Budi, seorang *web developer* yang baru saja menerima tawaran pekerjaan yang terdengar terlalu bagus untuk menjadi kenyataan sebagai "Stylist Urban Struktural," merasa sedikit pusing. Bukan karena perjalanan kereta yang panjang, tetapi karena prospek pekerjaan yang deskripsinya melibatkan "optimalisasi estetika infrastruktur melalui implementasi kode presisi." Kedengarannya seperti pekerjaan impian bagi seseorang yang menghabiskan sebagian besar hidupnya berdebat tentang pentingnya `padding` versus `margin`, tetapi ada sesuatu yang... aneh.

Kota itu sendiri adalah pemandangan yang luar biasa. Bangunan-bangunan tampak seperti didesain oleh komite yang terdiri dari arsitek surealis, perancang busana avant-garde, dan seseorang yang baru saja menemukan filter gradien di Photoshop. Sebuah gedung perkantoran di kejauhan tampak memiliki `border-radius` yang tidak konsisten, membuatnya sedikit melengkung di satu sisi seperti keju yang mulai meleleh. Lampu jalan memancarkan cahaya dalam spektrum warna heksadesimal yang tampaknya dipilih secara acak. Bahkan trotoar tempat Budi berdiri tampak memiliki `box-shadow` yang terlalu dramatis, membuatnya terlihat melayang beberapa sentimeter di atas tanah.

"Permisi," Budi bertanya pada seorang pria tua yang sedang menyiram tanaman kaktus berwarna biru elektrik di pot yang tampak seperti terbuat dari `<div>` kosong. "Apakah Anda tahu di mana letak Kantor Penyesuaian Visual Kota?"

Pria tua itu menoleh, matanya sedikit berkedip dengan efek `blink` yang halus. "Ah, Kantor Penyesuaian? Tentu saja. Lurus saja sampai Anda menemukan Gedung Fraktal, lalu belok kiri di Persimpangan Gradien Pelangi. Anda tidak akan tersesat. Kecuali jika properti `visibility`-nya sedang diatur ke `hidden` hari ini, tentu saja. Terjadi kadang-kadang."

Budi mengerjap. "Properti... *visibility*?"

"Ya, ya," kata pria itu acuh tak acuh, kembali menyirami kaktusnya. "Kadang-kadang bagian kota menghilang sebentar. Masalah *caching*, kurasa. Jangan khawatir, biasanya kembali lagi setelah *refresh* paksa." Dia menunjuk ke sebuah tombol merah besar di tiang lampu terdekat dengan label "Ctrl+R".

## Tugas Pertama: Memperbaiki Warna atau Membuatnya Lebih Buruk?

Kantor Penyesuaian Visual Kota ternyata berada di sebuah bangunan yang seluruh fasadnya dilapisi layar LED raksasa yang menampilkan kode CSS yang terus berubah. Di dalamnya, suasananya mirip perpaduan antara laboratorium steril dan studio desain grafis yang kacau. Atasan Budi, seorang wanita bernama Ibu Serifina Bold (nama yang tampaknya dipilih secara profesional), menyambutnya dengan jabat tangan yang terasa agak terlalu `fixed`.

"Selamat datang, Budi," katanya, suaranya memiliki resonansi aneh, seolah-olah melewati filter `low-pass`. "Tugas pertamamu sederhana. Alun-alun kota. Warnanya saat ini `#BADA55` (hijau pucat yang agak menyedihkan). Walikota ingin sesuatu yang lebih... ceria. Bagaimana kalau `#FF69B4` (Hot Pink)?"

Budi, yang terbiasa bekerja dengan *hex code* di layar monitor, merasa sedikit aneh harus menerapkannya pada alun-alun sungguhan. Dia duduk di depan konsol raksasa yang tampak seperti versi berlebihan dari *developer tools* di browser. Dia menemukan *selector* untuk `#alun-alun-utama` dan dengan hati-hati mengetik: `background-color: #FF69B4;`

Di layar besar yang menampilkan pemandangan langsung alun-alun, rumput dan bangku taman langsung berubah menjadi warna merah muda yang menyilaukan. Terlalu menyilaukan. Beberapa warga yang sedang piknik tampak terkejut, roti lapis mereka tiba-tiba terlihat sangat tidak serasi dengan lingkungan baru.

"Hmm," gumam Ibu Serifina. "Mungkin terlalu... mencolok. Coba tambahkan sedikit transisi?"

Budi menambahkan: `transition: background-color 0.5s ease-in-out;`

Sekarang, setiap kali ada perubahan pencahayaan matahari (atau *glitch* acak pada sistem pencahayaan kota), alun-alun berkedip antara hijau pucat dan merah muda menyala dengan transisi yang mulus namun memuakkan.

"Lebih baik," kata Ibu Serifina, meskipun Budi melihat sedikit kedutan di sudut matanya. "Pekerjaan bagus untuk hari pertama. Besok kita akan mencoba memperbaiki `z-index` Jembatan Melayang. Terkadang ia tenggelam di bawah sungai."

## Kode Aneh dan Obat Misterius

Hari-hari berikutnya dipenuhi dengan tugas-tugas aneh. Budi diminta menyesuaikan `opacity` beberapa bangunan bersejarah ("Agar terlihat lebih berhantu," jelas Ibu Serifina), menambahkan `text-shadow` pada awan ("Untuk efek dramatis saat matahari terbenam"), dan mencoba men-debug kenapa air mancur di taman kadang-kadang menyemprotkan karakter ASCII alih-alih air.

Semakin dalam Budi menyelami kode CSS kota, semakin banyak keanehan yang ia temukan. Ada blok kode besar yang diberi komentar: `/* WARISAN DARI Dr. ANEH. JANGAN DIUBAH. EFEK SAMPING VISUAL TIDAK TERDUGA. */` Ada juga *stylesheet* terpisah bernama `obat-penyesuai.css` yang isinya tampak seperti omong kosong acak, tetapi entah bagaimana memengaruhi `rendering` seluruh kota.

Dia mulai bertanya-tanya. Apakah ini benar-benar teknologi? Atau sesuatu yang lain? Dia ingat pria tua di stasiun dan tombol "Ctrl+R". Dia ingat bagaimana warga kota tampak menerima *glitch* visual sebagai bagian normal dari kehidupan. Dia juga memperhatikan bahwa semua orang di Farmakopolis secara teratur mengonsumsi pil kecil berwarna pelangi yang disebut "Pil Harmoni Visual," yang diresepkan oleh dokter untuk "menjaga keselarasan persepsi." Budi sendiri diberi satu kotak saat pertama kali tiba, tapi dia lupa meminumnya karena terlalu sibuk mencoba mencari tahu kenapa `margin` trotoar tidak mau rata.

Suatu malam, saat mencoba memperbaiki *bug* yang membuat semua kucing di kota tampak memiliki properti `display: inline-block;` (membuat mereka bergerak kaku seperti karakter game lama), Budi tidak sengaja menghapus baris penting dalam `obat-penyesuai.css`.

Tiba-tiba, monitornya berkedip. Tampilan langsung kota di layar berubah drastis. Warna-warna cerah memudar menjadi abu-abu kusam. Bangunan-bangunan kehilangan efek `border-radius` dan `box-shadow` mereka, tampak kotak dan membosankan. Gradien pelangi di persimpangan jalan menghilang, digantikan aspal biasa. Kota itu tampak... normal. Mengerikan sekali.

Di layar, warga kota tampak panik. Mereka berlarian, menunjuk ke bangunan-bangunan yang sekarang terlihat biasa saja, berteriak tentang "dunia yang kehilangan gayanya."

## Kebenaran yang Tidak Bergaya

Ibu Serifina menyerbu masuk ke ruangan Budi, wajahnya tidak lagi `fixed` tapi panik sungguhan. "Apa yang kau lakukan, Budi?! Kau mengacaukan `stylesheet` utama!"

"Saya hanya menghapus satu baris komentar yang tidak berguna di `obat-penyesuai.css`!" bela Budi.

Mata Ibu Serifina melebar. "Itu bukan komentar! Itu... itu *core directive* untuk Pil Harmoni Visual! Obat itu tidak menyembuhkan apa pun, Budi. Itu adalah *filter* persepsi kolektif! Kode CSS yang kita tulis tidak mengubah kota, itu mengubah *bagaimana* warga *melihat* kota! Kau baru saja... menonaktifkan *filter*!"

Semuanya masuk akal sekarang. Kota obat. CSS di html. Itu bukan metafora. Itu literal, dalam cara yang paling absurd. Farmakopolis bukanlah kota yang diatur oleh kode, tetapi kota yang warganya hidup dalam halusinasi visual kolektif yang diatur oleh kode, dipicu oleh obat. Pekerjaan Budi bukanlah mendesain kota, tetapi mendesain ilusi massal. `/* WARISAN DARI Dr. ANEH... */`—Dr. Aneh pastilah pencipta sistem gila ini.

"Kita harus mengembalikannya!" seru Ibu Serifina. "Orang-orang tidak siap melihat... kenyataan yang membosankan!"

Budi menatap kode di layarnya. Dia bisa dengan mudah mengembalikan baris itu. Mengembalikan ilusi warna-warni, `border-radius` yang tidak konsisten, dan `z-index` yang kacau. Atau... dia bisa membiarkannya. Membiarkan warga Farmakopolis menghadapi kenyataan arsitektur mereka yang ternyata biasa-biasa saja.

Dia memandang ke luar jendela virtualnya. Kekacauan masih berlangsung. Seorang wanita menangis karena pot bunganya tidak lagi memiliki efek `glow`. Seorang pria mencoba menekan tombol "Ctrl+R" berulang kali dengan sia-sia.

Budi tersenyum kecil. Dia punya ide yang lebih baik. Dia mulai mengetik dengan cepat, menambahkan *stylesheet* baru: `kekacauan-artistik.css`.

Dia menambahkan aturan seperti:
`body { animation: color-shift 10s infinite alternate; }`
`building { transform: skew(1deg, -1deg) rotate(0.5deg); transition: transform 2s ease-in-out; }`
`*.everything { font-family: "Wingdings", cursive !important; }`

Di layar, kota berubah lagi. Sekarang tidak hanya normal atau berwarna palsu, tapi menjadi kanvas kekacauan visual yang disengaja. Bangunan sedikit miring, warna bergeser perlahan, dan semua teks (termasuk spanduk selamat datang) berubah menjadi simbol Wingdings yang tidak dapat dipahami. Anehnya, kepanikan warga mereda, digantikan oleh kebingungan artistik.

"Apa... apa ini?" tanya Ibu Serifina, terpana.

"Upgrade," kata Budi. "Versi 2.0. Farmakopolis: Kota dengan Resep yang Sengaja Tidak Jelas untuk Hidup Anda." Dia menutup laptopnya. Mungkin sudah waktunya mencari pekerjaan baru. Mungkin di tempat yang `color palette`-nya sedikit lebih bisa diprediksi.

---
**Illustration:** "A bewildered web developer wearing glasses, sitting in front of a giant, overly complex computer console with blinking lights and chaotic CSS code displayed. Outside the virtual window, a city scene is glitching wildly: buildings are slightly skewed and flickering between neon pink and dull grey, a cat is stuck mid-air with an 'inline-block' label floating above it, and text on signs has turned into incomprehensible Wingdings symbols. A nearby button labeled 'Ctrl+R' is smoking slightly. The overall mood is brightly coloured, absurd, and technologically chaotic."