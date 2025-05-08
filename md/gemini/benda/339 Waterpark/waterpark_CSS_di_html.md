# Kiamat Kecil di Kolam Digital

### Perkenalan Tirta Gemerlap yang (Agak Terlalu) Canggih

Pak Bambang, Manajer Operasional Waterpark Tirta Gemerlap, memandang mahakaryanya dengan dada membusung. Tirta Gemerlap bukanlah sekadar kumpulan kolam dan seluncuran; ia adalah simfoni air, klorin, dan, yang paling penting, *teknologi*. Setiap tetes air diatur oleh Sistem Kontrol Hidrolik Terintegrasi Canggih (SKHTC), sebuah keajaiban rekayasa yang, menurut brosur yang ditulis Pak Bambang sendiri, "menghadirkan pengalaman akuatik futuristik hari ini!"

Apa yang tidak disebutkan dalam brosur (karena Pak Bambang sendiri tidak begitu paham, dan lebih suka tidak memikirkannya) adalah bahwa otak di balik SKHTC ini, dalam sebuah keputusan desain yang hanya bisa dijelaskan oleh terlalu banyak minum kopi luwak dan membaca manual pemrograman C++ terbalik, pada dasarnya adalah *browser web*. Ya, sebuah peramban yang dimodifikasi habis-habisan, di mana *layout* aliran air, tekanan pompa, bahkan pola ombak di kolam tsunami buatan, diatur menggunakan sesuatu yang disebut… Cascading Style Sheets, atau CSS. Pendiri Tirta Gemerlap, seorang jenius eksentrik bernama Profesor Edhi "Air" Wibowo (yang kini menikmati masa pensiunnya dengan beternak ubur-ubur berpendar di pulau yang dirahasiakan lokasinya), percaya bahwa ini adalah puncak efisiensi. "Mengatur air itu seperti mengatur elemen di halaman web, Bambang," katanya dulu, "tinggal atur `margin`, `padding`, dan sesekali `float`!" Pak Bambang hanya mengangguk sopan, sambil diam-diam bertanya-tanya apakah `float` ada hubungannya dengan pelampung bebek.

### Hari Ketika Air Menolak Fisika Dasar

Hari itu dimulai seperti biasa. Matahari bersinar cerah, bau samar kaporit menguar di udara, dan teriakan riang anak-anak (serta beberapa orang dewasa yang lupa umur) mulai memenuhi Tirta Gemerlap. Pak Bambang menyesap kopinya, puas. Semuanya berjalan sesuai *layout*… sampai tidak lagi.

Laporan pertama datang dari Seluncuran Tornado Maut. Pengunjung meluncur ke atas, bukan ke bawah. Mereka menjerit, tapi bukan karena kesenangan, melainkan karena menentang gravitasi dengan cara yang sangat tidak menyenangkan dan basah. Pak Bambang awalnya mengira itu hanya keluhan berlebihan dari pengunjung yang takut ketinggian, sampai ia melihatnya sendiri: air di seluncuran itu tampak seperti salmon yang ber миграси melawan arus, tapi dengan kecepatan yang jauh lebih mengkhawatirkan.

Kemudian, Kolam Ombak Tenang tiba-tiba berubah menjadi Kolam Kode Error 404. Secara harfiah. Pola ombak yang biasanya lembut dan berirama kini membentuk serangkaian angka "404" raksasa yang bergulung-gulung menuju pantai buatan, seolah-olah lautan digital sedang mengalami *page not found*. Air Mancur Pelangi Berdansa, yang biasanya menyemprotkan air dengan anggun mengikuti irama musik klasik lembut, kini bergerak liar mengikuti hentakan remix dangdut koplo terbaru, padahal sistem audionya mati total. Tirta Gemerlap berubah dari surga akuatik menjadi pameran instalasi seni surealis yang gagal total.

### Investigasi Tingkat Pipa Bocor dan Piksel Pecah

Pak Bambang, yang wajahnya kini sepucat handuk bekas pakai, segera memanggil dua orang kepercayaannya. Pertama, Budi, kepala teknisi IT merangkap ahli perpipaan darurat, seorang pria pasrah yang selalu membawa obeng dan teori konspirasi tentang tikus mutan yang menggerogoti kabel fiber optik. Kedua, Susi, *frontend developer* junior yang baru tiga minggu bekerja, direkrut untuk "mempercantik tampilan layar informasi" tapi kini tampak seperti akan menghadapi debug terburuk dalam hidupnya.

"Bud! Sus! Ada apa ini?!" seru Pak Bambang, menunjuk ke arah Seluncuran Tornado Maut yang airnya masih setia melawan gravitasi. "Seluncurannya nggak mau *render* ke bawah! Kolamnya malah nampilin kode error! Air mancurnya… yah, lihat saja sendiri!"

Budi menggaruk kepalanya yang tidak gatal. "Mungkin ada gangguan medan elektromagnetik dari satelit cuaca baru, Pak? Atau tikus. Tikus-tikus itu makin pintar sekarang."

Susi, yang sejak tadi menatap ngeri pada layar monitor kontrol utama SKHTC yang menampilkan rentetan kode aneh, memberanikan diri. "Pak, Bu-Budi… saya rasa ini bukan tikus. Ini… ini sepertinya masalah CSS."

"CSS?" Pak Bambang mengernyit. "Apa itu? Semacam pembersih pipa baru? Saya sudah bilang pakai merek yang biasa!"

"Bukan, Pak," Susi mencoba menjelaskan dengan sabar, meskipun tangannya gemetar. "Cascading Style Sheets. Kode untuk mengatur tampilan… eh, *layout*… di sistem ini. Kayaknya ada yang salah di file `main_waterpark_style.css`."

Budi mendengus. "Ah, kode-kodean lagi. Paling juga salah titik koma. Coba di-*restart* saja sistemnya, Sus."

"Sudah, Bud! Nggak ngaruh! Ini lebih aneh. Kayak… kayak properti CSS-nya benar-benar ngatur airnya secara fisik," gumam Susi, lebih pada dirinya sendiri.

### Misteri Properti `overflow: visible`

Dengan izin setengah hati dari Pak Bambang (yang lebih khawatir soal potensi tuntutan hukum dari pengunjung yang terlempar ke atas), Susi mulai menyelami file `main_waterpark_style.css`. File itu adalah sebuah labirin kode yang ditinggalkan Profesor Edhi, penuh komentar aneh (`/* Kalau airnya kurang biru, coba tambahkan #007FFF langsung ke molekul H2O? */`) dan aturan-aturan yang tampak tidak masuk akal.

Lalu Susi menemukannya. Tersembunyi di antara ribuan baris kode, ada beberapa blok yang membuatnya merinding:

```css
#seluncuran-tornado-maut .pipa-utama {
  transform: rotate(180deg); /* Biar lebih menantang? Entahlah. Edhi - 2015 */
  /* Catatan Edhi 2016: Ternyata ini beneran muter airnya. Lucu juga. Jangan dihapus. */
}

#kolam-ombak-tenang::before {
  content: "404";
  font-family: 'Impact', 'Arial Black', sans-serif;
  font-size: 50vh; /* VH = Volume Hidrolik? Perlu dicek. */
  color: #FFFFFF;
  display: wave-block; /* Properti custom? Siapa yang bikin ini?! */
  animation: ombak-error 5s infinite linear;
}

#air-mancur-pelangi {
  water-flow-pattern: url('dangdut_koplo_beatmap.svg'); /* Ide dari mana ini??? */
  animation: joget-liar 1.5s infinite steps(4, end);
  /* Edhi 2017: Eksperimen sinkronisasi audio-hidrolik. Belum sempurna. Abaikan saja. */
}
```

"Ya Tuhan," bisik Susi. "Profesor Edhi… dia benar-benar menghubungkan properti CSS ke aktuator fisik waterpark!" Ternyata, komentar-komentar iseng itu bukanlah iseng. `transform: rotate(180deg)` benar-benar membalik aliran air di pipa utama seluncuran. `display: wave-block` adalah properti *custom* yang diprogram Profesor Edhi untuk mengaktifkan generator ombak sesuai `content` (yang diset "404"). Dan `water-flow-pattern` dengan nilai SVG beatmap dangdut koplo… yah, itu menjelaskan gerakan liar air mancur.

Susi mencoba menjelaskan temuannya pada Pak Bambang dan Budi. Pak Bambang hanya bisa melongo, tidak mengerti satu kata pun kecuali "Profesor Edhi" dan "masalah". Budi masih lebih curiga pada tikus, tapi mulai mengakui bahwa ini mungkin di luar jangkauan obengnya.

### Debugging dengan Ember dan Keyboard

"Oke, saya coba komentari baris `transform: rotate(180deg)` ini," kata Susi sambil mengetik dengan cepat.

*BYUUUR!*

Di luar jendela ruang kontrol, air di Seluncuran Tornado Maut tiba-tiba kembali normal dengan deras, menyebabkan beberapa petugas kebersihan yang sedang mencoba menyekop air ke atas jadi basah kuyup.

"Berhasil!" seru Susi.

"Sekarang coba yang ombak 404 itu!" perintah Pak Bambang, mulai sedikit antusias.

Susi menghapus blok `#kolam-ombak-tenang::before`.

*SPLASH!*

Ombak di kolam kembali tenang. Terlalu tenang. Airnya diam seperti cermin.

"Kok jadi nggak ada ombak sama sekali?" tanya Budi.

"Sepertinya generator ombaknya hanya bisa aktif lewat properti `display: wave-block` itu. Kalau dihapus, ya mati total," jelas Susi.

Mereka mencoba lagi dengan air mancur. Mengomentari baris `water-flow-pattern` menghentikan tarian liarnya, tapi juga mematikan semprotan airnya sama sekali. Mengutak-atik nilai `animation` hanya mengubah gaya jogetnya dari dangdut koplo menjadi cha-cha, lalu poco-poco, sebelum akhirnya macet total.

Proses debugging menjadi tontonan komedi tersendiri. Setiap perubahan CSS yang diketik Susi menghasilkan efek fisik instan di waterpark, kadang berhasil, kadang membuat masalah baru yang lebih aneh. Air di kolam anak tiba-tiba berubah jadi ungu (#800080) selama lima detik ketika Susi tak sengaja menekan Ctrl+S di blok kode yang salah. Sebuah ember nyaris mengenai kepala Pak Bambang ketika properti `position: absolute; top: -100px;` secara keliru diterapkan pada sistem katup darurat.

### Solusi Sementara yang Sama Absurdnya

Setelah berjam-jam penuh kepanikan, kopi basi, dan teriakan "AWAS AIR!", mereka berhasil mencapai kompromi. Seluncuran kembali normal. Kolam ombak dibiarkan tanpa ombak untuk sementara ("Kita sebut saja Kolam Refleksi Zen," usul Pak Bambang). Air mancur, setelah berbagai percobaan, berhasil diatur agar menari dengan gaya poco-poco yang relatif sopan; menghapus properti `animation` sama sekali ternyata memicu alarm kebakaran entah kenapa.

Pak Bambang, dengan kelegaan yang luar biasa, menepuk pundak Susi. "Kerja bagus, Sus! Kamu menyelamatkan Tirta Gemerlap!" Lalu ia menoleh ke Budi, "Bud, pastikan tidak ada tikus yang bisa mengakses keyboard Susi lagi."

Malam itu, Pak Bambang menulis laporan insiden: "Terjadi gangguan sistem minor pada SKHTC akibat fluktuasi voltase tak terduga yang mempengaruhi *layout* hidrolik. Masalah teratasi dengan kalibrasi ulang dan penyesuaian parameter operasional. Beberapa fitur ditingkatkan untuk pengalaman pengunjung yang lebih unik (contoh: Air Mancur Poco-Poco)."

Susi pulang dengan kepala pusing, mempertimbangkan ulang pilihan karirnya. Mungkin menjadi pawang ubur-ubur seperti Profesor Edhi tidak seburuk kedengarannya. Setidaknya ubur-ubur tidak diatur oleh CSS. Atau mungkin saja diatur? Ia bergidik ngeri membayangkannya.

---
**Illustration:** "A chaotic waterpark scene where water slides are flowing upwards, a wave pool is displaying giant '404' error messages made of water, and a fountain is erratically spraying water in sync with imagined frantic disco music. In the foreground, a stressed-out manager in a soaked uniform is yelling at a nervous young woman typing frantically on a laptop connected by absurdly long cables to a large water pipe, while a clueless technician beside them points accusingly at a small mouse running away. The style should be cartoonish and exaggeratedly absurd."