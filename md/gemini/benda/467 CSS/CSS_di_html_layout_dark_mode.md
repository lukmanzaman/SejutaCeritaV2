# Kegelapan Yang Terlalu Bergaya

## Tentang Kode Klien dan Kurang Tidur

Barnaby Putter mengucek matanya, berusaha memfokuskan pandangan pada rentetan karakter bercahaya di layar monitornya yang setia, meskipun sedikit berkedip-kedip mencurigakan belakangan ini. Monitor itu, seperti Barnaby, mungkin sudah terlalu banyak melihat kode HTML dan CSS untuk kebaikannya sendiri. Barnaby adalah seorang pengembang web lepas, sebuah profesi yang menuntut kombinasi unik antara logika pemrograman yang kaku, kreativitas artistik yang cair, dan kemampuan untuk bertahan hidup dengan kopi instan dan sisa pizza dingin selama berhari-hari.

Klien terbarunya, Asosiasi Kolektor Sendok Garpu Antik (AKSGA), adalah entitas yang membingungkan. Mereka berdedikasi pada pelestarian dan pengagungan alat makan yang, sejujurnya, tampak sangat tidak praktis untuk makan apa pun selain mungkin puding yang sangat kecil. Namun, mereka membayar tepat waktu, yang dalam dunia *freelance* setara dengan menemukan artefak langka itu sendiri. Permintaan terbaru mereka, yang disampaikan melalui email sepanjang delapan paragraf yang sebagian besar membahas pentingnya kilau patina pada sendok abad ke-18, adalah: "Tolong buat situs kami memiliki 'Mode Gelap'. Kami dengar itu sedang tren di kalangan anak muda."

Barnaby mendesah. Mode Gelap. Tentu saja. Karena para kolektor sendok garpu berusia 70 tahun tiba-tiba peduli dengan ketegangan mata saat menelusuri katalog garpu ikan perak di tengah malam. Didorong oleh kafein dosis tinggi dan keputusasaan ringan, Barnaby mulai mengetik. Dia memutuskan untuk sedikit bereksperimen. Alih-alih metode standar yang membosankan, dia mencoba pendekatan yang lebih... menyeluruh.

```css
body {
  filter: invert(1);
  transition: all 10s ease-in-out;
  /* Semoga ini tidak merusak struktur fundamental keberadaan. 
     Atau setidaknya tidak sebelum invoice dibayar. */
}
```

Sebuah transisi sepuluh detik untuk seluruh elemen `body`. Mengapa tidak? Itu akan memberikan efek dramatis saat beralih mode. Komentar itu ditambahkan lebih sebagai katarsis pribadi daripada peringatan nyata. Lagipula, itu hanya CSS, kan? Sekumpulan aturan gaya untuk membuat kotak-kotak dan teks terlihat cantik di layar persegi panjang. Apa hal terburuk yang bisa terjadi?

## Ketika Transisi Menjadi Terlalu Literal

Barnaby menekan tombol sakti untuk mengaktifkan Mode Gelap di *browser*-nya. Dan memang, situs web AKSGA mulai bertransisi. Latar belakang putih perlahan memudar menjadi hitam pekat, teks hitam berubah menjadi putih cemerlang. Sendok-sendok perak antik berkilauan dengan cahaya negatif yang aneh. Efeknya… lambat. Sangat lambat. Sepuluh detik terasa seperti keabadian dalam dunia pengembangan web.

Namun, bukan hanya situs web yang bertransisi.

Monitor Barnaby, yang tadinya menampilkan warna-warna cerah khas antarmuka pengembang, mulai membalikkan warnanya. Meja kayu di bawahnya perlahan berubah menjadi warna biru kehijauan yang mengerikan. Syntax, kucingnya yang berwarna jahe yang sedang tertidur pulas di tumpukan tagihan, mulai bersinar dengan warna hijau neon yang tidak wajar, dengan garis-garis ungu muncul di tempat bulu oranyenya seharusnya berada. Bahkan roti panggang setengah makan di piringnya – saksi bisu begadangnya semalam – perlahan berubah menjadi bayangan arang dengan selai stroberi yang tampak seperti tumpahan oli mesin.

"Oh, tidak," gumam Barnaby. Transisi sepuluh detik itu tidak hanya berlaku pada elemen `<body>` situs web. Entah bagaimana, properti `transition: all` telah diinterpretasikan oleh alam semesta dengan cara yang paling harfiah dan menyusahkan.

Dia buru-buru mencoba menghapus baris kode CSS terkutuk itu. Tapi setiap kali dia menekan `Ctrl+Z` atau `Backspace`, transisi sepuluh detik itu dimulai lagi dari awal. Dia, komputernya, apartemennya, dan kucingnya yang sekarang tampak seperti makhluk dari dasar laut yang berpendar, terjebak dalam siklus abadi inversi warna.

Ponselnya berdering. Itu pasti AKSGA, mungkin ingin memuji efek transisi yang "sangat halus dan meditatif". Barnaby mengangkatnya, tetapi saat dia mencoba berkata "Halo?", suaranya keluar sebagai serangkaian bunyi derit dan klik bernada tinggi, seolah-olah pita suaranya juga sedang mengalami `filter: invert(1)`. Transisi itu tampaknya juga mempengaruhi gelombang suara.

Gedoran keras terdengar di pintu. "Barnaby! Apa yang kau lakukan pada mawar-mawarku?!" Itu suara Nyonya Periwinkle dari seberang lorong, seorang wanita yang yakin bahwa sinyal 5G bertanggung jawab atas pola rajutannya yang sering salah. Barnaby mengintip melalui lubang intip. Nyonya Periwinkle tampak normal selama beberapa detik, lalu wajahnya perlahan berubah menjadi negatif fotografi yang menyeramkan sebelum kembali normal, hanya untuk memulai siklus itu lagi. Di belakangnya, melalui jendela lorong, Barnaby bisa melihat taman mawar kesayangannya di halaman depan kini berwarna biru elektrik dan hitam legam, sebelum perlahan kembali ke merah jambu dan hijau, lalu kembali lagi ke biru dan hitam.

## Efek Mengalir yang Tak Terduga

Kekacauan tidak berhenti di pintu apartemen Barnaby. Rupanya, saat dia panik, dia secara tidak sengaja menyalin dan menempelkan kode CSS itu ke dalam konfigurasi antarmuka web router Wi-Fi bersama gedung apartemen mereka. Kesalahan yang hanya bisa dilakukan oleh seseorang yang kadar kafein dalam darahnya melebihi batas aman untuk mamalia kecil.

Seluruh gedung apartemen kini berdenyut dalam siklus sepuluh detik antara normalitas dan dunia negatif yang penuh warna neon. Lampu-lampu berkedip dengan warna komplementer. Televisi menampilkan opera sabun dengan karakter berkulit hijau dan berambut magenta. Alarm mobil di tempat parkir berbunyi dengan nada terbalik. Seekor merpati yang malang mencoba terbang lurus tetapi terus-menerus mengoreksi arahnya setiap sepuluh detik, menghasilkan pola terbang zig-zag yang membingungkan secara geometris.

Kemudian, mereka datang. Orang-orang berpakaian serba abu-abu kusam, membawa tangga dan kaleng cat abu-abu yang sama kusamnya. Mereka memperkenalkan diri sebagai petugas dari Departemen Penyesuaian Spektral Kota (DPSK), sebuah cabang birokrasi yang keberadaannya tidak pernah diketahui Barnaby sebelumnya, yang bertugas memastikan "konsistensi visual perkotaan".

"Ada laporan tentang anomali kromatik tingkat tiga di sektor ini," kata pemimpin mereka, seorang pria dengan kumis abu-abu yang tampak sama kusamnya dengan seragamnya. "Kami di sini untuk menstabilkan palet warna."

Mereka mulai mengecat dinding lorong dengan cat abu-abu mereka. Tetapi ironisnya, cat itu sendiri ikut terpengaruh oleh transisi sepuluh detik, berubah menjadi warna oranye terang yang ceria sebelum kembali menjadi abu-abu kusam. Upaya mereka hanya menambahkan lapisan kekacauan visual baru pada situasi yang sudah absurd.

## Kesalahan Pengetikan Kosmik

Di tengah kepanikan, dengungan monitor yang berubah warna, dan suara petugas DPSK yang berdebat tentang kode warna RAL yang benar untuk "abu-abu netral", Barnaby mendapatkan pencerahan. Atau mungkin itu hanya efek samping dari melihat kucing hijaunya terlalu lama.

Dia memeriksa kembali kode yang dia unggah ke server AKSGA. Dan di sana, di baris paling atas *stylesheet*-nya, dia melihatnya. Kesalahan ketik yang paling monumental dalam sejarah peradaban manusia, atau setidaknya dalam sejarah pengembangan web di gedung apartemennya. Dia tidak menautkan ke `style.css`. Dalam kabut kurang tidurnya, dia secara tidak sengaja mengetik:

```html
<link rel="stylesheet" href="universe.css">
```

Dia telah, dengan satu huruf 'v' yang salah tempat, menautkan gaya visual situs web kolektor sendok garpu ke *seluruh alam semesta*. Atau setidaknya, ke bagian alam semesta yang terhubung ke router Wi-Fi apartemennya. Properti `transition: all` itu rupanya benar-benar berarti *semua*.

Dengan tangan gemetar – sebagian karena panik, sebagian karena penarikan kafein yang mulai terasa – Barnaby memperbaiki kesalahan ketik itu. Dia mengetik `style.css`, menekan simpan, dan menahan napas.

Perlahan, selama sepuluh detik terakhir yang menyiksa, dunia kembali ke warna aslinya. Monitornya stabil. Meja kayunya kembali berwarna coklat membosankan. Roti panggangnya kembali tampak menyedihkan, bukan mengerikan. Petugas DPSK menatap cat oranye terang yang kini permanen di dinding lorong dengan ekspresi bingung. Nyonya Periwinkle berhenti menggedor pintu.

Syntax, kucingnya, sebagian besar kembali normal. Kecuali ujung telinganya dan ujung ekornya, yang mempertahankan semburat hijau neon yang samar namun jelas. Rupanya, beberapa piksel terjebak dalam *cache* alam semesta.

Barnaby mematikan komputernya. Dia menatap kucingnya yang setengah neon. Dia memutuskan sudah waktunya untuk perubahan karir. Mungkin menata taman. Setidaknya bunga tidak memerlukan Mode Gelap. Meskipun, setelah kejadian hari ini, dia tidak akan terlalu terkejut jika suatu hari Nyonya Periwinkle memintanya menanam mawar yang bisa berubah warna setiap sepuluh detik.

---
**Illustration:** "A frantic-looking web developer in a dimly lit room recoils in horror from a computer monitor displaying wildly inverted colors. Beside him, a ginger cat glows an eerie neon green with purple stripes. Through the window, a city skyline pulses with unnatural, inverted colors, while bewildered-looking officials in dull grey uniforms attempt to paint a wall that keeps changing color. The style should be surreal and cartoonish."