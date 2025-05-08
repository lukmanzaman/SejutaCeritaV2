# Misteri Font yang Hilang dan Seminar CSS Paling Ajaib

---

### Sebuah Seminar yang Tidak Disangka-Sangka

Di sebuah ruang konferensi kecil di Balai Desa Sukamaju, sekelompok pengembang web berkumpul untuk acara yang terdengar sangat membosankan di atas kertas: *"Optimalisasi CSS untuk Kecepatan dan Konsistensi Desain"*. Ya, ini adalah jenis seminar yang biasanya hanya menarik perhatian dua jenis orang: mereka yang sangat peduli pada margin 2 piksel lebih rapi, dan mereka yang datang hanya karena ada camilan gratis.

Di tengah ruangan itu, seorang pembicara bernama Pak Darto berdiri di depan layar proyektor. Pak Darto memiliki reputasi sebagai orang yang sangat serius tentang CSS. Dia adalah orang yang bisa berdebat selama tiga jam tentang perbedaan antara `px` dan `em`, dan masih punya energi untuk memprotes penggunaan `!important` pada larut malam. Namun, kali ini ada sesuatu yang berbeda dalam presentasi Pak Darto. Dia tampak gelisah, seperti seseorang yang baru saja menyadari bahwa dia lupa mematikan setrika di rumah.

"Ada sesuatu yang... tidak biasa terjadi," katanya dengan nada suram, sambil menunjuk ke layar proyektor yang menampilkan baris CSS sederhana. "Font-family saya... hilang."

---

### Keanehan Dimulai

Sebagai pengembang web, kehilangan font-family Anda adalah sesuatu yang setara dengan kehilangan kunci rumah Anda. Tidak terlalu mengancam jiwa, tetapi cukup untuk membuat Anda ingin memukul kepala ke keyboard. Semua orang di ruangan itu langsung memeriksa laptop mereka, memastikan font mereka aman di deklarasi `@font-face` masing-masing. Namun, ini bukanlah kasus biasa dari font yang tidak ter-load karena koneksi internet lambat. Tidak, ini adalah sesuatu yang jauh lebih aneh.

"Font saya adalah 'Roboto'," kata Pak Darto, mulai berkeringat. "Tetapi sekarang, setiap kali saya mengatur font-family ke 'Roboto', hasilnya... Times New Roman."

Ruangan itu langsung menjadi sunyi. Tidak ada yang berani tertawa, karena, seperti yang diketahui semua pengembang, Times New Roman adalah simbol universal dari kegagalan dalam dunia desain web. Itu adalah font yang muncul bukan karena Anda memilihnya, tetapi karena Anda tidak cukup kompeten untuk menghindarinya.

"Ini pasti ulah browser," kata seseorang dari sudut ruangan, mencoba terdengar pintar. Tetapi browser yang disalahkan, Chrome, tampak tak berdosa seperti biasanya, berjalan lancar tanpa ada indikasi bug.

---

### Menyelidiki Akar Masalah

Pak Darto, yang tidak pernah mundur dari tantangan CSS, memutuskan bahwa seminar itu akan berubah menjadi investigasi mendalam. Dia membuka editor kodenya, memulai debugging, dan menampilkan kode CSS-nya di layar besar untuk semua orang lihat. Kode itu sederhana, jelas, dan sangat... netral. Tidak ada yang mencurigakan sama sekali.

```
body {
  font-family: 'Roboto', sans-serif;
}
```

Namun, meski kode itu terlihat benar, hasilnya tetap Times New Roman. "Ini tidak masuk akal," bisik Pak Darto, suaranya mengandung nada frustrasi yang hanya bisa dipahami oleh orang-orang yang pernah menghabiskan tiga jam untuk mencari tahu kenapa `div` mereka punya margin yang aneh.

"Pak Darto," kata seorang peserta seminar bernama Indra, "Apakah Anda memeriksa jaringan Anda? Mungkin file font-nya tidak di-load?"

Pak Darto mengangguk penuh percaya diri. "Sudah saya coba. File font-nya ada di server. Tidak ada masalah jaringan."

Namun, ketika semua orang mulai kehilangan harapan, seorang peserta lain, Bu Tari, yang biasanya hanya muncul untuk camilan, angkat bicara dengan teori yang sangat aneh. "Bagaimana kalau ini bukan masalah teknis? Bagaimana kalau ini... masalah moral?"

---

### Filosofi di Balik CSS

Ruangan itu mendadak sunyi. Semua orang menatap Bu Tari, sebagian besar karena mereka tidak tahu bagaimana menanggapi sesuatu yang begitu absurd. "Maksud saya," lanjutnya, "bagaimana jika font-family 'Roboto' menolak untuk muncul karena... Anda tidak cukup menghormatinya?"

Pak Darto menatap Bu Tari seperti seseorang yang baru saja diberitahu bahwa bumi itu datar. "Bu Tari," katanya perlahan, "CSS tidak punya moral. Itu hanya kode."

"Tapi," kata Bu Tari dengan tenang, "kalau CSS tidak punya moral, kenapa Anda selalu menghindari penggunaan `!important`? Anda selalu bilang itu tidak etis."

Pak Darto terdiam. Itu adalah argumen yang sangat kuat, meskipun sangat tidak masuk akal. Seseorang di belakang ruangan mulai tertawa pelan, tetapi segera berhenti ketika Pak Darto menatapnya dengan tatapan yang bisa menghentikan animasi CSS.

---

### Solusi yang Tidak Terduga

Akhirnya, setelah dua jam penuh analisis, debugging, dan diskusi filosofis yang tidak berguna, seseorang menyadari sesuatu yang sangat sederhana. "Pak Darto," kata Indra, "Apakah Anda memeriksa deklarasi CSS di file lain? Mungkin ada override dari file eksternal?"

Pak Darto membuka file `styles.css` lainnya dan menemukan baris kode yang mencurigakan:

```
* {
  font-family: 'Times New Roman', serif !important;
}
```

Ruangan itu langsung penuh dengan suara tawa. Ternyata, salah satu junior pengembang di kantor Pak Darto telah menambahkan aturan ini untuk "memperbaiki" desain situs web mereka. Pak Darto menghela napas panjang dan menghapus baris tersebut.

Namun, sebelum seminar selesai, Bu Tari mengangkat tangan. "Saya masih merasa ada sesuatu yang moral dari semua ini. Bagaimana jika Times New Roman hanya ingin didengar?"

Pak Darto tidak menjawab. Dia hanya mematikan proyektor dan pergi minum kopi, meninggalkan seminar dengan pelajaran berharga: bahkan dalam dunia CSS, humor absurd bisa muncul di tempat yang paling tidak terduga.

---

**Ilustration:** "A group of web developers in a conference room, staring intensely at a giant screen showing CSS code with Times New Roman font, one of them sipping coffee thoughtfully, while another looks triumphant."