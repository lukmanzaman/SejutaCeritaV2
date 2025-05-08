# Seni Berdamai dengan CSS yang Tak Pernah Konsisten

### Pagi yang Bermula dengan Sebuah Garis Horizontal

Adalah sebuah pagi yang penuh optimisme ketika Ardi, seorang desainer web semi-pemula, memutuskan untuk "akhirnya membereskan CSS di proyek ini". Sejujurnya, proyek itu sudah melibatkan lebih dari 2000 baris CSS, 17 file terpisah, dan—anehnya—empat varian `font-weight` yang semuanya dimulai dari angka 300 dan entah bagaimana berakhir di 950. Tidak ada yang tahu bagaimana itu terjadi, tapi semua orang di tim setuju untuk tidak membahasnya.

Ardi, dengan secangkir kopi yang aromanya lebih menyerupai puing-puing kayu bakar daripada biji kopi asli, memulai hari dengan membuka file `style.css`. Hal pertama yang dia lihat adalah komentar di bagian atas dokumen: 

```css
/* Jangan sentuh bagian ini, PENTING!!! */
```

Komentar itu telah ada di sana sejak proyek ini dimulai dua tahun lalu, dan tidak seorang pun di tim yang tahu siapa yang menulisnya. Ada desas-desus bahwa itu ditulis oleh mantan desainer yang kini telah beralih profesi menjadi peternak lebah setelah mengalami kehancuran mental akibat konflik antara `float` dan `position: absolute`.

### Pertemuan dengan Kegilaan Margin

Ardi memutuskan untuk memulai dari masalah yang tampaknya kecil: margin yang tidak konsisten di header situs. Beberapa elemen memiliki margin 20px, sementara yang lain memiliki margin -5px, dan yang lebih aneh, ada satu elemen yang memiliki margin `auto`, tetapi hanya di sisi kiri. Ketika Ardi mencoba menelusuri asal-usul margin tersebut, dia menemukan bahwa itu didefinisikan dalam file CSS yang bernama `weird_styles.css`. File itu berisi kode berikut:

```css
header h1 {
  margin: calc(10px - 3%);
}
```

Ardi mencoba memahami logika di balik margin ini, tetapi semakin dia berpikir, semakin dia merasa seperti sedang membaca puisi eksistensial yang ditulis oleh seorang programmer yang terlalu banyak minum teh jahe. Dia memutuskan untuk mengganti semuanya menjadi margin 15px yang konsisten. Hasilnya? Seluruh tata letak situs langsung hancur, dengan elemen-elemen yang tampaknya mencoba melarikan diri dari layar.

"Baiklah, tenang," gumam Ardi sambil menghela napas. "Kita hanya perlu memahami alurnya."

### CSS: Seni yang Tidak Pernah Menghormati Logika

Dalam upayanya untuk memahami alur tersebut, Ardi menemukan bahwa masalah sebenarnya bukan pada margin, melainkan pada `display: flex` yang diterapkan pada elemen induk. Tapi kemudian, dia menemukan sesuatu yang lebih aneh: ada sebuah aturan CSS yang tampaknya mencoba mensimulasikan gravitasi.

```css
div.gravity {
  animation: fall 2s infinite linear;
}

@keyframes fall {
  0% { transform: translateY(0); }
  100% { transform: translateY(100px); }
}
```

"Apa gunanya ini?" tanya Ardi kepada dirinya sendiri, sebelum menyadari bahwa tidak ada yang benar-benar tahu kenapa kode tersebut ada di sana. Satu-satunya petunjuk adalah komentar di atasnya:

```css
/* Inspirasi dari Isaac Newton */
```

Ardi mulai bertanya-tanya apakah mungkin CSS ini adalah hasil dari semacam eksperimen seni digital yang tidak pernah selesai.

### Berkompromi dengan Kekacauan

Setelah berjam-jam mencoba memperbaiki margin, padding, dan tata letak secara keseluruhan, Ardi akhirnya mencapai kesimpulan bahwa CSS tidak pernah dimaksudkan untuk dipahami sepenuhnya. Ini adalah seni, bukan sains. Pada titik ini, dia mulai membandingkan CSS dengan hubungan manusia. Tidak peduli seberapa keras Anda mencoba memahami seseorang, selalu ada bagian dari mereka yang tetap menjadi misteri.

Jadi, Ardi memutuskan untuk berdamai dengan CSS. Dia menulis aturan baru:

```css
/* Mari kita hidup berdampingan */
body {
  background-color: lightpink;
  margin: 0 auto;
}
```

Dan dia memutuskan untuk membiarkan margin-marging aneh itu tetap ada, karena, pada akhirnya, mungkin itulah yang membuat situs ini unik. Dunia web tidak membutuhkan kesempurnaan; dunia web membutuhkan karakter.

### Epilog: Melanjutkan Hidup

Ketika sore tiba, Ardi menutup laptopnya dan memutuskan untuk memesan makanan dari restoran favoritnya. Dia membuka situs restoran itu, dan—ironisnya—dia menemukan bahwa header situs mereka juga memiliki margin yang tidak konsisten. Dia tersenyum kecil dan memikirkan bagaimana, di dunia yang kacau ini, mungkin margin yang tidak masuk akal adalah satu-satunya hal yang benar-benar konsisten.

---

**Ilustration:** "a tired web designer sitting at a desk, staring in disbelief at a laptop screen filled with chaotic CSS code, with coffee mugs piling up around him and a sticky note on the wall saying 'Don't touch, important!'"