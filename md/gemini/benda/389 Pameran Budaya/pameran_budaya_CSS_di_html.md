# Tatanan Ruang Warisan Leluhur

## Kontainer Kosong Bernama Harapan

Bambang menatap aula besar yang kosong itu dengan perasaan campur aduk antara antusiasme magang dan firasat buruk yang samar-samar terasa seperti bau kaus kaki basah yang terlupakan di sudut ruangan. Ini adalah hari pertamanya di Komite Pelestarian Budaya Mengupas Apel Dengan Presisi Sub-Milimeter Suku Pedalaman Lubuk Dalam (KPBMAPSPMSPLD), sebuah nama yang bahkan untuk mengucapkannya saja sudah membutuhkan tiga tarikan napas dan secangkir kopi kental. Tugasnya? Membantu menyukseskan Pameran Akbar Warisan Kupasan Apel yang akan datang.

Ketua komite, Ibu Retno Wulandari Puspitaningrum (nama yang membutuhkan kartu nama ukuran A5), tampak bersemangat namun sedikit tegang. "Bambang, perkenalkan ini Pak Agus Prawiro," ujar Ibu Retno, menunjuk seorang pria kurus berkacamata tebal yang sedang mengukur jarak antara dua pilar dengan alat aneh menyerupai penggaris laser mainan. "Beliau adalah Konsultan Tata Letak Digital terkemuka yang akan mendesain alur pameran kita agar... *user-friendly*."

Pak Agus mengangguk tanpa mengalihkan pandangan dari lasernya. "Hmm, `padding` antar pilar ini minimal butuh `200px`, Bu. Atau kita bisa pakai `flexbox` untuk distribusi ruang yang lebih dinamis. Bagaimana kalau pilar ini kita anggap sebagai `child element` dari `container` aula ini?"

Bambang mengerjap. *Digital? Piksel? Flexbox?* Bukankah ini aula fisik? Mungkin ini semacam metafora budaya tingkat tinggi yang belum dia pahami. Dia memutuskan untuk diam dan mencatat dalam buku notesnya: "Pilar = elemen anak. Aula = kontainer. Cari tahu apa itu fleksboks."

Ibu Retno tersenyum kaku. "Tentu, Pak Agus. Yang penting estetis dan sesuai dengan filosofi mengupas apel suku Lubuk Dalam: presisi, efisiensi, dan... keteraturan."

"Presisi? Efisiensi? Keteraturan?" Pak Agus tampak berbinar. "Itu kan prinsip dasar *Cascading Style Sheets*! Tenang saja, Bu. Dengan CSS yang tepat, *layout* pameran ini akan sangat logis dan terstruktur. Saya sudah siapkan *stylesheet*-nya." Dia menepuk-nepuk tas laptopnya yang usang.

Bambang menambah catatannya: "CSS = Filosofi Kupas Apel?" Firasat buruknya kini terasa seperti bau durian yang difermentasi dalam septic tank.

## Implementasi Gaya Mengambang

Minggu-minggu berikutnya adalah sebuah simfoni kekacauan yang diorkestrasi oleh logika CSS Pak Agus yang diterapkan secara brutal pada realitas fisik. Bambang, sebagai narator tak berdaya dari kegilaan ini, menyaksikan semuanya dengan mata terbelalak.

Lemari kaca berisi artefak kulit apel purba yang seharusnya menjadi pusat perhatian, tiba-tiba dipasang menggantung lima sentimeter di bawah plafon. "Ini `position: absolute; top: -50px;`, Bambang," jelas Pak Agus dengan sabar. "Agar tidak mengganggu *flow* elemen di bawahnya. Efisien." Pengunjung harus membawa teropong atau memanjat kursi untuk melihatnya.

Jalur pengunjung yang seharusnya lurus dan jelas, malah dibuat berkelok-kelok aneh, kadang menyempit tiba-tiba, kadang memaksa orang berjalan mundur. "Ini saya terapkan `flex-direction: row-reverse;` pada bagian ini, lalu `grid-template-columns: 1fr 0.2fr 1fr;` di lorong sana," gumam Pak Agus sambil mengetik di laptopnya, seolah sedang mengatur elemen di layar, bukan manusia sungguhan. Beberapa pengunjung lansia terjebak di sudut yang lebarnya hanya `calc(100% - 95%)`.

Pencahayaan menjadi mimpi buruk tersendiri. Lampu sorot di atas artefak paling berharga, sebuah Pengupas Apel Giok dari abad ke-7, hanya menyala jika tidak ada orang yang mendekat. Begitu ada yang melangkah mendekat untuk melihat lebih jelas, lampu padam. "Itu efek `:hover`, Bambang," kata Pak Agus. "Secara *default*, elemennya `opacity: 1;`, tapi saat di-*hover*, `opacity: 0;`. Interaktif, kan?"

Bambang mencoba melaporkan anomali ini kepada Ibu Retno. "Bu, pengunjung banyak yang tersesat dan mengeluh tidak bisa melihat koleksi..."

"Ah, Bambang," potong Ibu Retno sambil mengipas-ngipas wajahnya yang memerah, "Itu namanya interpretasi artistik. Pak Agus ini jenius. Dia menciptakan pengalaman pameran yang *imersif* dan menantang persepsi. Sangat... *postmodern*."

Pak Agus, yang mendengar percakapan itu, menambahkan, "Kalau ada yang tidak tampil benar, mungkin *cache browser*... eh, maksud saya, *persepsi* pengunjungnya perlu di-*clear* dulu." Dia kemudian sibuk menambahkan `!important` pada beberapa "aturan" di catatannya, berharap bisa menimpa hukum fisika.

Situasi memuncak ketika delegasi dari Persatuan Pengupas Jeruk Dengan Kuku Kelingking (PPJKK), rival abadi KPBMAPSPMSPLD, datang berkunjung. Mereka terjebak di area `overflow: hidden;` selama dua puluh menit, mengira itu bagian dari "instalasi seni interaktif penyiksaan psikologis". Ketua delegasi PPJKK keluar dengan wajah ungu karena marah dan kurang oksigen.

## Resolusi Tak Terduga dan Div yang Salah Tempat

Hari pembukaan pameran adalah bencana yang sudah diramalkan, namun tetap spektakuler dalam skala absurditasnya. Pengunjung bertabrakan, tersesat dalam *margin* negatif, dan mengeluh karena beberapa pajangan tampak saling tumpang tindih secara aneh. "Itu masalah `z-index`," gumam Pak Agus sambil mencoba mengatur ulang posisi seorang pengunjung yang terjepit di antara dua papan informasi. "Seharusnya bapak ini berada di *layer* belakang."

Puncak kekacauan terjadi ketika Mahakarya Kupasan Apel Milenium, artefak paling suci suku Lubuk Dalam, tidak terlihat di mana pun dalam kotak pajangannya yang megah. Pengunjung panik. Ibu Retno hampir pingsan.

"Pak Agus! Di mana apelnya?!" jerit Ibu Retno, suaranya bergetar.

Pak Agus memeriksa laptopnya dengan panik. "Sebentar, Bu... Saya cek *stylesheet*-nya... Oh, astaga! Maaf, Bu. Ternyata *container div* untuk apel itu propertinya `display: none;`. Saya kira belum divalidasi isinya jadi saya sembunyikan dulu dari *render tree*..."

"DISEMBUNYIKAN?!" Ibu Retno siap meledak. "Ini pameran FISIK, Pak Agus! Bukan halaman web!"

Saat itulah Pak Agus, dengan ekspresi pencerahan yang aneh, mengeluarkan selembar kertas lecek dari tasnya. Itu adalah *brief* asli penugasan. Dia membacanya pelan, dahinya berkerut. "Lho... ini tulisannya... 'Mohon dibuatkan desain *layout* yang menarik untuk *platform digital* pameran...' Astaga! Saya kira 'platform digital' itu maksudnya aula pameran ini yang pakai lampu digital!"

Seluruh aula hening seketika, kecuali suara dengungan samar dari lampu `:hover` yang terus berkedip di sudut ruangan. Ternyata, terjadi kesalahan fatal dalam penerjemahan email dari divisi IT ke divisi kuratorial. Pak Agus dipekerjakan untuk membuat *website* pameran, bukan mengatur tata letak fisik aula. Anggaran yang minim untuk dekorasi pun kini masuk akal – itu adalah anggaran untuk *hosting* dan *domain*. Laser pointer anehnya? Ternyata memang hanya laser pointer biasa yang biasa ia gunakan untuk presentasi.

Ibu Retno akhirnya benar-benar pingsan. Di tengah kekacauan itu, Bambang, dengan sisa-sisa kewarasannya, mulai mengarahkan pengunjung yang bingung. "Permisi Bapak/Ibu, pintu keluar ada di bagian `<footer>` sebelah sana... Hati-hati, ada `padding` yang agak lebar di dekat toilet..."

Seorang kritikus seni independen yang kebetulan nyasar ke pameran, menulis ulasan keesokan harinya, memuji pameran itu sebagai "Sebuah dekonstruksi ruang dan makna yang brilian, menantang batas antara dunia fisik dan digital. Pengalaman kuratorial paling membingungkan abad ini!"

Pak Agus, tampak sama sekali tidak terpengaruh oleh bencana fisik yang diciptakannya, sudah sibuk membuka laptopnya di sudut, mulai membuat *mockup* untuk *website* pameran yang sebenarnya. "Kali ini harus *responsive*," gumamnya pada diri sendiri. Bambang, sementara itu, bersumpah dalam hati, setelah magang ini selesai, dia akan beralih karir menjadi peternak lele. Setidaknya lele tidak mengenal `float: left;`.

---
**Illustration:** "An absurdly chaotic cultural exhibition hall where display cases are stuck halfway into walls (`position: absolute`), visitors walk backwards along winding paths (`flex-direction: row-reverse`), lights flicker strangely based on proximity (`:hover`), and a confused web developer is trying to adjust a real person's position using CSS terminology (`z-index`), while the committee head faints dramatically in the background. Style: Cartoonish, surreal, Douglas Adams-esque visual humor."