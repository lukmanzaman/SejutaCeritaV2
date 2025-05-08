# Kode Kebahagiaan Resor Nirwana

## Bab Satu: Tentang Anggaran, Ambisi, dan Tag `<div>` yang Tidak Perlu

Budi Santoso adalah seorang pria yang hidupnya diatur oleh dua prinsip utama: pertama, efisiensi kode, dan kedua, efisiensi pengeluaran. Sebagai seorang *freelance web developer*, ia bisa menghabiskan tiga jam hanya untuk mengurangi ukuran *file* CSS sebesar 0.5 kilobyte, sebuah dedikasi yang sayangnya tidak ia terapkan saat memilih menu makan siang (nasi padang rendang dobel tetaplah nasi padang rendang dobel, logika ukuran *file* tidak berlaku di sini).

Suatu Selasa pagi yang muram, saat Budi sedang menatap layar dengan intensitas seorang filsuf yang merenungkan makna keteraturan *grid*, sebuah iklan *pop-up* yang dirancang dengan estetika tahun 2003 menyelinap masuk ke sudut monitornya. Iklan itu menawarkan "Liburan Seumur Hidup ke Resor Nirwana Tropis Hanya Seharga Secangkir Kopi!"

Sebagai orang yang terbiasa dengan harga kopi yang bisa digunakan untuk membeli sebidang tanah kecil di kabupaten antah berantah, Budi langsung tertarik. Harganya benar-benar tidak masuk akal. Lebih murah daripada biaya transportasi hariannya jika ia memutuskan untuk keluar rumah, yang mana jarang terjadi. Nama agensinya pun cukup megah: "Trans-Dimensi Wisata Hemat". Budi mendengus. "Trans-Dimensi? Paling-paling cuma pakai *iframe*," gumamnya sinis.

Namun, harga adalah harga. Budi, dengan refleks seorang pemburu diskon, mengklik iklan tersebut. Situs web agensi travel itu muncul. Dan oh, betapa mengerikannya situs itu. Warnanya tabrakan seperti dua truk gandeng yang membawa cat pelangi, *layout*-nya miring seolah didesain saat gempa bumi, dan *font*-nya campuran antara Comic Sans dan sesuatu yang terlihat seperti hieroglif Mesir yang mabuk.

Sebagai seorang profesional, Budi merasa terhina. Tapi sebagai seorang penganut aliran hemat pangkal kaya, ia merasa tertantang. Ia membuka *developer tools* browsernya, lebih karena kebiasaan daripada kebutuhan investigasi. Kode sumbernya adalah mimpi buruk. Tag `<div>` bersarang tanpa akhir seperti boneka Matryoshka yang tak punya tujuan hidup, *inline styles* bertebaran bagai ranjau darat, dan ada satu komentar CSS yang menarik perhatiannya:

```css
/* PENTING SEKALI JANGAN PERNAH DIHAPUS ATAU DUNIA AKAN BERAKHIR!!! */
body {
  overflow-x: hidden;
  /* Percayalah, ini demi kebaikan kita semua */
}
```

"Berlebihan sekali," pikir Budi. "Paling cuma menutupi *horizontal scrollbar* karena ada elemen yang lebarnya kelewatan." Ia mengabaikannya, toh tujuannya adalah paket liburan seharga kopi, bukan audit kode gratis. Ia mengisi formulir dengan data seadanya (nama: Budi Van Der Sar, alamat: Jalan Koding No. 1, RT NaN RW undefined), membayar dengan metode transfer antar-virtual-bank yang aneh, dan seketika menerima email konfirmasi beserta sebuah tautan "Mulai Perjalanan Anda Sekarang!". Paket fisiknya—sebuah *headset* VR berbahan kardus dan lensa plastik murahan—akan tiba dalam 3-5 abad kerja, menurut estimasi pengiriman.

## Bab Dua: Memasuki Resor dengan Properti `Position: Absolute`

Budi mengklik tautan itu. Layarnya berkedip, lalu menampilkan antarmuka yang seharusnya adalah lobi Resor Nirwana Tropis. Seharusnya. Yang muncul adalah pemandangan pantai dengan pohon kelapa yang pikselnya sebesar batu bata, laut berwarna biru stabilo yang statis seperti gambar JPEG, dan matahari yang berbentuk segi delapan sempurna. Di tengah layar, melayang sebuah tombol besar bertuliskan "MASUK KE SURGA (ATAU SEMACAMNYA)".

Dengan skeptisisme yang tinggi, Budi mengklik tombol itu. Komputernya berdengung aneh, kipasnya berputar lebih kencang, dan tiba-tiba ia merasa... sedikit terapung? Tidak, itu hanya *rendering glitch*, pikirnya. Pandangannya kini beralih ke perspektif orang pertama, berdiri di atas pasir pantai yang... menembus mata kakinya. Ia bisa melihat jari-jari kakinya melambai-lambai di bawah permukaan pasir virtual itu.

"Ah, `z-index` klasik," gumam Budi sambil mencoba melangkah. Setiap langkah terasa ganjil, seolah gravitasi sedang bernegosiasi ulang kontraknya dengan fisika setempat. Pasir pantai itu jelas memiliki `z-index: -1`, sementara kakinya mungkin berada di `z-index: 0` atau lebih tinggi. Amatir.

Tiba-tiba, sebuah sosok muncul di depannya. Sosok itu tampak seperti pemandu wisata stereotipikal: kemeja bunga-bunga, topi jerami, dan senyum permanen yang sedikit mengerikan. Namun, ada yang aneh. Separuh tubuh bagian bawahnya transparan, dan teks "Memuat Aset..." berkedip-kedip di dahinya.

"Selamat datang, Tuan Van Der Sar!" seru sosok itu dengan suara robotik yang ceria. "Saya Gede, pemandu virtual Anda di Resor Nirwana! Mari kita mulai petualangan Anda dengan menyesuaikan *padding* ekspektasi Anda dan memberikan *margin* untuk kemungkinan tak terduga!"

Budi mengerutkan kening. "Padding? Margin? Kamu ini AI atau *framework* CSS?"

"Saya adalah entitas berbasis algoritma yang dirancang untuk memaksimalkan kepuasan Anda dalam batas-batas *container* yang telah ditentukan!" jawab Gede, sambil melayang beberapa sentimeter di atas pasir (jelas menggunakan `position: absolute`). "Sekarang, lihatlah keindahan matahari terbenam kita!"

Budi menoleh. Matahari segi delapan itu mulai turun, tetapi warnanya berubah-ubah dengan cepat: dari oranye ke ungu, lalu hijau neon, lalu kembali ke oranye, seperti lampu disko yang sedang panik.

"Itu... normal?" tanya Budi.

"Tentu saja! Itu adalah fitur eksklusif kami, 'Sunset Spektrum Dinamis', dihasilkan oleh konflik properti `animation` dan beberapa deklarasi `!important` yang sangat krusial!" jelas Gede bangga. "Indah, bukan? Memberikan sentuhan ketidakpastian pada rutinitas alam semesta."

## Bab Tiga: Debugging Liburan Anda

Hari-hari (atau jam-jam? Waktu di sini terasa relatif, seperti *viewport height*) berlalu dengan serangkaian keanehan berbasis CSS. Budi mencoba "berenang" di laut biru stabilo, tapi tubuhnya malah meregang secara horizontal hingga memenuhi seluruh layar (`width: 100vw;` yang diterapkan pada elemen yang salah, duga Budi). Ia mencoba memesan koktail di bar pantai virtual, tapi gelasnya melayang menembus meja (`float` yang tidak di-*clear*, pasti).

Pemandu Gede terus memberikan penjelasan yang semakin aneh. "Untuk menikmati pemandangan gunung itu," katanya sambil menunjuk gundukan piksel abu-abu di kejauhan, "Anda perlu menyesuaikan properti `transform: scale()` pada persepsi visual Anda. Dan jangan lupa, kebahagiaan sejati terletak pada *box-sizing: border-box*!"

Budi mulai muak. Ini bukan liburan, ini sesi *debugging* interaktif yang menyamar. Tapi kemudian, sebuah ide muncul. Bagaimana jika semua *glitch* ini bukan *bug* acak? Bagaimana jika ini adalah... sebuah sistem? Sebuah *puzzle* yang tersembunyi di balik kode yang buruk?

Ia teringat komentar CSS di situs agensi: `overflow-x: hidden; /* BAHAYA JANGAN PERNAH DIHAPUS!!! */`. Mungkinkah itu kuncinya? Tapi bagaimana cara mengedit CSS dari *dalam* simulasi ini?

"Gede," panggil Budi. "Bagaimana cara saya mengakses... uh... 'Panel Kontrol Realitas' di sini?"

Gede berkedip (teks "Memuat Aset..." di dahinya berubah menjadi "Memproses Permintaan..."). "Panel Kontrol Realitas? Maksud Anda *Developer Tools*? Cukup tekan F12 pada *keyboard* persepsi Anda, Tuan Van Der Sar!"

Budi mencoba membayangkan menekan F12. Anehnya, sebuah jendela transparan muncul di sudut pandangannya, menampilkan hierarki DOM dari pantai virtual itu. Ada `<div id="pasir" style="z-index: -1;">`, `<img id="matahari" class="warna-warni-penting">`, dan tentu saja, elemen `<body>` dengan properti `overflow-x: hidden;` yang diberi komentar seram itu.

Dengan jemari virtual yang sedikit gemetar (mungkin karena *latency* atau efek `box-shadow` yang berlebihan), Budi menghapus properti `overflow-x: hidden;`.

## Bab Empat: Di Balik Layar `</div>` Penutup

Dunia tidak berakhir. Tidak ada ledakan kosmik atau munculnya monster Kraken dari laut JPEG. Sebaliknya, "dinding" tak terlihat di sisi kanan pantai itu lenyap. Di baliknya bukanlah kehampaan digital, melainkan... sebuah ruangan kantor yang berantakan.

Ada meja reyot, tumpukan gelas kopi kertas, monitor CRT tua yang masih menyala, dan seorang pria kurus dengan rambut acak-acakan dan mata merah karena kurang tidur, sedang mengetik dengan panik di *keyboard* yang beberapa tombolnya hilang. Pria itu mengenakan kaus bertuliskan "CSS is Awesome (kecuali kalau tidak)".

Simulasi pantai dan sosok Gede berkedip lalu menghilang. Budi kini berdiri (secara virtual) di tengah ruangan kantor kumuh itu.

Pria itu mendongak, terkejut. "Lho? Kok kamu bisa sampai sini? Seharusnya area ini `overflow: hidden`!"

"Saya menghapusnya," jawab Budi datar. "Jadi, 'Trans-Dimensi Wisata Hemat' ini... cuma kamu?"

Pria itu menghela napas panjang. "Namaku Joko. Ya, cuma aku. Aku beli *template website* murah ini setahun lalu, niatnya mau bikin bisnis travel sungguhan. Tapi kodenya... astaga, kodenya! Aku mencoba memperbaikinya, tapi malah tidak sengaja membuat... ini." Ia menunjuk ke arah di mana simulasi pantai tadi berada. "Semacam *sandbox* aneh yang terpicu kalau ada yang pesan paket 'Super Promo Gila' itu, yang seharusnya sudah aku hapus."

"Jadi tidak ada dimensi lain? Tidak ada perjalanan sungguhan?" tanya Budi, sedikit kecewa meski sudah menduga.

"Dimensi lain? Mas, ini *hosting* paling murah se-kecamatan! Jangankan dimensi lain, *bandwidth* buat *streaming* video kucing saja kadang nggak cukup," keluh Joko. "Kamu adalah orang pertama yang benar-benar memesan dan masuk ke 'simulasi' ini. Biasanya orang cuma lihat harganya, ketawa, terus tutup *tab*."

Budi terdiam sejenak, memproses absurditas situasi ini. Ia baru saja menghabiskan beberapa jam "berlibur" di dalam *bug* CSS yang dibuat oleh seorang programmer kelelahan.

"Oke," kata Budi akhirnya. "Bagaimana cara saya keluar dari sini? Ada tombol logout?"

Joko menggaruk kepalanya. "Err... aku belum buat fitur itu. Mungkin coba tambahkan `display: none;` pada elemen `<html>`?"

Budi menghela napas. Liburan termurahnya ternyata adalah sesi *pro bono debugging*. Ia kembali membayangkan menekan F12, mencari elemen `<html>`, dan menambahkan properti `display: none;`.

Pandangannya menjadi gelap. Lalu, perlahan, ia kembali melihat langit-langit kamarnya yang familiar. Di layar komputernya, situs "Trans-Dimensi Wisata Hemat" kini menampilkan pesan "404 - Realitas Tidak Ditemukan".

Budi meregangkan badan. Ia tidak merasa segar seperti habis liburan, tapi ada sedikit rasa puas. Ia mungkin tidak melihat pantai sungguhan, tapi ia telah menaklukkan kekacauan CSS. Dan itu, baginya, adalah pencapaian tersendiri. Ia memutuskan, liburan terbaik mungkin adalah mematikan komputer dan membaca buku. Buku fisik. Yang properti `overflow`-nya sudah pasti `visible`.

---
**Illustration:** "A nerdy man wearing cheap cardboard VR goggles sitting at a messy desk, looking utterly confused as his virtual view shows a glitchy tropical beach where the sand seems to swallow his feet (z-index error), the sun is an octagon changing colors rapidly, and a half-transparent, glitchy virtual tour guide with 'Loading Asset...' text on its forehead is cheerfully explaining CSS properties like padding and margin."