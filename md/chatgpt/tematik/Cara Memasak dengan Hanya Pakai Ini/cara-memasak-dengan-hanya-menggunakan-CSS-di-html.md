# Kursus Memasak HTML dan CSS di Dapur Teknologi

## Pendahuluan yang Penuh Harapan

Di suatu tempat di sudut dunia digital, seorang pengembang bernama Rangga sedang menghadapi tantangan terbesar dalam hidupnya. Tidak, bukan bug misterius yang merusak kode di tengah malam, tetapi fakta bahwa ia benar-benar gagal memasak telur mata sapi yang layak. Maka, seperti pengembang yang baik, ia memutuskan untuk menyelesaikan masalah ini dengan satu-satunya alat yang ia kuasai: HTML dan CSS.

“Jika saya bisa membuat sebuah situs web yang indah dengan CSS, mengapa tidak mencoba memasak dengan itu?” pikir Rangga sambil mengaduk kopi instan yang terlalu pahit—karena, tentu saja, ia juga lupa menambahkan gula. Ide ini, meskipun tampak tidak masuk akal, segera menjadi dasar dari eksperimen kuliner paling aneh dalam sejarah manusia (atau setidaknya dalam sejarah pengembang web).

---

## Menyusun Resep di HTML

Untuk memulai, Rangga menyiapkan file HTML sederhana. Ia menganggap bahwa jika ia bisa membuat struktur makanan serapi struktur kode, maka separuh pekerjaan sudah selesai. Di layar komputernya, ia mengetik:

```html
<div id="piring">
  <div class="bahan" id="telur"></div>
  <div class="bahan" id="tepung"></div>
  <div class="bahan" id="gula"></div>
</div>
```

HTML, seperti biasa, hanya menjadi wadah kosong. Seperti piring kosong di dunia nyata, ia hanya menunggu untuk diisi dengan sesuatu yang lebih menarik. Masalahnya adalah, bagaimana cara membuat telur dan tepung ini “memasak”? 

Rangga kemudian memutuskan untuk menambahkan CSS. Karena, seperti yang kita semua tahu, CSS adalah keajaiban dunia modern yang bisa mengubah kotak abu-abu membosankan menjadi sesuatu yang (setidaknya) terlihat menarik.

---

## Memasak dengan CSS: Filosofi Baru

Rangga membuka file CSS-nya, dan mulai menulis kode dengan semangat seorang juru masak Prancis yang memutuskan untuk menciptakan hidangan baru yang revolusioner. Ia memulainya dengan mendefinisikan “piring”.

```css
#piring {
  display: flex;
  justify-content: center;
  align-items: center;
  width: 500px;
  height: 500px;
  background-color: #ffffff;
  border-radius: 50%;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
}
```

Dengan CSS ini, piringnya terlihat sangat elegan—minimalis, putih, dan memiliki bayangan lembut yang membuatnya tampak seperti diambil langsung dari restoran bintang lima. Tapi, tentu saja, piring kosong tidak cukup untuk mengenyangkan perut.

Langkah selanjutnya adalah “memasak” telur. Rangga menganggap bahwa telur mata sapi adalah representasi sempurna dari lingkaran dengan lingkaran kecil di tengahnya. Jadi, ia menambahkan:

```css
#telur {
  width: 150px;
  height: 150px;
  background-color: #fffacd;
  border-radius: 50%;
  position: relative;
}

#telur::after {
  content: '';
  width: 50px;
  height: 50px;
  background-color: #ffcc00;
  border-radius: 50%;
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
}
```

Hasilnya? Sebuah telur mata sapi yang sempurna muncul di layar monitor. Meskipun, tentu saja, telur ini tidak bisa dimakan—kecuali jika Anda memiliki kemampuan untuk memakan piksel, yang, sejauh ini, belum pernah dibuktikan oleh sains.

---

## Panas yang Dikontrol dengan Media Query

Rangga sadar bahwa memasak memerlukan panas, dan sebagai pengembang web, ia tahu bahwa *media query* adalah cara terbaik untuk mensimulasikan perubahan suhu. Ia menambahkan kode berikut:

```css
@media (max-width: 600px) {
  #telur {
    background-color: #ffdead; /* Telur setengah matang */
  }
}

@media (max-width: 400px) {
  #telur {
    background-color: #ff4500; /* Telur gosong */
  }
}
```

Dengan ini, suhu “kompor” bisa dikontrol hanya dengan mengubah ukuran jendela browser. Jika jendela browser semakin kecil, telur akan berubah warna dari kuning pucat menjadi cokelat gosong. Ini adalah terobosan revolusioner dalam dunia kuliner digital.

---

## Tepung dan Gula: Elemen Dekorasi

Tentu saja, makanan tidak lengkap tanpa tepung dan gula. Untuk ini, Rangga memutuskan untuk menggunakan *CSS animations*, yang, seperti yang kita tahu, adalah cara terbaik untuk menciptakan efek visual yang memukau. Ia menambahkan:

```css
#tepung {
  width: 100px;
  height: 10px;
  background-color: #ffffff;
  animation: sprinkle 2s infinite;
}

#gula {
  width: 50px;
  height: 5px;
  background-color: #f5f5f5;
  animation: sprinkle 1s infinite;
}

@keyframes sprinkle {
  0% { transform: translateY(0); opacity: 1; }
  100% { transform: translateY(50px); opacity: 0; }
}
```

Tepung dan gula ini tampak seperti sedang ditaburkan secara artistik di atas telur, meskipun dalam kenyataannya, mereka hanya bergerak ke bawah dengan bantuan animasi sederhana.

---

## Kesimpulan yang Tidak Terduga

Ketika semua selesai, Rangga menatap layar komputernya dengan bangga. Ia telah menciptakan hidangan yang, meskipun tidak bisa dimakan, adalah karya seni yang luar biasa. Tentu saja, ia masih lapar, tetapi ia merasa bahwa ia telah mencapai sesuatu yang lebih besar: sebuah eksplorasi baru dalam dunia kuliner digital.

Sebagai langkah terakhir, ia mengunggah kode ini ke GitHub dan menamainya “CSS Culinary Art”. Dalam waktu singkat, proyek ini menjadi viral, dan pengembang di seluruh dunia mulai bereksperimen dengan “memasak” menggunakan HTML dan CSS. Meski tidak ada yang kenyang, mereka semua sepakat bahwa ini adalah latihan kreatif yang menyenangkan.

Dan dari situ, Rangga memutuskan untuk akhirnya memesan pizza. Karena, seperti yang kita tahu, tidak ada jumlah CSS yang bisa menggantikan rasa keju leleh di atas roti panggang hangat.

---

**Illustration:** "A quirky scene of a web developer in a chef hat, surrounded by computer monitors displaying beautifully styled CSS code, with imaginary food items rendered in pixel-perfect graphics on the screens, all while a pizza box sits unnoticed on the desk."