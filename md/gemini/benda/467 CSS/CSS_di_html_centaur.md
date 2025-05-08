# Empat Kaki dan Satu Div yang Keras Kepala

### Krisis Posisi Tengah di Lantai Tujuh

Chironius "Ron" Stelios, satu-satunya pegawai berkaki empat (secara harfiah, bagian belakangnya adalah kuda ras Thessalia yang cukup terawat) di firma rintisan "Solusi Web Berilham Mitologi", sedang mengalami hari yang buruk. Bahkan mungkin lebih buruk dari hari Senin ketika mesin kopi secara misterius hanya mengeluarkan air panas beraroma kaus kaki bekas. Masalahnya bukan eksistensial, bukan pula soal politik kantor yang rumit melibatkan siapa yang menghabiskan selai kacang terakhir di dapur. Masalahnya jauh lebih spesifik, lebih teknis, dan jauh lebih menjengkelkan: sebuah elemen `<div>` di halaman utama `GriffinNestRentals.com` menolak untuk berada tepat di tengah.

Ron menatap layar monitor dengan intensitas yang biasanya hanya ia tunjukkan pada sekeranjang apel segar. Bagian manusianya mengetuk-ngetuk dagu, sementara bagian kudanya menghentak-hentakkan kuku belakang kirinya ke lantai linoleum dengan ritme yang membuat Brenda, sang manajer proyek yang hidup dari kafein dan kepanikan, melirik cemas dari balik kubikelnya.

"Ron," suara Brenda terdengar tegang, seperti senar biola yang ditarik terlalu kencang. "Bagaimana progres dengan elemen testimonial itu? Pak Pinter ingin demonya siap sebelum makan siang. Dia bilang 'estetika simetris adalah kunci sinergi pasar vertikal'."

Ron menghela napas panjang, suara yang rumit karena melibatkan paru-paru manusia dan sedikit dengusan kuda. "Brenda, `<div>` ini... dia punya kemauan sendiri. Saya sudah coba `margin: 0 auto;`, sudah pakai `display: flex; justify-content: center; align-items: center;`, bahkan saya nekat pakai `display: grid; place-items: center;`. Tidak ada yang berhasil. Elemennya tetap menempel di kiri atas seperti perangko yang salah alamat."

"Sudah coba di-refresh?" tanya Brenda, sebuah saran standar yang setara dengan bertanya apakah Ron sudah mencoba bernapas.

"Sudah, Brenda. Sudah coba *hard refresh*, *clear cache*, *restart* komputer, bahkan saya sempat berpikir untuk *restart* alam semesta sebentar, tapi sepertinya itu di luar lingkup pekerjaan saya." Bagian kudanya mendengus setuju.

### Nasihat dari Sang Guru Zen (yang Menyebalkan)

Gary, pengembang senior yang rambutnya selalu terlihat seperti baru saja tersengat listrik statis dan memakai kaus bertuliskan "It works on my machine", melenggang santai ke meja Ron. Dia melirik kode Ron sekilas dengan ekspresi seseorang yang sedang menilai karya seni abstrak yang dibuat oleh balita.

"Masalah *centering* lagi, Ron?" Gary menyesap minumannya yang berwarna hijau neon. "Klasik. Sudah coba pakai `position: absolute;` terus atur `left: 50%; top: 50%; transform: translate(-50%, -50%);`?"

"Sudah, Gary," jawab Ron datar. "Hasilnya elemen itu malah terbang ke dimensi lain, atau setidaknya ke luar *viewport*."

"Hmm," gumam Gary. "Aneh. Biasanya itu manjur. Atau... coba saja tambahkan `!important` di semua properti CSS-nya. Itu seperti palu godam digital, menyelesaikan semua masalah." Gary terkekeh, jelas bangga dengan analogi buruknya.

Ron menahan keinginan kuat untuk meminta bagian kudanya menendang Gary dengan sopan. Menambahkan `!important` secara membabi buta itu seperti mencoba memperbaiki kebocoran pipa dengan membungkus seluruh rumah pakai lakban. Mungkin berhasil sementara, tapi kekacauan jangka panjangnya tak terbayangkan.

"Terima kasih sarannya, Gary," kata Ron, berusaha terdengar tulus. Bagian kudanya mendengus lagi, kali ini terdengar skeptis.

### Menggali Neraka Kode Peninggalan Goblin

Frustrasi, Ron memutuskan untuk melakukan sesuatu yang selalu ia hindari: memeriksa kode sumber asli yang ditinggalkan oleh pengembang sebelumnya, seorang individu misterius yang menurut rumor adalah goblin yang dipecat karena mencuri inventaris penjepit kertas kantor. Ron membuka file HTML dan CSS lama itu, dan apa yang ia temukan membuatnya ingin meringkik putus asa.

Ini bukan sekadar kode yang buruk. Ini adalah mahakarya kekacauan digital. Pengembang sebelumnya tampaknya memiliki alergi terhadap CSS eksternal. Hampir semuanya menggunakan *inline style*. Lebih buruk lagi, tata letaknya dibangun menggunakan struktur `<table>` bersarang yang rumit, mungkin terinspirasi oleh arsitektur labirin Minotaur. Dan puncaknya? Semua itu dibungkus dalam beberapa lapis `<iframe>` yang tampaknya tidak memiliki tujuan selain membuat proses *debugging* menjadi siksaan ala Tartarus.

Untuk membuat `<div>` testimonial itu berada di tengah dalam struktur horor ini, Ron harus menavigasi jaringan dependensi gaya yang lebih kusut daripada benang wol yang dimainkan anak kucing selama seminggu. Setiap perubahan kecil di satu tempat menyebabkan efek riak yang tak terduga di tempat lain. Mengubah *padding* di satu elemen membuat gambar header menghilang. Mengganti *font size* menyebabkan *footer* melompat ke tengah halaman.

"Ini... ini bukan kode," bisik Ron pada dirinya sendiri. "Ini adalah jeritan jiwa yang terperangkap dalam sintaks HTML." Bagian kudanya mulai gelisah, mungkin merasakan aura negatif yang memancar dari layar.

### Solusi Tapak Kuda yang Tidak Konvensional

Waktu makan siang semakin dekat. Pak Pinter sudah dua kali mengirim email bertanya apakah "sinergi vertikal" sudah tercapai. Brenda mondar-mandir seperti singa betina di kebun binatang. Gary bersiul santai sambil bermain game online. Ron menatap `<div>` yang membandel itu.

Lalu, sebuah ide gila, mungkin terinspirasi oleh mimpi bagian kudanya tentang berlari bebas di padang rumput digital, muncul di benak Ron. Bagaimana jika... bagaimana jika masalahnya bukan pada kode, tapi pada *piksel* itu sendiri?

Dengan tekad bulat yang lahir dari keputusasaan murni, Ron melakukan sesuatu yang tidak akan pernah diajarkan di *bootcamp coding* mana pun. Dia mengangkat salah satu kuku depannya yang terawat baik – bagian kudanya sangat peduli pada pedikur – dan dengan hati-hati, mulai mengetuk layar monitor. Bukan mengetik, tapi benar-benar *menyentuh* piksel-piksel individual yang membentuk `<div>` sialan itu.

Dia mengetuk satu piksel ke kanan. Lalu satu lagi. Perlahan, dengan presisi seorang ahli bedah (yang kebetulan memiliki tapak kuda), Ron secara fisik *menggeser* representasi visual elemen `<div>` itu melintasi layar. Rekan-rekan kerjanya (yang manusia) mungkin akan menganggapnya sudah gila jika mereka melihatnya. Tapi Ron terlalu fokus. Kiri sedikit... turun sedikit... ah, pas!

Secara visual, di layar monitor Ron, `<div>` itu kini berada sempurna di tengah. Tentu saja, kode di baliknya masih merupakan bencana tingkat Fukushima, bahkan mungkin lebih buruk karena sekarang representasi visualnya tidak sesuai lagi dengan logika kode. Tapi siapa yang peduli pada kode?

### Kemenangan (yang Sangat Bersyarat)

"Ron! Kamu berhasil!" seru Brenda, matanya berbinar melihat layar Ron dari jauh. "Akhirnya di tengah! Bagaimana caramu melakukannya?"

Ron hanya tersenyum lelah. "Oh, sedikit penyesuaian... properti *positioning*," jawabnya samar. "Teknik lama."

Pak Pinter datang, melihat hasilnya, dan mengangguk puas. "Luar biasa, Ron! Inilah yang saya sebut 'pemikiran tapal kuda'! Eh, maksud saya, 'di luar kotak'! Kamu resmi jadi pegawai teladan bulan ini!"

Gary melirik sekilas, membuka *developer tools* di browsernya, melihat kode sumber yang kini menyerupai tumpukan spaghetti digital, lalu menutupnya lagi dengan cepat sambil bergumam, "Metodologi yang... tidak lazim."

Ron hanya bisa menghela napas. Dia berhasil. `<div>` itu berada di tengah. Setidaknya secara visual. Dia tahu, jauh di lubuk hatinya (dan mungkin di perut bagian kudanya), bahwa dia baru saja menciptakan bom waktu teknis yang suatu hari akan meledak. Tapi untuk hari ini, setidaknya sebelum makan siang, dia adalah pahlawan. Pahlawan berkaki empat dengan solusi tapak kuda untuk masalah CSS yang paling keras kepala. Bagian kudanya mengunyah kabel mouse dengan puas. Mungkin sudah waktunya istirahat makan siang. Apel menanti.

---
**Illustration:** "A slightly stressed centaur wearing an office shirt and tie, frantically tapping his front hoof directly onto a glowing computer monitor displaying chaotic CSS code, trying to physically nudge a misaligned web element into the center of the screen. Empty coffee cups litter the desk, and a smug human colleague in the background pretends not to notice."