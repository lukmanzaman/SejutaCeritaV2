# Kode Kecantikan Kosmik Kusut

## Ketika Gaya Bertemu Galat

Salon Elok Digital biasanya adalah tempat perlindungan, sebuah oasis ketenangan di tengah hiruk pikuk kota yang lebih terkenal karena kemacetan daripada ketenangan. Namun, beberapa minggu terakhir, ketenangan itu telah digantikan oleh sesuatu yang jauh lebih... *berwarna*. Dan tidak selalu dengan cara yang baik.

Semuanya dimulai ketika Ibu Ratna, pemilik salon yang biasanya tenang namun kini tampak seperti seseorang yang baru saja mencoba menjelaskan teori relativitas kepada seekor hamster, memutuskan untuk meng-upgrade lini produknya. Ia memesan satu peti penuh "Lumpur Ajaib Himalaya Hyper-Resonan", sebuah produk yang dijanjikan oleh brosurnya (yang ditulis dalam font Comic Sans yang mencurigakan) akan "menyelaraskan aura wajah dengan frekuensi kosmik kecantikan abadi". Kenyataannya sedikit lebih rumit.

Pelanggan pertama yang mencoba lumpur ini adalah Nyonya Widya, seorang sosialita yang menganggap alisnya lebih penting daripada PDB negara berkembang. Setelah sesi perawatan lumpur, ia bangkit dari kursi, menatap cermin, dan menjerit dengan nada yang biasanya hanya terdengar saat diskon besar-besaran tas tangan desainer diumumkan. Alis kirinya baik-baik saja, tetapi alis kanannya kini menampilkan efek *hover* yang aneh. Setiap kali ia mengedipkan mata atau sedikit menggerakkan dahinya, alis kanannya berkedip menjadi warna hijau neon terang selama sepersekian detik sebelum kembali normal. `brow-right:hover { color: #00FF00; }` sepertinya telah terpatri entah bagaimana ke dalam struktur molekulernya.

"Ini... ini fitur baru?" tanya Nyonya Widya, antara panik dan mencoba terdengar modern.

Ibu Ratna, dengan senyum yang lebih kaku dari beton cor, menjawab, "Tentu saja, Nyonya! Itu... uh... *interaktif*. Sangat *avant-garde*." Ia buru-buru mengantar Nyonya Widya keluar sebelum alisnya mulai menampilkan animasi GIF.

## Debugging Wajah Manusia

Kepanikan mulai merayap di Salon Elok Digital. Seorang pria muda yang ingin merapikan rambutnya malah pulang dengan gaya rambut `border-radius: 15px;` di setiap ujung helai rambutnya, membuatnya tampak seperti memakai helm landak laut yang terbuat dari lego. Seorang wanita yang meminta *facial glowing* malah mendapatkan efek `filter: brightness(150%) saturate(200%);`, membuatnya bersinar begitu terang sehingga ia bisa digunakan sebagai lampu darurat saat mati listrik.

Ibu Ratna memanggil satu-satunya orang di salon yang pernah menyentuh komputer lebih dari sekadar untuk memeriksa email: Bambang. Bambang adalah *stylist* junior yang pernah mengikuti kursus online "Dasar-Dasar Web untuk Pemula yang Benar-Benar Pemula" selama tiga minggu sebelum menyerah karena perbedaan pendapat filosofis mengenai penggunaan tag `<blink>`. Pengetahuannya tentang HTML dan CSS kira-kira setara dengan pengetahuan seekor ikan mas tentang astrofisika, tapi di mata Ibu Ratna yang putus asa, Bambang adalah perpaduan Bill Gates dan dewi kecantikan.

"Bambang," kata Ibu Ratna dengan nada serius, seolah menunjuk seorang jenderal untuk memimpin serangan terakhir. "Salon kita... sepertinya mengalami *bug*. Bisakah kau... uh... *men-debug* wajah Nyonya Laksmi? Pipi kirinya sekarang memiliki `margin-left: 50px;` dan itu membuat senyumnya terlihat... asimetris secara struktural."

Bambang menelan ludah. "Debug... wajah, Bu?"

"Ya! Cepat! Dia ada janji minum teh jam empat!"

Bambang mendekati Nyonya Laksmi yang malang, yang pipi kirinya memang tampak sedikit 'mengambang' ke samping. Dengan gemetar, ia mengeluarkan ponselnya, membuka editor teks sederhana, dan mulai mengetik sesuatu yang ia ingat samar-samar dari kursusnya:

```css
#nyonya-laksmi-face .cheek-left {
  margin-left: 0 !important;
  /* Semoga berhasil ya Allah */
  padding: auto; /* Mungkin ini membantu? */
}
```

Ia tidak tahu harus *mengirim* kode ini ke mana. Apakah wajah Nyonya Laksmi punya alamat IP? Apakah ia perlu mengunggahnya via FTP ke pori-porinya? Dalam kepanikannya, ia hanya menekan 'Simpan' dan mengarahkan ponselnya ke wajah Nyonya Laksmi, seolah-olah itu adalah *remote control* universal untuk anatomi manusia.

Ajaibnya, atau mungkin lebih tepatnya, secara mengerikan, sesuatu terjadi. Pipi kiri Nyonya Laksmi tersentak kembali ke posisi normal. Tapi sekarang, hidungnya mulai berkedip-kedip transparan (`opacity: 0.5;`) dan telinga kanannya mengembangkan `box-shadow: 5px 5px 10px rgba(0,0,0,0.5);` yang halus namun jelas terlihat.

"Bambang!" pekik Ibu Ratna. "Kau membuatnya lebih buruk! Hidungnya sekarang tembus pandang!"

"Tapi marjinnya sudah benar, Bu!" bela Bambang, merasa sedikit bangga sekaligus sangat ketakutan.

## Misteri Lumpur Kosmik

Kegagalan demi kegagalan terjadi. Mencoba memperbaiki rambut `font-weight: bold;` seorang pelanggan malah membuatnya memiliki properti `text-decoration: underline;` di sepanjang garis rambutnya. Upaya untuk menghapus `background-color: lavender;` dari dahi seorang remaja malah menerapkan `transform: rotate(5deg);` ke seluruh kepalanya. Salon Elok Digital berubah dari surga kecantikan menjadi laboratorium efek visual yang serba salah.

Ibu Ratna hampir menyerah dan mempertimbangkan karir baru sebagai peternak alpaka ketika Bambang, saat sedang membersihkan tumpahan Lumpur Ajaib Himalaya Hyper-Resonan yang ketiga hari itu, menyadari sesuatu. Ponselnya, yang secara tidak sengaja terbuka pada halaman web berita gosip dengan desain yang mengerikan (penuh iklan berkedip dan layout yang rusak), terletak tepat di sebelah mangkuk lumpur. Dan setiap kali iklan `<iframe>` yang sangat mengganggu itu memuat ulang, segumpal kecil lumpur di dekat ponsel itu sedikit bergetar dan berubah warna sesaat, meniru palet warna iklan yang norak itu.

"Bu Ratna!" seru Bambang, matanya terbelalak seperti baru saja melihat Vogon membaca puisi. "Saya pikir... saya pikir bukan *kita* yang salah. Ini... lumpurnya!"

Mereka berdua menatap mangkuk lumpur itu. Lumpur itu tampak lembam dan tidak berbahaya, seperti lumpur pada umumnya, hanya saja sedikit lebih berkilauan dan berbau samar seperti ozon dan conditioner murah.

"Lumpurnya?" tanya Ibu Ratna skeptis.

"Ya! Coba lihat!" Bambang membuka situs web lain di ponselnya, kali ini situs pemerintah yang terkenal kaku dengan latar belakang biru standar dan font Times New Roman. Ia meletakkan ponsel itu di dekat lumpur. Perlahan, lumpur itu tampak... *merapikan diri*. Kilauannya sedikit meredup, warnanya menjadi lebih netral, seolah-olah ia sedang mencoba meniru estetika `div { border: 1px solid #ccc; padding: 10px; }`.

Wahyu itu menghantam mereka seperti tag `<h1>` yang tidak ditutup dengan benar. Lumpur Ajaib Himalaya Hyper-Resonan itu, entah bagaimana, bersifat *literal*. Ia tidak menyelaraskan "aura kosmik"; ia menyelaraskan apa pun yang disentuhnya dengan kode CSS *literal* yang paling dekat terdeteksi di gelombang udara lokal, kemungkinan besar dari sinyal Wi-Fi salon yang keamanannya lebih lemah dari janji politisi. Efek *hover* Nyonya Widya? Mungkin dipicu oleh kursor mouse virtual yang melayang di atas elemen serupa di situs web yang sedang diakses seseorang di dekatnya. Pipi Nyonya Laksmi yang bermargin aneh? Mungkin sebuah `<div>` yang posisinya kacau di sebuah blog mode.

"Jadi..." Ibu Ratna tergagap. "Selama ini kita... menata pelanggan kita berdasarkan... desain web yang buruk?"

"Sepertinya begitu, Bu," jawab Bambang muram. "Dan mengingat kualitas rata-rata situs web zaman sekarang... tidak heran hasilnya kacau."

## Solusi Selektor Universal

Solusinya ternyata sama absurdnya dengan masalahnya. Mereka tidak bisa begitu saja mematikan Wi-Fi; pelanggan akan mengamuk lebih cepat daripada jika mereka diberi potongan rambut `display: none;`. Mereka juga tidak bisa melacak *setiap* situs web buruk yang mungkin diakses di sekitar salon.

Bambang, dalam momen inspirasi yang langka (atau mungkin hanya kepanikan murni), mendapat ide. Ia membuka editor teksnya lagi dan mengetik kode CSS paling sederhana namun paling kuat yang bisa ia pikirkan:

```css
* {
  all: revert !important;
  margin: initial !important;
  padding: initial !important;
  color: inherit !important;
  background: transparent !important;
  border: none !important;
  font-family: sans-serif !important; /* Semoga ini normal */
  /* Tolong hentikan kegilaan ini */
}
```

Ia menyimpan file itu sebagai `reset_total.css`. Kemudian, ia melakukan satu-satunya hal logis (dalam konteks situasi yang sangat tidak logis ini): ia masuk ke panel admin router Wi-Fi salon (kata sandinya masih 'admin123') dan entah bagaimana berhasil mengatur agar file `reset_total.css` ini disuntikkan secara paksa ke *setiap* koneksi HTTP yang melewati jaringan salon. Itu adalah tindakan terorisme digital skala kecil, tapi demi kewarasan dan estetika wajah.

Efeknya langsung terasa. Di seluruh salon, rambut yang kaku menjadi lemas, warna-warna aneh memudar, bayangan kotak menghilang, dan margin kembali ke tempat yang seharusnya. Seolah-olah seluruh ruangan baru saja di-refresh dengan F5 kosmik. Para pelanggan yang setengah jadi menatap cermin dengan bingung, merasa ada sesuatu yang berubah tapi tidak yakin apa.

Ibu Ratna menatap Bambang dengan campuran kekaguman dan kengerian. "Bambang... kau... memperbaikinya?"

"Saya pikir begitu, Bu," kata Bambang, menyeka keringat dingin. "Saya baru saja... menerapkan *reset stylesheet* universal ke realitas lokal kita."

Salon Elok Digital akhirnya kembali normal, meskipun sedikit kurang berwarna. Lumpur Ajaib Himalaya Hyper-Resonan segera dikarantina di lemari paling belakang, dilabeli "HANYA UNTUK DARURAT ESTETIKA EKSTRIM". Ibu Ratna belajar untuk lebih skeptis terhadap produk dengan nama bombastis, dan Bambang? Ia memutuskan untuk mengambil kursus lanjutan. Bukan tentang web, tapi tentang meditasi dan manajemen stres. Ia merasa akan sangat membutuhkannya. Dan ia bersumpah tidak akan pernah lagi meremehkan kekuatan sebuah tanda bintang dan kata `!important`.

---
**Illustration:** "A frantic beautician in a retro-futuristic salon pointing a hair dryer that shoots CSS code snippets (like `color: blue;` and `font-size: 20px;`) at a customer whose face is partially pixelated and has a loading spinner icon hovering over their nose, in the chaotic, colorful, slightly fish-eye lens style of Douglas Adams book covers."