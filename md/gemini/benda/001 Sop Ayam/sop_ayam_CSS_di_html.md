# Warung Kode Santoso

## Hari Ketika Kuah Menjadi Kotak

Budi Santoso adalah pria yang percaya pada tradisi, terutama tradisi sop ayam legendaris warungnya yang resepnya diturunkan dari nenek buyutnya yang, menurut legenda keluarga, pernah membuat sop untuk seorang raja Jawa yang sedang sakit gigi (sang raja sembuh, meski giginya tetap tanggal seminggu kemudian, tapi itu detail kecil). Sop ayam Budi adalah simfoni rasa kaldu, kelembutan ayam kampung pilihan, dan rempah rahasia yang hanya diketahui oleh Budi dan seekor cicak yang kebetulan sering mangkal di dekat toples bumbu. Namun, Budi juga pria yang terdesak modernisasi. Pelanggan makin sedikit, kalah oleh kafe-kafe dengan wifi kencang dan kopi yang harganya bisa untuk membeli setengah ekor ayam kampung Budi.

"Kita harus digital, Pakde!" seru Dimas, keponakannya yang baru lulus kursus kilat "Menjadi Unicorn dalam Seminggu". Dimas datang dengan kacamata tebal, rambut disisir klimis ke samping (meski sebagian selalu lolos dan menantang gravitasi), dan sebuah laptop penuh stiker *startup* fiktif. "Resep Pakde itu aset! Harus *online*, *cloud-based*, *synergized*!"

Budi, yang pemahaman tertingginya tentang *cloud* adalah awan cumulonimbus pembawa hujan, hanya mengangguk pasrah. Ia setuju resep sop ayamnya yang ditulis tangan di buku resep berminyak itu "didigitalisasi" oleh Dimas. Lebih parah lagi, atas saran Dimas yang menggebu-gebu tentang "Otomatisasi Industri Kuliner 4.0", Budi menghabiskan tabungannya untuk membeli "SupMaster 5000", sebuah mesin perak mengkilap buatan pabrik antah-berantah yang menjanjikan bisa memasak sop ayam konsisten hanya dengan menekan satu tombol dan mengumpankannya dengan "data resep digital". Manualnya setebal bantal, ditulis dalam bahasa Inggris yang terasa seperti diterjemahkan bolak-balik melalui lima bahasa menggunakan aplikasi gratisan.

Hari pertama SupMaster 5000 beroperasi adalah bencana. Sop ayam yang keluar... aneh. Kuahnya bening di satu sisi, keruh pekat di sisi lain. Potongan ayamnya semua berkumpul di pojok kiri mangkuk, seolah sedang rapat penting. Wortelnya terpotong dalam ukuran yang sama persis, 10 piksel kali 10 piksel, atau setidaknya begitulah rasanya di lidah. Dan rasanya? Hambar, tapi dengan *aftertaste* yang ganjil, seperti... kertas?

"Ini pasti *error* di *input*!" seru Dimas setelah mencicipi sesendok dan hampir tersedak. "Pakde masukkin bahannya bener, kan? Sesuai *database*?"

"Database apa?" tanya Budi bingung. "Aku cuma masukkin ayam, wortel, bawang, garam..."

"Bukan, Pakde! *Database* digitalnya! Yang aku bikin!" Dimas membuka laptopnya dengan panik. Terpampanglah sebuah halaman web sederhana berjudul "Resep Sop Ayam Warisan Nenek Moyang (v.1.0)". Daftar bahan dan langkah-langkah tertulis di sana. "Nih, Pakde. *Clean code*. Aku pake HTML sama CSS biar tampilannya *aesthetic*!"

Budi menatap layar. Tulisannya memang rapi. Judulnya besar dan berwarna merah menyala (`color: #FF0000;`). Daftar bahan di sebelah kiri (`float: left;`), langkah-langkah di sebelah kanan (`float: right;`). Ada bingkai putus-putus di sekeliling resep (`border: 2px dashed grey;`) dan sedikit ruang kosong di sekeliling teks (`padding: 15px;`). "Terus hubungannya sama sop jadi aneh apa, Le?"

"Gak ada!" Dimas bersikeras. "CSS itu cuma buat *styling* tampilan di layar, Pakde. Gak mungkin ngaruh ke rasa sop. Ini pasti mesinnya yang error. Produk KW nih jangan-jangan!" Dimas mulai mengetik ulasan pedas di marketplace tempat Budi membeli mesin itu.

## Misteri Margin dan Padding Rasa

Hari-hari berikutnya tidak membaik. Setiap kali SupMaster 5000 beraksi, hasilnya adalah variasi kegagalan kuliner yang membingungkan. Suatu hari, sopnya terasa sangat asin di bagian bawah mangkuk, seolah semua garam diberi properti `margin-bottom: 20px;`. Hari lain, kuahnya terasa tebal dan berat, mengingatkan Budi pada deskripsi Dimas tentang `font-weight: bold;`. Pernah sekali, potongan seledrinya tampak transparan (`opacity: 0.5;`), membuat pelanggan bertanya apakah itu hiasan atau memang bagian dari sop.

Pelanggan setia mulai menghilang. Yang tersisa hanya menatap mangkuk mereka dengan ekspresi campuran antara bingung dan ngeri. "Pak Budi," kata Pak RT suatu siang, "Sopnya ini kok... tata letaknya kurang responsif, ya?"

Budi hampir menangis. Ia merindukan masa-masa tangannya pegal mengaduk panci besar, aroma kaldu memenuhi warung, dan pelanggan tersenyum puas. Kini warungnya beraroma ozon samar dari mesin dan keputusasaan.

Malam itu, Budi tak bisa tidur. Ditemani kopi hitam dan sisa sop gagal dari siang (yang anehnya terasa sedikit *miring*, mungkin efek `transform: skewX(-10deg);` yang Dimas sempat coba untuk judul resep?), ia duduk menatap SupMaster 5000 yang diam mengancam. Di sebelahnya, laptop Dimas masih terbuka, menampilkan kode resep itu.

Matanya terpaku pada baris-baris kode CSS. `color: #FF0000;`... `float: left;`... `padding: 15px;`... `border: 2px dashed grey;`... Tiba-tiba, sebuah ide gila, ide yang sangat tidak masuk akal sampai-sampai terasa mungkin benar di tengah kegilaan ini, melintas di benaknya. Ia teringat satu bagian di manual SupMaster 5000 yang ia lewati karena terlalu pusing, sesuatu tentang "Interpretasi Format Resep Eksternal Tingkat Lanjut".

Jangan-jangan... jangan-jangan mesin bodoh ini tidak hanya membaca *teks* resepnya, tapi juga... *CSS*-nya? Jangan-jangan `color: #FF0000;` diterjemahkan sebagai perintah untuk menambahkan sesuatu yang merah (cabai? pewarna makanan?) hingga kuahnya menyala? `float: left;` sebagai instruksi untuk menempatkan semua elemen padat (ayam, wortel) ke sisi kiri? Dan `padding: 15px;`... apa mesin itu menambahkan 15 *unit* "bantalan" tak berasa ke dalam sop? Bagaimana dengan `border: 2px dashed grey;`? Apakah itu menjelaskan rasa aneh seperti kertas karton abu-abu putus-putus di pinggiran mangkuk?

Itu absurd. Itu gila. Itu... sangat mungkin terjadi pada mesin seharga diskon besar dengan manual terjemahan Google Translate.

## Resolusi Tanpa Gaya

Paginya, Budi menyeret Dimas ke depan mesin. Dengan gemetar, Budi menjelaskan teorinya. Dimas awalnya tertawa terbahak-bahak, menyebut Pakdenya terlalu banyak menghirup uap sop. Tapi ketika Budi menunjukkan korelasi antara perubahan CSS yang Dimas iseng lakukan kemarin sore ("Biar lebih *chic*, Pakde!") dengan rasa sop pagi ini yang terasa memiliki *box-shadow* tipis, tawa Dimas mereda.

"Gak mungkin..." bisik Dimas, pucat pasi. "CSS kan cuma buat tampilan..."

"Mungkin buat laptopmu, Le!" bentak Budi. "Tapi buat mesin perak ini, CSS itu instruksi masak!"

Dengan tangan gemetar, Dimas menghapus seluruh file CSS yang terhubung ke halaman resep HTML itu. Hanya tersisa teks hitam standar di latar putih. *Plain* HTML. Mereka memasukkan data resep (yang sekarang tampak membosankan di layar) ke SupMaster 5000, menahan napas.

Mesin berderak, mendesis, lalu mengeluarkan sop. Budi menyendoknya dengan ragu. Kuahnya kuning keemasan merata. Ayam dan wortelnya tersebar normal. Aromanya... persis seperti sop buatan tangannya. Ia mencicipi. Matanya terbelalak. Ini dia! Rasa kaldu yang kaya, gurihnya ayam, manisnya wortel, sentuhan rempah rahasia! Ini sop ayamnya!

Budi menatap Dimas, lalu ke SupMaster 5000. Ia mencabut kabel mesin itu dari stopkontak dengan mantap. "Besok," katanya, "kita jual mesin ini. Bilang saja ini pembuat kopi artistik."

Dimas hanya bisa mengangguk lesu, merenungi bahaya *styling* yang tak terkendali. Warung Budi Santoso mungkin takkan pernah sepenuhnya digital, tapi setidaknya, sop ayamnya kembali memiliki rasa yang benar, bukan sekadar properti visual yang diterjemahkan secara harfiah oleh mesin sinting. Dan cicak di dekat toples bumbu tampak mengangguk setuju.

---
**Illustration:** "A slightly frazzled Indonesian man in a chef's apron staring in horror at a bowl of chicken soup where all the chicken pieces are rigidly aligned to the left side, the carrots are perfect tiny squares, and the broth seems to have a faint dashed border around the edge. Next to him, a sleek, overly complicated soup machine gleams menacingly, displaying HTML/CSS code like `float: left;` and `padding: 15px;` on a small screen. A younger man with glasses looks on in bewildered panic."