# Regulasi Rona Ruang Resep

## Prolog Bermasalah di Apotek Algoritma

Barnaby Buttercup (nama yang disesalinya setiap kali harus menyebutkannya di tempat umum, yang mana sering terjadi karena ia tipe orang yang mudah sakit) berdiri di depan konter Apotek Algoritma Dinamis dengan kening berkerut. Bukan karena sakit kepalanya—meskipun itu cukup parah untuk membuatnya rela mengantre di antara robot pembersih lantai yang berdengung agresif dan hologram iklan obat batuk yang menyanyi opera—tetapi karena tatapan kosong apoteker di hadapannya.

Apoteker itu, seorang pria bernama Tuan Suparman yang tampak lelah seolah baru saja bergulat dengan seekor badak yang mencoba menjelaskan teori string, menatap layar komputernya dengan intensitas seorang ahli bedah saraf yang sedang menangani kasus pelik melibatkan sendok teh dan otak presiden.

"Ada masalah, Tuan?" tanya Barnaby, suaranya sedikit serak. Sakit kepalanya mulai berdenyut seirama dengungan robot pembersih.

Tuan Suparman menghela napas panjang, suara yang terdengar seperti ban kempes di tengah gurun. "Masalahnya bukan pada resep Anda, Tuan Buttercup. Resepnya valid, dosisnya sesuai standar Kementerian Kesehatan Seksi Tata Letak Visual. Masalahnya... masalahnya ada pada *styling* kapsulnya."

Barnaby mengerjap. "Styling? Maksud Anda... warna?"

"Oh, kalau saja semudah itu," desah Tuan Suparman, menggosok pelipisnya. "Ini lebih kompleks. Sistem Verifikasi Visual Internal—kami biasa menyebutnya 'Si Mata Juling Digital'—menandai kapsul parasetamol generik Anda karena properti `border-radius` yang tidak konsisten."

Sakit kepala Barnaby tiba-tiba terasa sekunder dibandingkan kebingungan absolut yang kini menguasai otaknya. "`Border-radius`? Bukankah itu... istilah untuk sudut melengkung di website?"

"Tepat sekali!" seru Tuan Suparman, sedikit terlalu antusias. "Menurut stylesheet `standar_kapsul_aman_v3.1.4_final_revisi_lagi.css` yang baru dirilis subuh tadi, setiap kapsul parasetamol generik ukuran 500mg harus memiliki `border-radius: 4px !important;`. Nah, batch yang kami punya ini, setelah dipindai oleh laser mikrometrik kami, rata-rata hanya 3.8px di satu sisi dan 4.1px di sisi lain. Ini pelanggaran serius terhadap Pasal 7 Ayat 2b tentang Keseragaman Estetika Farmasi."

Barnaby menatap kosong. "Tapi... itu kan cuma kapsul obat? Yang penting isinya, kan? Saya cuma butuh pereda sakit kepala, bukan pajangan meja."

"Ah, Tuan Buttercup," kata Tuan Suparman dengan nada menggurui yang lembut, seolah menjelaskan relativitas umum pada seekor hamster. "Anda tidak mengerti. Konsistensi visual adalah kunci kepercayaan konsumen. Bagaimana pasien bisa percaya pada khasiat obat jika presentasi visualnya saja sudah *cacat rendering*? Itu bisa menimbulkan keraguan, kecemasan, bahkan mungkin efek plasebo negatif! Bayangkan jika tombol 'Beli Sekarang' di situs belanja favorit Anda miring sedikit? Anda pasti ragu untuk mengkliknya, bukan?"

"Saya mungkin akan tetap mengkliknya jika saya benar-benar butuh barang itu," gumam Barnaby, meskipun tidak yakin lagi. Logika Tuan Suparman mulai merusak persepsinya tentang dunia.

## Debugging Dosis dan Dilema Desain

"Jadi, apa solusinya?" tanya Barnaby, putus asa. "Apakah saya harus menunggu batch baru dengan `border-radius` yang benar? Atau ada... patch?"

Tuan Suparman menggeleng. "Batch baru baru datang minggu depan. Dan tidak ada 'patch' untuk kapsul fisik, Tuan. Ini bukan software. Tapi," matanya berbinar sedikit, "kita bisa mencoba melakukan *override* manual pada sistem. Saya butuh akses *root* ke profil kapsul ini."

Ia mulai mengetik dengan kecepatan panik di keyboard virtual yang melayang di udara. Kode-kode aneh berhamburan di layar:

```css
.kapsul#parasetamol-generik-500mg-batch7B {
  /* Original CSS - Flagged by StyleGuard 5000 */
  /* border-radius: 3.8px 4.1px 3.8px 4.1px; */ /* Violation! */
  background-color: #ffffff;
  color: #000000; /* Teks internal, tak terlihat tapi harus ada */
  padding: 2px 5px; /* Toleransi internal */
  margin: auto; /* Posisi di blister pack */

  /* Attempting Override */
  border-radius: 4px !important; /* Force uniform radius */
  box-shadow: 0 0 1px rgba(0, 128, 0, 0.5); /* Indikator override manual */
}
```

"Apa yang Anda lakukan?" tanya Barnaby, ngeri membayangkan kapsulnya akan memiliki bayangan hijau berpendar.

"Saya mencoba menerapkan *inline style* darurat untuk menipu validator," gumam Tuan Suparman. "Tapi Si Mata Juling ini pintar. Dia bisa mendeteksi inkonsistensi fisik meskipun metadatanya sudah diubah. Ah, sial! Gagal lagi! Dia bilang `Computed physical dimensions do not match declared CSS properties. Error code: 404 - Pill Not Found (Visually)`."

Robot pembersih lantai menabrak kaki Barnaby, berdengung seolah mengejek. Hologram iklan obat batuk mencapai nada tinggi yang memekakkan telinga. Sakit kepala Barnaby terasa seperti ada orkestra simfoni yang memainkan lagu heavy metal di dalam tengkoraknya.

"Baiklah," kata Barnaby, menyerah. "Ada obat lain? Apa saja? Obat batuk sirup? Tablet hisap? Plester demam? Saya tidak peduli lagi dengan `border-radius`-nya."

Tuan Suparman memeriksa lagi komputernya. "Hmm, sirup obat batuk rasa anggur ini baru saja di-flag karena gradasi warnanya tidak sesuai dengan spesifikasi `linear-gradient(135deg, #8a2be2, #e6e6fa)` yang ditetapkan. Terlalu ungu di bagian bawah." Ia menunjuk ke sebotol sirup ungu pekat. "Tablet hisap rasa mint... oh, ini menarik. Ternyata properti `text-shadow` pada logo emboss-nya tidak memiliki `blur-radius` yang cukup. Dan plester demam... tunggu sebentar..."

Ia terdiam, menatap layar dengan ekspresi aneh. Campuran antara kaget, geli, dan sedikit ngeri.

## Pengungkapan Padding dan Plot Twist Primer

"Ada apa?" tanya Barnaby, takut mendengar jawaban.

Tuan Suparman menatap Barnaby. "Plester demam ini... tidak di-flag. Lolos semua validasi CSS. Sempurna. `background-image: url('cooling_gel_pattern.svg');`, `opacity: 0.9;`, bahkan `hover-effect` saat disentuh... semuanya sesuai standar."

"Bagus! Saya ambil itu!" seru Barnaby lega.

"Tapi..." Tuan Suparman ragu-ragu. "Menurut log sistem, plester demam ini sebenarnya produk yang sama sekali berbeda. Ini adalah prototipe gagal dari Divisi Pengembangan Antarmuka Kuliner Departemen Pertahanan."

"Maksudnya?"

"Ini bukan plester demam, Tuan Buttercup. Ini adalah 'Antarmuka Nutrisi Taktis Sekali Pakai'. Seharusnya ini ditempel di dahi tentara untuk memberikan dosis kafein dan gula darurat langsung ke aliran darah melalui pori-pori kulit, sambil menampilkan data vital palsu di permukaannya untuk menipu sensor musuh."

Barnaby mundur selangkah. "Jadi... kalau saya pakai ini untuk sakit kepala saya..."

"Secara teknis," kata Tuan Suparman, membaca deskripsi produk dengan cepat, "ini mungkin bisa meredakan sakit kepala Anda karena dosis kafeinnya tinggi. Tapi efek sampingnya termasuk halusinasi visual minor tentang diagram flowchart, keinginan tak terkendali untuk melakukan push-up, dan kemungkinan kulit dahi Anda akan menampilkan iklan pop-up selama beberapa jam setelah dilepas."

Hening sejenak di apotek, hanya terganggu oleh dengungan robot pembersih dan nada terakhir dari opera obat batuk.

"Saya... saya pikir saya pulang saja," kata Barnaby pelan. "Mungkin sakit kepala saya akan hilang kalau saya tidur."

"Pilihan bijak," angguk Tuan Suparman. "Pastikan posisi tidur Anda sesuai dengan panduan ergonomi `sleep_posture_v2.css`, ya? Untuk menghindari `margin` yang tidak perlu pada tulang belakang."

Barnaby berbalik dan berjalan keluar secepat mungkin, bahkan tidak peduli lagi ketika robot pembersih lantai kembali menabrak kakinya. Di luar, ia menarik napas dalam-dalam, mencoba memproses absurditas yang baru saja dialaminya. Ia memutuskan, sakit kepala atau tidak, ia akan menghindari apotek itu dan mungkin semua hal yang berhubungan dengan CSS untuk selamanya. Meskipun ia samar-samar bertanya-tanya apakah bantal di rumahnya memiliki `padding` yang sesuai standar.

---
**Illustration:** "A pharmacist in a slightly futuristic but cluttered pharmacy frantically typing CSS code onto a floating virtual screen, trying to 'debug' a single, ordinary-looking medicine capsule resting on a high-tech scanner pad, while a bewildered customer with a headache looks on in disbelief. Add a small, aggressive cleaning robot bumping into the customer's leg."