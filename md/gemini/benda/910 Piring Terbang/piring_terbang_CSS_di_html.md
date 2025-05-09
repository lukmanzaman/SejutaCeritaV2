# Kode Warna Langit Malam Ini Agak Aneh

Pak Kuncoro, seorang pria paruh baya dengan dedikasi pada seni penataan halaman web yang melebihi dedikasinya pada hal lain (termasuk, kadang-kadang, jadwal makan), sedang berhadapan dengan musuh bebuyutannya: sebuah `div` yang menolak untuk berada tepat di tengah halaman. Malam itu, diiringi suara jangkrik yang tempo-nya tidak konsisten dan dengungan samar kulkas satu pintu di sudut ruangan, Pak Kuncoro menatap layar monitornya dengan intensitas seorang ahli bedah saraf yang sedang memisahkan dua atom hidrogen. Di luar jendela, langit Kelurahan Mekar Jaya tampak seperti biasa, hanya saja mungkin sedikit lebih... ungu pastel? Ah, mungkin hanya efek kelelahan mata.

## Babak Satu: Ketika Div Menolak Takdir Tengah

"Kenapa kamu tidak mau ke tengah, wahai elemen terkutuk?" gumam Pak Kuncoro pada kotak abu-abu di layarnya. Ia sudah mencoba `margin: 0 auto;`, `display: flex; justify-content: center; align-items: center;`, bahkan sampai membisikkan mantra-mantra CSS yang ia temukan di forum pengembang web paling obskur di internet (yang domainnya berakhir dengan `.onion.gurita`). Tak ada yang berhasil. Div itu tetap membandel, sedikit menempel ke kiri, seolah mengejek usahanya.

Di mejanya, di samping tumpukan buku "HTML untuk Pemula Sekali" dan "CSS Lanjutan: Menaklukkan Flexbox Sebelum Kiamat", tergeletak sebungkus mi instan rasa kaldu udang pedas merek "Udang Gembira" yang belum sempat ia seduh. Ini adalah camilan andalannya di kala frustrasi melanda. Ada juga secangkir kopi tubruk yang sudah dingin, ampasnya membentuk pola yang menurut Pak Kuncoro mirip peta provinsi Jawa Barat jika dilihat dari sudut 37 derajat sambil sedikit memicingkan mata. Kopi ini, merek "Kopi Nikmat Walau Agak Pahit", memerlukan suhu air yang sangat spesifik, 88 derajat Celcius tepat, tidak kurang tidak lebih, untuk mengeluarkan aroma *nutty* yang optimal. Pak Kuncoro sangat teliti soal ini.

"Mungkin... mungkin aku harus mencoba selector yang lebih spesifik," pikirnya. Ia membuka *Inspect Element* di perambannya, menatap kode HTML yang tampak seperti hieroglif modern. Ada sebuah elemen dengan ID yang aneh: `<objek id="PiringTerbang01_Invis">`. Pak Kuncoro mengerutkan kening. "Sejak kapan aku menamai ID seperti ini? Proyek apa ini sebenarnya?" Ia scroll ke atas dan ke bawah, mencoba mengingat-ingat. Mungkin ini sisa kode dari proyek lama yang ia salin-tempel tanpa pikir panjang. Ah, kebiasaan buruk.

"Baiklah, `#PiringTerbang01_Invis`, mari kita coba gayakan kamu," gumamnya sambil mengetikkan kode CSS baru dengan semangat yang diperbarui oleh prospek mencoba sesuatu yang berbeda.

```css
#PiringTerbang01_Invis {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%); /* Akhirnya kamu ke tengah! */
  width: 200px;
  height: 50px;
  background-color: #FFC0CB; /* Warna pink ceria biar semangat */
  border-radius: 50%; /* Biar bulat seperti... piring? */
  animation: putarCentil 3s linear infinite;
  border: 5px dashed #FFFF00; /* Kuning putus-putus biar meriah! */
  z-index: 9999; /* Pastikan paling atas! */
  visibility: visible !important; /* PAKSA TERLIHAT! */
}

@keyframes putarCentil {
  from { transform: translate(-50%, -50%) rotate(0deg); }
  to { transform: translate(-50%, -50%) rotate(360deg); }
}
```

Ia menekan Ctrl+S, lalu merefresh halaman webnya. Di layar monitornya, tidak terjadi apa-apa. Div abu-abu itu masih sedikit ke kiri. "Sialan!" umpat Pak Kuncoro. "Browser ini pasti ada bug. Atau mungkin koneksi internetku sedang diganggu jin penunggu tiang listrik." Ia sama sekali tidak menyadari bahwa kode yang baru saja ia tulis tidak menargetkan elemen di halaman webnya.

## Babak Dua: Kegaduhan di Angkasa Mekar Jaya

Di luar jendela, beberapa ratus meter di atas atap rumah Bu Retno (tetangga sebelah Pak Kuncoro yang terkenal dengan koleksi bunga bugenvilnya yang memenangkan lomba tingkat RT tiga tahun berturut-turut), sebuah objek metalik berbentuk cakram yang tadinya nyaris tak terlihat kini mulai berubah wujud secara drastis.

Objek itu, yang kebetulan memiliki *identifier* internal `#PiringTerbang01_Invis` dalam sistem navigasi antar-dimensinya (sebuah standar penamaan yang diadopsi dari sebuah peradaban di gugus bintang NGC 4755 yang sangat menggemari kerapian dokumentasi), tiba-tiba kehilangan kemampuan kamuflase optiknya. Seketika, ia memancarkan warna merah muda ceria yang menyilaukan. Bentuknya yang aerodinamis kini dihiasi garis putus-putus berwarna kuning terang yang berkedip-kedip seperti lampu dekorasi warung pecel lele pinggir jalan. Dan yang paling membingungkan bagi awak di dalamnya, ia mulai berputar-putar anggun namun tak terkendali di tempat, tepat di tengah-tengah koordinat langit yang sedang ia tempati.

"Kapten Zorp! Ada apa ini?" seru Teknisi Gleep dari konsolnya. Panel kontrol yang tadinya menampilkan data atmosfer bumi yang rumit kini hanya menampilkan kode warna `#FFC0CB` secara berulang-ulang. "Sistem kamuflase kita nonaktif dan... astaga... kenapa kita jadi warna ini? Ini sama sekali tidak sesuai dengan palet warna standar misi!"

Kapten Zorp, alien berbentuk mirip buah blewah dengan enam tentakel pendek yang berfungsi sebagai tangan dan kaki, mencoba mengendalikan tuas navigasi. "Aku tidak bisa mengendalikannya, Gleep! Kapal ini bergerak sendiri... atau lebih tepatnya, berputar sendiri. Dan kenapa ada garis kuning putus-putus di lambung kapal? Ini melanggar kode etik desain Federasi Galaktika!"

"Sistem menunjukkan adanya injeksi kode eksternal, Kapten!" lapor Gleep, tentakelnya menari panik di atas keyboard holografik. "Sumbernya... aneh... sepertinya berasal dari planet di bawah kita. Protokol keamanannya menggunakan sesuatu yang disebut... CSS? Cascading Style Sheets?"

"Apa itu? Senjata baru mereka?" tanya Kapten Zorp cemas. "Apakah itu menyakitkan?"

"Sepertinya tidak secara fisik, Kapten. Tapi ini... merusak estetika kapal kita secara fundamental! Dan lihat ini," Gleep menunjuk layar lain. "Ada properti `animation: putarCentil 3s linear infinite;`. Itu menjelaskan kenapa kita berputar seperti gasing mabuk!"

Di darat, Bu Retno sedang menyiram tanaman bugenvil kesayangannya ketika ia melihat keanehan di langit. "Astaga, Warno!" panggilnya pada suaminya yang sedang asyik menonton acara lawak di televisi. "Lihat itu di atas! Ada lampu disko baru di langit! Warnanya lucu, pink sama kuning!"

Pak Warno, tanpa mengalihkan pandangan dari TV, menjawab malas, "Itu paling layangan anak-anak zaman sekarang, Bu. Pakai lampu LED. Sudah, jangan ganggu, ini lagi lucu-lucunya si komedian anu niruin suara bebek kejepit."

Bu Retno mendecak. "Bukan layangan, Pak! Bentuknya bulat pipih begitu. Mana muter-muter terus lagi. Jangan-jangan itu drone pengintai dari kelurahan sebelah yang mau nyontek resep pupuk bugenvil Ibu!"

## Babak Tiga: Debugging Antar Dimensi dan Secangkir Kopi Panas

Pak Kuncoro, masih belum menyadari dampak kosmik dari kode CSS-nya, memutuskan untuk membuat kopi lagi. Kopi "Kopi Nikmat Walau Agak Pahit" andalannya sudah habis. Ia merebus air dengan ketel listriknya, menunggu dengan sabar hingga termometer digitalnya menunjukkan angka 88°C. Begitu angka itu tercapai, ia menuangkan air panas ke cangkir berisi bubuk kopi dan gula, mengaduknya perlahan. Aroma *nutty* yang khas segera memenuhi ruangan sempitnya.

Sementara itu, di dalam piring terbang berwarna pink ceria, Kapten Zorp dan Teknisi Gleep sedang mencoba mencari solusi.

"Aku sudah mencoba me-reboot sistem navigasi utama, Kapten," kata Gleep putus asa. "Tapi properti `!important` pada `visibility: visible` itu benar-benar kuat! Kita tidak bisa mengaktifkan kembali sistem kamuflase."

"Bagaimana dengan properti putarannya?" tanya Kapten Zorp, mulai merasa pusing.

"Sama saja, Kapten. `animation: putarCentil` itu tampaknya terikat pada *identifier* unik kita. Aku curiga sumber kode ini memiliki akses langsung ke *rendering engine* realitas kapal kita." Gleep menghela napas (yang terdengar seperti desisan udara dari ban kempes). "Aku menemukan beberapa log komunikasi. Sepertinya kode ini berasal dari perangkat komputasi primitif yang terhubung ke jaringan global planet ini. Mereka menyebutnya... 'Internet'."

"Internet?" ulang Kapten Zorp. "Apakah itu semacam entitas dewa lokal yang mengatur gaya visual?"

"Tidak yakin, Kapten. Tapi aku menemukan forum diskusi di jaringan ini. Ada banyak makhluk lokal yang mengeluhkan masalah serupa... elemen yang tidak mau ke tengah, warna yang tidak sesuai, animasi yang aneh. Mereka bertukar solusi menggunakan bahasa kode yang sama!" Gleep menunjukkan sebuah halaman web di layar utama, menampilkan forum StackOverflow versi lokal.

"Coba cari solusi di sana!" perintah Kapten Zorp. "Mungkin ada yang tahu cara menonaktifkan `putarCentil` atau mengubah warna `#FFC0CB` ini menjadi sesuatu yang lebih... taktis? Mungkin abu-abu gelap atau hitam pekat?"

Gleep mulai mengetikkan pertanyaan di forum tersebut menggunakan penerjemah universal kapal, yang sayangnya lebih terbiasa menerjemahkan ancaman perang antar galaksi daripada pertanyaan teknis CSS. Hasilnya adalah sebuah postingan yang sangat aneh:

> *Judul: Bantuan Mendesak! Entitas Logam Berputar Warna Muda Mencari Override Visual!*
>
> *Isi: Salam, penghuni dimensi terestrial. Objek kami (ID: #PiringTerbang01_Invis) secara tak terduga telah di-render dengan properti visual non-standar (`background-color: #FFC0CB`, `border: 5px dashed #FFFF00`, `animation: putarCentil`). Kami membutuhkan metode untuk mengembalikan `visibility: hidden` dan menghentikan `animation`. Apakah ada properti `!important` yang lebih `!important`? Atau haruskah kami mencoba me-refresh cache realitas? Koordinat anomali visual: tepat di atas Kelurahan Mekar Jaya. Mohon pencerahan segera sebelum kami menarik perhatian entitas pengawas sektor 7G.*

Tentu saja, postingan ini langsung dihapus oleh moderator forum karena dianggap spam atau troll yang sangat tidak lucu.

Kembali di rumah Pak Kuncoro, ia membawa cangkir kopi panasnya ke meja komputer. Sambil merenungkan kembali masalah `div` yang membandel, ia tanpa sengaja menyenggol cangkirnya. Sebagian kecil kopi panas 88°C itu tumpah, mengenai kabel router Wi-Fi yang tergeletak di lantai dekat kaki meja. Terjadi korsleting kecil, percikan api sekejap, lalu router itu mati total. Koneksi internet Pak Kuncoro putus.

## Babak Empat: Efek Samping Kopi Tubruk dan Resolusi Tak Terduga

Di piring terbang, layar yang menampilkan kode CSS tiba-tiba menjadi kosong. Properti `#FFC0CB`, `putarCentil`, dan `border` kuning putus-putus menghilang begitu saja. Kapal itu berhenti berputar mendadak, membuat Kapten Zorp dan Teknisi Gleep terlempar sedikit dari kursi mereka. Warnanya kembali menjadi metalik kusam, dan yang terpenting, sistem kamuflase optiknya kembali aktif. Piring terbang itu lenyap dari pandangan.

"Apa yang terjadi?" tanya Kapten Zorp, memegangi kepalanya yang terasa sedikit berputar (kali ini karena efek inersia, bukan CSS).

Gleep memeriksa konsolnya. "Koneksi sumber injeksi kode... terputus, Kapten! Sepertinya perangkat sumbernya kehilangan koneksi ke jaringan 'Internet' mereka." Ia menghela napas lega. "Kita bebas!"

"Bagus sekali!" seru Kapten Zorp. "Segera keluar dari atmosfer planet primitif ini sebelum mereka mencoba menerapkan `font-family: Comic Sans` pada sistem persenjataan kita! Aku tidak mau pulang ke markas dengan kapal yang terlihat seperti undangan pesta ulang tahun anak-anak."

Piring terbang itu melesat naik dengan kecepatan tinggi, meninggalkan Kelurahan Mekar Jaya dalam keheningan malam yang kini tampak normal kembali.

Di darat, Bu Retno mengerjap-ngerjapkan matanya. "Lho, kok hilang lampu diskonya, Pak?" tanyanya pada suaminya.

"Sudah Ibu bilang, paling layangan nyangkut terus putus benangnya," jawab Pak Warno, masih terpaku pada layar TV. "Sudah, ah, jangan mikirin yang aneh-aneh."

Sementara itu, Pak Kuncoro sedang menggerutu karena internetnya mati. "Pasti gara-gara hujan semalam kabelnya jadi lembab," gumamnya, sama sekali tidak menyadari peran vital kopi tubruk 88°C dalam mencegah insiden antarplanet. Ia memutuskan untuk menyerah pada `div` yang membandel itu untuk malam ini. Mungkin besok ia akan mencoba menggunakan `display: grid;`. Atau mungkin ia akan menyeduh mi instan "Udang Gembira" saja dan melupakan sejenak dunia kejam penataan halaman web.

Ia melirik ke luar jendela. Langit malam tampak normal. Tidak ada warna ungu pastel aneh, tidak ada objek pink berputar dengan garis kuning. "Mungkin mataku memang sudah lelah," pikirnya sambil menguap. Ia tidak tahu betapa berbahayanya keisengan CSS-nya malam itu, dan bagaimana secangkir kopi tubruk telah menyelamatkan Kelurahan Mekar Jaya (dan mungkin juga reputasi desain Federasi Galaktika) dari krisis estetika yang serius. Div di layarnya mungkin masih sedikit ke kiri, tapi setidaknya, tidak ada piring terbang yang berputar centil di atas rumah tetangganya. Itu sudah cukup untuk malam ini.

---
**Illustration:** "A slightly chubby Indonesian man (Pak Kuncoro) looking frustrated at his old computer screen showing CSS code, while outside his window, high in the night sky, a bright pink flying saucer with dashed yellow border spins comically above suburban houses. A woman (Bu Retno) in the foreground waters her bougainvillea, pointing nonchalantly at the saucer."