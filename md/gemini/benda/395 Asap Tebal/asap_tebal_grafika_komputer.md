# Kabut Piksel di Departemen Render

## Awal Mula Bencana Partikulat (atau Semacamnya)

Hari itu dimulai seperti hari-hari biasa di Piksel Semesta, sebuah nama yang terdengar jauh lebih megah daripada kenyataannya. Kenyataannya adalah sebuah bangunan bekas pabrik tekstil yang disulap—dengan anggaran minimalis—menjadi kantor perusahaan efek visual. Barnaby "Barn" Sulinggih, seorang Spesialis Partikel Junior (gelar yang ia ciptakan sendiri karena "Seniman Grafika Komputer" terdengar terlalu umum), sedang asyik menatap layar monitornya dengan intensitas seorang ahli bedah saraf yang kehilangan kunci mobilnya. Ia sedang mencoba membuat percikan api dari ledakan kapal luar angkasa terlihat lebih... *berpercik*.

Tepat ketika ia merasa hampir mencapai tingkat *keberpercikan* yang ideal, sesuatu yang aneh terjadi. Bukan, bukan *crash* pada perangkat lunaknya, itu sudah biasa. Ini lebih aneh. Udara di ruangan Departemen Render—sebuah area luas yang dipenuhi dengungan komputer dan aroma samar kopi basi—mulai terasa... berat. Dan berkabut.

Awalnya tipis, seperti efek *volumetric fog* dengan *density* rendah. Barnaby sempat berpikir, "Hmm, tim *lighting* sedang mencoba teknik baru? Agak berlebihan untuk hari Selasa." Tapi kabut itu menebal. Cepat. Dalam hitungan menit, jarak pandang menyusut drastis. Rekan-rekan kerjanya mulai batuk dan melambai-lambaikan tangan di depan wajah, sebuah gestur universal yang berarti "Apa-apaan ini?!" atau "Saya lupa di mana pintu keluar."

Alarm kebakaran? Tidak berbunyi. Sistem sprinkler? Tetap kering. Yang ada hanya asap. Tebal, putih keabu-abuan, dan anehnya, tidak terlalu berbau menyengat. Lebih seperti bau ozon samar bercampur aroma roti panggang yang sedikit gosong.

## Investigasi Internal yang Sangat Internal

Kepanikan mulai menjalar, meskipun dalam gaya khas pekerja kreatif yang terlalu banyak minum kafein: panik yang terstruktur dan diselingi keluhan tentang *deadline*. Beberapa mencoba membuka jendela, hanya untuk menemukan jendela itu disegel permanen sejak insiden "merpati masuk dan mengacak-acak server" tahun lalu. Yang lain berlarian mencari pintu darurat, yang ternyata terkunci dari luar karena alasan yang hanya diketahui oleh departemen keamanan (yang terdiri dari satu orang bernama Pak Bejo yang saat itu sedang istirahat makan siang panjang).

Di tengah kekacauan itu, Barnaby tetap relatif tenang. Bukan karena ia pemberani, tapi karena otaknya secara otomatis mengklasifikasikan fenomena ini. "Ini... ini asap yang menarik," gumamnya sambil menyipitkan mata, mencoba menganalisis *particle distribution* dan *light scattering*-nya. "Teksturnya agak *noisy*, resolusinya mungkin perlu ditingkatkan. Dan lihat, *shader*-nya bereaksi cukup realistis terhadap cahaya neon di atas. Tapi kenapa *alpha channel*-nya sedikit *glitchy* di dekat ventilasi AC?"

Sementara Barnaby sibuk dengan analisis teknisnya, Bu Laksmi dari departemen Sumber Daya Manusia muncul dari kabut, memegang *clipboard* seperti perisai. "Baik, semuanya tenang!" suaranya terdengar sedikit teredam oleh asap. "Saya perlu semua mengisi formulir Laporan Insiden Asap Tak Teridentifikasi nomor 7B. Mohon tulis dengan jelas kronologi kejadian dan potensi dampak pada produktivitas Anda."

Seseorang berteriak dari sudut ruangan, "Produktivitas?! Kita bisa mati lemas di sini!"

"Itu bisa ditulis di bagian 'Potensi Dampak'," jawab Bu Laksmi tanpa mengalihkan pandangan dari formulirnya. "Pastikan menggunakan pulpen hitam."

Barnaby, bukannya mengisi formulir, malah mengeluarkan ponselnya dan mencoba memotret asap itu. "ISO-nya harus diatur berapa ya? Dan *white balance*-nya... apakah ini asap *cool white* atau *warm grey*?"

## Sang Kalkulator Maha Kuasa dan Resep Nasi Goreng

Teori-teori liar mulai beredar secepat partikel asap itu sendiri. Ada yang bilang ini sabotase dari studio rival, "Imaji Liar", yang iri dengan kontrak terbaru Piksel Semesta untuk membuat efek visual film berjudul "Serangan Tomat Pembunuh dari Dimensi Kelima". Ada juga yang menyalahkan hantu penunggu pabrik tekstil tua yang marah karena ruangannya kini dipenuhi bunyi klik *mouse*.

Namun, perhatian Barnaby tertuju pada satu sudut ruangan yang tampak menjadi episentrum asap: *workstation* milik Mas Djoko, seniman senior yang sedang cuti sakit dengan alasan misterius ("alergi terhadap algoritma kompresi," tulisnya di formulir cuti). Komputer Mas Djoko, yang dijuluki "Sang Kalkulator Maha Kuasa" karena ukurannya yang masif dan suaranya yang mirip pesawat jet kecil mau lepas landas, tampak mendengung lebih keras dari biasanya. Panas yang memancar darinya membuat asap di sekitarnya terlihat beriak seperti udara di atas aspal panas.

"Mungkinkah?" pikir Barnaby. Dengan keberanian seorang junior yang ingin terlihat berguna (dan sedikit penasaran dengan spesifikasi *hardware* Sang Kalkulator), ia mendekati mesin raksasa itu. Asap terasa paling pekat di sini. Dengan hati-hati, menghindari kabel-kabel yang berseliweran seperti ular logam, ia berhasil mengintip layar monitor Mas Djoko yang masih menyala.

Layarnya tidak menampilkan adegan ledakan kapal luar angkasa atau monster CGI. Yang ada hanyalah baris-baris kode yang berjalan cepat, sebagian besar tidak bisa ia pahami. Tapi beberapa kata kunci menarik perhatiannya: `particle_emitter_density = 99.9`, `volumetric_fog_realtime.render()`, `ERROR: olfactory_module_overheat`, dan anehnya, sebuah komentar panjang yang berisi resep nasi goreng super pedas dengan catatan "Jangan coba ini tanpa pendingin cair."

"Simulasi partikel?" Barnaby mengernyit. "Kenapa Mas Djoko menjalankan simulasi asap sekompleks ini? Dan kenapa terhubung ke... tunggu dulu." Ia mengikuti sebuah kabel tebal yang tidak biasa dari belakang Sang Kalkulator. Kabel itu tidak menuju ke server atau *storage*, melainkan ke atas, ke salah satu lampu neon panjang di langit-langit. Lampu neon yang tampak sedikit lebih tebal dan memiliki lensa aneh di ujungnya. Lampu yang sama persis ada di beberapa titik strategis lain di ruangan itu.

## Eureka! (Versi Rendah Kafein)

Sebuah gagasan gila, absurd, namun sangat cocok dengan logika bengkok dunia grafika komputer mulai terbentuk di benak Barnaby. Asap ini... mungkin bukan asap sungguhan. Mungkin ini... *render*. Sebuah proyeksi holografik ultra-realistis yang dihasilkan oleh Sang Kalkulator Maha Kuasa.

Mas Djoko, dalam kondisi demam atau kebosanan tingkat tinggi saat cuti, pasti sedang menguji coba sistem proyeksi eksperimentalnya. Sistem yang ia pasang diam-diam, mungkin untuk mengerjai rekan-rekannya pada acara April Mop yang terlewat. Dan resep nasi goreng itu? Mungkin hanya distraksi, atau kode rahasia, atau memang Mas Djoko lapar saat *coding*. Siapa tahu?

"Ini bukan asap!" seru Barnaby tiba-tiba, membuat beberapa rekan kerjanya yang sedang mencoba membuat perahu darurat dari kardus bekas menoleh. "Ini... ini *visual effect*!"

Hening sejenak. Lalu seseorang bertanya, "Jadi... kita tidak akan mati?"

"Secara teknis, tidak karena asap ini," jawab Barnaby, kembali ke mode teknisnya. "Tapi mungkin karena dehidrasi atau kebosanan jika kita tidak segera mematikan sumbernya."

Ia kembali ke Sang Kalkulator Maha Kuasa. Mengabaikan baris kode resep nasi goreng (meskipun ia sempat tergoda menyalinnya), ia mencari perintah untuk menghentikan proses render. Setelah beberapa kali percobaan yang salah (yang sempat membuat asap berubah warna menjadi ungu polkadot), ia menemukan baris yang tepat: `// KILL_SWITCH_ASAP_BODOH_INI - JANGAN_DIHAPUS_KECUALI_DARURAT_ATAU_LAPAR`. Dengan jari gemetar karena campuran adrenalin dan antisipasi, ia mengetik perintah `sudo execute KILL_SWITCH_ASAP_BODOH_INI --force`.

Layar berkedip. Suara dengungan Sang Kalkulator menurun drastis. Dan perlahan, tapi pasti, asap di ruangan itu mulai menipis, menghilang, bukan seperti asap yang tertiup angin, tapi lebih seperti *layer* di Photoshop yang *opacity*-nya diturunkan ke nol. Dalam semenit, ruangan kembali normal, hanya menyisakan bau ozon samar dan beberapa karyawan yang tampak bingung dengan kardus perahu di tangan mereka.

Bu Laksmi menurunkan *clipboard*-nya. "Baiklah. Sepertinya masalah sudah teratasi. Mohon formulir 7B tetap dikumpulkan sebelum jam makan siang. Barnaby, laporkan detail teknis insiden ini ke saya. Sepertinya ada masalah dengan sistem ventilasi kita."

Barnaby hanya mengangguk. Menjelaskan tentang proyektor holografik dan simulasi asap real-time akan membutuhkan formulir yang jauh lebih rumit dari 7B. Lagipula, *deadline* percikan api kapal luar angkasa itu masih menunggunya. Setidaknya, hari itu tidak membosankan.

---
**Illustration:** "A slightly bewildered young computer graphics artist wearing oversized glasses, Barnaby, curiously poking a ridiculously dense cloud of pixelated grey smoke inside an office with a scientific-looking probe, while his colleagues panic comically in the background, one trying to fan the smoke with a pizza box, another entangled in computer cables. The smoke seems to emanate from a ridiculously oversized, overheating computer workstation labeled 'Sang Kalkulator Maha Kuasa'. The overall style is bright, cartoony, and absurdist."