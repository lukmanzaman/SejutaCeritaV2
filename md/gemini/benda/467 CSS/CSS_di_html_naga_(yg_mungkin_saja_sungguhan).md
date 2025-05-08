# Algoritma Hewan Bersisik Purba

## Entitas Gaya yang Merepotkan

Barnaby Buttercup, seorang pria yang namanya terdengar jauh lebih ceria daripada penampilannya yang cenderung kusut dan ekspresinya yang permanen seperti baru saja menelan lemon utuh, sedang berhadapan dengan masalah. Bukan masalah biasa seperti kehabisan kopi atau printer kantor yang lagi-lagi memutuskan untuk berkomunikasi hanya dalam bahasa sandi titik-titik tinta. Tidak, masalah Barnaby jauh lebih... berlapis. Tepatnya, masalahnya ada di *Cascading Style Sheets* alias CSS, lapisan penentu gaya yang membuat website perusahaan tempatnya bekerja, "Solusi Sinkronisasi Sempurna" (nama yang ironisnya tidak pernah tercermin dalam operasional sehari-hari), tidak tampak seperti halaman Geocities dari tahun 1998.

Masalah spesifiknya terletak pada *footer* situs. Seharusnya hanya menampilkan hak cipta, tautan privasi, dan logo perusahaan dalam skala abu-abu yang membosankan. Namun, entah bagaimana, setiap kali halaman dimuat ulang setelah pukul 3 sore Waktu Indonesia Bagian Server, area *footer* tersebut mulai menampilkan anomali visual yang aneh. Dimulai dengan distorsi panas tipis, seperti udara di atas aspal di hari yang terik, lalu berkembang menjadi semburat warna merah jingga samar yang berdenyut pelan. Yang paling mengganggu, terkadang disertai bau belerang halus yang membuat Barnaby curiga kalau bagian IT diam-diam memelihara gunung berapi mini di ruang server sebagai penghangat ruangan.

"Mungkin hanya *cache* perambanmu, Barn," kata Brenda dari Akunting, sambil lalu, lebih tertarik pada teka-teki silang di koran paginya daripada krisis digital Barnaby.

"Atau mungkin kabel bawah tanah ada yang korslet," tambah Pak Haryono dari Logistik, yang teorinya tentang penyebab segala masalah selalu melibatkan kabel bawah tanah.

Barnaby menghela napas. Penjelasan mereka terasa hambar, seperti mencoba menjelaskan supernova dengan teori roti panggang gosong. Gangguan ini terasa... *disengaja*. Seolah-olah *footer* itu sendiri memiliki opini tentang estetika dan mengungkapkannya dengan cara paling pasif-agresif yang melibatkan fenomena termal dan aroma neraka.

## Eskalasi Kode dan Aroma Belerang

Hari berikutnya, masalah *footer* memburuk. Distorsi panas kini lebih jelas, dan semburat merah jingga berdenyut dengan intensitas yang membuat monitor Barnaby terasa hangat disentuh. Bau belerang juga semakin kuat, sampai-sampai beberapa kolega mulai melirik curiga ke arah sepatu Barnaby. Yang paling baru adalah suara gemuruh rendah yang samar, seperti truk sampah raksasa sedang parkir paralel di dimensi sebelah.

"Barnaby," panggil suara monoton dari belakangnya. Itu Bu Retno, Manajer Sumber Daya Manusia dan Kepatuhan Antar-Spesies (jabatan yang terdengar mengada-ada sampai Anda benar-benar membutuhkannya). "Ada keluhan mengenai 'anomali atmosferik tak spesifik' yang berasal dari kubikel Anda. Apakah Anda sudah mengisi Formulir 7B-Omega?"

Barnaby hanya bisa melongo. "Formulir... untuk *footer* website yang aneh?"

"Prosedur adalah prosedur, Barnaby," kata Bu Retno, menyerahkan setumpuk kertas yang tampak lebih tebal dari kamus Oxford. "Isi rangkap tiga. Bagian D perhatikan baik-baik, terutama sub-bagian tentang 'manifestasi entitas non-korporeal atau semi-korporeal akibat loop kode tak terbatas'."

Sambil bergumam tentang birokrasi yang bahkan siap menghadapi invasi alien dengan formulir yang tepat, Barnaby kembali menatap kodenya. Ia mulai menggali lebih dalam, menelusuri lapisan demi lapisan CSS yang ditulis oleh pendahulunya, seorang programmer eksentrik bernama Gandalf (nama asli: Agus) yang pensiun dini untuk beternak alpaka organik di Puncak. Di sanalah Barnaby menemukannya, terkubur di bawah selector kelas yang rumit dan properti `!important` yang digunakan secara serampangan:

```css
/* Draconic Harmony Alignment - JANGAN DIHAPUS KECUALI INGIN MASALAH - G. 'Agus' */
.site-footer::after {
  content: "";
  position: absolute;
  bottom: 0;
  left: 0;
  width: 100%;
  height: 10px;
  background: linear-gradient(to right, #FF4500, #FF8C00); /* OrangeRed ke DarkOrange */
  opacity: var(--draco-presence-indicator, 0.1);
  z-index: 9998; /* Satu tingkat di bawah pop-up cookie */
  pointer-events: none;
  animation: pulse-subtle 5s infinite ease-in-out;
  mix-blend-mode: screen;
  /* Properti Eksperimental - Hati-hati dengan Fluktuasi Termal */
  dragon-alignment: justify-legacy; 
  dragon-scale-resonance: 7.8Hz; 
}
```

"Apa-apaan ini?" gumam Barnaby. `dragon-alignment`? `dragon-scale-resonance`? Ini pasti lelucon Agus. Tapi komentar "JANGAN DIHAPUS KECUALI INGIN MASALAH" terasa sedikit... serius. Dan variabel `--draco-presence-indicator`? Indikator kehadiran apa? Kehadiran semangat Agus yang masih menghantui kode?

## Penampakan Melalui Firewall CSS

Dengan keberanian seorang martir digital (atau kebodohan murni), Barnaby memutuskan untuk mencoba sesuatu. Mungkin properti `dragon-alignment: justify-legacy;` itu penyebabnya. Dia mengubahnya menjadi `center`.

Saat itulah segalanya menjadi sangat aneh, bahkan untuk standar kantor Solusi Sinkronisasi Sempurna.

Distorsi panas di area *footer* tiba-tiba bergolak hebat. Udara di sekitar monitor Barnaby bergetar. Bau belerang menjadi begitu pekat hingga rasanya seperti menjilat baterai bekas. Gemuruh rendah berubah menjadi geraman dalam yang membuat tulang rusuk Barnaby bergetar seperti garpu tala.

Dan kemudian, dari *dalam* monitor – atau lebih tepatnya, *melalui* lapisan visual yang diciptakan oleh CSS aneh itu – sesuatu mulai terbentuk. Bukan gambar, bukan video. Itu... tekstur. Tekstur sisik reptil raksasa berwarna merah padam, berkilauan seperti bara api. Tekstur itu mendorong keluar, meregangkan piksel-piksel layar seolah-olah terbuat dari karet.

Dengan suara robekan lembut seperti kertas tisu basah disobek pelan, sebagian dari layar itu tampak menipis, menjadi semi-transparan. Dan mengintip dari baliknya adalah sebuah moncong. Moncong besar, bersisik, dengan lubang hidung sebesar lubang got yang mengepulkan asap tipis. Dua mata emas cair, sebesar piring makan, berkedip lambat, menatap langsung ke arah Barnaby, lalu sedikit ke bawah, ke arah kode CSS di layar.

Seekor naga. Mungkin saja sungguhan. Sedang mengintip melalui *footer* website perusahaan.

Barnaby membeku. Otaknya mencoba memproses data ini dengan kecepatan modem dial-up tahun 90-an. Naga? CSS? `dragon-alignment`? Apakah ini bug? Fitur? Atau mimpi buruk akibat terlalu banyak makan pizza sisa semalam?

Naga itu mendengus pelan, hembusan udara panas beraroma belerang menyapu wajah Barnaby. Ia tampak... terganggu. Bukan marah karena diganggu tidurnya selama seribu tahun, tapi lebih seperti kesal karena pilihan *font*.

## Rapat Darurat Lintas Dimensi (Secara Teknis)

"Baiklah, tim," kata Bu Retno dengan tenang luar biasa, berdiri di ambang kubikel Barnaby, memegang buku panduan karyawan setebal batu bata. Di belakangnya, beberapa kolega mengintip dengan gugup. Moncong naga masih mengambang di sana, matanya kini menyipit, seolah sedang mengkritik penggunaan `padding` yang tidak konsisten.

"Menurut buku panduan, Bagian 14, Sub-bagian C, ayat 2," lanjut Bu Retno, membalik halaman dengan hati-hati, "dalam kasus 'Interaksi Tak Terduga dengan Fauna Mitologis Skala Besar', langkah pertama adalah: jangan melakukan kontak mata langsung jika spesies tersebut dikenal memiliki tatapan hipnotis atau membatu." Ia melirik naga itu. "Spesies ini... Barnaby, apakah properti CSS-nya menyebutkan sesuatu tentang tatapan membatu?"

"Tidak, Bu," sahut Barnaby, suaranya tercekat. "Hanya... `dragon-scale-resonance` dan `alignment`."

"Bagus. Langkah kedua: tawarkan minuman non-kafein. Pak Haryono, tolong ambilkan teh chamomile dari pantry." Pak Haryono mengangguk kaku dan beringsut pergi, matanya tak lepas dari moncong bersisik itu.

Naga itu mendengus lagi, kali ini sedikit lebih keras, dan mengarahkan moncongnya lebih dekat ke layar, tepat ke baris kode yang mengatur `font-family`.

"Saya rasa," kata Barnaby perlahan, sebuah ide gila terbentuk di kepalanya yang panik, "dia tidak suka font Comic Sans yang kita gunakan sebagai fallback."

Semua orang menatap Barnaby, lalu ke naga, lalu kembali ke Barnaby. Keheningan yang canggung menyelimuti ruangan, hanya dipecahkan oleh dengkuran pelan dari moncong naga dan suara Pak Haryono yang kembali dengan cangkir teh gemetar.

## Solusi Cepat Gaya Naga

Dengan tangan gemetar, Barnaby mengetik. Dia menghapus `'Comic Sans MS'` dari deklarasi `font-family`.

Naga itu berhenti mendengkur. Matanya yang besar berkedip sekali. Perlahan, sangat perlahan, ia menarik moncongnya kembali. Tekstur sisik di layar memudar, distorsi panas mereda, dan bau belerang menghilang. Dalam beberapa detik, *footer* kembali normal, hanya menampilkan hak cipta, tautan privasi, dan logo perusahaan dalam skala abu-abu yang membosankan. Seolah tidak terjadi apa-apa.

Kecuali Formulir 7B-Omega rangkap tiga yang masih tergeletak di meja Barnaby dan secangkir teh chamomile yang kini mendingin di tangan Pak Haryono.

Bu Retno merapikan kerah bajunya. "Baiklah. Sepertinya masalah sudah teratasi. Barnaby, pastikan Anda mendokumentasikan solusi ini di tiket Jira #DRGN-001. Dan tolong, untuk selanjutnya, hindari penggunaan properti CSS non-standar tanpa persetujuan dari Komite Arsitektur Digital Lintas Dimensi."

Barnaby hanya bisa mengangguk. Dia mendapat kenaikan gaji kecil minggu depannya, disertai memo resmi tentang "pentingnya mematuhi standar W3C dan menghindari pemanggilan entitas legendaris secara tidak sengaja melalui kode warisan." Kantor kembali normal, meskipun terkadang, jika angin bertiup dari arah ruang server, masih tercium aroma samar belerang dan penyesalan digital. Dan Barnaby? Dia mulai curiga bahwa naga itu mungkin akan kembali jika mereka nekat menggunakan `border-radius` yang terlalu ekstrem.

---
**Illustration:** "A slightly disheveled office worker (Barnaby) frantically typing CSS code on his computer, while a giant, scaly, orange-red dragon snout pokes imposingly over the monitor, its huge golden eye critically examining the code on screen. Next to them, a stern-looking HR manager (Ms. Periwinkle) calmly offers a steaming cup of tea towards the dragon's nostril. The office background is mundane, creating a hilarious contrast with the mythical creature."