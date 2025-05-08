# Revolusi Dunia Mulai dari CSS dan HTML

### Sebuah Keajaiban Bernama "Class"

Hari itu, dunia berada di ambang kehancuran. Bukan karena asteroid, bukan juga karena robot yang memberontak, tetapi karena... presentasi PowerPoint yang sangat jelek. Ya, konferensi internasional yang mempertemukan pemimpin-pemimpin dunia berubah menjadi ajang kebingungan setelah slide-slide yang tampil dipenuhi oleh Comic Sans, warna-warna neon yang berlawanan, dan layout yang lebih mirip dengan peta harta karun abad ke-15. Para pemimpin dunia mulai saling menuduh sabotase, dan ketegangan meningkat. Perang nuklir tampak seperti solusi yang lebih sederhana dibandingkan harus memahami presentasi itu.

Di tengah kekacauan itu, seorang pemrogram biasa bernama Andi duduk di kafe lokal dengan laptopnya. Andi terkenal sebagai orang yang bisa menyelamatkan situasi dengan kode-kode CSS ajaibnya, walau ia lebih sering menggunakannya untuk membuat situs fanclub kucingnya lebih mengilap. Kali ini, dia menghadapi tantangan yang lebih besar: bagaimana caranya menyelamatkan dunia hanya dengan CSS dan HTML.

### Masalah Besar: Layout Dunia

Setelah menonton siaran langsung konferensi yang kacau itu, Andi menghela napas panjang. "Masalahnya jelas," gumamnya sambil menyesap kopi. "Dunia ini membutuhkan *layout*." Dunia, layaknya halaman web, memiliki elemen-elemen yang bertabrakan. Negara-negara adalah divisi-divisi terpisah. Tetapi tidak ada satu pun yang memiliki *container* yang jelas. Semua melayang-layang seperti float yang lupa diberi `clear`.

Andi membuka laptopnya dan mulai merancang rencana. Pertama-tama, dia memutuskan bahwa dunia membutuhkan *CSS reset*. "Kita mulai dari nol," katanya sambil mengetikkan:

```css
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}
```

Dunia saat ini penuh dengan margin berlebihan: margin kesenjangan ekonomi, margin sosial, dan margin "kenapa kursi pesawat ekonomi selalu sempit?" Dengan mengatur ulang semuanya, Andi yakin bahwa kita bisa mulai dengan lembaran baru.

### Memilih Warna yang Damai

Langkah berikutnya adalah memilih palet warna yang menyenangkan. "Tidak ada lagi warna neon yang menusuk mata," ujarnya. Dia menetapkan bahwa dunia akan menggunakan skema warna pastel yang ramah mata. Warna hijau lembut untuk lingkungan, biru tenang untuk samudra, dan kuning hangat untuk matahari. Dia menambahkan aturan ini ke CSS globalnya:

```css
:root {
  --primary-color: #A9D6E5; /* biru pastel */
  --secondary-color: #FDE2E4; /* merah muda lembut */
  --accent-color: #FFCB77; /* kuning pastel */
}
body {
  background-color: var(--primary-color);
  color: #333;
  font-family: Arial, sans-serif;
}
```

Dengan palet warna ini, Andi yakin bahwa perselisihan antar negara bisa berkurang. Lagipula, siapa yang bisa marah ketika semuanya terlihat seperti kafe hipster yang terlalu mahal?

### *Flexbox* untuk Harmoni Global

"Masalah terbesar dunia ini adalah distribusi yang tidak seimbang," pikir Andi. "Kekayaan, sumber daya, bahkan WiFi—semuanya tidak terdistribusi dengan baik." Dia menyadari bahwa solusinya ada di Flexbox. Dengan CSS Flexbox, elemen-elemen bisa diatur untuk saling menyesuaikan secara proporsional.

```css
.container {
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
}
```

Dia membayangkan dunia sebagai sebuah *container* besar, dengan negara-negara sebagai elemen-elemen yang berada di dalamnya. Dengan `justify-content: space-between`, negara-negara tidak akan berebut tempat; mereka akan memiliki ruang yang adil untuk berkembang. Tidak ada lagi tumpukan sumber daya di satu sisi dunia sementara sisi lainnya kekurangan.

Lebih penting lagi, dia menambahkan `align-items: center`. Ini adalah pengingat bahwa, terlepas dari perbedaan, semua negara berada di tingkat yang sama dan harus bekerja bersama.

### Animasi untuk Diplomasi

Andi menyadari bahwa salah satu masalah diplomasi adalah kurangnya komunikasi yang menarik. Semua orang berbicara dengan nada monoton yang membuat orang ingin tidur. Maka, dia memutuskan untuk menambahkan animasi CSS ke pidato diplomatik.

```css
@keyframes shake-hands {
  0% { transform: rotate(0deg); }
  25% { transform: rotate(10deg); }
  50% { transform: rotate(-10deg); }
  100% { transform: rotate(0deg); }
}
.handshake {
  animation: shake-hands 1s infinite;
}
```

Dengan animasi ini, setiap kali para pemimpin dunia berjabat tangan, mereka akan terlihat seperti sedang benar-benar menikmati momen tersebut, meskipun kenyataannya mereka berusaha untuk tidak saling menjatuhkan. "Kadang, ilusi persatuan lebih baik daripada tidak ada persatuan sama sekali," pikir Andi.

### HTML yang Menghubungkan Segalanya

Tentu saja, CSS tidak akan berguna tanpa HTML sebagai tulang punggungnya. Maka, Andi merancang HTML sederhana untuk konferensi dunia:

```html
<div class="container">
  <div class="country">Negara A</div>
  <div class="country">Negara B</div>
  <div class="country">Negara C</div>
</div>
```

Setiap negara adalah satu div, dan semuanya berada di dalam *container* global. Dengan ini, Andi menciptakan struktur yang memungkinkan CSS-nya bekerja dengan sempurna.

### Kesimpulan: Dunia yang Tertata

Andi mengunggah kode CSS dan HTML-nya ke server global dan menunggu. Dalam beberapa detik, keajaiban terjadi. Negara-negara mulai bekerja sama untuk menciptakan harmoni. Konflik berubah menjadi kolaborasi, dan dunia menjadi tempat yang lebih baik.

Di akhir hari, Andi menutup laptopnya dan kembali menyeruput kopi. Dia tahu bahwa pekerjaannya belum selesai. Tetapi setidaknya, untuk saat ini, dia telah membuktikan bahwa CSS bukan hanya untuk situs web—itu juga bisa menyelamatkan dunia.

---

**Ilustration:** "a quirky programmer with glasses and a laptop, sitting in a cozy café while colorful CSS code floats magically around him, and world leaders in suits are smiling and happily shaking hands in pastel-colored backgrounds."