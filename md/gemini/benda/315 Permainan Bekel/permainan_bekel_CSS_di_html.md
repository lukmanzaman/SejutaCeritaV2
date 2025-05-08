# Kode Etik Hamburan Logam Kecil

## Tentang Bagaimana Semuanya Menjadi Rumit

Barnaby Muluk adalah seorang pria yang percaya bahwa dunia akan menjadi tempat yang jauh lebih baik jika semuanya diatur oleh Cascading Style Sheets. Bukan hanya website, tapi *semuanya*. Antrean di bank (`li { display: block; margin-bottom: 10px; }`), penataan perabotan (`#sofa { float: left; width: 60%; } #meja_kopi { float: right; width: 35%; clear: both; }`), bahkan hubungan percintaan (`.mantan { display: none !important; }`). Tentu saja, dunia nyata menolak untuk bekerja sama dengan visinya yang elegan, sebuah fakta yang membuatnya sering menggerutu di depan layar komputernya yang menampilkan kode-kode indah namun, ironisnya, tidak mampu mengatur kekacauan hidupnya sendiri.

Pekerjaannya sebagai "Konsultan Optimalisasi Alur Kerja Digital" (gelar yang ia ciptakan sendiri untuk menyembunyikan fakta bahwa ia kebanyakan membantu orang tua memformat ulang dokumen Word) tidak memberinya kepuasan intelektual. Sampai suatu hari, saat tersesat dalam pencarian warung kopi yang konon menyajikan *cold brew* dengan tingkat keasaman yang presisi secara algoritmik, ia menemukan sebuah pamflet lusuh tertempel di tiang listrik. Pamflet itu mengiklankan "Liga Bekel Profesional Kecamatan Makmursari – Divisi Intermediate Plus". Yang menarik perhatiannya bukanlah permainan bekelnya – permainan anak-anak yang melibatkan bola karet memantul dan segenggam benda logam kecil – melainkan sebuah catatan kaki dalam huruf kecil: *“Peserta wajib mematuhi Buku Pedoman Gaya v.3.1.4 (CSS Compliant)”*.

CSS Compliant? Untuk bekel? Ini adalah momen pencerahan bagi Barnaby. Akhirnya, sebuah ranah di dunia fisik yang tampaknya memahami keindahan struktur dan gaya terapan!

## Peraturan Ganjil dan Bola yang Memantul Liar

Markas Liga Bekel Profesional Kecamatan Makmursari (LBPKM) ternyata adalah sebuah aula serbaguna yang baunya seperti campuran kapur barus dan ambisi yang terlupakan. Ketua liga, seorang wanita paruh baya bernama Bu Retno yang tatapannya bisa membuat *server* paling tangguh pun mengalami *kernel panic*, menyodorkan Buku Pedoman Gaya setebal kamus saku kepada Barnaby.

"Baca baik-baik, Nak Barnaby," kata Bu Retno, suaranya datar seperti komentar dalam kode HTML. "Di sini, kami tidak main-main dengan *styling*. Konsistensi adalah kunci. *Semantic structure* dalam setiap lemparan bola itu penting."

Barnaby membuka buku itu dengan antusias. Isinya adalah campuran membingungkan antara aturan bekel tradisional dan terminologi CSS yang diterapkan secara absurd. Misalnya:

*   **Aturan 3.1:** Bola (`#bola-utama`) harus memiliki `border-radius: 50%;` dan `bounce-factor: 1.2;`. Setiap penyimpangan dianggap sebagai *rendering error*.
*   **Aturan 7.4:** Kumpulan biji bekel (`.bekel-container > .bekel-piece`) harus menunjukkan `display: flex;` saat dihamburkan. Penggunaan `display: grid;` hanya diizinkan pada babak *playoff* dan dengan izin tertulis dari Komite Teknis (Bu Retno).
*   **Aturan 11.2b:** Setiap biji bekel yang keluar dari area permainan (`div.play-area`) dianggap memiliki `position: absolute; left: -9999px;`. Mengembalikannya memerlukan *reflow* manual yang disetujui wasit.
*   **Aturan Spesifik 7b (iv):** `.bekel-piece { flow-integrity: mandatory !important; }`. Aturan ini diberi catatan kaki: "Demi menjaga keharmonisan universal tumpukan." Barnaby menganggap ini hanya jargon birokrasi yang tidak jelas.

"Ini... ini luar biasa!" seru Barnaby. "Siapa yang merancang sistem ini?"

"Saya," jawab Bu Retno singkat, tanpa ekspresi. "Ada masalah dengan `validity`-nya?"

"Tidak, tidak sama sekali!" Barnaby buru-buru berkata. "Ini... logis. Sangat logis." Dalam hati, ia berpikir ini adalah tingkat kegilaan terstruktur yang paling indah yang pernah ia temui.

Pertandingan pertamanya adalah bencana. Barnaby mencoba menerapkan prinsip `margin` dan `padding` pada hamburan bekelnya, berharap menciptakan ruang negatif yang elegan di antara biji-biji logam itu. Hasilnya adalah biji-biji bekel yang terpental ke segala arah, beberapa bahkan nyaris mengenai kacamata Bu Retno (`z-index` biji bekel itu jelas lebih tinggi dari perkiraannya). Lawannya, seorang remaja bernama Dodo yang bermain dengan gaya `default browser style` (baca: asal-asalan), mengalahkannya telak.

"Anda terlalu banyak *override*, Nak Barnaby," komentar Bu Retno setelah pertandingan. "Ingat, spesifisitas itu penting, tapi jangan lupakan *inheritance*. Gaya dasar permainan ini sudah ada turun-temurun."

## Debugging Hamburan dan Musuh Bebuyutan

Barnaby tidak menyerah. Ia menghabiskan minggu berikutnya "mengoptimalkan" teknik bekelnya. Ia mulai berpikir dalam kerangka *box model*: bola adalah *parent element*, lantai adalah *viewport*, dan biji bekel adalah *child elements* yang perilakunya perlu diatur. Ia bahkan membuat *wireframe* di buku catatannya, merencanakan `layout` hamburan yang ideal.

Ia mulai memperhatikan pemain bintang liga, Joko "Kilat". Hamburan bekel Joko sungguh aneh. Biji-biji bekelnya seolah memiliki `position: sticky;`, jarang terpental jauh dan selalu mendarat dalam kelompok-kelompok kecil yang mudah diambil. Joko selalu menang dengan skor telak, gerakannya efisien seolah sudah di-*cache* oleh sistem.

"Bagaimana dia melakukannya?" tanya Barnaby pada Dodo di sela latihan.

"Entahlah, Bang," jawab Dodo sambil mengangkat bahu. "Katanya sih, dia pakai *framework* khusus. Mungkin Bootstrap Bekel atau semacamnya."

Barnaby mendengus. *Framework*? Itu curang! Itu melanggar semangat *vanilla* CSS, eh, bekel! Ia memutuskan untuk menyelidiki. Saat Joko sedang istirahat minum es teh, Barnaby diam-diam memeriksa biji bekelnya. Tidak ada yang aneh secara fisik, tapi saat ia mencoba *inspect element* (dengan kaca pembesar yang selalu dibawanya), ia melihat goresan-goresan mikro yang aneh di permukaannya. Hampir seperti... komentar dalam kode? `<!-- Hindari benturan keras -->`? Mustahil.

Pada pertandingan berikutnya melawan Joko, Barnaby mencoba strategi baru. Ia memutuskan untuk menggunakan selector yang sangat spesifik. Saat Joko menghamburkan bekelnya, Barnaby bergumam pelan, `#bola-utama ~ .bekel-container > .bekel-piece:nth-child(odd) { margin-left: 5px !important; }`. Tentu saja, tidak ada yang terjadi secara kasat mata, tapi entah kenapa, bola Joko memantul sedikit lebih liar dari biasanya, dan beberapa biji bekelnya terpental keluar area.

Joko menatap Barnaby dengan curiga. "Kamu pakai *script* apa?"

"Hanya *inline style* standar," jawab Barnaby santai, merasakan kemenangan kecil.

## Pengungkapan Besar Tentang Kaus Kaki

Puncak persaingan terjadi di final divisi. Barnaby versus Joko. Aula serbaguna penuh sesak (sekitar 15 orang, termasuk penjual cilok di luar). Ketegangan terasa seperti saat menunggu *deployment* ke *production server* pada Jumat sore.

Pertandingan berlangsung sengit. Barnaby menggunakan semua pengetahuannya tentang *specificity wars* dan *cascade layers* untuk mengacaukan pola permainan Joko. Joko membalas dengan apa yang Barnaby curigai sebagai penggunaan properti `transform: skewX(-10deg);` pada pantulan bolanya.

Di ronde penentuan, saat skor imbang, Barnaby memutuskan untuk menggunakan senjata pamungkasnya. Ia ingat Aturan Spesifik 7b (iv): `.bekel-piece { flow-integrity: mandatory !important; }`. Selama ini ia mengabaikannya sebagai omong kosong birokratis. Tapi bagaimana jika... bagaimana jika itu kunci sebenarnya? Bagaimana jika 'flow-integrity' bukan sekadar jargon?

Saat gilirannya, Barnaby mengambil napas dalam-dalam. Ia tidak membidik biji bekel individual. Ia fokus pada 'aliran' keseluruhan hamburan. Ia melempar bola, dan saat biji bekel menghambur, ia membayangkan dirinya menerapkan `display: flow-root;` pada seluruh area permainan. Entah bagaimana, biji-biji bekel itu seolah melambat sesaat di udara, lalu jatuh dengan kerapian yang nyaris mustahil, seolah diatur oleh *grid* tak terlihat. Ia berhasil mengambil semua biji bekel dalam satu giliran sempurna.

Joko melongo. Bu Retno berdiri dan bertepuk tangan pelan, sebuah senyum tipis (atau mungkin *rendering glitch* di wajahnya) terlihat.

"Selamat, Nak Barnaby," kata Bu Retno setelah pertandingan. "Anda akhirnya mengerti. Anda lulus."

"Lulus? Lulus apa?" tanya Barnaby bingung.

Bu Retno menghela napas. "Liga ini, Nak Barnaby, hanyalah fasad. Sebuah *user interface* untuk masalah yang lebih fundamental. Selama bertahun-tahun, saya mencari seseorang yang secara intuitif memahami prinsip *layout* dalam kekacauan. Seseorang yang bisa menerapkan *flow integrity*."

Ia menunjuk ke sebuah tas besar di sudut ruangan. "Itu," katanya, "adalah koleksi kaus kaki saya. Sejak suami saya meninggal sepuluh tahun lalu, saya tidak pernah bisa menemukan pasangan yang cocok. Semuanya tercampur aduk. Saya sudah mencoba *sorting algorithms*, *database normalization*, tapi tidak ada yang berhasil. CSS ini... aturan bekel ini... adalah metafora yang saya kembangkan setelah keponakan saya mencoba menjelaskan cara kerja website. Saya butuh seseorang yang bisa melihat *underlying structure* dalam tumpukan kaus kaki saya yang kacau."

Barnaby terdiam. Jadi, semua ini... Buku Pedoman Gaya, aturan aneh, persaingan sengit... hanyalah tes kualifikasi untuk menjadi penata kaus kaki pribadi?

"Jadi," lanjut Bu Retno, matanya berbinar penuh harap. "Apakah Anda bersedia menerima tantangan `refactoring` lemari kaus kaki saya, Nak Barnaby? Gajinya... kompetitif. Plus tunjangan kesehatan gigi."

Barnaby memandang tumpukan biji bekel di tangannya, lalu ke tas kaus kaki raksasa itu. Mungkin, pikirnya, menerapkan CSS pada kaus kaki tidak seburuk kedengarannya. Setidaknya, tidak ada *Internet Explorer compatibility issues*.

---
**Illustration:** "A middle-aged man in slightly rumpled office attire (Barnaby) looking utterly perplexed, holding a tiny bouncing ball and a handful of metal bekel jacks, staring at a mountainously huge, chaotic pile of mismatched socks spilling out of a giant bag presented by a stern-looking old woman (Bu Retno) in a dusty community hall. The scene should have a slightly surreal, bureaucratic yet mundane feel, maybe with diagrams resembling CSS box models faintly drawn on the hall's walls."