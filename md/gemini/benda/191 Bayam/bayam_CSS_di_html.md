# Perkara Tata Letak Sayuran Hijau

## Munculnya Masalah Berdaun

Retno sedang berada di palung keputusasaan terdalam yang hanya bisa dipahami oleh seorang pengembang web front-end pada pukul 14:53 di hari Selasa: perang melawan properti `display: flex;` yang menolak untuk bekerja sama. Kontainer induknya bersikeras memperlakukan elemen anaknya seperti sekelompok remaja pemalas yang enggan berbaris rapi, meskipun Retno sudah membujuknya dengan `align-items: center;` dan `justify-content: space-between;` yang paling sopan sekalipun. Monitornya dipenuhi kode, tab peramban yang tak terhitung jumlahnya menampilkan solusi Stack Overflow yang kontradiktif, dan secangkir kopi ketiga hari itu mulai kehilangan pesonanya.

Saat itulah pintu kantornya terbuka dengan debaman pelan, diikuti masuknya seorang pria berseragam kurir yang tampak sama lelahnya dengan kode CSS Retno. Di belakangnya, melayang di atas troli hidrolik yang mengerang, adalah sebuah palet. Bukan palet berisi *server* baru atau bahkan *printer* pengganti yang sudah dijanjikan sejak kuartal lalu. Palet itu dipenuhi, dari ujung ke ujung, dengan bayam. Segar. Hijau. Sangat, sangat banyak bayam.

"Permisi, Ibu Retno Wulandari?" tanya kurir itu, menyeka keringat di dahinya dengan punggung tangan sambil melirik tumpukan bayam seolah itu adalah bom waktu.

Retno, yang masih mencoba memvisualisasikan *flex container* imajiner di langit-langit, mengerjap. "Ya, itu saya. Ada perlu apa? Kalau ini soal *deployment* yang gagal kemarin, itu bukan salah saya, itu..."

"Paket untuk Ibu," potong kurir itu, menyerahkan sebuah *clipboard* dengan formulir yang tampak rumit. "Tolong tanda tangan di sini, sini, dan inisial di bagian B/7-Gamma."

"Bayam?" Retno menatap tumpukan sayuran itu, lalu ke kurir, lalu kembali ke bayam. Logikanya, yang sudah terentang tipis oleh CSS, berderit mencoba memproses. "Saya tidak memesan bayam. Ini pasti kesalahan. Mungkin untuk divisi katering? Atau divisi agrikultur eksperimental di lantai 9?"

"Tidak, Bu. Jelas tertulis: Retno Wulandari, Departemen Integrasi Digital, Meja 14-C. Sesuai Formulir B/7-Gamma," tegas kurir itu dengan keyakinan seseorang yang hanya ingin menyelesaikan pengiriman terakhirnya hari itu.

Sebelum Retno sempat berdebat lebih lanjut, Pak Agung, manajernya, muncul di ambang pintu, tertarik oleh keributan itu. Pak Agung adalah tipe manajer yang percaya bahwa masalah apa pun dapat diselesaikan dengan formulir yang tepat dan rapat tindak lanjut.

"Ada apa ini, Retno? Oh, pasokan kantor?" tanya Pak Agung, matanya menyipit pada tumpukan hijau. "Agak... tidak biasa. Biasanya kita dapat staples dan klip kertas."

"Pak, ini bayam. Satu palet penuh. Katanya untuk saya," jelas Retno, nadanya campuran antara panik dan kebingungan total.

"Bayam?" Pak Agung mendekat, mengamati seikat bayam seolah itu artefak alien. "Hmm. Apakah sudah sesuai dengan prosedur pengadaan barang Q-Zed-9? Ada nomor referensinya? Pastikan formulir B/7-Gamma itu diisi dengan benar. Tiga salinan, ya."

"Tapi saya tidak butuh bayam!" seru Retno.

"Kebutuhan itu relatif, Retno," kata Pak Agung bijak. "Yang penting administrasinya benar. Tanda tangani saja formulirnya. Nanti kita adakan rapat untuk membahas strategi utilisasi aset bayam ini." Dengan itu, Pak Agung kembali ke ruangannya, mungkin untuk mencari formulir yang relevan dengan "Utilisasi Aset Sayuran Tak Terduga".

Kurir itu tersenyum penuh kemenangan. Retno, merasa kalah oleh kombinasi birokrasi dan absurditas, menandatangani formulir di tempat yang ditunjukkan. Troli hidrolik mengerang lagi saat palet bayam itu didorong ke satu-satunya ruang kosong di dekat meja Retno, menciptakan dinding hijau yang kini menghalangi pandangan ke pintu.

## Algoritma Penataan Bayam

Ditinggal sendirian dengan gunung bayam dan masalah `flexbox` yang belum terpecahkan, otak Retno mulai melakukan apa yang selalu dilakukannya ketika menghadapi kekacauan: mencoba menerapkan sistem. Dan satu-satunya sistem yang benar-benar ia kuasai adalah CSS.

"Oke," gumamnya pada dirinya sendiri, menatap tumpukan bayam. "Ini jelas bukan `display: inline;`. Terlalu banyak. Ini lebih seperti... `block` element. Atau mungkin `grid`?"

Ia mulai memisahkan bayam. Ikat-ikatan yang lebih besar dan kokoh diletakkannya di bagian bawah, membentuk semacam fondasi. "Ini `position: relative;` sebagai kontainer utama," pikirnya. Kemudian, ia mengambil ikatan yang lebih kecil dan menumpuknya di atas. "Yang ini `position: absolute;`, kita atur `z-index`-nya biar rapi."

Rekan kerjanya, Bima, melongok dari balik kubikelnya. "Retno? Kamu... ngapain sama bayam itu?"

"Mengatur *layout*," jawab Retno singkat, terlalu fokus pada tugasnya. "Aku perlu memastikan `padding` antar tumpukan ini konsisten. Mungkin sekitar `20px`, atau setara dengan dua ruas jari."

Bima hanya menggelengkan kepala dan kembali bekerja, memutuskan bahwa bertanya lebih lanjut hanya akan membuka kotak Pandora berisi jargon teknis yang tak ingin ia dengar.

Selama satu jam berikutnya, Retno berhasil mengubah tumpukan bayam yang kacau menjadi serangkaian tumpukan yang lebih terorganisir, masing-masing dengan "kelas" imajinernya sendiri (`.bayam-segar`, `.bayam-agak-layu`, `.bayam-misterius`). Ia bahkan mulai berpikir tentang skema warna. "Sebagian besar `color: #2E8B57;` (SeaGreen), tapi ada beberapa yang lebih ke `color: #556B2F;` (DarkOliveGreen). Perlu diisolasi."

Pak Agung muncul lagi, kali ini membawa formulir baru. "Retno, saya perlu laporan awal tentang 'Insiden Akuisisi Flora Skala Besar'. Tolong detailkan estimasi volume, kondisi awal, dan potensi dampak pada alokasi ruang kerja." Ia melihat tumpukan bayam yang kini tertata. "Ah, bagus! Sudah mulai diklasifikasikan. Ini menunjukkan inisiatif. Teruskan."

Di tengah kegilaan menata bayam dengan logika CSS, Retno tiba-tiba teringat sesuatu. Formulir B/7-Gamma. Nama itu terasa samar-samar familiar, bukan hanya dari *clipboard* kurir. Ia kembali ke komputernya, mengabaikan bayam sejenak, dan membuka kembali kode CSS yang membuatnya frustrasi tadi pagi.

Matanya menelusuri baris demi baris komentar yang ditinggalkan oleh pengembang sebelumnya, seorang legenda departemen yang terkenal eksentrik bernama Joko "The Oracle" Santoso. Dan di sana, di bagian yang mengatur koneksi API ke sistem inventaris internal, ia menemukannya:

```css
/* TODO: Refactor pricing logic based on supplier ID */
/* NOTE: Temporary fix for inventory sync issue - linked to form B/7-Gamma */
/* WARNING: Variable below might trigger automated procurement if value exceeds threshold! Check supply chain API docs!! */
.product-card[data-inventory-level^="low"] {
  --procurement-trigger-level: 0; /* Joko was here - changed from 100 */
  border-left: 5px solid var(--warning-color, red);
  /* Placeholder variable for Bayam procurement ?? Check legacy system B7G */
  --legacy-ref-code: B/7-Gamma; /* Needs proper mapping! */
}
```

Jantung Retno berhenti sejenak. Formulir B/7-Gamma. Itu bukan kode formulir pengiriman. Itu adalah referensi dalam kode CSS terkutuk yang sedang ia kerjakan! Joko, dalam kejeniusannya yang eksentrik, sepertinya telah menamai variabel atau meninggalkan komentar yang entah bagaimana disalahartikan oleh sistem pengadaan otomatis yang sama bermasalahnya. Mungkin bug di CSS, dikombinasikan dengan API yang rewel, telah memicu pesanan bayam dalam jumlah masif setiap kali *inventory level* tertentu terdeteksi.

## Resolusi Hijau dan Kesimpulan Sementara

Dengan tangan gemetar karena campuran antara penemuan dan kelelahan kafein, Retno menghapus komentar yang membingungkan itu dan mengganti referensi `B/7-Gamma` dengan variabel yang lebih masuk akal dan tidak memicu API (`--internal-tracking-code: obsolete-ref-b7g;`). Ia menyimpan filenya, melakukan *commit* dengan pesan "Fix: Prevent accidental spinach apocalypse via CSS variable typo", dan men-deploy perubahannya. Untuk pertama kalinya hari itu, `flexbox` di layar pratinjaunya tampak berbaris rapi. Entah karena kodenya benar, atau karena alam semesta memutuskan untuk memberinya sedikit kelonggaran.

Tentu saja, itu tidak menyelesaikan masalah tumpukan bayam yang kini mendominasi separuh ruang kantor.

Pak Agung datang lagi. "Retno, bagaimana progres laporan utilisasi aset?"

"Pak," kata Retno pelan. "Saya rasa saya tahu kenapa bayam ini ada di sini. Ini ada hubungannya dengan bug di kode CSS lama dan sistem pengadaan otomatis."

Pak Agung mengerjap. "CSS? Seperti... *Cascading Style Sheets*? Apa hubungannya dengan sayuran?"

"Panjang ceritanya, Pak. Intinya, bug-nya sudah saya perbaiki. Seharusnya tidak akan ada lagi pengiriman bayam."

"Bagus!" seru Pak Agung, tampak lega. "Efisiensi! Proaktif! Itu semangatnya! Sekarang, tentang bayam yang *sudah* ada di sini... saya punya ide brilian. Bagaimana kalau kita adakan 'Festival Kuliner Bayam Antar Divisi'? Kita bisa buat kompetisi, dokumentasikan resepnya di intranet... tentu saja, halamannya harus diformat dengan HTML dan CSS yang rapi sesuai standar perusahaan."

Retno menatap tumpukan bayam, lalu ke wajah antusias Pak Agung, lalu ke monitornya yang akhirnya menampilkan *layout* yang benar. Ia menghela napas panjang. Yang ia inginkan hanyalah secangkir kopi lagi. Mungkin lima. Dan mungkin libur sehari untuk tidak memikirkan warna hijau, baik itu heksadesimal maupun nabati.

---
**Illustration:** "A comically large pile of spinach overwhelming a modern office cubicle. A flustered woman in office attire is attempting to organize the spinach into neat stacks using a T-square ruler, muttering CSS properties like 'padding: 10px;' and 'z-index: 99;'. Her bewildered colleague peeks over the cubicle wall with a confused expression. Sticky notes with CSS code are stuck onto some spinach bunches."