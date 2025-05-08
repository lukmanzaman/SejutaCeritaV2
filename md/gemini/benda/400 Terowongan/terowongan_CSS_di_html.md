# Kode Tersembunyi di Bawah Aspal

## Pergeseran Karir yang Tidak Direncanakan dan Formulir Salmon

Barnaby "Barn" Quilton tidak pernah membayangkan karirnya akan berbelok tajam dari merancang jembatan layang yang kokoh menjadi menatap baris-baris kode yang berkelap-kelip di layar monitor. Namun, inilah dia, duduk di sebuah kubikel suram di Departemen Pekerjaan Umum Kota Grimsburg, Divisi Teknologi Informasi—sebuah divisi yang keberadaannya baru ia sadari setelah insiden formulir berwarna salmon itu. Kesalahpahaman administratif, begitu kata memo resmi yang diterimanya. Memo itu, seperti semua komunikasi penting di Grimsburg, tampak ditulis dengan nada sedikit menyalahkan si penerima dan dicetak menggunakan printer dot matrix yang suaranya mengingatkan Barn pada serangan belalang skala kecil.

Barn adalah pria yang menyukai keteraturan. Baginya, dunia ideal adalah dunia di mana setiap baut terpasang kencang, setiap campuran beton memiliki rasio yang sempurna, dan setiap formulir—terutama yang berwarna salmon—diisi dengan benar dan diberi cap stempel di posisi yang semestinya. Kini, ia dihadapkan pada kekacauan digital: situs web internal departemen. Situs itu adalah artefak arkeologi internet, dibangun dengan tabel bersarang yang mengerikan dan dihiasi dengan tag `<blink>` yang entah bagaimana masih berfungsi di peramban internal mereka yang dimodifikasi secara khusus (dan mungkin ilegal). Tugasnya? "Merapikan sedikit," begitu bunyi memo dari atasannya, Brenda, yang terkenal karena kemampuannya menyampaikan ancaman terselubung melalui pilihan font Courier New ukuran 10.

## CSS, Terowongan, dan Keganjilan yang Tidak Terkomentari

Programmer sebelumnya, seorang pria eksentrik bernama Reginald Piffle, telah menghilang tanpa jejak. Rumor mengatakan dia terakhir terlihat bergumam tentang "rendering realitas" sambil mencoba mengganti logo departemen dengan GIF hamster menari. Reginald meninggalkan warisan berupa kode HTML dan CSS yang lebih membingungkan daripada instruksi perakitan perabot Swedia yang diterjemahkan melalui tiga bahasa berbeda.

Barn, dengan tekad seorang insinyur yang terbiasa menghadapi masalah struktural, mulai menyelami kode tersebut. Fokusnya tertuju pada bagian situs yang mendokumentasikan proyek kebanggaan kota: Terowongan Grimsburg Utara. Terowongan itu sendiri adalah sebuah keajaiban teknik sipil—atau setidaknya, itulah yang tertulis di brosur. Di dunia maya, representasinya adalah halaman web yang tampak biasa saja, jika Anda mengabaikan penggunaan warna latar `#F5DEB3` (Wheat) yang aneh.

Saat memeriksa file `style.css` yang terkait, Barn menemukan sesuatu yang ganjil. Terselip di antara deklarasi untuk ukuran font dan warna tautan, ada sebuah kelas CSS yang tampak tidak pada tempatnya:

```css
.tunnel-reality-adjustment {
  display: none; /* Tolong JANGAN hapus komentar ini kecuali benar-benar darurat, Reginald! Sudah kubilang ini ide buruk! -B */
  opacity: 0.00001; /* Sekadar jaga-jaga */
  pointer-events: none; /* Agar tidak bisa diklik secara tidak sengaja */
}
```

Komentar itu aneh. Siapa B? Brenda? Dan mengapa ada kelas CSS untuk "penyesuaian realitas terowongan"? Barn mencoba mencari elemen HTML yang menggunakan kelas ini, tetapi tidak menemukan satu pun. Kode itu tampak seperti sampah digital, sisa dari eksperimen Reginald yang gagal. Dengan semangat efisiensi yang membara, Barn memutuskan untuk menghapusnya. Ia memblok baris-baris itu, jarinya melayang di atas tombol Delete.

Tepat saat itu, lampu di kubikelnya berkedip tiga kali cepat, dua kali lambat, tiga kali cepat. Pola S-O-S dalam kode Morse. Di luar jendela, ia bisa mendengar klakson mobil bersahutan dengan pola ritmis yang aneh. Ponselnya bergetar. Pesan dari aplikasi berita lokal: "Gangguan Lalu Lintas Misterius di Dekat Terowongan Grimsburg Utara. Lampu Lalu Lintas Memainkan Melodi 'Happy Birthday'."

Barn buru-buru menekan Ctrl+Z. Lampu kembali normal. Suara klakson mereda. Ponselnya diam. Ia menatap layar, lalu ke luar jendela, lalu kembali ke layar. Mungkin hanya kebetulan. Ia mencoba lagi, kali ini hanya menghapus properti `opacity`. Seketika, suara geraman rendah datang dari ventilasi udara, dan ia bersumpah melihat potret Walikota Grimsburg di dinding sedikit miring ke kiri. Ctrl+Z lagi. Semuanya kembali normal.

"Baiklah," gumam Barn pada dirinya sendiri. "Mungkin biarkan saja dulu."

## Teori Konspirasi Kode dan Memo Pasif-Agresif

Rasa penasaran Barn, yang biasanya ia salurkan untuk menghitung daya dukung beban jembatan, kini terfokus pada CSS misterius itu. Ia mulai menggali lebih dalam, mencari petunjuk tentang Reginald Piffle. Di laci meja Reginald yang terlupakan, di bawah tumpukan manual printer tua dan bungkus permen mint yang sudah membatu, ia menemukan sebuah buku catatan kecil bersampul kulit imitasi.

Isinya? Campuran diagram sirkuit, coretan algoritma, dan manifesto tentang teori "Realitas sebagai Antarmuka Pengguna" (RaaUP). Menurut Reginald, alam semesta pada dasarnya adalah dokumen HTML raksasa, dan dengan CSS yang tepat, seseorang dapat memanipulasi tampilannya—dan perilakunya. Terowongan Grimsburg Utara, proyek yang dipimpin Reginald sebelum ia dipindahkan (atau menghilang), tampaknya adalah eksperimen RaaUP berskala besar. Situs web internal itu bukan sekadar dokumentasi; itu adalah *panel kontrolnya*. Kelas `.tunnel-reality-adjustment` bukanlah sampah kode; itu adalah saklar pengaman darurat.

Sebuah memo baru mendarat di mejanya, lagi-lagi dari Brenda. "Barnaby, saya perhatikan ada fluktuasi aneh pada data lalu lintas terowongan pagi ini. Mohon pastikan server situs web internal stabil. Kegagalan lebih lanjut tidak akan ditoleransi. P.S. Penggunaan warna `#F5DEB3` pada halaman terowongan tidak sesuai dengan pedoman gaya merek kita. Tolong perbaiki."

Barn menelan ludah. Memperbaiki warna latar sepertinya tugas sepele, tetapi sekarang ia tahu bahwa menyentuh CSS halaman itu sama berbahayanya dengan mencoba mencabut jenggot beruang grizzly yang sedang tidur siang.

## Krisis Integritas Struktural dan Solusi `!important`

Dengan hati-hati, Barn membuka kembali `style.css`. Ia menemukan deklarasi untuk latar belakang halaman terowongan:

```css
body.tunnel-page {
  background-color: #F5DEB3; /* Warna ini menenangkan medan kuantum lokal - Reg */
  border: 1px solid #000; /* Serius, Reg, hitam? Sangat klise. Tapi katanya penting untuk integritas. -B */
  font-family: 'Comic Sans MS', cursive, sans-serif; /* PILIHAN FONT INI TIDAK BISA DINEGOSIASIKAN! - Reg */
}
```

Komentar-komentar itu semakin aneh. `border: 1px solid #000;` untuk integritas? Dan Comic Sans yang tidak bisa dinegosiasikan? Brenda benar, ini melanggar pedoman merek. Barn memutuskan untuk fokus pada `border` terlebih dahulu. Mungkin itu hanya sisa debug Reginald. Ia menghapus baris `border: 1px solid #000;`.

Saat itu juga, alarm berbunyi di seluruh gedung. Bukan alarm kebakaran, tapi alarm baru yang belum pernah didengar Barn—suara lengkingan tinggi yang diselingi dentuman rendah, seolah-olah paus sperma sedang mencoba memainkan terompet. Layar monitor di seberang ruangan menampilkan siaran berita darurat: rekaman langsung dari dalam Terowongan Grimsburg Utara. Retakan-retakan halus muncul di pilar-pilar penyangga utama, menyebar seperti jaring laba-laba. Secara visual, pilar-pilar itu tampak kehilangan... tepiannya.

Panik melanda Barn. Ia buru-buru mengetik ulang baris `border: 1px solid #000;`, tangannya gemetar. Alarm berhenti. Retakan di layar berita membeku, lalu perlahan menghilang seolah tidak pernah ada.

Ia teringat catatan Reginald yang ditemukannya tertempel di bawah keyboard: secarik kertas tisu dengan diagram alir kacau dan tulisan tangan ceker ayam: "Jika ragu, tambahkan `!important`."

Dengan putus asa, Barn menambahkan `!important` pada setiap properti CSS yang berhubungan dengan terowongan, termasuk `.tunnel-reality-adjustment` dan `border` pada `body.tunnel-page`. Ia bahkan menambahkan properti baru, sekadar untuk berjaga-jaga:

```css
.reality-patch-just-in-case {
  position: fixed;
  top: 0; left: 0;
  width: 100vw; height: 100vh;
  background-color: rgba(128, 128, 128, 0.001); /* Jaring pengaman tak terlihat abu-abu? - Barn */
  z-index: 99999 !important;
  pointer-events: none !important;
}
```

Ia menyimpan file itu dan menahan napas. Tidak terjadi apa-apa. Di luar jendela, lalu lintas tampak normal. Tidak ada suara aneh dari ventilasi. Potret walikota tetap lurus. Terowongan itu, setidaknya untuk saat ini, aman. Meskipun, menurut laporan saksi mata kemudian, beberapa pengemudi melaporkan mendengar suara "klik" samar setiap kali mereka melewati pintu masuk terowongan, seolah-olah seseorang baru saja menekan tombol "Simpan".

Barn bersandar di kursinya, berkeringat dingin. Ia memutuskan dua hal: pertama, ia tidak akan pernah lagi menyentuh `style.css` bagian terowongan. Kedua, ia butuh kopi. Banyak kopi.

Saat ia hendak bangkit, printer dot matrix di ujung ruangan mulai berderak. Sebuah memo baru meluncur keluar. Dari Brenda.

"Barnaby, kerja bagus menstabilkan server. Namun, penggunaan properti `!important` secara berlebihan dianggap praktik buruk dalam pengembangan web modern. Mohon siapkan presentasi PowerPoint 75 slide yang menjelaskan justifikasi penggunaannya, lengkap dengan analisis dampak kinerja pada rendering peramban internal kita. Batas waktu: sebelum makan siang. P.S. Warna `#F5DEB3` masih belum diperbaiki."

Barn menatap memo itu, lalu ke layar komputernya yang menampilkan kode CSS yang kini terasa seperti artefak kuno berbahaya. Ia menghela napas panjang. Mungkin merancang jembatan layang tidak seburuk itu.

---
**Illustration:** "A frantic, sweating man in a drab office cubicle staring wide-eyed at a computer screen displaying complex CSS code with '!important' tags highlighted everywhere. Outside the office window, a large concrete tunnel entrance is visibly cracking with faint, web-like lines, while a nearby traffic light blinks erratically in a Morse code pattern. The overall style should be humorous and slightly absurd, capturing the panic and the bizarre reality-bending situation."