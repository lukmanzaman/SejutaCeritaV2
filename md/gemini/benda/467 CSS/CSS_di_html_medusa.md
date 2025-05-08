# Rambut Bergaya Batu

## Tentang CSS, Kopi Buruk, dan Ancaman Pengerasan Permanen

Di lantai tujuh belas Gedung Pencakar Langit Aspirasi Setinggi Angkasa (yang ironisnya hanya memiliki dua puluh lantai dan aspirasi utamanya adalah agar liftnya berfungsi lebih dari tiga hari berturut-turut), berdirilah kantor pusat PixelPerfect Solutions. Sebuah nama yang menyiratkan kesempurnaan visual, namun kenyataannya lebih sering mendekati kekacauan piksel acak setelah secangkir kopi ketiga dari mesin otomatis mereka yang meragukan.

Di sinilah Dina Gorgonia bekerja. Dina adalah seorang *frontend developer* yang luar biasa berbakat. Kode CSS-nya begitu elegan, begitu efisien, seolah-olah ditenun oleh dewi-dewi Yunani kuno yang sedang bosan. Yang, sejujurnya, tidak terlalu jauh dari kebenaran, meski Dina lebih suka tidak membahas silsilah keluarganya saat wawancara kerja. Ada alasan mengapa dia selalu memakai kacamata hitam Ray-Ban Aviator ukuran jumbo di dalam ruangan dan syal kasmir tebal yang melilit lehernya bahkan saat AC kantor mati (yang terjadi lebih sering dari yang diakui departemen HR). Rambutnya, bisa dibilang, adalah sebuah *statement piece* yang lebih baik dibiarkan tidak terdeskripsikan dalam memo perusahaan.

Masalah dimulai pada hari Selasa. Selasa selalu menjadi hari yang buruk di PixelPerfect. Itu adalah hari setelah Senin (yang jelas buruk) tetapi masih terlalu jauh dari Jumat (yang secara teoretis bagus, kecuali jika ada *deployment* mendadak). Hari itu, *website* klien terbaru mereka, "Karpet Terbang Aladeen - Pengiriman Cepat, Pertanyaan Dilarang", mulai menunjukkan perilaku aneh. Beberapa gambar produk tampak... kaku. Tombol "Beli Sekarang" seolah membeku dalam keengganan. Animasinya tidak berjalan mulus, melainkan tersendat-sendat seperti robot yang kehabisan oli dan mempertanyakan tujuan hidupnya.

Budi Santoso, *backend engineer* andalan PixelPerfect yang hidup dalam kondisi kafein tinggi dan kecemasan laten, adalah orang pertama yang menyadarinya. "Din, lihat ini," katanya, menunjuk layar monitornya dengan jari gemetar. "CSS kamu bikin ulah lagi?"

Dina menyesuaikan kacamatanya, mencondongkan tubuh ke depan. Ular-ular kecil di balik syalnya mendesis pelan, mungkin mengomentari kualitas *rendering* peramban Budi. "Aneh," gumam Dina. "Sepertinya ada properti `transform` yang bentrok dengan `filter: grayscale(100%) brightness(0.5)` yang saya terapkan untuk efek *hover*. Tapi seharusnya tidak membuatnya jadi... *stone-cold* begini."

Budi bergidik mendengar pilihan kata Dina. "Jangan bilang *stone-cold*," bisiknya. "Istilah itu bikin aku merinding sejak insiden dengan patung hamster di meja kerja Rina minggu lalu." (Rina dari bagian *marketing* bersumpah hamster peliharaannya berubah jadi pajangan batu setelah Dina menatapnya terlalu lama karena Rina menumpahkan latte di *keyboard* mekanikal kesayangan Dina).

"Itu hanya kebetulan," sahut Dina datar, meski salah satu ular kecil di balik syalnya tampak menyeringai. "Mungkin ini masalah *specificity* atau ada *selector* yang terlalu *!important*."

## Debugging Dengan Konsekuensi Berat

Hari-hari berikutnya adalah neraka *debugging*. Pak Herman, sang manajer proyek yang model rambutnya tampak menentang gravitasi dan akal sehat, mondar-mandir dengan cemas. "Klien mengeluh! Mereka bilang karpet terbang mereka terlihat seperti baru keluar dari zaman batu! Ini mempengaruhi citra merek!" serunya dalam rapat pagi yang diadakan di ruang rapat bernama "Inovasi" (yang ironisnya tidak memiliki jendela dan berbau seperti kaus kaki basah).

"Mungkin *server*-nya lambat," usul Budi, mencoba mengalihkan perhatian dari *frontend*.

"Tidak mungkin!" balas Dina, sedikit terlalu keras. Kacamatanya melorot sepersekian inci, memperlihatkan kilatan mata yang aneh sebelum dia cepat-cepat memperbaikinya. "Kode *backend* kamu yang mungkin mengirim data dalam format yang salah, menyebabkan *layout shifting* yang memicu *rendering bug* di CSS."

"Oh ya? Buktikan!" tantang Budi.

Perdebatan sengit tentang *API endpoints*, *JSON parsing*, dan keutamaan Flexbox versus Grid memenuhi ruang rapat. Pak Herman hanya bisa memijat pelipisnya, berharap masalah ini selesai sebelum presentasi besar hari Jumat.

Siang itu, saat Budi sedang mencoba mereplikasi *bug* di komputernya, Dina berdiri di belakangnya, mengamati kode. "Coba tambahkan `position: fixed` pada *container* utama," saran Dina. "Mungkin itu akan menghentikan elemen-elemen itu bergerak liar."

Budi mengetikkan kode itu. Tiba-tiba, *mouse* di tangannya terasa sangat berat. Sangat dingin. Dia mengangkatnya dan menatap ngeri. *Mouse* itu tidak lagi terbuat dari plastik hitam murahan. Warnanya abu-abu kusam, teksturnya kasar, dan beratnya seperti batu bata kecil. Itu adalah replika sempurna *mouse*-nya, terbuat dari batu granit solid.

"Dina..." bisik Budi, suaranya tercekat.

Dina menatap *mouse* batu itu, lalu ke Budi, lalu kembali ke *mouse*. Salah satu ular di balik syalnya berbisik sesuatu yang terdengar seperti, "Ups."

"Pasti *mouse* murahan," kata Dina cepat. "Mungkin korsleting atau semacamnya. Coba pakai yang lain." Dia mendorong Budi menjauh dari meja dan duduk di depan komputer. Dengan jari-jari lincah, dia mulai mengetik.

## Solusi Gaya Cascading

Kamis malam. *Deadline* tinggal beberapa jam lagi. Pak Herman sudah mencapai tingkat kepanikan yang biasanya hanya terlihat pada orang yang menyadari dompetnya tertinggal di taksi setelah perjalanan lintas kota. "Kalau besok pagi *website* ini belum benar, akan ada kepala yang bergulir!" ancamnya, menatap tajam ke arah Dina dan Budi.

Di kubikelnya yang remang-remang, diterangi hanya oleh cahaya monitor, Dina menatap kode CSS yang bermasalah. Ratusan baris kode, saling tumpang tindih, saling menimpa, sebuah kekacauan *cascading* yang mengancam karirnya. Tekanan begitu besar. Frustrasi memuncak. Tanpa sadar, dia mengusap dahinya, menyenggol kacamatanya hingga terlepas dan jatuh ke pangkuannya.

Matanya, yang biasanya tersembunyi, kini terbuka lebar, menatap langsung ke layar. Layar itu penuh dengan kode:

```css
.product-image:hover {
  transform: scale(1.1); /* Tadinya bikin kaku? */
  filter: grayscale(100%) brightness(0.5); /* Ini penyebabnya? */
  transition: all 0.3s ease;
  cursor: not-allowed; /* Kenapa kursornya begini? */
}

.buy-button.frozen {
  pointer-events: none;
  opacity: 0.6;
  background-color: #888; /* Warna batu! */
}
```

Di kubikel sebelah, Budi, yang didorong oleh campuran putus asa dan rasa ingin tahu yang berbahaya, mengintip dari balik partisi. Dia tidak melihat mata Dina secara langsung, hanya pantulannya yang samar di layar monitor Dina yang sedang menampilkan latar belakang gelap mode *dark*. Itu hanya sekilas, sepersekian detik, tapi cukup.

Sebuah sensasi aneh menjalari tubuh Budi. Kekakuan. Dingin. Dia mencoba menggerakkan jarinya, tetapi rasanya seperti terjebak dalam semen basah. Dia melirik ke bawah ke *mouse* pengganti yang sedang dipegangnya. Perlahan, warnanya berubah dari hitam menjadi abu-abu berbintik. Bentuknya melunak sejenak sebelum mengeras menjadi patung tikus kecil dari batu. Lagi.

"Oh tidak," desah Budi, suaranya serak.

Di saat yang sama, Dina tersentak sadar. Dia melihat pantulan wajahnya sendiri di layar, melihat kengerian di mata Budi (yang mulai membatu), dan menyadari apa yang telah terjadi. Kepanikan melandanya, tapi kali ini, kepanikan seorang profesional. Dengan kecepatan kilat, jemarinya menari di atas *keyboard*, mengetikkan baris-baris kode penyelamat:

```css
/* QUICK FIX - JANGAN TANYA KENAPA !!! */
* {
  transition: all 0.5s ease-in-out !important;
  animation: unfreezeEverythingNow 1s forwards;
  will-change: transform, filter; /* Semoga ini membantu */
}

@keyframes unfreezeEverythingNow {
  from {
    filter: grayscale(80%) brightness(0.6) contrast(0.8);
    transform: scale(0.98) rotate(-1deg); /* Sedikit goyang biar hidup */
    opacity: 0.8;
  }
  to {
    filter: none;
    transform: scale(1) rotate(0deg);
    opacity: 1;
  }
}

/* Hapus kelas aneh ini nanti */
.frozen {
  animation: none !important; /* Override animasi pembekuan */
  pointer-events: auto !important;
  opacity: 1 !important;
  background-color: initial !important;
}

/* Dan semoga mouse Budi kembali normal */
body {
  cursor: default !important;
}
```

Dia menekan Enter. Layar berkedip. Di *website* "Karpet Terbang Aladeen", semua elemen yang kaku tiba-tiba bergerak luwes. Animasinya halus. Tombol "Beli Sekarang" bersinar menggoda. Semuanya kembali normal, bahkan mungkin lebih baik dari sebelumnya.

Di kubikel sebelah, Budi merasakan kehangatan kembali menjalarinya. Kekakuan itu hilang. Dia melihat *mouse* di tangannya. Batu itu retak, pecah, dan kembali menjadi plastik hitam murah, meskipun ada beberapa bekas retakan halus yang tersisa sebagai suvenir.

Jumat pagi, Pak Herman tersenyum lebar. Klien senang. Presentasi sukses. "Kerja bagus, tim!" katanya riang. "Dina, bonus kecil untukmu karena menemukan solusi di saat genting. Budi, kenapa wajahmu pucat sekali? Kurang tidur?"

Budi hanya bisa menggeleng lemah. Belakangan hari itu, dia mengajukan permohonan pindah ke proyek *database maintenance*, sejauh mungkin dari *frontend* dan tatapan mata tertentu.

Dina menerima bonusnya dengan senyum tipis. Mungkin sudah waktunya berinvestasi pada kacamata las, pikirnya. Atau mungkin, belajar *backend* terdengar lebih aman. Setidaknya, *query* SQL tidak akan secara tidak sengaja mengubah DBA menjadi patung garam. Mungkin.

---
**Illustration:** "A humorous scene in a chaotic modern office cubicle farm. In the center, a woman (Medusa, but trying to look normal) with oversized dark sunglasses and a thick scarf obscuring snake-like hair frantically types on a computer. Next to her, a terrified male colleague stares in horror at his computer mouse, which has visibly turned into a small granite statue. Floating CSS code snippets like `filter: grayscale(100%)` and `cursor: not-allowed;` surround them. The overall style is cartoonish and absurd, capturing the panic and bizarre situation."