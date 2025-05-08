# Kode Pakaian Gaya Lembar Mengalir

## Perkara Kaos dan Kekacauan Sintaksis

Barnaby Bumble adalah pria yang percaya pada keteraturan. Bukan keteraturan jenis merapikan laci kaus kaki atau membayar pajak tepat waktu, melainkan keteraturan yang lebih fundamental, jenis yang mengatur bagaimana sebuah kotak biru harus duduk manis di sebelah kotak merah tanpa menyebabkan keruntuhan peradaban digital. Barnaby adalah seorang Pengembang Front-End Senior, sebuah jabatan yang menurut papan namanya menyiratkan penguasaan atas alam semesta visual internet, tetapi dalam praktiknya lebih sering melibatkan perjuangan putus asa melawan properti `z-index` yang membangkang.

Suatu Selasa pagi yang mendung secara metaforis dan literal, Barnaby dipanggil ke Ruang Rapat Strategis Omega-7. Nama ruangan itu sendiri sudah merupakan pelanggaran terhadap selera desain yang baik, tetapi Barnaby sudah mati rasa terhadap hal-hal semacam itu. Di dalam ruangan, duduklah Archibald Piffle, Kepala Departemen Sinergi Inovatif Global (sebuah departemen yang keberadaannya diragukan oleh semua orang kecuali Archibald sendiri), dan Grizelda Grunt, Manajer Proyek Spesial yang antusiasmenya berbanding terbalik dengan pemahamannya tentang teknologi.

"Barnaby, anak baik!" sambut Archibald, senyumnya selebar margin halaman yang tidak diatur. "Kita punya proyek maha penting! Sesuatu yang akan merevolusi... yah, setidaknya lemari pakaian kita."

Grizelda mengangguk penuh semangat. "Kita butuh kaos perusahaan baru, Barnaby! Tapi bukan sembarang kaos. Kaos ini harus *dinamis*. Harus *responsif*. Harus..." Grizelda mencari kata yang tepat, matanya berbinar, "...memiliki *Cascading Style Sheet*!"

Barnaby mengerjap. "Maksud Anda... desain kaosnya? Dicetak di atas kaos?"

"Tepat!" seru Archibald. "Tapi lebih dari itu! Kita ingin prinsip-prinsip CSS yang elegan itu—padding, margin, float, flexbox—tercermin *secara fisik* pada kaosnya! Bayangkan," Archibald melambaikan tangannya dengan dramatis, nyaris mengenai sebuah gelas air mineral yang tampak gugup, "sebuah logo yang selalu berada di tengah secara vertikal dan horizontal, tidak peduli bagaimana pemakainya membungkuk atau meregang! Sebuah *absolute positioning* untuk citra korporat!"

Barnaby mencoba memproses ini. Menerapkan logika bahasa pemrogram yang dirancang untuk mengatur piksel di layar ke selembar kain katun yang bisa melar, kusut, dan terkena noda saus tomat tampak seperti ide yang... ambisius. Atau lebih tepatnya, gila.

"Jadi," kata Barnaby hati-hati, "Anda ingin saya... menulis kode CSS... untuk kaos?"

"Persis!" Grizelda berseri-seri. "Kami sudah menyiapkan tim penjahit dan spesialis sablon. Mereka menunggu *stylesheet* dari Anda."

## Prototipe Pertama dan Perang Padding

Minggu berikutnya adalah kabut kebingungan tipografi dan keputusasaan tekstil. Barnaby mencoba menjelaskan konsep `padding` kepada Pak Bejo, kepala penjahit, seorang pria yang menganggap puncak teknologi jahit adalah mesin obras otomatis.

"Jadi, Pak Bejo," Barnaby memulai, menunjuk sketsa di layar laptopnya, "logo ini (`#logo`) perlu `padding: 20px;` di sekelilingnya."

Pak Bejo mengernyit. "Padding? Maksudmu busa bahu? Kita sudah tidak pakai itu sejak tahun '80-an, Mas."

"Bukan, Pak. Ruang kosong. Jarak antara logo dan tepi... jahitan, mungkin?"

Setelah satu jam diskusi yang melibatkan analogi bantal sofa dan zona larangan parkir, Pak Bejo akhirnya mengangguk, meskipun tampak ragu. Hasilnya adalah sebuah kaos di mana logo perusahaan dikelilingi oleh lapisan busa tipis selebar dua sentimeter yang dijahit dengan canggung.

"Ini *padding*-nya, Mas," kata Pak Bejo bangga. "Empuk."

Archibald Piffle menginspeksi prototipe itu. "Hmm, inovatif! Tapi mungkin `padding`-nya terlalu... tebal? Terasa seperti rompi anti peluru mini. Bagaimana kalau kita coba `margin`?"

Barnaby hampir menangis. Menjelaskan `margin` setelah bencana `padding` terasa seperti mencoba menjelaskan relativitas umum kepada seekor hamster. Prototipe `margin` melibatkan logo yang dicetak pada selembar kain terpisah yang kemudian dijahit ke kaos dengan benang panjang, membiarkannya menggantung dengan jarak tertentu. Hasilnya tampak seperti lencana pramuka yang sedang berusaha kabur.

## Flexbox, Float, dan Filosofi Kain

Upaya menerapkan `display: flex; justify-content: center; align-items: center;` untuk membuat logo selalu di tengah secara ajaib adalah bencana berikutnya. Tim sablon mencoba menggunakan jenis tinta baru yang diklaim "fleksibel secara molekuler". Hasilnya adalah logo yang tampak normal saat kaos diletakkan datar, tetapi berubah menjadi bentuk amorf yang mengerikan ketika dipakai, meregang dan menyusut mengikuti kontur tubuh pemakainya seperti makhluk hidup yang gelisah.

"Ini *responsif*!" seru Grizelda gembira saat melihat seorang model uji coba membungkuk dan logonya berubah menjadi mirip peta Italia yang meleleh.

Percobaan dengan `float: left;` untuk menempatkan logo di samping teks slogan perusahaan ("Sinergi Melalui Inovasi Partisipatif") mengakibatkan kaos di mana teksnya melilit logo dengan cara yang membingungkan, kadang-kadang tumpang tindih secara tak terduga, persis seperti yang sering dilakukan elemen `div` di browser Internet Explorer versi lama.

"Ini... otentik," gumam Barnaby, merasakan déjà vu yang tidak menyenangkan.

## Kebenaran yang Tak Terduga dan Kejayaan Kopi Tumpah

Setelah berminggu-minggu kegagalan yang spektakuler dan menghabiskan anggaran departemen untuk benang, busa, dan tinta eksperimental, Barnaby duduk di mejanya, menatap prototipe kaos ke-73 (yang mencoba menerapkan `border-radius` dengan cara memotong sudut kaos menjadi bulat, membuatnya terlihat seperti serbet raksasa). Di sebelahnya, secangkir kopi yang sudah dingin berdiri dengan angkuh.

Archibald dan Grizelda masuk dengan wajah muram. "Barnaby," Archibald memulai, nadanya datar, "Dewan direksi mulai bertanya tentang... *progres*. Dan biaya."

Saat itulah terjadi. Lengan Barnaby yang lelah menyenggol cangkir kopi. Cairan cokelat itu tumpah, membentuk pola abstrak yang aneh di atas prototipe kaos serbet itu. Ada percikan di sudut kanan atas, garis tipis melengkung ke tengah, dan genangan kecil di dekat keliman bawah.

Grizelda terkesiap. Archibald maju selangkah, matanya membelalak.

"Itu dia!" seru Archibald. "Lihat? Pola itu! Sungguh... *asimetris*! Sungguh... *berani*! Ini menangkap semangat *disruptif* perusahaan kita!"

Grizelda mengangguk cepat. "Dan lihat bagaimana warnanya bergradasi dari cokelat tua ke cokelat muda! Seperti... seperti `linear-gradient` alami!"

Barnaby menatap noda kopi itu. Itu hanyalah noda kopi. Tapi Archibald dan Grizelda melihatnya sebagai puncak desain CSS yang diwujudkan dalam tekstil.

Minggu berikutnya, kaos perusahaan baru diluncurkan. Desainnya adalah reproduksi presisi dari noda kopi Barnaby di atas kaos dengan sudut membulat. Diberi nama resmi "Model Dinamika Fluida v1.0". Para karyawan memakainya dengan campuran kebingungan dan pasrah. Tidak ada yang mengerti CSS, `padding`, `margin`, atau `flexbox`. Tapi mereka tahu noda kopi saat melihatnya.

Barnaby, sementara itu, mendapat bonus kecil dan permintaan untuk "mengkonsultasikan" desain dasi perusahaan berikutnya, mungkin dengan menggunakan prinsip-prinsip JavaScript. Dia memutuskan sudah waktunya memperbarui resume-nya. Mungkin ada pekerjaan di Antartika yang membutuhkan pengembang front-end. Setidaknya penguin tidak akan meminta `hover effect` pada bulu mereka.

---
**Illustration:** "A frantic scene in a chaotic workshop: a confused tailor holds up a t-shirt padded with thick foam around the logo, a project manager beams proudly at a t-shirt where the logo stretches into a bizarre shape on a mannequin, and a stressed web developer (Barnaby) accidentally spills coffee onto another prototype t-shirt, creating an abstract pattern, while his bosses look on with sudden enlightenment. Use a slightly exaggerated, cartoonish style reminiscent of British humor comics."