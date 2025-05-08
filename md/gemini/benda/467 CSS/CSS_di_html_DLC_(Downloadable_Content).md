# Muatan Tambahan Kantor Sumber Kegelisahan

## Ketika Gaya Bertabrakan Dengan Kenyataan (Secara Harfiah)

Budi Santoso menatap layar komputernya dengan ekspresi yang biasanya hanya terlihat pada orang yang baru saja menyadari bahwa kunci mobilnya tertinggal di dalam mobil yang baru saja terkunci otomatis, sementara mobil itu sendiri sedang meluncur perlahan menuju jurang dangkal yang dipenuhi landak laut pemarah. Masalahnya bukan jurang atau landak laut, melainkan sebaris kode CSS. Tepatnya, `.pulsating-synergy-button { animation: throb 1s infinite; background-color: #FF8C00; }`. Di atas kertas, atau lebih tepatnya di layar, itu tampak cukup inocuous. Tombol oranye yang berdenyut lembut. Standar desain web abad ke-21 yang sedikit norak.

Namun, ini bukan sembarang tombol. Ini adalah tombol "Aktifkan Sinergi Tim Lintas Departemen" di intranet perusahaan PT Maju Mundur Sejahtera, tempat Budi bekerja sebagai—gelar resminya adalah "Arsitek Pengalaman Digital Senior," yang dalam praktiknya berarti orang yang disalahkan ketika printer tidak berfungsi atau ikon email menghilang. Tombol ini adalah bagian dari "Paket Konten Unduhan Peningkatan Produktivitas Holistik" terbaru, atau yang oleh departemen Pemasaran disebut sebagai "DLC Sinergi Korporat."

Ide DLC untuk intranet kantor itu sendiri sudah cukup absurd. Biasanya DLC adalah sesuatu yang Anda beli untuk *video game*, menambahkan naga baru atau topi konyol untuk karakter Anda. Menerapkannya pada platform komunikasi internal perusahaan terasa seperti mencoba memasang spoiler balap pada mesin pemotong rumput. Tapi Pak Hardiman, Wakil Presiden Divisi Pemasaran dan Inovasi Imajinatif, bersikeras. "Ini revolusioner, Budi!" serunya dalam rapat terakhir, matanya berbinar dengan semangat yang biasanya disediakan untuk penemuan obat mujarab atau diskon besar-besaran. "Bayangkan, karyawan bisa *mengunduh* semangat kerja tim! Ini akan mengubah lanskap kolaborasi!"

Budi tidak perlu membayangkannya. Dia sedang melihat konsekuensinya. Setiap kali seseorang di kantor mengklik tombol oranye yang berdenyut itu di laman intranet, lampu neon di atas meja Budi akan berkedip tiga kali, dan mesin kopi di pantry akan mengeluarkan suara mendesis aneh sebelum menyajikan secangkir cairan yang lebih mirip air bekas cucian piring daripada kopi.

## Investigasi Kode Kusut dan Kopi Meragukan

"Ini pasti kebetulan," gumam Budi pada dirinya sendiri, mencoba mengabaikan fakta bahwa tiga rekan kerjanya baru saja mengeluh tentang "kopi rasa kaus kaki basah." Dia memeriksa kode HTML di sekitar tombol itu. Standar `<button>` dengan beberapa kelas CSS. Tidak ada yang aneh. Tidak ada JavaScript tersembunyi yang terhubung ke sistem kontrol gedung atau API mesin kopi pintar (meskipun Budi curiga mesin kopi itu tidak cukup pintar untuk dieksploitasi, tapi mungkin cukup bodoh untuk bertingkah aneh secara spontan).

Dia mencoba mengubah warna tombol menjadi biru langit yang menenangkan (`#87CEEB`). Dia menyimpan perubahan, menyegarkan halaman intranet, dan menahan napas. Di seberang ruangan, Fitri dari Akuntansi mengklik tombol biru baru itu. Lampu Budi tetap stabil. Mesin kopi tetap diam. "Aha!" seru Budi dalam hati. Kemenangan kecil!

Namun, lima detik kemudian, semua tirai otomatis di sisi gedung kantor Budi serentak turun dengan suara *WHIRRRR* yang mengagetkan, menjerumuskan setengah lantai ke dalam kegelapan tiba-tiba. Diikuti oleh seruan kaget dan satu pekikan yang sangat mirip suara seseorang yang baru saja menumpahkan minuman panas ke pangkuannya.

"Oke," kata Budi pada keyboardnya. "Mungkin bukan warna."

Dia mengembalikan warna tombol ke oranye (#FF8C00) – setidaknya dia lebih suka kopi buruk daripada kegelapan mendadak dan potensi tuntutan hukum dari rekan kerja yang tersiram air panas. Tirai kembali naik secara otomatis, seolah tidak terjadi apa-apa.

Masalahnya jelas lebih dalam dari sekadar properti `background-color`. Ini pasti ada hubungannya dengan bagaimana CSS dalam "DLC" ini berinteraksi dengan struktur HTML lama intranet yang dibangun bertahun-tahun lalu oleh seorang kontraktor yang, menurut legenda kantor, menghilang secara misterius setelah menyelesaikan proyek, hanya meninggalkan catatan samar tentang "bahaya semantik tag `<div>` yang disalahgunakan."

Budi menelusuri file CSS dari DLC Sinergi Korporat. Itu adalah mahakarya kekacauan. Nama kelas seperti `.harmonize-flow-state`, `.collaborative-pulse-engine`, dan yang paling mencurigakan, `.cross-functional-resonance-matrix`. Isinya penuh dengan properti CSS3 eksperimental, filter SVG yang rumit, dan `@keyframes` yang tampaknya dirancang untuk membuat browser menangis. Dan tersembunyi di dalamnya, dia menemukan sesuatu yang aneh: komentar kode yang tidak biasa.

`/* TODO: Integrasikan dengan sistem HVAC untuk umpan balik suhu sinergis - Pak H setuju ini ide bagus */`
`/* PERINGATAN: Selector .widget-priority-override mungkin berinteraksi tak terduga dengan firmware dispenser air model lama. Perlu pengujian lebih lanjut (atau abaikan saja?) */`
`/* Jangan sentuh .legacy-mainframe-handshake - Ini entah bagaimana membuat kalender rapat tetap sinkron. Tidak ada yang tahu kenapa. */`

"Ya Tuhan," bisik Budi. Mereka tidak hanya membuat CSS. Mereka mencoba... *sesuatu yang lain*. Sesuatu yang melibatkan menghubungkan gaya visual situs web dengan infrastruktur fisik gedung melalui lapisan HTML yang Budi bahkan tidak tahu ada. Ini bukan DLC. Ini adalah resep bencana yang ditulis dalam Cascading Style Sheets.

## Klimaks Pendingin Ruangan dan Pencerahan Mendadak

Telepon Budi berdering. Itu Pak Hardiman. "Budi! Kabar bagus! Tingkat keterlibatan pada tombol sinergi melonjak 300% pagi ini! Tapi ada sedikit keluhan tentang suhu ruangan. Beberapa orang bilang terlalu dingin, yang lain bilang seperti di sauna. Bisa tolong periksa termostat di intranet? Pastikan *pengaturan sinergi termal*-nya optimal."

*Sinergi termal?* Budi menatap komentar kode tentang HVAC. Dia membuka inspektur elemen browser dan memeriksa tombol oranye terkutuk itu lagi. Di sana, terselip di antara kelas-kelas CSS yang tidak berarti, ada satu yang dia abaikan sebelumnya: `.thermo-sync-beta`. Dia mengklik file CSS yang sesuai.

```css
.thermo-sync-beta:active {
  /* Placeholder - Hubungkan ke API Termostat Gedung v0.2 */
  --building-temp-delta: -5deg; /* Sementara set ke minus 5 untuk pengujian */
  /* Nanti ganti dengan logika kompleks berbasis waktu-klik dan posisi-mouse */
}

.thermo-sync-beta:hover {
   /* Placeholder 2 - Mungkin naikkan suhu saat hover? Untuk 'kehangatan kolaboratif' */
   --building-temp-delta: +7deg; /* Sementara set ke plus 7. Kenapa tidak? */
}
```

Setiap kali seseorang *mengklik* tombol itu (`:active`), kode itu (secara teori, tapi tampaknya sekarang secara praktis) mengirimkan perintah untuk menurunkan suhu gedung sebesar 5 derajat. Setiap kali seseorang hanya *mengarahkan mouse* ke tombol itu (`:hover`), suhu akan naik 7 derajat. Dengan ratusan karyawan yang terus-menerus berinteraksi dengan intranet, suhu kantor menjadi yoyo termal yang gila.

Ini menjelaskan segalanya. Kopi buruk, tirai otomatis, dan sekarang perang termostat. Semuanya terkait dengan implementasi CSS yang sangat ambisius dan luar biasa bodoh dari "DLC" yang seharusnya hanya mengubah tampilan beberapa tombol.

Budi melakukan satu-satunya hal yang masuk akal. Dia menghapus seluruh file CSS `synergy-dlc-pack.css`. Dia menggantinya dengan satu baris: `button { background-color: grey; }`. Sederhana. Tidak berdenyut. Tidak berwarna oranye menyala. Hanya tombol abu-abu biasa.

Seketika, kantor menjadi tenang. Lampu Budi berhenti berkedip. Mesin kopi mengeluarkan suara *gluk* yang sehat dan menyajikan secangkir kopi yang tampak normal kepada seorang kolega yang curiga. Suhu ruangan stabil pada tingkat yang membosankan namun nyaman.

Tentu saja, Pak Hardiman menelepon lagi lima menit kemudian, terdengar panik. "Budi! Tombol sinerginya hilang! Semangat kolaborasi anjlok! Apa yang terjadi?!"

"Ada sedikit masalah kompatibilitas dengan browser versi lama, Pak," jawab Budi dengan tenang. "Kami harus mengembalikannya ke versi dasar untuk sementara waktu demi stabilitas platform."

"Stabilitas?" Pak Hardiman mendengus. "Siapa yang butuh stabilitas saat kita bisa memiliki *sinergi*?"

Budi hanya tersenyum tipis. Terkadang, pekerjaan seorang Arsitek Pengalaman Digital Senior lebih tentang mencegah "pengalaman" tertentu daripada menciptakannya. Terutama jika pengalaman itu melibatkan kopi rasa kaus kaki dan perang suhu yang dipicu oleh CSS.

---
**Illustration:** "A frantic office worker wearing a headset, typing furiously on a keyboard, while around him the office descends into chaos: lights flickering erratically, window blinds snapping up and down randomly, a coffee machine spewing brown sludge onto the floor, and a digital thermostat on the wall rapidly cycling between freezing and boiling temperatures. The computer screen shows confusing lines of CSS code with bizarre class names like '.synergy-flux-gradient' and comments like '/* WARNING: May cause spontaneous plant wilting */'. Cartoonish, exaggerated style."