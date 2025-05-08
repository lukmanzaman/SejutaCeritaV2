# Algoritma Penggandaan Kertas Berbasis Gaya

## Perkenalan dengan Mesin Salin Generasi Berikutnya (Yang Seharusnya Tidak Pernah Ada)

Bambang menatap mesin fotokopi baru di sudut kantor, MX-Hyperion 7000-CascadeMaster, dengan perasaan campur aduk antara kekaguman teknologi dan firasat buruk yang mendalam, seperti saat pertama kali mencoba makan durian sambil naik roller coaster. Mesin itu bukan sekadar pengganda dokumen biasa. Brosurnya, yang dicetak dengan huruf sangat kecil dan jargon yang membingungkan, mengklaim bahwa mesin ini adalah "Solusi Sinergis Terintegrasi untuk Manajemen Dokumen Fisik dengan Paradigma Penataan Visual Digital". Terjemahan bebasnya: mesin ini mencoba menerapkan aturan CSS pada kertas fotokopian.

Hari itu, Bambang mendapat tugas sederhana dari Pak Hardiman, manajer divisi yang terkenal karena antusiasmenya pada teknologi baru sama besarnya dengan ketidakpahamannya tentang cara kerjanya. "Bambang," kata Pak Hardiman sambil menyerahkan selembar kertas A4 berisi diagram alur kerja yang tampak seperti peta sirkuit Formula 1 yang digambar oleh laba-laba mabuk, "Tolong salin ini dua puluh kali. Pastikan tata letaknya *responsif* dan *elegan*."

Bambang mengerutkan kening. "Responsif, Pak? Ini kan kertas?"

"Justru itu!" seru Pak Hardiman, matanya berbinar. "MX-Hyperion ini bisa! Dia punya fitur *Cascading Style Sheets* untuk dokumen fisik. Revolusioner! Katanya bisa otomatis mengatur *padding*, *margin*, bahkan *float* elemen di kertas. Pastikan diagram itu ada di `div` utama, ya. Dan pakai *font* 'Roboto Condensed', ukuran `11pt`, `line-height` 1.5. Jangan lupa `border-radius` 5px untuk sudut-sudut kotaknya."

Bambang merasa otaknya mulai mengalami `error 404: logic not found`. "Pak, ini... kertas. Saya tinggal taruh di atas kaca, tekan tombol hijau, selesai."

"Ah, pemikiran lama!" cibir Pak Hardiman. "Kita harus *disruptif*! Ikuti manualnya saja. Ada di laci ketiga meja resepsionis, di bawah tumpukan formulir cuti yang belum disetujui sejak tahun lalu."

## Petualangan di Dunia Sintaks Kertas

Manual MX-Hyperion 7000-CascadeMaster setebal kamus Oxford, ditulis dalam bahasa yang tampaknya merupakan campuran antara Swahili teknis dan instruksi perakitan furnitur Swedia yang diterjemahkan bolak-balik melalui Google Translate sebanyak tujuh kali. Bab pertama berjudul: "Memahami DOM (Document Object Model) Kertas Anda: Sebuah Pengantar Ontologis".

Setelah tiga jam yang terasa seperti tiga dekade, Bambang berhasil menemukan bagian yang relevan: "Implementasi Aturan Gaya Kaskade pada Substrat Selulosa". Di sana tertulis instruksi yang membingungkan:
1.  Masukkan dokumen asli ke *feeder*.
2.  Akses panel kontrol sentuh (resolusi 800x600, sayangnya tidak mendukung *pinch-to-zoom*).
3.  Navigasi ke menu `Styling > Physical Cascade`.
4.  Masukkan aturan CSS Anda menggunakan *keyboard* virtual QWERTY berukuran mikro. Pastikan sintaks benar; mesin ini *case-sensitive* dan tidak toleran terhadap titik koma yang hilang. Kesalahan sintaks akan menghasilkan `Error 502: Bad Gateway to Paper Dimension`.
5.  Tentukan *selector* target (misal: `#mainDiagram`, `.importantNote`, `p.caption`). Mesin akan mencoba "mengidentifikasi" elemen-elemen ini pada dokumen fisik menggunakan algoritma pengenalan pola yang akurasinya, menurut catatan kaki, "bervariasi tergantung pada fase bulan dan tingkat kafein operator".
6.  Tekan `Render & Copy`. Berdoalah.

Bambang mencoba memasukkan instruksi Pak Hardiman:
```css
#mainDiagram {
  font-family: 'Roboto Condensed', sans-serif;
  font-size: 11pt;
  line-height: 1.5;
  padding: 10px;
  margin: 15px auto; /* Mesin ini mencoba 'memusatkan' diagram di kertas */
}

.boxElement {
  border: 1px solid #333;
  border-radius: 5px;
  float: left; /* Ini akan menjadi bencana */
  width: 30%; /* Persentase dari apa? Lebar kertas? Imajinasi? */
}
```
Ia menekan `Render & Copy`. Mesin berderak, berdengung, lalu mengeluarkan suara seperti kucing tersedak bola rambut. Hasilnya keluar: selembar kertas kosong dengan satu titik hitam kecil di sudut kiri atas dan catatan samar di bagian bawah: `Warning: Float property resulted in content escaping the primary container viewport (physical paper). Element '.boxElement' has been rendered off-page. Consider using Flexbox or Grid for better layout control.`

"Flexbox di kertas?" gumam Bambang, merasa kewarasannya mulai menipis seperti tinta printer murahan.

## Debugging Dokumen Fisik

Upaya kedua, Bambang menghapus properti `float` dan `width`. Hasilnya lebih baik, tapi `border-radius` membuat sudut kotak diagram menjadi lingkaran sempurna, mengubah diagram alur kerja menjadi koleksi titik-titik aneh. `Padding` membuat teks di dalam kotak menyusut hingga perlu mikroskop untuk membacanya. `Margin: auto` tampaknya diinterpretasikan mesin sebagai perintah untuk mencetak diagram secara acak di suatu tempat di separuh bagian bawah kertas.

Upaya ketiga, ia mencoba menyederhanakan:
```css
body { /* Menganggap seluruh kertas sebagai body */
  font-family: 'Arial', sans-serif;
  font-size: 12pt;
}
```
Mesin berdengung lagi, kali ini mengeluarkan selembar kertas yang seluruhnya hitam pekat. Pesan error: `Fatal Error: Attempted to apply global style to undefined root element. Paper lacks a <body> tag. Please wrap your content appropriately.`

Bambang hampir menyerah. Ia melirik dokumen asli Pak Hardiman, yang kini tergeletak di meja samping mesin, ternoda oleh tumpahan kopi pagi tadi. Noda kopi itu membentuk pola abstrak yang aneh di sekitar salah satu kotak diagram.

Tiba-tiba, sebuah ide gila terlintas. Mungkin... mungkin mesin ini tidak membaca teks atau gambar, tapi... pola? Bagaimana jika `selector`-nya bukan `#mainDiagram` tapi sesuatu yang lebih literal? Ia kembali ke panel kontrol, menghapus semua CSS, dan mengetik:
```css
.coffeeStainPattern {
  border: 5px dotted #8B4513; /* Warna coklat kopi */
  transform: rotate(7deg); /* Perkiraan kemiringan noda */
}
```
Ia memasukkan dokumen asli yang bernoda kopi itu. Ia menekan `Render & Copy`.

Mesin bergetar hebat. Lampu-lampunya berkedip liar. Terdengar suara mirip orkestra simfoni yang sedang menyetem alat musik di dalam kaleng biskuit. Lalu, keajaiban terjadi.

Dua puluh lembar salinan keluar dengan sempurna. Diagram alur kerja tercetak jelas, rapi, proporsional. Tidak ada sudut melingkar, tidak ada teks mengambang, tidak ada halaman hitam. Hanya salinan yang bersih dan akurat. Bahkan, entah bagaimana, noda kopi di dokumen asli pun ikut tersalin dengan sempurna di setiap lembar, lengkap dengan `border` putus-putus berwarna coklat dan sedikit rotasi 7 derajat.

Pak Hardiman datang memeriksanya. "Luar biasa, Bambang!" serunya, sama sekali tidak memperhatikan noda kopi artistik yang kini menghiasi setiap salinan. "Lihat, kan? Teknologi CSS untuk kertas! Efisien! Elegan! Responsif!"

Bambang hanya bisa tersenyum tipis. Ia baru saja berhasil men-debug selembar kertas fotokopian menggunakan noda kopi sebagai *CSS selector*. Ia memutuskan tidak akan memasukkan keahlian baru ini ke dalam CV-nya. Mungkin lebih baik ia mulai mencari pekerjaan di bidang yang lebih waras. Seperti, misalnya, menjadi pawang ubur-ubur darat.

---
**Illustration:** "A frazzled office worker wearing a slightly askew tie, desperately typing CSS code onto the tiny touchscreen of a ridiculously complex, futuristic photocopier. The photocopier has far too many buttons and blinking lights. A piece of paper is coming out of the machine, completely black except for a small error message symbol in the corner. Nearby, another piece of paper with a complicated diagram has a prominent, coffee stain shaped like a question mark. The overall style is cartoonish and absurdly bureaucratic."