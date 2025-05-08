# Proklamasi Piksel di Papan Batu

## Bab Satu: Dimensi yang Salah, atau Hanya Senin Pagi?

Budi Santoso menatap papan tulis itu dengan tatapan nanar yang biasanya hanya ia simpan untuk kode JavaScript yang menolak bekerja setelah pukul tiga pagi. Papan tulis ini bukan sekadar papan tulis. Benda ini adalah sebuah monolit hitam legam yang menguasai hampir seluruh dinding depan kelas XI-IPA-Gamma-Minus (nama kelas yang, menurut kepala sekolah, "mencerminkan potensi kuantum siswa yang belum terukur"). Ukurannya masif, permukaannya halus seperti obsidian yang dipoles oleh generasi guru yang putus asa, dan baunya samar-samar seperti kapur, debu kosmik, dan sedikit penyesalan.

Masalahnya, Budi adalah seorang *web developer*. Spesialisasinya adalah membuat dunia digital yang indah dan fungsional menggunakan HTML, CSS, dan kafein dalam dosis masif. Pekerjaan terakhirnya adalah merancang ulang *interface* untuk aplikasi kencan bagi para penggemar perangko langka. Tapi karena serangkaian kesialan yang melibatkan seekor tupai, kabel fiber optik utama kota, dan kesalahpahaman fatal mengenai definisi "pekerjaan lepas", Budi kini mendapati dirinya berdiri di depan kelas ini, ditugaskan mengajar "Dasar-Dasar Desain Antarmuka Digital" dengan alat bantu berupa lempengan batu tulis raksasa dan sekotak kapur berwarna pastel yang tampak mencurigakan.

"Baiklah, anak-anak," Budi memulai, suaranya bergetar sedikit, entah karena gugup atau karena efek samping kopi instan tiga-ribuan yang ia tenggak tadi. "Hari ini kita akan belajar tentang CSS. Cascading Style Sheets. Ini... ini adalah cara kita membuat halaman web... *cantik*." Ia mengambil kapur putih dan menulis `<div id="wadah_utama">` di papan tulis dengan gaya tulisan tangan yang lebih cocok untuk resep dokter.

Seorang murid di barisan depan, yang rambutnya ditata menyerupai sarang burung gereja yang baru terkena angin puting beliung, mengangkat tangan. "Pak, bukannya itu kode buat komputer?"

"Tepat sekali, Nak..." Budi melirik daftar nama. "...Rahmat."
"Tapi ini kan papan tulis, Pak. Bukan komputer."
"Ah, ya. Betul. Sangat jeli, Rahmat. Sangat... analog." Budi berusaha tersenyum, tapi hasilnya lebih mirip orang yang baru saja menggigit lemon utuh. "Anggap saja papan tulis ini... adalah *browser* kita. Dan kapur ini... adalah *kode* kita."

Keheningan yang canggung menyelimuti ruangan. Hanya suara dengungan samar dari lampu neon di langit-langit dan bunyi Rahmat mengunyah permen karet dengan semangat seorang filsuf yang memecahkan teka-teki alam semesta.

## Bab Dua: Ketika `margin: auto;` Benar-Benar Bekerja

Budi memutuskan untuk mengabaikan keraguan eksistensial Rahmat dan melanjutkan. "Mari kita buat sebuah kotak. Di CSS, kita bisa melakukannya seperti ini." Ia mengambil kapur merah dan dengan hati-hati menggambar persegi panjang di tengah tulisan `<div id="wadah_utama">`. Lalu, di bawahnya, ia menulis:

```css
#wadah_utama {
  width: 300px; /* Anggap saja 30 cm */
  height: 100px; /* 10 cm lah ya */
  border: 2px solid red; /* Nah, ini sudah saya gambar */
}
```

"Lihat?" kata Budi, sedikit terlalu antusias. "Dengan CSS, kita bisa mengatur lebar, tinggi, dan bahkan memberikan batas pada elemen kita!"

Saat itulah hal aneh pertama terjadi. Garis merah yang digambar Budi dengan kapur tiba-tiba tampak... lebih tegas. Lebih solid. Hampir seperti *benar-benar* bingkai merah setebal 2 piksel (atau ukuran kapur yang setara) yang menempel di permukaan papan tulis. Budi mengerjap. Mungkin hanya efek cahaya neon.

Ia melanjutkan, mencoba menjelaskan konsep `padding` dan `margin`. "Kalau `padding` itu ruang di *dalam* batas, seperti... seperti udara di dalam balon. Kalau `margin` itu ruang di *luar* batas, seperti jarak aman dari teman sebangku yang bau kaus kaki." Ia mengambil kapur biru dan menulis:

```css
#wadah_utama {
  /* ... properti sebelumnya ... */
  padding: 10px; /* 1 cm di dalam */
  margin: 20px auto; /* 2 cm atas-bawah, tengah otomatis */
}
```

Dan di sinilah logika mulai melentur seperti spageti yang terlalu matang. Tulisan `<div id="wadah_utama">` yang berada di *dalam* kotak merah itu tiba-tiba bergeser sedikit ke dalam, seolah-olah ada gaya tak terlihat yang memberinya ruang napas 1 cm dari tepi merah. Lebih aneh lagi, seluruh kotak merah beserta isinya melayang pelan ke tengah papan tulis secara horizontal, berhenti tepat di posisi tengah yang presisi. Persis seperti efek `margin: auto;`.

Budi membeku. Kapur biru terlepas dari jemarinya dan jatuh ke lantai dengan bunyi 'klik' yang bergema mengerikan di keheningan kelas. Murid-murid mulai berbisik. Rahmat berhenti mengunyah permen karet.

"Pak," kata seorang siswi berkacamata tebal dari barisan belakang, "Papan tulisnya gerak sendiri."

"Tidak, tidak," bantah Budi cepat, mencoba mengendalikan kepanikannya. "Itu... itu hanya ilusi optik. Efek... efek kapur baru. Mungkin mengandung... fosfor?" Penjelasannya terdengar lemah bahkan di telinganya sendiri.

## Bab Tiga: Debugging Realitas dengan Kapur Warna-Warni

Semangat ilmiah (atau mungkin keputusasaan murni) mengambil alih Budi. Jika papan tulis ini merespons CSS, sejauh mana kemampuannya? Ia mengambil kapur kuning.

```css
#wadah_utama {
  /* ... properti sebelumnya ... */
  background-color: yellow;
  border-radius: 15px; /* Bikin sudutnya melengkung */
}
```

Seketika, area di dalam kotak merah itu berubah menjadi kuning pucat yang solid. Bukan sekadar arsiran kapur, tapi warna kuning homogen yang mengisi seluruh ruang. Dan sudut-sudut kotak merah itu... melengkung! Membulat dengan radius yang tampak persis seperti 15 piksel imajiner.

Kelas menjadi gempar. Beberapa siswa mengeluarkan ponsel untuk merekam, yang lain hanya melongo. Rahmat tampak sedang mempertimbangkan kembali seluruh pandangannya tentang realitas.

"Oke, tenang, tenang!" seru Budi, meskipun ia sendiri jauh dari tenang. Ia merasa seperti berada di dalam episode *Twilight Zone* yang ditulis oleh programmer front-end yang frustrasi. "Mari kita coba sesuatu yang lebih... canggih."

Ia menghapus semua tulisan CSS sebelumnya (menghapusnya terasa aneh, seperti meng-undo perubahan di dunia nyata) dan menulis kode baru dengan kapur hijau:

```css
body { /* Anggap seluruh papan tulis ini body */
  display: flex;
  justify-content: space-around;
  align-items: center;
  height: 100vh; /* Setinggi papan tulis ini */
}

.kotak_anak {
  width: 50px;
  height: 50px;
  background-color: green;
}
```

Lalu, ia menggambar tiga kotak hijau kecil di bagian atas papan tulis, memberinya 'kelas' `.kotak_anak` dengan tulisan kapur putih di dalamnya.

Sesuai dengan perintah `display: flex`, ketiga kotak hijau itu seketika melompat dari posisi awalnya. Mereka menyebar secara horizontal, menjaga jarak yang sama satu sama lain (`justify-content: space-around`), dan secara vertikal mereka menempatkan diri tepat di tengah-tengah ketinggian papan tulis (`align-items: center`). Papan tulis itu kini tampak seperti *layout* Flexbox yang sempurna, dihidupkan dengan kapur dan fisika yang meragukan.

"Ini... ini tidak mungkin," gumam Budi. Ia teringat sesuatu yang dikatakan petugas kebersihan sekolah pagi itu, Pak Bejo, seorang pria tua dengan tatapan mata yang bijaksana dan hobi sampingan membaca jurnal fisika kuantum. Pak Bejo sempat mengeluh bahwa papan tulis di kelas XI-IPA-Gamma-Minus itu "agak sensitif terhadap frekuensi resonansi tertentu" setelah insiden tumpahnya "cairan pembersih eksperimental" minggu lalu. Mungkinkah?

## Bab Empat: Ketika `display: none;` Menjadi Terlalu Literal

Budi, kini terbawa oleh arus absurditas, memutuskan untuk melakukan tes terakhir. Tes yang paling berbahaya. Ia mengambil kapur hitam, kapur yang warnanya sama dengan papan tulis itu sendiri. Tangannya sedikit gemetar saat menulis properti CSS pamungkas:

```css
#wadah_utama { /* Kita kembalikan kotak merah tadi */
  width: 100px;
  height: 100px;
  background-color: red;
  margin: 50px auto;
  display: none; /* Yang ini nih... */
}
```

Ia menggambar lagi kotak merah di tengah papan tulis. Kotak itu muncul, berwarna merah solid, berukuran 10x10 cm, tepat di tengah. Lalu, ia menambahkan baris terakhir itu: `display: none;`.

Untuk sesaat, tidak terjadi apa-apa. Lalu, dengan suara 'plop' yang lembut dan anti-klimaks, kotak merah itu lenyap. Bukan terhapus, tapi lenyap begitu saja dari keberadaan visual. Seolah-olah properti CSS itu telah merobeknya dari realitas papan tulis.

Budi menatap ruang kosong tempat kotak merah itu tadinya berada. Keheningan total menyelimuti kelas. Bahkan Rahmat pun tampak kehilangan nafsu mengunyah.

"Baiklah, anak-anak," kata Budi akhirnya, suaranya serak. "Saya rasa... pelajaran hari ini cukup sampai di sini. Mungkin... mungkin untuk pekerjaan rumah, coba kalian... jangan pikirkan ini terlalu keras."

Ia berbalik, mengemasi tasnya dengan tergesa-gesa, menghindari kontak mata dengan papan tulis yang kini terasa mengawasinya dengan kecerdasan batu tulis yang dingin dan penuh perhitungan. Saat ia melangkah keluar kelas, ia bersumpah mendengar suara samar dari arah papan tulis, seperti gesekan kapur yang membentuk sintaks aneh: `<!-- Ada yang punya kopi? -->`. Mungkin ia hanya terlalu lelah. Atau mungkin tidak. Yang jelas, karirnya sebagai guru pengganti sepertinya akan jauh lebih menarik daripada yang ia bayangkan.

---
**Illustration:** "A panicked web developer in a cheap suit standing before a giant, ominous black chalkboard in a dilapidated classroom. The chalkboard is physically manifesting CSS properties: a bright red box with perfectly rounded corners floats in the center (`border-radius: 15px;`), three small green squares are evenly spaced horizontally and centered vertically (`display: flex; justify-content: space-around; align-items: center;`), and faint yellow color fills another section (`background-color: yellow;`). Chalk dust floats mystically. A few bored-looking students in messy uniforms watch, one recording with a phone, another resembling a startled owl."