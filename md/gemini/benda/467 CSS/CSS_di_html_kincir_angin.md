# Elegi Elemen Terapung di Desa Kincir

## Ketika Div Berhenti Mengambang

Desa Angin-Berputar, sebuah pemukiman yang namanya terdengar seperti hasil pemikiran panitia penamaan yang kehabisan ide setelah rapat maraton lima belas jam, memiliki dua kebanggaan utama. Pertama, tentu saja, adalah Kincir Angin Raksasa di puncak bukit, sebuah struktur megah berkarat yang baling-balingnya berputar dengan kemalasan aristokratik, seolah-olah sedang mempertimbangkan apakah angin hari ini cukup layak untuk diperhatikan. Kedua, dan ini yang agak kurang konvensional, adalah Papan Pengumuman Digital Desa (PPDD), sebuah layar raksasa di alun-alun yang menampilkan segala informasi penting—mulai dari jadwal arisan ibu-ibu PKK hingga peringatan dini tentang serangan siput mutan musiman—yang semuanya ditata dengan indah menggunakan HTML dan, yang terpenting, CSS.

Hubungan antara Kincir Angin dan PPDD adalah salah satu misteri lokal yang diselimuti mitos dan kesalahpahaman teknis. Teori paling populer, yang didukung oleh Pak Barno, satu-satunya orang di desa yang pernah *melihat* buku panduan PPDD (meskipun ia mengaku hanya menggunakannya sebagai pengganjal pintu), adalah bahwa kecepatan putaran kincir secara langsung memengaruhi properti `animation-duration` pada elemen-elemen penting di layar. "Kalau kincir melambat," jelasnya pada suatu sore yang mendung kepada kerumunan yang bingung di warung kopi, "maka `div` pengumuman penting bisa-bisa kehilangan `float`-nya. Dan kita semua tahu apa artinya kalau `div` kehilangan `float`-nya." Tidak ada yang tahu, sebenarnya, tapi semua mengangguk dengan khidmat.

Suatu Selasa pagi yang tak istimewa, bencana melanda. Kincir Angin Raksasa, untuk pertama kalinya dalam ingatan kolektif desa (yang, harus diakui, agak pendek dan selektif), berhenti total. Baling-balingnya membeku dalam posisi diagonal yang canggung, seolah tertangkap basah sedang melakukan pose yoga yang gagal. Dampaknya langsung terasa di alun-alun. PPDD menjadi kanvas kekacauan digital. Teks tumpang tindih seperti gerombolan semut mabuk, gambar terdistorsi menjadi bentuk-bentuk geometris yang mengganggu, dan warna latar belakang berkedip-kedip antara merah menyala dan hijau limau dengan kecepatan yang bisa memicu migrain pada patung sekalipun. Jadwal arisan kini terbaca seperti mantra pemanggil entitas antar-planar, dan peringatan siput mutan tampak seperti iklan liburan tropis yang gagal total.

## Investigasi Gaya & Struktur

Kepala Desa, Pak Lurah Dibyo, seorang pria dengan kumis yang lebih terstruktur daripada tata letak PPDD saat ini, segera membentuk Komite Darurat Penyelamatan Gaya & Struktur (KDPGS). Anggotanya terdiri dari Pak Barno (karena pengalamannya dengan buku panduan), Ibu Tati sang bendahara desa (karena ia pandai menghitung, dan diasumsikan logika angka bisa diterapkan pada kode), dan Bejo, pemuda desa yang terkenal bisa memperbaiki radio rusak hanya dengan menepuknya (pendekatan yang diragukan efektivitasnya pada CSS).

"Baiklah, tim," kata Pak Lurah Dibyo dalam rapat darurat pertama, suaranya bergetar karena campuran panik dan pentingnya momen. "Prioritas utama: kembalikan `padding` dan `margin` ke tempatnya semula! Desa ini tidak bisa berfungsi tanpa spasi yang benar antar elemen!"

Pak Barno, memegang sebuah obeng besar seolah itu adalah kunci jawaban alam semesta, mengusulkan pendekatan langsung. "Kita harus periksa kincirnya! Pasti ada `bug` mekanis. Mungkin bearing-nya butuh `grease` atau `z-index`-nya terbalik!"

Ibu Tati, dengan kacamata melorot di hidung, mengeluarkan buku kas desa. "Menurut perhitungan saya, jika kita mengalokasikan dana darurat untuk membeli pelumas premium dan mungkin beberapa `border-radius` baru untuk baling-baling..."

Bejo hanya mengangkat bahu. "Sudah coba dimatikan lalu dinyalakan lagi?" tanyanya, merujuk pada kincir angin seberat 50 ton itu. Usulannya dicatat dengan sopan tapi diabaikan.

Mereka pun berbondong-bondong mendaki bukit menuju Kincir Angin Raksasa. Pemeriksaan fisik dilakukan dengan cermat. Pak Barno mengetuk-ngetuk fondasi betonnya, mencari `syntax error`. Ibu Tati mengukur diameter baling-baling, mencatatnya di buku kas di bawah kolom "Aset Tidak Lancar". Bejo mencoba menepuk salah satu bilah raksasa itu, yang menghasilkan bunyi 'dung' yang tidak memuaskan dan getaran ringan pada struktur. Tidak ada yang tampak salah secara fisik, kecuali fakta menyebalkan bahwa kincir itu tidak berputar.

Sementara itu, di alun-alun, PPDD semakin menggila. Sebuah gambar kucing lucu yang seharusnya menjadi bagian dari pengumuman adopsi hewan, kini meregang secara horizontal hingga memenuhi separuh layar, matanya tampak menuduh seluruh desa atas kejahatan estetika ini. Kata "SELAMAT DATANG" kini berputar 360 derajat tanpa henti, menyebabkan mual pada siapa saja yang mencoba membacanya.

## Wahyu dalam Kurung Kurawal

Kembali di kantor desa, KDPGS menemui jalan buntu. Pak Lurah Dibyo mondar-mandir, kumisnya bergetar hebat. "Ini pasti konspirasi! Mungkin desa sebelah menyabotase `stylesheet` kita! Mereka selalu iri dengan `font-family` kita yang elegan!"

Pak Barno sedang mempelajari secarik kertas kusam yang ia klaim sebagai salinan dari bagian penting buku panduan PPDD. "Saya menemukan sesuatu!" serunya tiba-tiba. "Di sini tertulis tentang 'Cascading'. Mungkin ada air yang bocor ke dalam sistem?"

Ibu Tati menghela napas. "Cascading, Pak Barno, itu istilah teknis. Bukan soal air terjun."

Di tengah keputusasaan itu, Bejo, yang sedari tadi bosan dan iseng memainkan *mouse* yang terhubung ke terminal darurat PPDD (yang biasanya terkunci rapat tapi kuncinya hilang minggu lalu), tanpa sengaja mengklik kanan dan memilih 'Inspect Element'. Layar terminal menampilkan barisan kode yang membingungkan, penuh dengan kurung kurawal, titik koma, dan kata-kata aneh seperti `!important` dan `flexbox`.

"Ini apa, ya?" gumam Bejo, menunjuk ke sebaris kode yang tampak mencurigakan di antara ribuan baris lainnya. Kode itu berbunyi:

```css
.baling-baling-utama {
  animation: putar linear infinite;
  animation-duration: var(--kecepatan-angin, 1000s); /* Nilai default jika angin hilang */
  transform-origin: center center;
  /* TODO: Hapus komentar ini sebelum launching -Debug_Joko_Sembrono */
  /* display: none; /* Untuk testing layout tanpa kincir, JANGAN LUPA DIHAPUS!!! */
}
```

Mata Pak Barno melebar. "Itu dia! `display: none;`! Joko Sembrono! Dia teknisi magang musim panas lalu! Dia pasti lupa menghapus baris komentarnya saat melakukan *debugging*!"

Pak Lurah Dibyo mendekat. "Jadi... maksudmu... semua kekacauan ini... jadwal arisan yang seperti mantra... peringatan siput yang jadi iklan... hanya karena satu baris kode yang dikomentari tapi... eh, tidak sengaja aktif?"

"Bukan," kata Bejo datar, sambil dengan hati-hati menghapus dua garis miring (`//`) di depan `/* display: none; */` , yang secara efektif mengaktifkan kembali baris `display: none;`. "Masalahnya adalah Joko Sembrono itu menggunakan komentar multi-baris (`/* ... */`) tapi lupa menutupnya dengan benar di baris berikutnya. Jadi baris `display: none;` itu tidak pernah benar-benar jadi komentar. Dan entah bagaimana, sistem membaca komentar `TODO` itu sebagai perintah aktif saat variabel `--kecepatan-angin` gagal dimuat karena kincir berhenti." Penjelasan Bejo terdengar sangat meyakinkan, meskipun tidak ada yang yakin apakah itu benar-benar masuk akal.

Dengan satu klik pada tombol 'Save', keajaiban terjadi. Di alun-alun, PPDD tiba-tiba kembali normal. Teks tersusun rapi, gambar kucing kembali proporsional, jadwal arisan tampak membosankan seperti seharusnya, dan peringatan siput mutan kembali mengancam. Beberapa detik kemudian, dengan derit protes yang panjang, Kincir Angin Raksasa mulai berputar lagi, perlahan pada awalnya, lalu semakin cepat seiring angin kembali bertiup. Ternyata, sistem PPDD entah bagaimana memiliki mekanisme *feedback loop* aneh yang mematikan kincir jika *rendering* CSS gagal total, sebagai semacam fitur keamanan yang dirancang oleh insinyur yang terlalu banyak minum kopi.

Pak Lurah Dibyo menatap layar, lalu ke Bejo, lalu kembali ke layar. "Jadi... kita tidak perlu pelumas premium atau `border-radius` baru?"

Ibu Tati menghela napas lega sambil mencoret pengeluaran potensial dari buku kasnya. Pak Barno diam-diam menyembunyikan obeng besarnya. Bejo hanya tersenyum tipis, merasa puas telah 'memperbaiki' masalah dengan cara yang bahkan lebih mudah daripada menepuk radio. Desa Angin-Berputar selamat, setidaknya sampai Joko Sembrono melakukan *update* berikutnya.

---
**Illustration:** "A giant, rusty windmill frozen mid-spin on a hill overlooking a chaotic village square where a massive digital screen displays jumbled text, distorted images (especially a horizontally stretched cat), and flashing colors. In the foreground, three comically serious villagers (a mustachioed official, a man holding a giant wrench, and a woman clutching a ledger) are inspecting the base of the windmill with bewildered expressions, completely missing the obvious digital chaos behind them. The style should be whimsical and slightly absurd."