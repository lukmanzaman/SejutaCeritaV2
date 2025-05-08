# Laporan Tata Letak Kalimat Merah Jambu

## Ketika Logika Digital Bertemu Tata Bahasa Analog

Budi menatap buku pelajaran Bahasa Inggris di hadapannya dengan ekspresi yang biasanya hanya terlihat pada orang yang baru saja diberitahu bahwa kucing kesayangannya sebenarnya adalah agen rahasia pemerintah yang menyamar. Buku itu, berjudul bombastis *"Fluent Futures: Mastering English the Modern Way"*, tampak seperti artefak dari masa ketika 'modern' berarti memiliki mesin faks. Isinya penuh dengan dialog kaku seperti "Halo, nama saya adalah Bambang. Saya adalah seorang murid," dan gambar-gambar orang tersenyum canggung sambil menunjuk benda-benda acak seperti garpu atau awan.

Masalahnya bukan hanya pada kekakuan konten buku tersebut. Masalah utamanya adalah Pak Suryono, guru Bahasa Inggris mereka yang baru, yang memiliki keyakinan teguh bahwa cara terbaik memahami struktur kalimat adalah melalui Cascading Style Sheets, atau CSS. Ya, CSS yang biasa digunakan untuk membuat halaman web tidak terlihat seperti bencana tipografi tahun 90-an.

"Perhatikan, anak-anak!" seru Pak Suryono sambil mengetuk-ngetukkan spidol ke proyektor yang menampilkan sebaris kode aneh di samping kalimat dari buku pelajaran. "Kalimat ini, 'The quick brown fox jumps over the lazy dog', secara struktural, adalah sebuah `<div>` utama. Mengerti?"

Keheningan. Hanya suara dengungan proyektor dan bunyi samar perut keroncongan dari sudut belakang kelas.

"Sekarang," lanjut Pak Suryono, tak terpengaruh oleh tatapan kosong murid-muridnya, "kata 'fox' dan 'dog' adalah elemen penting. Kita beri mereka `id`. Katakanlah `#subject-fox` dan `#object-dog`. Sementara 'quick' dan 'brown' adalah atribut dari si rubah, jadi kita bungkus dalam `<span>` dengan `class='adjective-description'`. Dan 'lazy', tentu saja, adalah `class='adjective-description'` untuk si anjing."

Budi mencoba mencernanya. Jadi, subjek dan objek adalah ID unik, sementara kata sifat adalah kelas yang bisa digunakan berulang? Kedengarannya... hampir logis, dengan cara yang sangat, sangat tidak logis.

"Tugas kalian minggu ini," Pak Suryono mengumumkan dengan semangat yang mengkhawatirkan, "adalah mengambil Dialog Bab 3, halaman 42, 'At the Fruit Stall', dan terapkan *styling* yang sesuai. Saya ingin semua kata benda buah (`noun.fruit`) memiliki `color: green;`, semua kata kerja transaksi (`verb.transaction`) diberi `font-weight: bold;`, dan pastikan ada `margin-bottom: 15px;` setelah setiap kalimat tanya (`sentence.interrogative`). Oh, dan beri `border: 1px dotted blue;` pada semua ekspresi kesopanan (`phrase.politeness`)."

Budi menatap Dialog Bab 3. Isinya kira-kira begini:
*Penjual:* Selamat pagi. Bolehkah saya membantu Anda? (`phrase.politeness`)
*Pelanggan:* Ya, tolong. (`phrase.politeness`) Saya ingin membeli (`verb.transaction`) beberapa apel (`noun.fruit`).
*Penjual:* Apel (`noun.fruit`) ini sangat manis. Berapa banyak yang Anda inginkan? (`sentence.interrogative`)
*Pelanggan:* Saya ambil lima apel (`noun.fruit`), tolong (`phrase.politeness`). Berapa harganya? (`sentence.interrogative`)
*Penjual:* Harganya sepuluh ribu rupiah.

Menerapkan aturan CSS Pak Suryono pada dialog ini terasa seperti mencoba mengecat awan menggunakan kuas gigi. Budi mulai mengetik di laptopnya, membayangkan kode CSS untuk tata bahasa Inggris.

```css
/* English Grammar Stylesheet v1.0 - by Suryono */
div.sentence {
  line-height: 1.6;
}

#subject-fox, #object-dog {
  text-decoration: underline;
}

span.adjective-description {
  font-style: italic;
  color: #888;
}

.noun\.fruit { /* Pak Suryono bersikeras menggunakan backslash untuk titik */
  color: green !important; /* Harus hijau, apapun yang terjadi! */
}

.verb\.transaction {
  font-weight: bold;
}

.sentence\.interrogative {
  margin-bottom: 15px;
  background-color: #f0f0f0; /* Tambahan dari Pak Suryono kemarin */
}

.phrase\.politeness {
  border: 1px dotted blue;
  padding: 2px;
}

/* Aturan tambahan yang muncul entah dari mana minggu lalu */
* {
  font-family: "Comic Sans MS", cursive, sans-serif !important;
}
```

Hasilnya adalah mimpi buruk tipografi. Kata "apel" menyala hijau terang, kata "membeli" menebal dengan gagah, kalimat tanya memiliki latar belakang abu-abu dan jarak aneh di bawahnya, dan frasa sopan santun seperti "tolong" dan "selamat pagi" terkurung dalam kotak biru putus-putus yang menyedihkan. Dan yang terburuk, semuanya ditulis dalam Comic Sans, berkat aturan `* { ... !important; }` yang ditambahkan Pak Suryono setelah membaca artikel blog tentang "font yang ramah".

## Kekacauan Kolateral Gaya Lembar

Kekacauan memuncak saat presentasi tugas. Rina, teman sekelas Budi, menampilkan hasil "styling" dialognya. Entah bagaimana, setiap kali kata "apel" muncul di layar, proyektor berkedip hijau sesaat. Ketika giliran Doni, yang salah menerapkan `margin` negatif pada kata kerja, kalimat-kalimatnya mulai tumpang tindih secara visual, menciptakan gumpalan teks yang tidak bisa dibaca.

Lalu tibalah giliran Budi. Ia sudah memeriksa kodenya berulang kali. Seharusnya aman. Ia menampilkan dialognya di layar. Awalnya tampak normal (dalam batas kewajaran metode Pak Suryono). Tapi ketika sampai pada baris "Saya ambil lima apel, tolong", sesuatu yang aneh terjadi. Kata "lima" tiba-tiba berubah warna menjadi merah muda terang dan mulai berkedip pelan.

"Apa itu?" tanya Pak Suryono, menyipitkan mata. "Saya tidak menetapkan aturan untuk angka, apalagi warna merah muda."

Budi panik. Ia memeriksa kodenya. Tidak ada `color: pink;` atau `animation: blink;`. Ia melihat kembali buku pelajarannya. Di halaman 42, tepat di bawah dialog, ada catatan kaki kecil yang hampir tak terlihat: "*Catatan: Dalam beberapa dialek regional, 'lima' terkadang diucapkan dengan intonasi yang lebih tinggi untuk penekanan.*"

"Pak," kata Budi ragu, "jangan-jangan... buku ini punya CSS tersembunyi?"

Pak Suryono tertawa. "Mana mungkin, Budi! Ini buku cetak!"

Tapi kemudian ia terdiam, mengingat sesuatu. "Tunggu sebentar... Penerbit buku ini, 'EduPrint Digital Forward', mereka memang pernah bicara tentang 'integrasi konten lintas platform' di brosur mereka. Saya pikir itu cuma jargon pemasaran..."

Mereka semua menatap buku *Fluent Futures* dengan curiga baru. Mungkinkah buku pelajaran Bahasa Inggris yang tampak usang ini entah bagaimana menyiarkan aturan CSS rahasia yang membuat kata "lima" menjadi merah muda dan berkedip? Gagasan itu begitu absurd sehingga terasa... mungkin saja benar di dunia Pak Suryono.

Pak Suryono mendekati proyektor, bergumam tentang `!important` overrides dan specificity wars. Ia mencoba menghapus aturan Comic Sans, tetapi font itu tetap bertahan, seolah mengejek usaha mereka.

Pada akhirnya, Pak Suryono menyerah. "Baiklah, anak-anak," katanya, menghela napas kalah. "Untuk sementara, kita lupakan CSS. Kembali ke metode lama. Buka halaman 43, hafalkan sepuluh kata kerja tak beraturan. Dan tolong abaikan jika kata 'ate' tiba-tiba terlihat sedikit... miring ke kanan."

Budi menutup laptopnya, merasa lega sekaligus bingung. Ia melirik buku *Fluent Futures*. Di sampulnya, pria dan wanita yang tersenyum canggung itu kini tampak sedikit lebih licik, seolah mereka tahu lebih banyak tentang `z-index` kalimat daripada yang mereka perlihatkan. Mungkin belajar Bahasa Inggris memang lebih rumit dari yang ia kira, terutama jika melibatkan properti `float` pada kata keterangan.

---
**Illustration:** "A chaotic classroom scene where English sentences from a textbook are displayed on a projector screen, but styled absurdly with CSS properties. The word 'apple' is bright green, question sentences have huge margins and grey backgrounds, polite phrases are inside dotted blue boxes, and the word 'five' is inexplicably blinking pink. Students look bewildered, and the teacher, Mr. Suryono, is scratching his head looking at a ridiculously complex CSS code snippet next to the sentences, all rendered in Comic Sans font."