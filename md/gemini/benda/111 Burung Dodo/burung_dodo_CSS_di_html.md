# Kode Kadaluwarsa dan Bulu Burung

## Ketika Div Melayang Tak Tentu Arah

Barnaby Huckle menatap layar monitornya dengan intensitas yang biasanya hanya diperuntukkan bagi reaktor nuklir yang bocor atau episode terakhir serial detektif yang sangat rumit. Di hadapannya, sebuah mahakarya desain web—atau lebih tepatnya, bencana—sedang berproses. Elemen-elemen halaman itu tampak saling membenci. Teks tumpang tindih dengan gambar, tombol melayang entah ke mana seolah mencari kebebasan di luar batas `<body>`, dan sebuah footer dengan gagah berani menyatakan dirinya sebagai header baru. Semua ini gara-gara CSS. Cascading Style Sheets. Sebuah nama yang terdengar begitu anggun untuk sesuatu yang jelas-jelas dirancang oleh komite yang sedang mabuk teh kamomil.

Klien Barnaby, seorang pria bernama Tuan Witherbottom yang memiliki bisnis menjual peluit anjing ultrasonik secara eksklusif kepada pensiunan pemain klarinet, menginginkan situsnya "memiliki nuansa modern abad ke-19". Sebuah permintaan yang kontradiktif, tentu saja, tapi Barnaby dibayar bukan untuk mempertanyakan logika klien, melainkan untuk menerjemahkan keinginan absurd itu ke dalam kode yang (semoga) berfungsi. Masalah utamanya terletak pada sebuah `div` spesifik yang berisi testimoni pelanggan (yang semuanya terdengar mencurigakan mirip suara Tuan Witherbottom sendiri). `Div` ini menolak untuk tinggal di tempatnya.

Barnaby sudah mencoba segalanya: `position: relative;`, `position: absolute;`, `display: flex;`, bahkan `!important` yang ditambahkan dengan keputusasaan seorang alkemis yang mencoba mengubah timah menjadi keju. Tidak ada yang berhasil. `Div` itu tetap melayang seperti balon udara yang kehilangan penumpangnya. Frustrasi, Barnaby menggumamkan mantra para programmer: menghapus cache, me-restart browser, dan menatap langit-langit sambil bertanya-tanya tentang pilihan karirnya.

## Interupsi dari Masa Lampau

Saat itulah, di tengah keputusasaan yang dibumbui aroma kopi basi, sesuatu yang aneh terjadi. Dari sudut matanya, Barnaby menangkap gerakan. Bukan gerakan kursor atau notifikasi email, tapi gerakan fisik yang nyata di apartemennya yang sempit dan penuh tumpukan buku manual perangkat lunak usang.

Seekor burung. Bukan burung pipit atau merpati yang kadang tersesat ke balkon, tapi seekor burung gemuk, berwarna abu-abu kecokelatan, dengan paruh besar berkait dan ekspresi wajah yang menyiratkan kebingungan eksistensial permanen. Burung itu berjalan terhuyung-huyung, seperti turis yang salah naik kereta, dan berhenti di dekat kaki kursi Barnaby.

Barnaby mengerjap. Mungkin ini efek kurang tidur. Atau mungkin kopi tadi sudah melewati tanggal kedaluwarsa yang paling optimis sekalipun. Dia menoleh perlahan. Burung itu masih di sana, mematuk-matuk remah biskuit yang jatuh tadi pagi dengan antusiasme yang tidak pada tempatnya. Itu adalah Dodo. Seekor Dodo sungguhan. Di tengah apartemennya di lantai tiga.

"Oke," kata Barnaby pada dirinya sendiri, "Ini baru. Mungkin aku harus mengurangi konsumsi minuman berenergi rasa 'listrik statis'."

Dodo itu mengabaikannya, tampaknya lebih tertarik pada prospek remah lebih lanjut. Bagaimana mungkin seekor Dodo, makhluk yang secara definitif telah punah selama lebih dari tiga abad, muncul di ruang kerjanya? Apakah ini semacam metafora visual untuk kode yang sedang ia kerjakan? Kode yang sama punahnya dalam hal relevansi modern?

## CSS, Dodo, dan Teori Konspirasi Kode

Barnaby mencoba kembali fokus pada CSS-nya. Anehnya, setiap kali dia membuka file `style.css` yang bermasalah, Dodo itu tampak tertarik. Burung itu akan berhenti mematuk-matuk, berjalan mendekat ke monitor, dan memiringkan kepalanya seolah sedang membaca kode tersebut. Ketika Barnaby beralih ke file HTML atau Javascript, Dodo itu kehilangan minat dan kembali ke aktivitas favoritnya: terlihat bingung.

"Jangan bilang kau mengerti ini," gumam Barnaby pada burung itu. Dodo itu hanya mengeluarkan suara serak rendah, yang bisa diartikan sebagai "Tentu saja tidak, aku ini burung punah, apa yang kau harapkan?" atau mungkin hanya "Apakah ada remah lagi?".

Sebuah ide gila melintas di benak Barnaby. Mungkinkah Dodo ini... entah bagaimana... terkait dengan bug CSS-nya? Mungkinkah kehadirannya adalah manifestasi fisik dari kode yang rusak? Sebuah `glitch` dalam matriks realitas yang disebabkan oleh properti `float` yang salah tempat? Teori ini sama sekali tidak masuk akal, yang justru membuatnya terasa sangat mungkin dalam kondisi mental Barnaby saat ini.

Dia memutuskan untuk melakukan eksperimen. Dia mengetikkan properti CSS yang benar-benar omong kosong:
```css
.testimoni-menyebalkan {
  display: dodo-block !important;
  float: extinct;
  margin-left: mauritius;
}
```
Tidak terjadi apa-apa pada layout halaman web (selain membuatnya semakin kacau, jika itu mungkin). Namun, Dodo itu bereaksi. Burung itu mengepakkan sayapnya yang kecil dan tidak berguna dengan panik, berlari berputar-putar sejenak, lalu menabrak tumpukan majalah pemrograman lama.

"Menarik," pikir Barnaby. "Atau mengerikan. Tergantung sudut pandang."

Selama satu jam berikutnya, Barnaby terjebak dalam siklus aneh: mencoba memperbaiki CSS, mengamati reaksi Dodo, dan semakin yakin bahwa dia telah menemukan hubungan kausal antara burung prasejarah dan sintaks stylesheet. Dia bahkan mulai curiga bahwa Dodo itu secara aktif menyabotase usahanya, mungkin dengan memancarkan semacam "gelombang kebingungan kode" dari paruhnya.

## Pencerahan di Tengah Kekacauan Berbulu

Tepat ketika Barnaby hampir menyerah dan memutuskan untuk beralih profesi menjadi peternak alpaka (sebuah profesi yang tampaknya jauh lebih stabil secara logika), matanya menangkap sesuatu. Bukan pada Dodo, yang kini mencoba memakan kabel mouse-nya, tetapi pada baris kode HTML yang terkait dengan `div` sialan itu.

`<div class="testimoni-menyebalkan" id="testimoni Pelanggan Bahagia">`

Tunggu sebentar. `id="testimoni Pelanggan Bahagia"`. Ada spasi di dalam nilai `id`. Spasi! Dilarang keras dalam standar HTML yang waras! Itu ilegal! Itu seperti mencoba membayar pajak dengan kancing!

Dengan tangan gemetar karena campuran kafein dan adrenalin penemuan, Barnaby menghapus spasi itu, mengubahnya menjadi `id="testimoni-Pelanggan-Bahagia"`. Dia menyimpan file HTML itu, lalu beralih ke file CSS dan memastikan selector-nya cocok: `#testimoni-Pelanggan-Bahagia`. Dia me-refresh halaman.

Dan... berhasil. `Div` testimoni itu duduk manis di tempatnya, patuh seperti anak anjing yang baru dilatih. Teks tidak lagi tumpang tindih. Tombol-tombol kembali ke posisi semula. Footer tetap menjadi footer. Situs itu masih terlihat seperti mimpi buruk estetika abad ke-19, tapi setidaknya mimpi buruk yang terstruktur dengan benar.

Barnaby bersandar di kursinya, merasa lega sekaligus bodoh. Jadi, selama ini masalahnya adalah spasi sederhana dalam atribut `id` HTML? Bukan konspirasi CSS, bukan properti `float` yang jahat, dan jelas bukan burung Dodo punah yang muncul secara misterius di apartemennya.

Dia menoleh ke arah Dodo. Burung itu telah menyerah pada kabel mouse dan sekarang sedang menatap keluar jendela dengan tatapan kosong, seolah merenungkan makna keberadaannya yang singkat dan tidak mungkin. Kehadirannya sama sekali tidak ada hubungannya dengan bug CSS. Itu hanyalah... kebetulan yang sangat, sangat aneh. Sebuah lapisan absurditas ekstra di atas hari yang sudah cukup absurd.

"Jadi," kata Barnaby pada Dodo itu, "Kau hanya... di sini?"

Dodo itu menoleh, mengeluarkan bunyi serak lagi, lalu berjalan ke arah pintu depan dan mematuknya pelan, seolah ingin keluar. Barnaby mengangkat bahu. Hari ini sudah terlalu aneh untuk dipertanyakan lebih lanjut. Dia bangkit dan membuka pintu. Dodo itu berjalan keluar dengan gaya terhuyung-huyungnya yang khas, menuruni tangga darurat, dan menghilang dari pandangan. Mungkin kembali ke era mana pun ia berasal, atau mungkin hanya pergi mencari remah biskuit di apartemen sebelah.

Barnaby menutup pintu, kembali ke komputernya, dan mengirim email ke Tuan Witherbottom: "Masalah layout sudah teratasi. Penyebabnya sangat teknis dan melibatkan anomali kuantum sementara. Tagihan menyusul." Dia memutuskan lebih baik tidak menyebutkan soal burung itu. Beberapa bug lebih baik dibiarkan tidak terdokumentasi.

---
**Illustration:** "A bewildered-looking Dodo bird standing next to a messy desk where a frustrated programmer (Barnaby Huckle) is staring intensely at a computer screen displaying chaotic CSS code. The Dodo is curiously pecking at a stray semicolon on the floor near a spilled coffee mug. The overall style should be quirky and slightly cartoonish, capturing the absurdity of the situation."