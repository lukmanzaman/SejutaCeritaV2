# Kode Pakaian Anti Basah

## Krisis Sintaksis di Musim Hujan

Budi Sanjaya menatap jaket hujan berwarna biru elektrik yang tergantung lunglai di manekin dengan tatapan yang biasanya hanya diperuntukkan bagi kode JavaScript yang menolak bekerja sama setelah berjam-jam di-debug. Jaket itu, yang dengan megah dinamai "HydroStyle 3000", seharusnya menjadi puncak revolusi *wearable tech*, sebuah mahakarya yang menggabungkan fesyen tahan air dengan fleksibilitas penataan gaya digital. Masalahnya, alih-alih menata gaya, jaket itu lebih sering menata ulang hukum fisika dasar pemakainya.

"Ini pasti masalah *specificity* lagi," gumam Budi, menggaruk kepalanya yang sudah mulai menipis, sebuah kebiasaan yang ia kembangkan sejak pertama kali mencoba menerapkan `!important` pada argumen dengan ibunya soal jam malam. "Atau mungkin *inheritance*-nya kacau. Bisa jadi properti `water-resistance` ter-override oleh `display: puddle`."

Budi adalah Kepala Divisi Inovasi Tekstil Digital (atau setidaknya itulah jabatan yang tertera di kartu namanya yang dicetak dengan *font Comic Sans* atas permintaan khusus CEO). Tugas utamanya adalah memastikan bahwa HydroStyle 3000 berfungsi. Sejauh ini, hasilnya lebih mirip komedi slapstick daripada inovasi teknologi.

## Laporan Bug dari Garis Depan

Pintu laboratorium Budi (yang sebenarnya adalah sudut gudang yang diberi partisi triplek tipis) terbuka dengan enggan, menampilkan sosok Siti Lestari, Kepala Departemen Penjaminan Mutu dan Kewarasan. Wajahnya menunjukkan ekspresi lelah yang hanya bisa disaingi oleh server database yang dipaksa menjalankan query SQL sepanjang 10.000 baris.

"Laporan bug baru, Bud," kata Siti datar, meletakkan sebuah tablet di meja Budi yang penuh dengan remah biskuit dan kabel USB yang saling terkait seperti ular kawin. "Subjek: Pengguna Melaporkan Sensasi Mengambang Ringan dan Kecenderungan Menempel di Dinding."

Budi membaca laporan itu dengan kening berkerut. "Mengambang? Seperti `position: relative; top: -5px;`? Atau lebih ke `float: left` tapi tanpa *container*?"

"Pengguna menggambarkannya sebagai 'rasa melayang seperti balon helium yang sedih'," jawab Siti, menghela napas. "Dan soal menempel di dinding, tampaknya jaket menerapkan semacam `margin: -1px;` pada sisi yang bersentuhan dengan permukaan vertikal. Beberapa pengguna bahkan melaporkan lengan mereka menjadi semi-transparan saat hujan deras."

"Ah, itu pasti properti `opacity: 0.7` yang aktif saat `humidity > 80%`," seru Budi, tampak sedikit bangga. "Itu fitur, bukan bug! Untuk efek dramatis!"

Siti memijat pelipisnya. "Budi, minggu lalu ada pengguna yang terjebak di pintu putar selama tiga jam karena jaketnya tiba-tiba memutuskan menerapkan `max-width: 50cm; overflow: hidden;`. Kita harus berhenti menyebut ini 'fitur'."

"Tapi Siti," Budi membela diri, "ini semua bagian dari proses iteratif! Kita sedang mendorong batasan! Bayangkan sebuah dunia di mana pakaianmu bisa diatur *layout*-nya secara dinamis! Ingin terlihat lebih ramping? Tinggal set `padding: 0;`. Merasa butuh ruang pribadi? `margin: 2m !important;`. Ini revolusioner!"

"Revolusioner atau tidak, Pak Hardiman ingin demo yang berhasil minggu depan," potong Siti. "Dan kali ini, tolong pastikan jaketnya tidak mencoba menerapkan `display: none;` pada kepala pengguna."

## Perintah dari Atasan dan Filsafat Penataan Gaya

Pak Hardiman, Manajer Proyek Senior yang antusiasmenya berbanding terbalik dengan pemahamannya tentang teknologi, menerobos masuk tak lama setelah Siti pergi. Ia membawa aura optimisme korporat yang menyilaukan dan aroma parfum *cologne* yang bisa melumpuhkan serangga kecil dari jarak lima meter.

"Budi, anak emas! Bagaimana kabar proyek kesayangan kita?" sapanya riang, menepuk punggung Budi cukup keras hingga Budi hampir terbatuk mengeluarkan sisa biskuit semalam. "Sudah siap mendisrupsi industri jaket hujan?"

"Sedang dalam proses *debugging*, Pak," jawab Budi, mencoba terdengar profesional sambil diam-diam mengutuk *z-index* Pak Hardiman yang jelas lebih tinggi darinya. "Ada beberapa isu minor terkait interpretasi *rule* CSS oleh *rendering engine* jaket."

"CSS ya? Cascading... Sesuatu Sesuatu?" Pak Hardiman mencoba mengingat istilah yang didengarnya di seminar *buzzword* minggu lalu. "Bagus, bagus! Pastikan *synergy*-nya maksimal! Saya punya ide brilian! Bagaimana kalau kita tambahkan fitur *real-time weather overlay*? Jadi ada ikon matahari atau awan kecil muncul di bahu pengguna?"

Budi menelan ludah. Menambahkan lebih banyak fitur pada *codebase* yang sudah kacau ini seperti mencoba memadamkan api dengan bensin. "Secara teknis mungkin, Pak, tapi bisa menambah kompleksitas *stylesheet* dan berpotensi menimbulkan konflik *selector*..."

"Ah, detail teknis!" potong Pak Hardiman sambil melambaikan tangan. "Yang penting *value proposition*! Dan jangan lupa fitur *auto-tidy* yang saya minta. Jaketnya harus bisa melipat dirinya sendiri saat tidak dipakai. Set saja `display: none;` atau semacamnya saat sensor kelembaban rendah, kan?"

Budi hanya bisa mengangguk pasrah. Menjelaskan konsep *state* dan *lifecycle* komponen pada Pak Hardiman sama mustahilnya dengan mencoba menjelaskan teori relativitas pada seekor hamster. Ia merasa seperti *div* kosong yang terus-menerus diisi dengan *content* yang tidak relevan.

## Eskalasi Gaya yang Serampangan

Hari-hari berikutnya adalah parade keanehan tekstil. Satu prototipe HydroStyle 3000 mulai memaksa penggunanya berjalan miring seperti kepiting setelah terkena gerimis (`transform: skewX(-15deg);` mungkin?). Prototipe lain mengembangkan kebiasaan aneh memancarkan cahaya biru berkedip dari kerahnya setiap kali mendeteksi sinyal Wi-Fi gratis (`animation: blink-blue 1s infinite;`).

Yang paling parah adalah insiden di kantin kantor. Seorang staf dari departemen akuntansi, yang dengan sukarela menjadi *beta tester*, tiba-tiba mendapati dirinya tidak bisa mengambil nampan makan siangnya. Tangannya terus menembus nampan seolah-olah nampan itu tidak ada. Setelah panik beberapa saat, Budi menyadari bahwa jaket itu, dalam upaya menerapkan fitur "interaksi minimalis" yang gagal, secara keliru telah menerapkan `pointer-events: none;` pada seluruh tubuh bagian atas pengguna.

"Ini bukan sekadar *bug*, Budi," kata Siti dengan nada berbahaya saat mereka berhasil "me-reboot" jaket akuntan itu (yang melibatkan pencabutan paksa baterai kecil di lapisan dalam). "Ini sudah masuk ranah membahayakan karyawan."

Budi, yang kini mulai meragukan kewarasannya sendiri, menghabiskan malam itu menatap baris-baris kode CSS jaket di monitornya. Matanya terpaku pada satu *rule* yang tampak mencurigakan: `body.user:hover { box-shadow: 0 0 10px rgba(255, 0, 0, 0.5); transition: all 0.3s ease-in-out; }`. Apakah ini yang menyebabkan sensasi "menempel" atau "melayang"? Atau mungkin ini: `@media (prefers-reduced-motion: reduce) { * { animation: none !important; transition: none !important; } }` yang gagal diterapkan?

Dalam keputusasaan, ia menambahkan komentar di seluruh *stylesheet*: `/* Tolong jangan bikin aneh-aneh lagi */`. Anehnya, itu tidak membantu.

## Ketika Singkatan Bukanlah Singkatan yang Anda Pikirkan

Puncaknya datang saat demo di depan Pak Hardiman dan beberapa calon investor potensial yang tampak bingung. Budi, dengan keringat dingin mengalir deras (sesuatu yang ironisnya tidak bisa dicegah oleh HydroStyle 3000), mencoba mendemonstrasikan fitur *color-changing*. Jaket di manekin seharusnya berubah dari biru menjadi hijau. Sebaliknya, jaket itu mulai bergetar hebat dan mengeluarkan suara mendengung rendah, sementara lampu di ruangan mulai berkedip-kedip.

Tepat saat Pak Hardiman hendak memuji "efek dramatis" tersebut, Siti berlari masuk, wajahnya pucat pasi, membawa setumpuk dokumen tua yang berdebu.

"Budi! Pak Hardiman! Saya menemukannya!" seru Siti, napasnya tersengal. "Ini bukan soal CSS!"

Ia membanting dokumen itu ke meja. Di halaman depan, tertulis judul proyek dengan huruf kapital besar: **C**EREBRAL **S**YNAPTIC **S**CRAMBLER - PROPOSAL AWAL.

"CSS yang selama ini kau kerjakan, Budi," lanjut Siti, menunjuk diagram rumit sirkuit neuro-elektrik di dokumen itu, "itu bukan Cascading Style Sheets. Itu adalah *interface* otak eksperimental yang dirancang untuk... yah, 'mengacak sinapsis' pengguna secara halus. Proyek ini dihentikan lima tahun lalu karena dianggap terlalu berbahaya dan tidak etis!"

Seluruh ruangan hening. Para investor bertukar pandang cemas. Pak Hardiman tampak seperti baru saja menelan kamus *buzzword*-nya sendiri.

Budi menatap dokumen itu, lalu ke jaket yang masih mendengung, lalu kembali ke dokumen. Otaknya mencoba memproses informasi baru ini. Semua *bug* aneh itu – melayang, transparan, menempel di dinding, berjalan miring – itu bukan *rendering error*. Itu adalah otaknya sendiri, atau otak para *tester*, yang diacak oleh teknologi gila yang tertanam di jaket hujan sialan ini. Jaket itu sendiri mungkin hanya sepotong kain poliester biasa.

"Jadi... `margin: 50px;` itu sebenarnya..." Budi bergumam pelan, "...ilusi spasial yang diproyeksikan ke korteks visualku?"

"Tepat," kata Siti tegas. "Dan 'mengambang' itu mungkin gangguan pada sistem vestibular."

Pak Hardiman tiba-tiba tersenyum lebar, aura optimisnya kembali dengan kekuatan penuh. "Luar biasa! Teknologi pengacak otak! Bayangkan potensinya untuk *virtual reality*! *Team building*! Rapat dewan direksi yang lebih... menarik!"

Budi tidak mendengar. Ia sedang sibuk mengangkat tangannya dan mulai mengetik di udara kosong di depannya. Jari-jarinya bergerak cepat, seolah sedang berinteraksi dengan *keyboard* tak terlihat.

"Apa yang kau lakukan, Bud?" tanya Siti heran.

Budi menoleh, matanya sedikit liar. "Debugging," jawabnya singkat. "Mencoba menjalankan `console.log('Apakah properti kewarasan saya ter-override?');` di *dev tools* otak saya."

Situasi jelas telah melampaui sekadar masalah *stylesheet*.

---
**Illustration:** "A frantic, nerdy man wearing a ridiculously bright blue raincoat is typing frantically on an invisible keyboard in mid-air inside a messy office corner filled with junk and computer parts. Another woman looks on in exasperation, holding dusty old documents labeled 'CEREBRAL SYNAPTIC SCRAMBLER'. A third man in a suit beams with misguided corporate enthusiasm in the background. The raincoat itself seems to hum slightly with a faint, unsettling glow."