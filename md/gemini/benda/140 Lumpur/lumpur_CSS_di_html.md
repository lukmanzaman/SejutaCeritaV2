# Kegagalan Penataan Gaya Kolam Coklat

## Departemen yang Seharusnya Tidak Pernah Ada

Departemen Penyelarasan Estetika Lingkungan dan Kerapian Digital (DPELKD) adalah salah satu kreasi birokrasi yang lahir dari komite yang terlalu banyak minum kopi dan terlalu sedikit memahami dunia nyata. Misinya, sebagaimana tertulis dalam piagam pendirian setebal 400 halaman yang dicetak bolak-balik dengan *margin* sempit untuk menghemat kertas (sebuah ironi yang luput dari perhatian semua orang), adalah "mengaplikasikan prinsip-prinsip desain digital terdepan untuk optimalisasi ruang fisik publik demi sinergi harmonis antara yang terlihat dan yang terkodekan." Dalam praktiknya, ini berarti mereka menghabiskan sebagian besar waktu mendebatkan apakah warna tempat sampah umum harus `#CCCCCC` atau `#DDDDDD` dan apakah jalur pejalan kaki lebih baik menggunakan `display: flex` atau `display: grid` dalam perencanaan tata ruang kota.

Kantor DPELKD sendiri merupakan monumen bagi ambiguitas tujuan. Dindingnya dicat warna abu-abu netral yang secara teori menenangkan, namun dalam praktiknya hanya berhasil membuat semua orang merasa seperti berada di dalam awan mendung permanen. Satu-satunya warna cerah datang dari tumpukan formulir berwarna pastel yang tidak pernah benar-benar dibaca siapa pun. Di sinilah Barnaby Klump, seorang Spesialis Integrasi Fisio-Digital Tingkat Madya (gelar yang ia curigai diciptakan hanya agar muat di kartu nama), menghabiskan hari-harinya.

Barnaby adalah tipe orang yang percaya bahwa setiap masalah di dunia, mulai dari kemacetan lalu lintas hingga kucing tetangga yang berisik, dapat diselesaikan dengan algoritma yang tepat dan sedikit *refactoring*. Saat ini, masalah yang mendarat di mejanya (secara metaforis, karena semua memo sekarang berbentuk PDF yang dilampirkan ke email dengan subjek seperti "FWD: FWD: RE: URGENT: Tindak Lanjut Isu Spasial Non-Optimal") adalah sebuah area berlumpur yang membandel di Taman Aspirasi Publik.

## Lumpur, Bertemu Lembar Gaya Bertingkat

"Ini bukan sekadar genangan, Barnaby," kata Mr. Pootle, Kepala DPELKD, sambil menunjuk sebuah foto buram di layar tabletnya. Foto itu menunjukkan area coklat basah yang luas di tengah hamparan rumput hijau. "Ini adalah... *anomali layout visual*. Sangat mengganggu alur estetika taman. Kita perlu menerapkan *best practice* di sini."

Barnaby mengangguk dengan sungguh-sungguh, kacamatanya melorot sedikit di hidungnya. "Saya mengerti, Pak. Mungkin kita bisa mendeklarasikan area tersebut sebagai `<div id='zona-inkonsistensi-hidrologis'>` dan kemudian menerapkan beberapa properti CSS untuk mengontrol perilakunya?"

Agnes Periwinkle, veteran departemen yang sudah melihat lebih banyak restrukturisasi organisasi daripada Barnaby melihat pembaruan *framework* JavaScript, mendengus pelan dari sudut ruangannya. "Atau," katanya dengan nada datar, "kita bisa memeriksa drainasenya?"

Mr. Pootle melambai tidak sabar. "Agnes, Agnes... itu pemikiran *legacy*. Kita berada di abad ke-21! Kita perlu solusi yang *scalable* dan *responsive*. Barnaby, saya ingin proposal di meja saya besok pagi. Pikirkan *floats*, *positioning*, mungkin sedikit *gradient* untuk transisi yang lebih mulus ke area rumput."

"Bagaimana dengan `z-index`?" tanya Barnaby antusias. "Jika kita bisa membuat rumput memiliki `z-index` lebih tinggi dari lumpur..."

"Ide bagus!" seru Mr. Pootle. "Pastikan dokumentasinya jelas. Gunakan *inline comments* jika perlu!"

Agnes hanya memutar bola matanya dan kembali menatap layar komputernya yang menampilkan permainan Solitaire yang sudah ia mainkan selama lima belas tahun terakhir. Ia tahu persis di mana letak pipa drainase tua di bawah taman itu – ia pernah ikut rapat perencanaannya di tahun 1987, ketika DPELKD masih bernama "Komite Keindahan Kota" dan solusinya melibatkan sekop, bukan *selector*.

## Implementasi Gaya pada Materi Non-Koperatif

Maka dimulailah Proyek Penataan Ulang Gaya Lumpur (PPUL). Barnaby bekerja tanpa lelah, menghasilkan dokumen setebal 50 halaman berjudul "Spesifikasi CSS v1.0 untuk Entitas Geotekstil Non-Solid di Taman Aspirasi Publik". Dokumen ini mencakup segalanya:

*   `#zona-inkonsistensi-hidrologis { display: none; /* Solusi ideal, tapi mungkin tidak praktis */ }`
*   `.partikel-lumpur { float: left; clear: both; /* Mencegah penumpukan vertikal? */ }`
*   `.genangan-air { border-radius: 50%; /* Untuk estetika yang lebih lembut */ background: linear-gradient(to bottom, #A0522D, #8B4513); /* Warna coklat yang menenangkan */ }`
*   `.rumput-sekitar { position: relative; z-index: 999 !important; /* Menjamin rumput selalu di atas! */ }`

Memo-memo dikirim ke Departemen Pertamanan, berisi instruksi samar tentang "penyesuaian properti visual elemen terdegradasi secara hidrologis". Para petugas taman, orang-orang praktis yang lebih akrab dengan cangkul daripada *cascading style sheets*, hanya bisa menggaruk-garuk kepala. Mereka mencoba menyiram area rumput di sekitar lumpur lebih banyak (interpretasi mereka tentang menaikkan `z-index` rumput) dan meratakan beberapa gundukan lumpur dengan sekop (yang mereka anggap sebagai upaya `clear: both`).

Anehnya, beberapa hal mulai terjadi. Lumpur itu tidak hilang, tentu saja. Lumpur jarang sekali peduli pada deklarasi `!important`. Namun, warnanya tampak sedikit berubah. Di beberapa tempat, ia tampak lebih gelap, hampir seperti `#8B4513`, sementara di tempat lain lebih terang, mendekati `#A0522D`. Dan entah bagaimana, salah satu genangan kecil di tengah tampak sedikit lebih... bulat.

"Lihat!" seru Barnaby penuh kemenangan, menunjukkan foto terbaru kepada Mr. Pootle. "CSS-nya mulai diterapkan! Ada sedikit *rendering lag*, tapi jelas ada kemajuan!"

"Luar biasa!" kata Mr. Pootle. "Mungkin kita perlu mempertimbangkan *framework* lumpur? BootMud? Atau Materialize Sludge?"

Agnes, yang kebetulan lewat sambil membawa cangkir tehnya, melirik foto itu. "Itu bukan CSS, Barnaby," katanya. "Itu karena kemarin hujan deras, jadi warnanya lebih gelap. Dan genangan itu bulat karena kemarin ada anak kecil main lempar batu ke situ." Ia lalu menunjuk detail kecil di sudut foto. "Dan itu, kalau tidak salah, adalah ujung pipa drainase tua yang tersumbat. Mungkin sebaiknya ada yang memeriksanya."

## Kebenaran yang Lembek dan Tidak Terstruktur

Barnaby dan Mr. Pootle menatap foto itu lagi. Memang ada sesuatu yang tampak seperti pipa logam berkarat menyembul dari tepi area berlumpur. Sesuatu yang tidak ada dalam spesifikasi CSS Barnaby.

"Pipa?" tanya Mr. Pootle bingung. "Apakah itu bagian dari *DOM* taman?"

"Itu bagian dari sistem pembuangan air, Pak," kata Agnes sabar. "Benda yang membawa air pergi. Termasuk air yang membuat lumpur."

Terjadi keheningan yang canggung. Barnaby perlahan menurunkan dokumen spesifikasinya. Gagasan bahwa solusi untuk masalah digital yang ia identifikasi mungkin bersifat mekanis dan, terus terang, agak kotor, terasa seperti *bug* fundamental dalam pemahamannya tentang alam semesta.

"Jadi... `display: none;` tidak akan berhasil?" bisik Barnaby.

"Tidak kecuali kau punya penyumbat pipa raksasa," jawab Agnes. Ia menyeruput tehnya. "Tapi mungkin sekop bisa."

Mr. Pootle tampak berpikir keras. "Agnes, apakah... apakah sekop itu *open source*?"

Minggu berikutnya, setelah perdebatan panjang mengenai formulir mana yang harus digunakan untuk permintaan penggalian darurat, pipa drainase itu dibersihkan. Lumpur di Taman Aspirasi Publik perlahan mengering. Barnaby Klump, sedikit kecewa karena solusi analog yang begitu kasar, mulai mengerjakan proyek berikutnya: merancang skema warna heksadesimal untuk pola migrasi burung merpati di alun-alun kota. Ia yakin, kali ini, CSS adalah jawabannya. Agnes hanya memesan lebih banyak teh.

---
**Illustration:** "A bewildered bureaucrat in a drab office, looking stressed, holding a thick document titled 'CSS Specs for Mud v1.0', pointing frantically at a computer screen displaying complex CSS code, while outside the window, two clueless park groundskeepers are futilely trying to arrange real mud puddles in a park according to the CSS diagram using rakes and tiny flags labeled `float: left` and `border-radius: 50%`. One puddle vaguely resembles a circle. The overall mood is grey and comically absurd."