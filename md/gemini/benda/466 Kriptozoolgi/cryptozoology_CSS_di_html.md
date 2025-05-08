# Kaskade Kode Keramat Kriptid

## Departemen yang Dilupakan Waktu (dan Desainer Web)

Di sudut Universitas Lower Crumpling yang lebih mirip gudang sapu yang diperluas daripada pusat keilmuan, bersemayamlah Departemen Kriptozoologi. Ini bukan departemen yang akan Anda pamerkan kepada calon donatur kaya, kecuali jika donatur tersebut memiliki ketertarikan khusus pada makhluk yang keberadaannya lebih sering diperdebatkan daripada manfaat pajak penghasilan. Kepala departemen, Profesor Alistair Finchley, adalah seorang pria yang antusiasmenya terhadap Kaki-Tiga Berbulu dari Kent melebihi pemahamannya tentang teknologi abad ke-21, sebuah fakta yang terpampang nyata di situs web departemen.

Situs web itu adalah sebuah mahakarya horor digital. Dibuat sekitar tahun 1998 menggunakan editor WYSIWYG yang mungkin disertakan gratis dalam sekotak sereal, situs itu menampilkan teks berkedip, GIF animasi yeti yang menari-nari secara serampangan, dan skema warna yang tampaknya dipilih dengan melemparkan anak panah ke roda warna sambil mata tertutup. Yang paling parah adalah tata letaknya, yang berubah drastis tergantung pada fase bulan atau, lebih mungkin, pada browser apa pun yang cukup malang untuk mencoba menampilkannya. Memperbaikinya adalah tugas yang diberikan kepada Bernard Bumble, seorang desainer web lepas yang menerima pekerjaan itu karena putus asa dan kesalahpahaman tentang arti "kripto" dalam deskripsi pekerjaan.

"Jadi," kata Profesor Finchley, menunjuk layar CRT-nya yang berdengung dengan bangga, menampilkan halaman yang kacau balau. "Kami hanya perlu sedikit menyegarkannya. Mungkin tambahkan... *pop*."

Bernard menatap layar, mencoba memahami bagaimana sesuatu yang sudah begitu kacau bisa diberi 'pop' tanpa menyebabkan kerusakan retina permanen. "Maksud Anda... memperbaiki struktur HTML dan merapikan CSS-nya?"

"CSS?" Profesor Finchley tampak bingung. "Apakah itu semacam saus baru? Tidak, tidak, Bernard. Maksud saya *pop*! Seperti, Anda tahu..." Dia membuat gerakan tangan yang tidak jelas yang bisa berarti apa saja dari ledakan kecil hingga serangan burung camar. "Semangat!"

Bernard menghela napas. Ini akan menjadi pekerjaan yang panjang.

## Menggali Kode Purba

Bernard mulai bekerja, menyelami kode sumber situs web seperti seorang arkeolog memasuki makam yang terkutuk. HTML-nya adalah campuran tag usang dan praktik terbaik yang diabaikan. Tapi CSS-nya... oh, CSS-nya adalah sebuah teka-teki tersendiri. Itu bukan hanya buruk; itu *aneh*. Ada blok komentar yang tampaknya tidak berhubungan sama sekali dengan gaya visual.

`/* Lokasi: Di bawah Pohon Ek Ketiga, saat fajar menyingsing */`
`.sidebar { float: left; width: 200px; /* Jangan beri makan setelah tengah malam */ }`

Awalnya, Bernard mengira ini hanyalah catatan eksentrik dari pengembang sebelumnya, mungkin seseorang yang terlalu banyak minum kopi atau kurang tidur. Tapi komentar-komentar itu terus muncul, semakin aneh setiap kali.

`#footer { clear: both; text-align: center; /* Pola sisiknya asimetris, cenderung ungu */ }`

`h2.cryptid_sighting { font-family: 'Wingdings'; color: transparent; /* Suaranya seperti mesin fax yang rusak */ }`

Wingdings? Warna transparan? Komentar tentang pola sisik dan suara mesin fax? Bernard mulai curiga bahwa ini bukan sekadar kebodohan. Ini adalah kebodohan yang *terstruktur*.

Dia mencoba bertanya pada Profesor Finchley tentang komentar-komentar aneh itu. "Ah, itu pasti peninggalan Profesor Grimfang," kata Finchley sambil lalu, lebih sibuk mengatur koleksi gips jejak kaki yang meragukan. "Dia yang mendirikan departemen ini. Sedikit... *imajinatif*, orang tua itu. Selalu mencoret-coret di mana-mana. Mengira kode komputer adalah buku catatan pribadinya."

Bernard tidak yakin. Komentar-komentar itu tampak terlalu spesifik. Dan mengapa menggunakan properti CSS yang aneh seperti `color: transparent` pada judul penting? Kecuali... jika tujuannya bukan untuk dilihat, tetapi untuk *ada* di sana, menyembunyikan sesuatu dalam struktur itu sendiri?

## Penemuan yang Tidak Disengaja (dan Tidak Dirender dengan Benar)

Didorong oleh rasa ingin tahu yang tidak sehat dan kebosanan akibat memperbaiki tag `<blink>` yang tak terhitung jumlahnya, Bernard mulai memperlakukan komentar CSS dan properti aneh itu bukan sebagai kesalahan, tetapi sebagai petunjuk. Dia menyalin semua komentar aneh itu ke dalam dokumen terpisah. Dia memperhatikan pola: referensi lokasi, deskripsi fisik, kebiasaan perilaku.

`/* Perhatian: Sensitif terhadap frekuensi 12kHz */`
`.navigation_menu { display: none; /* Kecuali jika Anda menawarkan kue jahe */ }`

`body { background-image: url('images/static_noise.gif'); /* Mengumpulkan baut dan mur berkilau */ }`

Dia kemudian menemukan satu set aturan CSS yang sangat aneh, terkubur jauh di dalam file `styles_old_do_not_delete.css`:

```css
.elusive-entity {
  position: absolute;
  width: 1px;
  height: 1px;
  overflow: hidden;
  clip: rect(1px, 1px, 1px, 1px);
  /* Koordinat terakhir: 51.5074° N, 0.1278° W - Di bawah jembatan, tapi hanya saat gerimis */
  /* Suka warna: #FA8072 (Salmon) */
  /* Catatan Grimfang: Tampaknya bereaksi terhadap sintaks CSS yang salah. Semakin buruk kodenya, semakin aktif dia. Mungkin ini menjelaskan situs web departemen? */
}
```

Koordinat itu menunjuk ke suatu tempat di London. Makhluk yang bereaksi terhadap CSS yang buruk? Apakah Profesor Grimfang, dalam keeksentrikannya, secara tidak sengaja menemukan kriptid digital? Makhluk yang hidup di—atau mungkin *adalah*—kesalahan rendering browser? Makhluk yang tertarik pada kode yang buruk seperti ngengat pada api?

Ini menjelaskan segalanya. Situs web departemen bukanlah produk ketidakmampuan; itu adalah *habitat*. Lingkungan yang dibuat khusus, sebuah terarium digital untuk... entah apa itu.

Bernard merasa pusing. Dia datang untuk memperbaiki beberapa CSS, dan malah menemukan kemungkinan keberadaan spesies baru yang hidup di celah-celah World Wide Web, yang tertarik oleh kode yang ditulis dengan buruk.

Dia melihat kembali ke layar CRT Profesor Finchley, yang masih menampilkan halaman web yang kacau. Tiba-tiba, teks yang berkedip dan GIF yang menari tidak tampak begitu buruk. Mereka tampak... hidup. Mungkin salah satu piksel yang salah tempat itu sedang menatapnya kembali.

Dengan gemetar, Bernard menambahkan komentar baru ke CSS:

`/* Halo? Ada orang di sana? Bawa kue jahe? */`

Dia menekan Simpan dan Refresh. Untuk sesaat, dia bersumpah melihat salah satu GIF yeti itu mengedipkan mata padanya. Atau mungkin dia hanya butuh kopi. Mungkin kopi yang sangat, sangat banyak. Memperbaiki situs web ini tiba-tiba menjadi jauh lebih menarik, dan jauh lebih mengkhawatirkan. Dia bertanya-tanya apakah asuransi lepasnya mencakup serangan oleh anomali berbasis CSS. Kemungkinannya kecil.

---
**Illustration:** "A frantic-looking web developer, Bernard Bumble, staring wide-eyed at a vintage computer screen displaying a horrifyingly messy website with blinking text and dancing yeti GIFs. Hidden within the CSS code visible in a text editor window next to it are bizarre comments like 'Feeds on Tuesdays' and 'Likes Salmon color'. In the corner of the screen, a single pixel seems to slightly glitch, forming a tiny, almost imperceptible eye staring back at him. The overall style is chaotic, colorful, and slightly absurd."