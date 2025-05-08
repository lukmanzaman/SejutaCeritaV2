# Manual Penataan Unggas Berbasis Markup

Jatmiko Bintoro menatap ayam jantannya dengan kerutan frustrasi yang dalam di dahi, kerutan yang bahkan bisa dideskripsikan memiliki border-bottom: 2px solid #333;. Ayam jantan itu, yang dengan penuh kebanggaan ia beri nama <div> (karena ia adalah blok konten utama di kandangnya), sekali lagi menolak untuk mematuhi properti margin-left: auto; margin-right: auto; yang susah payah ia coba terapkan sepanjang pagi. Alih-alih berada di tengah kandang dengan anggun, si Div malah terus menerus mencoba float: right;, menabrak dinding bambu dengan bunyi ‘tuk’ yang monoton dan mengganggu layout keseluruhan peternakan.

"Ayolah, Div!" seru Jatmiko, mengacungkan sebuah salinan lusuh dari "Panduan Beternak Efisien dengan HTML & CSS: Panduan Visual Ternak Anda" yang ia temukan terkubur di bawah tumpukan disket bekas di pasar loak digital minggu lalu. "Manual ini bilang kau seharusnya bisa di-center! Apa kau tidak membaca spesifikasinya?"

Div hanya berkokok nyaring, sebuah suara yang menurut Jatmiko terdengar mencurigakan mirip dengan notifikasi error sistem operasi lawas. Bulu-bulunya yang seharusnya berwarna background-color: #FFFFFF; dengan aksen border: 1px dashed #FFA500; (sesuai bab 3 tentang "Styling Unggas Dasar"), tampak sedikit acak-acakan, seolah rendering engine-nya mengalami gangguan.

Beternak di era modern, pikir Jatmiko getir, tidak seperti yang dibayangkan kakeknya. Kakeknya hanya perlu memberi makan dan membersihkan kandang. Jatmiko? Ia harus memastikan setiap ayam memiliki DOCTYPE yang benar, menghindari deprecated tags pada pola bulu mereka, dan secara berkala melakukan validation check untuk memastikan tidak ada syntax error dalam perilaku mereka. Kemarin, misalnya, seekor ayam betina bernama <span> tiba-tiba mulai bertelur dalam format heksadesimal. Butuh waktu tiga jam dan konsultasi forum daring peternak-web untuk memperbaikinya (solusinya ternyata hanya perlu menambahkan content-type: application/egg; charset=UTF-8 pada pakannya).

## Inspeksi Mendadak dan Masalah Kompatibilitas Lintas-Browser

Pagi itu semakin rumit dengan kedatangan sebuah van berwarna abu-abu birokrasi yang membosankan, dengan logo "Dinas Validasi Ternak Terstruktur" terpampang di sisinya. Dari dalamnya muncul seorang wanita berperawakan kaku, mengenakan blazer yang disetrika begitu sempurna hingga tampak seperti gambar vektor. Namanya, seperti yang tertera di lencana id="inspektur" miliknya, adalah Ibu Puspita Regulasi.

"Selamat pagi, Bapak Jatmiko," sapanya datar, suaranya terdengar seperti text-to-speech dengan kualitas rendah. "Saya di sini untuk melakukan audit kesesuaian markup ternak Anda sesuai dengan Standar Nasional Unggas versi 5.0, revisi terbaru."

Jantung Jatmiko serasa melakukan requestAnimationFrame yang tak perlu. Inspeksi! Ia belum siap. Stylesheet untuk ayam-ayam dara bahkan belum selesai di-debug.

Ibu Puspita mengeluarkan sebuah tablet seukuran talenan dan mulai berjalan mengelilingi kandang, mengetuk-ngetuk layarnya dengan pena stylus yang mengeluarkan bunyi ‘klik’ presisi. "Hmm, saya lihat ada beberapa isu rendering di sini," gumamnya sambil mengamati seekor ayam yang bulu ekornya tampak sedikit pixelated. "Apakah Anda sudah mencoba clearing cache pada unggas ini?"

"Saya... saya sudah coba memberinya air rendaman hard drive bekas, Bu," jawab Jatmiko gugup. "Sesuai saran di forum."

Ibu Puspita mendengus pelan, sebuah suara yang mirip error code 404. "Forum daring tidak bisa diandalkan, Pak Jatmiko. Anda harus merujuk pada dokumentasi resmi. Sekarang, mari kita periksa responsiveness kandang ini."

Ia mengeluarkan sebuah alat aneh yang tampak seperti penggaris raksasa dengan penanda piksel dan mulai mengukur lebar kandang. "Bagaimana performa layout ini pada viewport yang lebih kecil? Apakah ayam-ayam ini bisa beradaptasi jika, katakanlah, terjadi gempa tektonik lokal yang mengubah grid system lahan Anda?"

Jatmiko hanya bisa menelan ludah. Ia bahkan belum memikirkan soal @media queries untuk kandangnya. Ia terlalu sibuk mencoba membuat Div berhenti floating.

"Dan ayam jantan utama Anda ini," lanjut Ibu Puspita, menunjuk Div yang kini mencoba mematuk seutas kabel USB berwarna pelangi yang menjuntai misterius dari sudut atap kandang – kabel yang entah bagaimana selalu ada di sana sejak Jatmiko membeli lahan ini. "Properti position-nya tampaknya absolute padahal seharusnya relative terhadap parent container kandang. Ini bisa menyebabkan masalah z-index jika ada ayam lain yang mencoba menempati coordinate space yang sama."

"Dia memang agak sulit diatur, Bu," keluh Jatmiko. "Sudah saya coba pakai !important tapi..."

"Oh, jangan sekali-kali menggunakan !important secara sembarangan!" potong Ibu Puspita tajam, matanya menyipit. "Penggunaannya diatur ketat dalam Lampiran Z ayat 14b. Penyalahgunaan dapat menyebabkan cascade failure yang tidak terduga pada seluruh ekosistem peternakan. Ada peringatan jelas tentang ini di manual standar, di footnote halaman 347, paragraf 6, kalimat ketiga dari bawah."

Jatmiko teringat samar-samar pernah melihat footnote itu di manualnya, tapi tulisannya sangat kecil dan bahasanya begitu teknis sehingga ia mengabaikannya. Kabel USB itu... kenapa Div tertarik padanya? Detail kecil yang selalu ia abaikan.

## Tag Penting dan Kegagalan Sistematis

Setelah Ibu Puspita pergi (dengan meninggalkan setumpuk formulir bug report yang harus diisi Jatmiko), keputusasaan melanda Jatmiko. Ia harus membuat Div patuh. Reputasinya sebagai peternak modern dipertaruhkan. Ia membuka kembali manualnya, mencari bagian tentang !important.

Peringatan: Penggunaan tag !important pada elemen biologis-markup dapat memicu mode diagnostik tak terduga. Gunakan hanya sebagai upaya terakhir dan pastikan backup data unggas sudah dilakukan.

"Ah, omong kosong birokrasi," gumam Jatmiko, mengabaikan peringatan itu seperti ia mengabaikan notifikasi pembaruan perangkat lunak. Ia mengambil keyboard nirkabel anti-air miliknya, mengarahkannya pada Div, dan mengetik dengan mantap:
    
    
          #ayam-div {
      margin-left: auto !important;
      margin-right: auto !important;
      float: none !important;
      position: relative !important;
    }
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Css

IGNORE_WHEN_COPYING_END

Ia menekan 'Enter' dengan penuh keyakinan.

Untuk sesaat, tidak terjadi apa-apa. Div hanya memiringkan kepalanya. Lalu, sesuatu yang aneh terjadi. Kabel USB di sudut kandang mulai bersinar redup. Kemudian, sebuah suara mendengung rendah, seperti hard drive tua yang sedang bekerja keras, memenuhi udara.

Tiba-tiba, bulu Div menghilang. Bukan rontok, tapi lenyap begitu saja, digantikan oleh kerangka garis-garis hijau neon, persis seperti mode wireframe pada perangkat lunak desain 3D. Ayam-ayam lain di kandang juga mengalami transformasi serupa. Kandang bambu sederhana itu kini dipenuhi unggas-unggas kerangka hijau yang bergerak kaku. Suara kokokan mereka berubah menjadi bunyi beep dan boop digital.

Layar tablet Ibu Puspita yang tertinggal di atas tumpukan karung pakan tiba-tiba menyala, menampilkan pesan: KERNEL PANIC - UNEXPECTED !IMPORTANT TAG DETECTED IN LIVESTOCK_MODULE. INITIATING DEBUG MODE. AWAITING TECHNICIAN.

Jatmiko mundur perlahan, matanya terbelalak.

## Penjelasan yang Sama Sekali Tidak Memuaskan

Beberapa jam kemudian, Jatmiko duduk di teras rumahnya yang reyot, menyeruput kopi instan yang rasanya seperti null value. Di halaman, beberapa orang berseragam mirip Ibu Puspita (tapi dengan logo "SimuFarm Inc.") sibuk membongkar kandang ayam dan memasukkan ayam-ayam wireframe itu ke dalam peti berpendingin nitrogen cair.

Seorang pria berkacamata tebal, yang memperkenalkan diri sebagai Dr. Arifin Logaritma, Kepala Divisi Realitas Bocor SimuFarm, duduk di hadapannya.

"Jadi, Bapak Jatmiko," kata Dr. Arifin sambil menyesuaikan kacamatanya. "Tampaknya Anda tanpa sengaja menemukan salah satu... ehm... glitch antarmuka kami."

Menurut penjelasan Dr. Arifin yang berbelit-belit dan penuh jargon teknis yang membuat kepala Jatmiko pening, ternyata lahan peternakan yang dibelinya itu berada tepat di atas titik kebocoran realitas dari server simulasi peternakan virtual paling canggih di dunia, SimuFarm™. Manual yang ia temukan adalah versi beta internal yang bocor. Ayam-ayam itu bukan ayam sungguhan, melainkan proyeksi kuantum semi-fisik yang merespons perintah mirip CSS karena programmer asli game itu adalah seorang frontend developer yang frustrasi.

Ibu Puspita Regulasi? Bukan inspektur pemerintah. Dia adalah teknisi senior SimuFarm™ yang menyamar, bertugas memantau anomali dan memastikan tidak ada user (seperti Jatmiko) yang tanpa sengaja memicu protokol darurat – seperti menggunakan !important pada ayam jantan utama. Kabel USB itu adalah port akses darurat untuk debugging.

"Manual itu memang sedikit menyesatkan," Dr. Arifin mengakui. "Narasi di dalamnya ditulis oleh intern kami yang terlalu banyak minum kopi dan percaya bahwa ayam benar-benar bisa di-style pakai CSS. Kami sedang merevisinya."

Sebagai kompensasi atas "ketidaknyamanan" dan karena Jatmiko secara tidak sengaja berhasil mengidentifikasi bug kritis (!important memicu debug mode alih-alih hanya meng-override style), SimuFarm™ menawarinya pekerjaan. Bukan sebagai peternak, tentu saja. Tapi sebagai "Konsultan Penataan Unggas Virtual". Gajinya? Telur digital premium dan akses beta ke ekspansi SimuFarm™ berikutnya: "Beternak Kambing dengan JavaScript Frameworks".

Jatmiko menatap layar tabletnya, tempat kontrak kerja digital menunggu tanda tangannya (e-signature). Di kejauhan, ia masih bisa mendengar bunyi beep samar dari ayam-ayam wireframe yang dimasukkan ke truk. Mungkin, pikirnya, beternak digital tidak terlalu buruk. Setidaknya ia tidak perlu membersihkan kotoran ayam sungguhan. Atau mungkin ia hanya perlu menerima bahwa realitas itu sendiri adalah sebuah markup language yang ditulis dengan buruk dan penuh bugs. Narator cerita ini pun tidak sepenuhnya yakin. Bisa jadi ayamnya memang hanya sangat, sangat patuh pada sintaks yang benar. Siapa tahu?

---

**Illustration:** "A whimsical, slightly chaotic scene in a rural Indonesian farm setting. A flustered farmer, Jatmiko, wearing a traditional 'peci' cap, holds a thick manual titled 'HTML & CSS Chicken Farming'. He's gesturing wildly at a rooster named 'Div' which is hilariously trying to position itself against the right wall of the bamboo coop (float: right). A stern-looking female inspector, Ibu Puspita, in an overly formal blazer, is measuring the rooster's 'padding' with a giant pixel ruler while holding a color picker tool towards its feathers. In the corner, a brightly colored USB cable dangles conspicuously near the coop. The overall style should be absurd and cartoonish, blending technology metaphors with a traditional farm environment."
