# Ketika Bumi Kehilangan Sudutnya

## Kode yang Mengguncang Dunia (Secara Harfiah)

Renggo Klabuster adalah seorang pria yang hidupnya diatur oleh dua hal: kafein dosis tinggi dan keyakinan teguh bahwa setiap elemen `<div>` di alam semesta harus memiliki `margin` dan `padding` yang sempurna secara matematis. Sebagai seorang *Front-End Artisan* (begitu ia menyebut dirinya di profil LinkedIn-nya, mengabaikan fakta bahwa pekerjaannya sebagian besar melibatkan pertarungan sengit dengan Internet Explorer versi purba), Renggo sedang mengerjakan proyek terbaru yang diberikan oleh bosnya yang penuh teka-teki, Ibu Pertiwi Pertamawati. Proyek itu: peta dunia interaktif untuk situs web Asosiasi Penggemar Sendok Teh Berkarat Internasional (APSTBI).

"Pastikan tampak... *berwibawa*, Renggo," kata Ibu Pertiwi melalui interkom yang suaranya terdengar seperti desisan ketel bocor. "Tapi juga... *menggigit*. Seperti sendok teh yang sudah teroksidasi dengan indah."

Renggo menghela napas. Menerjemahkan metafora kuliner Ibu Pertiwi ke dalam CSS adalah tantangan tersendiri. Saat ini, masalah utamanya adalah benua-benua sialan itu. Elemen-elemen `<div>` yang mewakili daratan tampak sedikit... berantakan. Afrika sedikit terlalu dekat dengan Amerika Selatan, seolah mereka sedang bergosip. Australia tampak menggantung kesepian di pojok kanan bawah, seperti tamu pesta yang canggung.

"Baiklah, mari kita rapikan sedikit geografi ini," gumam Renggo pada monitornya, yang membalas dengan kedipan kursor yang apatis. Jemarinya menari di atas keyboard, mengetikkan baris-baris kode dengan semangat seorang komponis yang sedang menciptakan simfoni.

```css
#australia {
  margin-right: 20px; /* Beri sedikit ruang pribadi, Bung! */
  border: 1px solid #8B4513; /* Warna tanah yang bersahaja */
  border-radius: 15px; /* Sedikit melengkung agar tidak terlalu kaku */
  box-shadow: 5px 5px 10px rgba(0,0,0,0.2); /* Efek 3D subtil */
}

#italia {
  transform: rotate(2deg); /* Sedikit miring agar lebih dinamis */
  transition: transform 0.3s ease-in-out; /* Animasi halus saat hover */
}

#inggris-raya {
  position: relative;
  left: -3px; /* Geser sedikit ke kiri, biar pas */
}
```

Dia menambahkan beberapa penyesuaian lagi, memastikan setiap negara memiliki `padding` internal yang cukup untuk "bernapas" dan `z-index` yang benar agar tidak ada negara yang secara tidak sengaja tenggelam di bawah lautan (`#ocean { z-index: -1; }`, tentu saja). Di suatu tempat dalam hiruk-pikuk penyesuaian itu, jarinya terpeleset. Dia tanpa sadar mengetik `geographical-interface-protocol: active;` sebelum segera menghapusnya dan melanjutkan pekerjaannya. Ah, paling banter hanya komentar typo yang akan dihapus linter nanti. Puas dengan kerapian visual di layarnya, Renggo menekan `Ctrl+S`, lalu menyeruput kopinya yang sudah dingin.

## Ketika Pantai Menjadi Terlalu Melengkung

Keesokan paginya, Renggo terbangun oleh suara notifikasi ponselnya yang meraung-raung seperti sekawanan serigala digital. Grup chat kantornya meledak dengan tautan berita.

**Berita Utama 1:** "FENOMENA ANEH: Pantai Timur Australia Tiba-Tiba Melengkung Sempurna!"
**Berita Utama 2:** "BAYANGAN RAKSASA MISTERIUS Muncul di Sebelah Semenanjung Italia!"
**Berita Utama 3:** "PERGESERAN TEKTONIK MIKRO? Inggris Raya Dilaporkan Bergeser Beberapa Meter ke Barat!"

Renggo mendengus. "Hoax lagi. Orang-orang ini akan percaya apa saja." Dia menyeret dirinya ke meja kerja, siap melanjutkan penyempurnaan peta APSTBI. Dia melirik kodenya. `border-radius: 15px;` pada `#australia`. `box-shadow` pada `#italia`. `left: -3px;` pada `#inggris-raya`.

Sebuah perasaan tidak nyaman mulai merayapi tulang punggungnya, seperti laba-laba berkaki dingin yang memakai sepatu bot kecil. "Tidak mungkin," bisiknya. Tapi rasa ingin tahu, musuh bebuyutan produktivitas, mulai mengambil alih. Dengan tangan gemetar, dia mengubah nilai `border-radius` Australia menjadi `50%`. Lingkaran sempurna. Dia menekan `Ctrl+S`.

Ponselnya langsung berdering. Itu Ibu Pertiwi.
"Renggo, sayang!" Suaranya melengking gembira. "Jenius! Australia bulat itu... *ikonik*! Sangat post-modern! Klien APSTBI akan *menggila*! Aku baru saja melihatnya di berita satelit langsung!"

Mulut Renggo terbuka. Berita satelit? Jadi... itu nyata? CSS-nya... mengubah bentuk planet? Pikiran itu begitu absurd, begitu melanggar hukum fisika dan kewarasan, sehingga otaknya nyaris tidak bisa memprosesnya.

"Tapi, Bu..."
"Tidak ada tapi, Renggo! Teruskan! Mungkin buat Afrika sedikit... *zigzag*? Atau beri Amerika Selatan efek gradien pelangi? Oh, dan Skandinavia, mungkin bisa dibuat sedikit transparan? Pikirkan kemungkinan artistiknya!" Klik. Ibu Pertiwi menutup telepon, meninggalkan Renggo dalam keheningan yang dipenuhi kepanikan eks... ah, bukan, kepanikan *geografis*.

Komputernya mengeluarkan suara bip lembut. Sebuah jendela notifikasi muncul dari aplikasi AI pendamping kodingnya, 'KodeKawan 3000'.
`[KodeKawan]: Saran: Mungkin jangan terapkan 'display: none;' pada negara manapun. Implikasinya bisa... signifikan.`

"Terima kasih, KodeKawan. Sangat membantu," gerutu Renggo.

## Menggali Jejak Digital Bapak Bronto

Panik mulai mereda, digantikan oleh tekad seorang developer yang menghadapi bug paling aneh dalam karirnya. Ini pasti bukan hanya kesalahannya. Pasti ada penjelasan lain. Dia mulai menggali lebih dalam ke dalam basis kode proyek, melewati lapisan-lapisan `<div>` bersarang dan aturan `@media` yang rumit.

Dia menemukan direktori tersembunyi bernama `/legacy_code_do_not_touch_or_earth_implodes/`. Di dalamnya, ada file-file dengan nama-nama aneh: `pangaea_refactor_v2.js`, `continental_drift_optimization.css`, dan satu file yang membuatnya merinding: `world_domination_through_styling.css`.

Dengan rasa takut, dia membukanya. Isinya bukan kode, melainkan sebuah manifesto panjang yang ditulis oleh developer sebelumnya, seorang pria bernama Bronto Saurusman (nama asli, menurut catatan HRD). Pak Bronto, ternyata, adalah seorang visioner yang gila. Dia percaya bahwa ketidakteraturan geografi global adalah sumber utama inefisiensi birokrasi. Solusinya? Menghubungkan antarmuka penataan gaya web (CSS) langsung ke medan geomagnetik Bumi melalui jaringan satelit cuaca yang salah dikonfigurasi dan sedikit dimodifikasi. Tujuannya: memungkinkan "penyesuaian estetika planet secara *real-time*".

*Catatan dari Bronto:* "Properti `geographical-interface-protocol` adalah kuncinya. Saat ini non-aktif secara default. Aku meninggalkannya di kode utama, terkomentari, sebagai pengingat akan potensi utopis (atau distopis, tergantung sudut pandang) dari pekerjaan ini. JANGAN PERNAH MENGAKTIFKANNYA KECUALI ANDA SIAP UNTUK REVOLUSI ESTETIKA GLOBAL. P.S. Jika terjadi kesalahan katastrofik, solusi reset darurat ada di komentar paling jelas di file `main.css`. Sengaja kubuat begitu. Siapa sangka solusi ada di depan mata?"

Renggo membeku. Dia ingat jari terpeleset itu. Dia *pasti* tidak sengaja mengaktifkan protokol itu sesaat sebelum menyimpannya, cukup lama untuk sistem menerimanya sebagai perintah permanen. Dia bukan penyebabnya, tapi dia yang menarik pelatuknya. (`[KodeKawan]: Analisis: Peluang kesalahan pengguna ~98.7%. Peluang konspirasi reptilian ~1.3%.`)

Dia buru-buru membuka `main.css`. Di antara ribuan baris kode, ada sebuah komentar yang mencolok, yang selalu dia anggap sebagai lelucon internal yang buruk:

```css
/* ============================================= */
/* BAGIAN INI SANGAT PENTING SEKALI JANGAN DIHAPUS */
/* Warisan dari Proyek Pangaea 2.0 - JANGAN HAPUS */
/* KECUALI INGIN BENUA JADI PUDING NANGKA. */
/* Percayalah. Aku sudah mencobanya. Tidak cantik. */
/* ============================================= */
```

Puding nangka? Solusi reset darurat? *Hidden in plain sight*. Pak Bronto benar-benar gila, tapi mungkin jenius dalam kegilaannya.

## Operasi Reset Puding Nangka

Waktu hampir habis. Presentasi APSTBI tinggal beberapa jam lagi. Dunia masih dalam kondisi geografis yang aneh. Berita melaporkan bahwa upaya untuk "memperbaiki" bayangan Italia dengan lampu sorot raksasa telah gagal total, hanya menyebabkan burung camar kebingungan massal. Australia yang bulat telah menjadi daya tarik wisata baru, lengkap dengan penjualan kaos "Aku Bulat di Australia".

Renggo menarik napas dalam-dalam. Dia memposisikan kursornya di awal komentar keramat itu. Menghapusnya terasa salah, seperti melanggar hukum alam atau aturan tata bahasa suci. Tapi catatan Pak Bronto mengatakan ini adalah satu-satunya cara.

Dia menekan `Delete`. Lalu `Backspace` beberapa kali hingga komentar itu lenyap. Dia menekan `Ctrl+S`.

Tidak ada kilatan cahaya dramatis. Tidak ada suara gemuruh. Hanya keheningan. Komputernya berdengung seperti biasa. Dia membuka tab berita.

Perlahan, laporan mulai masuk. Australia kembali ke bentuknya yang tidak beraturan dan akrab. Bayangan Italia memudar. Inggris kembali ke posisi semula (kurang lebih). Dunia tampak... normal.

Tapi ada yang aneh. Situs web APSTBI yang sedang dia kerjakan tiba-tiba berubah total. Latar belakangnya kini berkedip-kedip antara magenta dan hijau limau. Semua teks ditampilkan dalam font Comic Sans. Itu adalah... mimpi buruk desain.

Dia memeriksa `main.css`. Ternyata, menghapus komentar itu tidak hanya memicu reset geografis, tapi juga mengaktifkan *stylesheet* darurat Pak Bronto, yang tampaknya dirancang oleh seseorang yang kehilangan taruhan setelah pesta kantor yang sangat buruk.

`[KodeKawan]: Analisis: Estetika visual terdegradasi sebesar 97%. Fungsi geografis pulih sebesar 99.8%. Terdapat anomali residual minor: Madagaskar sedikit miring 0.5 derajat. Disarankan untuk tidak memperbaikinya.`

Renggo menatap layar dengan ngeri. Dia menyelamatkan dunia, tapi dengan mengorbankan selera desainnya. Madagaskar miring? Setidaknya itu tidak berbentuk puding.

Telepon berdering lagi. Ibu Pertiwi.
"Renggo! Apa yang terjadi? Peta dunianya... normal lagi! Dan... *berkedip*? Ini... menarik secara retro, tapi klien APSTBI mungkin lebih suka Australia bulat."

"Maaf, Bu," kata Renggo, suaranya lelah. "Ini... versi stabilnya. Ada beberapa masalah teknis dengan protokol antarmuka geografis."

"Hmm, begitu," kata Ibu Pertiwi, terdengar agak kecewa. "Baiklah. Setidaknya Comic Sans itu punya semacam... pesona naif. Kirim saja. Mungkin mereka suka ironinya."

Renggo menutup telepon dan mengistirahatkan kepalanya di meja. Dia menyelamatkan dunia dari CSS-nya sendiri, hanya untuk terjebak dengan desain web terburuk sepanjang masa. Dia menambahkan satu komentar terakhir di bagian atas `main.css`:

`/* Jangan tanya. Serius. Dan jangan sentuh Madagaskar. */`

Dunia mungkin aman, tetapi kewarasan Renggo Klabuster telah di-`transform: rotate(180deg);`.

---
**Illustration:** "A frantic web developer named Renggo Klabuster staring in horror at his computer screen. The screen shows CSS code on one side and a distorted world map on the other: Australia is perfectly round, Italy has a literal shadow next to it, and the UK is slightly shifted. Behind him, his eccentric boss, Ibu Pertiwi, beams with artistic satisfaction. The office is slightly chaotic. Use a quirky, slightly cartoonish style reminiscent of humorous science fiction illustrations. Add a small, slightly tilted island representing Madagascar on the map."