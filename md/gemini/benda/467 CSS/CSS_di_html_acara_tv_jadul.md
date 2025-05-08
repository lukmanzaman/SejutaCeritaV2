# Validasi W3C untuk Goyang Dombret

## Selamat Datang di Distopia Berwarna Pastel

Di kota Tertata Rapi, hari Selasa selalu berwarna biru kobalt (#4169E1), kecuali jika sedang musim pancaroba, di mana gradasi lembut ke arah hijau laut (#2E8B57) diperbolehkan setelah pukul empat sore, asalkan transisinya tidak melebihi 300 milidetik dengan kurva *ease-in-out*. Ini bukan sekadar preferensi estetika warga; ini adalah Peraturan Tata Warna Harian Pasal 17 Ayat 3b, bagian integral dari Kode Gaya Hidup Universal (KGHU) yang dengan cermat mengatur—atau lebih tepatnya, *men-styling*—setiap aspek kehidupan.

Barnaby Klump, seorang Analis Kepatuhan Visual Junior Tingkat II di Departemen Penataan Estetika Kehidupan Sehari-hari (DPESK), sedang menyesap teh *earl grey*-nya (disajikan dalam cangkir dengan properti `border-radius: 5px; background-color: #F5F5DC; /* Beige */`) sambil menatap tumpukan kaset video Betamax tua di mejanya. Kaset-kaset ini adalah artefak dari Zaman Kekacauan Pra-KGHU, sebuah era barbar ketika orang-orang bebas mengenakan pola polkadot dan garis-garis secara bersamaan, dan ketika acara televisi tidak memiliki palet warna yang konsisten. Tugas Barnaby hari ini: mengarsipkan dan, jika mungkin, memberi anotasi KGHU pada koleksi acara TV jadul yang baru ditemukan di gudang bawah tanah Balai Kota, tepat di sebelah ruang penyimpanan acar mentimun kedaluwarsa (yang, ironisnya, memiliki keteraturan warna yang mengagumkan).

"Ini benar-benar mengerikan," gumam Barnaby pada dirinya sendiri, sambil memutar salah satu kaset di pemutar video antik yang telah dimodifikasi DPESK dengan port USB-C dan peringatan *pop-up* jika mendeteksi pelanggaran rasio aspek. Layar menampilkan sebuah acara variety show hitam-putih berjudul "Goyang Gembira Pak Lurah". Kualitas gambarnya buruk, suaranya kresek-kresek, dan yang paling parah, Pak Lurah itu sendiri.

## Sebuah Tugas yang Lebih Membingungkan dari Float Kiri

Pak Lurah, seorang pria tambun berkumis tebal dengan peci miring, sedang bergoyang dengan antusiasme yang jelas-jelas melanggar Peraturan Gerak Tubuh Harmonis Pasal 9 (`animation-timing-function` yang direkomendasikan adalah `cubic-bezier(0.25, 0.1, 0.25, 1.0)`). Gerakannya patah-patah, tidak terduga, dan sesekali melibatkan kibasan sarung yang berbahaya dekat dengan pot tanaman kaktus di latar (sebuah elemen dekoratif yang jelas tidak memiliki `margin` yang memadai dari elemen aktif di `foreground`).

Barnaby menghela napas, membuka aplikasi anotasi KGHU di tabletnya. Aplikasi ini, yang dikenal secara internal sebagai 'CSSifier Kehidupan', seharusnya memungkinkan Barnaby menerapkan tag dan properti gaya hipotetis pada elemen-elemen di video.

"Baiklah, mari kita coba," katanya, mengetik dengan ragu. "`#pakLurah { motion-blur: none; /* Gerakan terlalu acak */ transform: scale(0.9); /* Mungkin sedikit lebih kecil? */ }`."

Tidak ada yang terjadi di layar, tentu saja. Aplikasi ini hanya untuk dokumentasi. Tapi bahkan secara hipotetis, Barnaby kesulitan. Bagaimana cara mendefinisikan `keyframes` untuk goyangan yang tampaknya menentang hukum fisika dan selera yang baik? Warna? Hitam-putih adalah mimpi buruk standarisasi. Barnaby mencoba: `element.pakLurah.sarung { background-image: linear-gradient(to right, #333, #CCC); /* Sekadar formalitas */ }`.

"Tidak berguna," keluhnya.

Pintu kantornya mendesis terbuka (`transition: opacity 0.5s ease-in;`), dan masuklah atasannya, Nyonya Periwinkle, Kepala Divisi Validasi Konten Analog. Wajahnya adalah topeng ketenangan berwarna lavender pucat (#E6E6FA), sesuai dengan mandat warna hari Selasa untuk pejabat senior.

"Ada kemajuan dengan artefak-artefak barbar itu, Klump?" tanyanya, suaranya datar seperti properti `line-height: 1;`.

"Saya sedang mencoba menganalisis 'Goyang Gembira Pak Lurah', Nyonya," jawab Barnaby. "Struktur visualnya... uh... non-konformis. Sulit menerapkan KGHU. Gerakan Pak Lurah ini, misalnya, properti `animation` apa yang cocok? Sepertinya `infinite alternate chaotic-swing`."

Nyonya Periwinkle mencondongkan tubuh, matanya menyipit ke layar. "Memang tidak terstruktur. Lihat latar belakangnya. Pola taplak meja itu jelas merupakan pelanggaran Pasal 28 tentang Kompleksitas Tekstur Visual. Dan kaktus itu... `z-index`-nya pasti salah."

"Saya khawatir kita mungkin harus menandainya sebagai 'Konten Tidak Dapat Distandarisasi'," kata Barnaby, berharap mendapat persetujuan. Itu berarti dia bisa memasukkannya ke dalam incinerator arsip dan kembali mengurus hal-hal yang lebih mudah, seperti memastikan semua gagang pintu di kota memiliki lengkungan `bezier` yang sama.

"Tidak secepat itu, Klump," balas Nyonya Periwinkle. "Sistem Pusat menginginkan semua data historis diindeks. Kita harus mencoba. Mungkin kita bisa memecahnya menjadi komponen-komponen individual? Buat *pseudo-element* untuk kumisnya? `pakLurah::kumis { transform: rotate(3deg) !important; }`?"

Barnaby menelan ludah. Ini akan menjadi hari yang panjang.

## Pak Lurah Melawan Aturan Cascading

Selama beberapa jam berikutnya, Barnaby mencoba segala cara. Dia mencoba menerapkan *grid layout* imajiner pada panggung kecil itu. Dia mencoba mendefinisikan *utility classes* untuk setiap penari latar yang gerakannya sama kacaunya. Dia bahkan mencoba menulis komentar CSS yang menjelaskan ketidakmungkinan tugas itu: `/* TODO: Konsultasikan dengan Departemen Fisika Kuantum mengenai properti goyangan ini. Mungkin memerlukan dimensi baru? */`.

Dia memutar adegan di mana Pak Lurah mencoba juggling tiga buah kelapa sambil bernyanyi lagu tentang panen singkong. Kelapa-kelapa itu terbang ke arah yang tak terduga, melanggar setiap hukum `trajectory` yang diketahui dalam KGHU.

"Ini gila," bisik Barnaby. "Bagaimana orang bisa hidup seperti ini? Tanpa `padding`, tanpa `margin`, tanpa `box-shadow` yang jelas?"

Dia memutuskan untuk istirahat dan memeriksa log sistem pengarsipan otomatis, berharap ada *error code* yang bisa membebaskannya dari tugas ini. Saat itulah dia melihatnya. Sebuah entri log dari tahun pertama KGHU diterapkan, tersembunyi di antara ribuan baris *debugging* sistem sanitasi kota.

`Log Timestamp: 01/04/Tahun 1 KGHU`
`Source: SystemInit.script`
`Event: Configuration Parse Error`
`Details: Failed to load primary lifestyle schema 'Blueprint_Hidup_Harmonis_v1.xml'. Attempting fallback using 'Brosur_Pariwisata_TertataRapi_Final_FINAL_Rev2.css'. Applying styles globally as default life parameters.`
`Severity: Minor (Visual inconsistency likely, functional impact negligible)`

Barnaby membaca ulang pesan itu. Dan sekali lagi. *Brosur Pariwisata?* Seluruh Kode Gaya Hidup Universal, fondasi masyarakat Tertata Rapi, aturan `font-family` untuk ucapan selamat pagi, `border-color` untuk pagar taman, `transition-duration` untuk membuka pintu kulkas... semuanya didasarkan pada file CSS yang dimaksudkan untuk mengatur tata letak brosur liburan?

## Ketika Bug Menjadi Panduan Hidup

Pikiran Barnaby berputar lebih kacau dari goyangan Pak Lurah. Jadi, obsesi kota pada keteraturan visual, warna-warna yang ditentukan, gerakan yang diukur... itu semua adalah hasil dari *bug*? Sebuah kesalahan interpretasi kode oleh sistem komputer purba yang bodoh?

Dia menatap kembali ke layar, di mana Pak Lurah baru saja tersandung kabel mikrofonnya sendiri (`event.preventDefault()` jelas tidak terpanggil). Kekacauan itu. Ketidaksempurnaan itu. Tiba-tiba, itu tidak tampak seperti pelanggaran, melainkan... kebebasan? Keaslian yang canggung?

Nyonya Periwinkle kembali beberapa saat kemudian, membawa diagram alir baru tentang 'Strategi Anotasi Elemen Kumis Dinamis'.

"Klump, saya pikir saya punya solusinya," katanya, menyodorkan tablet.

Barnaby menatap diagram itu, lalu ke layar TV, lalu kembali ke log sistem di tabletnya. Sebuah ide gila, ide yang sangat non-KGHU, mulai terbentuk.

"Nyonya," kata Barnaby perlahan, "Saya rasa... saya rasa kita salah mendekati masalah ini."

"Apa maksudmu, Klump? Kurang *specificity*?"

"Bukan. Mungkin... mungkin 'Goyang Gembira Pak Lurah' tidak perlu divalidasi."

Nyonya Periwinkle tampak seolah Barnaby baru saja menyarankan untuk menggunakan `font: Comic Sans MS;` pada dokumen resmi. "Tidak divalidasi? Klump, itu melanggar..."

"Saya tahu," potong Barnaby, merasakan getaran aneh yang mungkin merupakan pelanggaran Pasal 4 tentang Stabilitas Emosional. "Tapi lihat dia, Nyonya. Dia... dia *gembira*. Kodenya mungkin kacau, tapi *semangatnya*... itu... itu `100% valid`."

## Mungkin Sebaiknya Kita Pakai `!important` Saja

Nyonya Periwinkle terdiam, menatap Pak Lurah yang kini sedang mencoba mengajari penonton tarian ayam yang rumit. Ada kerutan kecil di dahinya yang biasanya mulus (#E6E6FA). Mungkin sebuah *glitch* di *rendering* emosinya?

Barnaby, merasa berani oleh penemuannya dan kemungkinan bahwa seluruh sistem yang dia layani adalah lelucon kosmik, mengambil kaset "Goyang Gembira Pak Lurah" dari pemutar.

"Saya pikir," katanya, "artefak ini memerlukan kategori baru. Bukan 'Tidak Dapat Distandarisasi', tapi... 'Penting Secara Historis Karena Ketidaksempurnaannya'." Dia bahkan mungkin akan menambahkan `!important` di catatan arsipnya nanti.

Nyonya Periwinkle tidak langsung menjawab. Dia hanya menatap kaset di tangan Barnaby, lalu ke luar jendela di mana warga Tertata Rapi berjalan dengan langkah-langkah terukur dalam pakaian biru kobalt mereka. Untuk sesaat, Barnaby mengira dia melihat sedikit warna pink (#FFC0CB) muncul di pipinya, tapi itu mungkin hanya efek pencahayaan atau bug KGHU lainnya. Siapa yang tahu lagi sekarang? Yang jelas, hari Selasa di Tertata Rapi tiba-tiba terasa sedikit kurang biru kobalt.

---
**Illustration:** "A slightly stressed office worker in a bland, overly organized, pastel-colored office attempting to apply CSS code labels (like `#pakLurah { animation: chaotic-swing }`) onto a flickering black-and-white TV screen showing a chubby, mustachioed man in traditional Indonesian clothes dancing wildly and erratically. The worker looks confused, holding a steaming teacup with a perfect border-radius, while the TV seems to defy all logic and order."