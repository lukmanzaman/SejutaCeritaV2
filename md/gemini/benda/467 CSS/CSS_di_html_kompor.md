# Ketika Dapur Butuh Deklarasi Gaya

## Prolog yang Mungkin Tidak Perlu Tapi Tetap Ditulis

Di alam semesta yang luas dan seringkali membingungkan ini, terdapat banyak misteri. Salah satunya adalah mengapa kaus kaki selalu hilang sebelah di mesin cuci. Misteri lainnya, yang jauh lebih spesifik dan mungkin hanya relevan bagi segelintir orang di planet Bumi yang agak basah dan biru ini, adalah mengapa Budi Santosa, seorang *web developer* yang hidupnya didedikasikan untuk membuat kotak-kotak digital tampak rapi, tiba-tiba merasa perlu menerapkan prinsip Cascading Style Sheets (CSS) pada kompor gas di dapurnya.

Budi bukanlah orang gila. Setidaknya, tidak secara klinis terdiagnosis. Dia hanya... spesifik. Baginya, dunia adalah serangkaian elemen yang bisa dan seharusnya diatur dengan properti gaya yang tepat. Tombol lift harus memiliki `:hover` *state* yang memuaskan, antrean di kasir supermarket idealnya menggunakan `flexbox` dengan `justify-content: space-between`, dan tentu saja, kompor gas di dapurnya harus menampilkan api dengan `padding` yang konsisten dan `border-radius` yang elegan. Masalahnya, kompor gas cenderung tidak peduli dengan spesifikasi W3C.

## Insiden Api yang Tidak Responsif

Semua dimulai pada suatu Selasa pagi yang cerah dan penuh potensi bug. Budi sedang mencoba membuat sarapan, sebuah ritual yang biasanya melibatkan telur mata sapi dan tingkat stres yang sebanding dengan *deadline* proyek klien besar. Namun, pagi itu, ada yang salah. Api di tungku sebelah kanan kompornya menyala dengan cara yang sangat... tidak estetis.

"Ini `margin`-nya kacau," gumam Budi pada dirinya sendiri, sambil mengamati lidah api biru yang menjilat-jilat panci teflon dengan distribusi panas yang jelas-jelas tidak `uniform`. "Dan lihat `height`-nya! Sama sekali tidak konsisten. Ini pasti ada konflik *selector*, mungkin `!important` dari suatu tempat."

Kompor tersebut, sebuah model standar bermerek "Nyala Abadi" (nama yang ironis mengingat Budi sering lupa mematikan gas), tidak memberikan respons. Ia terus menyala dengan gaya acak-acakan yang membuat Budi merasa gatal di bagian otak yang bertanggung jawab atas kerapian visual.

"Oke, tenang," kata Budi, menarik napas dalam-dalam seolah sedang menghadapi *nested div* yang berantakan. "Kita mulai dari dasar. Inspeksi elemen."

Dia berlutut, mendekatkan wajahnya ke tungku (sebuah manuver yang tidak direkomendasikan oleh manual pengguna mana pun), dan menyipitkan mata. "Hmm, struktur DOM-nya... maksudku, struktur tungkunya... terlihat solid. Tidak ada *deprecated tag*. Mungkin masalahnya ada di *stylesheet* bawaan pabrik?"

Dia meraih buku manual kompor, sebuah pamflet tipis yang lebih banyak berisi peringatan daripada instruksi berguna, dan membacanya dengan cermat seolah itu adalah dokumentasi API yang rumit. Tentu saja, tidak ada satu kata pun tentang `padding`, `margin`, atau `box-sizing`. Hanya instruksi membosankan tentang cara membersihkan tumpahan minyak dan nomor telepon layanan pelanggan yang mungkin sudah tidak aktif sejak era internet dial-up.

## Upaya Debugging yang Semakin Membara

Frustrasi, Budi memutuskan untuk mengambil tindakan. Jika kompor tidak mau mengikuti aturan gaya yang benar, dia akan memaksanya. Dia kembali ke komputernya, membuka editor teks favoritnya, dan mulai mengetik.

```css
/* Kompor Stylesheet - Budiv1.0 */
.tungku-kanan .api {
  display: block; /* Jelas harus block */
  height: 50px; /* Tinggi ideal untuk panas medium */
  width: 100%; /* Mengisi seluruh area tungku */
  background-color: #007bff; /* Biru standar yang efisien */
  border-radius: 50%; /* Api harusnya membulat, kan? */
  padding: 10px; /* Jarak aman dari pinggir */
  margin: 0 auto; /* Tengahkan api! */
  transition: all 0.3s ease; /* Animasi halus saat diatur */
}

.tungku-kanan .api:hover {
  background-color: #ff4500; /* Merah oranye kalau terlalu panas */
  box-shadow: 0 0 15px rgba(255, 69, 0, 0.8); /* Efek glow biar dramatis */
}
```

Dia menatap kode itu dengan puas. "Sempurna," bisiknya. "Sekarang... bagaimana cara mengaplikasikannya?"

Inilah bagian yang rumit. Kompor gas, sayangnya, tidak dilengkapi dengan *port* USB atau koneksi Wi-Fi untuk menerima pembaruan CSS. Budi mencoba beberapa pendekatan:

1.  **Membacakan Kode dengan Keras:** Dia berdiri di depan kompor dan membacakan setiap baris kode dengan intonasi yang jelas dan tegas, berharap logika murni dari CSS akan meresap ke dalam logam dan gas. Hasilnya nihil, kecuali tatapan bingung dari kucing tetangga yang kebetulan lewat jendela.
2.  **Menempelkan Print-out Kode:** Dia mencetak *stylesheet*-nya di kertas tahan panas (setidaknya dia berpikir begitu) dan menempelkannya di badan kompor. Kertas itu sedikit menguning di bagian pinggir, tapi apinya tetap bandel.
3.  **Menggunakan Inspektur Elemen... Secara Manual:** Dia mengambil penggaris dan jangka sorong, mencoba mengukur `padding` dan `margin` api secara fisik, sambil bergumam tentang `pixel-perfect alignment`. Ini hanya menghasilkan jari yang hampir terbakar dan kesimpulan bahwa api adalah elemen yang sangat tidak kooperatif.

## Pencerahan yang Berbau Gas

Saat Budi hampir menyerah dan mempertimbangkan untuk beralih ke kompor induksi (yang setidaknya memiliki antarmuka digital, meskipun kemungkinan besar tidak mendukung CSS kustom), bel pintunya berbunyi. Itu adalah Pak Joko, teknisi kompor langganan kompleks perumahan, yang dipanggil oleh istri Budi yang mulai khawatir melihat suaminya berbicara pada peralatan dapur.

Pak Joko, seorang pria paruh baya dengan kumis tebal dan aura kesabaran tak terbatas, masuk ke dapur dan langsung mencium bau aneh. Bukan bau gas bocor, tapi lebih seperti... keputusasaan yang dibumbui jargon teknologi.

"Jadi, apa masalahnya, Mas Budi?" tanya Pak Joko ramah.

"Pak Joko," Budi memulai dengan serius, "Kompor ini mengalami masalah *rendering* yang parah. *Layout*-nya tidak stabil, properti `height` apinya tidak konsisten, dan saya curiga ada *specificity war* antara *inline style* bawaan pabrik dengan... yah, dengan ekspektasi visual saya."

Pak Joko mengerjap. "Maksudnya... apinya nggak rata, gitu?"

"Secara teknis, ya. Tapi ini lebih fundamental, Pak. Ini masalah *styling*!" tegas Budi.

Pak Joko mengangguk pelan, mengeluarkan obeng dari tasnya seolah itu adalah *debugger tool*. Dia membongkar bagian atas kompor, meniup-niup sedikit debu, dan mencungkil sesuatu dari lubang-lubang kecil di kepala tungku dengan kawat tipis. Beberapa remah gosong dan sepotong kecil bayam kering jatuh ke bawah.

"Nah," kata Pak Joko sambil memasang kembali kepala tungku. "Coba nyalakan lagi, Mas."

Budi memutar kenop dengan skeptis. *Voila!* Api biru yang sempurna, rata, stabil, dengan tinggi yang konsisten dan bentuk yang... yah, bentuk api kompor pada umumnya. Tidak ada `border-radius`, tapi setidaknya `margin`-nya sudah benar.

"Itu... itu saja?" tanya Budi, antara lega dan sedikit kecewa karena solusinya tidak melibatkan *refactoring* kode apa pun.

"Iya, Mas. Lubangnya cuma kesumbat sisa masakan kemarin," jelas Pak Joko sambil tersenyum. "Kadang solusinya sesederhana `clear: both;`, eh, maksud saya, sesederhana membersihkan sumbatannya."

Budi terdiam. Dia menatap api yang kini menyala sempurna, lalu ke Pak Joko, lalu kembali ke api. Sebuah pemahaman baru mulai terbentuk di benaknya. Mungkin... mungkin tidak semua hal di dunia perlu diatur oleh CSS. Mungkin beberapa hal hanya perlu... dibersihkan.

Meskipun demikian, saat Pak Joko pamit, Budi tidak bisa menahan diri untuk bertanya, "Pak, kalau untuk tungku sebelah kiri, kira-kira *hex code* warna birunya apa ya? Saya mau catat untuk referensi *design system* dapur saya."

Pak Joko hanya tersenyum, menggelengkan kepala, dan mungkin berpikir bahwa misteri terbesar di alam semesta bukanlah kaus kaki yang hilang, tetapi cara kerja otak pelanggannya.

---
**Illustration:** "A slightly frazzled man in pajamas kneeling in front of a gas stove, holding a laptop open displaying CSS code, while pointing frantically at the uneven flames with a ruler. The stove looks ordinary, but the man's expression is one of intense technical frustration. Maybe a cat is watching from a nearby counter with a confused look."