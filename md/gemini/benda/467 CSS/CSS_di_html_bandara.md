# Terminal Gaya Digital

### Ketika Margin Mengamuk

Bandara Internasional Kertanegara pagi itu tampak sedikit lebih... aneh dari biasanya. Bukan sekadar aneh karena antrean panjang atau bau samar durian dari koper seseorang, tapi aneh dalam skala arsitektural. Konter check-in Maskapai Elang Perkasa, misalnya, terlihat sedikit miring ke kiri, seolah baru saja bertengkar dengan dinding dan memutuskan untuk menjaga jarak—sekitar minus dua ratus piksel, mungkin. Lampu-lampu neon di atas area pengambilan bagasi berkedip dengan pola yang lebih cocok untuk diskotek tahun 80-an daripada fasilitas transportasi publik. Dan yang paling mengganggu, papan pengumuman keberangkatan raksasa kini menampilkan semua teksnya dalam warna magenta menyala yang agresif.

Pak Budi Santoso, Manajer Operasional Bandara yang rambutnya sudah mulai menipis bahkan sebelum insiden ini, mondar-mandir di depan papan magenta itu. Wajahnya menunjukkan campuran kepanikan dan ketidakpercayaan total, seolah baru saja diberitahu bahwa landasan pacu utama telah memutuskan untuk berganti profesi menjadi kolam renang.

"Ini tidak mungkin!" gumamnya, mengusap keningnya yang berkeringat. "Semalam baik-baik saja. Pagi ini... magenta? Kenapa magenta? Apa kita kehabisan warna lain?"

Seorang staf mendekat dengan hati-hati. "Pak, laporan dari Gate 7. Ruang tunggunya... kursinya jadi empuk sekali. Seperti sofa busa raksasa. Beberapa penumpang mengeluh sulit berdiri."

"Empuk?" Pak Budi menatapnya nanar. "Seberapa empuk?"

"Menurut laporan, *padding*-nya berlebihan, Pak."

Pak Budi mengerjap. "Padding? Apa itu semacam isian baru? Kita tidak memesan isian baru!"

Telepon genggamnya berdering nyaring, menampilkan ID "DIVISI IT - RUANG SERVER B". Dengan enggan, Pak Budi menjawab. "Halo? Ada apa lagi? Apa toilet sekarang memutuskan untuk menerapkan *border-radius*?"

Suara di seberang terdengar gugup. "Pak Budi, ini Agus dari tim web internal. Saya... eh... saya rasa saya tahu apa yang terjadi."

### Pemanggilan Seorang Penata Letak

Agus tiba sepuluh menit kemudian, seorang pemuda kurus berkacamata tebal yang membawa laptop seolah itu adalah perisai melawan dunia yang kejam dan tidak terstruktur. Dia tampak lebih terbiasa menghadapi kode yang error daripada manajer bandara yang panik.

"Jadi, Agus," Pak Budi memulai, mencoba terdengar tenang meski nadinya berdenyut kencang di pelipis. "Jelaskan padaku. Pelan-pelan. Seolah aku ini orang yang tidak tahu bedanya *Cascading Style Sheet* dengan seprai kasur."

Agus menelan ludah. "Baik, Pak. Jadi... semalam saya melakukan pembaruan minor pada sistem internal 'Panel Kontrol Suasana Bandara'. Hanya perbaikan kecil pada tampilan antarmuka."

"Panel Kontrol Suasana Bandara?" Pak Budi menyipitkan mata. "Saya tidak pernah dengar panel itu."

"Yah, itu sistem warisan, Pak. Dibuat tahun 98 oleh Pak Joko, katanya. Tidak ada yang berani menyentuhnya. Dokumentasinya hanya bilang 'Untuk mengatur estetika terminal'. Saya pikir itu hanya untuk wallpaper di monitor staf atau semacamnya. Jadi saya perbarui file CSS-nya agar lebih modern."

"CSS..." Pak Budi mengulang kata itu seolah sedang mencoba mantra asing. "Lalu apa hubungannya dengan konter check-in yang menempel ke dinding dan kursi yang... *berpadding*?"

Agus membuka laptopnya. "Saya khawatir... file `style_nyata.css` itu... entah bagaimana... terhubung langsung ke... yah... ke bandara fisiknya, Pak."

Hening sejenak. Hanya suara dengungan aneh dari vending machine yang tiba-tiba memutuskan untuk menerapkan `opacity: 0.5;` pada dirinya sendiri.

"Maksudmu," kata Pak Budi pelan, "kode untuk mengatur *tampilan* website... mengatur *kenyataan* di sini?"

"Secara teknis, ya, Pak," jawab Agus, sama terkejutnya. "Sepertinya Pak Joko adalah seorang visioner... atau orang iseng yang sangat berbahaya."

### Debugging Dunia Nyata

Mereka berdua kini berdiri di depan papan pengumuman magenta. Agus mengetik cepat di laptopnya.

"Oke, saya lihat di sini," gumam Agus. "`#departure-board { color: #FF00FF !important; }`. Ini dia biang keroknya. Kenapa juga pakai `!important` segala?" Dia menghapus baris kode itu dan menekan simpan.

Seketika, papan pengumuman raksasa itu berkedip sekali, lalu warnanya kembali normal menjadi putih bersih yang menenangkan. Pak Budi terkesiap.

"Anda... Anda memperbaikinya?"

"Baru warnanya, Pak. Sekarang mari kita lihat konter check-in itu." Agus mencari lagi. "Aha! `.check-in-counter.elang-perkasa { margin-left: -200px; transition: margin 0.5s ease-in-out; }`. Pantas saja gesernya pelan-pelan." Dia mengubah `-200px` menjadi `0px`.

Dengan suara gesekan pelan, konter check-in Elang Perkasa meluncur kembali ke posisi semula, berhenti tepat sejajar dengan konter lainnya. Beberapa petugas di belakangnya berpegangan erat, tampak mual.

"Luar biasa," bisik Pak Budi. "Bagaimana dengan kursi empuk di Gate 7?"

"`#gate7-seating .chair { padding: 50px; border-radius: 15px; }`," baca Agus. "Padding 50 piksel! Gila. Dan ada *border-radius* juga? Pantas ujungnya agak melengkung." Dia menormalkan nilai-nilainya. Dari kejauhan, terdengar suara 'kempes' yang samar diikuti sorakan lega.

Namun, masalah baru muncul. Pengumuman dari pengeras suara tiba-tiba berubah. Suara wanita yang biasanya tenang dan profesional kini terdengar seperti karakter kartun yang terlalu bersemangat menghirup helium.

"Perhatian-perhatian! Kepada penumpang pesawat Angsa Terbang nomor AT-707 tujuan Surabaya, diharap segera naik ke pesawat melalui Gerbang... *TIGA BELAS YEAYYY!* Jangan lupa bawa senyum terbaikmu!"

Pak Budi memijat pelipisnya lagi. "Apa lagi ini, Agus?"

Agus memeriksa kodenya dengan panik. "Astaga! `body { font-family: 'Comic Sans MS', cursive, sans-serif; font-weight: bold; }` Saya pasti tidak sengaja memasukkan ini ke *body*. Ini mempengaruhi *semua* teks, termasuk output suara sintesis!"

### Warisan Eksentrik Pak Joko

Saat Agus berusaha memperbaiki font sistem suara bandara, matanya menangkap sebuah komentar aneh di bagian paling atas file HTML induk yang memuat CSS tersebut. Sebuah file bernama `struktur_fisik_terminal.html`.

`<!-- TODO: Hapus binding fisik eksperimental ini kalau sudah tidak dipakai lagi. Atau kalau mulai aneh. Serius. - P. Joko '98 -->`
Di bawahnya ada baris kode yang tampak tidak masuk akal:
`<link rel="stylesheet" href="styles/style_nyata.css" media="physical">`

"`media="physical"`?" Agus bergumam. "Ini atribut apa? Tidak standar sama sekali!"

Pak Budi mendekat. "Apa itu?"

"Ini, Pak. Pak Joko sepertinya membuat atribut HTML sendiri untuk menghubungkan CSS ini ke... yah... ke dunia fisik. Entah bagaimana caranya." Agus menggelengkan kepala. "Orang ini jenius gila."

Dengan hati-hati, Agus mengomentari seluruh baris `<link>` tersebut, secara efektif memutus hubungan antara `style_nyata.css` dan realitas Bandara Kertanegara.

Seketika, bandara terasa 'normal' kembali. Suara pengumuman kembali monoton, kursi-kursi kembali keras sebagaimana mestinya, warna-warna kembali membosankan, dan konter check-in berdiri tegak lurus tanpa niat buruk terhadap dinding.

Pak Budi menghela napas lega yang terdengar seperti ban truk kempes. "Sudah... selesai?"

"Seharusnya begitu, Pak," kata Agus, menyeka keringat di dahinya. "Kecuali kalau Pak Joko menyembunyikan file JavaScript aneh di tempat lain."

Mereka berdua memandang berkeliling ke bandara yang kini tampak normal membosankan. Namun, di sudut dekat toilet pria, sebuah tempat sampah logam kini berbentuk bulat sempurna, seperti bola disko perak.

Agus mengintip laptopnya lagi. "Ah, ya. Sepertinya properti `border-radius: 50%;` untuk `.trash-can-corner` masih aktif di cache entah bagaimana."

Pak Budi menatap tempat sampah bulat itu. "Biarkan saja," katanya lelah. "Anggap saja itu... seni instalasi. Pengingat bahwa kita pernah hampir di-styling sampai punah."

---
**Illustration:** "A chaotic airport terminal scene where check-in counters are slanted halfway into the wall, giant departure boards glow in bright magenta text, waiting chairs are puffed up like marshmallows, and a lone, perfectly spherical metal trash can sits conspicuously in a corner. A flustered airport manager looks horrified while a young coder types frantically on a laptop nearby. Style: humorous cartoon."