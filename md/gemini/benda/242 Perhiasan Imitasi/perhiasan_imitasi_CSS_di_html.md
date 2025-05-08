# Perkara Gaya Bertingkat di Etalase Kaca

## Warisan yang Sedikit Mengkilap dan Agak Aneh

Budi Purnomo, seorang pria yang kesehariannya lebih akrab dengan kurung kurawal dan titik koma ketimbang kilau murahan, mendapati dirinya mewarisi sesuatu yang sungguh di luar zona nyamannya: sebuah toko perhiasan. Bukan sembarang toko, melainkan "Kilau Abadi (Tapi Tidak Dijamin)", spesialis perhiasan imitasi yang terletak di sudut jalan yang bahkan oleh Google Street View dianggap terlalu depresif untuk didokumentasikan. Warisan ini datang dari Bibi Lasmi, seorang wanita yang keyakinannya pada astrologi hanya dilampaui oleh keyakinannya bahwa semua masalah di dunia dapat diselesaikan dengan *padding* yang cukup.

Toko itu sendiri adalah sebuah studi tentang kekacauan yang terorganisir, atau mungkin hanya kekacauan. Etalase-etalasenya dipenuhi perhiasan yang berkilauan dengan semangat putus asa, seperti bintang panggung veteran yang mencoba peran remaja. Namun, yang paling membingungkan Budi bukanlah kualitas barang dagangan yang meragukan, melainkan sistem inventaris dan penataan yang ditinggalkan Bibi Lasmi. Alih-alih daftar stok atau katalog, Bibi Lasmi meninggalkan serangkaian buku catatan tebal berisi... aturan gaya.

## Dokumen Aturan Objek Berkilau

"Ini bukan sekadar toko, Budi," kata Pak Haryanto, karyawan paruh baya yang tampaknya datang bersama inventaris toko, seperti *tooltip* yang tak bisa ditutup. "Ini adalah... ekosistem visual. Bibi Lasmi menyebutnya 'Penataan Hierarkis Objek Berkilau Berbasis Aturan' atau PHOBBA."

Budi membolak-balik buku catatan itu. Isinya memang aneh. Alih-alih deskripsi produk, terdapat entri seperti:

```css
/* Cincin Kawin Emas Imitasi Kelas C */
.cincin-emas-imitasi.kelas-c {
  display: block;
  margin-bottom: 1.5em; /* Beri ruang napas! */
  border: 1px dashed rgba(218, 165, 32, 0.3); /* Garis khayal untuk penandaan */
  box-shadow: 0 2px 4px rgba(0,0,0,0.1) !important; /* Harus terlihat sedikit menonjol, HARUS! */
  z-index: 2; /* Di atas gelang perak murahan */
}

#kalung-mutiara-plastik-utama {
  position: absolute;
  top: 10px;
  left: 50%;
  transform: translateX(-50%); /* Tengahkan secara paksa! */
  width: 80%; /* Jangan terlalu mendominasi */
  opacity: 0.85; /* Biar tidak terlalu norak */
}

.anting-anting:hover {
  transform: scale(1.05) rotate(2deg); /* Efek genit saat didekati */
  transition: transform 0.2s ease-in-out;
}
```

"Ini... ini seperti CSS," gumam Budi, otaknya yang terbiasa menata elemen di layar kini mencoba memproses bagaimana aturan *styling* ini diterapkan pada benda fisik.

"CSS?" Pak Haryanto mengerutkan kening. "Oh, maksudmu 'Cahaya Serasi Sempurna'? Ya, Bibi Lasmi sangat terobsesi dengan itu. Katanya, setiap perhiasan punya 'elemen' dan 'kelas'-nya sendiri. Penempatannya harus mengikuti 'aturan turunan' agar 'render'-nya di mata pelanggan optimal."

Budi mulai mengerti. Bibi Lasmi, dalam kearifan eksentriknya, telah menerapkan logika Cascading Style Sheets pada tatanan perhiasan imitasi. Etalase adalah `<body>`, setiap rak adalah `<div>`, dan setiap perhiasan adalah elemen HTML dengan kelas dan ID-nya sendiri. Masalahnya, dunia fisik tidak selalu patuh pada `!important`.

## Konflik Spesifisitas dan Pelanggan Bingung

Masalah pertama muncul ketika seorang pelanggan, Ibu Ratna yang terkenal cerewet dan memiliki selera yang tampaknya didesain oleh komite, menginginkan sepasang anting-anting (kelas `.anting-giwang-kristal.promo-akhir-pekan`) untuk dipasangkan dengan kalung (ID `#kalung-rantai-emas-palsu-premium`). Menurut buku aturan Bibi Lasmi, kedua item ini memiliki `margin` yang saling bertabrakan dan properti `float` yang tidak kompatibel.

"Tidak bisa, Bu," kata Pak Haryanto dengan wajah serius, setelah berkonsultasi dengan 'dokumentasi'. "Secara struktural, kombinasi ini akan menyebabkan 'keruntuhan layout visual'. Anting-anting akan 'tertimpa' oleh 'elemen dominan' kalung."

"Tertimpa bagaimana? Ini kan perhiasan, bukan bangunan!" seru Ibu Ratna, menunjuk ke arah anting dan kalung yang tergeletak damai di atas nampan beludru.

"Secara estetika, Bu!" tegas Pak Haryanto. "Mereka akan terlihat... *off*. Tidak *valid*. Mungkin akan menimbulkan pusing ringan jika dilihat terlalu lama."

Budi mencoba menengahi. "Mungkin kita bisa coba... *override* aturannya? Pakai `display: inline-flex`?"

Pak Haryanto menatapnya ngeri. "Mengubah aturan inti Bibi Lasmi? Itu bisa merusak seluruh 'stylesheet' toko! Bisa-bisa semua gelang tiba-tiba jadi `position: fixed` di langit-langit!"

Ibu Ratna pergi dengan kesal, menggumamkan sesuatu tentang toko sebelah yang perhiasannya mungkin lebih jelek tapi setidaknya tidak memerlukan gelar ilmu komputer untuk membelinya.

## Debugging Keruntuhan Etalase Global

Bencana sesungguhnya terjadi seminggu kemudian. Budi, dalam upaya membersihkan etalase utama (`#etalase-utama`), tanpa sengaja menggeser sebuah bros berbentuk kupu-kupu (`.bros-kupu-kupu.koleksi-lama { position: relative; }`) beberapa sentimeter ke kiri. Tanpa peringatan, seluruh isi etalase tampak bergeser secara acak. Kalung-kalung bertumpuk kacau (`div collapse`), cincin-cincin menggelinding ke sudut (`margin auto error`), dan beberapa anting tampak bergetar aneh (`animation: jitter 0.1s infinite`).

"Ya Tuhan! *Global scope cascade failure*!" pekik Pak Haryanto, hampir pingsan. "Bros itu pasti punya *selector* dengan spesifisitas tinggi yang mempengaruhi semua elemen *sibling*!"

Situasi genting. Seorang calon pembeli potensial, seorang pria berkumis tebal yang mencari "sesuatu yang berkilau tapi tidak menguras dompet untuk istri ketiga", berdiri di depan pintu, tampak ragu.

Budi berpikir cepat. Logika CSS mungkin absurd di dunia nyata, tapi jika sistemnya konsisten... Dia meraih spidol permanen dan selotip. "Pak Haryanto, cepat ambil label! Kita perlu menerapkan *inline style*!"

Mereka bekerja cepat. Budi 'menginspeksi elemen' dengan matanya, mencoba mencari tahu aturan mana yang menyebabkan kekacauan. Dia menempelkan label kecil bertuliskan `clear: both;` di bawah kalung yang bertumpuk. Dia menulis `overflow: hidden;` dengan spidol di dasar kotak cincin. Untuk anting yang bergetar, dia menempelkan selotip bertuliskan `animation: none !important;`.

Perlahan, etalase mulai kembali normal. Perhiasan-perhiasan itu seolah-olah menghela napas lega secara kolektif. Pria berkumis tebal itu masuk, kini tampak lebih yakin.

"Nah, begitu," kata Budi, menyeka keringat di dahinya. "Hanya perlu sedikit *refactoring*."

Pak Haryanto menatap Budi dengan penuh kekaguman. "Anda... Anda bisa membaca 'kode' Bibi Lasmi."

Kehidupan Budi di "Kilau Abadi (Tapi Tidak Dijamin)" mungkin akan penuh dengan bug visual dan konflik *styling*, tapi setidaknya dia tahu cara men-debugnya. Dan siapa tahu, mungkin suatu hari nanti dia bisa menjual perhiasan yang warnanya berubah tergantung *pseudo-class* `:hover` dari jari pelanggan. Potensinya tak terbatas, selama *browser* (alias mata pelanggan) mendukungnya.

---
**Illustration:** "A chaotic jewelry shop display case where necklaces are tangled like spaghetti code, rings are rolling downhill as if ignoring `margin: auto`, and a single butterfly brooch sits smugly with a CSS tag `#butterfly-brooch { position: absolute; z-index: 9999; /* The Root Cause! */ }` attached to it. A flustered shopkeeper wearing a programmer's t-shirt is frantically trying to fix the display using rolls of tape labeled `!important` and sticky notes with CSS properties like `clear: both;` written on them. The overall style is whimsical and slightly absurd, reminiscent of Heath Robinson contraptions."