# Proyek Pelumasan Gaya Mesin Jet

## Departemen Estetika Pendorong dan Krisis Kreatif

Di sudut kota yang terkenal lebih karena jumlah lubang di jalannya daripada pencapaian teknologinya, berdirilah sebuah gedung pemerintahan yang warnanya mengingatkan orang pada puding karamel yang dibiarkan terlalu lama di bawah sinar matahari. Di dalamnya, Departemen Estetika Pendorong (DEP) sedang menghadapi krisis yang hanya bisa dipahami oleh birokrasi: mesin jet terbaru mereka, JE-X9000 "Halilintar Senyap", dianggap... kurang *ngejreng*.

Bukan soal performa. Mesin itu bisa mendorong pesawat komersil melintasi benua dalam waktu yang lebih singkat daripada yang dibutuhkan untuk memutuskan film apa yang mau ditonton di layanan streaming. Masalahnya, menurut memo internal yang ditulis dengan font Comic Sans ukuran 14 (sebuah keputusan estetika yang ironisnya luput dari perhatian DEP), mesin itu "terlalu abu-abu" dan "kurang memiliki *pizzazz* digital".

Di sinilah Citra Amelia dipanggil. Citra adalah seorang desainer web lepas yang portofolionya penuh dengan situs web untuk kafe kucing dan toko online penjual kaus kaki berpola alpukat. Dia tidak tahu apa-apa tentang mesin jet, kecuali bahwa benda itu berisik dan sebaiknya tidak berdiri di belakangnya saat menyala. Namun, DEP, dalam kebijaksanaannya yang tak terbatas, memutuskan bahwa seseorang yang ahli membuat tombol "Beli Sekarang" tampak menarik pasti bisa melakukan hal yang sama untuk turbin berkecepatan tinggi.

"Jadi, Ibu Citra," kata Pak Hardjono, kepala subdivisi Inisiatif Visualisasi Dorongan, sambil mengetuk-ngetukkan pena ke tumpukan formulir yang tingginya mengkhawatirkan. "Kami ingin Anda... men-CSS-kan mesin jet kami."

Citra mengerjap. "Men-CSS-kan? Seperti... Cascading Style Sheets?"

"Tepat!" seru Pak Hardjono, tampak senang Citra mengerti istilah teknis itu. "Kami sudah siapkan antarmukanya. Pada dasarnya, ini seperti mendesain web, tapi targetnya bukan `<div>` atau `<p>`, melainkan... yah, mesin jet."

Citra menatap layar besar di dinding yang menampilkan diagram JE-X9000. Diagram itu penuh panah, label teknis, dan peringatan bahaya. Di sebelahnya, terbuka sebuah editor kode sederhana dengan beberapa baris HTML dasar yang mewakili komponen mesin.

```html
<div id="engine-casing" class="main-body">
  <section id="intake-fan" class="rotating-element high-danger">
    <!-- Bilah Kipas Turbin -->
  </section>
  <div id="combustion-chamber" class="internal hot-zone">
    <!-- Ruang Pembakaran -->
  </div>
  <span id="exhaust-nozzle" class="thrust-vector high-velocity">
    <!-- Nozzle Pembuangan -->
  </span>
</div>
```

"Jadi," lanjut Pak Hardjono, "misalnya Anda ingin *casing* mesinnya punya sudut yang lebih lembut, Anda tinggal tambahkan `border-radius`. Atau mungkin bayangan halus di bawah *intake fan* dengan `box-shadow`? Biar kelihatan lebih tiga dimensi."

Citra mencoba memproses ini. "Pak, dengan segala hormat, `border-radius` itu properti visual untuk kotak di layar. Itu tidak akan secara fisik membengkokkan logam titanium pada mesin jet sungguhan."

Pak Hardjono terkekeh. "Ah, detail teknis! Tim insinyur kami sudah menangani bagian 'penerjemahan'. Anda fokus saja pada estetikanya. Kami ingin mesin ini 'pop'. Mungkin gradien warna pada *exhaust nozzle*? Atau animasi halus pada bilah kipas saat idle?" Dia menunjuk ke editor kode. "Coba saja, misalnya, tambahkan properti `animation` pada `#intake-fan`."

## Kode yang Menggelindingkan Batu (atau Turbin)

Dengan perasaan campur aduk antara geli dan ngeri, Citra mulai mengetik. Dia memutuskan untuk memulai dengan sesuatu yang relatif aman.

```css
#engine-casing {
  background-color: #B0C4DE; /* LightSteelBlue, terdengar kokoh */
  border: 1px solid #708090; /* SlateGray, untuk definisi */
  padding: 10px; /* Entah untuk apa padding pada mesin jet */
}

#intake-fan {
  filter: drop-shadow(0 0 5px rgba(0, 0, 0, 0.5)); /* Sedikit bayangan */
}

#exhaust-nozzle {
  background: linear-gradient(to right, #FFD700, #FFA500); /* Gold ke Orange, tampak hangat */
}
```

Dia menekan tombol "Apply Styles". Di hanggar sebelah, yang terhubung melalui sistem kabel serat optik yang kerumitannya menyaingi sistem saraf pusat gurita, beberapa lengan robot mulai bergerak. Satu menyemprotkan lapisan cat tipis berwarna biru baja terang ke badan mesin. Lengan lain dengan hati-hati mengaplikasikan garis abu-abu. Sebuah proyektor laser menyorotkan pola gradien emas-oranye ke *nozzle* belakang.

"Lihat?" kata Pak Hardjono bangga. "Langsung kelihatan lebih ramah, kan?"

Citra harus mengakui, mesin itu memang terlihat sedikit berbeda, meskipun "ramah" bukanlah kata yang akan dia gunakan. Lebih seperti mainan raksasa yang berbahaya.

Selama beberapa hari berikutnya, Citra melanjutkan pekerjaannya. Dia mencoba berbagai properti CSS, didorong oleh permintaan Pak Hardjono yang semakin absurd.

"Bagaimana kalau kita buat bilah kipasnya berputar lebih... *stylish*? Mungkin dengan efek *easing* `ease-in-out`?" usul Pak Hardjono suatu pagi.

"Pak, itu bilah turbin. Putarannya diatur oleh fisika dan kebutuhan dorongan, bukan kurva Bezier di CSS," protes Citra, meskipun dia tahu itu sia-sia.

"Detail, detail," gumam Pak Hardjono. "Coba saja properti `animation`. Mungkin sesuatu seperti ini?" Dia mengetikkan sesuatu di komputernya sendiri, lalu menyalinnya ke Citra.

```css
#intake-fan.idle {
  animation: gentle-spin 5s linear infinite;
}

@keyframes gentle-spin {
  from { transform: rotate(0deg); }
  to { transform: rotate(360deg); }
}
```

"Ini hanya akan membuat representasi visualnya berputar di layar, Pak," jelas Citra sabar. "Tidak akan mempengaruhi mesin aslinya."

"Ah, tapi antarmuka kami cerdas!" balas Pak Hardjono. "Coba saja."

Dengan enggan, Citra menambahkan kode itu dan menekan "Apply Styles". Di hanggar, terjadi keheningan sesaat, diikuti oleh suara dengungan rendah yang aneh dari JE-X9000. Bilah kipas raksasa di bagian depan mesin mulai berputar perlahan, sangat perlahan, dengan gerakan yang mulus dan konstan, sama sekali tidak sesuai dengan bagaimana seharusnya sebuah mesin jet berperilaku saat idle.

Seorang insinyur di hanggar, yang sedang minum kopi, menyemburkannya ke seluruh panel kontrol. "Apa-apaan itu?!"

Citra menatap Pak Hardjono. Pak Hardjono balas menatap, senyumnya sedikit kaku. "Nah, itu... tidak terduga. Mungkin properti `linear` terlalu... literal?"

## Ketika `:hover` Menjadi Masalah Nyata

Puncak absurditas tercapai ketika Pak Hardjono meminta efek interaktif. "Kita perlu sesuatu yang menarik perhatian saat kursor *mouse* diarahkan ke mesin di brosur digital kita. Bagaimana dengan efek `:hover` pada *combustion chamber*?"

"Efek `:hover`? Untuk ruang pembakaran?" ulang Citra, yakin dia salah dengar. "Apa yang Anda ingin terjadi saat seseorang 'mengarahkan kursor' ke bagian terpanas dari mesin?"

"Mungkin sedikit pendaran? `box-shadow` berwarna merah menyala? Atau... ukuran font-nya membesar?" Pak Hardjono tampak berpikir keras. "Tidak, tidak, itu elemen teks. Mungkin... `transform: scale(1.1)`?"

"Pak, itu akan menyuruh sistem untuk mencoba memperbesar ruang pembakaran sebesar sepuluh persen! Secara fisik! Itu..." Citra kehabisan kata-kata.

"Hanya saat `:hover`, tentu saja," tambah Pak Hardjono menenangkan.

Dengan perasaan pasrah pada nasib alam semesta yang aneh ini, Citra mengetik kode yang paling tidak masuk akal dalam karirnya:

```css
#combustion-chamber:hover {
  box-shadow: 0 0 20px 10px #FF0000; /* Pendaran merah */
  transform: scale(1.01); /* Sedikit pembesaran, kompromi Citra */
  transition: all 0.3s ease-in-out;
}
```

Dia menekan "Apply". Di hanggar, lengan robot mengarahkan laser merah intens ke sekitar bagian tengah mesin. Lalu, terdengar suara *gemeretak* logam yang mengerikan. Ruang pembakaran JE-X9000 tampak sedikit... mengembang. Hanya sepersekian inci, tapi cukup untuk membuat semua alarm di hanggar berbunyi serempak.

Insinyur kepala berlari masuk ke ruang kontrol tempat Citra dan Pak Hardjono berada, wajahnya pucat pasi. "Apa yang baru saja Anda lakukan?! Anda hampir menyebabkan keretakan mikro struktural pada containment field ruang bakar!"

Pak Hardjono mundur selangkah. "Hanya... menambahkan sedikit *pizzazz* interaktif."

Citra menutup laptopnya perlahan. Dia memutuskan saat itu juga bahwa portofolionya sudah cukup beragam. Mungkin sudah waktunya kembali mendesain situs untuk kafe kucing. Setidaknya di sana, efek `:hover` hanya membuat gambar kucing mengeong secara digital, bukan hampir meledakkan prototipe mesin jet bernilai miliaran. Proyek Pelumasan Gaya Mesin Jet ini jelas terlalu licin untuknya.

---
**Illustration:** "A comical scene inside a pristine, futuristic hangar. A massive, sleek jet engine painted in jarringly bright LightSteelBlue with gold-orange gradient highlights on the nozzle sits center stage. Several robotic arms are awkwardly trying to apply CSS code concepts physically: one arm holds a giant stencil for 'border-radius' near a sharp engine corner, another futilely tries to project a 'box-shadow' using a weak flashlight. A flustered web designer sits at a computer nearby, looking horrified, while a clueless bureaucrat in an ill-fitting suit beams proudly at the engine. CSS code snippets float whimsically in the air around the engine."