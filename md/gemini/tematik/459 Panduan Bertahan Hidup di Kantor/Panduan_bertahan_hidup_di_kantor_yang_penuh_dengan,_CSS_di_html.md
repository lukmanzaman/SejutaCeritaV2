# Kode Merah Jambu di Lantai Tujuh

Jarwo Purnomo menatap formulir orientasi karyawan baru dengan tatapan yang biasanya hanya diperuntukkan bagi teka-teki silang hari Minggu yang kolomnya diisi sembarangan oleh spidol permanen. Formulir itu, tercetak di atas kertas berwarna krem pucat yang entah bagaimana terasa lengket, penuh dengan instruksi yang tampak seperti campuran antara resep kue yang terlalu ambisius dan mantra pemanggil entitas birokrasi minor.

"Pastikan margin: 15px auto; pada foto paspor Anda," bunyi salah satu poin. Poin lain menyarankan, "Untuk keluhan terkait fasilitas kantor, gunakan selector: #keluhan-pendingin-ruangan ~ .manajer-lantai > span { content: 'Dinginkan segera, Bos!'; color: #FF00FF !important; } dalam memo internal Anda."

Jarwo menghela napas, aroma samar ozon dan kertas HVS bekas tercium di udara Departemen Penyelarasan Visual dan Integritas Spasial (DPVIS). Ini baru hari pertamanya di PT Gemilang Citra Persada, sebuah perusahaan yang deskripsi pekerjaannya di iklan lowongan hanya menyebutkan "lingkungan kerja dinamis dengan fokus pada estetika korporat". Jarwo menduga itu berarti mereka punya banyak tanaman hias palsu dan mungkin sesekali mengganti warna logo di kop surat. Kenyataannya, seperti yang mulai disadarinya, jauh lebih… spesifik.

"Ada masalah, Bung?" Suara serak datang dari bilik sebelah. Pak Bronto Sastro, seorang pria paruh baya dengan kumis yang tampaknya memiliki opacity: 0.7; dan kemeja batik yang polanya sedikit bergeser setiap kali dia bergerak (background-position: scroll;), melongokkan kepalanya.

"Sedikit bingung dengan formulir ini, Pak," Jarwo mengaku, menunjuk ke bagian tentang border-radius untuk cap jempol. "Apakah saya harus membulatkan sidik jari saya?"

Pak Bronto terkekeh, suara tawanya seperti audio { playback-rate: 0.8; }. "Ah, pemula. Anggap saja itu sebagai pedoman gaya. Yang penting, jangan pernah, sekali lagi jangan pernah, menggunakan float: left; pada dokumen yang ditujukan untuk Ibu Ratmi. Beliau alergi."

"Alergi… float: left;?"

"Reaksi anafilaksis visual," Pak Bronto berbisik, matanya melirik ke arah pintu kaca buram bertuliskan "Ibu Ratmi Sulastri - Kepala DPVIS - display: block !important;". "Terakhir kali ada yang melakukannya, seluruh divisi Keuangan berubah warna jadi ungu terong selama seminggu. Butuh tiga tim debugger dari IT untuk mengembalikan color: inherit; mereka."

Jarwo memutuskan lebih baik tidak bertanya lebih lanjut. Dia kembali fokus pada formulirnya, mencoba menerapkan padding: 5px; pada tanda tangannya dengan pulpen pinjaman yang ujungnya terasa agak terlalu bold.

## Kekacauan Cascading Pertama

Minggu pertama Jarwo berlalu dalam kabut kebingungan yang bergaya. Dia belajar bahwa mesin kopi hanya akan mengeluarkan kopi jika permintaannya diformat dengan benar dalam sintaks pseudo-CSS pada layar sentuhnya (#request { coffee-type: hitam; sugar-level: 2 cubes; milk: none; priority: urgent !important; }). Dia menyaksikan rapat pagi di mana presentasi slide secara harfiah melayang keluar jendela (position: absolute; top: -1000px; transition: top 5s ease-out;) karena presenter lupa menutup tag <div> presentasinya dengan benar.

Yang paling membingungkan adalah interaksi dengan rekan-rekannya. Susi Gempita dari meja seberang, seorang wanita muda ambisius dengan kacamata yang bingkainya berubah warna sesuai mood:hover, tampaknya selalu berusaha menerapkan filter: blur(2px); pada layar monitor Jarwo setiap kali dia lengah. Pak Bronto, di sisi lain, sesekali menyelipkan catatan aneh ke mejanya, seperti "Ingat, z-index menentukan segalanya," atau "Hati-hati dengan !important yang disalahgunakan."

Suatu Selasa pagi, kekacauan sesungguhnya dimulai. Jarwo datang dan mendapati seluruh lantai tujuh tampak sedikit miring ke kiri. Bukan ilusi optik, tapi kemiringan fisik yang nyata, sekitar lima derajat. Orang-orang berjalan dengan gaya aneh, mencondongkan tubuh ke kanan untuk mengimbanginya. Cangkir kopi meluncur perlahan melintasi meja jika tidak diberi position: sticky; dengan selotip.

"Apa yang terjadi?" tanya Jarwo pada Pak Bronto, yang sedang berusaha keras menjaga tumpukan dokumennya agar tidak overflow: hidden; dari lemarinya.

"Sepertinya ada yang menerapkan global style semalam," gumam Pak Bronto, menunjuk ke papan pengumuman utama di dekat lift. Di sana, tertempel sebuah memo tulisan tangan yang ceroboh di atas kertas catatan kuning:
    
    
          body {
      transform: rotate(-5deg);
      font-family: 'Comic Sans MS', cursive !important; /* Demi semangat tim! */
      font-size: 1.2em;
      background-color: beige; /* Lebih menenangkan */
    }
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Css

IGNORE_WHEN_COPYING_END

"Comic Sans?" bisik Jarwo ngeri. "Dan rotasi?"

"Selalu ada saja user agent stylesheet yang terlalu bersemangat," desah Pak Bronto. "Masalahnya, aturan ini punya !important pada font, dan kemungkinan besar akan mengalahkan style individual kita. Lihat saja."

Benar saja, semua teks di layar komputer, dokumen cetak, bahkan label nama di pintu, kini ditampilkan dalam Comic Sans yang ceria namun sangat tidak profesional. Kemiringan kantor membuat navigasi menjadi tantangan baru. Susi Gempita tampak sangat senang, meluncur di kursinya dari satu ujung koridor ke ujung lain sambil tertawa (animation: slide-gembira 3s infinite linear;).

Keadaan memuncak ketika Ibu Ratmi tiba. Beliau berhenti di ambang pintu kantor, wajahnya memerah seperti kode hex #FF0000. Matanya menyipit saat membaca memo di papan pengumuman.

"COMIC SANS?!" suaranya menggema, cukup keras untuk membuat beberapa lampu neon berkedip (filter: brightness(1.5); transition: filter 0.1s;). "Dan siapa yang berani merotasi domain visual saya?! Ini pelanggaran W3C standard paling fundamental! Bronto! Susi! Cari tahu siapa pelakunya! Terapkan reset.css darurat sekarang juga!"

Ibu Ratmi kemudian menghabiskan satu jam berikutnya berjalan mondar-mandir, mengukur sudut kemiringan dengan busur derajat raksasa dan sesekali meneriakkan perintah seperti, "Periksa specificity memo itu! Apakah ada ID selector yang lebih kuat?" atau "Jangan-jangan ini inline style tersembunyi di tanaman ficus di lobi?!"

## Misteri Stapler Pusaka

Di tengah kekacauan, Pak Bronto menarik Jarwo ke sudut dekat pendingin air yang mengeluarkan air dengan flow-rate: intermittent;.

"Situasi ini butuh solusi non-standar," bisik Pak Bronto, matanya bergerak liar. "Aturan !important itu terlalu kuat. Kita butuh sesuatu dengan specificity yang lebih tinggi, atau… cara lain."

Dia membuka laci mejanya yang paling bawah, yang mengeluarkan suara derit seperti tag <audio> yang rusak. Dari dalamnya, di antara tumpukan klip kertas berwarna aneh dan penghapus berbentuk binatang yang sudah punah, dia mengeluarkan sebuah stapler. Bukan sembarang stapler. Benda itu terbuat dari logam kusam berwarna perunggu, berat, dan di sisinya terukir simbol-simbol aneh yang samar-samar menyerupai kurung kurawal dan titik koma.

"Ini," kata Pak Bronto dengan nada khidmat, menyerahkannya pada Jarwo. "Stapler Pusaka Keluarga Sastro. Telah diturunkan selama tiga generasi pegawai PT Gemilang Citra Persada."

Jarwo menimbang stapler itu di tangannya. Terasa solid, kuno, dan sama sekali tidak relevan dengan masalah kantor yang miring dan ber-Comic Sans. "Ini... stapler?"

"Bukan sembarang stapler," koreksi Pak Bronto. "Ini adalah deklarasi !important tertinggi. Ia tidak mengikuti aturan cascade, ia menetapkannya."

Jarwo menatap Pak Bronto, lalu ke stapler, lalu kembali ke Pak Bronto. Dia mulai curiga bahwa kopi pagi tadi mungkin memiliki efek samping hallucinate: moderate;. "Jadi… bagaimana cara kerjanya?"

"Kau harus menemukan sumber style global yang bermasalah itu," jelas Pak Bronto. "Lalu, kau gunakan stapler ini untuk menimpa aturannya. Jepretkan saja pada deklarasi yang ingin kau batalkan. Ia akan menyuntikkan override paling absolut."

"Menjepret... memo?"

"Atau apa pun yang menjadi sumbernya! Bisa jadi catatan di bawah pot bunga, grafiti di dinding toilet, atau bahkan tato temporer di lengan bagian IT!" seru Pak Bronto. "Temukan sumbernya, Jarwo! Demi keteraturan layout dan kewarasan visual kita!"

Sebelum Jarwo bisa bertanya lebih lanjut, Susi Gempita meluncur mendekat dengan kursinya, hampir menabrak mereka. "Ibu Ratmi ingin laporan audit DOM segera! Katanya ada kemungkinan rogue script menyuntikkan style secara dinamis!"

Pak Bronto mendorong Jarwo. "Pergi! Lakukan apa yang harus kau lakukan! Aku akan mencoba mengalihkan perhatian Susi dengan perdebatan tentang manfaat flexbox versus grid!"

Dengan stapler pusaka yang berat di sakunya dan perasaan absurditas yang semakin membebani (mental-load: 95%;), Jarwo memulai misinya. Dia harus menemukan sumber style global yang merusak itu dan 'menjepretnya' dengan stapler ajaib. Ini jelas tidak ada dalam deskripsi pekerjaannya.

## Investigasi Gaya Bebas

Jarwo memulai pencariannya di papan pengumuman. Memo kuning itu masih tertempel di sana, font Comic Sans-nya seolah mengejek. Dia mengeluarkan stapler perunggu. Haruskah dia menjepret memo itu? Tapi bagaimana jika ini hanya salinan, dan sumber aslinya ada di tempat lain? Pak Bronto bilang cari sumbernya.

Dia memutuskan untuk memeriksa area yang paling mungkin menjadi target vandalisme gaya: toilet. Tidak ada grafiti CSS di dinding, hanya beberapa keluhan standar tentang sabun cair yang terlalu viscous dan tisu toilet yang margin-bottom-nya selalu habis.

Selanjutnya, pantry. Dia memeriksa bagian bawah teko kopi (#coffee-pot { position: relative; }), label pada toples gula (.sugar-container::before { content: 'Manis!'; }), bahkan tanggal kedaluwarsa pada karton susu (span.expiry-date { font-weight: bold; color: red; }). Tidak ada yang tampak seperti deklarasi body global.

Dia berjalan menyusuri koridor yang miring, melewati bilik-bilik lain. Dia melihat seorang rekan kerja mencoba mengetik dengan keyboard yang tombolnya terus menerus melakukan animation: bounce;. Di sudut lain, layar monitor menampilkan pesan error: SyntaxError: Unexpected token '{' at position 1:invalid property.

Perasaan putus asa mulai merayap (morale: decreasing; transition: morale 0.5s linear;). Ini konyol. Bagaimana mungkin sebuah stapler bisa memperbaiki masalah ini? Mungkin Pak Bronto hanya mengerjainya. Mungkin seluruh kantor ini adalah semacam eksperimen sosial yang sangat aneh tentang bagaimana manusia bereaksi terhadap penerapan aturan CSS secara harfiah. Mungkin dia seharusnya menerima tawaran pekerjaan di toko roti itu saja.

Saat itulah dia melewati meja Susi Gempita. Meja Susi biasanya rapi jali, dengan setiap item ditempatkan sesuai sistem grid personalnya. Tapi hari ini, ada sesuatu yang tidak pada tempatnya. Di bawah pot kaktus kecil (.cactus { border-radius: 50%; box-shadow: 5px 5px 10px rgba(0,0,0,0.2); }), menyembul secarik kertas catatan kuning. Kertas yang sama dengan yang ada di papan pengumuman.

Jarwo mendekat perlahan. Susi sedang sibuk berdebat dengan Pak Bronto di ujung koridor tentang apakah border-collapse: collapse; lebih elegan daripada border-spacing: 0;. Ini kesempatannya.

Dengan hati-hati, dia mengangkat pot kaktus. Di bawahnya, memang ada secarik kertas kuning lagi. Tapi isinya berbeda:
    
    
          /* Rencana Cadangan Susi - Aktifkan jika presentasi membosankan */
    /* @keyframes goyang-lantai { 0% { transform: rotate(0deg); } 50% { transform: rotate(-5deg); } 100% { transform: rotate(0deg); } } */
    /* body { animation: goyang-lantai 60s infinite linear; } */ /* Dinonaktifkan sementara - terlalu kentara */
    
    /* INI DIA! Ide iseng semalam! */
    body {
      transform: rotate(-5deg);
      font-family: 'Comic Sans MS', cursive !important; /* Lucu kan?! */
      font-size: 1.2em;
      background-color: beige;
      /* TODO: Tambahkan sedikit glitter? Maybe next time. */
    }
    
    /* Note to self: Salin ke papan pengumuman biar viral! */
        

IGNORE_WHEN_COPYING_START

content_copy  download 

Use code [with caution](https://support.google.com/legal/answer/13505487).Css

IGNORE_WHEN_COPYING_END

Jadi, memo di papan pengumuman bukan sumbernya. Ini dia! Catatan pribadi Susi yang entah bagaimana teraplikasikan secara global. Mungkin karena dia menumpahkan kopi berkafein tinggi (energy-level: extreme;) ke server stylesheet utama tadi malam? Atau mungkin sistem di kantor ini memang se-sensitif itu terhadap deklarasi gaya yang ditulis di sembarang tempat.

Jarwo mengeluarkan Stapler Pusaka. Logamnya terasa dingin dan berat di tangannya. Dia ragu sejenak. Ini terasa sangat bodoh. Tapi kantornya miring, semuanya Comic Sans, dan Ibu Ratmi sebentar lagi akan mengalami meltdown: critical;. Dia tidak punya banyak pilihan.

Dia mengarahkan stapler ke baris transform: rotate(-5deg);, menarik napas dalam-dalam, dan menekan tuasnya.

KLAK!

Suara jepretan itu bergema aneh di kantor yang sunyi. Tidak ada cahaya terang, tidak ada efek suara dramatis. Hanya suara mekanis stapler biasa. Isi stapler perunggu kecil menancap tepat di atas kata rotate.

## Reset dan Realitas Baru

Selama beberapa detik, tidak terjadi apa-apa. Jarwo menatap kertas itu, lalu ke sekeliling kantor. Pak Bronto dan Susi masih berdebat. Ibu Ratmi masih mengukur sudut dengan busur derajatnya.

Lalu, perlahan tapi pasti, kantor mulai bergerak. Lantai berderit saat kembali ke posisi horizontal. Kemiringan lima derajat itu menghilang. Tulisan di layar komputer dan dokumen serentak kembali ke font standar yang membosankan (kemungkinan Arial atau Times New Roman, font-family: sans-serif; yang aman). Warna dinding kembali ke putih pudar default.

Orang-orang berhenti berjalan miring. Cangkir-cangkir berhenti meluncur. Rekan kerja yang keyboardnya memantul kini bisa mengetik dengan normal. Keheningan canggung menyelimuti lantai tujuh saat semua orang menyadari bahwa keanehan visual tiba-tiba berakhir.

Ibu Ratmi menurunkan busur derajatnya, matanya melebar. "Horisontal! Semuanya kembali align-items: baseline;! Apa yang terjadi?"

Pak Bronto menoleh, senyum tipis tersungging di bawah kumisnya yang kini tampak lebih solid (opacity: 1;). Dia melihat Jarwo yang berdiri kaku di dekat meja Susi, menyembunyikan stapler di belakang punggungnya.

Susi, menyadari perubahan itu, bergegas kembali ke mejanya. Dia melihat kertas catatan di bawah pot kaktusnya, kini dengan sebuah staples perunggu menempel di atasnya. Matanya membelalak ngeri, lalu menyipit ke arah Jarwo.

"Kau!" desisnya. "Apa yang kau lakukan pada stylesheet pribadiku?!"

Sebelum Jarwo bisa menjawab (atau pingsan karena stress-level: maximum;), Ibu Ratmi sudah berada di depannya.

"Purnomo!" katanya, nadanya campuran antara lega dan curiga. "Apakah kau yang... me-reset viewport?"

Jarwo menelan ludah. "Saya... saya hanya... menemukan sumber masalahnya, Bu. Di catatan ini." Dia menunjuk ke kertas Susi.

Ibu Ratmi mengambil kertas itu, membacanya sekilas. Wajahnya mengeras saat melihat nama Susi dan komentar "Lucu kan?!". Dia kemudian melihat staples perunggu aneh itu.

"Dan ini?" tanyanya, menunjuk staples itu.

"Itu... eh... prosedur standar debugging untuk legacy code, Bu," sahut Pak Bronto cepat, melangkah maju. "Teknik lama, sangat efektif untuk override yang bandel. Jarwo menunjukkan inisiatif yang luar biasa dalam menerapkan solusi low-level ini."

Ibu Ratmi menatap Pak Bronto, lalu Jarwo, lalu Susi yang tampak pucat. Dia menghela napas panjang. "Baiklah. Yang penting masalah selesai. Susi, ikut saya ke ruangan saya. Kita perlu membahas tentang etika penggunaan !important dan dampak global scope pada properti intelektual perusahaan."

Saat Ibu Ratmi menggiring Susi pergi, Pak Bronto menepuk bahu Jarwo. "Kerja bagus, Nak. Kau menyelamatkan kita dari migrain rendering massal."

"Jadi... stapler itu benar-benar bekerja?" bisik Jarwo, masih tak percaya.

Pak Bronto tersenyum misterius. "Anggap saja PT Gemilang Citra Persada punya engine gayanya sendiri yang unik. Dan beberapa hardware lama masih punya backdoor ke sistem." Dia mengambil kembali stapler itu. "Sekarang, kalau kau permisi, aku harus memastikan cache kantor sudah dibersihkan. Tidak ingin ada sisa-sisa Comic Sans yang lingering, kan?"

Jarwo kembali ke mejanya. Kantor terasa normal kembali, atau setidaknya, 'normal' dalam standar lantai tujuh. Dia membuka formulir orientasinya lagi. Entah bagaimana, instruksi tentang margin dan padding kini tampak sedikit kurang mengintimidasi. Mungkin dia bisa bertahan di sini. Selama dia ingat di mana Pak Bronto menyimpan stapler itu.

Namun, saat dia duduk, dia melihat secarik kertas kecil terselip di bawah keyboardnya. Tulisan tangan yang sama cerobohnya dengan memo Comic Sans tadi.

"PS: Maaf soal kemiringannya. Itu tidak sengaja. Aku hanya mencoba menambahkan sedikit perspective: 1000px; untuk efek 3D pada laporan keuangan kuartalan. Sepertinya propertinya bubbling up ke parent element... yaitu seluruh gedung. Lain kali akan kucoba di sandbox dulu. - J.P."

Jarwo membeku. J.P.? Jarwo Purnomo? Dia tidak ingat pernah menulis itu. Apakah dia yang menyebabkan kekacauan itu tanpa sadar? Atau ini... lelucon Pak Bronto yang lain? Atau mungkin... ingatannya tentang pagi itu sedikit... fuzzy? Dia menatap tangannya, lalu ke sekeliling kantor yang kini tampak datar dan membosankan. Mungkin sedikit kemiringan dan Comic Sans tidak terlalu buruk juga.

---

**Illustration:** "An absurd office scene where the entire room is physically tilted at a 5-degree angle. People are struggling to walk straight, papers slide off desks with CSS properties like position: absolute; floating nearby. In the center, a confused new employee (Jarwo) holds a ridiculously ornate, heavy bronze stapler, looking bewildered. In the background, a stern manager (Ibu Ratmi) measures the angle of a wall with a giant protractor, while another employee (Susi) gleefully slides down the tilted corridor on her office chair with animation: slide-gembira 3s infinite linear; text effect near her. The main noticeboard displays a memo written in Comic Sans font with CSS code transform: rotate(-5deg); visible. The style should be chaotic, slightly surreal, and humorous."
