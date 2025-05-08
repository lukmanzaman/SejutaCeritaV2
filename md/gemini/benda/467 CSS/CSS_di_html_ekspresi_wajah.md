# Kode Etik Ekspresi Departemen Tata Wajah

## Peraturan Baru yang (Secara Teori) Brilian

Di Departemen Tata Wajah dan Harmonisasi Emosional Antar-Pegawai (DTWHAEAP), sebuah divisi pemerintah yang keberadaannya lebih sering menimbulkan kerutan dahi daripada senyuman, hari Senin dimulai dengan pengumuman yang mengubah segalanya. Bukan kenaikan gaji, tentu saja. Bukan pula mesin kopi baru yang bisa membuat lebih dari sekadar air panas berwarna cokelat samar. Ini adalah implementasi Sistem Komunikasi Berbasis Kode visual (SKBKv), sebuah inisiatif brilian (menurut memo yang menyertainya) untuk menstandarisasi ekspresi wajah dalam interaksi kantor.

Idenya sederhana, jika Anda menganggap fisika kuantum itu sederhana. Setiap komunikasi verbal kini harus disertai dengan dokumentasi HTML sederhana yang mendeskripsikan struktur interaksi, dan yang paling penting, file CSS terpisah yang mendefinisikan ekspresi wajah yang *seharusnya* ditampilkan oleh partisipan. Tujuannya? Menghilangkan ambiguitas emosional dan meningkatkan efisiensi sinergis, atau setidaknya begitulah bunyi brosur setebal 48 halaman yang dicetak di atas kertas berwarna krem ​​yang menenangkan.

Bagi Bambang Sutrisno, seorang staf rendahan yang tugas utamanya adalah memastikan pasokan staples kantor tidak pernah berada di bawah level "kritis secara eksistensial," ini adalah mimpi buruk. Pagi itu, ia hanya ingin meminta izin tidak masuk kerja karena kucing tetangganya terlihat sedikit murung, yang menurut Bambang adalah alasan yang sepenuhnya valid. Namun, di bawah SKBKv, permintaan sederhana ini berubah menjadi latihan pemrograman yang rumit.

Ia harus membuat file `permintaan_izin_bambang_001.html` yang berisi sesuatu seperti:

```html
<!DOCTYPE html>
<html>
<head>
  <link rel="stylesheet" href="ekspresi_bambang.css">
  <title>Permohonan Cuti Mendesak</title>
</head>
<body>
  <div class="dialogue-initiator" id="bambang">
    <p class="statement" data-emotion="concerned-yet-professional">Selamat pagi, Bu Melati.</p>
    <p class="request" data-emotion="subtly-apologetic">Saya ingin mengajukan izin tidak masuk hari ini.</p>
    <p class="justification" data-emotion="grave-concern-for-feline-wellbeing">Kucing tetangga saya, Si Belang, tampak kurang sehat.</p>
  </div>
</body>
</html>
```

Dan kemudian, file `ekspresi_bambang.css`:

```css
/* Gaya Ekspresi Wajah Bambang Sutrisno - Draft 1 */
.statement[data-emotion="concerned-yet-professional"] {
  face-expression: slight-furrow-brow;
  eye-contact: direct-but-not-intimidating;
  mouth-shape: neutral-plus-0-1; /* Skala proprietary DTWHAEAP */
  duration: 3.5s;
}

.request[data-emotion="subtly-apologetic"] {
  face-expression: downturned-mouth-corners-minimal;
  gaze-direction: floorward-briefly;
  head-tilt: 2deg-left;
  blink-rate: slightly-increased;
}

.justification[data-emotion="grave-concern-for-feline-wellbeing"] {
  face-expression: wide-eyed-pleading; /* Mungkin terlalu berlebihan? */
  lip-tremble: subtle; /* Apakah ini bisa di-render? */
  hand-wringing: optional; /* Hanya jika didukung perangkat keras */
}
```

Bambang menatap kode itu dengan ekspresi yang tidak bisa ia definisikan dalam CSS. Mungkin `confusion: 90%; despair: 60%; desire-for-early-pension: 110%;`?

## Insiden Titik Koma yang Menggemparkan

Masalah sebenarnya dimulai saat rapat mingguan evaluasi performa staples. Bu Melati Perwitasari, kepala seksi Bambang yang antusiasmenya terhadap peraturan baru hanya bisa disaingi oleh cintanya pada diagram alir, memimpin rapat dengan ekspresi yang didefinisikan secara kaku oleh `supervisor_default.css`: `#melati { face-expression: encouraging-yet-firm; smile-intensity: 0.6; nod-frequency: rhythmic; }`. Itu sedikit mengerikan.

Bambang, yang mencoba memberikan laporan inventaris staples, secara tidak sengaja mengetik titik koma di tempat yang salah dalam file CSS sementaranya. Alih-alih menampilkan `face-expression: focused-diligence;`, sistem—yang terhubung ke proyektor holografik di tengah ruangan untuk menampilkan *avatar* wajah peserta sesuai kode—malah menampilkan ekspresi yang paling mendekati `face-expression: existential-horror-mixed-with-sudden-realization-that-the-universe-is-meaningless;`.

Ruangan menjadi senyap. Avatar Bu Melati berkedip sejenak, seolah CSS-nya mengalami konflik `#id` versus `.class`.

"Bambang," kata Bu Melati, suaranya setenang danau beku, sementara avatarnya berjuang untuk mempertahankan `smile-intensity: 0.6;`. "Apakah ada... masalah... dengan... *staples*?"

"Ti-tidak, Bu," gagap Bambang, panik mencoba memperbaiki kodenya. Dalam kepanikannya, ia malah menambahkan properti `animation: intense-blushing 2s infinite;` ke seluruh elemen `body`. Avatar wajahnya kini memerah padam secara berulang-ulang seperti lampu disko yang rusak, sambil tetap mempertahankan ekspresi horor kosmik.

"Baiklah," kata Bu Melati, avatarnya kini sedikit berkedut di sudut mata kiri—sebuah *bug* minor yang akan dilaporkan nanti. "Lanjutkan."

## Debugging Jiwa Manusia

Bambang menghabiskan sisa minggu itu mencoba memahami seluk-beluk CSS emosional. Ia berkonsultasi dengan Pak Jarwo, teknisi IT departemen yang lebih mirip filsuf eksentrik daripada ahli komputer. Pak Jarwo menjelaskan konsep *specificity* dan *inheritance* dalam CSS dengan analogi tentang bagaimana kesedihan nenek buyutmu bisa memengaruhi warna kaus kakimu di hari Selasa, asalkan tidak ada aturan `!important` dari ibumu. Bambang hanya semakin bingung.

"Intinya," kata Pak Jarwo sambil mengunyah kabel USB (kebiasaan lama), "hierarki emosi itu rumit. Sebuah `<div class='mild-annoyance'>` di dalam `<section id='utter-fury'>` bisa jadi rumit. Kamu harus hati-hati dengan *padding* dan *margin* perasaanmu."

Bambang menemukan sebuah direktori tersembunyi di server departemen bernama `/legacy_emotions/deprecated/`. Di dalamnya, ada satu file CSS bernama `human_genuine.css`. Isinya hanya satu baris komentar:

```css
/* .genuine-feeling { display: block; } /* DITOLAK: Terlalu tidak stabil. Menyebabkan fluktuasi produktivitas yang tidak terduga. Gunakan standar emosi korporat yang disetujui. */
```

Ini memberinya sebuah ide. Sebuah ide yang sangat buruk, kemungkinan besar.

## Presentasi Puncak dan Keruntuhan Sintaksis Emosional

Puncaknya adalah presentasi proposal anggaran baru kepada dewan direksi dari Departemen Keuangan, yang terkenal memiliki CSS wajah paling kaku dan tanpa humor di seluruh birokrasi. Bambang ditugaskan (atau lebih tepatnya, dikutuk) untuk menyiapkan kode HTML/CSS untuk seluruh tim DTWHAEAP.

Ia bekerja semalaman, mencoba menyeimbangkan `optimism: cautious;` dengan `respect: profound;` sambil menyisipkan sedikit `desperation: subtle;` untuk anggaran alat tulis. Tanpa sadar, karena kelelahan dan terlalu banyak kopi instan, ia salah menempelkan sebagian kode dari `human_genuine.css` yang ditemukannya. Ia juga lupa menutup beberapa kurung kurawal dan menyalahgunakan beberapa selector `*`.

Presentasi dimulai. Avatar-avatar tim DTWHAEAP muncul di layar holografik besar. Awalnya, semua tampak normal—senyum korporat yang kaku, anggukan terprogram. Lalu, kekacauan dimulai.

Avatar Bu Melati tiba-tiba menampilkan `face-expression: uncontrollable-giggling;` sambil mencoba membahas defisit anggaran. Avatar Pak Jarwo (yang bersikeras ikut) terjebak dalam loop `animation: confused-head-scratching 0.5s infinite;`. Avatar Bambang sendiri berputar melalui setiap emosi yang ada dalam *library* sistem, dari `boredom: extreme;` ke `terror: unspeakable;` lalu ke `sudden-urge-to-juggle: high;`, semuanya dalam hitungan detik. Itu adalah kaskade gaya emosional yang salah total.

Dewan direksi dari Keuangan menatap layar dengan ekspresi yang tidak memerlukan CSS untuk diartikan: campuran antara kebingungan total dan keinginan kuat untuk segera memotong anggaran DTWHAEAP hingga nol.

Sistem SKBKv, tak mampu menangani beban emosi yang tidak valid dan sintaksis yang rusak, mengeluarkan bunyi *bloop* yang menyedihkan dan layarnya menjadi biru. Bukan *Blue Screen of Death* yang terkenal itu, tapi lebih ke warna biru telur asin yang muram.

## Kembali ke Normalitas yang Canggung

Di tengah keheningan yang canggung pasca-kerusakan sistem, orang-orang di ruangan itu saling pandang. Untuk pertama kalinya dalam beberapa minggu, mereka melihat ekspresi wajah asli satu sama lain. Kebingungan. Kelegaan. Sedikit rasa malu. Bu Melati tampak benar-benar kehilangan arah tanpa `encouraging-yet-firm;` default-nya.

Seminggu kemudian, sebuah memo (ditulis gaya lama, tanpa HTML atau CSS) mengumumkan bahwa Sistem Komunikasi Berbasis Kode visual dihentikan karena "optimalisasi alur kerja yang berkelanjutan." DTWHAEAP kembali ke dunia email yang ambigu, rapat yang membosankan, dan senyum palsu yang tidak memerlukan pemrograman. Semua orang setuju itu jauh lebih baik.

Bambang, secara ironis, menerima penghargaan kecil karena "mengidentifikasi kerentanan fundamental dalam infrastruktur komunikasi emosional." Ia menerimanya dengan ekspresi yang ia pikirkan sebagai `<span class="acceptance" style="opacity: 0.7; text-decoration: underline wavy rgba(255, 0, 0, 0.5);"></span>`. Mungkin ia masih perlu belajar banyak. Pak Jarwo sudah mulai merancang sistem baru yang melibatkan sinyal asap dan interpretasi pola awan. Progres, bagaimanapun juga, harus terus berjalan.

---
**Illustration:** "A chaotic office scene where holographic avatars projected from computer screens are displaying wildly glitching and absurd facial expressions (one crying pixelated tears, another stuck in a wide-eyed panic, a third rapidly cycling through boredom and ecstatic joy). In the foreground, a bewildered office worker in a cheap suit (Bambang) stares at his keyboard in horror, while his stern-looking boss (Bu Melati) avatar flickers erratically. The overall style is whimsical and slightly surreal, capturing bureaucratic absurdity mixed with technological malfunction."