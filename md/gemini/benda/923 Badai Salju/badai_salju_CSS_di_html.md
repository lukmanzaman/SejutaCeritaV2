# Tatanan Beku Kolon Ganda

## Krisis Visual di Jendela `<body>`

Bagi Kurniawan Santoso, yang oleh rekan-rekan kantornya (di belakang punggungnya, tentu saja) dijuluki "Margin-Auto" karena obsesinya yang nyaris patologis terhadap penataan elemen halaman web, dunia luar adalah sebuah `div` raksasa dengan properti `overflow: visible`. Biasanya, `background-image` yang ditampilkan adalah pemandangan tropis yang monoton tapi bisa diprediksi: pohon mangga tetangga yang buahnya selalu dicuri kelelawar sebelum matang, kabel listrik yang menjuntai seperti spaghetti yang menyerah pada gravitasi, dan langit biru cerah yang sesekali dihiasi awan `png` transparan. Rapi, terstruktur, membosankan, dan yang terpenting, *valid*.

Namun pagi itu, validitas visual dunia luar sedang mengalami krisis `rendering` yang parah. Badai salju. Di tengah musim kemarau paling kering dalam sejarah catatan cuaca Perumahan "Permai Grid Layout" yang baru berusia tiga tahun. Salju turun bukan seperti serpihan lembut nan puitis, melainkan seperti gumpalan `padding` putih yang dilemparkan sembarangan oleh desainer web mabuk.

"Ini... ini tidak responsif sama sekali!" gumam Kurniawan, alisnya berkerut lebih dalam daripada `nested div` yang paling rumit sekalipun. Ia mondar-mandir di ruang tamunya, yang ditata dengan presisi matematis—sofa tepat `90px` dari dinding, meja kopi `position: absolute` di tengah, dan koleksi kaktusnya diatur dalam formasi `flexbox` yang sempurna. "Lihat saja tumpukan di atap Pak Broto itu! `Border-radius`-nya tidak konsisten! Dan warnanya... `hex code #FFFFFF` itu terlalu... putih. Tidak ada gradasi, tidak ada `box-shadow`!"

Ia mendekati jendela, jari telunjuknya mengetuk-ngetuk kaca seolah sedang melakukan *inspect element* pada kenyataan. "Pasti ada yang salah dengan *stylesheet* atmosfer global. Mungkin ada *cache* cuaca lama yang belum dibersihkan? Atau lebih buruk lagi... `inline style`!" Ia bergidik membayangkan kemungkinan terakhir.

Tangannya meraih sebuah benda aneh dari meja kopi: remote AC universal berwarna ungu cerah dengan tombol-tombol yang lebih banyak dari kalkulator ilmiah, sebagian besar dilabeli dengan simbol-simbol yang tampak seperti hieroglif Mesir yang mencoba belajar bahasa Klingon. Kurniawan membelinya di sebuah lapak daring misterius yang mengklaim remote itu bisa "mengendalikan spektrum elektromagnetik domestik". Sejauh ini, ia hanya berhasil menyalakan televisi tetangga tiga rumah jauhnya dan membuat mesin cuci Bu Retno memainkan lagu dangdut koplo acak. Tapi Kurniawan, dalam optimismenya yang tak terbatas pada teknologi obskur, percaya remote ini memiliki potensi lebih. "Mungkin properti `temperature` bisa di-override," gumamnya, menekan tombol bertuliskan simbol mirip gurita memakai topi. Tidak terjadi apa-apa, kecuali lampu kulkasnya yang tiba-tiba berkedip tiga kali.

## Dialog `<div>` Tak Sejajar

Pintu depan digedor dengan kekuatan yang menyiratkan kepanikan eksistensial atau sekadar kehabisan gula. Kurniawan, sedikit kesal karena interupsi pada sesi *debugging* cuacanya, membukakan pintu. Di sana berdiri Bu Retno, tetangga sebelah rumahnya, seorang pensiunan guru tata boga dengan rambut disanggul sekencang gulungan kabel `ethernet` dan mata yang membelalak seperti dua buah `radio button` yang aktif bersamaan.

"Kurniawaaaaan! Ini pasti gara-gara adonan kue sus saya!" seru Bu Retno, napasnya membentuk awan uap kecil di udara yang membeku. "Saya coba resep baru dari internet, pakai *baking powder* kuantum! Katanya bisa bikin mengembang tiga dimensi! Ternyata malah bikin dimensi lain bocor ke sini!"

Kurniawan mengerjap. "Bu Retno, dengan segala hormat pada keahlian kuliner Anda, saya rasa ini lebih masalah `z-index`. Jelas ada elemen asing yang diposisikan di atas lapisan atmosfer normal kita. Kue sus, setahu saya, tidak memiliki properti `position: fixed`."

"Tapi adonannya aneh, Nak Kurniawan! Waktu saya kocok, warnanya berubah-ubah seperti lampu disko dan mengeluarkan suara seperti modem *dial-up*!" Bu Retno bersikeras, menggenggam sebuah spatula seolah itu adalah senjata melawan anomali cuaca.

Sebelum Kurniawan sempat menjelaskan konsep *stacking context* pada Bu Retno, sosok lain muncul dari pusaran salju tipis. Pak Guntur, petugas kebersihan kompleks yang merangkap sebagai penyebar teori konspirasi paruh waktu. Ia mengenakan jaket tebal di atas seragam hijaunya, dan topi kupluk menutupi sebagian besar wajahnya, hanya menyisakan sepasang mata curiga yang bergerak liar.

"Bukan kue sus, Bu! Ini jelas serangan siber!" desis Pak Guntur, suaranya serak. "Sinyal Wi-Fi dari rumah nomor tujuh! Yang baru pasang *router* gaming alienware itu! Frekuensinya pasti bentrok dengan lapisan ionosfer, menyebabkan kondensasi partikel `boolean` beku!"

Kurniawan memijat pelipisnya. "Pak Guntur, Wi-Fi itu gelombang radio, bukan mantra pembeku. Dan `boolean` itu tipe data, bukan partikel."

"Ah, itu yang mereka ingin Anda percayai!" balas Pak Guntur, matanya menyipit. "Mereka memanipulasi `bandwidth` cuaca! Saya sudah cek `ping` ke awan pagi ini, *latency*-nya tinggi sekali!"

Maka, dimulailah sebuah dialog yang menyerupai tiga *browser* berbeda yang mencoba me-*render* halaman web yang sama dengan *stylesheet* yang saling bertentangan. Kurniawan berbicara tentang `class`, `id`, dan `selector` spesifik yang mungkin menargetkan lingkungan mereka. Bu Retno terus menggumamkan tentang rasio tepung dan telur serta efek samping *baking powder* kuantum. Pak Guntur menyalahkan `firewall` atmosfer yang lemah dan kemungkinan adanya `malware` cuaca. Semua ini terjadi sementara salju terus turun, kini mulai membentuk gundukan-gundukan aneh yang tampak seperti hasil dari properti `float: left` yang diterapkan secara acak pada lanskap.

## Ketika Salju Mengadopsi `Flexbox`

Keadaan memburuk dengan kecepatan yang biasanya hanya ditemukan dalam proyek IT yang mendekati *deadline*. Salju tidak lagi sekadar menumpuk; ia mulai menunjukkan tanda-tanda organisasi yang mengerikan. Di taman depan rumah Kurniawan, tumpukan salju membentuk barisan kolom-kolom rapi dengan jarak yang sama persis, seolah diatur dengan `display: flex` dan `justify-content: space-around`. Di atap garasi Pak Broto, salju kini membentuk kurva melengkung yang sempurna di setiap sudut, sebuah demonstrasi `border-radius: 50px` yang presisi.

"Tidak mungkin! Ini... ini terstruktur!" pekik Kurniawan, wajahnya pucat pasi seolah baru saja melihat kode sumber sebuah situs web pemerintah. "Ini bukan bug, ini... fitur! Seseorang sedang menerapkan *stylesheet* pada badai ini!"

Bu Retno menunjuk ke arah jalanan. "Lihat! Saljunya membentuk pola seperti renda kue! Ini pasti efek samping adonan saya yang merambat!"

Pak Guntur menggeleng keras. "Bukan renda, Bu! Itu pola enkripsi! Mereka sedang mengirim data tersembunyi menggunakan presipitasi! Mungkin koordinat markas alien!"

Perdebatan mereka semakin sengit, mengabaikan fakta bahwa badai salju kini telah berhenti turun secara acak dan mulai berperilaku seperti seorang seniman instalasi yang terlalu banyak minum kopi dan baru saja menemukan tutorial CSS Grid. Salju membentuk pola heksagonal di lapangan voli kompleks, menumpuk menjadi piramida sempurna di atas mobil Pak RT, dan bahkan membentuk logo samar sebuah merek minuman bersoda terkenal di dinding pagar pembatas.

Kurniawan semakin panik. Ia mencoba berteriak perintah CSS ke arah badai ("`#badaiSalju { display: none !important; }`"), tetapi usahanya sia-sia. Ia bahkan mencoba menggambar diagram *wireframe* di kaca jendela yang berembun, berharap bisa memberikan 'inspirasi' pada elemen-elemen cuaca yang nakal itu. Fokusnya begitu terpusat pada interpretasi CSS-nya sehingga ia nyaris tidak menyadari bahwa Bu Retno sedang mencoba menetralisir badai dengan menaburkan gula halus ke udara, sementara Pak Guntur sibuk mengarahkan antena TV lamanya ke langit, mencoba 'mengganggu sinyal' badai. Pengalihan fokus ini begitu sempurna sehingga tak seorang pun memperhatikan perubahan subtil pada warna salju yang kini memiliki semburat ungu samar, mirip warna remote AC universal Kurniawan.

## Properti `!important` untuk Angin Utara

Puncaknya datang ketika salju di seluruh kompleks Permai Grid Layout tiba-tiba berhenti bergerak dan membeku dalam formasi yang paling absurd: sebuah kode QR raksasa yang menutupi hampir seluruh lapangan tengah perumahan. Polanya begitu presisi, begitu bersih, seolah dirancang oleh seorang perfeksionis digital.

"Kode QR!" seru Kurniawan, Bu Retno, dan Pak Guntur serempak, meskipun dengan interpretasi yang berbeda.
"Pasti link ke resep rahasia!" kata Bu Retno.
"Kode akses senjata pemusnah massal!" kata Pak Guntur.
"Sebuah... sebuah `<a>` tag visual menuju entah ke mana!" kata Kurniawan, gemetar antara ketakutan dan kekaguman teknis. "Siapa yang punya API cuaca sekuat ini? Apakah ini ulah Rendra dari tim *backend*? Dia selalu iri dengan kerapian kode saya!"

Dalam keputusasaan terakhir, mata Kurniawan tertuju pada remote AC universal berwarna ungu di tangannya. Ia teringat klaim penjualnya tentang "mengendalikan spektrum elektromagnetik domestik". Mungkin, hanya mungkin, 'domestik' itu mencakup halaman depan rumahnya juga? Dengan semangat seorang *developer* yang mencoba solusi paling acak dari Stack Overflow, ia mulai menekan tombol-tombol secara membabi buta. Tombol gurita bertopi, tombol segitiga terbalik, tombol yang tampak seperti spiral galaksi, dan akhirnya, sebuah tombol besar berwarna merah dengan tulisan "RESET SEMESTA (Versi Beta)".

Begitu ia menekan tombol merah itu, remote tersebut mengeluarkan suara dengungan rendah dan memancarkan seberkas cahaya ungu pucat ke arah langit. Untuk sesaat, tidak terjadi apa-apa. Kemudian, dengan suara *'plop'* yang aneh dan antiklimaks, seluruh struktur salju—kode QR raksasa, kolom `flexbox`, atap `border-radius`, logo minuman soda—runtuh menjadi tumpukan salju biasa yang lembek dan tidak menarik. Angin berhenti bertiup. Matahari, seolah baru saja di-*unhide* dari *stylesheet*, mulai mengintip malu-malu dari balik awan tipis. Badai salju aneh itu berakhir secepat ia dimulai.

## Dokumentasi Pasca-Badai dan Kue Atmosfer

Di tengah keheningan yang tiba-tiba, ketiga orang itu berdiri terpaku.
"Berhasil!" seru Kurniawan, mengangkat remote ungunya tinggi-tinggi. "Aku berhasil menerapkan `!important` pada properti `weather`! Cukup dengan mengirimkan sinyal *reset* ke *server* cuaca!" Tentu saja, ia sama sekali tidak tahu apa yang sebenarnya terjadi, tapi sebagai narator tunggal dalam kepalanya sendiri, versinya adalah satu-satunya yang penting.

"Bukan, Nak Kurniawan," kata Bu Retno dengan senyum puas, sambil menunjuk ke dapur rumahnya di mana aroma manis tercium samar. "Itu karena kue sus saya akhirnya mengembang sempurna! Keseimbangan termodinamika dapur telah memulihkan keseimbangan atmosfer!"

"Anda berdua salah," sela Pak Guntur, menyeringai licik sambil menyembunyikan ponselnya. "Saya baru saja berhasil meretas *router* nomor tujuh dan mengganti nama SSID-nya menjadi 'BERHENTI_MENYALJU_BODOH'. Rupanya itu cukup."

Tak seorang pun benar-benar tahu penyebab badai atau mengapa ia berhenti. Mungkin kombinasi ketiganya, mungkin tidak sama sekali. Mungkin hanya kebetulan kosmik yang aneh, seperti menemukan *semicolon* yang hilang setelah berjam-jam *debugging*. Tapi di Permai Grid Layout, setiap orang punya penjelasan favorit mereka sendiri.

Kurniawan menghabiskan sisa harinya menulis draf awal untuk "WSS: Weather Styling Sheets - Panduan Definitif untuk Mengendalikan Presipitasi dengan Kode", yakin ia berada di ambang revolusi meteorologi digital. Bu Retno, terinspirasi, mulai merencanakan kursus "Pastry Atmosfer: Mempengaruhi Cuaca Lokal Melalui Adonan Presisi". Dan Pak Guntur diam-diam mulai menjual jimat 'anti-badai siber' yang terbuat dari komponen router bekas kepada tetangga yang mudah percaya.

Pemandangan di luar jendela Kurniawan kini kembali normal, meskipun sedikit lebih basah dan berlumpur dari biasanya. Namun, jika diperhatikan dengan seksama, genangan air di jalanan tampak berkumpul dalam pola-pola aneh yang samar-samar mengingatkan pada properti `margin` dan `padding` yang tidak sengaja tertinggal. Kurniawan tersenyum puas. Dunia mungkin kacau, tetapi setidaknya, ia merasa telah berhasil membereskannya, satu properti `!important` pada satu waktu. Setidaknya, itulah cerita yang ia ceritakan pada dirinya sendiri.

---
**Illustration:** "An eccentric Indonesian man in a meticulously tidy living room, frantically pointing a bizarre purple universal remote control with too many buttons towards a window showing a chaotic blizzard outside. Snowflakes outside are weirdly arranging themselves into perfect geometric CSS-like patterns (flexbox columns, rounded corners on rooftops, even a giant QR code forming in the sky). Next to him, an elderly Indonesian lady in a traditional bun hairstyle holds a spatula defensively, looking panicked. Nearby, a janitor in uniform wearing a thick jacket and beanie aims an old TV antenna towards the sky suspiciously. The overall mood is absurdly chaotic yet technologically precise, bright colors contrast with the white snow. Style: quirky, slightly cartoonish, detailed."