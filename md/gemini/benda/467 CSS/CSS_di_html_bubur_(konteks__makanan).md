# Kode Sarapan Pagi

## Sebuah Restoran atau Mungkin Kesalahan Konseptual

Barnaby Nugraha, seorang pria yang pekerjaannya melibatkan angka-angka yang patuh dan jarang sekali berwarna selain hitam atau merah, merasa harinya akan dimulai dengan cukup normal. Kenormalan adalah konsep yang ia pegang erat-erat, seperti orang memegang pegangan di bus yang melaju ugal-ugalan. Pagi itu, ia memutuskan untuk mencoba tempat sarapan baru yang hip bernama "Restoran Algoritma Rasa", yang menurut ulasan daring adalah "pengalaman kuliner yang mendefinisikan ulang paradigma interaksi rasa-visual". Barnaby hanya ingin bubur ayam.

Memasuki restoran itu seperti melangkah ke dalam mimpi demam seorang desainer web yang terlalu banyak minum kopi. Interiornya minimalis, tapi dengan cara yang agresif. Meja-meja tampak mengambang (efek pencahayaan cerdik, Barnaby menduga, bukan anti-gravitasi sungguhan, semoga saja), dan alih-alih menu kertas, setiap meja dilengkapi tablet yang menampilkan sesuatu yang tampak mencurigakan seperti editor kode.

Seorang pelayan bernama Rudi, yang memiliki senyum kaku seolah di-render dengan *low polygon count*, mendekat. "Selamat datang di Algoritma Rasa," katanya dengan nada datar yang membuat mesin penjawab otomatis terdengar penuh gairah. "Anda siap mendefinisikan preferensi sarapan Anda?"

Barnaby, sedikit bingung, menunjuk tablet. "Saya... saya hanya ingin bubur ayam biasa."

Rudi mengangguk. "Tentu. Silakan spesifikasikan propertinya di antarmuka."

Di layar tablet, Barnaby menemukan dirinya menatap baris-baris kode. Setelah beberapa saat kebingungan, ia menemukan templat untuk `bubur.ayam`. Dengan ragu, ia mengetik:

```css
bubur.ayam {
  texture: 'lembut';
  consistency: 'kental-sedang';
  topping-primary: 'ayam-suwir';
  topping-secondary: ['cakwe', 'bawang-goreng', 'seledri'];
  color-palette: 'earth-tone-warm'; /* Saya harap ini artinya krem */
  presentation-style: 'classic-mangkuk';
}
```

Ia menekan tombol "Compile & Serve". Rudi mengambil tablet itu dengan anggukan singkat. "Pesanan Anda sedang diproses oleh Kernel Dapur kami. Estimasi waktu rendering: 5-7 menit."

## Ketika Spesifikasi Bertemu Realitas (dan Gagal Total)

Tujuh menit kemudian (tepat sekali, yang agak mengerikan), Rudi kembali membawa sebuah mangkuk. Isinya adalah... yah, itu *secara teknis* bisa disebut bubur. Namun, alih-alih berwarna krem yang menenangkan, bubur itu berwarna magenta terang (`#FF00FF`, Barnaby menduga ngeri). Teksturnya bukan lembut, melainkan seperti pasir basah (`texture: granular`, mungkin?). Ayam suwirnya tidak ada; sebagai gantinya, di tengah bubur duduk sebuah kubus ayam rebus yang sempurna, berukuran tepat 2x2x2 sentimeter (`display: block; dimension: fixed;`). Cakwe dan bawang gorengnya tersusun rapi di pinggir mangkuk dalam formasi `flexbox` yang aneh, beberapa potong bahkan sedikit melayang di atas permukaan bubur magenta itu seolah menentang hukum fisika dasar atau setidaknya gaya gravitasi lokal.

Barnaby menatap horor kuliner di depannya. "Rudi," panggilnya, suaranya sedikit bergetar. "Ini... ini tidak seperti yang saya bayangkan."

Rudi mendekat, mencondongkan tubuhnya untuk memeriksa mangkuk itu dengan ekspresi seorang teknisi memeriksa motherboard yang rusak. "Hmm, outputnya sesuai dengan input parameter yang Anda berikan, Pak Barnaby. Mungkin ada konflik *specificity* antara *user-defined style* Anda dengan *default stylesheet* Chef Anwar?"

"Chef Anwar punya *stylesheet*?" Barnaby tergagap. "Untuk bubur?"

"Tentu saja," kata Rudi, seolah itu hal paling wajar di dunia. "Setiap hidangan memiliki *base style*. Mungkin Anda secara tidak sengaja menimpa properti `color-palette` dengan nilai yang tidak valid, sehingga sistem kembali ke *fallback color* darurat, yaitu magenta cerah untuk debugging visual."

"Debugging visual?"

"Ya. Sulit untuk men-debug bubur yang tidak terlihat," jelas Rudi sabar.

Barnaby merasa kepalanya mulai pusing. Ia mengambil tablet lagi. "Bagaimana cara memperbaikinya? Mungkin... `!important`?"

Rudi sedikit meringis. "Penggunaan `!important` tidak disarankan, Pak. Itu bisa menyebabkan *cascade override* yang tidak terduga di seluruh sesi makan Anda. Tapi jika Anda bersikeras..."

Barnaby, putus asa, menambahkan `!important` pada beberapa baris dan mencoba mengganti `color-palette` menjadi `inherit`. Ia menekan "Compile & Serve" lagi.

Kali ini, bubur yang datang lebih buruk. Warnanya sekarang benar-benar transparan (`opacity: 0;`), membuatnya tidak terlihat. Teksturnya cair seperti air (`consistency: liquid; overflow: hidden;`?). Kubus ayamnya hilang, digantikan oleh gambar ayam kecil yang tersusun dari biji wijen hitam, melayang-layang di atas cairan tak terlihat itu seperti seni ASCII yang hidup. Barnaby secara refleks menusukkan jarinya ke dalam mangkuk dan hanya merasakan sensasi dingin dan basah yang samar. Ia baru saja menusuk bubur tak terlihat. Harinya benar-benar menjadi aneh.

"Saya rasa properti `opacity` terpengaruh oleh *inheritance* dari elemen `mangkuk.transparan` yang mungkin aktif karena promo hari Rabu," gumam Rudi sambil mencatat sesuatu di perangkatnya sendiri.

## Sendok Pengatur Gaya dan Kekacauan Tak Terhindarkan

Barnaby hampir menyerah. Ia harus segera berangkat untuk audit penting, dan ia bahkan belum sarapan sesuatu yang menyerupai makanan. Saat itulah matanya tertuju pada sebuah sendok aneh yang diletakkan di samping mangkuknya. Sendok itu terbuat dari logam kusam dan memiliki beberapa tombol kecil di gagangnya, berlabel `margin`, `padding`, `z-index`, dan `float`.

"Apa ini?" tanya Barnaby, menunjuk sendok itu.

"Oh, itu Sendok Penata Gaya," jawab Rudi. "Untuk penyesuaian *inline style* darurat. Tapi hati-hati, Pak. Salah penggunaan bisa menyebabkan... anomali presentasi."

Anomali presentasi. Barnaby mendengus. Apalagi yang bisa lebih aneh dari bubur magenta atau bubur tak terlihat dengan ayam ASCII? Didorong oleh rasa lapar dan keputusasaan, ia mengambil Sendok Penata Gaya. Mungkin ia bisa menambahkan sedikit `padding` pada bubur tak terlihat ini agar terasa lebih substansial?

Ia menekan tombol `padding`.

Dalam sekejap, terjadi kekacauan. Bukan hanya isi mangkuknya yang bereaksi, tetapi seluruh meja. Piring rotinya (`element: roti.tawar; state: toasted;`) tiba-tiba meluncur ke tepi meja (`float: right; clear: both;`), gelas jus jeruknya terbalik seolah properti `transform: rotate(180deg);` diterapkan padanya, dan – yang paling mengerikan – sepotong steak dari meja sebelah melayang melintasi ruangan dan mendarat dengan bunyi *plop* basah di pangkuan Barnaby (`position: absolute; top: 75vh; left: calculated(table[id='B7'].posX - 30px); z-index: 999;`).

Keheningan canggung menyelimuti area itu, kecuali suara tetesan saus steak dari celana Barnaby.

Rudi, tanpa gentar, mendekat. "Ah, sepertinya Anda memicu *global layout reflow*, Pak. Anda mungkin tidak mendefinisikan *scope* yang benar saat menerapkan *inline style* pada elemen `bubur.ayam.instance#002`. Scope defaultnya adalah `<table>`, sayangnya."

## Kesimpulan Gastronomik yang Tidak Memuaskan

Barnaby hanya bisa menatap nanar pada steak di pangkuannya, sisa-sisa jus jeruk di meja, dan roti panggang yang kini menggantung berbahaya di tepi. Ia lapar, terlambat, dan kini berlumuran saus lada hitam orang lain.

Rudi dengan tenang meletakkan tagihan di meja. Tagihan itu mencakup harga bubur (dua kali), biaya layanan, pajak, dan item tambahan: "Biaya Rekalkulasi Gaya Runtime" dan "Penanganan Tabrakan Objek Lintas Meja".

"Apakah... apakah saya bisa pesan roti panggang saja?" tanya Barnaby lemah.

Rudi memeriksa tabletnya. "Mohon maaf, Pak. Elemen `roti.bakar` sedang mengalami *global deprecation* hingga pemberitahuan lebih lanjut. Ada bug dengan *border-radius* yang membuatnya jadi bulat sempurna. Kami bisa menawarkan roti kukus dengan properti `box-shadow: 5px 5px 15px rgba(0,0,0,0.5);` jika Anda tertarik?"

Barnaby tidak tertarik. Ia membayar tagihan (termasuk biaya tabrakan objek), bangkit, dan berjalan keluar dari Restoran Algoritma Rasa, meninggalkan kekacauan CSS kuliner di belakangnya. Di luar, di trotoar yang normal dan dapat diprediksi, ia memutuskan bahwa mi instan di kantor adalah pilihan yang jauh lebih stabil secara struktural. Beberapa hal, pikirnya, sebaiknya tidak diatur oleh kode. Terutama sarapan.

---
**Illustration:** "An overhead view of a breakfast table in a hyper-modern, minimalist restaurant. In the center is a bowl of violently magenta porridge (`#FF00FF`) with a perfect 2cm chicken cube sitting in the middle. Gravity-defying pieces of cakwe arranged in a weird `flexbox` layout float slightly above the porridge. A bewildered man in office attire stares at the bowl in horror, while a deadpan waiter in a sleek uniform looks on impassively, holding a tablet displaying CSS code. One weird spoon with tiny buttons lies beside the bowl."