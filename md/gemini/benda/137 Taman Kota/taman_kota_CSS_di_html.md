# Rumput Hijau Gradasi Linear

### Divisi Pertamanan yang Memerlukan Refactoring

Budi Santoso bukanlah orang yang rumit. Setidaknya, itulah yang selalu ia katakan pada cermin setiap pagi sebelum berangkat kerja. Namun, semesta, dalam kebijaksanaannya yang kadang terasa seperti bug perangkat lunak yang belum ditambal, memutuskan bahwa Budi, seorang staf rendahan di Dinas Pertamanan dan Tata Ruang Kota Antah Berantah, harus mengembangkan obsesi yang agak spesifik: Cascading Style Sheets, atau yang lebih mesra ia sapa sebagai CSS.

Bagi Budi, dunia bukanlah panggung sandiwara Shakespeare, melainkan sebuah dokumen HTML raksasa yang render-nya buruk sekali. Dan episentrum dari render yang kacau ini adalah Taman Kota Harmoni Sentosa, tempat ia menghabiskan delapan jam sehari, lima hari seminggu, untuk melakukan hal-hal yang menurut deskripsi pekerjaannya melibatkan "pemeliharaan keindahan dan kerapian", namun menurut interpretasi CSS-nya lebih mirip "memperbaiki elemen-elemen dengan properti inline style yang mengerikan dan tanpa struktur semantic yang jelas".

"Lihat itu, Pak Hardjo," kata Budi suatu Senin pagi, menunjuk hamparan rumput yang warnanya agak belang-belang seperti layar monitor lawas yang kena magnet. "Itu jelas masalah `background-image`. Harusnya kita pakai `linear-gradient`, dari `#34A853` ke `#2C8E4A`. Lebih modern, lebih bersih."

Pak Hardjo, kepala seksi Budi yang rambutnya menipis seiring bertambahnya tumpukan formulir di mejanya, menghela napas panjang. Helaan napas Pak Hardjo adalah sebuah mahakarya efisiensi birokrasi; mampu menyampaikan kelelahan, kebingungan, dan keinginan kuat untuk segera pensiun dalam satu hembusan udara basi. "Budi," katanya pelan, seolah berbicara pada pot tanaman yang bandel, "itu rumput. Cukup disiram dan dipotong. Tidak perlu 'gradasi linier'. Anggaran kita tidak mencakup pembelian cat semprot warna hijau dua nada."

Budi menggeleng tak percaya. Pak Hardjo jelas tidak mengerti. Ini bukan soal cat. Ini soal *prinsip*. Ini soal `user experience` pengunjung taman. Bagaimana orang bisa merasa harmonis di Taman Harmoni Sentosa jika `padding` antar petak bunga tidak konsisten dan patung pahlawan lokal (yang menurut Budi memiliki `z-index` terlalu tinggi sehingga menutupi visual bunga anyelir di belakangnya) tampak mengambang tanpa `box-shadow` yang layak?

"Tapi Pak," Budi mencoba lagi, mengeluarkan buku catatan kecilnya yang penuh coretan aneh—campuran denah taman dan potongan kode CSS. Di halaman terakhir, tertulis jelas: `plakat.peresmian { transform: rotate(-3.7deg); /* PERLU DIBENERIN! URGENT!! */ }`. "Setidaknya kita bisa perbaiki plakat peresmian di gerbang utama itu. Miringnya itu mengganggu `alignment` visual seluruh `header` taman!"

Pak Hardjo memijat pelipisnya. "Budi, plakat itu sudah miring sejak dipasang sepuluh tahun lalu. Katanya sengaja dibuat begitu oleh senimannya, melambangkan dinamika pembangunan kota atau apalah. Biarkan saja. Sekarang, tolong pastikan area bermain anak bersih dari daun kering. Itu prioritas."

Budi mengangguk patuh di luar, tapi di dalam, prosesor logikanya sedang melakukan `compiling` sebuah rencana revolusioner. Jika manajemen tidak mau mengerti bahasa `styling` yang benar, maka ia harus mengambil inisiatif. Ia akan menjadi `front-end developer` bagi realitas fisik taman ini.

### Implementasi Style Secara Manual

Misi Budi dimulai keesokan harinya. Berbekal meteran gulung, kaleng cat sisa proyek pengecatan kantor (yang warnanya, sayangnya, hanya ada krem pucat `#F5F5DC` dan biru kantor `#ADD8E6`), serta buku catatan saktinya, ia mulai "mengaplikasikan style".

Target pertamanya adalah bangku taman. Menurut Budi, bangku-bangku kayu itu terlalu monoton. Ia memutuskan untuk memberikan efek `hover`—meskipun ia tidak yakin bagaimana caranya tanpa JavaScript, tapi ia akan mencobanya. Ia mengecat separuh bagian atas bangku dengan warna biru kantor. "Ini `state default`," gumamnya. "Nanti kalau ada yang duduk, nah, itu `state:hover` atau `state:active`. Harusnya warnanya berubah... mungkin jadi krem?" Ia memandang kaleng cat krem dengan ragu. Mungkin ia perlu mempelajari `event listener` fisik.

Selanjutnya, ia beralih ke petak bunga mawar. Masalahnya jelas: `margin` antar tanaman tidak seragam. Dengan meteran gulung, ia mulai mengukur jarak antar mawar dengan presisi milimeter. "Ini harusnya `margin: 15px auto;`," keluhnya sambil mencabuti beberapa anak mawar yang dianggapnya melanggar `box model`. Seorang ibu muda yang sedang mendorong kereta bayi menatapnya dengan curiga. Budi hanya tersenyum lebar, senyum seseorang yang yakin sedang melakukan pelayanan publik tingkat tinggi.

Puncak karyanya hari itu adalah upaya "memperbaiki" `z-index` patung pahlawan. Tentu saja, ia tidak bisa memindahkan patung perunggu seberat satu ton itu. Tapi ia bisa mengubah persepsi visualnya. Dengan hati-hati, menggunakan sisa cat krem, ia mulai menggambar garis tipis di sekeliling dasar patung, mencoba menciptakan efek `border` atau `outline` yang halus. "Mungkin kalau `border`-nya jelas, orang akan sadar kalau patung ini adalah elemen `foreground`, dan bunga anyelir itu `background`," pikirnya keras. Hasilnya? Patung itu kini tampak seperti baru saja keluar dari kamar mandi dan lupa mengeringkan bagian bawah kakinya yang berbusa.

Pak Hardjo, saat melakukan inspeksi sore, nyaris terkena serangan jantung ringan. "BUDI! APA YANG KAMU LAKUKAN DENGAN BANGKU ITU? DAN KENAPA MAWAR-MAWAR ITU SEKARANG BOTAK SEBAGIAN? DAN PATUNG ITU... KENAPA ADA BUSA SABUN DI KAKINYA?!"

"Itu bukan busa sabun, Pak," koreksi Budi dengan tenang. "Itu upaya simulasi properti `border: 1px solid #F5F5DC;` untuk memperbaiki hierarki visual. Dan bangku itu sedang dalam transisi `state`. Mawarnya saya atur `margin`-nya agar `layout`-nya rapi."

Pak Hardjo tidak berkata apa-apa lagi. Ia hanya berjalan gontai kembali ke kantor, kemungkinan besar untuk mencari formulir pengajuan cuti sakit jangka panjang atau brosur rumah jompo.

### Hari Validasi W3C

Seminggu kemudian, datanglah hari yang ditakuti sekaligus dinanti: Inspeksi Tahunan oleh Bapak Walikota. Taman Kota Harmoni Sentosa harus tampil sempurna. Pak Hardjo menghabiskan tiga hari terakhir memastikan setiap daun kering tersapu, setiap sampah terangkat, dan yang terpenting, Budi Santoso dijauhkan dari segala jenis alat pertukangan, cat, atau benda apa pun yang bisa disalahartikan sebagai properti CSS. Budi ditugaskan menjaga gudang peralatan, sebuah ruangan gelap tanpa jendela yang menurut Budi memiliki `overflow: hidden;` yang parah.

Rombongan Walikota tiba tepat pukul sepuluh pagi. Pak Hardjo, dengan senyum kaku yang dipaksakan, menyambut mereka di gerbang utama. Semuanya berjalan lancar pada awalnya. Walikota memuji rumput yang (meskipun tidak gradasi linear) cukup hijau. Beliau mengagumi bunga-bunga yang (meskipun `margin`-nya mungkin masih kacau di mata Budi) tampak berwarna-warni.

Namun, ketika rombongan mendekati plakat peresmian taman, bencana kecil terjadi. Plakat perunggu besar yang dipasang di atas pilar batu itu memang miring, seperti yang selalu dikeluhkan Budi (`transform: rotate(-3.7deg);`). Selama ini tidak ada yang terlalu memperhatikannya. Tapi hari itu, entah karena getaran langkah rombongan atau sekadar hukum gravitasi yang akhirnya bosan dengan kemiringan itu, salah satu baut penahan plakat yang sudah berkarat memutuskan untuk menyerah.

Dengan bunyi 'KRREK... PLANG!', plakat perunggu itu melorot beberapa senti, kini tergantung dengan kemiringan yang jauh lebih dramatis, mungkin sekitar `transform: rotate(-25deg);`. Yang lebih parah, ujung bawahnya yang tajam kini mengarah tepat ke jalur pejalan kaki.

Walikota terlonjak kaget. Ajudan sigap menarik beliau mundur. Pak Hardjo memucat seperti dinding kantor yang baru dicat krem pucat. Keheningan canggung menyelimuti taman.

Tiba-tiba, dari arah gudang, terdengar suara Budi. Ia berhasil menyelinap keluar, mungkin melalui `viewport` jendela ventilasi yang kecil. "NAH! KAN! SUDAH SAYA BILANG!" serunya sambil berlari mendekat, buku catatannya teracung. "Itu `transform property`-nya tidak stabil! Sudah saya catat di `issue tracker` saya! Harusnya pakai `transform-origin: top left;` dan bautnya diperiksa `integrity`-nya! Ini masalah `maintenance` fundamental, Pak!"

Walikota menatap Budi, lalu ke plakat yang hampir jatuh, lalu ke Pak Hardjo yang tampak ingin ditelan bumi. Alih-alih marah, sebuah senyum tipis terbit di bibir Walikota. Beliau menoleh ke ajudannya. "Catat," perintahnya. "Kita perlu tinjau ulang semua standar pemeliharaan aset kota. Mungkin... kita memang perlu pendekatan yang lebih... *struktural*." Beliau menepuk bahu Pak Hardjo. "Kepala Seksi Anda ini... punya perhatian pada detail yang luar biasa. Sedikit eksentrik, tapi semangatnya bagus."

Pak Hardjo hanya bisa melongo. Budi, di sisi lain, tersenyum penuh kemenangan. Akhirnya, ada yang mengerti pentingnya `syntax` yang benar dalam tata kelola dunia fisik. Ia merasa divalidasi, seolah-olah W3C (World Wide Web Consortium) baru saja memberikan stempel persetujuan pada seluruh eksistensinya. Mungkin besok ia akan mengusulkan penggunaan `flexbox` untuk mengatur tata letak area piknik. Dunia ini penuh potensi `styling` yang belum tergali.

---
**Illustration:** "A slightly bewildered man in a park ranger uniform (Budi) proudly pointing at a crooked, half-fallen bronze plaque on a stone pillar in a city park, holding a small notebook filled with CSS code scribbles. Nearby, a stressed-looking older man in a suit (Pak Hardjo) facepalms, while a mayor figure looks thoughtfully intrigued. A park bench in the background is awkwardly painted half-blue, half-cream. The style should be whimsical and slightly absurd, reminiscent of cartoonish realism."