# Ketika Kehidupan Dikuasai oleh CSS dan HTML

### Bab 1: Dunia dengan Kode sebagai Bahasa

Di sebuah kota kecil bernama **Markupville**, tata cara berkomunikasi telah mengambil bentuk yang sangat spesifik: menggunakan CSS di HTML. Ini bukan karena mereka ingin menjadi berbeda, melainkan karena seseorang di masa lalu kota itu—sekitar 15 tahun yang lalu—memutuskan bahwa semua bentuk percakapan verbal adalah terlalu membosankan. Jadi, mereka memutuskan untuk menggantinya dengan kode. Kenapa? Tidak ada yang benar-benar tahu. Tapi seperti semua tradisi aneh lainnya, masyarakat akhirnya terbiasa.

Orang-orang di Markupville menulis pesan mereka dalam tag HTML dan mendekorasi emosi mereka dengan properti CSS. Misalnya, untuk menyapa seseorang, Anda tidak mengatakan "halo." Sebaliknya, Anda menulis:  
```html
<div class="sapaan">Halo, apa kabar?</div>
```
Dan jika Anda sangat bersemangat, Anda menambahkan CSS tambahan seperti:  
```css
.sapaan {
  font-size: 24px;
  color: red;
  font-weight: bold;
}
```

Ini membuat kehidupan sehari-hari menjadi sangat rumit, terutama bagi anak-anak yang mencoba belajar berbicara, atau lebih tepatnya, "belajar mengetik." Di sekolah dasar, tidak ada pelajaran membaca buku. Sebaliknya, ada pelajaran "Membuat Dokumen HTML Sederhana" dan "Menyusun CSS untuk Ekspresi Diri."

---

### Bab 2: Konflik di Tengah Kota

Tentu saja, dunia di mana komunikasi bergantung pada kode memiliki masalahnya sendiri. Misalnya, seorang pria bernama **Harold Tagnest** (ya, nama keluarga di kota ini sering kali terdengar seperti istilah teknis) dikenal sebagai "pria paling membingungkan di kota." Alasannya? Dia hanya menggunakan properti CSS yang sangat jarang dipahami orang lain. Ketika orang lain menulis:  
```css
.salam {
  color: green;
  text-transform: uppercase;
}
```
Harold lebih suka menulis:  
```css
.salam {
  writing-mode: vertical-rl;
  mix-blend-mode: difference;
  filter: hue-rotate(90deg);
}
```
Hasilnya? Pesannya terlihat seperti sesuatu yang berasal dari dimensi lain, meskipun sebenarnya tidak ada dimensi lain yang terlibat. Orang-orang harus memiringkan kepala mereka ke kanan, ke kiri, dan terkadang ke bawah meja hanya untuk memahami apa yang dia coba sampaikan.

Namun, masalah terbesar datang dari **Geraldine "Gerry" Selector**, pemilik toko kelontong lokal. Gerry memiliki kebiasaan buruk untuk menggunakan selector CSS yang terlalu spesifik. Jika Anda ingin membeli apel dari toko Gerry, Anda harus menulis pesan seperti ini:  
```html
<div class="toko-kelontong">
  <ul>
    <li class="buah">
      <span class="buah-apel merah segar ukuran-besar">Saya ingin apel</span>
    </li>
  </ul>
</div>
```
Dan jika Anda lupa menambahkan satu kelas saja, seperti `.ukuran-besar`, dia akan menganggap Anda meminta apel kecil. Dan jangan pernah mencoba membeli pisang tanpa menambahkan class `.kuning-cerah`. Itu akan dianggap penghinaan.

---

### Bab 3: Misteri di Balik Tag yang Hilang

Pada suatu hari yang cerah, seluruh kota Markupville dihebohkan oleh sebuah berita besar: **stylesheet utama kota hilang!** Semua komunikasi tiba-tiba menjadi kacau. Pesan yang biasanya tampil dengan warna biru lembut dan font Arial kini muncul dengan font Times New Roman yang monumental, ukuran 72px, dan warna oranye menyala. Bahkan lebih buruk, beberapa properti CSS tidak lagi berfungsi, dan pesan-pesan mulai terlihat seperti ini:  
```html
<div style="color:undefined; font-weight:undefined;">Apa yang terjadi?</div>
```

Kondisi ini menyebabkan kekacauan besar. Pasangan tidak lagi bisa mengungkapkan cinta mereka dengan `font-style: italic;`. Anak-anak tidak bisa meminta permen dengan `text-decoration: underline;`. Bahkan, walikota Markupville, **Cassandra Styles**, akhirnya mengeluarkan pernyataan resmi yang berbunyi:  
```html
<p class="pengumuman">
  Kami akan menemukan stylesheet ini, meskipun kami harus mencarinya di
  setiap tag dan atribut yang ada.
</p>
```

Namun, masalahnya adalah: tidak ada yang tahu di mana stylesheet itu disimpan. Semua orang mulai mencurigai Harold Tagnest, karena dia adalah satu-satunya yang sering berbicara tentang properti CSS aneh seperti `z-index: infinity;`.

---

### Bab 4: Solusi di Antara Baris Kode

Ternyata, stylesheet utama kota itu tidak benar-benar hilang. Itu hanya disembunyikan oleh seorang programmer pensiunan bernama **Eleanor Divblock**. Eleanor merasa bahwa sistem komunikasi berbasis HTML dan CSS terlalu rumit, dan dia ingin mengembalikan kota ke masa di mana orang hanya berbicara dengan mulut mereka.

Dia mengaku dalam sebuah pesan sederhana:  
```html
<div class="pengakuan">
  Saya hanya ingin kita berbicara satu sama lain lagi.
</div>
```

Tentu saja, pesan ini ditulis dalam *inline CSS*, yang sangat tidak disukai oleh masyarakat Markupville. Namun, mereka menyadari bahwa Eleanor mungkin memiliki poin. Jadi, setelah diskusi panjang yang melibatkan banyak `margin` dan `padding`, mereka memutuskan untuk membuat kompromi. Mereka akan tetap menggunakan HTML dan CSS, tetapi hanya untuk acara-acara khusus, seperti pesta pernikahan atau rapat dewan kota. Untuk komunikasi sehari-hari, mereka akan kembali menggunakan suara mereka.

Dan dengan demikian, Markupville menjadi tempat yang lebih damai—setidaknya sampai seseorang memutuskan untuk mencoba menggunakan JavaScript sebagai alat komunikasi utama.

---

**Ilustration:** "a quirky village where people communicate using CSS and HTML; a frustrated man trying to decode a confusing CSS message written vertically while others look bewildered, in a cartoonish and humorous style"