# Mencari Padanan Tipografi di Era Pra-Piksel

## Misi Suci di Tengah Dengungan Purba

Budi menatap layar monitornya dengan intensitas yang biasanya hanya diperuntukkan bagi final kejuaraan dunia *e-sports* atau episode terakhir serial TV yang sudah ditunggu selama tiga tahun. Di layar, terpampang sebuah mahakarya digital: laporan keuangan kuartalan perusahaan, disajikan dengan keanggunan tipografi yang presisi, *padding* yang sempurna, dan skema warna biru korporat yang menenangkan jiwa. Semuanya berkat keajaiban Cascading Style Sheets, atau CSS, bahasa suci para perancang web yang memungkinkan Budi mengubah data membosankan menjadi sesuatu yang hampir bisa disebut seni.

Namun, keindahan digital ini terancam oleh artefak dari zaman kegelapan teknologi yang duduk dengan angkuh di sudut ruangan: sebuah printer dot matrix Epson LX-300+. Mesin ini, yang suaranya lebih mirip sekumpulan lebah marah yang terjebak dalam kaleng biskuit daripada alat pencetak dokumen, adalah satu-satunya printer di departemen yang masih berfungsi—kata "berfungsi" di sini digunakan dalam arti yang sangat longgar, seperti mengatakan bahwa dinosaurus "berfungsi" sebagai leluhur burung modern.

Tugas Budi hari ini sederhana namun mengerikan: mencetak laporan CSS-indah itu menggunakan LX-300+. Ini seperti meminta Michelangelo memahat David menggunakan palu godam dan pahat tumpul yang terbuat dari keju basi.

"Oke, tenang," gumam Budi pada dirinya sendiri, mencoba menyalurkan aura zen seorang biksu Shaolin yang baru saja menyelesaikan meditasinya. "Ini hanya masalah *mapping* elemen digital ke representasi fisik. Pasti ada properti CSS untuk ini. `@media print`, mungkin? Atau... `@media prehistoric-impact-printer`?"

## Peperangan Gaya Melawan Logam Keras Kepala

Percobaan pertama Budi menghasilkan selembar kertas yang lebih mirip pesan rahasia alien daripada laporan keuangan. Huruf-hurufnya bertabrakan seperti mobil di persimpangan tanpa lampu lalu lintas, marginnya menghilang entah ke mana (mungkin berlibur ke dimensi lain bersama kaus kaki Budi yang hilang), dan bagan pai yang indah di layar berubah menjadi noda tinta abstrak yang membingungkan.

"Tidak mungkin!" seru Budi, menatap hasil cetakan dengan ngeri. "CSS-ku sempurna! `font-family: 'Helvetica Neue', Arial, sans-serif;` seharusnya diterjemahkan dengan baik! Apa printer ini tidak mengerti konsep *sans-serif*? Apakah dia lebih suka *serif*? Atau mungkin... *dot-serif*?"

Ia kembali ke komputernya, jemarinya menari di atas keyboard dengan kecepatan panik. Ia mencoba segalanya: mengubah satuan `px` menjadi `pt`, `em` menjadi `rem`, bahkan mencoba satuan `ch` (lebar karakter '0') dengan harapan printer purba itu setidaknya mengerti angka. Ia menambahkan `!important` di setiap baris CSS, berharap bisa memaksa printer itu tunduk pada kehendaknya, seperti seorang diktator digital.

```css
body {
  font-family: 'Courier New', monospace !important; /* Mungkin dia suka font jadul? */
  font-size: 10pt !important; /* Ukuran standar mesin tik? */
  line-height: 1.5 !important; /* Beri dia ruang bernapas! */
  margin: 2cm !important; /* Margin super lebar, biar aman! */
  color: black !important; /* Tolong, jangan coba-coba warna lain! */
  background-color: white !important; /* Kertasnya putih, bodoh! */
}

/* Tolong, mengertilah! */
@media print {
  * {
    text-shadow: none !important; /* Tidak perlu bayangan di dunia nyata! */
    box-shadow: none !important; /* Sama sekali tidak perlu! */
    letter-spacing: normal !important; /* Jangan aneh-aneh! */
    page-break-inside: avoid !important; /* Jangan potong tabel seenaknya! */
  }
  h1, h2, h3 {
    font-weight: bolder !important; /* TEBAL! MENGERTI?! */
  }
}
```

Setiap kali ia menekan tombol 'Print', LX-300+ itu akan mengeluarkan serangkaian bunyi *kretek-kretek*, *zzzzzt*, dan *dung-dung-dung* yang memilukan, seolah-olah sedang menjalani operasi bedah jantung tanpa anestesi, sebelum akhirnya memuntahkan selembar kertas yang sama kacaunya, atau bahkan lebih buruk. Suara jarum-jarum kecil yang menghantam pita tinta dan kertas itu mulai menghantui Budi, beresonansi dengan detak jantungnya yang semakin cepat. Ia mulai curiga printer itu sengaja melakukannya, menikmati penderitaannya dengan kepuasan mekanis yang dingin.

"Mungkin masalahnya bukan di CSS," pikir Budi, mencari kambing hitam baru. "Mungkin browsernya? Atau sistem operasinya? Atau mungkin... kabel printernya tidak kompatibel dengan elektron modern?" Ia bahkan sempat mempertimbangkan teori konspirasi bahwa printer itu diam-diam telah di-hack oleh pesaing perusahaan untuk menyabotase laporan keuangan mereka.

## Sang Penjaga Kebijaksanaan Analog

Di tengah keputusasaan Budi, sesosok bayangan muncul di ambang pintu ruang kerja. Itu adalah Pak Jajang, petugas kebersihan senior yang telah bekerja di perusahaan itu lebih lama dari usia gabungan Budi dan printer LX-300+. Pak Jajang biasanya bergerak tanpa suara, membersihkan debu dan mengosongkan tempat sampah dengan efisiensi tanpa pamrih. Jarang sekali ia berbicara, apalagi tentang masalah teknis.

"Ada masalah, Mas Budi?" tanya Pak Jajang dengan suara tenang, matanya yang berpengalaman menatap tumpukan kertas gagal di meja Budi.

Budi, yang sudah hampir menangis karena frustrasi, hanya bisa menghela napas panjang. "Ini, Pak... printer ini... dia tidak mau mencetak laporan saya dengan benar. Padahal CSS-nya sudah saya atur sedemikian rupa..."

Pak Jajang mendekati printer itu dengan langkah pelan. Ia tidak melihat layar komputer Budi atau kode CSS yang rumit. Sebaliknya, ia mengamati mesin tua itu dengan tatapan yang penuh pemahaman, seolah bertemu kawan lama. Ia menekan beberapa tombol di panel kontrol printer, tombol-tombol besar berwarna krem yang sudah menguning karena usia. Terdengar bunyi *bip-bip* pelan.

Kemudian, ia membuka penutup printer, memperlihatkan bagian dalamnya yang penuh roda gigi, pita tinta, dan kepala cetak. Dengan jari telunjuknya yang keriput, ia menunjuk serangkaian saklar kecil berwarna merah di dekat kepala cetak, yang dikenal sebagai *DIP switches*.

"Ini, Mas," kata Pak Jajang. "Saklar nomor tiga dari kiri. Coba digeser ke posisi 'on'."

Budi menatap saklar-saklar kecil itu dengan bingung. "DIP switches? Apa itu? Ada hubungannya dengan CSS?"

Pak Jajang tersenyum tipis. "Ini buat ngatur *font* bawaan printernya, Mas. Sama kerapatan cetaknya. Kalau saklar nomor tiga 'on', dia pakai mode *draft* yang lebih renggang spasinya. Kadang kalau datanya terlalu 'cantik' dari komputer, printer tuanya bingung. Dibuat lebih sederhana saja."

## Pencerahan Mekanis di Lautan Kode

Dengan keraguan yang masih membayangi, Budi menggeser saklar kecil itu menggunakan ujung pulpennya. Rasanya seperti melakukan ritual kuno yang terlupakan. Ia menutup kembali penutup printer, menahan napas, dan menekan tombol 'Print' sekali lagi.

LX-300+ itu kembali mengeluarkan suara khasnya, namun kali ini terdengar sedikit lebih... teratur? Jarum-jarumnya bergerak dengan ritme yang lebih stabil. Kertas perlahan keluar.

Dan hasilnya... lumayan.

Bukan, ini bukan mahakarya tipografi seperti yang terlihat di layar. Huruf-hurufnya masih terlihat kaku dan berbintik khas dot matrix. Tidak ada kehalusan *anti-aliasing* atau keanggunan *kerning*. Tapi, teksnya terbaca. Tabelnya rapi. Bagan painya, meskipun terlihat seperti digambar oleh anak TK yang berbakat, setidaknya berbentuk lingkaran. Laporan itu bisa dimengerti.

Budi menatap Pak Jajang dengan mulut ternganga. "Bagaimana... bagaimana Bapak tahu?"

Pak Jajang hanya mengangkat bahu. "Dulu, sebelum ada CSS canggih, ya ngaturnya begini, Mas. Langsung di mesinnya." Ia tersenyum lagi, senyum bijak seseorang yang telah melihat pasang surut teknologi datang dan pergi. "Kadang, yang paling rumit itu butuh solusi paling sederhana."

Budi menatap layar komputernya, lalu ke hasil cetakan di tangannya, lalu ke printer tua yang kini tampak sedikit lebih ramah. Ia baru saja menghabiskan tiga jam berjibaku dengan ratusan baris kode CSS, menyalahkan setiap komponen digital yang bisa ia pikirkan, hanya untuk diberitahu bahwa solusinya adalah menggeser sebuah saklar fisik kecil yang mungkin sudah ada sejak zaman Pangeran Diponegoro.

Ada pelajaran penting di sini, pikir Budi. Mungkin tentang kerendahan hati di hadapan teknologi lama, atau tentang bahaya terlalu bergantung pada abstraksi digital. Atau mungkin, pelajaran utamanya adalah: jangan pernah meremehkan kebijaksanaan seorang petugas kebersihan senior, terutama jika dia terlihat lebih tua dari internet itu sendiri. Dan yang pasti, CSS secanggih apapun tidak akan pernah bisa sepenuhnya mengalahkan keras kepalanya saklar DIP nomor tiga.

---
**Illustration:** "A young, stressed-out office worker in a modern shirt tearing his hair out in front of a ridiculously old, beige dot matrix printer spewing out tangled paper with gibberish print. Beside him, an elderly, calm janitor wearing a simple uniform is pointing nonchalantly at a tiny DIP switch inside the open printer, while lines of complex CSS code seem to float uselessly in the air around the worker's head. The scene should have a slightly surreal, comedic, and exaggerated feel."