# Elegi Elemen Estetis Entitas Eter

## Departemen Desain dan Dilema Digitalnya

Di lantai tujuh Gedung Graha Gemilang Gempita—sebuah nama yang dipilih oleh komite yang jelas lebih mementingkan aliterasi daripada akurasi deskriptif, karena gedungnya tidak gemilang dan suasananya jauh dari gempita—terdapat kantor PT. Koding Kilat Kreatif. Perusahaan ini, yang mengklaim sebagai "pemimpin revolusi digital Nusantara" (klaim yang agak berlebihan mengingat mereka kesulitan membuat *carousel* gambar berfungsi di Internet Explorer 6), sedang menghadapi krisis yang cukup unik. Bukan krisis finansial, bukan krisis kepemimpinan, melainkan krisis pewarnaan.

Agus "Selector" Santoso, kepala divisi Front-End sekaligus pemegang rekor tak resmi untuk jumlah kopi terbanyak yang dikonsumsi sebelum jam 9 pagi, menatap layarnya dengan intensitas yang biasanya hanya diperuntukkan bagi final Piala Dunia atau diskon besar-besaran di toko *online*. Di hadapannya terpampang kode CSS yang rapi, semantik, dan divalidasi W3C. Namun, setiap kali ia mencoba menerapkan properti `background-color: fuchsia;` pada sebuah elemen `<header>`, hasilnya bukanlah warna merah muda keunguan yang ceria, melainkan gambar JPEG resolusi rendah dari sebuah sumur tua berlumut.

"Ini tidak mungkin," gumam Agus, mengacak-acak rambutnya yang sudah menyerupai sarang burungநிதி gelisah. "Aku sudah pakai `!important`, aku sudah cek spesifisitas *selector*-nya, bahkan aku sudah coba pakai *inline style*. Tetap saja muncul gambar sumur sialan ini!"

Masalah ini pertama kali muncul tiga minggu lalu, secara spesifik hanya pada hari Selasa Kliwon—sebuah detail yang membuat departemen IT mengangkat bahu dan menyarankan untuk "coba *restart* komputernya". Namun, masalah ini persisten dan kini mengancam proyek besar dari klien penting, sebuah perusahaan produsen minuman bersoda rasa buah naga yang bersikeras *branding* mereka harus menggunakan warna *fuchsia*.

## Investigasi Interdimensi (Atau Mungkin Hanya Jaringan Aneh)

Bu Laras, manajer proyek yang senyumnya bisa membekukan nitrogen cair jika *deadline* terancam, berdiri di belakang Agus. "Bagaimana perkembangannya, Gus? Klien barusan telepon lagi. Katanya kalau warna *fuchsia* itu tidak muncul sebelum makan siang, mereka akan menarik proyek dan menuntut ganti rugi sebesar biaya produksi iklan mereka yang dibintangi hamster penari."

"Saya tidak tahu, Bu!" seru Agus frustrasi. "Secara logika CSS, ini tidak masuk akal. Seolah-olah ada *stylesheet* lain yang menimpa kode saya, tapi saya sudah cek semua *file*, tidak ada! Ini seperti... seperti ada *Cascading Supernatural Sheet*!"

Saat itulah Pak Bejo, petugas kebersihan merangkap penjaga malam yang pengetahuannya tentang mistis lokal jauh melebihi pemahamannya tentang protokol HTTP, melintas sambil membawa sapu ijuk. "Oh, gambar sumur lagi, Mas Agus?" tanyanya santai. "Itu sumur tua di belakang gedung. Angker memang. Dulu katanya ada..."

"Pak Bejo, saya sedang tidak punya waktu untuk cerita hantu," potong Agus, meskipun sebagian kecil otaknya yang sudah lelah mulai mempertimbangkan segala kemungkinan.

"Bukan cerita hantu, Mas," balas Pak Bejo, mendekat. "Tapi mungkin ada hubungannya. Sumur itu kan dekat sama... itu lho, kotak Wi-Fi jelek peninggalan bos lama yang ditaruh di gudang belakang. Yang kedap-kedip aneh itu."

Agus biasanya mengabaikan celotehan Pak Bejo, tapi kali ini ada sesuatu yang menarik perhatiannya. Router Wi-Fi tua? Peninggalan bos lama? Bos lama PT. Koding Kilat Kreatif, Pak Gunawan, adalah sosok eksentrik yang pensiun dini untuk fokus pada "budidaya energi kosmik melalui bonsai" atau semacamnya. Dan gudang belakang memang terletak persis di sebelah sumur tua itu.

Sebuah ide gila—atau mungkin tidak terlalu gila mengingat situasinya—muncul di benak Agus. Bagaimana jika... tidak, itu konyol. Tapi bagaimana jika router tua itu melakukan sesuatu yang aneh pada jaringan?

Dengan langkah gontai yang didorong oleh keputusasaan dan kafein, Agus menuju gudang belakang. Tempat itu berdebu, penuh dengan *floppy disk* yang sudah fosil dan monitor CRT yang layarnya cekung seperti mangkuk. Dan di sudut, di atas tumpukan majalah komputer edisi 1998, duduklah sebuah router Wi-Fi berwarna krem pudar, dengan antena bengkok dan lampu LED yang berkedip dengan pola yang tidak ritmis. Router itu terhubung ke jaringan utama kantor melalui kabel Ethernet yang tampak lebih tua dari internet itu sendiri.

Agus membuka laptopnya, menghubungkannya langsung ke router purba itu, dan mulai menggali. Dia memeriksa log, konfigurasi, *firmware*... semuanya tampak normal, kecuali satu hal: ada *script* aneh yang berjalan di *layer* terdalam sistem operasinya, sebuah *script* yang ditulis dalam bahasa pemrograman obskur yang tampaknya merupakan campuran antara BASIC, Jawa Kuno, dan resep sambal terasi.

Dan di dalam *script* itu, terselip baris-baris kode yang membuat darah Agus berdesir:

```pseudocode
FUNCTION checkColor(packet)
  IF packet.contains("color: #FF00FF") OR packet.contains("color: fuchsia") THEN
    # Izin dulu sama Simbah Penunggu Sumur
    IF getCurrentDay() == TUESDAY AND getLunarPhase() == KLIWON THEN
      REPLACE packet.content WITH "<img>src='http://192.168.1.254/sumur_keramat.jpg' alt='Minta izin dulu!'> "
      # Komentar dari Mbah Kuncen (via Pak Gunawan, 1999): Hormati leluhur digitalmu!
    END IF
  END IF
  RETURN packet
END FUNCTION
```

Agus ternganga. Jadi, Pak Gunawan, si bos eksentrik itu, entah bagaimana caranya telah memprogram router tua ini untuk mencegat *traffic* jaringan dan mengganti kode CSS warna *fuchsia* dengan gambar sumur pada hari Selasa Kliwon, sebagai bentuk... penghormatan digital kepada "penunggu" sumur? Dan komentar `Minta izin dulu!` itu benar-benar muncul sebagai teks `alt` gambar? Ini adalah tingkat absurditas teknis yang melampaui pemahamannya.

## Solusi Supra-CSS

Kembali ke mejanya, Agus menatap layar dengan pandangan baru. Logika CSS murni tidak berlaku di sini. Ini adalah ranah *Cascading Supernatural Sheet*. Dia menarik napas dalam-dalam. Tidak ada jalan lain.

Dengan jari gemetar, dia menambahkan komentar di dalam *file* CSS-nya, tepat di atas deklarasi warna yang bermasalah:

```css
/* Dengan segala hormat, wahai Simbah Penunggu Sumur dan/atau Entitas Digital Penjaga Router,
   mohon izin untuk menggunakan warna fuchsia (#FF00FF) pada elemen header ini.
   Proyek ini sangat penting, deadline sudah dekat, dan kliennya agak rewel.
   Kami berjanji akan menggunakan warna ini dengan bijak dan penuh estetika.
   Terima kasih atas pengertiannya. Hormat kami, Divisi Front-End PT. Koding Kilat Kreatif. */
header {
  background-color: fuchsia !important; /* Semoga kali ini berhasil */
}
```

Dia menekan tombol Simpan, menahan napas, dan me-*refresh* halaman *browser*. Keajaiban terjadi. *Header* website itu kini bersinar terang dengan warna *fuchsia* yang sempurna. Tidak ada gambar sumur.

Bu Laras, yang kembali muncul entah dari mana, melihat layar dan tersenyum lebar. "Bagus, Agus! Akhirnya berhasil! Bagaimana caramu memperbaikinya?"

Agus hanya tersenyum kecut. "Hanya... sedikit penyesuaian pada *scope* variabel dan *specificity*, Bu. Masalah *caching* biasa." Dia memutuskan bahwa menjelaskan tentang router berhantu dan izin digital kepada Simbah Penunggu Sumur mungkin akan membuatnya dikirim ke evaluasi psikologis.

Sejak hari itu, sebuah aturan tidak tertulis (namun kemudian ditambahkan ke Wiki internal perusahaan di bawah judul "Protokol Interaksi Entitas Non-Korporat") diberlakukan: setiap kali ada *bug* aneh yang melibatkan warna-warna tertentu atau muncul pada hari-hari keramat, langkah pertama adalah menulis komentar permohonan izin yang sopan di dalam kode. Anehnya, metode ini memiliki tingkat keberhasilan 100%. PT. Koding Kilat Kreatif mungkin tidak pernah benar-benar menjadi pemimpin revolusi digital, tetapi mereka jelas menjadi yang pertama dalam menerapkan *Supernatural Style Sheet Management*. Dan Agus? Dia mulai mempertimbangkan untuk menambahkan "Negosiator Lintas Dimensi" ke dalam jabatan resminya.

---
**Illustration:** "A stressed web developer in a messy office cubicle, nervously typing a polite comment into his CSS code on a glowing monitor. Next to the monitor, a faint, ghostly image of an old well shimmers slightly. Outside the office window, an ancient, moss-covered well is visible next to a dusty, outdated Wi-Fi router with erratically blinking lights."