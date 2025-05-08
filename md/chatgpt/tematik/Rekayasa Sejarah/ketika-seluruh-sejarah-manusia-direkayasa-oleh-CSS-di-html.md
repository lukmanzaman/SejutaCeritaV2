# Sejarah Manusia yang Direkayasa dengan CSS

## Pendahuluan yang Tidak Perlu Tapi Tetap Ada

Di sebuah ruangan kecil yang gelap, di mana satu-satunya sumber cahaya adalah monitor komputer yang menyala redup, seorang pria bernama Dodi Duduk (ya, memang itu namanya) menatap kursor berkedip pada layar editor teks. Ia adalah seorang developer web freelance yang, karena alasan yang bahkan tidak dimengerti oleh dirinya sendiri, baru saja menerima pekerjaan paling aneh yang pernah ada: "Merekayasa ulang sejarah manusia menggunakan CSS."

Dodi bukanlah orang yang mudah terkejut. Dia pernah bekerja untuk klien yang meminta agar tombol "Submit" di form kontak mereka mengeluarkan suara "moooo" seperti sapi setiap kali diklik. Tapi proyek ini? Proyek ini adalah sesuatu yang lain. Kliennya, seorang pria misterius bernama Pak Joko Lazarus, mengklaim bahwa dia adalah "Admin Utama" dari realitas manusia. Dan bahwa CSS, seperti yang Dodi pelajari dengan cepat, bukan hanya alat untuk mendesain web. Oh, tidak. CSS adalah dasar dari keberadaan kita.

## Momen Aha di Tengah Kebingungan

"Jadi, biarkan saya memastikan saya mengerti ini," kata Dodi, mencoba terdengar profesional meskipun kepalanya berdenyut karena kebingungan. "Anda ingin saya menggunakan CSS untuk... apa, mengedit sejarah manusia?"

Pak Joko Lazarus mengangguk dengan tenang. "Betul sekali. Lihat, HTML adalah kerangka. Itu seperti tulang sejarah manusia. Tapi CSS? CSS adalah otot dan kulitnya. Itu yang memberikan gaya, warna, dan bahkan posisi sejarah di waktu dan ruang."

Dodi menggaruk kepalanya. Dia tidak yakin apakah ini adalah wawancara pekerjaan atau audisi untuk acara komedi surealis. Tapi dia terlalu penasaran untuk menolak.

"Jadi, misalnya," lanjut Pak Joko, "ketika kita berbicara tentang Perang Dunia II, itu sebenarnya hanya `<div class="perang-besar">` yang diberi properti `background-color: #000;` untuk membuat semuanya terasa suram dan gelap. Tentu saja, font-nya waktu itu adalah Times New Roman, karena, yah, tahun 1940-an."

## Rekayasa Sejarah Dimulai

Dodi akhirnya menerima proyek itu, karena, yah, tagihannya tidak akan membayar dirinya sendiri. Tugas pertamanya adalah "mendesain ulang" era Renaissance. Pak Joko menginginkan sesuatu yang lebih "muda dan segar." 

"Renaissance terlalu penuh dengan serif," kata Pak Joko, menunjuk ke layar laptop Dodi. "Ubah font default-nya menjadi Comic Sans."

"Comic Sans?" tanya Dodi, ngeri. "Itu akan menghancurkan seni dan sastra zaman itu!"

"Justru itu intinya," jawab Pak Joko dengan senyuman misterius.

Dodi mengetik dengan hati-hati:

```css
.renaissance {
  font-family: 'Comic Sans MS', cursive, sans-serif;
}
```

Ketika dia menekan tombol "Save," sesuatu yang luar biasa terjadi. Catatan sejarah Renaissance berubah di depan matanya. Leonardo da Vinci sekarang terlihat seperti seorang kartunis yang gagal, dan lukisan Mona Lisa entah bagaimana terlihat seperti meme buruk dari tahun 2009.

"Ini... ini gila," gumam Dodi. "Apakah saya baru saja menghancurkan seni?"

"Tentu saja," kata Pak Joko dengan nada santai. "Tapi lihat sisi baiknya. Sekarang semua orang tersenyum. Bahkan Mona Lisa lebih bahagia, bukan?"

## Ketika Sejarah Menjadi Lebih Responsif

Masalah berikutnya yang harus Dodi tangani adalah Zaman Es. "Terlalu dingin," kata Pak Joko. "Buat lebih hangat. Mungkin tambahkan properti `background-gradient`?"

"Gradien?" Dodi mengulang, mencoba memahami. "Anda ingin saya mengedit Zaman Es dengan gradien warna?"

"Ya, dan mungkin tambahkan sedikit efek hover untuk dinosaurus," tambah Pak Joko.

Dodi menghela napas panjang dan mulai mengetik:

```css
.zaman-es {
  background: linear-gradient(to bottom, #ffffff, #87CEEB);
  transition: 0.5s ease;
}
.zaman-es:hover .dinosaurus {
  transform: scale(1.1);
}
```

Ketika dia menyimpan file itu, sejarah berubah lagi. Zaman Es sekarang terlihat seperti iklan untuk resor musim dingin. Mammoth berbulu berjalan dengan santai di bawah langit biru cerah, dan dinosaurus, yang secara teknis tidak seharusnya ada di Zaman Es, mulai berpose seperti model runway.

"Ini benar-benar absurd," kata Dodi, menatap monitor.

"Tentu saja," jawab Pak Joko. "Tapi bukankah sejarah manusia selalu sedikit absurd?"

## Saat Semuanya Salah

Titik balik datang ketika Dodi mencoba "mendesain ulang" Abad Pertengahan. Dia berpikir bahwa menambahkan efek animasi akan membuat periode itu lebih menarik. Jadi dia menulis:

```css
.abad-pertengahan {
  animation: putar-pedang 2s infinite;
}
@keyframes putar-pedang {
  from {
    transform: rotate(0deg);
  }
  to {
    transform: rotate(360deg);
  }
}
```

Namun, dia lupa menambahkan batasan pada siapa animasi itu berlaku. Akibatnya, seluruh Abad Pertengahan mulai berputar seperti roda sepeda. Kastil, ksatria, bahkan meriam semuanya mulai berputar tanpa henti.

Pak Joko menatap layar dengan ketenangan yang aneh. "Yah, ini pasti akan membuat buku sejarah lebih menarik."

## Kesimpulan yang Tidak Memuaskan

Pada akhirnya, Dodi menyadari bahwa proyek ini tidak mungkin diselesaikan. Setiap perubahan CSS yang dia buat mengacaukan lebih banyak hal daripada yang diperbaiki. Sejarah manusia menjadi lebih seperti situs web yang tidak pernah selesai, penuh dengan bug dan placeholder teks "Lorem Ipsum."

"Jadi, bagaimana menurutmu?" tanya Pak Joko, menyesap kopi.

"Saya rasa," kata Dodi, "sejarah sebaiknya dibiarkan seperti apa adanya. Tidak dirancang ulang, tidak dioptimalkan, dan pasti tidak dikelola dengan CSS."

Pak Joko mengangguk dengan bijak. "Mungkin kau benar. Tapi hei, setidaknya kita tahu satu hal: Sejarah manusia adalah proyek open-source yang sangat, sangat buruk."

---

**Ilustration:** "a confused web developer sitting in front of a computer, while historical events are displayed as CSS code on the screen, with funny animations like knights and castles spinning."