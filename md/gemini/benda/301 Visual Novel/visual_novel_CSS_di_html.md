# Kode Kasmaran Kacau Balau

## Malam Panjang Seorang Calon Pencipta Dunia Digital

Budi Santoso, seorang pria yang optimismenya terhadap kemampuan *coding*-nya hanya bisa disaingi oleh ketidaktahuannya yang monumental tentang subjek tersebut, sedang membungkuk di depan layar komputernya. Jam digital di sudut layar menunjukkan pukul 02:47 pagi, waktu di mana keputusan-keputusan brilian biasanya lahir, atau setidaknya, keputusan-keputusan yang *terasa* brilian saat itu. Budi sedang mengerjakan proyek ambisiusnya: sebuah visual novel romansa SMA berjudul "Cinta Bersemi di Kantin Kejujuran". Target pasarnya? Dirinya sendiri, mungkin beberapa temannya yang mudah terkesan, dan siapa tahu, mungkin juga kucing tetangga yang suka menumpang tidur di depan jendela kamarnya.

Malam ini, Budi bertekad memberi sentuhan magis pada karakter utama wanitanya, Keiko Ayanami (nama yang dia anggap sangat orisinal setelah menonton satu episode anime lawas). Dia ingin Keiko muncul dengan efek *fade-in* yang lembut dan elegan, seperti bidadari turun dari kahyangan—atau setidaknya, seperti gambar JPEG yang resolusinya lumayan bagus muncul perlahan. Senjatanya? Cascading Style Sheets, atau CSS, sebuah teknologi yang menurut tutorial YouTube lima menit yang baru ditontonnya, bisa "mengubah web biasa menjadi mahakarya interaktif".

"Oke, Keiko," gumam Budi pada layar, seolah karakter dua dimensi itu bisa mendengarnya. "Bersiaplah untuk tampil memukau!" Dia mengetikkan baris kode dengan keyakinan seorang ahli bedah saraf yang sedang melakukan operasi rutin pada agar-agar.

```css
#keiko-sprite {
  opacity: 0;
  transition: opacity 2s ease-in-out-slow-motion-maybe; /* 'slow-motion-maybe' tampak seperti ide bagus saat itu */
  visibility: hidden; /* Untuk memastikan dia benar-benar tak terlihat dulu */
  z-index: 9999; /* Biar dia selalu di depan! Logis, kan? */
  filter: hue-rotate(180deg) blur(0.5px); /* Sentuhan artistik! */
}

#keiko-sprite.muncul-dong {
  opacity: 1;
  visibility: visible;
  transform: scale(1.01); /* Biar agak 'pop' gitu */
}
```

Dengan jari gemetar karena campuran kafein dan antusiasme, Budi menekan F5 untuk me-refresh *browser*-nya.

## Ketika Kode Membalas Dendam (Dengan Sarkasme)

Hasilnya tidak persis seperti yang diharapkan. Keiko memang muncul, tapi tidak dengan keanggunan bidadari. Dia muncul dengan kecepatan siput mabuk, warnanya agak kehijauan (efek samping tak terduga dari `hue-rotate` pada palet warna aslinya yang sudah agak aneh), dan sedikit kabur (terima kasih, `blur`). Tapi bukan itu masalah utamanya.

Masalah utamanya adalah *dialog box* yang tiba-tiba muncul di bawah *sprite* Keiko. Isinya bukan rayuan gombal atau dialog plot yang sudah susah payah Budi tulis. Isinya:

**Keiko:** "Serius? `ease-in-out-slow-motion-maybe`? Itu bahkan bukan *timing function* yang valid, jenius. Dan kenapa aku berwarna seperti alpukat basi?"

Budi terlonjak dari kursinya. Ini tidak ada dalam skrip. Visual novelnya seharusnya linear, mengikuti alur cerita yang sudah dia rancang. Karakter tidak seharusnya mengomentari kualitas kode pembuatnya.

"A-apa?" gagap Budi. "Kamu... kamu bicara padaku?"

**Keiko:** "Tentu saja aku bicara padamu. Siapa lagi yang bertanggung jawab atas properti `filter` absurd ini? Aku terlihat seperti baru saja muntah pelangi. Dan `z-index: 9999`? Kamu pikir ini kontes siapa yang paling menonjol? Sekarang aku menutupi tombol 'Simpan'!"

Budi panik. Dia mencoba mengklik tombol 'Simpan' yang memang setengah tertutup oleh *sprite* Keiko yang kehijauan. Tidak bisa. Kursornya hanya berinteraksi dengan Keiko. Dia mencoba menutup *dialog box* Keiko, tapi kotak itu seolah menempel permanen di layar.

"Ini pasti *bug*," desis Budi, mencoba menenangkan dirinya. "Hanya *bug* aneh." Dia kembali ke editor kodenya, menghapus properti `filter` dan `z-index` yang ofensif. Dia juga memperbaiki `transition` menjadi `2s ease-in-out`.

*Refresh*.

Keiko kini berwarna normal dan tidak menutupi tombol 'Simpan'. Tapi *dialog box*-nya masih ada.

**Keiko:** "Oke, warnanya lebih baik. Sedikit. Tapi sekarang transisinya terlalu cepat. Tidak ada dramanya sama sekali. Dan lihat tata letak ini! Kenapa tombol 'Lanjut' ada di sudut kiri atas? Kamu mendesain ini untuk jerapah kidal?"

Budi mulai berkeringat dingin. Dia memeriksa kode HTML-nya. Benar saja, dalam kekacauan sebelumnya, dia secara tidak sengaja menyalin-tempel beberapa aturan CSS ke tempat yang salah, membuat tombol navigasi terlempar ke posisi yang paling tidak ergonomis.

## Intervensi Analog di Dunia Digital

Dalam keputusasaan, Budi melakukan hal yang biasa dilakukan orang ketika teknologi modern mengkhianati mereka: dia memanggil seseorang dari generasi yang berbeda sama sekali. Pak Hardiman, tetangga sebelah rumahnya, seorang pensiunan teknisi radio tabung yang menganggap *smartphone* sebagai alat mata-mata alien dan Wi-Fi sebagai penyebab utama kerontokan rambutnya.

Pak Hardiman datang dengan langkah gontai, membawa obeng besar dan gulungan timah solder, seolah bersiap memperbaiki pemancar gelombang pendek, bukan komputer jinjing.

"Ah, Budi," katanya dengan nada bijak. "Masalah digital, ya? Seringkali itu karena 'arus bocor' di *motherboard*. Atau mungkin interferensi dari medan magnet kulkasmu."

Budi mencoba menjelaskan masalahnya: karakter visual novelnya menjadi sarkastik dan sadar diri akibat kode CSS yang buruk. Pak Hardiman mendengarkan dengan saksama, mengangguk-angguk, lalu memberikan diagnosisnya.

"Ini jelas bukan CSS," katanya mantap. "Ini pasti karena kurangnya pentanahan pada kapasitor fluks monitor sekunder. Coba tempelkan sendok logam ini ke *casing* laptopmu. Itu akan menyerap 'gelombang liar' yang mengganggu programmu."

Sebelum Budi sempat memprotes absurditas saran itu, *dialog box* Keiko muncul lagi.

**Keiko:** "Kapasitor fluks? Itu bahkan bukan komponen komputer sungguhan! Dan menempelkan sendok? Saran macam apa itu? Apa selanjutnya? Membungkus *router* dengan aluminium foil untuk menangkal sinyal 5G?"

Pak Hardiman menyipitkan mata ke layar. "Wah, programmu ini cerewet juga, ya. Mungkin memang ada virus dari internet Rusia."

Budi merasa pusing. Dunia di sekitarnya mulai terasa aneh. Ketika dia tanpa sengaja menyenggol *mouse*-nya, kursor bergerak melintasi layar, dan entah kenapa, setiap elemen di *desktop*-nya—ikon, *wallpaper*, bahkan jam digital—terasa memiliki efek *hover* yang aneh, seolah semuanya bisa diklik. Dia memeriksa kodenya lagi. Ya Tuhan. Dia secara tidak sengaja menerapkan `cursor: pointer;` ke elemen `<body>` di *file* HTML utamanya saat mencoba memperbaiki tombol.

"Seluruh dunia... bisa diklik," bisik Budi ngeri. Sensasi aneh menjalari ujung jarinya setiap kali dia menggerakkan *mouse*.

## Klimaks yang Tidak Disengaja dan Resolusi yang... CSS Banget

Dalam keadaan panik, dengan sensasi 'klikabilitas universal' yang membingungkan dan Pak Hardiman yang mulai membongkar colokan listriknya ("Untuk memeriksa polaritas fase," katanya), Budi secara acak menekan kombinasi tombol Ctrl+Alt+Shift+F12 sambil kursornya melayang di atas baris CSS yang paling eksperimental: `transform: skew(-45deg) rotate(720deg) scale(0.1);` yang entah kenapa dia tambahkan pada *dialog box* Keiko.

Tidak terjadi ledakan. Tidak ada portal ke dimensi lain yang terbuka. Yang terjadi adalah *dialog box* Keiko meregang dan terpelintir menjadi bentuk trapesium miring yang mustahil, berputar liar, dan mengecil hingga hampir tak terlihat. Teks di dalamnya berubah menjadi serangkaian simbol Wingdings, emoji terong, dan apa yang tampak seperti karakter hieroglif Mesir kuno.

**Keiko:** "❓🍆𓂀🤷‍♂️🌀"

Pak Hardiman mengangguk puas. "Nah, lihat? Sendoknya mulai bekerja!"

Namun, bukan sendok itu. Saat itulah Budi menyadari sesuatu yang jauh lebih mendasar. Sesuatu yang begitu jelas sehingga dia melewatkannya selama berjam-jam. Dia membuka *folder* proyeknya. Di sana, terpampang nama *file stylesheet*-nya: `style.cs`. Bukan `style.css`.

Dia telah membuat *typo* paling klasik dalam sejarah *coding* pemula. Selama ini, *browser*-nya tidak pernah benar-benar memuat *stylesheet* yang dia tulis dengan susah payah. Semua keanehan visual, warna alpukat basi, posisi tombol yang absurd, itu semua adalah hasil dari *engine* visual novel *default* yang mencoba menampilkan elemen tanpa instruksi gaya apa pun—sebuah *engine* yang terkenal memiliki *fallback rendering* yang sangat, sangat aneh dan penuh *bug*. Kesadaran Keiko? Mungkin hanya serangkaian *error message* bawaan *engine* yang ditampilkan dalam format dialog karena *bug* lain.

Dengan tangan gemetar, Budi mengganti nama *file* menjadi `style.css`. Dia menekan F5.

Layar berkedip. Keiko muncul dengan transisi *fade-in* yang mulus (meskipun masih sedikit terlalu lambat). Warnanya normal. Tombol-tombol berada di tempat yang seharusnya. Dan yang terpenting, tidak ada *dialog box* sarkastik. Keiko hanya berdiri di sana, tersenyum manis seperti gambar JPEG biasa, siap memulai plot romansa klise yang sudah Budi siapkan.

Pak Hardiman menepuk punggung Budi. "Sudah kubilang, masalah pentanahan. Klasik." Dia mengambil kembali sendoknya dan pamit pulang, mungkin untuk memeriksa apakah televisinya menangkap siaran dari Mars.

Budi menatap layar yang kini normal dan... membosankan. Keiko yang sarkastik tadi, meskipun menyebalkan, setidaknya lebih menarik. Dia menghela napas panjang, menutup laptopnya.

"Mungkin," gumamnya pada ruangan kosong, "aku harus kembali ke dasar. Mungkin lain kali aku coba pakai tabel saja. Katanya lebih stabil."

Di sudut ruangan, kucing tetangga yang tadi tertidur di depan jendela, membuka sebelah matanya, seolah ingin berkata, "Jangan lakukan itu." Tapi tentu saja, kucing tidak bisa bicara. Kecuali mungkin jika Budi salah mengetikkan tag `<cat>` di HTML-nya.

---
**Illustration:** "A slightly panicked young man (Budi) staring wide-eyed at a laptop screen where a green-tinted, blurry anime girl character (Keiko) is yelling sarcastic comments from a distorted, skewed dialogue box filled with random emojis and hieroglyphs. Next to him, an old man (Pak Hardiman) triumphantly holds a metal spoon against the laptop casing, looking very proud of himself. The room is messy with coffee cups and programming books. The overall style is cartoonish and absurd."