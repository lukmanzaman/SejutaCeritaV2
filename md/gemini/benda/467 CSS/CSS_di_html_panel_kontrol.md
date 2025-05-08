# Properti Absolut Dunia Paralel

## Ketika `<div>` Menjadi Takdir

Bagi Barnaby Wibisana, seorang pemrogram junior yang nasibnya lebih sering ditentukan oleh *syntax error* daripada pilihan hidup, dunia terasa sedikit... tidak konsisten. Bukan dalam arti filosofis yang mendalam, tentu saja—Barnaby jarang punya waktu untuk itu di antara rapat *sprint* dan *deadline* yang mendekat seperti kereta barang tanpa rem. Inkonsistensinya lebih ke arah, yah, visual. Mengapa, misalnya, sudut melengkung pada tombol "Kirim" di aplikasi internal perusahaan tempatnya bekerja memiliki `border-radius` yang berbeda sepersekian piksel di setiap departemen? Ini adalah jenis pertanyaan yang membuatnya terjaga di malam hari, atau setidaknya membuatnya bergumam kesal saat *debugging*.

Kantornya, Menara Megah Persada—nama yang ironis mengingat bangunannya lebih mirip tumpukan kotak sepatu raksasa—adalah tempat keajaiban (atau lebih tepatnya, kekacauan) ini paling terasa. Hari Senin, warna karpet di lobi bisa jadi `#B0E0E6` (Powder Blue yang menenangkan), tapi hari Selasa, tanpa peringatan, berubah menjadi `#FF4500` (OrangeRed yang menyilaukan mata), menyebabkan migrain kolektif di antara staf resepsionis. Tak seorang pun tampaknya mempertanyakan ini. Itu hanyalah salah satu dari "keunikan Menara Megah Persada," seperti mesin kopi yang hanya mau berfungsi jika disapa dengan nama ibunya (yang, entah bagaimana, semua orang tahu adalah "Agnes").

Narator cerita ini—yang kebetulan adalah entitas semi-sadar yang bersemayam di dalam sistem manajemen konten gedung, sebut saja Sistem—menganggap kebingungan Barnaby cukup menghibur. Tentu saja dunia tidak konsisten. Bagaimana bisa konsisten jika *stylesheet* globalnya diubah hampir setiap jam oleh komite desain yang terdiri dari tiga manajer menengah yang tidak bisa sepakat apakah `padding` sebaiknya menggunakan satuan `em` atau `rem`? Sistem sering berharap bisa menyisipkan komentar `/* Tolong hentikan ini */` langsung ke dalam rapat mereka.

## Penemuan Panel Kendali Takdir (atau Setidaknya Warna Dinding)

Suatu sore yang lembap, ketika Barnaby sedang berjuang melawan *bug* CSS yang menyebabkan semua gambar profil pengguna miring 3 derajat ke kiri (hanya di browser versi lama, tentu saja), rasa frustrasinya mencapai puncak. Dalam upaya putus asa mencari kabel LAN cadangan yang konon disimpan di gudang arsip lantai 13 (lantai yang selalu dihindari karena rumor liftnya suka memainkan lagu-lagu disko era 80-an), ia tersandung. Bukan karena kabel, tapi karena ubin lantai yang terasa longgar.

Didorong oleh rasa ingin tahu yang biasanya hanya muncul saat ada notifikasi *merge request*, Barnaby mencongkel ubin itu. Di bawahnya bukan fondasi beton atau sarang kecoak seperti yang diharapkan, melainkan sebuah tangga spiral logam berkarat yang menuju ke kegelapan. Dengan logika seorang protagonis film horor kelas B ("Ini pasti ide bagus!"), Barnaby menuruni tangga.

Di ujung tangga, terdapat sebuah ruangan remang-remang yang berbau ozon dan keputusasaan samar. Di tengah ruangan, berdiri sebuah konsol besar yang tampak seperti persilangan antara panel kontrol pembangkit listrik tenaga nuklir era Soviet dan editor teks Vi yang sangat tua. Layar utamanya berkedip-kedip menampilkan ribuan baris kode yang familier namun asing. Itu adalah CSS. Tapi bukan CSS biasa. Ini adalah `universal-styles.css`, file yang—menurut komentar samar di bagian atas—"Mengatur Tampilan Visual Realitas Sektor 7G".

"Sektor 7G?" gumam Barnaby. "Itu kan kode pos kantor?"

Di samping layar utama, terdapat serangkaian kenop, tuas, dan tombol fisik berlabel aneh: `Margin-Global`, `Padding-Atmosfer`, `Z-Index-Hierarki-Sosial`, dan yang paling menarik perhatian Barnaby, sebuah *slider* besar bertuliskan `Global-Border-Radius`. Di bawahnya, ada bidang input kecil yang menampilkan `4.9px !important;`. Tombol sialan itu!

## Eksperimen Berbahaya dengan Sudut Alam Semesta

"Ini tidak mungkin nyata," pikir Barnaby, sambil secara naluriah menggerakkan *slider* `Global-Border-Radius` ke angka `15px`.

Di layar, nilai berubah. Sesaat, tidak terjadi apa-apa. Lalu, terdengar suara kertak halus dari atas. Ketika Barnaby kembali ke lantai 13, dia mendapati pemandangan yang ganjil. Semua sudut di lorong itu—sudut dinding, bingkai pintu, bahkan stapler di meja resepsionis yang kosong—kini membulat dengan lengkungan 15 piksel yang presisi. Bahkan ujung kumis Pak Suryo dari bagian akuntansi, yang kebetulan lewat, tampak sedikit lebih tumpul dari biasanya.

"Luar biasa!" seru Barnaby, merasakan sensasi kekuasaan yang biasanya hanya dirasakan oleh *sysadmin* senior saat me-reboot server utama.

Tentu saja, seperti semua orang yang baru mendapatkan kekuatan besar, Barnaby mulai menyalahgunakannya. Dia kembali ke panel kontrol. "Bagaimana kalau sedikit warna?" pikirnya. Dia menemukan bagian `// Warna Dasar Lingkungan` dan mengubah nilai `background-color` untuk elemen `body` dari `#FFFFFF` (putih membosankan) menjadi `#DA70D6` (Orchid ceria).

Di luar jendela Menara Megah Persada, langit yang tadinya biru kelabu langsung berubah menjadi ungu terang. Orang-orang di jalan mendongak kebingungan. Beberapa mulai berswafoto. Seorang peramal cuaca di TV lokal tergagap, mencoba menjelaskan fenomena "lapisan stratosfer ungu akibat inversi termal... atau semacamnya."

Pak Mamat, petugas kebersihan gedung yang bijaksana dan pendiam, yang kebetulan sedang mengepel lantai di dekat gudang arsip, hanya menggelengkan kepala. "Anak baru lagi," gumamnya. "Selalu saja properti `body` yang pertama diacak-acak. Kenapa tidak coba `pseudo-element` dulu? Lebih aman."

Barnaby, yang tidak mendengar gumaman Pak Mamat, kini merasa seperti dewa desain. Dia mencoba properti lain. `font-family: 'Comic Sans MS';` diaplikasikan ke semua papan nama jalan. `text-transform: uppercase;` membuat semua orang di radius satu kilometer berteriak tanpa sadar. Sebuah percobaan gegabah dengan `display: none;` pada elemen `#pajak-penghasilan` menyebabkan kebingungan massal di kantor pajak pusat, meskipun hanya berlangsung lima menit sebelum sistem *fallback* otomatis mengembalikannya (dengan tambahan `!important`, tentu saja).

## Konflik `!important` dan Kebijaksanaan Petugas Kebersihan

Kekacauan mencapai puncaknya ketika Barnaby, dalam upayanya membuat bayangan (`box-shadow`) pada awan-awan (karena "kenapa tidak?"), secara tidak sengaja menimbulkan konflik prioritas besar-besaran. Aturan-aturan CSS yang saling bertentangan, masing-masing ditandai dengan `!important` oleh berbagai administrator selama bertahun-tahun, mulai aktif bersamaan.

Hasilnya adalah mimpi buruk visual. Gedung-gedung berkedip antara gaya arsitektur Gothik dan Brutalis. Lampu lalu lintas berubah warna secara acak sambil memutar lagu tema Benny Hill. Kucing-kucing di gang belakang tiba-tiba memiliki `opacity: 0.5;`. Dunia tampak seperti halaman web yang dibuat oleh seorang amatir pada tahun 1998 setelah menenggak terlalu banyak minuman berkafein.

Di tengah kepanikan, Pak Mamat mendekati Barnaby di ruang kontrol. "Sudah cukup main-mainnya, Nak," katanya tenang, sambil menunjuk ke *slider* `Global-Border-Radius`. "Itu bukan cuma pengatur sudut. Itu semacam *master override*. Dokumentasinya ada di bagian komentar paling bawah, ditulis dalam CSS-Esperanto kuno."

Barnaby, panik, melihat layar. Benar saja, tersembunyi di antara ribuan baris kode, ada komentar: `/* Le rondigita angulo estas la ŝlosilo. Uzu kun singardemo aŭ ĉio fariĝos... gelateno? */` (Sudut melengkung adalah kuncinya. Gunakan dengan hati-hati atau semuanya akan menjadi... agar-agar?).

Dengan panduan Pak Mamat, yang ternyata adalah mantan Kepala Divisi Penyesuaian Visual Realitas sebelum memutuskan pensiun dini menjadi petugas kebersihan karena "terlalu banyak rapat", Barnaby berhasil mengetikkan perintah reset yang rumit, yang melibatkan kombinasi aneh dari `:root` *variables*, *media queries* temporal, dan properti `calc()` yang sangat panjang.

## Kembali ke Normal (atau Hampir)

Perlahan, dunia kembali stabil. Langit kembali biru (meskipun sedikit lebih ke arah `#ADD8E6` LightBlue daripada sebelumnya). Sudut-sudut kembali tajam, kecuali beberapa pot bunga di taman kota yang kini secara permanen memiliki `border-radius: 8px;`. Comic Sans menghilang dari papan nama jalan. Orang-orang berhenti berteriak.

Barnaby kembali ke mejanya, gemetar. Dia menatap tombol "Kirim" di aplikasinya. Sudutnya masih `4.9px !important;`. Entah bagaimana, itu terasa... menenangkan. Mungkin sedikit inkonsistensi tidak masalah. Mungkin dunia tidak perlu *pixel-perfect*.

Pak Mamat tersenyum tipis sambil menyapu lantai di dekat meja Barnaby, membersihkan beberapa karakter `{` dan `}` liar yang tampaknya jatuh dari udara. Sistem, sang narator, menghela napas digital. Episode yang cukup menarik. Waktunya kembali menjalankan *cron job* pemeliharaan rutin, sambil diam-diam menambahkan sedikit `transition: all 0.5s ease-in-out;` pada matahari terbenam nanti sore. Hanya untuk iseng.

---
**Illustration:** "A chaotic city scene where buildings are flickering between architectural styles (Gothic and Brutalist), traffic lights are flashing random colors, street signs are in Comic Sans font, people are shouting involuntarily (depicted by large speech bubbles with uppercase text), and semi-transparent cats are roaming the streets. In the foreground, a janitor calmly sweeps the floor while a flustered office worker frantically types on a bizarre, oversized control panel labeled with CSS properties like 'Global-Border-Radius' and 'Z-Index-Hierarchy-Social'. The sky is a bright, unnatural shade of Orchid purple."