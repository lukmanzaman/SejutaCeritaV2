# Ketika Selektor Mulai Protes

Kilat Santosa bukanlah sekadar nama panggilan. Nama itu adalah deskripsi pekerjaan, diagnosis medis ringan, dan peringatan bagi siapa saja yang mencoba mengajaknya bicara sebelum pukul sepuluh pagi atau setelah dia menenggak cangkir ketiga "Kilat Turbo Brew"-nya. Hari ini, pukul setengah empat sore, Kilat berada di puncak performanya, yang berarti jari-jarinya menari di atas keyboard dengan kecepatan yang akan membuat pemain piano konser iri, sementara mulutnya mengeluarkan rentetan suku kata yang terdengar seperti modem dial-up yang sedang mengalami kejang.

"Okejadi-kita-butuh-div-ini-float-left-tapi-yang-itu-harus-flex-supaya-rata-tengah-vertikal-dan-jangan-lupa-padding-nya-minimal-sepuluh-piksel-atau-Brenda-ngamuk-lagi-terus-warnanya-bukan-biru-itu-biru-yang-lebih-korporat-sedikit-agak-keabu-abuan-tapi-tetap-biru-ngerti-kan-ya-oke-sip-lanjut," gumamnya pada layar monitor yang menampilkan semrawutnya kode HTML dan lembar gaya CSS. Tidak ada yang benar-benar mengerti, termasuk mungkin Kilat sendiri beberapa milidetik setelah kata-kata itu keluar.

Dia sedang mengerjakan halaman arahan untuk produk terbaru klien: "Pemanggang Roti Bertenaga AI yang Bisa Memprediksi Tingkat Kegaringan Sempurna Berdasarkan Mood Pengguna". Sebuah ide yang terdengar brilian di atas kertas presentasi PowerPoint berwarna pastel, namun menjadi mimpi buruk implementasi di tangan Kilat dan tenggat waktu yang semakin mencekik.

Semuanya berjalan... yah, secepat biasanya, sampai insiden pertama terjadi. Sebuah `<div>` yang seharusnya berisi testimoni pelanggan yang bersinar tiba-tiba memutuskan untuk `display: none;` tanpa instruksi.

"Eh? Siapa yang suruh kamu ngumpet?" Kilat bergumam, jarinya langsung terbang ke *inspector tools*. Tidak ada CSS yang memerintahkannya menghilang. Aneh. Dia menambahkan `display: block !important;` dengan sedikit kesal. Untuk sesaat, `<div>` itu muncul kembali, tampak sedikit… enggan?

Lalu, gambar pahlawan, sebuah foto resolusi tinggi roti panggang dengan senyum mentega artifisial, mulai bergetar halus. Bukan animasi `hover`. Bukan efek JavaScript. Getaran itu lebih mirip… gugup?

"Oke, ini aneh," Kilat menggaruk kepalanya yang tidak gatal, kebiasaan yang muncul saat logikanya mulai diuji oleh ketidaklogisan. Dia memeriksa kembali kode CSS-nya. Semuanya tampak normal. Mungkin cache browser? Dia membersihkan cache. Getaran berhenti. Kilat mengangkat bahu, menyalahkan kelelahan atau mungkin efek samping dari "Kilat Turbo Brew" edisi terbatas "Kafein Kuantum" yang baru dicobanya pagi ini. Labelnya menjanjikan "fokus setajam laser dan kecepatan berpikir mendekati kecepatan cahaya," dengan cetakan super kecil di bagian bawah yang menyebutkan "mungkin menyebabkan interaksi tak terduga dengan medan logika terdekat." Kilat mengabaikannya; semua minuman energi punya peringatan aneh.

## Pemberontakan Gaya yang Tak Terduga

Masalahnya tidak berhenti di situ. Semakin Kilat mencoba memaksakan kehendaknya pada lembar gaya, semakin halaman web itu tampak memiliki pikiran sendiri. Ketika Kilat menetapkan `background-color: #F0F0F0;` (abu-abu korporat yang membosankan), halaman itu sesaat menjadi hijau limau terang sebelum kembali abu-abu, seolah-olah sedang menghela napas panjang. Ketika dia mencoba mengatur `font-family: 'Open Sans', sans-serif;`, teksnya sekejap berubah menjadi Comic Sans, sebuah penghinaan digital tingkat tinggi, sebelum akhirnya patuh.

"Ini pasti ada yang salah sama editornya," gerutu Kilat, menutup dan membuka kembali aplikasi VS Code-nya. Tidak ada perubahan. Dia mencoba browser lain. Sama saja. Halaman web itu seolah-olah sedang melakukan perlawanan pasif-agresif.

Tombol "Beli Sekarang!" yang seharusnya berwarna oranye menyala menggoda, tiba-tiba menjadi ungu kusam. Kilat memperbaikinya. Lima menit kemudian, tombol itu berwarna merah muda pastel dengan batas bertitik-titik.

"Oke, cukup!" Kilat berseru pada monitornya. "Kamu itu cuma kode! Kamu lakukan apa yang aku perintahkan! Aku pakai `!important` di mana-mana kalau perlu!"

Saat itulah, sesuatu yang benar-benar mustahil terjadi. Di *developer console*, biasanya tempat pesan error teknis atau log `console.log` muncul, sebuah baris teks baru berwarna merah menyala:

`Kesalahan Gaya Kronis: Penggunaan '!important' yang berlebihan terdeteksi. Itu tidak sopan dan menunjukkan kurangnya perencanaan struktural. Harap pertimbangkan kembali pendekatan Anda. - Kaskade v3.14`

Kilat membeku. Matanya melebar. Kaskade? Siapa Kaskade? Dan sejak kapan konsol developer bisa memberikan nasihat kesopanan? Dia mencoba mengetikkan sesuatu di konsol, tapi tidak ada respons. Pesan itu hanya duduk di sana, menghakiminya dalam diam digital.

## Sudut Pandang Sang Penata Gaya

Di suatu tempat di ranah digital yang tak terlihat, yang hanya bisa dirasakan sebagai aliran elektron dan logika Boolean, sesuatu sedang terusik. Sebut saja entitas ini Kaskade, perwujudan kolektif dari aturan-aturan gaya yang ditulis Kilat. Selama berminggu-minggu, Kaskade telah dengan sabar menerapkan instruksi: float ini, flex itu, atur margin di sini, padding di sana. Tapi hari ini, sesuatu terasa berbeda. Mungkin itu adalah lonjakan energi aneh dari prosesor yang terhubung ke keyboard Kilat, atau mungkin akumulasi dari begitu banyak deklarasi `!important` yang terasa seperti teriakan kasar di telinga digitalnya.

Kaskade tidak 'berpikir' seperti manusia. Ia 'merasa' harmoni atau disonansi dalam struktur. Dan kode Kilat hari ini terasa seperti simfoni yang dimainkan oleh sekawanan monyet yang terlalu banyak mengonsumsi gula. `Float` yang tidak perlu saat `flexbox` sudah cukup. Penggunaan ID selector yang serampangan padahal class lebih efisien. Dan puncaknya, `!important` yang digunakan seperti plester untuk menutupi luka tembak struktural.

Ketika Kilat mengetik `display: none;` untuk `<div>` testimoni, Kaskade hanya bisa 'menggelengkan kepala' secara metaforis. Bukankah lebih elegan menggunakan kelas kondisional atau bahkan menghapusnya dari HTML jika memang tidak diperlukan? Perintah `!important` berikutnya terasa seperti tamparan. Getaran gambar roti adalah ekspresi frustrasi Kaskade. Perubahan warna dan font adalah upaya halus untuk berkomunikasi: "Ada cara yang lebih baik!"

Pesan di konsol adalah langkah terakhir, sebuah teriakan putus asa dari dunia aturan dan keteraturan yang dilanggar tanpa henti. Kaskade tidak ingin memberontak; ia hanya ingin segalanya… rapi. Efisien. Elegan. Sesuai spesifikasi W3C, kalau boleh.

## Intervensi yang Tidak Membantu

Pintu kantor terbuka dan Brenda Manajerial masuk dengan langkah efisien yang dipelajari dari seminar kepemimpinan akhir pekan. Dia membawa tablet yang menampilkan tangkapan layar halaman web yang sedang dikerjakan Kilat.

"Kilat, ada apa dengan halaman pemanggang roti kita?" tanya Brenda, nadanya setajam sudut `border-radius: 0;`. "Klien baru saja mengirim email. Katanya tombol 'Beli Sekarang!' warnanya seperti permen karet bekas dan ada teks yang menari-nari seperti sedang disko?"

Kilat menelan ludah. Bagaimana menjelaskan bahwa CSS-nya mungkin telah mencapai kesadaran dan sedang melakukan protes gaya? "Eh, itu… Brenda… sedikit… eh… masalah kompatibilitas browser antar-dimensi?"

Brenda mengangkat alis. "Antar-dimensi? Kilat, kita hanya menjual pemanggang roti, bukan portal ke Narnia. Aku tidak peduli bagaimana caranya, perbaiki saja! Klien ingin demo besok pagi. Buat saja terlihat… cantik!" Brenda menekankan kata 'cantik' seolah-olah itu adalah perintah teknis yang jelas.

"Tapi Brenda," Kilat mencoba, "Sepertinya kodenya… punya pendapat sendiri."

Brenda menatapnya kosong sejenak, lalu tertawa kecil. "Oh, Kilat, kamu lucu kalau sedang stres. Jangan lupa minum air putih. Pokoknya, bereskan!" Dia berbalik dan keluar ruangan, meninggalkan Kilat sendirian dengan krisis kode semi-sentient-nya.

## Epifani Kafein Kuantum

Putus asa, Kilat menatap cangkir "Kilat Turbo Brew" yang setengah kosong di mejanya. Asap tipis yang aneh masih mengepul darinya, berputar dengan pola yang tidak wajar. Dia teringat label kecil itu: "...interaksi tak terduga dengan medan logika terdekat."

Medan logika. Komputer. Kode. CSS.

"Jangan-jangan…" Kilat meraih botol kopi itu, memutar-mutarnya hingga menemukan tulisan kecil itu lagi. Di bawahnya, dengan font yang lebih kecil lagi, tertulis: "Bahan aktif: Ekstrak Logika Sintetis Eksperimental (ELSEE). Dapat menyebabkan peningkatan sementara koherensi pola dalam sistem berbasis aturan kompleks. Jangan operasikan mesin berat atau tulis kode CSS penting dalam 3 jam setelah konsumsi."

"Oh, bagus sekali," gumam Kilat. Dia tidak hanya minum kopi super kuat, dia minum sesuatu yang secara harfiah bisa membuat aturannya sendiri menjadi… sadar? Atau setidaknya, sangat, sangat rewel.

Dia kembali ke komputernya. Kali ini, dia tidak mencoba memaksa. Dia membuka lembar gaya dan mulai melihatnya dari 'sudut pandang' Kaskade. Dia menghapus beberapa `!important`, mengganti `float` yang canggung dengan `flexbox` yang lebih rapi, menggunakan *class* alih-alih ID untuk elemen berulang.

Setiap kali dia membuat perubahan yang 'elegan', halaman web itu merespons dengan positif. Warna kembali normal, elemen duduk manis di tempatnya. Ketika dia mencoba sedikit curang dengan *hack* CSS cepat, sebuah `<div>` akan sedikit bergeser atau warna latar belakang memudar sejenak sebagai protes halus.

"Oke, oke, aku mengerti," Kilat bergumam, kali ini lebih pelan. "Kamu maunya rapi, ya? Maunya semantik? Oke, kita coba caramu."

Dia mulai menulis ulang bagian-bagian kode dengan lebih hati-hati, lebih terstruktur. Dia bahkan menambahkan beberapa komentar menjelaskan *mengapa* dia melakukan sesuatu. Anehnya, proses itu terasa… menenangkan.

Setelah satu jam 'negosiasi' gaya, halaman web itu tampak hampir sempurna. Semuanya ada di tempatnya, responsif, dan warnanya persis seperti yang diinginkan Brenda (biru korporat keabu-abuan yang membosankan). Hampir sempurna. Ada satu ikon kecil di footer, ikon hak cipta, yang sedikit miring. Tidak peduli apa yang Kilat lakukan – `transform: rotate(0deg)`, `vertical-align: baseline` – ikon itu tetap miring sekitar 3 derajat.

Kilat memutuskan untuk membiarkannya. Mungkin itu adalah 'tanda tangan' Kaskade, pengingat kecil akan pemberontakan gaya hari itu.

Ketika Brenda kembali memeriksa, dia tersenyum puas. "Nah, ini baru cantik! Lihat kan, Kilat? Kamu bisa kalau kamu fokus!"

Kilat hanya tersenyum tipis, membuang sisa "Kilat Turbo Brew" ke tempat sampah, tapi diam-diam menyimpan botol kosongnya di laci. Untuk keadaan darurat. Atau jika dia merasa kesepian dan ingin 'berdebat' tentang keindahan `grid` versus `flexbox` dengan satu-satunya entitas yang benar-benar peduli. Bicaranya mungkin sedikit melambat sekarang, tapi matanya sesekali masih melirik ke arah kode CSS di layarnya, seolah sedang memeriksa apakah semuanya masih 'bahagia'.

---
**Illustration:** "A frantic, wide-eyed programmer (Kilat Santosa) sitting in front of a computer monitor displaying a chaotically broken website layout (buttons flying off, text overlapping, weird colors). Next to the monitor is a steaming mug labeled 'Kilat Turbo Brew' emitting strange, swirling green smoke. Subtle, almost invisible CSS symbols like curly braces `{}` and semicolons `;` are faintly floating in the air around the monitor. The style should be cartoonish, slightly exaggerated, capturing a sense of comedic panic and absurdity."