# Kode Gaya Kostum Karnaval

## Ketika Algoritma Bertemu Benang Jahit

Budi Perkasa menganggap dirinya sebagai seniman kostum yang cukup cakap. Selama berbulan-bulan, ia telah menghabiskan waktu di garasinya yang sempit, berjuang melawan busa EVA, lem tembak yang tampaknya memiliki dendam pribadi terhadap jari-jarinya, dan cat semprot yang aromanya akan membuat bunga plastik layu. Hasilnya adalah replika zirah Ksatria Angkasa Zeta-7 yang begitu megah, begitu berkilauan, hingga tetangganya mengira ia sedang membangun satelit ilegal.

Hari ini adalah hari besar: Kejuaraan Kostum Kreatif Komunitas (KKKK) Tahunan ke-3. Brosurnya menjanjikan "paradigma baru dalam ekspresi kostumik" dan "penjurian berbasis struktur fundamental". Budi, yang lebih familier dengan struktur tulang belakang naga daripada struktur fundamental apa pun, hanya mengangkat bahu. Kedengarannya seperti omong kosong pemasaran biasa untuk menarik lebih banyak peserta yang bersedia membayar biaya pendaftaran yang agak keterlaluan.

Tempat acara adalah sebuah gedung serbaguna yang interiornya didekorasi dengan gaya yang hanya bisa digambarkan sebagai "gudang bertemu disko tahun 80-an yang sedang mengalami krisis identitas". Udara dipenuhi aroma campuran antara hairspray, cat akrilik, dan keputusasaan ringan. Para peserta lain berkeliaran, beberapa tampak gugup, yang lain memancarkan aura kepercayaan diri yang biasanya hanya dimiliki oleh orang yang baru saja memenangkan lotre atau berhasil merakit perabot IKEA tanpa sisa baut.

Budi menyeret zirahnya yang berat ke area persiapan. Di sebelahnya, seorang wanita dengan rambut ungu terang sedang menempelkan label-label kecil bertuliskan aneh pada kostumnya yang tampak seperti terbuat dari kantong sampah dan selotip. Label-label itu bertuliskan hal-hal seperti `<div class="outer-layer">`, `<span id="sparkle-element">`, dan bahkan `<!-- TODO: Fix alignment issue -->`.

"Persiapan matang, ya?" sapa Budi, mencoba bersikap ramah.

Wanita itu mendongak, matanya menyipit di balik kacamata tebal. "Ini bukan persiapan," katanya dengan nada datar. "Ini adalah deklarasi struktur semantik. Sangat penting untuk validasi."

Budi mengernyit. "Validasi?"

"Tentu saja. Bagaimana juri bisa mengapresiasi `padding` dan `margin` jika elemennya tidak didefinisikan dengan benar? Anda sudah mendeklarasikan `DOCTYPE` kostum Anda, kan?"

Budi hanya bisa menganga. `DOCTYPE`? Satu-satunya dokumen yang ia pedulikan adalah manual perakitan zirahnya, yang sebagian besar ia abaikan.

## Perdebatan Sengit Seputar Padding dan Posisi Absolut

Panggilan pertama menggema. Budi, dengan susah payah mengenakan zirahnya (yang ternyata lebih mudah dirancang daripada dipakai), melangkah maju menuju panggung kecil tempat tiga juri duduk di belakang meja panjang. Juri tengah, seorang wanita bernama Agnes Struktur yang mengenakan setelan abu-abu kaku dan kacamata yang membuatnya tampak bisa melihat atom, menatap Budi tanpa ekspresi.

"Peserta nomor tujuh, Budi Perkasa," Agnes mengumumkan ke mikrofon. Suaranya setajam ujung jangka. "Deskripsikan arsitektur elemen kostum Anda."

Budi mengerjap. "Eh... ini Zirah Ksatria Angkasa Zeta-7. Terbuat dari busa EVA, PVC untuk detail, dan sekitar dua galon lem. Pengecatannya multi-layer untuk efek metalik realistis."

Agnes mencatat sesuatu di tabletnya. "Saya tidak bertanya tentang material fisik, Peserta Tujuh. Saya bertanya tentang struktur *logis*. Apakah helm ini `position: fixed` atau `sticky` relatif terhadap `body` utama?"

"Helmnya... menempel di kepala saya?" jawab Budi, merasa semakin tidak yakin apakah ini kompetisi kostum atau ujian masuk jurusan ilmu komputer yang sangat aneh.

Juri di sebelah kiri Agnes, seorang pria kurus dengan kumis melintang yang tampak selalu khawatir, menyela. "Dan bagaimana dengan `box-model`-nya? Saya lihat ada `padding` yang cukup signifikan di area dada. Apakah itu disengaja untuk estetika atau bagian dari `layout flow`?"

"Padding?" Budi menepuk pelindung dadanya. "Oh, ini? Saya tambahkan busa ekstra di dalam agar lebih nyaman dan tidak menusuk tulang rusuk saya."

Agnes mendesah pelan, suara yang menyiratkan kekecewaan mendalam terhadap kondisi pendidikan modern. "Peserta Tujuh, `padding` adalah ruang *di dalam* batas elemen. Busa tambahan Anda itu lebih mirip `margin` eksternal, atau mungkin sebuah elemen `nested` yang tidak dideklarasikan dengan benar. Ini sangat membingungkan secara struktural."

Sebelum Budi sempat memprotes bahwa satu-satunya hal yang membingungkan adalah percakapan ini, wanita berambut ungu dari area persiapan melangkah ke panggung. Kostum kantong sampahnya tampak lebih menyedihkan di bawah lampu panggung.

"Nama saya Sandra Inline," katanya percaya diri. "Kostum saya, 'Entitas Urban Malam Hari', menggunakan pendekatan `atomic design`. Setiap bagian adalah komponen `reusable`. Lihat selotip ini?" Ia menunjuk sepotong selotip perak yang menahan kantong sampah di bahunya. "Ini bukan sekadar selotip. Ini adalah `span` dengan `style='position: absolute; top: 10px; left: 5px; background-color: #C0C0C0;'`."

Para juri mengangguk-angguk setuju. "Penggunaan `inline styles` yang berani," gumam juri ketiga, seorang wanita yang tampak tertidur tetapi ternyata hanya sedang merenungkan `specificity` CSS. "Meskipun mungkin sedikit mengorbankan `maintainability`."

"Justru itu intinya!" seru Sandra. "Ini adalah komentar tentang efemeralitas gaya urban!"

Budi menatap zirahnya, lalu ke kostum kantong sampah Sandra. Sesuatu dalam otaknya berputar pelan, mencoba memahami logika yang tampaknya berjalan miring di ruangan ini. Apakah mereka benar-benar menilai kostum berdasarkan... kode HTML dan CSS?

## Inspirasi dari Kelas yang Gagal

Saat peserta lain menampilkan kostum mereka—ada yang didiskualifikasi karena "terlalu banyak `!important` overrides", yang lain dipuji karena "penggunaan `flexbox` yang elegan untuk artikulasi sendi"—Budi merasakan keputusasaan merayap. Semua kerja kerasnya, detail yang rumit, pengecatan yang teliti... semua tampak sia-sia di hadapan jargon aneh ini.

Tiba-tiba, sebuah ingatan samar muncul. Sebuah kursus online tentang desain web yang pernah ia ikuti selama tiga hari sebelum menyerah karena lebih tertarik pada cara membuat pedang laser dari lampu neon bekas. Ada istilah-istilah... `div`, `span`, `color`, `border`...

Ketika gilirannya hampir selesai, Budi mengambil napas dalam-dalam. Ini konyol, tapi ia harus mencoba.

"Tunggu!" serunya, suaranya sedikit teredam oleh helm. "Anda salah paham! Zirah ini... ini sepenuhnya semantik!"

Agnes mengangkat alis. "Jelaskan."

"Pelindung dada ini," kata Budi, menunjuk bagian tengah zirahnya, "ini adalah `div` utama, `<div class='chest-plate'>`. Lihat lekukan halus di tepinya? Itu `border-radius: 30px;`! Dan warnanya... ini bukan sekadar biru metalik, ini `#3498DB` dengan gradien linier!"

Para juri bertukar pandang. Ada sedikit minat di mata mereka.

"Lalu pelindung bahu ini," lanjut Budi, semakin bersemangat, "ini jelas merupakan elemen `::before` dan `::after` yang diposisikan secara `absolute` untuk memberikan siluet yang mengesankan! Dan sarung tangannya... perhatikan bagaimana jari-jarinya bisa bergerak bebas? Itu implementasi `display: flex;` yang canggih!"

Sandra Inline mendengus dari pinggir panggung. "Omong kosong. Itu jelas `display: grid;` kalau dilihat dari struktur artikulasinya."

"Itu `flex`!" balas Budi.

"Grid!"

"Fleksibel!"

"Grid adalah masa depan!"

Agnes mengetuk meja. "Cukup! Peserta Tujuh, meskipun upaya Anda untuk mengadopsi nomenklatur yang benar patut dihargai, analisis cepat kami menunjukkan beberapa masalah `specificity` yang serius. Dan penggunaan logam asli sebagai material... itu seperti menggunakan tag `<font>` di era HTML5. Sangat *deprecated*."

## Realitas Pasca-Penjurian

Budi Perkasa tidak memenangkan Kejuaraan Kostum Kreatif Komunitas. Ia bahkan tidak mendapatkan juara hiburan (yang berupa kupon diskon 10% untuk kursus CSS online). Sandra Inline, dengan kostum kantong sampahnya yang dideklarasikan secara semantik, membawa pulang trofi utama: sebuah keyboard komputer berlapis emas.

Saat Budi dengan sedih membongkar zirahnya di tempat parkir, ia bersumpah pada dirinya sendiri. Mungkin sudah waktunya mencoba hobi baru. Merajut, misalnya. Setidaknya dalam merajut, 'loop' adalah 'loop', dan tidak ada yang akan bertanya apakah itu `for loop` atau `while loop`.

Di dalam gedung, pesta penutupan sedang berlangsung. Minuman disajikan dalam gelas yang diberi label heksadesimal warna isinya (`#FFA500` untuk jus jeruk, `#FF0000` untuk jus tomat), dan makanan ringan diatur di atas meja berdasarkan `z-index` nya. Agnes Struktur berdiri di sudut, menjelaskan kepada siapa saja yang mau (atau tidak mau) mendengarkan tentang visinya untuk masa depan cosplay: dunia di mana setiap jahitan, setiap potongan kain, divalidasi W3C dan sepenuhnya *responsive*. Dunia yang, bagi Budi, terdengar jauh lebih menakutkan daripada invasi alien mana pun.

---
**Illustration:** "A confused man in incredibly detailed knight armor stands on a stage, looking bewildered as three stern judges in grey suits intensely scrutinize his costume with measuring tapes and tablets displaying CSS code. Next to him, a woman in a costume made of black trash bags and silver tape confidently explains her 'semantic structure' to the nodding judges. The background is a mix of warehouse and disco lights. Add tiny labels like `<div class='helmet'>` and `style='padding: 10px;'` stuck onto the knight's armor."