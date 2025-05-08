# Standar Gaya Makanan

## Peraturan Baru yang Mencurigakan Itu

Semua bermula pada suatu Selasa pagi yang biasa-biasa saja, kecuali fakta bahwa alam semesta, dalam kebijaksanaannya yang kadang terasa seperti lelucon kosmik yang buruk, memutuskan untuk menjatuhkan Peraturan Internasional ISO 9001:WTF (Kodefikasi Nutrisi Visual Terpadu) tepat di pangkuan Agus Perdana. Agus, seorang pria yang menghabiskan dekade terbaik hidupnya mencoba menjelaskan kepada klien mengapa tombol hijau tidak bisa dibuat "lebih hijau lagi" dalam kode hex, kini mendapati dirinya bekerja di departemen Pelabelan Nutrisi PT Kriuk Jaya Abadi, produsen keripik kentang yang mottonya adalah "Renyahnya Kebangetan, Gizinya... Ya Sudahlah."

Peraturan baru ini, yang tebalnya menyaingi novel perang Rusia dan tingkat kejelasannya setara instruksi perakitan furnitur Swedia yang diterjemahkan bolak-balik melalui lima bahasa menggunakan bot online gratis, pada intinya mengharuskan semua informasi gizi pada kemasan makanan ditampilkan menggunakan sintaks yang sangat mirip, bahkan bisa dibilang identik, dengan Cascading Style Sheets (CSS). Ya, CSS. Bahasa yang digunakan para dewa digital untuk memberi tahu peramban web warna apa yang harus dipakai untuk tautan yang sudah diklik atau seberapa melengkung sudut kotak pencarian.

"Jadi," kata Bu Ratna, kepala departemen Agus yang antusiasmenya terhadap hal-hal baru berbanding terbalik dengan pemahamannya, sambil menunjuk diagram alir rumit di layar proyektor yang lebih mirip sirkuit elektronik daripada panduan gizi. "Kita hanya perlu mendefinisikan `div.kandunganGaram` dengan `border-style: dotted;` dan `sodium-level: 350mg !important;`."

Agus mengerjap. "Tapi, Bu... `border-style`? Untuk garam? Dan `!important`? Apakah tingkat sodium ini begitu mendesak hingga harus mengalahkan spesifisitas aturan lain dalam hierarki pewarisan gizi?"

Bu Ratna tersenyum maklum, senyum seseorang yang mengira memahami sesuatu yang jauh melampaui kapasitas otaknya. "Itu semangatnya, Agus! Inovasi! Standarisasi Global! Lagipula, ini sudah disahkan oleh Komite Pangan Sedunia. Pasti ada alasannya."

Alasan yang paling mungkin, pikir Agus getir, adalah bahwa Komite tersebut terdiri dari birokrat-birokrat yang sama bingungnya dengan Bu Ratna, namun terlalu takut untuk bertanya apa arti `float: left;` dalam konteks lemak trans.

## Implementasi yang Menjengkelkan

Maka dimulailah hari-hari Agus yang dipenuhi upaya menerjemahkan kandungan kalori, protein, lemak, dan karbohidrat ke dalam bahasa properti dan nilai CSS. Rekan kerjanya, Slamet, yang filosofi hidupnya berkisar pada kapan jam makan siang tiba, hanya mengangkat bahu.

"Selama keripiknya masih bisa dimakan dan gajiku masuk tanggal 25, Mas," kata Slamet sambil mengunyah sesuatu yang mencurigakan mirip sampel keripik rasa rendang terbaru (yang belum lolos uji kelayakan `spice-distribution: even;`), "Mau ditulis pakai sandi morse atau hieroglif Mesir pun aku nggak peduli."

Namun, Agus peduli. Jiwa *frontend developer*-nya yang lama terkubur menjerit setiap kali ia harus mengetik sesuatu seperti:

```css
#bungkusKeripikUkuranBesar .informasiGizi {
  display: block;
  padding: 10px;
  background-color: #F5F5DC; /* Beige, warna netral dan membosankan */
}

.kaloriTotal {
  font-weight: bold;
  font-size: 1.2em; /* Sedikit lebih besar, biar kelihatan penting */
  color: #8B0000; /* Merah tua, warna bahaya laten */
  text-align: center;
}

ul.daftarNutrisi > li.lemakJenuh {
  list-style-type: square;
  margin-left: 20px;
  text-decoration: line-through; /* Karena lemak jenuh itu jahat? */
  opacity: 0.7; /* Mungkin kalau kurang jelas, orang tidak terlalu khawatir? */
  saturated-fat-percentage: 15%;
  crispiness-factor: 0.8; /* Entah apa artinya ini */
}

span.vitaminC {
  float: right; /* Biar vitamin C terasa eksklusif? */
  border: 1px dashed #00FF00; /* Hijau terang yang menyakitkan mata */
  vitamin-c-alignment: justify; /* Bagaimana cara men-justify vitamin C? */
}

p.peringatanAlergen {
  position: absolute;
  bottom: 5px;
  right: 5px;
  font-family: "Comic Sans MS", "Papyrus", cursive; /* MONSTER! */
  contains-peanuts: true !important; /* Mengapa pakai !important?! Sepenting itukah kacang ini? */
}
```

Kekacauan pun tak terhindarkan. Printer di pabrik, yang dirancang untuk mencetak gambar sapi tersenyum dan logo "Halal", mulai mengeluarkan suara-suara aneh seolah sedang tersedak kode. Beberapa bungkus keripik keluar dengan daftar gizi tercetak miring, sebagian lagi warnanya seperti pelangi yang baru saja muntah. Telepon *hotline* pelanggan mulai berdering tanpa henti.

"Halo, Kriuk Jaya?" suara seorang ibu terdengar panik di ujung sana. "Saya mau tanya, keripik kentang rasa barbekyu ini, di bagian lemaknya ada tulisan `text-decoration: underline wavy red;`. Apakah itu artinya lemaknya bergelombang dan berbahaya?"

Agus hanya bisa memijat pelipisnya.

## Penemuan di Balik Titik Koma

Semakin dalam Agus mempelajari dokumentasi ISO 9001:WTF, semakin banyak keanehan yang ia temukan. Ada properti seperti `sugar-rendering: pixelated;`, `fiber-kerning: loose;`, dan yang paling membingungkan, `flavor-z-index: 9999;`. Apa maksudnya rasa punya indeks lapisan di atas elemen lain? Apakah rasa keju bisa menutupi rasa bawang jika `z-index`-nya lebih tinggi?

Didorong oleh rasa penasaran yang sama yang dulu membuatnya begadang semalaman hanya untuk mencari tahu mengapa `margin: auto;` tidak bekerja pada elemen `inline`, Agus mulai menggali. Dia meretas (oke, lebih tepatnya menebak *password* default 'admin123') ke dalam arsip digital DSPN, tempat di mana dokumen-dokumen penting biasanya hilang di antara folder bernama "Folder Baru (3)" dan "PENTING SEKALI JANGAN DIHAPUS".

Dan di sanalah dia menemukannya. Sebuah file bernama `draft_kantin_web_v0.2_final_REVISI_FINAL_BANGET.css`. Isinya? Kode CSS untuk mendesain ulang halaman web internal kantin DSPN. Dan ya, di dalamnya terdapat semua properti aneh itu. `crispiness-factor` ternyata untuk mengatur *slider* penilaian kerenyahan kerupuk di menu online. `vitamin-c-alignment: justify;` adalah upaya iseng seorang *intern* untuk membuat deskripsi jus jeruk terlihat lebih rapi. Dan `flavor-z-index`? Itu untuk memastikan *pop-up* promo "Nasi Goreng Spesial Pak Kumis" selalu tampil di atas menu lainnya.

Sebuah memo terlampir menjelaskan segalanya. Intern yang kelelahan itu, setelah begadang mengerjakan web kantin, tidak sengaja mengirimkan file CSS tersebut ke alamat email Komite Pangan Sedunia, mengiranya sebagai draf akhir revisi standar pelabelan gizi yang sebenarnya sangat normal dan membosankan. Karena tidak ada seorang pun di Komite yang berani mengakui bahwa mereka tidak mengerti apa itu `hover: pseudo-class` dalam konteks kandungan serat, dokumen itu disahkan dengan sedikit perubahan minor (menambahkan logo ISO dan nomor versi WTF).

Dunia sekarang terikat pada standar gizi yang didasarkan pada desain web kantin sebuah kantor pemerintah kelas menengah di negara berkembang. Ini adalah puncak dari absurditas birokrasi.

## Resolusi Gaya Bebas

Agus menatap layar komputernya, dilema menggantung di udara seperti bau samar keripik kentang basi. Dia bisa mengungkap kebenaran, mengguncang fondasi industri makanan global, menyebabkan kepanikan massal, dan mungkin kehilangan pekerjaannya. Atau... dia bisa melakukan apa yang selalu dilakukan *developer* yang baik ketika berhadapan dengan kode warisan yang mengerikan: mencari *workaround*.

Dia tersenyum tipis. Dibukanya *editor* kode untuk sistem pelabelan Kriuk Jaya Abadi. Dengan beberapa baris CSS *hack* yang cerdik, dia menggunakan `pseudo-elements` seperti `::before` dan `::after`, kombinasi `position: absolute;` dan `negative margins`, serta sedikit trik `overflow: hidden;` untuk *menyembunyikan* sintaks aneh ISO 9001:WTF sambil tetap menampilkan informasi gizi yang terlihat normal dan masuk akal di bungkus keripik. Secara teknis, dia masih mengikuti standar. Secara visual, tidak ada yang akan tahu.

Properti `crispiness-factor: 0.8;`? Ah, itu ternyata secara tidak sengaja terhubung ke sensor kelembaban di mesin penggorengan. Agus membiarkannya saja. Mungkin sedikit variasi kerenyahan yang tidak terduga akan membuat hidup konsumen lebih menarik.

Dia menambahkan satu baris komentar terakhir dalam kode pelabelan itu, tepat di bawah deklarasi `font-family: "Comic Sans MS";` untuk peringatan alergen:

```css
/* Jika Anda bisa membaca ini, Anda mungkin butuh bantuan. Atau camilan. */
```

Hidup di PT Kriuk Jaya Abadi kembali normal, atau setidaknya, senormal mungkin di dunia di mana daftar gizi diatur oleh standar desain web kantin. Agus mendapatkan kenaikan gaji kecil karena berhasil "mengoptimalkan alur kerja pelabelan". Bu Ratna tetap bangga dengan "standar modern" mereka. Dan Slamet? Dia baru saja menemukan kombinasi keripik kentang rasa balado dengan saus keju instan. Dunia mungkin absurd, tapi setidaknya masih ada keripik kentang.

---
**Illustration:** "A stressed-looking office worker in a cheap suit stares in horror at a computer screen displaying CSS code mixed with nutritional values like 'fat-padding: 10px;' and 'sugar-gradient: linear-gradient(red, yellow);'. Around him, potato chip bags with similarly bizarre code printed on them are piling up. In the background, a factory machine controlled by the CSS code is haphazardly spraying salt onto chips with chaotic distribution, styled with `salt-distribution: chaotic !important;` visible on a monitor."