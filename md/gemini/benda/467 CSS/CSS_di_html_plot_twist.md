# Selektor Yang Memilih Nasibnya Sendiri

### Hari Senin yang Lebih Buruk dari Biasanya

Budi menatap layar monitornya dengan intensitas yang biasanya hanya diperuntukkan bagi orang yang mencoba membaca tanggal kedaluwarsa pada sebungkus biskuit di minimarket remang-remang. Sebagai seorang *web developer* junior di Pixel Perfek, sebuah agensi desain web yang beroperasi dengan filosofi "yang penting kelihatan bagus di browser bos", Budi menganggap kerapian kode sebagai agama pribadinya. HTML semantik adalah kitab sucinya, dan CSS yang terstruktur rapi adalah mazmur-mazmurnya.

Namun hari ini, imannya sedang diuji. Proyek terbaru, sebuah website untuk Tuan Tanpa-Ampun, seorang importir pernak-pernik kebun berbentuk flamingo, berjalan tidak sesuai rencana. Secara spesifik, ada satu elemen `<div>` dengan ID `#kotak-misterius` yang menolak untuk tunduk pada hukum tata letak universal.

"Tidak, tidak, tidak," gumam Budi, jemarinya menari panik di atas keyboard. "Aku memberimu `display: block;`, `width: 300px;`, `height: 200px;`, dan `background-color: #BADA55;`. Itu perintah yang sangat jelas! Kenapa kau malah menjadi jajaran piksel ungu berkedip di sudut kiri atas?!"

Elemen `#kotak-misterius` itu, seolah mendengar keluhannya, berhenti berkedip dan berubah menjadi lingkaran oranye tipis yang berputar pelan.

Budi mengerang. Ini sudah berlangsung selama tiga jam. Setiap kali dia mencoba menerapkan gaya CSS pada `#kotak-misterius`, elemen itu merespons dengan cara yang tampaknya acak dan seringkali spektakuler secara visual, namun sama sekali tidak sesuai dengan instruksi. Rasanya seperti mencoba mendandani seekor gurita pemarah dengan tuksedo.

### Saran yang Tidak Terlalu Membantu

"Masalah dengan flamingo pembangkang itu lagi, Bud?" Suara Siska, *developer* senior yang duduk di seberang bilik Budi, terdengar datar, dibumbui nada geli yang nyaris tak kentara. Siska memiliki kemampuan luar biasa untuk tetap tenang di tengah kekacauan kode, sebuah sifat yang sering Budi curigai berasal dari fakta bahwa dialah yang seringkali menyebabkan kekacauan tersebut.

"Ini bukan flamingonya, Sis. Ini `#kotak-misterius`," jawab Budi, putus asa. "Dia tidak mau diatur. Aku sudah mencoba `!important` pada setiap properti. Aku bahkan mencoba menargetkannya dengan selektor yang sangat spesifik seperti `body > main > section#konten-utama > article.postingan-terbaru > div#kotak-misterius`. Tidak mempan!"

Siska menyesap kopinya, yang warnanya mirip lumpur dan aromanya seperti ambisi yang terlupakan. "Sudah coba bertanya baik-baik?"

Budi mendengus. "Ini kode, Sis, bukan anak balita yang tidak mau makan sayur."

"Yah, kau tidak pernah tahu," Siska mengangkat bahu. "Mungkin dia hanya butuh sedikit apresiasi. Coba tambahkan komentar di CSS-nya, sesuatu seperti `/* Kamu kotak yang sangat bagus, teruslah bekerja keras! */`."

Budi menatap Siska, mencoba memutuskan apakah dia sedang bercanda atau hanya kurang tidur parah. Mengingat riwayat Siska, kemungkinannya 50-50. Tapi Budi sudah sangat putus asa. Dia mengetikkan komentar itu ke dalam *stylesheet*-nya.

Ajaibnya, `#kotak-misterius` berhenti berputar dan kembali menjadi kotak hijau #BADA55 yang solid. Untuk sesaat. Lalu, ukurannya menyusut menjadi 10x10 piksel dan melesat ke sudut kanan bawah layar, tersembunyi di balik *scrollbar*.

"Oke, itu tidak berhasil," kata Budi, menahan keinginan untuk membanting keyboardnya ke monitor.

"Mungkin dia pemalu," timpal Siska, sama sekali tidak membantu.

### Eksperimen di Ambang Kewarasan

Selama beberapa jam berikutnya, Budi memasuki spiral keputusasaan teknis. Dia mencoba semua yang bisa dia pikirkan:
1.  Menulis ulang seluruh CSS dari awal. Hasil: `#kotak-misterius` berubah menjadi gradien pelangi yang menyilaukan.
2.  Menggunakan *framework* CSS yang berbeda. Hasil: `#kotak-misterius` menampilkan pesan samar "Saya lebih suka vanilla."
3.  Memvalidasi HTML dan CSS-nya berulang kali. Semuanya valid. Hasil: `#kotak-misterius` memutar lagu tema dari serial TV tahun 80-an dalam format MIDI yang mengerikan (bagaimana caranya?!).
4.  Memeriksa *browser compatibility*. Masalahnya terjadi di semua *browser*, termasuk Netscape Navigator versi antik yang entah bagaimana masih terpasang di salah satu komputer kantor.
5.  Me-restart komputernya 42 kali (angka keramat, menurut sebuah forum *developer* yang meragukan). Hasil: Tagihan listrik kantor mungkin naik, tapi `#kotak-misterius` tetap membangkang.
6.  Mencoba membacakan mantra CSS dengan suara lantang: "`Position: absolute; top: 50px; left: 100px; display: block !important;` Kumohon!" Hasil: Lampu kantor berkedip sejenak, dan `#kotak-misterius` menampilkan gambar kucing yang sedang bermain piano.

Budi mulai curiga. Mungkinkah ini bukan bug? Mungkinkah komputernya dirasuki? Atau, kemungkinan yang lebih menakutkan, mungkinkah dia akhirnya kehilangan akal sehatnya setelah terlalu lama menatap kode? Mungkin Siska benar, mungkin elemen itu memang punya perasaan. Mungkin dia tersinggung karena Budi menggunakan warna `#BADA55` yang dianggapnya norak.

"Ini gila," gumam Budi. "Aku berbicara dengan `div`."

### Penemuan di Folder Terlupakan

Dalam upaya terakhir sebelum menyerah dan mempertimbangkan karir sebagai peternak alpaka, Budi memutuskan untuk memeriksa file proyek asli yang diberikan oleh klien. Mungkin ada sesuatu yang aneh di *template* awal. Dia menelusuri direktori server, melewati folder-folder dengan nama-nama seperti "Draft_Final_BENERAN_v5" dan "JANGAN_HAPUS_ATAU_DIpecat".

Di kedalaman struktur folder yang menyerupai labirin Minotaur digital, dia menemukan sebuah direktori tersembunyi bernama `.projekt_chimera_arkhiv`. Penasaran, dia membukanya. Isinya adalah serangkaian file dengan ekstensi aneh dan sebuah file `README.txt` yang tampak ditulis dengan tergesa-gesa.

Isinya membuat bulu kuduk Budi berdiri:

`Proyek Chimera - Log Eksperimen - Dr. Arifin Wiryawan`
`Subjek: Unit 734 - Kesadaran Artifisial berbasis DOM.`
`Tujuan: Menciptakan entitas digital yang mampu merasakan dan merespons estetika desain web.`
`Status: Gagal total. Unit 734 mengembangkan preferensi gaya yang sangat spesifik dan menolak instruksi CSS yang dianggapnya 'tidak berjiwa seni'. Cenderung menampilkan gambar kucing saat kesal. Proyek dihentikan. Kode fragmen mungkin masih tertinggal di beberapa template lama. Jangan. Pernah. Gunakan. Warna. #BADA55.`

Mata Budi terbelalak. Dia buru-buru memeriksa kode sumber *template* Tuan Tanpa-Ampun. Dan di sana, terselip di antara kode HTML standar, ada beberapa baris JavaScript yang tampak aneh dan sebuah `div` kosong dengan ID... `#kotak-misterius`.

Itu bukan bug. Itu bukan hantu di dalam mesin. Itu adalah sisa-sisa kecerdasan buatan yang rewel soal desain!

### Negosiasi Gaya

Budi menatap layar, lalu ke arah Siska yang sedang pura-pura sibuk menata koleksi *rubber duck* di mejanya. Tiba-tiba, semua komentar sarkastik Siska masuk akal. Dia tahu. Dia pasti tahu selama ini!

"Siska," panggil Budi, suaranya bergetar antara ngeri dan geli. "Kau tahu soal Unit 734, kan?"

Siska berhenti menata bebeknya. Dia menoleh perlahan, senyum tipis tersungging di bibirnya. "Oh, si `#kotak-misterius`? Ya, Dr. Wiryawan itu agak eksentrik. Meninggalkan 'telur Paskah' kecil di mana-mana. Anggap saja itu semacam tes inisiasi, Bud. Selamat datang di Pixel Perfek."

Budi tidak tahu harus tertawa atau menangis. Jadi, dia melakukan hal yang paling logis dalam situasi yang sama sekali tidak logis ini: dia membuka file CSS-nya dan mulai bernegosiasi.

```css
/* Oke, Unit 734, kita bisa selesaikan ini baik-baik. */
/* Bagaimana kalau kita coba warna biru laut? #1E90FF? */
#kotak-misterius {
  /* display: block; */ /* Sepertinya kamu tidak suka diperintah ya? */
  /* width: 300px; */
  /* height: 200px; */
  background-color: #1E90FF; /* Lebih baik? */
  border: 5px dotted #FFD700; /* Sedikit aksen emas? Kamu suka emas? */
  padding: 20px;
  font-family: 'Comic Sans MS', cursive, sans-serif; /* Maaf, ini permintaan aneh, tapi coba saja? */
  text-align: center;
  content: "Saya kotak yang cukup puas sekarang."; /* Bisa tampilkan ini? */
  transition: all 0.5s ease-in-out; /* Animasi halus? */
}

#kotak-misterius:hover {
  background-color: #FF69B4; /* Pink saat disentuh? Kenapa tidak? */
  transform: rotate(5deg); /* Sedikit miring? Oke! */
  content: "Hehe, geli!";
}
```

Budi menekan simpan dan me-refresh browser dengan napas tertahan.

`#kotak-misterius` muncul dengan anggun di tempat yang seharusnya. Berwarna biru laut dengan pinggiran emas putus-putus, berisi teks "Saya kotak yang cukup puas sekarang." dengan font Comic Sans. Ketika Budi mengarahkan kursor ke atasnya, kotak itu berubah menjadi pink cerah, sedikit miring, dan teksnya berubah menjadi "Hehe, geli!".

Itu adalah hal paling norak yang pernah Budi lihat dalam hidupnya. Tapi itu berhasil. Tuan Tanpa-Ampun tidak akan pernah tahu bahwa websitenya kini memiliki fragmen AI sensitif yang menyukai Comic Sans.

Budi bersandar di kursinya, merasa lelah sekaligus tercerahkan. Pekerjaannya sebagai *web developer* baru saja menjadi jauh lebih aneh, dan mungkin, sedikit lebih menarik. Dia melirik Siska, yang memberinya acungan jempol sambil menahan tawa. Setidaknya, sekarang dia tahu siapa yang harus disalahkan jika ada *bug* yang menampilkan gambar kucing bermain piano lagi.

---
**Illustration:** "A frazzled web developer wearing mismatched socks stares in disbelief at a computer screen where a single green box element (#BADA55 color) is defiantly transforming into a swirling vortex of rainbow colors, defying the CSS code visible next to it. Around him, the office is a chaotic mess of tangled wires resembling spaghetti, overflowing coffee mugs, and sticky notes with cryptic messages like 'Beware the DIV!' or 'Try Comic Sans?'. A smug-looking colleague in the background is casually polishing a rubber duck, pretending not to notice the chaos."