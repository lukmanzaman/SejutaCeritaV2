# Kode Malam yang Menyala

## Inspeksi Elemen Langit

Bambang Purnomo bukanlah tipe orang yang mudah terganggu oleh fenomena alam. Gerhana matahari? Hanya masalah `z-index` yang keliru. Pelangi? Gradien linier yang buruk dieksekusi. Tapi malam ini, bulan purnama itu benar-benar menguji kesabarannya. Bulannya... miring. Tidak, bukan miring secara astronomis, tapi secara *desain*. Jelas sekali `margin-left`-nya lebih besar dari `margin-right`, membuat keseluruhan komposisi langit malam terasa berat sebelah dan tidak profesional.

"Ini tidak bisa diterima," gumam Bambang pada layar laptopnya, yang menampilkan editor kode dengan skema warna gelap favoritnya. Jari-jarinya melayang di atas keyboard, siap untuk memperbaiki inkonsistensi visual alam semesta ini. "Harusnya `display: block; margin: 0 auto;` sederhana saja. Kenapa dibuat rumit?"

Dia tinggal di sebuah kompleks perumahan yang dirancang dengan tingkat imajinasi yang setara dengan batu bata. Rumah-rumah berbaris rapi seperti elemen `div` dalam sebuah wadah `flexbox` yang kaku. Satu-satunya variasi adalah nomor rumah dan tingkat keputusasaan samar yang terpancar dari jendela-jendelanya. Dan tentu saja, tetangganya yang eksentrik, Profesor Mustaqim Al-Faruqi.

Profesor Mustaqim, yang namanya terdengar seperti gabungan karakter dari buku filsafat dan katalog suku cadang, sedang berada di halaman rumahnya, mengarahkan teleskop murahnya ke arah yang sama dengan tatapan frustrasi Bambang. Profesor memiliki teori bahwa alam semesta dijalankan oleh sebuah entitas yang disebutnya "Great Celestial Renderer" (GCR), sebuah mesin render kosmik yang kadang-kadang mengalami bug CSS.

"Ah, Bambang!" seru Profesor Mustaqim, mendekati pagar pembatas yang memisahkan halaman mereka – sebuah elemen `border` setebal 1 piksel dalam skema besar desain perumahan itu. "Kau juga memperhatikan anomali perataan malam ini?"

Bambang mengangguk muram. "Posisi absolutnya kacau, Prof. Atau mungkin `padding`-nya tidak simetris. Saya curiga ada `float: left;` yang tidak di-`clear` dengan benar di suatu tempat di lapisan atas atmosfer."

"Tepat!" Profesor Mustaqim berseru, matanya berbinar di balik kacamata tebalnya yang selalu sedikit miring – sebuah detail desain yang Bambang selalu ingin perbaiki dengan `transform: rotate(-3deg);`. "Saya sudah mencoba mengirim beberapa *query* media tadi, tapi sepertinya GCR tidak responsif malam ini. Mungkin *cache*-nya perlu dibersihkan."

## Debugging Cahaya Rembulan

Mereka berdua kini berdiri berdampingan, menatap bulan dengan intensitas yang biasanya hanya diperuntukkan bagi kode yang baru saja merusak seluruh *production server* lima menit sebelum presentasi klien.

"Menurut saya," kata Bambang, mengetik dengan cepat, "kita bisa coba paksa perataan dengan `!important`. Sedikit kasar, memang, tapi kadang-kadang itu satu-satunya cara."

```css
body.sky-tonight #moon {
  margin-left: auto !important;
  margin-right: auto !important;
  display: block !important;
  /* Semoga ini berhasil */
}
```

Profesor Mustaqim tersentak. "Hati-hati dengan `!important`, Bambang! Dokumentasi GCR (yang hanya ada di kepalanya) menyebutkan efek samping tak terduga jika spesifisitasnya terlalu dipaksakan. Bisa-bisa kita malah mengacaukan *grid system* rasi bintang atau memicu *reflow* pada orbit planet!"

"Tapi lihat, Prof," desah Bambang, "estetikanya hancur. Ini seperti melihat situs web tahun 90-an dengan tabel bersarang dan GIF berkedip. Seseorang harus bertanggung jawab atas desain yang buruk ini."

Sebelum Profesor sempat memprotes lebih lanjut, Bambang menekan `Ctrl+S` (sebuah kebiasaan, meskipun dia tidak benar-benar menyimpan file apa pun yang relevan) dan, entah bagaimana, sebuah kedutan samar tampak melintasi permukaan bulan. Sedetik kemudian, bulan itu tampak... sedikit lebih ke tengah.

"Berhasil!" seru Bambang penuh kemenangan.

"Tunggu," kata Profesor Mustaqim, menyipitkan mata. "Apakah... apakah kucing Pak RT tadi berjalan maju?"

Memang benar. Seekor kucing belang tiga yang biasanya bermalas-malasan di bawah lampu jalan kini sedang berjalan mundur dengan keanggunan seekor penari balet yang sedang memutar ulang rekamannya. Dan bukan hanya itu. Lampu-lampu jalan di sepanjang kompleks perumahan mulai berkedip-kedip dalam pola yang tidak menentu, seolah-olah sedang mencoba mengirim pesan SOS dalam kode Morse yang ditulis oleh seseorang yang baru belajar titik dan garis.

"Astaga," bisik Profesor. "Efek sampingnya! Ini pasti karena `!important`!"

## Ketika Cache Mengacaukan Kosmos (atau Setidaknya Kompleks Perumahan)

Kepanikan mulai merayapi Bambang, sebuah sensasi yang biasanya muncul ketika dia secara tidak sengaja menghapus database utama. "Bagaimana cara mengembalikannya, Prof? `Ctrl+Z` tidak berfungsi pada alam semesta!"

"Tenang, Bambang, tenang!" Profesor Mustaqim mencoba menenangkan, meskipun suaranya sedikit bergetar. "Kita hanya perlu menghapus *override* tadi. Coba hapus deklarasi `!important` itu dan mungkin... coba *refresh* paksa?"

Bambang dengan panik menghapus tiga kata sakti itu dari kodenya. Tapi bagaimana cara melakukan *refresh* paksa pada langit malam? Dia melihat sekeliling dengan putus asa. Matanya tertuju pada kotak logam abu-abu milik penyedia layanan internet yang tertempel canggung di tiang listrik terdekat – pusat dari jaringan Wi-Fi publik gratis yang sering dimanfaatkannya untuk menghemat kuota.

Sebuah ide gila – atau mungkin tidak terlalu gila dalam konteks malam itu – muncul di benaknya. "Prof, mungkin... mungkin GCR ini terhubung ke jaringan Wi-Fi publik?"

Profesor Mustaqim tampak berpikir keras. "Masuk akal! Jaringan nirkabel kosmik! Tentu saja! Mungkin dengan me-reboot *router*-nya..."

Tanpa pikir panjang, Bambang berlari ke arah tiang listrik, memanjatnya dengan kelincahan yang mengejutkan bagi seseorang yang sebagian besar hidupnya dihabiskan di depan layar, dan dengan paksa mencabut kabel daya dari kotak logam itu.

Seketika, keheningan aneh menyelimuti kompleks. Lampu jalan berhenti berkedip dan kembali menyala normal. Kucing Pak RT berhenti berjalan mundur, tampak bingung sejenak, lalu menjilat kakinya seolah tidak terjadi apa-apa. Dan bulan... bulan kembali ke posisi semula yang sedikit miring dan tidak profesional.

Bambang turun dari tiang, terengah-engah. "Sepertinya berhasil, Prof."

Profesor Mustaqim mengamati langit, lalu kucing, lalu lampu jalan. "Luar biasa. Ternyata GCR itu... sensitif terhadap gangguan Wi-Fi lokal. Dan sepertinya memiliki sistem manajemen dependensi yang sangat buruk." Dia mengeluarkan buku catatannya. "Ini memerlukan penelitian lebih lanjut. Mungkin ada hubungannya dengan *framework* JavaScript obskur yang digunakan programmer GCR."

Belakangan, Bambang mengetahui bahwa sistem kontrol pencahayaan kota yang baru dipasang memang dikendalikan melalui jaringan IoT yang agak tidak aman dan kebetulan diprogram oleh mantan pacarnya, seorang insinyur perangkat lunak yang terkenal suka menggunakan solusi *over-engineered* dan properti `!important` secara berlebihan. Cahaya bulan yang miring hanyalah persepsi Bambang yang terlalu kritis, mungkin diperparah oleh polusi cahaya atau kelelahan mata karena terlalu lama menatap kode. Efek pada kucing dan lampu jalan? Murni *bug* pada sistem kontrol yang dipicu oleh lonjakan data aneh dari laptop Bambang yang mencoba "memperbaiki" CSS bulan via Wi-Fi publik.

Malam itu, Bambang belajar dua hal penting. Pertama, jangan pernah meremehkan potensi kekacauan dari Wi-Fi publik yang tidak aman. Kedua, dan yang lebih penting, penggunaan `!important` harus selalu dihindari, kecuali jika Anda benar-benar ingin melihat kucing berjalan mundur. Desain alam semesta, ternyata, lebih rumit dari sekadar CSS.

---
**Illustration:** "A slightly frazzled man in pajamas typing CSS code onto a laptop aimed at a slightly off-center, cartoonishly large moon in the night sky. Next to him, an eccentric professor-type with wild hair and thick glasses points excitedly at the moon with a cheap telescope. In the background, a cat is elegantly walking backwards under a flickering streetlight."