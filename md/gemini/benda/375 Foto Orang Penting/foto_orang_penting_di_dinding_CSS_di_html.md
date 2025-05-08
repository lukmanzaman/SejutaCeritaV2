# Potret Petinggi Penyebab Pusing Peramban

## Departemen Digitalisasi dan Dilema Dom

Barnaby Kleptomaniawan—nama yang sering membuatnya harus menjelaskan bahwa ia tidak memiliki kecenderungan patologis terhadap barang milik orang lain, melainkan hanya korban selera humor orang tua yang agak menyimpang—menatap layar monitornya dengan intensitas yang biasanya hanya diperuntukkan bagi lubang hitam mini atau struk belanjaan setelah libur panjang. Di hadapannya terpampang kode HTML dan CSS yang tampak sederhana, namun menyimpan potensi bencana setara invasi siput raksasa yang alergi garam.

Tugasnya hari itu terdengar sepele: memastikan foto Sang Pendiri Agung, almarhum Tuan Besar Wibisono yang Terhormat Lagi Bijaksana (gelar resmi perusahaan), tampil sempurna di laman "Tentang Kami". Sempurna di sini bukan sekadar "tidak pecah" atau "tidak miring". Sempurna berarti replikasi digital presisi nanometer dari potret raksasa yang tergantung angkuh di lobi utama, lengkap dengan tatapan mata yang seolah mampu mengaudit jiwa dan dompet karyawan secara bersamaan.

Foto di dinding lobi itu bukan sekadar foto. Itu adalah monumen, artefak suci, pengingat konstan bahwa Tuan Besar Wibisono pernah ada dan, menurut rumor kantor, arwahnya masih sering ikut rapat evaluasi kinerja melalui medium papan Ouija yang disamarkan sebagai tatakan gelas di ruang direksi.

"Barnaby," suara melengking—yang hanya bisa berasal dari pita suara yang direndam dalam jus lemon pekat selama bertahun-tahun—memecah konsentrasinya. Itu Ms. Periwinkle, Manajer Divisi Citra Korporat Holistik dan Sinergi Digital (gelar yang memakan setengah kartu namanya). "Bagaimana perkembangan potret Tuan Besar? Ingat, bayangan di bawah dagu beliau harus memiliki gradasi keabu-abuan spesifik nomor #4A4A4A, bukan #4B4B4B seperti kemarin. Itu *vital* untuk menunjukkan otoritas Beliau yang tak tergoyahkan."

Barnaby menelan ludah. Kemarin, usahanya mengubah `margin-bottom` potret itu sebesar 2 piksel secara misterius menyebabkan mesin kopi di pantry hanya mengeluarkan air panas beraroma kaus kaki bekas. Ia tidak berani membayangkan apa akibatnya jika salah mengatur gradasi bayangan dagu. Mungkin lift akan mulai memainkan lagu keroncong nonstop, atau lebih buruk lagi, sistem penggajian akan secara acak mentransfer bonus akhir tahun ke rekening hamster peliharaan CEO.

## Perang Properti Posisi dan Prahara Perangkat

Masalahnya terletak pada CSS. Kode itu tampak jinak:

```css
.potret-pendiri img {
  display: block;
  margin: 20px auto;
  border: 5px solid #b8860b; /* Warna emas kebanggaan */
  box-shadow: 5px 5px 15px rgba(0,0,0,0.6);
  /* TODO: Atur ulang bayangan sesuai instruksi Ms. Periwinkle! */
}
```

Barnaby mencoba properti `position: relative;` dan sedikit `top: -1px;` untuk menggeser potret sedikit ke atas, berharap tatapan Tuan Besar tidak terlalu menghakimi bagian *footer* situs web. Hasilnya? Lampu neon di koridor lantai tiga mulai berkedip-kedip membentuk kode Morse yang jika diterjemahkan berbunyi "BELI SUSU".

Ia mencoba `transform: translateX(0.5px);`. Tirai otomatis di ruang rapat lantai lima serempak naik turun seperti sedang melakukan senam aerobik.

Dengan putus asa, Barnaby menambahkan `z-index: 9999;`, berharap potret itu setidaknya akan berada di lapisan paling atas kenyataan digital. Yang terjadi adalah sistem pendingin udara gedung memutuskan untuk meniupkan udara hangat beraroma pai apel basi ke seluruh ruangan.

"Ini tidak masuk akal," gumam Barnaby, menggaruk kepalanya yang tidak gatal—kebiasaan yang ia kembangkan sejak pertama kali mencoba memahami konsep *callback function* dalam JavaScript. "Bagaimana bisa properti CSS untuk sebuah gambar memengaruhi sistem gedung?"

Ms. Periwinkle muncul lagi, kali ini membawa penggaris dan kaca pembesar, siap membandingkan versi digital dengan foto asli di lobi. "Barnaby, sorot mata Tuan Besar di layar ini kurang... mengintimidasi. Di potret asli, tatapannya seolah berkata, 'Aku tahu kau mengambil tiga biskuit gratis dari pantry kemarin.' Versi digitalmu hanya berkata, 'Apakah aku meninggalkan setrika menyala?' Perbaiki!"

Barnaby merasa tekanan darahnya mulai bersaing dengan harga properti di pusat kota. Fokus semua orang tertuju pada *penampilan* foto itu, pada bayangan dagu dan sorot mata. Sebuah pengalihan perhatian klasik, pikirnya getir. Pasti ada sesuatu yang lebih dalam, lebih fundamental, yang terlewatkan. Sesuatu yang tersembunyi di balik sintaks yang tampak lugu.

## Misteri Media Query dan Mesin Kopi Manja

Ia memutuskan untuk mengabaikan sejenak kelas `.potret-pendiri` dan melakukan penyelaman mendalam ke dalam lautan kode CSS warisan yang usianya mungkin lebih tua dari beberapa karyawan magang. Ia menggulir melewati ratusan baris gaya untuk tombol, formulir, dan tata letak yang tampaknya normal. Lalu, di kedalaman file `legacy-styles.css`—sebuah file yang komentar terakhirnya bertanggal "April 1998, semoga berhasil generasi penerus"—ia menemukannya.

Sebuah blok `@media` query yang sangat spesifik:

```css
/* Kompatibilitas untuk Perangkat Genggam Eksekutif™ Model Piranha 320 */
@media (max-device-width: 320px) and (orientation: portrait) {
  body {
    font-family: "Comic Sans MS", cursive, sans-serif !important; /* Wajib! */
    background-color: #FFFF00; /* Kuning ceria! */
  }

  /* Pengaturan Jaringan Internal Darurat (JANGAN DIHAPUS!) */
  .system-override {
    packet-routing: optimize-for(coffee-machine);
    target-device-id: 'pantry-lv4-coffeemaker-01';
    command-set: 'adjust-temp(lukewarm)';
    network-priority: highest !important; /* Sangat Penting! */
  }

  /* Sinkronisasi Tirai Otomatis (Eksperimental) */
  #meeting-room-5-blinds {
    sync-pattern: 'up-down-energetic';
    frequency: 2Hz;
  }

  /* Manajemen Termal Server (Beta) */
  .server-rack-alpha {
    thermal-regulation-mode: 'apple-pie-aroma'; /* Opsi 'ocean-breeze' masih bug */
  }

  /* Penyesuaian Cahaya Koridor (Fitur Bonus) */
  .corridor-lights.floor-3 {
    blink-pattern: 'morse';
    message-data: 'BUY-MILK'; /* Entah kenapa ini penting */
  }

  /* Koreksi Posisi Potret Pendiri untuk Layar Kecil */
  .potret-pendiri img {
     margin: 5px;
     border: 1px dashed red; /* Biar kelihatan kalau error */
     /* Baris ini secara tidak sengaja mengaktifkan semua override di atas
        karena konflik selector specificity dengan gaya global.
        Siapa sangka? - Debugger Bertanggal 1999 */
     transform: scale(0.5);
  }
}
```

Barnaby ternganga. `@media query` untuk *Palm Pilot* tahun 1998? Perintah jaringan yang disamarkan sebagai properti CSS? Ini bukan kode, ini adalah kapsul waktu teknologi absurd yang dipenuhi ranjau darat digital. Rupanya, setiap kali Barnaby mengubah gaya `.potret-pendiri img` di kode utama, *specificity* CSS menyebabkan beberapa bagian dari blok `@media` kuno ini aktif secara tak terduga, memicu perintah-perintah aneh ke berbagai sistem gedung yang entah bagaimana terhubung ke jaringan yang sama.

Dengan tangan gemetar, Barnaby menambahkan satu baris kode di atas blok `@media` tersebut:

```css
/* === AWAS BAHAYA! BLOK KODE PURBA DI BAWAH INI JANGAN DISENTUH! === */
/* Menonaktifkan sementara untuk kewarasan bersama */
/*
```

Dan satu baris lagi di bawahnya:

```css
*/
/* === AKHIR DARI ZONA BERBAHAYA === */
```

Ia menyegarkan laman "Tentang Kami". Potret Tuan Besar Wibisono kini melayang beberapa piksel terlalu ke kiri, bayangan dagunya jelas berwarna #4C4C4C, dan sorot matanya lebih mirip orang kebingungan mencari kunci mobil. Tapi... mesin kopi kembali menyeduh espresso panas, lampu koridor berhenti mengirim pesan belanja, tirai otomatis diam membisu, dan pendingin udara kembali normal.

Ms. Periwinkle muncul lagi. "Barnaby! Potretnya masih salah! Tatapannya sekarang seperti baru saja melihat hantu akuntan!"

Barnaby tersenyum tipis. "Maaf, Ms. Periwinkle. Itu adalah *limitasi teknis* dari platform web modern. Anggap saja itu interpretasi artistik tentang kerentanan di balik citra kepemimpinan yang kuat."

Ms. Periwinkle menyipitkan mata, tampak menimbang-nimbang. "Hmm, kerentanan... artistik... Baiklah. Selama tidak terlihat seperti lupa bayar pajak. Awasi terus potret itu!"

Barnaby bersandar di kursinya, lega luar biasa. Masalah terpecahkan, meski tidak ada yang benar-benar mengerti bagaimana atau mengapa. Potret Tuan Besar di dinding lobi masih menatap tajam, seolah tahu persis kekacauan digital yang baru saja terjadi. Tapi setidaknya, untuk hari ini, kopi di kantor kembali layak minum. Dan itu, dalam skema besar departemen digitalisasi, adalah kemenangan yang cukup signifikan.

---
**Illustration:** "A stressed office worker in a slightly messy cubicle staring intently at a computer screen displaying CSS code and a slightly distorted portrait of a stern-looking old man. Around the cubicle, surreal things happen subtly: the office coffee machine nearby emits steam shaped like question marks, window blinds flap randomly like bird wings, and a light fixture flickers Morse code. The overall mood is comedic anxiety and technological absurdity, in a flat cartoon style."