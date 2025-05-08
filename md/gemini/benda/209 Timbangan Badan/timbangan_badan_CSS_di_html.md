# Kode Berat Badan Digital

## Ketika Angka Butuh Gaya

Baskoro menatap benda pipih mengkilap di lantai kamar mandinya dengan tatapan yang biasanya hanya ia tujukan pada formulir pajak atau kucing tetangga yang hobi menandai wilayah di kesetnya. Benda itu adalah timbangan badan digital terbaru, seri "QuantumWeigh 5000", yang brosurnya menjanjikan akurasi hingga level sub-atomik dan konektivitas *cloud* yang bisa memprediksi berat badan Anda minggu depan berdasarkan fase bulan dan harga saham ikan teri.

Masalahnya, setelah Baskoro dengan hati-hati menginjak platform kaca dingin itu, layar LCD canggihnya tidak menampilkan angka berat badan yang ia antisipasi (atau, lebih tepatnya, yang ia takuti). Sebaliknya, layar itu berkedip menampilkan pesan kriptik: `ERR_STYLE_NOT_APPLIED`.

"Gaya apa?" gumam Baskoro. "Aku sudah pakai piyama terbaikku. Memangnya timbangan ini punya standar *fashion*?"

Ia mengambil buku manual setebal kamus saku, yang sampulnya bertuliskan "Panduan Singkat QuantumWeigh 5000: Ketika Berat Bertemu Bit". Isinya, alih-alih diagram dan instruksi sederhana, malah tampak seperti gabungan naskah filsafat eksistensial dan dokumentasi teknis perangkat lunak beta. Di halaman 42, di bawah sub-judul `<section id="display-config">`, ia menemukan petunjuknya.

Ternyata, untuk "menjamin pengalaman pengguna yang optimal dan personalisasi data biometrik", QuantumWeigh 5000 mengharuskan pengguna untuk mendefinisikan sendiri *Cascading Style Sheet* (CSS) untuk menampilkan angka berat badan pada elemen dengan ID `#beratBadan`. Manual itu bahkan menyertakan contoh kode:

```css
#beratBadan {
  font-family: 'Arial', sans-serif;
  font-size: 48px;
  color: #333;
  text-align: center;
  padding: 10px;
}
```

"Aku harus menulis kode... untuk melihat berat badanku?" Baskoro merasa dunia mulai kehilangan koherensinya. Ini seperti harus mengisi formulir persetujuan rangkap tiga hanya untuk membuka sekaleng sarden.

## Eksperimen Gaya Berat

Dengan enggan, Baskoro mengunduh aplikasi pendamping QuantumWeigh, yang antarmukanya mirip editor teks tahun 90-an. Ia menyalin-tempel kode contoh dari manual. Setelah menekan tombol "Terapkan Style & Ukur Ulang", ia kembali menginjak timbangan.

*Voila!* Angka muncul: 87.3 kg.

"Akhirnya!" seru Baskoro. Tapi kemudian ia berpikir, "Tunggu, 87.3? Kemarin kan sekitar 85?" Mungkinkah CSS mempengaruhi akurasi?

Rasa ingin tahu, dicampur sedikit masokisme digital, mendorongnya bereksperimen. Bagaimana jika ia mengubah `font-weight`? Ia menambahkan `font-weight: bold;`.

Saat ia menimbang lagi, angka yang muncul adalah 89.1 kg. Anehnya, Baskoro *merasa* sedikit lebih padat, seolah gravitasi tiba-tiba lebih tertarik padanya.

"Oke, ini aneh," pikirnya. Ia mencoba properti lain. `font-style: italic;` membuat angka menjadi 87.0 kg dan ia merasa sedikit... miring? `color: blue;` tidak mengubah angka, tapi ia merasa sedikit lebih tenang. `opacity: 0.5;` menampilkan 87.3 kg lagi, tapi angkanya tampak pudar, dan Baskoro merasa agak tembus pandang, seolah ia bisa melihat pola keramik lantai melalui jempol kakinya.

Ini gila. Timbangan ini tidak hanya menampilkan berat badan; ia tampaknya *menafsirkan* CSS sebagai instruksi fisika kuantum untuk realitas lokal di sekitar platform timbangan.

## Kode Pelangsing yang Merusak

Merasa seperti ilmuwan gila di laboratorium kamar mandinya, Baskoro menjelajahi forum online QuantumWeigh (yang, tentu saja, memerlukan langganan premium untuk fitur pencarian). Di sebuah utas berjudul "CSS Hacks untuk Tubuh Ideal (Secara Visual)", ia menemukan sebuah *snippet* kode yang diposting oleh pengguna bernama `PixelPerfectPete`.

```css
#beratBadan {
  /* Kode lama di-comment */
  /* font-family: 'Arial', sans-serif; */
  /* font-size: 48px; */
  /* color: #333; */
  /* text-align: center; */
  /* padding: 10px; */

  /* Kode baru ajaib! */
  transform: scale(0.8);
  margin-top: -20px; /* Biar kelihatan lebih tinggi ramping */
  font-family: 'Helvetica Neue', sans-serif; /* Font modern = lebih ringan */
  color: lightgreen !important; /* Warna sehat! */
  transition: all 0.5s ease-in-out; /* Efek halus */
}
```

Komentar di bawahnya penuh pujian: "Wow! Angkaku turun 10kg!", "Aku terlihat jauh lebih baik di layar timbangan!", "Terima kasih, Pete! Aku sekarang bisa makan kue tanpa rasa bersalah... selama aku menimbang dengan kode ini."

Tergoda oleh janji angka yang lebih bersahabat, Baskoro menyalin kode itu ke aplikasinya. Ia menambahkan satu baris lagi untuk memastikan: `border: 1px dashed green; /* Tanda sehat! */`. Ia menekan "Terapkan Style & Ukur Ulang" dengan jantung berdebar.

Ia naik ke timbangan. Angka yang muncul berkilauan hijau muda, sedikit lebih kecil, dan tampak bergeser ke atas: 71.2 kg.

"TUJUH PULUH SATU KOMA DUA?!" Baskoro hampir melompat kegirangan. Tapi kemudian ia merasakannya. Sensasi aneh menjalari tubuhnya. Piyamanya terasa longgar. Ia merasa... lebih ringan. Secara harfiah. Seolah densitas tulangnya baru saja di-refaktor.

Ia berlari ke cermin. Wajahnya tampak sedikit lebih tirus. Perutnya? Mungkin sedikit lebih rata. Apakah ini efek plasebo? Atau apakah CSS itu benar-benar... mengubahnya?

Panik mulai merayap. Ini terlalu bagus untuk jadi kenyataan, yang biasanya berarti ada *bug* tersembunyi. Ia buru-buru membuka aplikasi untuk mengembalikan CSS ke *default*. Tapi aplikasi menampilkan pesan error baru: `ERR_STYLE_OVERRIDE_FAILED: !important rule locked`.

Properti `!important` pada `color: lightgreen` yang ditambahkan Pete, atau mungkin `border` hijau putus-putus yang ia tambahkan sendiri, entah bagaimana telah mengunci *style* tersebut secara permanen di *firmware* timbangan. Manual halaman 157 (di bagian `<troubleshooting>`) menyebutkan ini sebagai "Fitur Keamanan Konsistensi Data", yang terdengar sangat birokratis untuk "Anda terjebak selamanya".

Baskoro kini secara resmi memiliki berat badan 71.2 kg menurut satu-satunya alat ukur yang tampaknya memiliki otoritas atas fisika lokalnya. Ia merasa ringan, sedikit melayang, dan sangat bingung. Apakah ia baru saja menemukan cara diet paling aneh di alam semesta? Atau apakah ia baru saja merusak realitas pribadinya dengan beberapa baris kode gaya?

Ia menatap timbangan itu lagi, yang kini menampilkan angka 71.2 kg dengan bangga dalam kotak hijau putus-putus. Sebuah pikiran terlintas: apa yang akan terjadi jika ia mencoba `display: none;`? Akankah ia menghilang begitu saja? Ia memutuskan untuk tidak mencobanya. Untuk saat ini, setidaknya. Mungkin setelah sarapan. Yang mungkin terasa sangat ringan.

---
**Illustration:** "A slightly panicked man in pajamas standing next to a sleek digital bathroom scale. The scale's display shows a ridiculously low weight number styled like a website element with a green dashed border around it (like CSS `border: 1px dashed green;`). Tiny, whimsical code snippets (`font-weight: bold;`, `opacity: 0.5;`, `transform: scale(0.8);`) float around the scale like confused digital ghosts. The man looks bewildered, holding a thick manual titled 'QuantumWeigh 5000' that looks absurdly complex. The overall mood is comedic and surreal."