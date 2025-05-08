# Insiden Gaya Mengambang di Remang Persada

## Properti Tak Terduga di Malam Persiapan

Budi Santoso menatap lampion di tangannya dengan ekspresi yang biasanya ia simpan untuk *bug* JavaScript yang muncul lima menit sebelum *deadline*. Lampion kertas berwarna merah menyala itu, alih-alih mengambang anggun seperti yang tertera di brosur Festival Cahaya Remang Persada (dan, secara implisit, hukum fisika dasar), malah dengan keras kepala menempel di langit-langit pendopo balai desa. Seolah-olah ia memiliki properti `position: sticky; top: 0;`.

"Ini tidak masuk akal," gumam Budi, menarik-narik tali lampion yang terasa sama keras kepalanya. "Seharusnya ini `position: relative;` atau paling banter `absolute;` kalau talinya putus. Tapi *sticky*? Di langit-langit pendopo?"

Di sudut lain, pemandangan tak kalah membingungkan. Sekelompok lampion hijau tampak berkerumun di satu titik, saling tumpang tindih dalam kekacauan visual yang mengingatkan Budi pada *z-index* yang diatur sembarangan. Beberapa lampion kuning berkedip-kedip acak (`animation: pulse 1s infinite alternate;`), sementara satu lampion biru besar dengan motif naga justru padam total, teronggok menyedihkan di lantai seperti elemen dengan `display: none;`.

"Ini semua karena pemuda kota ini!" Suara serak Mbah Karto, pengrajin lampion legendaris Remang Persada, memecah keheningan yang tegang (atau setidaknya, keheningan yang hanya diinterupsi oleh suara Budi menggerutu tentang properti CSS). "Kalian bawa 'teknologi' itu, mengacaukan *Paugeran Cahya Kertas*! Lampion itu punya jiwa, punya aturan!"

Budi menghela napas. Seminggu lalu, ia kabur dari Jakarta, berharap menukar hiruk pikuk *framework* dan *library* dengan ketenangan desa. Ironisnya, ia malah didapuk menjadi ketua panitia seksi Lampion Festival Cahaya karena dianggap "melek teknologi". Sekarang, ia terjebak dalam debugging properti visual benda-benda kertas yang seharusnya hanya butuh api dan sedikit angin.

"Mbah," kata Budi hati-hati, mencoba terdengar diplomatis alih-alih seperti *developer* yang kurang tidur. "Saya yakin ini ada penjelasan logisnya. Mungkin kualitas kertasnya? Atau sumbunya lembap?"

"Logis?" Mbah Karto mendengus. "Kau pikir *Paugeran* itu tidak logis? Aturan tentang *jarak antar lampion*, tentang *warna yang harmonis*, tentang *ketinggian terbang*? Itu logika leluhur! Bukan logika kotak bercahaya milikmu itu!"

Tepat pada saat itu, Ibu Retno, Kepala Dinas Pariwisata dan Kebudayaan yang selalu tampil rapi dengan sanggul dan setelan batik, masuk ke pendopo sambil membawa setumpuk formulir. "Ah, Budi, Mbah Karto. Bagaimana persiapan? Saya harap semua berjalan sesuai *timeline*. Oh ya, Budi, tolong segera isi Formulir Pelaporan Insiden Aset Visual Terbang Tak Terkendali, kode FPIAVTT-CSS-001 rev. 3b. Lampirkan juga analisis *root cause* dan estimasi dampak terhadap Key Performance Indicator (KPI) festival."

Budi menatap formulir itu, lalu ke lampion yang menempel di langit-langit, lalu ke Mbah Karto yang mengelus-elus lampion naga yang padam seolah itu kucing sakit. Ia merasa kerinduan mendalam pada *error console* di perambannya. Setidaknya di sana, masalahnya jelas, meskipun solusinya kadang melibatkan pencarian di Stack Overflow selama tiga jam.

## Debugging Paugeran dan Sinyal Misterius

Hari-hari berikutnya adalah neraka *debugging* versi analog. Budi mencoba mengukur 'margin' antar lampion yang berkerumun, memeriksa 'padding' api di dalam lampion yang berkedip, bahkan mencoba 'me-reset' lampion naga dengan meniupnya keras-keras (yang hanya menghasilkan abu beterbangan dan tatapan menghakimi dari Mbah Karto). Hasilnya? Lampion yang tadinya *sticky* kini melayang tak terkendali (`position: absolute; left: -9999px;`), lampion yang berkerumun malah membentuk formasi aneh mirip logo perusahaan *startup* yang gagal, dan lampion naga tetap padam (`opacity: 0;`).

Mbah Karto semakin yakin ini adalah sabotase spiritual atau setidaknya pelanggaran berat terhadap *Paugeran*. Ia mulai melakukan ritual-ritual aneh, membakar kemenyan di dekat tumpukan lampion dan menggumamkan mantra yang terdengar seperti campuran bahasa Jawa kuno dan daftar belanjaan.

Di tengah keputusasaan, Budi menemukan sebuah buku catatan tua milik Mbah Karto yang tergeletak di dekat tumpukan bambu. Sampulnya lusuh, isinya penuh diagram lingkaran, kotak, dan panah yang rumit, disertai catatan-catatan dalam aksara kuno dan bahasa yang Budi hanya bisa tebak artinya. Awalnya ia mengira itu semacam catatan primbon atau ramalan nasib lampion. Tapi semakin ia perhatikan, diagram itu... familiar. Sangat familiar.

Itu tampak seperti *wireframe*. Atau *flowchart*. Struktur visual, tata letak, hierarki. Ada bagian yang diberi label "Warna Utama" dan "Warna Sekunder", ada panah yang menunjukkan "Alur Terbang", bahkan ada simbol aneh di samping beberapa elemen yang mirip tanda bintang (`*`) atau tanda pagar (`#`). Catatan pinggirnya, setelah diterjemahkan sebisanya dengan bantuan Google Lens dan imajinasi liar, berbicara tentang "keseimbangan visual", "kontras", "fokus", dan "jarak aman antar elemen terbang".

"Mbah," kata Budi, membawa buku itu ke Mbah Karto yang sedang mencoba 'meng-align' lampion secara manual. "Ini... *Paugeran Cahya Kertas* ini... apakah leluhur Mbah dulu seorang... desainer UI?"

Mbah Karto menatap buku itu, lalu Budi, lalu buku itu lagi. "Desainer apa? Leluhurku itu *Mpu* Lampion! Mereka menemukan cara agar lampion terbang dalam formasi indah menggunakan getaran suara gamelan dan pola anyaman bambu yang presisi. Itu bukan sihir, itu ilmu! Ilmu *tata cahya*!"

Saat itulah Budi menyadari sesuatu. Getaran suara. Pola presisi. Aturan visual. Ini bukan sekadar tradisi. Ini adalah sistem! Sistem kuno untuk mengontrol perilaku objek terbang menggunakan prinsip-prinsip yang, secara kebetulan kosmik yang aneh, sangat mirip dengan CSS! Lampion-lampion itu bukan sekadar kertas dan api; mereka adalah elemen HTML fisik, dan *Paugeran* adalah *stylesheet*-nya!

Lalu, apa yang menyebabkan *bug* massal ini? Pikiran Budi berputar cepat. Apa yang baru di Remang Persada? Sinyal Wi-Fi baru yang dipasang Pemda di alun-alun, tepat di lokasi penerbangan lampion! Atau mungkin... getaran konstan dari ponselnya yang menerima notifikasi dari grup WhatsApp developer Jakarta? Mungkinkah frekuensi atau pola sinyal itu 'mengganggu' atau 'menimpa' aturan *Paugeran* yang sensitif terhadap getaran?

Ini adalah *conflict style* paling absurd yang pernah ia hadapi.

## Resolusi !important di Malam Festival

Malam festival tiba. Langit gelap, penonton berkerumun, dan Ibu Retno mondar-mandir dengan *clipboard*, memeriksa kesiapan sambil sesekali melirik Budi dengan tatapan "KPI-kita-dipertaruhkan". Di belakang panggung darurat, Budi dan Mbah Karto bekerja sama dalam suasana panik yang produktif.

"Jadi, jika sinyal Wi-Fi itu seperti *stylesheet* eksternal yang merusak *inline style* Paugeran," Budi berpikir keras, "kita butuh sesuatu yang... `!important`!"

"Apa itu `!important`?" tanya Mbah Karto, sibuk mengoleskan ramuan aneh (yang baunya seperti campuran jahe dan minyak tanah) ke sumbu lampion.

"Itu... cara untuk bilang kalau aturan kita lebih penting dari aturan lain!" jelas Budi. "Dalam Paugeran, ada tidak cara untuk 'mengunci' gaya lampion?"

Mbah Karto berpikir sejenak. "Ada! Anyaman khusus di bagian dasar lampion, disebut 'Simpul Kunci'. Biasanya hanya dipakai untuk lampion pusaka. Sangat rumit, butuh waktu lama..."

"Kita tidak punya waktu!" potong Budi. "Bagaimana kalau... kita 'bungkus' sumber getarannya? Seperti membungkus elemen dalam `div` untuk isolasi?" Ia menunjuk ke sumbu lampion. "Bagaimana kalau kita bungkus bagian bawah sumbu ini dengan... kertas timah?"

Mbah Karto menatap Budi seolah ia baru saja menyarankan melukis Monas dengan cat kuku. "Kertas timah? Pada lampion pusaka?"

"Coba saja, Mbah! Ini seperti... *firewall* analog!"

Dengan enggan, Mbah Karto setuju. Mereka membungkus beberapa sumbu lampion dengan sisa kertas timah dari bungkus nasi tadi siang. Lalu, sebagai tindakan putus asa terakhir, Budi teringat getaran gamelan.

"Mbah, lagu apa yang biasanya dipakai leluhur untuk 'me-reset' lampion?"

Mbah Karto menyenandungkan nada pentatonis yang aneh dan melankolis. Budi segera merekamnya di ponsel, membuka aplikasi editor audio sederhana, dan mencoba 'memperkuat' frekuensi tertentu berdasarkan intuisinya tentang 'reset stylesheet'.

Saat lampion pertama dengan sumbu berbalut timah dan 'diiringi' nada gamelan yang dimodifikasi dari ponsel Budi diterbangkan, keajaiban (atau setidaknya, logika CSS analog) terjadi. Lampion itu naik perlahan, stabil, warnanya konsisten, tidak menempel, tidak berkedip liar. Ia terbang anggun, persis seperti seharusnya. `position: relative; display: block; animation: none;`. Sempurna.

Satu per satu, lampion 'modifikasi' itu diterbangkan. Langit Remang Persada perlahan dipenuhi cahaya hangat yang bergerak harmonis. Ada beberapa *glitch* kecil – satu lampion sesekali sedikit 'melompat' (`margin-bottom: 5px;` yang muncul tiba-tiba?), dan lampion naga masih terlihat agak pucat (`opacity: 0.8;`) – tapi secara keseluruhan, festival terselamatkan.

Ibu Retno tersenyum lebar, sudah membayangkan judul laporan akhirnya: "Sinergi Kearifan Lokal dan Disrupsi Teknologi dalam Resolusi Konflik Properti Visual Aset Terbang: Studi Kasus Festival Cahaya Remang Persada 4.0". Budi tersenyum lega, merasa lebih puas daripada saat berhasil men-deploy aplikasi tanpa error. Mbah Karto mengangguk-angguk, mulai melihat 'kotak bercahaya' Budi dengan sedikit rasa hormat baru. Mungkin memang ada gunanya juga 'teknologi' itu, selama tidak mengganggu *Paugeran*. Atau setidaknya, selama ada kertas timah dan nada gamelan yang tepat untuk `!important`.

---
**Illustration:** "A chaotic night scene in a village square where paper lanterns are behaving erratically: one is stuck flat against a wooden beam (`position: sticky;`), a cluster of green lanterns are tangled together (`z-index` mess), a yellow one flickers violently (`animation: pulse;`), and a large blue dragon lantern sits sadly on the ground (`display: none;`). A young man in a slightly-too-modern t-shirt (Budi) stares in frustration, phone in hand, while an old man in traditional Javanese attire (Mbah Karto) shakes his head disapprovingly. In the background, a woman in a batik suit (Ibu Retno) holds a ridiculously large stack of forms. The overall style is whimsical, slightly surreal, and humorous, capturing the clash between ancient tradition and modern tech absurdity in the style of Douglas Adams' book covers."