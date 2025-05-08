# Kode Hilang Kue Pun Melayang

## Dilema Digital dan Drama Domestik

Agus Pambudi menatap layar monitornya dengan intensitas yang biasanya hanya diperuntukkan bagi penampakan objek terbang tak dikenal atau diskon besar-besaran di toko elektronik. Di hadapannya, terhampar lautan kode yang tampak seperti kumpulan mantra kuno yang salah ketik. Kliennya, sebuah perusahaan yang menjual kaus kaki dengan motif hewan ternak yang bisa menyala dalam gelap, menginginkan sebuah *banner* promo yang melayang-layang genit di sudut kanan atas halaman web mereka. Masalahnya, *banner* tersebut, sebuah `div` sederhana dengan gambar domba berkacamata hitam, memiliki kecenderungan aneh untuk menghilang tanpa jejak setiap kali halaman di-refresh di peramban bernama "Safari."

"Ini pasti ulah properti `z-index`," gumam Agus pada dirinya sendiri, jari-jarinya menari di atas keyboard seperti laba-laba yang sedang panik. "Atau mungkin `position: absolute;` bertabrakan dengan elemen lain yang memiliki ego lebih besar." Ia mencoba berbagai kombinasi sintaks CSS, masing-masing lebih putus asa dari sebelumnya. `!important` ditambahkan di mana-mana, sebuah praktik yang setara dengan berteriak di perpustakaan digital, namun `div` domba itu tetap saja bermain petak umpet.

Di tengah kekhusyukannya berdebat dengan logika komputer yang keras kepala, bel pintu berbunyi dengan nada riang yang sangat kontras dengan suasana hatinya. Agus menghela napas, menganggapnya sebagai gangguan eksistensial lain dalam hidupnya yang sudah penuh dengan *bug*. Di depan pintu berdiri Bu Sumarni, tetangga sebelah rumahnya, memegang sebuah mahakarya kuliner berupa kue tart cokelat berukuran sedang, dihiasi dengan tujuh buah lilin kecil yang menyala riang.

"Agus, tolong sebentar, Nak," kata Bu Sumarni dengan senyum lebar yang bisa menerangi desa terpencil. "Bapak Joko ulang tahun hari ini! Bisa tolong pegang kuenya sebentar? Ibu mau ambil piring dan pisau."

Agus, yang otaknya masih berputar di antara `float: left;` dan `display: flex;`, hanya mengangguk linglung dan menerima kue itu. Aroma cokelat dan lilin yang meleleh menyeruak, sebuah kontradiksi sensorik yang membingungkan bagi hidungnya yang lebih terbiasa dengan bau debu dari kipas laptop. Lilin-lilin kecil itu menari-nari, nyala apinya memantulkan kilatan aneh di kacamata Agus. Tujuh buah lilin. Angka yang entah kenapa terasa familiar.

## Intervensi Kuantum dan Hilangnya Hidangan Penutup

Tak lama kemudian, Pak Joko muncul dari dalam rumahnya, mengenakan kemeja batik terbaiknya yang motifnya tampak seperti diagram sirkuit yang rumit. Wajahnya berseri-seri, siap menyambut pertambahan usia dengan optimisme seorang fisikawan pensiunan yang percaya bahwa entropi hanyalah keadaan pikiran.

"Wah, wah, kejutan!" seru Pak Joko, matanya berbinar melihat kue di tangan Agus. "Terima kasih, Bu. Terima kasih, Agus."

Bu Sumarni kembali dengan piring dan pisau, berdiri di samping suaminya. "Ayo, Pak, tiup lilinnya! Jangan lupa buat permohonan!"

Pak Joko menarik napas dalam-dalam, memejamkan mata sejenak – mungkin memohon pemahaman yang lebih baik tentang teori string atau sekadar diskon pajak bumi dan bangunan. Saat ia menghembuskan napas ke arah tujuh api kecil itu... sesuatu yang aneh terjadi.

Bukan hanya lilin-lilin itu yang padam serempak dengan suara *'fwoosh'* yang anehnya terdengar digital, tetapi kue itu sendiri... lenyap. Lenyap begitu saja. Yang tersisa di tangan Agus hanyalah piring karton kosong tempat kue itu tadi berada. Keheningan canggung menyelimuti mereka, hanya dipecah oleh suara dengung rendah dari unit pendingin ruangan Pak Joko yang sepertinya juga ikut terkejut.

"Kuenya?" tanya Bu Sumarni, suaranya bergetar. Matanya melesat ke sana kemari, seolah mencari kue yang mungkin memutuskan untuk kabur dan memulai hidup baru di kota lain. "Kuenya mana, Gus?"

Agus menatap piring kosong di tangannya, lalu ke wajah Bu Sumarni, lalu ke Pak Joko. Otaknya mencoba memproses data yang tidak masuk akal ini. "Tadi... di sini," jawabnya terbata-bata, menunjuk ke piring kosong itu seolah itu adalah bukti yang cukup.

Pak Joko mengelus dagunya, ekspresinya berubah dari gembira menjadi penuh perhitungan ilmiah. "Menarik," gumamnya. "Menurut hipotesis multiverse Everett, ada kemungkinan bahwa tindakan meniup lilin menciptakan cabang realitas baru di mana kue ini tidak pernah ada di piring ini, atau mungkin berpindah ke dimensi lain yang memiliki konstanta gravitasi yang berbeda. Atau bisa jadi ini fenomena terowongan kuantum spontan yang dipicu oleh fluktuasi vakum lokal akibat hembusan napas berkekuatan... sekitar 0,2 Newton."

Bu Sumarni menatap suaminya dengan pandangan kosong. "Jadi maksud Bapak, kuenya diculik alien?"

## Bug dalam Realitas atau Sekadar Sintaks yang Salah?

Sementara Pak Joko mencoba menjelaskan konsep superposisi kuantum menggunakan analogi kucing dalam kotak (yang semakin membuat Bu Sumarni bingung), otak Agus mulai bekerja dengan cara yang berbeda. Lenyap. Menghilang tanpa jejak. Itu mengingatkannya pada sesuatu. Sesuatu yang sangat menyebalkan yang baru saja ia hadapi.

`div` domba berkacamata hitam. Properti CSS.

Ia teringat pada baris kode yang membuatnya frustrasi:
```css
.promo-banner-nakal {
  /* Baris 7: Apakah ini penyebabnya? */
  visibility: hidden;
  /* Atau mungkin display: none; ? Coba nanti. */
  position: absolute;
  top: 10px;
  right: 10px;
  z-index: 9999; /* Seharusnya paling atas! */
}
```
Baris ke-7. Tujuh buah lilin. Mungkinkah? Tidak, itu konyol. Kode CSS tidak mungkin mempengaruhi objek fisik di dunia nyata. Itu melanggar hukum fisika, logika pemrograman, dan akal sehat secara umum. Kecuali...

Agus teringat pernah tidak sengaja menumpahkan sedikit kopi ke *keyboard*-nya pagi tadi, tepat di sekitar tombol panah dan `Ctrl`. Mungkin ada *short circuit* aneh? Mungkinkah entah bagaimana komputernya menciptakan semacam medan distorsi lokal yang merespons perintah CSS tertentu? Dan kebetulan perintah itu aktif tepat ketika Pak Joko meniup lilin? Absurd. Tapi lebih masuk akal daripada teori terowongan kuantum spontan Pak Joko. Setidaknya, bagi Agus.

"Bu, Pak, permisi sebentar," kata Agus tiba-tiba, menyerahkan piring kosong itu kembali ke Bu Sumarni. Ia berlari kembali ke rumahnya, meninggalkan pasangan suami istri itu dalam kebingungan yang semakin mendalam.

Di depan komputernya, Agus menatap baris kode ke-7 itu. Dengan tangan sedikit gemetar, ia mengubah `visibility: hidden;` menjadi `visibility: visible;`. Ia ragu sejenak. Bagaimana jika ini malah membuat seluruh rumah Bu Sumarni menghilang? Atau mengubah Pak Joko menjadi seekor tapir? Ah, persetan. Ia menekan `Ctrl+S`.

## Resolusi Tak Terduga dan Komentar Kode Paling Penting

Di teras rumah sebelah, tepat saat Agus menekan tombol 'Simpan', terdengar jeritan kaget dari Bu Sumarni. Agus segera berlari kembali.

Di sana, di atas piring yang masih dipegang Bu Sumarni, kue tart cokelat itu telah kembali. Utuh, menggoda, seolah tidak pernah pergi berjalan-jalan ke dimensi lain atau mengalami krisis eksistensial kuantum. Hanya saja, ketujuh lilinnya kini sudah padam, meninggalkan jejak asap tipis yang berbau seperti misteri yang baru saja terpecahkan dengan cara yang paling aneh.

"Kuenya kembali!" pekik Bu Sumarni, antara senang dan ngeri.

Pak Joko tampak kecewa. "Hmm, tampaknya partikel kue tersebut mengalami dekoherensi kuantum dan kembali ke keadaan semula. Teori saya perlu sedikit penyesuaian."

Agus hanya tersenyum tipis. Ia memutuskan untuk menyimpan penemuannya ini untuk dirinya sendiri. Tidak ada yang akan percaya bahwa bug CSS bisa menculik kue ulang tahun. Ia kembali ke komputernya dan menambahkan satu baris komentar penting di atas baris kode ke-7:

```css
/* PERINGATAN KERAS: JANGAN PERNAH MENGEDIT BARIS INI SAAT ADA LILIN ULANG TAHUN MENYALA DALAM RADIUS 10 METER! EFEK SAMPING TIDAK DAPAT DIPREDIKSI DAN BERPOTENSI MERUSAK PERAYAAN! */
.promo-banner-nakal {
  /* Baris 7: Penyebab insiden kue hilang 23/05 */
  visibility: visible;
  position: absolute;
  top: 10px;
  right: 10px;
  z-index: 9999;
}
```
Sejak hari itu, Agus menjadi jauh lebih berhati-hati dalam menulis kode. Ia mulai lebih menyukai `opacity: 0;`, karena setidaknya objeknya masih ada di sana, hanya bersembunyi dengan sopan. Dan setiap kali ia kehilangan kaus kaki di mesin cuci, ia tidak bisa tidak bertanya-tanya apakah ada properti CSS liar yang berkeliaran di tabung mesin cuci rumahnya.

---
**Illustration:** "A slightly panicked web developer frantically typing on a laptop, while next to him, a birthday cake held by a bewildered elderly woman flickers and disappears pixel by pixel like a digital glitch. In the background, another elderly man scratches his head, looking at a complex physics equation drawn on a nearby whiteboard depicting quantum cake tunneling."