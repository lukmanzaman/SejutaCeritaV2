# Elemen Visual Stasiun Yang Tak Terduga

## Kedatangan Seorang Ahli Perataan

Barnaby Clutterbuck bukanlah tipe orang yang mudah terkesan oleh arsitektur megah, terutama jika arsitektur tersebut menunjukkan ketidakkonsistenan visual yang mengerikan. Dan Stasiun Kereta Api Pusat Kota Tua, dengan segala kemegahan gaya neo-gotik-barok-art-deco-entah-apa-lagi-yang-dipaksakan, adalah sebuah mimpi buruk tipografi dan tata letak baginya. Sebagai seorang desainer web freelance yang menganggap `padding` yang tidak rata sebagai kejahatan terhadap kemanusiaan, memasuki lobi utama stasiun ini terasa seperti diserang secara pribadi oleh sejuta pelanggaran pedoman gaya.

"Lihat itu," gumam Barnaby pada dirinya sendiri, karena tidak ada orang lain yang cukup peduli untuk mendengarkan, menunjuk ke papan pengumuman jadwal kereta. "Jenis hurufnya... ada Times New Roman, Arial, Comic Sans – ya Tuhan, Comic Sans! – dan sesuatu yang tampak seperti Wingdings berukuran 8pt. `font-family: chaos !important;` atau bagaimana?"

Dinding di sebelah kanannya berwarna krem pucat yang menenangkan, tetapi dinding di sebelah kirinya tiba-tiba berkedip menjadi hijau neon selama sepersekian detik sebelum kembali normal. "Animasi `transition` yang gagal?" pikirnya, sambil merapikan kerah kemejanya yang sudah rapi sempurna. Pintu masuk utama, sebuah gerbang kayu ek raksasa yang mengesankan, tampak sedikit miring ke kiri, seolah-olah seseorang mencoba menerapkan `transform: rotate(-2deg);` tapi lupa menambahkan `transform-origin: center center;`.

Para komuter lain berlalu lalang tanpa mengindahkan anomali visual ini. Mereka tampak sudah terbiasa, mungkin menganggapnya sebagai bagian dari pesona unik stasiun, seperti bau samar kubis rebus yang selalu tercium di dekat peron 3 atau mesin penjual otomatis yang hanya mengeluarkan permen karet rasa brokoli. Tapi bagi Barnaby, ini adalah neraka visual.

## Perburuan Loket Tiket Yang Bergerak

Tujuan Barnaby hari ini sederhana: membeli tiket kereta ke Lower Fiddling, sebuah desa yang konon memiliki tingkat kerapian visual tertinggi per kapita di seluruh negeri. Namun, menemukan loket tiket terbukti menjadi tantangan tersendiri. Sebuah papan tanda besar bertuliskan "LOKET TIKET" dengan panah menunjuk ke sebuah sudut. Tapi ketika Barnaby berjalan ke sana, sudut itu kosong, hanya ada bekas debu berbentuk persegi panjang di lantai.

"Permisi," Barnaby bertanya pada seorang petugas berseragam yang sedang sibuk memoles pegangan pintu yang sudah berkilau. "Di mana loket tiketnya?"

Petugas itu menunjuk ke arah yang berlawanan. "Baru saja pindah, Pak. Properti `float: right;` -nya aktif lagi, kurasa."

Barnaby mengerjap. "Maaf, properti apanya?"

"Ah, abaikan saja," kata petugas itu riang. "Coba ikuti saja keramaian, biasanya loketnya berhenti bergerak kalau antreannya cukup panjang. Semacam `overflow: hidden;` mungkin?"

Dengan enggan, Barnaby mengikuti kerumunan orang menuju sebuah area di mana, memang benar, sebuah loket tiket kayu berornamen kini berdiri kokoh. Di belakang loket, seorang wanita paruh baya dengan rambut disanggul ketat dan kacamata berbingkai tebal tampak sedang mengetik sesuatu dengan kecepatan panik di sebuah terminal komputer berwarna krem yang mengeluarkan suara 'klik-klak-dung' yang memekakkan telinga. Ini pasti Agnes Periwinkle, Kepala Stasiun yang legendaris karena ketenangannya di tengah kekacauan operasional.

Tepat saat Agnes menekan tombol 'Enter' dengan bunyi 'DUNG' yang sangat keras, bangku-bangku kayu di ruang tunggu terdekat serentak melompat sekitar lima sentimeter ke udara sebelum jatuh kembali dengan bunyi gedebuk. Beberapa komuter yang sedang duduk hanya menghela napas pasrah.

"Maaf, sedang mencoba `vertical-align: middle;` untuk kenyamanan," seru Agnes dari balik loket, tanpa mengalihkan pandangan dari layar hijaunya yang berkedip-kedip.

Barnaby merasakan migrain mulai merayap di pelipisnya. Ini bukan sekadar manajemen yang buruk. Ini adalah sesuatu yang... terstruktur. Sesuatu yang disengaja, meskipun hasilnya kacau balau. Perhatiannya kemudian tertuju pada sebuah buku tebal bersampul kulit imitasi yang tergeletak di bawah salah satu bangku yang baru saja melompat. Judulnya dicetak dengan huruf emas yang sedikit pudar: "Panduan Penataan Gaya Stasiun V.0.9beta (Jangan Diedit!)".

## Ketika Kode Menguasai Batu Bata

Rasa penasarannya mengalahkan keinginannya untuk segera melarikan diri dari tempat terkutuk ini. Barnaby memungut buku itu dan membukanya secara acak. Matanya terbelalak. Halaman-halaman itu dipenuhi dengan baris-baris kode yang sangat dikenalnya, namun dengan komentar yang sangat aneh.

```css
/* Pintu Masuk Utama */
#PintuUtama {
  width: 500px;
  height: 800px; /* Ukuran standar, jangan diubah! */
  position: relative;
  left: 0; /* Harusnya tetap di kiri! */
  /* Coba: left: random(10px, -10px); untuk efek 'hidup' - TIDAK DIANJURKAN */
  transition: background-color 2s linear; /* Biar bisa ganti warna kalau mood jelek */
}

/* Warna Dinding Koridor Utama */
.DindingKoridor {
  background-color: #F5F5DC; /* Krem standar */
}

.DindingKoridor:hover {
  /* Fitur eksperimental: berubah warna kalau ada hantu lewat */
  background-color: #90EE90; /* Hijau muda menakutkan */
  /* Catatan: Hantu belum terimplementasi */
}

/* Bangku Ruang Tunggu */
.BangkuTunggu {
  margin-bottom: 20px; /* Jarak antar bangku */
  padding: 15px;
  border: 1px solid #8B4513; /* Coklat kayu */
}

.BangkuTunggu.prioritasTinggi:active {
  /* Kalau diduduki pejabat penting, agak melayang sedikit biar nyaman */
  transform: translateY(-10px);
  box-shadow: 0 10px 20px rgba(0,0,0,0.2); /* Efek bayangan dramatis */
  /* BUG: Kadang semua bangku ikut melayang. Sedang diperbaiki (mungkin). */
}
```

Barnaby merasa lututnya lemas. Stasiun ini... dijalankan oleh CSS? Cascade Style Sheets? Sebuah bahasa untuk menata tampilan halaman web, kini diterapkan secara harfiah pada batu bata, kayu, dan jadwal kereta api? Arsitek asli stasiun ini pastilah seorang jenius gila atau programmer web frustrasi yang diberi terlalu banyak kebebasan kreatif.

Dia buru-buru mencari Agnes. Kepala Stasiun itu kini sedang mencoba memperbaiki jam dinding besar yang jarumnya berputar mundur dengan kecepatan tinggi.

"Nyonya Periwinkle!" seru Barnaby, mengacungkan buku manual itu. "Anda tahu tentang ini? Tentang CSS yang mengendalikan... semuanya?"

Agnes menghela napas panjang, menghentikan usahanya pada jam (yang kini jarumnya copot dan jatuh). "Ah, warisan kakek buyut saya. Beliau adalah visioner, katanya. Ingin stasiun yang 'dinamis' dan 'responsif'. Yang dia dapatkan adalah mimpi buruk pemeliharaan. Saya satu-satunya yang tersisa yang mengerti sedikit kodenya. Hari ini saya hanya mencoba menerapkan *dark mode* untuk menghemat listrik, tapi sepertinya saya salah ketik properti `color` jadi `collision`."

Itu menjelaskan mengapa pilar marmer di dekatnya tiba-tiba menabrak tempat sampah, pikir Barnaby getir.

## Krisis Peron Yang Menghilang

Tiba-tiba, pengumuman bergema di seluruh stasiun, meskipun suaranya terdistorsi seperti rekaman yang diputar terlalu cepat: "KERETA EKSPRES TUJUAN LOWER FIDDLING AKAN SEGERA BERANGKAT DARI PERON 7... ATAU MUNGKIN PERON YANG LAIN... SILAKAN PERIKSA KEMBALI... JIKA ANDA BISA MENEMUKANNYA."

Sekelompok komuter berlari menuju arah Peron 7, hanya untuk berhenti mendadak dengan ekspresi bingung. Di tempat Peron 7 seharusnya berada, kini hanya ada dinding bata kosong yang tampak solid.

"Oh tidak," bisik Agnes. "Saya pasti tidak sengaja menambahkan `#Peron7 { display: none; }` saat mencoba menyembunyikan iklan pop-up digital yang mengganggu itu."

Kepala Stasiun yang panik adalah pemandangan yang tidak meyakinkan. Para komuter mulai bergumam cemas. Kereta akan segera berangkat, dan peronnya lenyap dari eksistensi visual.

Barnaby, didorong oleh campuran kengerian dan adrenalin seorang *debugger* yang menemukan bug kritis lima menit sebelum *deadline*, merebut keyboard terminal dari tangan Agnes. "Minggir! Saya tahu apa yang harus dilakukan!"

Jarinya menari di atas tombol-tombol yang lengket. Dia harus meng-override style `display: none;` itu. Dia mengetik dengan cepat: `#Peron7 { display: block }`. Tapi sebelum dia bisa menambahkan modifier terpenting...

Layar berkedip liar. Warna-warni pelangi menari-nari. Keyboard di tangannya terasa menjadi transparan dan licin. Sistem stasiun tampaknya melawan balik.

"Cepat!" teriak Agnes. "Tambahkan `!important`! Itu satu-satunya cara mengalahkan spesifisitas kakek buyut!"

Dengan usaha terakhir, mengabaikan keyboard yang kini terasa seperti jeli, Barnaby berhasil mengetikkan tujuh karakter keramat itu: `!important`. Dia menekan 'Enter' dengan bunyi 'DUNG' yang memuaskan.

## Resolusi Yang Hampir Rapi

Seketika, layar kembali normal. Dan di ujung koridor, dengan bunyi 'POP' yang lembut, Peron 7 muncul kembali, lengkap dengan kereta ekspres yang siap berangkat. Para komuter bersorak dan berhamburan masuk.

Agnes menatap Barnaby, matanya berkaca-kaca di balik kacamatanya. "Anda... Anda menyelamatkan jadwal keberangkatan! Anda mengerti bahasanya!" Dia meraih tangan Barnaby. "Mau bekerja di sini? Sebagai Konsultan Penataan Gaya Visual dan Debugging Darurat? Gajinya... yah, kita bisa diskusikan properti `salary`-nya."

Barnaby menarik tangannya perlahan. "Terima kasih atas tawarannya, Nyonya Periwinkle. Tapi saya rasa tingkat `stress-level` saya sudah mencapai `9999 !important;`. Saya pikir saya akan naik bus saja."

Dia berjalan keluar dari stasiun, melewati pintu utama yang kini tampak miring ke kanan (`transform: rotate(3deg);` mungkin?). Di luar, halte bus berdiri dengan gagah, meskipun tiangnya terlihat sedikit melengkung ke dalam, seolah-olah seseorang baru saja menerapkan `border-radius: 15px;` padanya. Barnaby menghela napas. Mungkin memang seluruh kota ini butuh di-debug. Dan dia pasti tidak akan melakukannya.

---
**Illustration:** "A frantic man in a neat shirt (Barnaby) typing furiously on an old, clunky beige computer terminal inside a chaotic train station. The station's architecture is a bizarre mix of styles, with signs showing mixed fonts (including Comic Sans), walls flickering weird colors, and a nearby bench slightly floating. The station master (Agnes), an older woman with severe glasses, looks on with a mix of panic and awe. In the background, a train platform has just reappeared with a soft 'POP' effect, and commuters are scrambling aboard. The overall style is whimsical and absurd."