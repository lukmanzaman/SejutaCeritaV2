# Riwayat Rusak Gara-Gara Salah Warna

## Departemen yang Seharusnya Tidak Pernah Ada

Di sudut paling berdebu dari gedung pemerintahan yang paling tidak penting, terjepit di antara Gudang Penyimpanan Klip Kertas Bekas dan Kantor Urusan Formulir Tiga Rangkap yang Hilang, berdirilah Departemen Penyesuaian Tampilan Kronologis (DPTK). Namanya terdengar megah, seolah-olah mereka bertanggung jawab atas perjalanan waktu atau semacamnya. Kenyataannya jauh lebih membosankan, atau setidaknya, *seharusnya* lebih membosankan. Tugas utama DPTK adalah mengarsipkan semua peristiwa sejarah umat manusia ke dalam format digital yang, karena keputusan birokrasi yang sangat aneh di akhir tahun 90-an, menggunakan struktur HTML dasar.

Mengapa HTML? Tidak ada yang benar-benar tahu. Legenda mengatakan bahwa kepala departemen saat itu baru saja mengikuti kursus kilat "Mendesain Web Pribadi Anda dalam 3 Hari" dan sangat terkesan dengan tag `<blink>`. Akibatnya, seluruh sejarah dunia, dari ledakan Big Bang (yang diberi tag `<h1>` dengan atribut `style="font-size: ridiculously-large;"`) hingga penemuan roti tawar (sebuah paragraf sederhana `<p>`), tersimpan dalam file-file `.html` raksasa.

Dan di sinilah peran Cascading Style Sheets (CSS) masuk. Seseorang, dalam momen pencerahan yang meragukan, berpikir bahwa sejarah akan lebih "mudah diakses" dan "menarik secara visual" jika diberi gaya. Maka, dibuatlah sebuah file `universal_history.css` yang maha kuasa, mengatur segalanya mulai dari warna latar belakang Zaman Batu hingga jenis font Deklarasi Kemerdekaan. Tentu saja, ini adalah ide yang buruk sekali.

## Krisis Kromatik di Hastings

Barnaby Flutter adalah seorang staf junior di DPTK, posisi yang biasanya hanya melibatkan memastikan server tidak terbakar dan sesekali mengganti tinta printer yang mencetak log peristiwa sejarah (yang ironisnya masih dicetak di kertas). Suatu Selasa pagi yang kelabu, Barnaby sedang menikmati secangkir teh yang rasanya seperti air bekas cucian piring ketika alarm berbunyi. Bukan alarm kebakaran, melainkan alarm "Inkonsistensi Estetika Historis Mayor", sebuah alarm yang bunyinya mirip bebek terjepit pintu otomatis.

Reginald Piffle, Kepala Arsiparis sekaligus satu-satunya orang di DPTK yang benar-benar mengerti (atau setidaknya *mengklaim* mengerti) CSS, berlari tergopoh-gopoh ke ruang server. Wajahnya lebih pucat dari perkamen abad pertengahan yang belum ditulisi. Di layar utama, terpampang visualisasi Pertempuran Hastings tahun 1066. Masalahnya, itu tidak terlihat benar.

"Demi jenggot Merlin yang terawat!" seru Reginald, sebuah ungkapan yang ia adopsi setelah maraton film fantasi akhir pekan lalu. "Lihat ini, Barnaby!"

Barnaby mendekat. Alih-alih pemandangan medan perang yang berlumpur dan berdarah seperti yang seharusnya, pasukan Normandia pimpinan William Sang Penakluk terlihat mengenakan baju zirah berwarna... *pink* menyala. Bukan pink lembut, tapi jenis pink yang akan membuat flamingo paling percaya diri pun merasa minder. Lebih buruk lagi, panah-panah yang ditembakkan oleh pemanah Inggris tampak terbang mundur, seolah-olah mereka tiba-tiba memutuskan untuk kembali ke busurnya dan memikirkan ulang pilihan karir mereka. Langitnya berwarna kuning polkadot hijau limau.

"Ada yang mengacaukan file CSS!" desis Reginald, matanya menyipit curiga ke arah Barnaby, lalu ke tumpukan donat sisa rapat kemarin, seolah keduanya sama-sama berpotensi melakukan sabotase digital. "Ini pasti ulah kelompok Revisionis Radikal Estetika! Mereka ingin menulis ulang sejarah dengan palet warna yang mengerikan!"

Kelompok Revisionis Radikal Estetika adalah momok teoretis yang sering dibicarakan Reginald saat bosan. Tidak ada bukti keberadaan mereka, tapi itu tidak menghentikan Reginald menyalahkan mereka atas segala hal, mulai dari koneksi internet yang lambat hingga teh Barnaby yang hambar.

## Debugging Sejarah dengan Kepanikan

Barnaby, yang pengetahuan CSS-nya terbatas pada tutorial online tentang cara membuat teks berputar, mulai panik. "Apa yang harus kita lakukan, Pak Piffle?"

"Tenang, Barnaby," kata Reginald, meskipun tangannya gemetar saat mencoba membuka file `universal_history.css` di editor teks kuno yang tampak seperti peninggalan Zaman Perunggu Digital. "Kita hanya perlu menemukan *selector* yang salah dan memperbaikinya. Mungkin seseorang menambahkan `!important` di tempat yang salah. Penggunaan `!important` secara sembrono dalam penataan sejarah adalah kejahatan terhadap kronologi!"

Mereka menelusuri ribuan baris kode CSS yang mengatur tampilan miliaran tahun sejarah. Ada aturan untuk warna dinosaurus (`.dinosaur { color: var(--earth-tone-mud); }`), gaya rambut Firaun (`.pharaoh-wig { font-family: 'Papyrus', sans-serif; /* Maaf */ }`), bahkan opasitas hantu di kastil-kastil Skotlandia (`.scottish-castle-ghost { opacity: 0.4; transition: opacity 0.5s ease-in-out; }`).

"Tunggu sebentar," gumam Barnaby, menunjuk sebaris kode yang tampak mencurigakan di bagian paling atas. Kode itu sederhana saja:

```css
body {
  background-color: limegreen;
  background-image: url('polkadot-yellow.png');
  animation: reverse-arrows 2s infinite linear;
}

.norman-armor, .conqueror-issue {
  background-color: hotpink !important;
  border: 2px dashed purple; /* Ditambahkan untuk penekanan dramatis? */
}

@keyframes reverse-arrows {
  from { transform: translateX(0); }
  to { transform: translateX(-100px); }
}
```

"Ini dia!" seru Reginald. "Siapa yang berani-beraninya menimpa gaya `body` global dan menambahkan aturan spesifik untuk baju zirah Norman dengan `!important`? Dan animasi panah mundur? Ini barbarisme digital!"

Reginald dengan cepat menghapus kode ofensif tersebut, mengetikkan perintah simpan dengan semangat seorang ksatria yang menghunus pedangnya. Mereka kembali ke visualisasi Pertempuran Hastings. Warna pink menyala menghilang, langit kembali normal (abu-abu kecoklatan yang menyedihkan, sesuai standar abad ke-11), dan panah-panah kembali terbang ke arah yang benar, siap menancap pada target yang tidak beruntung.

## Penemuan yang Mengecewakan (atau Mungkin Tidak)

Reginald bersandar dengan lega. "Lihat, Barnaby? Sedikit logika dan pemahaman mendalam tentang *specificity* CSS bisa menyelamatkan peradaban. Aku yakin para Revisionis itu sekarang sedang menggigit karpet karena frustrasi."

Namun, saat Reginald hendak menutup editor teks, matanya menangkap sesuatu di log perubahan file. Ada catatan kecil di samping kode yang baru saja dihapus: `/* RG Piffle - Tes palet warna untuk laporan tahunan DPTK - JANGAN LUPA DIHAPUS!!! */`.

Wajah Reginald berubah dari pucat menjadi semerah bit rebus dalam hitungan detik. Ternyata, bukan Kelompok Revisionis Radikal Estetika yang misterius. Bukan pula sabotase dari departemen sebelah (meskipun Kantor Urusan Formulir Tiga Rangkap yang Hilang memang punya motif). Pelakunya adalah Reginald Piffle sendiri. Dalam upayanya membuat laporan tahunan departemen yang membosankan terlihat lebih "ceria", ia tanpa sengaja mengaplikasikan gaya uji cobanya ke *seluruh* badan dokumen sejarah global, lengkap dengan `!important` untuk memastikan warna pink-nya benar-benar menonjol.

Barnaby menatap Reginald. Reginald menatap Barnaby. Keheningan yang canggung menyelimuti ruang server, hanya dipecahkan oleh dengungan samar komputer yang mungkin sedang mempertimbangkan ulang seluruh eksistensinya.

"Err," kata Reginald, merapikan dasinya yang sedikit miring. "Sepertinya... eh... ada sedikit kesalahan konfigurasi minor. Pekerjaan bagus menemukan anomali itu, Barnaby. Mungkin aku akan mempertimbangkanmu untuk kenaikan jabatan... atau setidaknya voucher donat tambahan."

Barnaby hanya bisa mengangguk pelan, bertanya-tanya apakah sejarah benar-benar ditulis oleh para pemenang, atau hanya oleh birokrat yang ceroboh dengan akses ke file CSS global. Yang jelas, ia memutuskan untuk tidak pernah lagi memandang warna pink dengan cara yang sama. Dan mungkin, hanya mungkin, ia akan mulai belajar CSS lebih serius. Siapa tahu kapan lagi sejarah butuh diselamatkan dari selera warna yang buruk.

---
**Illustration:** "A frantic, balding man in a tweed jacket (Reginald Piffle) staring in horror at a computer screen displaying lines of CSS code, while next to him, a younger, bewildered man (Barnaby) points at a historical depiction of the Battle of Hastings on another screen where Norman knights are inexplicably wearing garish hot pink armor under a yellow and green polka-dot sky."