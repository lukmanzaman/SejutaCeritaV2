# Hierarki Visual Koridor Ketujuh

## Perintah yang Membingungkan dan Secangkir Teh Hangat

Barnaby Klipping menatap memo di tangannya dengan intensitas yang biasanya hanya diperuntukkan bagi teka-teki silang tingkat dewa atau label komposisi makanan ringan yang mencurigakan. Memo itu singkat, padat, dan ditulis dengan jenis huruf yang seolah-olah dirancang khusus untuk menimbulkan migrain: *Times New Roman*, ukuran 11.5 – ukuran yang jelas-jelas dipilih oleh seseorang yang ingin terlihat resmi tapi diam-diam membenci dunia. Isinya berbunyi: "Barnaby, tolong tata ulang foto-foto orang penting di dinding lobi utama. Gunakan CSS. Segera. Tertanda, P. Winarso."

"CSS?" gumam Barnaby pada cangkir tehnya, yang seperti biasa, tidak menjawab. Barnaby bekerja di Departemen Koordinasi Estetika dan Pemeliharaan Ruang Publik (DKEPRP), sebuah entitas birokrasi yang keberadaannya sering dipertanyakan bahkan oleh pegawainya sendiri. Tugas utamanya adalah memastikan bahwa segala sesuatu di gedung pemerintahan itu terlihat... *ada*. Tidak harus bagus, tidak harus fungsional, yang penting ada dan tercatat dalam formulir rangkap tujuh.

Masalahnya, Barnaby tahu persis apa itu CSS. Cascading Style Sheets. Bahasa yang digunakan untuk mendandani halaman web agar tidak terlihat seperti dokumen teks dari tahun 1993. Dia menghabiskan akhir pekannya membuat situs web pribadi untuk koleksi tutup botol langka miliknya, lengkap dengan animasi *hover* yang canggih dan *layout* responsif. Tapi CSS... untuk dinding? Dinding fisik yang terbuat dari bata, semen, dan lapisan cat berwarna krem pucat yang membosankan?

Dia berjalan ragu ke lobi utama, sebuah ruangan luas yang didominasi oleh keheningan dan bau samar disinfektan. Di salah satu dinding, tergantung serangkaian foto berbingkai emas—wajah-wajah kaku para mantan direktur, pendiri departemen yang fotonya tampak lebih tua dari konsep departemen itu sendiri, dan beberapa orang tak dikenal yang mungkin penting suatu masa, atau mungkin hanya kerabat jauh petugas kebersihan yang kebetulan punya bingkai bagus. Mereka semua menatap lurus ke depan dengan ekspresi campuran antara kebosanan abadi dan sedikit gangguan pencernaan. Inilah kanvasnya.

## Implementasi Sintaks pada Benda Padat

"Baiklah," kata Barnaby pada dinding, "Mari kita mulai dengan *selector*." Dia mengamati foto-foto itu. Ada Pak Broto (Direktur 1978-1985), Ibu Endang (Kepala Bagian Tata Usaha Legendaris), dan patung perunggu kecil berbentuk burung hantu yang entah kenapa ikut difoto dan dibingkai (mungkin dianggap 'orang penting' di kalangan unggas).

"Setiap foto adalah sebuah *element*," pikirnya. "Mungkin `<div class='foto-penting'>`? Atau lebih spesifik, `<img id='pak-broto' class='mantan-direktur era-orde-baru'>`?" Dia mengeluarkan meteran gulung dan mulai mengukur bingkai pertama. "Lebar: 300... piksel? Centimeter? Inci? Memo tidak spesifik." Dia memutuskan menggunakan satuan baru: Satuan Dinding Arbitrer (SDA). Jadi, lebar foto Pak Broto adalah 42 SDA.

Masalah berikutnya: bagaimana menerapkan *style*? Dia tidak bisa begitu saja mengetik kode di udara. Dia mencoba membisikkan perintah ke dinding: `"#pak-broto { margin-left: 20px; }"` Dinding tidak merespons, yang sejujurnya tidak terlalu mengejutkan.

Muncul Sudirman, petugas kebersihan senior yang telah melihat lebih banyak keanehan di gedung itu daripada jumlah debu yang pernah ia sapu. "Pagi, Mas Barnaby. Ngobrol sama tembok lagi?"

"Saya sedang menerapkan CSS, Pak Dirman," jawab Barnaby serius, sambil mencoba menempelkan secarik kertas bertuliskan `float: left;` ke bingkai foto Ibu Endang. Kertas itu langsung jatuh.

"Oh, Ce-Es-Es," kata Sudirman manggut-manggut, seolah paham. "Yang buat internet itu, kan? Biar tulisannya warna-warni?"

"Tepat! Tapi Ibu Puspita ingin saya menggunakannya di sini." Barnaby menunjuk dinding dengan putus asa. "Bagaimana cara membuat foto Pak Broto ini punya `position: absolute;` relatif terhadap dinding lobi (`<div id='lobby-utama'>`)?"

Sudirman berpikir sejenak, menggaruk dagunya. "Kalau mau dipindah, ya dipaku saja di tempat baru, Mas. Pakai paku beton."

"Tapi itu tidak *scalable*! Bagaimana kalau resolusi dindingnya berubah? Atau kalau kita mau menambahkan *media query* untuk tampilan 'malam hari'?" protes Barnaby.

Sudirman hanya mengangkat bahu. "Kalau malam ya gelap, Mas. Fotonya jadi nggak kelihatan. Otomatis itu, nggak perlu Ce-Es-Es."

## Konflik Styling dan Debugging Fisik

Barnaby mengabaikan saran pragmatis Sudirman. Dia harus mengikuti memo. Dia mencoba pendekatan lain. Mungkin dia harus mendefinisikan *stylesheet* eksternal? Dia mengambil papan tulis kecil dari ruang rapat, menuliskan beberapa aturan CSS:

```css
.foto-penting {
  border: 2px solid gold; /* Sudah ada, bagus */
  box-shadow: 5px 5px 10px rgba(0,0,0,0.2); /* Bagaimana cara membuat bayangan fisik?! */
  transition: transform 0.3s ease-in-out; /* Mungkin kalau digoyang? */
}

#pak-broto {
  z-index: 10; /* Harus di atas yang lain! */
}

.mantan-direktur:hover {
  transform: scale(1.1); /* Apakah ini berarti saya harus mengganti bingkainya dengan yang lebih besar saat disentuh? */
}
```

Dia menatap papan tulis itu, lalu ke dinding. Tidak ada yang terjadi. Mungkin ada *bug*? Dia mulai 'menginspeksi elemen' dengan kaca pembesar, mencari kemungkinan kesalahan sintaks pada tekstur cat atau retakan halus di dinding. Sudirman hanya menggelengkan kepala dan melanjutkan menyapu, sesekali melirik Barnaby yang kini mencoba menekan-nekan bingkai foto sambil bergumam, "Kenapa *hover effect*-nya tidak jalan?"

Saat itulah Ibu Puspita Winarso muncul, berjalan dengan langkah cepat dan aura seseorang yang sangat sibuk dan tidak punya waktu untuk omong kosong—terutama omong kosong yang melibatkan pegawainya berlutut di depan dinding sambil memegang kaca pembesar.

"Barnaby! Apa yang kamu lakukan? Kenapa foto-foto ini masih berantakan?" tanyanya, nada suaranya setajam sudut siku-siku.

Barnaby berdiri tegak, sedikit panik. "Saya sedang mencoba menerapkan CSS sesuai instruksi, Bu! Tapi ada masalah *rendering*. Dinding ini sepertinya tidak kompatibel dengan *engine* Gecko atau WebKit. Mungkin kita perlu *polyfill*?"

Ibu Puspita memijat pelipisnya. "CSS? Maksud saya itu Cara Susun Standar! Prosedur nomor 7B/SK/1988! Ada di lemari arsip paling belakang, rak ketiga dari bawah, di belakang tumpukan formulir cuti tahunan!"

Barnaby terdiam. Cara Susun Standar? Prosedur kuno dari zaman ketika komputer masih sebesar lemari es dan internet hanyalah impian para akademisi berkacamata tebal?

"Prosedur itu mengharuskan foto direktur utama diletakkan di tengah, paling atas," lanjut Ibu Puspita, menunjuk ke sebuah titik kosong di dinding. "Lalu mantan direktur diurutkan berdasarkan masa jabatan, dari kiri ke kanan. Kepala bagian di baris bawah. Simpel!"

"Jadi... bukan `display: flex; justify-content: center; align-items: center;`?" tanya Barnaby lemah.

"Bukan! Pakai paku dan waterpas, Barnaby! Paku dan waterpas!" seru Ibu Puspita sebelum berbalik dan pergi, meninggalkan Barnaby termangu di depan dinding yang tetap diam membisu, sama sekali tidak terpengaruh oleh pergolakan sintaksis yang baru saja terjadi.

Sudirman mendekat lagi. "Sudah saya bilang, Mas. Paku saja."

Barnaby menghela napas panjang. Dia mengambil palu dan sekotak paku dari laci mejanya. Mungkin, pikirnya, terkadang solusi paling elegan bukanlah kode yang rumit, melainkan sepotong logam runcing yang dipukul dengan benar. Meskipun, dia masih penasaran bagaimana cara menerapkan `border-radius` pada bingkai persegi. Mungkin dengan amplas? Itu proyek untuk lain waktu.

---
**Illustration:** "A bewildered office worker, Barnaby, wearing slightly askew glasses, is on his knees in a bland office lobby, holding a magnifying glass up to a plain wall covered in crookedly hung portraits of serious-looking people in ornate frames. Next to him is a small whiteboard displaying CSS code like `#pak-broto { z-index: 10; }`. A janitor, Sudirman, leans on his broom nearby, looking utterly perplexed. The overall style is slightly cartoony and absurd."