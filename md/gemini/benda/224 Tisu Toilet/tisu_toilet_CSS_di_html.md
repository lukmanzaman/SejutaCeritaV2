# Manifesto Margin Tisu Toilet

## Insiden Perforasi yang Meresahkan

Barnaby Clutterbuck adalah seorang pria yang hidupnya diatur oleh logika ketat Cascading Style Sheets. Baginya, dunia adalah sebuah halaman web raksasa yang buruk pengkodeannya. Tata letak trotoar yang tidak rata adalah `margin` yang tidak konsisten. Warna langit yang kadang biru pucat kadang kelabu adalah `background-color` yang gagal di-render dengan benar. Dan antrean di supermarket adalah contoh sempurna dari `display: block;` yang diterapkan secara serampangan pada elemen manusia.

Namun, masalah terbesar dalam hidup Barnaby saat ini bukanlah inkonsistensi estetika alam semesta, melainkan sesuatu yang jauh lebih mendasar, lebih intim, dan, terus terang, lebih berserat: tisu toilet di kantor Innovate Solutions Inc.

Semuanya dimulai pada suatu Selasa pagi yang lembap. Barnaby, setelah menyelesaikan ritual paginya yang melibatkan kopi dengan rasio air-bubuk yang diukur secara presisi (menggunakan variabel `--kopi-kuat: 8.7g;`), mengunjungi fasilitas sanitasi di lantai tiga. Saat tangannya meraih gulungan tisu putih nan lembut itu, sesuatu terasa salah. Sobekannya. Alih-alih mengikuti garis perforasi yang seharusnya rapi dan tegas—sebuah `border-bottom: 1px dotted #ccc;` yang elegan—sobekan itu compang-camping, tidak rata, seperti `div` yang dipaksa `float: left;` tanpa `clear: both;`.

"Aneh," gumam Barnaby, memeriksa ujung sobekan dengan tatapan seorang ahli tipografi yang menemukan kerning yang salah pada huruf kapital Q. "Ini... ini tidak *valid*."

## Investigasi Serat dan Sintaks

Hari-hari berikutnya, fenomena ini terus berlanjut, bahkan memburuk. Kadang tisu sobek terlalu pendek, seperti `max-width: 50px;`. Di hari lain, ia meregang tanpa putus, seolah properti `overflow: visible;` diterapkan secara paksa. Barnaby mulai mencatat temuannya dalam sebuah dokumen `toilet-paper.css`, lengkap dengan komentar terperinci.

```css
/* Masalah Tisu Toilet Kantor - Lantai 3, Kabin 2 */

.tisu-gulungan {
  font-family: 'Serat Halus', sans-serif; /* Spekulatif */
  line-height: 1.2; /* Perforasi terlalu dekat? */
  margin-bottom: inconsistent !important; /* INI MASALAH UTAMANYA! */
  padding: 0; /* Terlihat tidak ada padding */
  border-style: dotted;
  border-color: #ccc;
  border-width: 1px 0; /* Hanya top dan bottom? */
  /* Apakah ada media query berdasarkan kelembaban? */
  @media (humidity > 60%) {
    .tisu-gulungan {
      opacity: 0.8; /* Terasa sedikit lembek? */
      tear-resistance: increased; /* Sulit disobek?? */
    }
  }
}
```

Tentu saja, properti `tear-resistance` tidak ada dalam spesifikasi W3C mana pun, tapi Barnaby merasa itu adalah deskripsi yang paling pas.

Dia mencoba membawa masalah ini ke Reginald Piffle, manajer kantor yang berkomunikasi nyaris seluruhnya melalui jargon bisnis yang tidak berarti.

"Barnaby," kata Piffle, menyilangkan tangan di depan dada sambil bersandar di kusen pintu kantornya yang berpanel kayu imitasi (`background-image: url('wood-texture.jpg'); border: 1px solid #8B4513;`), "kita perlu fokus pada *synergy* dan *leveraging core competencies*. Isu tisu toilet ini... apakah ini benar-benar *mission-critical*? Mari kita *think outside the roll* sejenak."

Barnaby mencoba menjelaskan analogi CSS-nya, tentang bagaimana struktur dan presentasi adalah segalanya, bahkan dalam hal kebutuhan paling dasar. Piffle hanya mengangguk perlahan, matanya berkaca-kaca. "Baiklah, Barnaby. Lakukan *deep dive* jika perlu, tapi pastikan ada *actionable insights* dan ROI yang jelas di akhir *sprint*."

Barnaby mundur perlahan, menyadari bahwa menjelaskan `box-sizing: border-box;` pada Piffle akan lebih sulit daripada mencoba men-debug JavaScript menggunakan palu.

## Teori Alternatif dan Kebuntuan Kode

Selanjutnya, Barnaby mendekati Brenda Gasket, petugas kebersihan veteran yang telah melihat lebih banyak drama kantor terungkap di dekat tempat sampah daripada yang bisa dibayangkan oleh penulis naskah sinetron mana pun. Brenda memiliki teorinya sendiri.

"Itu pasti tikus, Nak," katanya sambil menyemprotkan cairan pembersih beraroma pinus (`aroma: pine-fresh !important;`) ke permukaan wastafel. "Tikus-tikus sekarang pintar. Mereka mungkin menggerogoti perforasinya biar lebih gampang dibawa ke sarang. Atau mungkin ini ulah hantu Pak Henderson dari Akunting yang dulu pernah tersandung kabel printer di dekat sini. Dia benci sekali pemborosan kertas."

Barnaby mempertimbangkan hipotesis tikus (`rodent-interference: high;`) dan hantu (`paranormal-activity: suspected;`), tapi keduanya terasa kurang elegan dibandingkan penjelasan berbasis CSS. Tikus tidak mungkin menciptakan inkonsistensi `margin` yang begitu spesifik, dan hantu Pak Henderson kemungkinan besar akan lebih peduli pada tagihan listrik daripada perforasi tisu.

Kegilaan Barnaby mencapai puncaknya ketika dia membawa penggaris dan *digital caliper* ke toilet untuk mengukur panjang rata-rata setiap lembar tisu. Rekan-rekannya mulai berbisik. Ada yang menduga dia sedang stres berat menjelang *deadline* proyek. Ada yang mengira dia diam-diam sedang menulis novel eksperimental tentang perlengkapan kamar mandi.

## Pencerahan di Ujung Gulungan

Suatu sore, saat sedang frustrasi mencoba men-debug kode CSS untuk *pop-up* iklan menyebalkan di situs web klien (properti `position: fixed; z-index: 9999;` memang sumber segala kejahatan modern), Barnaby tanpa sengaja menumpahkan kopinya ke *keyboard*. Saat membersihkan kekacauan itu, dia melihat email lama dari departemen IT tentang pembaruan sistem *smart building* kantor.

Sistem itu, yang bernama "OmniCorp Facility Management Suite 9000", mengontrol segalanya: suhu AC, intensitas cahaya, bahkan *dispenser* sabun otomatis. Barnaby membukanya karena penasaran. Antarmukanya mengerikan—penuh gradien `aqua` dan `lime` yang menyakitkan mata—tetapi ada bagian konfigurasi untuk "Perlengkapan Sanitasi".

Dan di sanalah dia menemukannya. Tersembunyi di bawah submenu "Manajemen Konsumsi Kertas", ada sebuah *field input* aneh berlabel "Konfigurasi Output Perforasi Tisu (Mode Eksperimental - JANGAN SENTUH)". Isinya adalah serangkaian kode yang tampak mencurigakan, mirip CSS, tapi jelas ditulis oleh seseorang yang belajar *coding* dari forum internet tahun 1998.

```javascript
// Fungsi Atur Panjang Tisu v0.1 - by Kevin (Intern Magang)
function setTearLength(floor, humidity, dayOfWeek) {
  let baseLength = 10; // cm, default
  let style = '';
  if (floor == 3 && humidity > 55) {
    style += 'margin-bottom: random(1, 5)px; '; // Nah ini dia!
    style += 'border-style: dashed !important; ';
  }
  if (dayOfWeek == 'Tuesday') {
    style += 'max-width: 7cm; overflow: hidden; '; // Sobekan pendek hari Selasa!
  } else {
    style += 'line-height: 1.1; '; // Perforasi lebih rapat?
  }
  // TODO: Tambahkan logika untuk fase bulan?
  applyStyleToDispenser('toilet-floor-' + floor, style);
}
```

Jantung Barnaby berdebar kencang. Itu dia! Bukan tikus, bukan hantu, bukan pula kegilaannya sendiri. Itu adalah *bug*! Sebuah *bug* yang mengerikan, ditulis dengan buruk, yang mencoba menerapkan logika *styling*—lengkap dengan `margin-bottom` acak dan `max-width` kondisional—pada mekanisme fisik *dispenser* tisu toilet. `random(1, 5)px`! Betapa barbarnya!

## Resolusi dan Refleksi Serat

Dengan bukti tak terbantahkan ini (screenshot dan log sistem), Barnaby menghadap tim IT. Awalnya mereka skeptis, mengira Barnaby hanya berhalusinasi akibat terlalu banyak menatap layar. Tapi ketika dia menunjukkan baris kode `margin-bottom: random(1, 5)px;`, salah satu teknisi IT senior, seorang wanita bernama Gladys yang biasanya pendiam, terbelalak.

"Kevin si Anak Magang," desisnya. "Saya tahu dia menyentuh modul itu! Katanya dia ingin membuat penggunaan tisu lebih 'dinamis' dan 'responsif'."

Kode aneh itu segera dihapus. *Patch* darurat diterapkan. Keesokan harinya, tisu toilet di lantai tiga kembali normal. Sobekannya rapi, konsisten, sebuah `border-bottom: 1px dotted #ccc;` yang memuaskan jiwa.

Reginald Piffle menepuk punggung Barnaby. "Kerja bagus, Barnaby! Solusi *disruptif*! Ini menunjukkan *proactive mindset* yang kita cari di Innovate Solutions. Mungkin kita bisa memonetisasi *insight* ini?"

Barnaby hanya tersenyum tipis. Dia kembali ke mejanya, ke dunianya yang terdiri dari kurung kurawal dan titik koma. Dia merasa lega, divalidasi, meskipun sedikit malu karena obsesinya telah membawanya begitu jauh ke dalam perut serat selulosa. Namun, saat dia melihat roti panggangnya pagi itu, dengan pola gosong yang tidak merata, sebuah pikiran baru muncul di benaknya: *Apakah ini bisa diperbaiki dengan sedikit `background-gradient` dan `border-radius`?* Dunia, tampaknya, masih merupakan halaman web yang sangat butuh perbaikan.

---
**Illustration:** "A slightly frazzled man in office attire, Barnaby, kneeling on a bathroom floor, meticulously measuring a dangling piece of toilet paper with a digital caliper and a ruler. Abstract CSS code snippets like `margin-bottom: inconsistent !important;` and `tear-resistance: increased;` float whimsically in the air around him. The expression on his face is one of intense concentration mixed with existential dread, all rendered in a quirky, slightly surreal cartoon style."