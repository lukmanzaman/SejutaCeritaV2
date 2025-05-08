# Kiamat Kecil Penata Letak Digital

## Perang Salib Melawan Sebuah Kotak

Budi menatap layar monitornya dengan intensitas yang biasanya hanya diperuntukkan bagi lubang hitam yang mengancam menelan tata surya atau diskon besar-besaran terakhir di toko roti favoritnya. Di hadapannya terbentang medan perang digital: sebuah halaman HTML sederhana yang dihuni oleh satu elemen `div` tunggal. Musuh bebuyutannya. Targetnya? Membuat `div` terkutuk itu berada tepat di tengah halaman. Secara vertikal *dan* horizontal. Sebuah tugas yang, dalam teori pemrograman web, seharusnya semudah merebus air atau, paling banter, merakit furnitur Swedia dengan instruksi bergambar yang jelas.

Kenyataannya, setelah empat jam, tiga liter kopi basi, dan penipisan cadangan kewarasan yang mengkhawatirkan, `div` itu masih menempel di pojok kiri atas seperti permen karet di bawah kursi bioskop. Ia menolak untuk beranjak, mengejek Budi dengan keberadaannya yang statis dan tidak kooperatif.

"Baiklah, kau kotak sialan," gumam Budi, jemarinya menari di atas keyboard dengan kecepatan panik. "Kita coba cara keras."

Ia mengetikkan baris kode CSS dengan determinasi seorang jenderal yang memerintahkan serangan terakhir:

```css
.kotak-bandel {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  background-color: papayawhip; /* Warna ini dipilih murni karena namanya terdengar konyol */
  width: 100px;
  height: 100px;
  border: 1px solid black; /* Agar setidaknya terlihat ada */
}
```

Dia menekan F5. Layar berkedip. `div` itu... bergeser. Sedikit. Ke kanan bawah. Tapi jelas bukan ke tengah. Malah, posisinya sekarang tampak lebih menyedihkan, seperti tamu pesta yang salah kostum dan berusaha bersembunyi di balik pot tanaman.

"Tidak mungkin!" seru Budi, membanting pelan kepalan tangannya ke meja (tidak terlalu keras, keyboardnya mahal). "Ini kan rumus standar! Buku teks mengatakannya! Stack Overflow bersumpah atas nama nenek moyang mereka bahwa ini berhasil!"

Dari sofa di sudut ruangan, terdengar suara ledakan laser diikuti tawa jahat yang direkam dengan buruk. Agnes, teman serumah Budi, sedang tenggelam dalam dunianya sendiri. Dia sedang melakukan *binge-watching* serial fiksi ilmiah obskur berjudul "Krononaut dari Cikarang". Serial ini, sejauh yang Budi pahami dari cuplikan-cuplikan yang tak sengaja tertangkap telinganya, berkisah tentang seorang penjual selang taman dari Cikarang yang secara tidak sengaja membangun mesin waktu dari suku cadang mesin cuci bekas dan kini terjebak dalam petualangan antar-era yang melibatkan dinosaurus berkostum aneh dan alien yang berkomunikasi melalui pantomim.

"Agnes, kau yakin acara itu tidak memancarkan semacam gelombang kebodohan yang mengganggu kodeku?" tanya Budi, lebih pada dirinya sendiri daripada Agnes.

"Ssst!" balas Agnes, matanya terpaku pada layar laptopnya. "Pak Broto baru saja akan menjelaskan paradoks kakek menggunakan perumpamaan sambal terasi!"

Budi menghela napas. Tidak ada bantuan dari sana. Dia kembali ke CSS-nya. Mungkin properti `display: flex`? Atau `grid`? Itu adalah alat-alat modern yang konon katanya bisa menyelesaikan semua masalah tata letak, meskipun Budi curiga mereka sebenarnya adalah konspirasi yang diciptakan oleh para *developer* browser untuk membuat *developer* web merasa semakin bodoh.

```css
.wadah-penuh-harapan {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh; /* Harus mencakup seluruh viewport, katanya */
}

.kotak-bandel {
  /* Properti posisi dihapus, semoga berhasil */
  background-color: mistyrose; /* Mengganti warna karena putus asa */
  width: 100px;
  height: 100px;
  border: 1px dashed red; /* Mungkin dia takut pada garis putus-putus */
}
```

F5 lagi. `div` itu melompat. Ke tengah horizontal! Tapi secara vertikal, ia masih melayang canggung di suatu tempat di bagian atas, seolah-olah menderita vertigo digital.

"Hampir!" pekik Budi. Pada saat yang sama, dari laptop Agnes, terdengar suara Pak Broto Krononaut berteriak, "Stabilisator waktu gagal! Kita terjebak di antara Selasa sore dan Kamis pagi!"

Sebuah kebetulan yang aneh. Budi mengabaikannya. Dia mencoba menambahkan `!important` pada beberapa properti, sebuah tindakan yang dianggap setara dengan menggunakan senjata nuklir untuk membunuh seekor lalat dalam dunia CSS. Tidak berhasil. Dia mencoba `z-index: 9999;`, berharap `div` itu akan merasa begitu penting sehingga ia akan melayang ke tengah karena ego. Juga gagal.

Dia mulai mencoba kombinasi properti yang semakin aneh. `position: fixed`, `float: left` (meskipun tidak ada yang mengambang), bahkan `margin: auto !important;` yang ditulis dengan huruf kapital semua, seolah-olah berteriak pada browser agar patuh. Setiap kali dia mencoba sesuatu yang baru dan menekan F5, `div` itu bergerak sedikit, tak terduga, seperti partikel subatomik yang gelisah. Dan setiap kali, sesuatu yang aneh terjadi di apartemen.

Ketika dia mencoba `transform: skewX(10deg);` (murni karena frustrasi), bingkai foto di dinding miring sepuluh derajat. Ketika dia iseng mengetik `filter: blur(2px);`, pandangannya sendiri menjadi sedikit kabur selama beberapa detik. Dan ketika dia, dalam puncak keputusasaan, menerapkan `clip-path: polygon(50% 0%, 0% 100%, 100% 100%);` untuk membuat `div` itu menjadi segitiga (siapa tahu, mungkin bentuk baru akan membuatnya lebih kooperatif), tumpukan majalah di meja kopi tiba-tiba merapikan dirinya menjadi bentuk piramida yang sempurna.

"Oke," kata Budi perlahan, menjauh dari keyboard. "Ini tidak normal. Bahkan untuk standar CSS."

Dia melirik Agnes, yang kini sedang mengunyah keripik singkong dengan ekspresi tegang. Di layarnya, Pak Broto sedang berdebat dengan versi dirinya dari masa depan tentang siapa yang seharusnya membayar tagihan listrik mesin waktu.

"Agnes," panggil Budi lagi, kali ini lebih serius. "Acara itu... apakah ada hubungannya dengan... manipulasi realitas lokal melalui penataan gaya visual?"

Agnes menoleh, matanya sedikit merah karena kurang tidur. "Hah? Oh, 'Krononaut'? Ya, ada episode di mana Pak Broto secara tidak sengaja mengubah hukum fisika di kecamatan Bekasi Barat hanya dengan menyetel ulang antena TV-nya. Kenapa?"

Jantung Budi berdegup kencang. Dia melihat kode CSS-nya, lalu ke apartemen yang sedikit... tidak sinkron. Mungkinkah? Mungkinkah *Cascading Style Sheets* yang malang ini, ketika dikombinasikan dengan energi naratif absurd dari "Krononaut dari Cikarang" yang dipancarkan begitu dekat, entah bagaimana... membocorkan propertinya ke dunia nyata? Mungkinkah `position: absolute` tidak hanya memposisikan elemen di layar, tapi juga... objek di ruangan?

Ini adalah hipotesis yang paling tidak masuk akal yang pernah dia pikirkan, tapi mengingat `div` itu masih belum berada di tengah, semua opsi tampaknya terbuka.

Dia menarik napas dalam-dalam. Ada satu pendekatan lagi yang belum dia coba, solusi elegan yang sering dia hindari karena terasa terlalu... sederhana.

```css
body { /* Targetkan saja body, biar simpel */
  display: grid;
  place-items: center; /* Perintah sakti ini... */
  min-height: 100vh;
  margin: 0; /* Reset margin bawaan */
}

.kotak-bandel {
  /* Hapus semua properti posisi, transformasi, dan flexbox yang putus asa */
  background-color: lightgoldenrodyellow; /* Warna optimisme */
  width: 100px;
  height: 100px;
  border: 2px solid green; /* Hijau berarti jalan! */
}
```

Dengan jari gemetar, dia menekan F5.

Layar berkedip. Dan `div` itu... sempurna. Tepat di tengah. Vertikal. Horizontal. Stabil. Solid. Indah dalam kesederhanaannya.

Pada saat yang sama, suara dari laptop Agnes berubah menjadi statis, lalu hening. Agnes mengerjap. "Lho? Kok berhenti? Padahal baru mau ketahuan siapa yang mencuri resep rahasia pecel lele temporal..."

Di ruangan itu, bingkai foto kembali lurus. Pandangan Budi jernih. Tumpukan majalah kembali acak-acakan seperti semula. Semuanya kembali normal.

Budi bersandar di kursinya, lega tapi juga sedikit bingung. Apakah dia baru saja menyelamatkan struktur realitas lokal dengan menggunakan `display: grid`? Atau apakah dia hanya terlalu banyak minum kopi dan kurang tidur? Dia mungkin tidak akan pernah tahu pasti.

Yang jelas, `div` itu akhirnya berada di tengah. Dan untuk seorang *developer* web, terkadang, itulah satu-satunya kemenangan yang penting. Setidaknya sampai masalah *browser compatibility* muncul.

---
**Illustration:** "A frazzled programmer staring wide-eyed at a computer screen showing a perfectly centered square element (`div`), while behind him, objects in his messy apartment (a crooked picture frame, a leaning stack of magazines, a slightly blurry lampshade) are visibly snapping back into normal alignment. His roommate on the couch looks confused as her laptop screen playing a cheesy sci-fi show suddenly shows static. The overall mood is comedic panic mixed with relief, rendered in a slightly exaggerated cartoon style."