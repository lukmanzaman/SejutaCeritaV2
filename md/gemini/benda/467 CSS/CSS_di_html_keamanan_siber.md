# Kekacauan Kode Warna Fuchsia di Departemen Awan

### CSS Bukan Senjata, Biasanya

Barnaby Puttering menatap layar komputernya dengan intensitas yang biasanya hanya diperuntukkan bagi orang yang mencoba mengingat di mana mereka meletakkan kunci mobil atau makna kehidupan itu sendiri. Dalam kasus Barnaby, objek perenungannya jauh lebih fana namun terasa sama pentingnya: sebuah elemen `<div>` yang bersikeras menolak untuk sejajar sempurna dengan elemen `<span>` di sebelahnya pada halaman web Departemen Klasifikasi Pola Awan Kumulonimbus (DKPAK). Pekerjaannya, secara teori, adalah membuat informasi penting mengenai klasifikasi awan dapat diakses oleh... yah, Barnaby tidak yakin siapa sebenarnya target audiensnya. Mungkin sesama pengamat awan? Atau pilot yang kebetulan sedang bosan?

Masalahnya adalah CSS. Cascading Style Sheets. Rangkaian aturan yang seharusnya membawa keteraturan dan keindahan pada kekacauan HTML, namun hari ini terasa lebih seperti pemberontakan gaya terorganisir. Barnaby menghela napas, jemarinya melayang di atas keyboard, bersiap untuk mencoba kombinasi `margin`, `padding`, dan properti `flexbox` yang ke-73. "Mungkin jika aku menambahkan `z-index: -999` pada span itu..." gumamnya, tahu betul itu tidak akan berhasil tapi kehabisan ide waras.

### Alarm Siber dan Ancaman Kedipan Mata

Pintu kantornya terbuka dengan dobrakan yang membuat tumpukan kertas berisi diagram awan cirrus berguguran seperti salju prematur. Brenda Higglebottom, Koordinator Keamanan dan Kesejahteraan Antar-divisi (sebuah jabatan yang diciptakan setelah insiden tumpahnya kopi di server utama tahun lalu), berdiri di ambang pintu dengan napas terengah dan mata melebar penuh kepanikan strategis.

"Barnaby! Kode Fuchsia! Aku ulangi, KODE FUCHSIA!" seru Brenda, melambaikan sebuah map berwarna fuchsia yang tampak mencurigakan.

Barnaby mengerjap. "Kode Fuchsia? Bukankah itu warna untuk... insiden tumpahan teh chamomile di ruang istirahat?"

"ITU SEBELUM REVISI PROTOKOL KEAMANAN SIBER Q3!" balas Brenda, suaranya naik satu oktaf. "Ini ancaman siber tingkat tinggi! Seseorang... sesuatu... mencoba menyuntikkan *tag* `<blink>` yang tidak sah ke dalam halaman daftar staf DKPAK!"

Barnaby memproses informasi itu. Tag `<blink>`. Elemen HTML usang yang membuat teks berkedip-kedip menyebalkan, sudah tidak didukung oleh peramban modern selama bertahun-tahun. "Tag `<blink>`?" tanyanya hati-hati. "Brenda, itu kan..."

"Jangan remehkan ini, Barnaby!" potong Brenda, mencondongkan tubuh ke depan seolah berbagi rahasia negara. "Intelijen kami—maksudku, laporan otomatis dari sistem pemantauan jaringan yang baru dipasang kemarin—menunjukkan ini adalah serangan psikologis terkoordinasi! Mereka mencoba menimbulkan disorientasi visual massal! Mungkin bahkan memicu kejang pada staf yang sensitif terhadap kedipan!"

Barnaby menatap layar komputernya, lalu kembali ke Brenda. Staf DKPAK sebagian besar terdiri dari individu paruh baya yang antusiasme terbesarnya adalah menemukan bentuk awan yang menyerupai teko. Kemungkinan mereka mengalami kejang akibat tag `<blink>` terasa sama mustahilnya dengan awan kumulonimbus yang terbuat dari keju cheddar.

"Tapi... peramban modern tidak akan menampilkannya," ujar Barnaby pelan.

"Itulah kejeniusan jahat mereka!" sergah Brenda. "Mereka pasti menggunakan *teknologi retro-hacking* canggih untuk melewati filter peramban! Kita harus bertindak cepat! Departemen Keamanan Siber—maksudku, Kevin dari IT—menyarankan kita mematikan seluruh server."

"Kevin selalu menyarankan mematikan seluruh server," gumam Barnaby. "Tahun lalu dia menyarankan mematikan server untuk memperbaiki mesin kopi."

### Perang Gaya Dimulai

"Lupakan Kevin!" perintah Brenda. "Kau ahli CSS kami! Gunakan... gunakan *CSS Countermeasures*! Netralkan ancaman kedipan ini sebelum menyebar!" Dia mengucapkan "CSS Countermeasures" seolah itu adalah program senjata rahasia Pentagon.

Barnaby menghela napas lagi. Tidak ada yang namanya "CSS Countermeasures". Tapi dia tahu berdebat dengan Brenda saat Kode Fuchsia sedang aktif sama gunanya dengan mencoba memberi tahu angin untuk tidak bertiup. Dia kembali ke komputernya.

Pertama, dia mencoba solusi paling jelas: menambahkan aturan CSS global untuk menonaktifkan kedipan.

```css
blink {
  animation: none !important;
  text-decoration: none !important;
  display: inline !important; /* Mungkin mereka mencoba menyembunyikannya? */
}
```

Dia memuat ulang halaman daftar staf. Nama Dr. Penelope Nimbus, ahli awan stratus terkemuka, kini berkedip-kedip dengan semangat yang mengganggu. Aturan `!important` yang perkasa telah gagal.

"Bagaimana?!" pekik Brenda dari belakang bahunya.

"Mungkin... mungkin selektornya kurang spesifik," kata Barnaby, mulai berkeringat dingin. Dia mencoba selektor yang lebih gila:

```css
body #wrapper div.content table.staff-roster > tbody > tr:nth-child(3) > td.name span#rogue-element.blink-threat {
  animation-duration: 0s !important;
}
```

Hasilnya? Nama Dr. Nimbus kini berkedip lebih cepat, seolah mengejek usahanya.

"Ini lebih buruk dari yang kukira!" bisik Brenda. "Mereka pasti menggunakan *Cascading Style Sabotage*! Kevin!" teriaknya ke interkom. "Siapkan prosedur pemadaman internet skala penuh!"

"Tunggu!" cegah Barnaby, sebuah ide gila muncul di benaknya. Tag `<blink>` memang usang, tapi bagaimana jika... bagaimana jika sumbernya bukan peretas canggih, tapi sesuatu yang jauh lebih banal? Sesuatu yang begitu tua sehingga mengabaikan standar web modern sama sekali? Dia membuka *developer tools* peramban, mengabaikan peringatan Brenda tentang "membuka pintu belakang bagi peretas".

Dia menggali kode sumber halaman itu, melewati lapisan-lapisan `<div>` dan `<span>` yang ditambahkan selama bertahun-tahun oleh berbagai webmaster sementara. Dan di sana, tersembunyi di dalam skrip JavaScript inline yang tampaknya berasal dari zaman prasejarah internet (sekitar tahun 2003), dia menemukannya.

Sebuah fungsi bernama `highlightOverdueCloudReports()` yang entah bagaimana berjalan di halaman daftar staf. Fungsi ini seharusnya mengambil data dari sistem lain dan menambahkan gaya visual. Tapi ada kesalahan ketik fatal di dalamnya. Alih-alih menggunakan kelas CSS atau bahkan tag `<strong>`, seseorang telah mengetik `<bllink>`—dengan dua 'L'—di sekitar nama staf yang laporannya (mungkin) terlambat. Dan karena suatu alasan aneh, peramban kuno yang digunakan oleh skrip ini (atau logika aneh di dalamnya) menafsirkan `<bllink>` sebagai `<blink>`.

Dan sumber skrip itu? Bukan dari peretas internasional, tapi dari URL internal yang mengarah ke... Departemen Arsip Pola Hujan Gerimis (DAPHG).

### Solusi Anti-Klimaks dengan JavaScript

"Brenda," kata Barnaby pelan, menahan tawa histeris. "Ini bukan serangan siber."

"Apa maksudmu?" tanya Brenda curiga.

"Ini... ini adalah skrip otomatis dari Departemen Gerimis. Sepertinya ada salah ketik, dan skrip tua mereka entah bagaimana masih berjalan dan mengacaukan halaman kita."

Brenda tampak kecewa. "Jadi... tidak ada *retro-hacking*? Tidak ada perang siber?"

"Sepertinya tidak. Hanya... birokrasi digital yang buruk."

Untuk menghentikan kedipan itu, Barnaby tidak memerlukan CSS yang rumit atau mematikan internet. Dia hanya perlu menambahkan satu baris JavaScript sederhana di bagian atas halaman DKPAK:

```javascript
function highlightOverdueCloudReports() { /* Do nothing, override the bad function */ }
```

Dia memuat ulang halaman. Nama Dr. Penelope Nimbus kini tampil tenang dan tidak berkedip. Kedamaian visual telah kembali ke DKPAK.

Brenda berdeham. "Bagus sekali, Barnaby! Kau telah berhasil menetralisir ancaman dengan... uh... *Harmonisasi Skrip Lintas Platform*! Aku akan menurunkan status ke Kode Hijau Stabil. Laporan lengkap akan ada di mejamu besok pagi." Dia berbalik dan berjalan keluar, map fuchsia-nya sedikit terkulai.

Barnaby kembali menatap layar komputernya, pada elemen `<div>` dan `<span>` yang masih belum sejajar sempurna. Setidaknya, tidak ada lagi yang berkedip. Namun, sebuah email baru muncul di notifikasinya. Subjek: "URGENT: Permintaan Implementasi Font Comic Sans untuk Klasifikasi Awan Berbahaya". Barnaby menghela napas panjang. Perang gaya tidak pernah benar-benar berakhir.

---
**Illustration:** "A panicked office worker wearing a safety helmet (Brenda) dramatically points at a computer screen displaying a ridiculously large, blinking `<blink>` tag text, while another weary office worker (Barnaby) facepalms next to a tangled mess of ethernet cables shaped vaguely like a cloud. In the background, a server rack has a single 'OFF' button labeled 'Kevin's Solution'."