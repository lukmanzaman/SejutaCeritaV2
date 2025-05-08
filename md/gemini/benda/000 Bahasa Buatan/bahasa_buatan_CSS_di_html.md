# Manual Gaya Struktur Kalimat

## Perkumpulan yang Terlalu Spesifik

Perkumpulan Linguistik Internasional Peminat Struktur Kalimat Absolut (PLIPSKA) adalah jenis organisasi yang namanya saja sudah cukup membuat orang normal mengernyitkan dahi dan buru-buru mencari alasan untuk berada di tempat lain. Anggotanya adalah kumpulan akademisi serius yang menganggap koma yang salah tempat sebagai kejahatan terhadap kemanusiaan dan memandang ambiguitas kalimat sebagai bentuk kekacauan kosmik. Tujuan utama mereka, yang telah dikejar selama tiga dekade dengan semangat yang hanya bisa ditandingi oleh jamur yang tumbuh di dinding lembap, adalah menciptakan Bahasa Buatan Paling Sempurna: Logika Murni™.

Ketua PLIPSKA saat ini adalah Profesor Alistair Crumblebottom, seorang pria yang dasi kupunya selalu miring tiga derajat ke kiri dan yang percaya bahwa satu-satunya cara berkomunikasi yang benar adalah melalui catatan kaki yang sangat panjang. Selama bertahun-tahun, proyek Logika Murni™ mandek pada tahap perdebatan sengit mengenai apakah kata ganti orang ketiga jamak harus memiliki infleksi untuk menunjukkan tingkat kepastian subjek terhadap objek, atau apakah itu hanya akan membuat percakapan tentang cuaca menjadi tidak praktis.

Masuklah Budi Santoso. Budi bukanlah seorang linguis. Budi adalah seorang programmer. Ia bergabung dengan PLIPSKA bukan karena ketertarikan mendalam pada struktur kalimat, melainkan karena ia salah membaca brosur dan mengira itu adalah klub pemrograman logika. Ketika ia menyadari kesalahannya, sudah terlambat; Profesor Crumblebottom sudah terlanjur terkesan dengan kemampuan Budi menjelaskan konsep *looping* menggunakan analogi pembuatan roti lapis yang berulang-ulang (meskipun analogi itu sebenarnya lebih membingungkan daripada membantu).

Pada suatu rapat bulanan yang sangat membosankan, di mana perdebatan tentang penempatan adverbia frekuensi telah mencapai jam keempatnya, Budi, yang separuh tertidur sambil memikirkan struktur *database* yang elegan, tiba-tiba mendapat ilham. "Profesor," katanya, memecah keheningan yang hanya diselingi oleh suara seruputan teh kamomil, "Bagaimana jika kita mendefinisikan aturan tata bahasa Logika Murni™ menggunakan... CSS?"

Ruangan itu hening seketika. Profesor Crumblebottom menatap Budi seolah ia baru saja mengusulkan agar kamus diterbitkan dalam bentuk komik strip. "CSS? Bukankah itu... sesuatu yang berhubungan dengan warna dan... *font* di internet?"

"Tepat!" seru Budi, antusiasmenya kini membara. "Cascading Style Sheets! Kita bisa mendefinisikan setiap elemen kalimat – subjek, predikat, objek – sebagai *class* atau *ID*. Aturan tata bahasanya adalah *properties*. Misalnya, kata sifat harus selalu memiliki `margin-left: 5px;` dari kata benda yang diterangkannya! Kesalahan gramatikal? Cukup tambahkan `border: 1px solid red !important;` pada elemen yang salah!"

Profesor Crumblebottom tidak mengerti sepatah kata pun, tapi kata `!important` terdengar sangat tegas dan absolut, persis seperti yang ia inginkan dari Logika Murni™. "Menarik," gumamnya, mengelus dagunya. "Sebuah... pendekatan digital untuk presisi linguistik. Lanjutkan, Tuan Santoso."

## Implementasi Gaya dan Kekacauan Sintaksis

Budi, diberi lampu hijau (atau, dalam terminologi CSS, `background-color: #00FF00;`), mulai bekerja dengan semangat membara. Ia membuat sebuah file bernama `logika_murni_style.css` yang dengan cepat membengkak menjadi dokumen raksasa berisi ribuan baris aturan aneh. Contohnya:

```css
.subjek[persona="tunggal"] {
  font-weight: bold;
  order: 1; /* Harus muncul pertama */
}

.predikat.kata-kerja-transitif::after {
  content: " "; /* Membutuhkan spasi setelahnya */
  display: inline-block;
  width: 10px; /* Spasi wajib sebelum objek */
}

.kalimat-tanya {
  text-decoration: underline wavy blue;
  padding-bottom: 15px; /* Jeda wajib sebelum kalimat berikutnya */
}

.ungkapan-keraguan {
  opacity: 0.7;
  font-style: italic;
  color: grey;
}

.pernyataan-mutlak[kepastian="tinggi"] {
  text-transform: uppercase;
  letter-spacing: 2px;
  border: 3px dashed gold !important; /* Ini SANGAT pasti */
}
```

Para anggota PLIPSKA, yang sama sekali buta teknologi tetapi sangat patuh pada otoritas Profesor Crumblebottom, mulai mencoba mempelajari Logika Murni™ versi CSS ini. Hasilnya adalah bencana komunikatif yang spektakuler.

Agnes Periwinkle, pustakawan pendiam yang biasanya hanya berbicara jika ditanya, mulai menyisipkan jeda-jeda aneh di tengah kalimatnya (`display: inline-block; width: 10px;`). Ketika mengungkapkan keraguan, suaranya menjadi lirih dan sedikit bergema (`opacity: 0.7;`).

Dr. Reginald Piffle, seorang ahli fonetik, bersikeras mengucapkan setiap pernyataan mutlak dengan suara lantang dan berjarak (`text-transform: uppercase; letter-spacing: 2px;`), sering kali menambahkan kata "penting sekali" di akhir kalimat (`!important`), yang membuat percakapan tentang menu makan siang terdengar seperti deklarasi perang.

Profesor Crumblebottom sendiri, dalam upayanya menguasai bahasa ciptaannya, mulai berbicara dengan struktur kalimat yang kaku (`order: 1;`) dan sering kali tanpa sengaja menggarisbawahi kata-katanya sendiri di udara saat bertanya (`text-decoration: underline wavy blue;`).

Kekacauan memuncak saat presentasi publik Logika Murni™ di Konferensi Linguistik Tahunan. Budi memproyeksikan `logika_murni_style.css` ke layar besar, sementara para anggota PLIPSKA mencoba mendemonstrasikan percakapan menggunakan aturan baru itu.

"SUBJEK-SAYA," mulai Profesor Crumblebottom dengan gaya `font-weight: bold;`, "KATA-KERJA-YAKIN BAHWA INI ADALAH LANGKAH REVOLUSIONER (PENTING SEKALI)!" (`.pernyataan-mutlak[kepastian="tinggi"]`)

Dr. Piffle mencoba menimpali, "Objek-pendapat-anda... (jeda 10px)... *mungkin... valid*, (`.ungkapan-keraguan`) tapi saya menemukan... (jeda 10px)... sebuah potensi `konflik-padding` antara klausa dependen dan induk kalimat..."

Percakapan itu dengan cepat merosot menjadi argumen sengit tentang siapa yang menerapkan `margin` yang benar dan apakah penggunaan `float: left;` pada anak kalimat diperbolehkan dalam konteks pertanyaan retoris. Penonton, yang sebagian besar adalah linguis tradisional, menatap dengan horor dan kebingungan, seolah menyaksikan perdebatan sengit antara kalkulator dan mesin tik.

## Kebenaran yang Tersembunyi di Balik Serbet

Di tengah kekacauan, Agnes Periwinkle, yang selama ini diam-diam mencatat keanehan yang terjadi, menyadari sesuatu. Ia ingat pernah melihat Profesor Crumblebottom mencoret-coret di serbet teh beberapa bulan lalu saat Budi pertama kali mengusulkan ide CSS-nya. Dengan firasat, Agnes menyelinap ke kantor Profesor dan menemukan serbet itu terselip di antara tumpukan makalah tentang semantik kata "hampir".

Di serbet itu, tertulis dengan tinta yang sedikit luntur oleh teh kamomil, adalah aturan fundamental Logika Murni™ yang menjadi dasar seluruh proyek:

*"Semua pernyataan harus memiliki tingkat kejelasan absolut. Referensi silang antar elemen kalimat diatur oleh kedekatan visual imajiner, mirip cara menata perabot di ruang tamu yang sempit. Prioritas ditentukan oleh... uh... perasaan? (PENTING SEKALI? Mungkin tidak)."*

Agnes terkesiap. Aturan dasarnya sendiri sudah merupakan omong kosong puitis yang ambigu! Budi, dalam logikanya yang kaku sebagai programmer, telah mencoba menerjemahkan "kedekatan visual imajiner" dan "perasaan" ini ke dalam properti CSS seperti `margin`, `padding`, dan `order`, yang tentu saja mustahil. CSS bukanlah penyebab utama kekacauan; itu hanyalah alat yang secara efisien memperkuat keabsurdan aturan asli yang ditulis Profesor dalam keadaan setengah sadar akibat teh.

Agnes kembali ke ruang konferensi yang masih riuh. Ia mendekati Budi, yang sedang panik mencoba men-debug argumen CSS verbal antara dua profesor. "Budi," bisik Agnes, menunjukkan serbet itu.

Mata Budi melebar saat membaca tulisan di serbet. Ia membandingkannya dengan baris-baris kode di layarnya. Sebuah ekspresi pemahaman yang mengerikan muncul di wajahnya. Ia tidak salah mengimplementasikan CSS; ia telah dengan *sempurna* mengimplementasikan sebuah aturan yang dari awal memang dirancang untuk gagal dengan cara yang paling membingungkan.

Dengan tangan gemetar, Budi mengetikkan perintah terakhir di laptopnya: `rm logika_murni_style.css`.

Perlahan, seolah-olah mantra aneh telah dicabut, para anggota PLIPSKA berhenti berdebat tentang `z-index` kata keterangan. Keheningan canggung menyelimuti ruangan. Profesor Crumblebottom berdeham. "Baiklah," katanya, dasi kupunya kini miring empat derajat. "Mungkin... Logika Murni™ sedikit terlalu... avant-garde untuk saat ini. Mari kita kembali membahas penempatan adverbia frekuensi."

Tidak ada yang pernah membicarakan Logika Murni™ versi CSS lagi, meskipun selama berbulan-bulan setelahnya, beberapa anggota PLIPSKA masih secara refleks menyisipkan jeda aneh atau berbicara dengan huruf kapital saat merasa sangat yakin akan sesuatu. Agnes menyimpan serbet itu di lacinya, sebagai pengingat bahwa terkadang, masalah terbesar bukanlah teknologi yang rumit, melainkan ide buruk yang ditulis di atas serbet teh.

---
**Illustration:** "A chaotic academic conference room. On stage, a confused programmer (Budi) stares at a giant screen displaying CSS code, while elderly academics in tweed jackets argue vehemently, gesturing wildly and making strange pauses in their speech. One professor (Crumblebottom) is dramatically underlining the air with his finger. Another (Piffle) is shouting with exaggerated letter spacing. A quiet librarian (Agnes) stands aside, holding up a tea-stained napkin with scribbled notes, looking knowingly at the viewer. The overall style should be whimsical and slightly surreal, capturing the absurdity of applying CSS logic to human language."