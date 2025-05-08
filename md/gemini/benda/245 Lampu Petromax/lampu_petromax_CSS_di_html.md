# Menata Gaya Terang Benderang

## Tentang Ambisi Digital dan Tekanan Pompa Analog

Pak Broto bukanlah tipe orang yang mudah menyerah pada usia. Setelah pensiun dari kariernya yang panjang dan, sejujurnya, agak monoton sebagai Kepala Sub-Bagian Pengarsipan Dokumen Tidak Penting di kantor kelurahan, ia memutuskan bahwa masa depannya terletak pada jalur gemerlap dunia digital. Lebih spesifik lagi, pada bidang Desain Web. Keputusan ini diambil setelah ia mengikuti seminar gratis selama tiga jam bertajuk "Internet: Bukan Sekadar Tempat Mencari Resep Rendang" di balai RW.

Seminar tersebut, yang ironisnya lebih banyak membahas cara mengirim stiker lucu di aplikasi pesan daripada seluk-beluk HTML, meninggalkan kesan mendalam pada Pak Broto. Satu istilah khususnya, terus berdengung di kepalanya seperti nyamuk di malam hari: CSS. Cascading Style Sheets. Menurut pemahaman Pak Broto yang unik, CSS adalah semacam bahasa universal yang maha kuasa untuk mengatur *gaya* dari *apa saja*. Bukan hanya teks dan gambar di layar komputer, tapi sungguh, *apa saja*. Mulai dari warna dasi hingga, seperti yang akan segera ia coba buktikan, intensitas cahaya lampu petromax.

Kesempatan emas untuk menguji teorinya datang lebih cepat dari perkiraan. Kompleks perumahan tempat Pak Broto tinggal, Perumahan Griya Tentrem Sejahtera (yang ironisnya sering tidak tentrem karena listrik padam dan tidak sejahtera karena iuran RT naik), akan mengadakan acara syukuran. Bu Siti, ketua arisan sekaligus penggerak utama segala kegiatan sosial yang melibatkan makanan gratis, bersikeras bahwa penerangan utama harus menggunakan lampu petromax. Alasannya ganda: pertama, untuk nuansa nostalgia yang entah kenapa dianggapnya penting, dan kedua, karena PLN setempat memiliki kebiasaan buruk untuk memutuskan aliran listrik tepat di saat-saat krusial, seperti ketika adegan klimaks sinetron sedang tayang atau saat hajatan penting berlangsung.

"Pak Broto," kata Bu Siti dengan nada yang menyiratkan bahwa penolakan bukanlah sebuah opsi, "Saya dengar Bapak sekarang ahli komputer ya? Bisa tolong bantu atur lampu petromax kita nanti? Biar *stylist* gitu."

Pak Broto merasakan gelombang validasi yang hangat. Akhirnya! Ilmunya akan diakui. "Tentu saja, Bu Siti!" jawabnya dengan semangat, membayangkan dirinya sebagai seorang maestro digital yang kini merambah dunia analog. "Saya akan terapkan *styling* terbaik menggunakan CSS terbaru!"

Bu Siti hanya mengangguk, tidak tahu apa itu CSS tapi senang karena terdengar canggih.

## Operasi Pengkodean Gaya pada Objek Bercahaya

Maka dimulailah proyek ambisius Pak Broto: menerapkan Cascading Style Sheets pada sebuah lampu petromax model lawas yang dipinjam dari gudang RT. Lampu itu, yang tampak lebih mirip artefak museum daripada sumber cahaya fungsional, menjadi kanvas bagi eksperimen Pak Broto.

Langkah pertama, menurut pemahamannya tentang struktur HTML, adalah mengidentifikasi 'elemen'. Ia memutuskan bahwa keseluruhan lampu adalah 'body', tabung kaca adalah 'glass-container', bagian pompa adalah 'pressure-input', dan sumbu serta kaus lampunya adalah 'light-source-element'.

Kemudian, ia mengambil selembar kertas HVS dan sebuah spidol hitam, lalu mulai menulis 'kode CSS'-nya dengan penuh konsentrasi:

```css
/* Styling Lampu Petromax Acara Syukuran RT 05 */

body.petromax-utama {
  font-family: 'Times New Roman', serif; /* Karena ini acara formal */
  background-color: #f0f0f0; /* Warna bodi lampu harus bersih! */
}

.glass-container {
  border: 1px solid #ccc; /* Garis batas kaca harus jelas */
  opacity: 0.9; /* Sedikit buram biar tidak silau */
  box-shadow: 3px 3px 5px rgba(0,0,0,0.2); /* Memberi kesan tiga dimensi */
}

#light-source-element {
  color: #FFFFE0; /* Warna cahaya kuning hangat, spesifik! */
  brightness: 75%; /* Jangan terlalu terang, nanti boros spirtus */
  text-align: center; /* Cahaya harus fokus di tengah */
  padding: 10px; /* Jarak aman antara api dan kaus lampu */
}

.pressure-input {
  cursor: pointer; /* Biar enak dipegang saat memompa */
  transition: pressure 0.3s ease-in-out; /* Tekanan harus naik perlahan */
}

/* Responsiveness - Untuk kondisi angin malam */
@media (max-wind-speed: 15kph) {
  #light-source-element {
    brightness: 80%; /* Kalau angin pelan, boleh lebih terang */
  }
}
```

Setelah puas dengan 'kode'-nya, Pak Broto memanggil Joko, pemuda serba bisa yang biasanya dipanggil untuk memperbaiki genteng bocor, saluran air mampet, atau sekadar mengganti baterai remot TV. Joko, dengan kaus oblong dan celana pendek andalannya, datang sambil membawa seperangkat kunci pas dan obeng.

"Ada apa, Pakde?" tanya Joko.

"Joko," kata Pak Broto dengan nada serius, menyerahkan kertas HVS berisi 'kode CSS'. "Ini adalah spesifikasi gaya untuk lampu petromax kita. Tolong implementasikan dengan presisi."

Joko menatap kertas itu, lalu ke lampu petromax, lalu kembali ke kertas. Ekspresinya adalah campuran antara kebingungan, geli, dan sedikit khawatir akan kewarasan Pak Broto. "Implementasi... Pakde? Ini lampu petromax, bukan website."

"Justru itu!" seru Pak Broto. "Ini adalah pembuktian bahwa prinsip desain universal berlaku di mana saja! Lihat, misalnya, properti `brightness: 75%`. Artinya, nyalanya jangan maksimal, cukup tiga perempat saja. Lalu `color: #FFFFE0`, ini kode heksadesimal untuk warna kuning hangat. Mungkin kita bisa cari filter kaca kuning tipis?"

Joko menggaruk kepalanya yang tidak gatal. "Pakde, ini sumbunya kalau ditarik sedikit ya jadi redup, ditarik banyak ya terang. Kalau mau kuning ya spirtusnya jangan dicampur minyak tanah terlalu banyak."

"Tidak, Joko! Harus presisi sesuai kode!" tegas Pak Broto. "Dan lihat ini, `padding: 10px`. Itu jarak aman antara api dan kaus lampu. Ukur pakai penggaris!"

Selama beberapa jam berikutnya, pemandangan di teras rumah Pak Broto menjadi sangat absurd. Joko, dengan setengah hati, mencoba menerjemahkan 'kode CSS' Pak Broto ke dalam tindakan fisik. Ia mencoba mengatur tinggi sumbu agar 'brightness'-nya 75% (berdasarkan perkiraan visual yang sangat subjektif), mencari-cari pecahan kaca berwarna kuning di sekitar rumah (tidak ketemu), dan bahkan mengukur jarak antara api dan kaus lampu dengan meteran kain milik istri Pak Broto (yang berakhir dengan ujung meteran sedikit hangus). Bagian `transition: pressure 0.3s ease-in-out` pada pompa diabaikan Joko sama sekali karena ia tidak tahu bagaimana cara membuat tekanan pompa naik dengan 'transisi lembut'.

Hasilnya? Lampu petromax itu menyala dengan cara yang sangat tidak stabil. Kadang terlalu redup seperti kunang-kunang sekarat, kadang tiba-tiba menyemburkan api hitam pekat karena Joko salah mengatur campuran bahan bakar saat mencoba mendapatkan 'warna #FFFFE0'. Bu Siti beberapa kali melongok dari jendela rumahnya dengan wajah semakin masam.

## Malam Penentuan Gaya dan Kegagalan Sistem

Malam syukuran tiba. Warga mulai berdatangan membawa aneka penganan. Di sudut lapangan kecil, lampu petromax hasil 'styling' Pak Broto berdiri dengan gagah, meskipun sedikit berasap. Pak Broto berdiri di sampingnya, memegang kertas 'kode CSS'-nya seperti seorang dirigen siap memimpin orkestra.

"Baik, Joko," bisik Pak Broto. "Saatnya mengaktifkan 'final configuration'!"

Joko, yang sudah di ambang keputusasaan, memutuskan untuk mengabaikan instruksi terakhir Pak Broto tentang 'mengoptimalkan cache memori lampu'. Ia melakukan apa yang selalu ia lakukan: memompa tuas tekanan sekuat tenaga hingga terdengar desisan mantap, lalu menyulut api pada kaus lampu.

Dan terjadilah keajaiban... sesaat. Lampu itu menyala dengan terang benderang, jauh lebih terang dari 75% yang diinginkan Pak Broto. Cahayanya memang agak kekuningan, tapi itu lebih karena kualitas spirtus oplosan daripada kode `#FFFFE0`. Warga bertepuk tangan. Bu Siti tersenyum lega. Pak Broto tampak sedikit bingung karena hasilnya tidak sesuai 'kode', tapi ikut bangga.

Namun, kejayaan itu hanya berlangsung sekitar tiga puluh detik. Tiba-tiba, terdengar bunyi 'PSSSSSHHHHHTTTT!' yang keras, diikuti dengan padamnya api secara total. Lampu petromax itu kini hanya seonggok logam dan kaca yang diam dalam kegelapan. Kepanikan ringan melanda kerumunan.

Apa yang terjadi? Ternyata, pengaturan 'padding: 10px' yang dipaksakan Pak Broto sebelumnya, yang diterjemahkan Joko dengan cara mendekatkan posisi sumbu secara tidak wajar ke mekanisme saluran bahan bakar, menyebabkan tekanan berlebih saat Joko memompanya dengan kekuatan penuh. Sistem tidak mampu menahan tekanan 'optimal' plus 'padding' yang salah. Lampu itu mengalami 'system crash'.

## Epilog: Menuju Horizon Koding Berikutnya

Dalam keremangan yang hanya diterangi beberapa lampu emergency dan cahaya layar ponsel, acara syukuran tetap dilanjutkan, meskipun dengan sedikit gerutuan tentang ketidakandalan teknologi (baik digital maupun analog). Bu Siti akhirnya memutuskan bahwa lilin adalah solusi terbaik dan paling 'stylish' dalam kondisi darurat.

Pak Broto, meskipun sedikit kecewa, tidak sepenuhnya patah semangat. Ia menyimpan kertas 'kode CSS'-nya dengan rapi. "Mungkin," gumamnya pada Joko yang sedang membereskan lampu petromax yang gagal total itu, "firmware lampu ini belum di-update untuk mendukung CSS3. Atau mungkin butuh JavaScript untuk event handling pompa yang lebih dinamis."

Joko hanya bisa menghela napas panjang, membayangkan panggilan berikutnya dari Pak Broto yang mungkin akan memintanya 'meng-install Node.js' pada mesin pemotong rumput. Dunia memang bergerak ke arah yang aneh, pikirnya, terutama di Perumahan Griya Tentrem Sejahtera.

---
**Illustration:** "A slightly stressed middle-aged man in glasses (Pak Broto) meticulously writing code-like instructions ('#light-source-element { brightness: 75%; }') on a piece of paper in front of a classic, slightly sooty pressure lantern (petromax). Beside him, a younger man in a simple t-shirt (Joko) looks utterly bewildered while holding the lantern's pump handle, with visible sweat drops on his forehead. The setting is a dimly lit neighborhood gathering at night, with confused onlookers in the background."