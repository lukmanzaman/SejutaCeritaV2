# Mobil Kuning Penata Letak Dunia Maya

## Tentang Taksi, Tata Letak, dan Teori Konspirasi Pinggir Jalan

Budi Santoso memegang setir taksi kuningnya dengan cengkeraman yang—jika setir itu bisa merasakan—akan dianggap sedikit terlalu posesif. Bukan karena dia takut kehilangan kendali atas kendaraan butut yang lebih banyak menghasilkan bunyi misterius daripada tenaga kuda itu, tetapi karena dia merasa sedang memegang kendali atas sesuatu yang jauh lebih besar: tata letak fundamental realitas perkotaan.

"Lagi-lagi `padding`-nya terlalu besar," gumam Budi pada dirinya sendiri, sambil banting setir menghindari lubang yang menganga seperti tag `<div>` yang lupa ditutup di jalanan Jakarta Selatan. "Dan jelas `z-index` motor itu lebih tinggi dari seharusnya. Harusnya dia di belakang, bukan nyelip kayak elemen `position: absolute;`."

Bagi kebanyakan orang, Budi hanyalah sopir taksi paruh baya dengan kecenderungan mengomel pada lalu lintas. Namun, di dalam kepalanya yang mulai menipis rambutnya, Budi adalah seorang ksatria tanpa tanda jasa, seorang debugger dunia nyata yang berjuang melawan implementasi kode yang buruk dari Sang Desainer Web Agung (atau mungkin hanya staf magang Dinas Tata Kota, Budi belum yakin). Teorinya sederhana: seluruh struktur kota, mulai dari lebar trotoar (`width: 100px !important;` - jelas terlalu sempit), warna lampu lalu lintas (`background-color: #FF0000; transition: color 2s ease-in-out;`), hingga pola pergerakan pejalan kaki (`display: flex; flex-wrap: wrap; justify-content: space-between;`), semuanya diatur oleh semacam Cascading Style Sheets (CSS) universal yang, terus terang saja, ditulis dengan sangat ceroboh.

"Lihat itu," katanya pada kursi penumpang yang kosong, menunjuk pada barisan mobil yang parkir sembarangan. "Itu jelas `overflow: visible;` padahal harusnya `hidden`. Dasar amatir."

Hari itu terasa sangat `buggy`. Kemacetan tampak lebih padat dari biasanya (`max-width: 100%; margin: auto;` yang dieksekusi dengan buruk), dan klakson bersahutan seperti notifikasi error JavaScript yang tak kunjung henti. Di tengah kekacauan inilah seorang pria berkacamata tebal, dengan rambut acak-acakan dan aura kepanikan laten, menghentikan taksinya.

"Cepat, Pak! Ke Gedung CyberPrisma Tower 2! Saya sudah terlambat!" seru pria itu sambil membanting pintu. Tas laptopnya terayun mengenai dasbor.

"Santai, Bos," sahut Budi, melirik penumpangnya dari kaca spion. "Ini Jakarta, bukan `localhost`. Semuanya butuh waktu `render`. Lagi pula, sepertinya ada masalah `layout shifting` parah di depan sana."

Pria itu, yang kemudian memperkenalkan diri sebagai Herman, hanya mengerang. "Jangan bicara soal *layout*, Pak. Saya sudah pusing seharian ini gara-gara CSS."

Mata Budi membelalak. *Aha!* Salah satu dari mereka! Salah satu dari para *developer* yang bertanggung jawab atas kekacauan ini!

"Oh ya? Masalah CSS apa, Pak Herman?" tanya Budi, nadanya berubah dari sopir taksi biasa menjadi interogator halus yang menyamar. "Mungkin `flexbox`-nya tidak responsif? Atau ada `selector` yang terlalu spesifik jadi menimpa `styling` lain?"

Herman menatap Budi dengan heran. "Bapak... tahu CSS?"

"Sedikit-sedikit," jawab Budi merendah, padahal dalam hatinya dia merasa seperti Neo yang baru menyadari Matrix. "Saya perhatikan banyak `element` di kota ini yang `styling`-nya aneh. Contohnya tiang listrik di tikungan itu, `margin-left`-nya pasti negatif, terlalu menjorok ke jalan."

Herman tertawa gugup. "Lucu sekali, Pak. Tapi ini serius. Klien saya bisa marah besar kalau *user interface* aplikasi mereka berantakan begini. Semuanya gara-gara *update browser* sialan yang bikin `grid layout` saya jadi kacau balau." Herman mulai mengoceh tentang `subgrid`, `container queries`, dan bagaimana `pseudo-element ::before` tiba-tiba muncul di tempat yang tidak seharusnya.

Budi mendengarkan dengan saksama, mencoba mencocokkan keluhan Herman dengan fenomena lalu lintas di sekitarnya. *Grid layout kacau? Pantas saja persimpangan di depan sana mobilnya saling kunci seperti puzzle yang salah pasang! Pseudo-element muncul sembarangan? Itu pasti menjelaskan kemunculan tiba-tiba gerobak siomay di lajur kanan!*

"Coba Bapak periksa `parent container`-nya," saran Budi dengan serius. "Mungkin ada `property` yang diwariskan tapi tidak sesuai. Atau coba pakai `!important` untuk sementara, biar cepat."

Herman menatap Budi lagi, kali ini dengan campuran antara kebingungan dan sedikit ketakutan. "Pak... ini cuma kode di laptop saya, bukan..."

"Saya tahu, saya tahu," potong Budi cepat, merasa perlu menjaga penyamarannya. "Hanya saran sesama 'pengamat struktur', Pak Herman."

## Ketika Bug Menjadi Nyata (Secara Harfiah)

Mereka terjebak dalam kemacetan total di dekat sebuah jembatan layang yang melengkung dengan sudut yang menurut Budi "secara estetika `border-radius`-nya kurang pas". Herman semakin panik, melihat jam tangannya setiap beberapa detik.

"Gawat! Lima belas menit lagi presentasi! Mati aku!" Herman membuka laptopnya dengan kasar di pangkuannya. Layar menyala, menampilkan baris-baris kode berwarna-warni yang familier bagi Budi.

Budi, didorong oleh rasa ingin tahu yang tak tertahankan (dan keyakinan bahwa dia sedang menyaksikan momen krusial dalam perang melawan desain web yang buruk), sedikit mencondongkan tubuhnya. Dia melihat diagram visual di separuh layar laptop Herman: peta jalanan kota yang disederhanakan, dengan kotak-kotak berwarna mewakili mobil, bergerak mengikuti garis-garis. Dan di sebelahnya, panel CSS yang mengatur tampilan kotak-kotak itu.

"Itu!" seru Budi tiba-tiba, menunjuk ke layar. "Itu dia masalahnya! Bapak pakai `float: left;` untuk semua mobil di jalur itu! Pantas saja mereka menumpuk di satu sisi dan bikin macet!"

Herman mengernyit. "Ini cuma visualisasi simulasi lalu lintas, Pak. Tidak mungkin..." Tiba-tiba Herman terdiam. Matanya membelalak ngeri saat melihat baris kode lain di bagian konfigurasi. Ada komentar yang ditulis tergesa-gesa: `// TODO: Hapus koneksi sementara ke API TrafficLight Control v.0.1 BETA!!!`.

"Astaga," bisik Herman pucat pasi. "Jangan bilang..."

Ternyata, dalam kepanikannya mengejar *deadline* untuk membuat simulasi lalu lintas canggih pesanan Dinas Perhubungan, Herman secara tidak sengaja membiarkan modul eksperimental yang menghubungkan visualisasi CSS di laptopnya dengan sistem pengendali lampu lalu lintas kota tetap aktif. Setiap kali dia mengubah properti CSS untuk 'mempercantik' tampilan simulasinya—mengubah `margin`, `padding`, `position`, atau bahkan `animation-delay`—perubahan itu, melalui serangkaian *bug* dan protokol yang salah paham, diterjemahkan menjadi perintah nyata bagi lampu-lampu lalu lintas di beberapa persimpangan utama. Kekacauan CSS di laptop Herman secara harfiah menyebabkan kekacauan lalu lintas di dunia nyata.

"Jadi... kalau saya ganti `float: left;` ini jadi..." gumam Herman sambil jarinya ragu-ragu di atas keyboard.

"...jadi `display: grid; grid-template-columns: repeat(auto-fit, minmax(100px, 1fr));` mungkin?" celetuk Budi dari kursi depan, sepenuhnya yakin dia sedang memberikan saran desain yang solid untuk tata letak kota.

Entah karena kebetulan atau karena logika absurd kadang kala berhasil, saran Budi (meskipun konteksnya salah total) memberi Herman ide. Dia dengan cepat mengetik beberapa baris kode, menghapus koneksi API beta yang berbahaya itu, dan memperbaiki *bug* visualisasi CSS-nya.

Beberapa saat kemudian, terdengar bunyi klakson yang berbeda—bukan lagi klakson frustrasi, melainkan klakson lega. Lampu lalu lintas di depan tiba-tiba berubah hijau serempak, dan kemacetan perlahan mulai terurai seperti elemen `<div>` yang akhirnya diberi `clear: both;`.

Herman menutup laptopnya dengan lega yang luar biasa. Dia menatap Budi, yang tersenyum puas di kursi kemudi.

"Terima kasih, Pak," kata Herman tulus, meskipun dia tidak sepenuhnya yakin *apa* yang baru saja terjadi atau *bagaimana* sopir taksi ini terlibat. Dia menyodorkan beberapa lembar uang ratusan ribu, jauh melebihi argo. "Ini... untuk konsultasi CSS-nya."

Budi menerima uang itu dengan anggukan bijaksana. "Sama-sama, Pak Herman. Senang bisa membantu merapikan `markup` kota ini sedikit."

Saat Herman turun dengan tergesa-gesa di depan Gedung CyberPrisma Tower 2, Budi kembali menyalakan radio taksinya, siap mencari 'elemen' penumpang berikutnya yang perlu 'di-debug'. Dunia mungkin kacau, pikirnya, tapi setidaknya hari ini satu `bug` kritis berhasil diperbaiki. Dan itu semua berkat seorang sopir taksi yang jeli melihat `styling` yang salah.

---
**Illustration:** "A slightly frantic middle-aged taxi driver wearing a makeshift tinfoil hat shaped like a CSS curly brace, peering intensely at a chaotic city street through his windshield, while in the back seat, a stressed programmer frantically types on a laptop displaying colorful CSS code that seems to magically influence the real traffic lights outside the taxi window, depicted in a quirky, exaggerated cartoon style."