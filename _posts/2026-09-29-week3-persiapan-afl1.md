---
title: "Week 3: Pemantapan Materi & Kisi-Kisi AFL 1"
date: 2026-09-29 09:00:00 +0800
categories: [Calculus, Journaling]
tags: [afl-1, komposisi-fungsi, invers-fungsi, limit]
math: true
---

## Pembuka
 
Pada minggu ketiga, kegiatan perkuliahan difokuskan pada pengulangan materi yang telah dipelajari selama dua minggu sebelumnya. Pembahasan ini dilakukan sebagai persiapan menghadapi **Assessment for Learning 1 (AFL 1)**. Dalam pertemuan tersebut, dosen memberikan kisi-kisi ujian sekaligus membahas beberapa contoh soal yang mencakup komposisi fungsi, invers fungsi, limit bentuk tak tentu, serta limit fungsi bersyarat.
 
## Peta Materi Ujian (AFL 1)
 
AFL 1 terdiri dari lima soal uraian dengan bobot penilaian sebesar 20% untuk setiap soal.
 
| Nomor | Topik | Apa yang Diuji |
|---|---|---|
| 1 | Komposisi dan Domain Fungsi | Mencari daerah asal dari $(f \circ g)(x)$ |
| 2 | Invers Fungsi Komposisi | Mencari $(f \circ g)^{-1}(k)$ sekaligus memastikan nilainya ada |
| 3 | Menelusuri Fungsi dari Komposisi | Menghitung $f^{-1}(k)$ berbekal $g(x)$ dan $(g \circ f)(x)$ |
| 4 | Limit Aljabar Tak Tentu | Memadukan faktorisasi dengan rasionalisasi akar |
| 5 | Limit Fungsi Bersyarat (*Piecewise*) | Mencari konstanta $a$ dan $b$ supaya limit dua arahnya ada |
 
## Kemampuan yang Harus Dikuasai
 
1. Merangkai $(f \circ g)(x) = f(g(x))$ dengan urutan yang benar.
2. Menelusuri *domain* fungsi gabungan dengan memperhatikan isi akar ($\geq 0$), penyebut ($\neq 0$), dan batasan milik fungsi bagian dalam.
3. Mencari rumus atau nilai invers dengan mengolah persamaan $y = f(x)$.
4. Menuntaskan bentuk $\frac{0}{0}$ lewat pemfaktoran maupun perkalian sekawan.
5. Memanfaatkan syarat $\lim\limits_{x \to a^-} f(x) = \lim\limits_{x \to a^+} f(x)$ untuk mengungkap parameter yang belum diketahui.
 
## Bedah Latihan Kisi-Kisi (Paket B)
 
### Soal 1: Daerah Asal Fungsi Komposisi
 
Diketahui $f(x) = \dfrac{x-4}{2x+1}$ dan $g(x) = \sqrt{3x+6}$. Bila $h(x) = (f \circ g)(x)$, di manakah $h(x)$ terdefinisi?
 
<details><summary>Lihat Penyelesaian</summary>
 
Mulailah dengan menyusun $h(x)$:
 
$$h(x) = f(g(x)) = \frac{\sqrt{3x+6} - 4}{2\sqrt{3x+6} + 1}$$
 
Ada dua hal yang perlu dicek agar hasilnya real:
1. **Isi akar:** $3x + 6 \geq 0 \implies 3x \geq -6 \implies x \geq -2$.
2. **Penyebut:** $2\sqrt{3x+6} + 1 \neq 0$.
 
Saat $x \geq -2$, nilai $\sqrt{3x+6}$ tidak mungkin negatif. Artinya, $2\sqrt{3x+6} + 1$ paling kecil bernilai $1$, sehingga **mustahil menjadi nol**.
 
**Kesimpulan:** Satu-satunya pembatas domain $h(x)$ adalah syarat akar:
 
$$D_h = \{x \in \mathbb{R} \mid x \geq -2\} = [-2, \infty)$$
 
*Perlu diwaspadai:* Jangan langsung mengkuadratkan $2\sqrt{3x+6} + 1 = 0$. Cara itu memunculkan solusi semu (*extraneous root*) $x = -\frac{23}{12}$, padahal asalnya dari persamaan yang tidak mungkin, yaitu $\sqrt{3x+6} = -\frac{1}{2}$.
</details>
 
### Soal 2: Membalik Hasil Komposisi
 
Diberikan $f(x) = \dfrac{2x+5}{x-3}$ ($x \neq 3$) serta $g(x) = 3x + 1$. Jika $h(x) = (f \circ g)(x)$, berapakah $h^{-1}(2)$?
 
<details><summary>Lihat Penyelesaian</summary>
 
Bentuk dulu fungsi gabungannya:
 
$$h(x) = f(3x + 1) = \frac{2(3x + 1) + 5}{(3x + 1) - 3} = \frac{6x + 7}{3x - 2}$$
 
Mencari $h^{-1}(2)$ sama artinya dengan mencari $x$ yang membuat $h(x) = 2$:
 
$$\frac{6x + 7}{3x - 2} = 2 \implies 6x + 7 = 6x - 4 \implies 7 = -4$$
 
Hasilnya pernyataan yang jelas salah, sehingga **tidak ada bilangan real $x$** yang memenuhi. Pada grafik, $y = 2$ adalah asimtot datar $h(x)$, jadi angka $2$ tidak termasuk *range* fungsi tersebut.
 
**Kesimpulan:** $h^{-1}(2)$ **tidak terdefinisi**.
</details>
 
### Soal 3: Melacak $f(x)$ lalu Membaliknya
 
Diketahui $g(x) = \dfrac{2x-1}{x+2}$ dan $(g \circ f)(x) = \dfrac{x+5}{2x-1}$. Carilah $f^{-1}(3)$.
 
<details><summary>Lihat Penyelesaian</summary>
 
Anggap $u = f(x)$, sehingga $g(u) = \dfrac{x+5}{2x-1}$:
 
$$\frac{2u - 1}{u + 2} = \frac{x + 5}{2x - 1}$$
 
Kalikan silang supaya $u$ bisa dipisahkan:
 
$$(2u - 1)(2x - 1) = (x + 5)(u + 2)$$
 
$$4ux - 2u - 2x + 1 = ux + 2x + 5u + 10$$
 
Kumpulkan semua suku ber-$u$ di sebelah kiri:
 
$$4ux - ux - 2u - 5u = 2x + 2x + 10 - 1$$
 
$$u(3x - 7) = 4x + 9 \implies f(x) = \frac{4x + 9}{3x - 7}$$
 
Untuk memperoleh $f^{-1}(3)$, selesaikan $f(x) = 3$:
 
$$\frac{4x + 9}{3x - 7} = 3 \implies 4x + 9 = 9x - 21 \implies 5x = 30 \implies x = 6$$
 
**Kesimpulan:** $f^{-1}(3) = 6$.
</details>
 
### Soal 4: Dua Teknik Limit dalam Satu Soal
 
Tentukan $\lim\limits_{x \to 16} \left[ \dfrac{x^2-256}{x-16} + \dfrac{\sqrt{x+9}-5}{x-16} \right]$.
 
<details><summary>Lihat Penyelesaian</summary>
 
Berkat sifat penjumlahan limit, kedua suku bisa dikerjakan sendiri-sendiri.
 
* **Suku Pertama (Faktorisasi):**
 
$$\lim_{x \to 16} \frac{x^2 - 256}{x - 16} = \lim_{x \to 16} \frac{(x - 16)(x + 16)}{x - 16} = 16 + 16 = 32$$
 
* **Suku Kedua (Sekawan):**
 
$$\lim_{x \to 16} \frac{\sqrt{x+9} - 5}{x - 16} \cdot \frac{\sqrt{x+9} + 5}{\sqrt{x+9} + 5} = \lim_{x \to 16} \frac{(x + 9) - 25}{(x - 16)(\sqrt{x+9} + 5)} = \lim_{x \to 16} \frac{1}{\sqrt{x+9} + 5} = \frac{1}{\sqrt{25} + 5} = \frac{1}{10}$$
 
**Kesimpulan:** Totalnya $32 + \dfrac{1}{10} = \dfrac{321}{10} = 32{,}1$.
</details>
 
### Soal 5: Mencari Konstanta pada Fungsi Bersyarat
 
Perhatikan fungsi berikut:
 
$$f(x) = \begin{cases} \dfrac{x^2-16}{x-4}, & x < 4 \\ ax + b, & 4 \leq x < 6 \\ \dfrac{x^2-36}{x-6} + 5, & x \geq 6 \end{cases}$$
 
Jika $\lim\limits_{x \to 4} f(x)$ dan $\lim\limits_{x \to 6} f(x)$ sama-sama ada, berapakah $a + b$?
 
<details><summary>Lihat Penyelesaian</summary>
 
Kuncinya, di setiap titik sambungan limit kiri dan limit kanan harus bertemu.
 
1. **Di sekitar $x = 4$:**
   * Dari kiri: $\lim\limits_{x \to 4^-} \dfrac{(x - 4)(x + 4)}{x - 4} = 4 + 4 = 8$
   * Dari kanan: $\lim\limits_{x \to 4^+} (ax + b) = 4a + b$
   * Persamaan (1): $4a + b = 8$
 
2. **Di sekitar $x = 6$:**
   * Dari kiri: $\lim\limits_{x \to 6^-} (ax + b) = 6a + b$
   * Dari kanan: $\lim\limits_{x \to 6^+} \left(\dfrac{(x - 6)(x + 6)}{x - 6} + 5\right) = (6 + 6) + 5 = 17$
   * Persamaan (2): $6a + b = 17$
 
3. **Selesaikan dengan Eliminasi:**
   Persamaan (2) dikurangi Persamaan (1):
 
   $$(6a + b) - (4a + b) = 17 - 8 \implies 2a = 9 \implies a = \frac{9}{2}$$
 
   Masukkan $a = \frac{9}{2}$ ke Persamaan (1):
 
   $$4\left(\frac{9}{2}\right) + b = 8 \implies 18 + b = 8 \implies b = -10$$
 
**Kesimpulan:** $a + b = \dfrac{9}{2} - 10 = -\dfrac{11}{2}$.
</details>
 
## Rekam Jejak di Kelas
 
Foto-foto ini diambil saat membahas domain komposisi dan invers komposisi dalam sesi persiapan ujian:
 
![Pembahasan domain fungsi komposisi di kelas](/assets/images/week3_1.jpeg)
 
![Pembahasan invers fungsi komposisi di papan tulis](/assets/images/week3_2.jpeg)
 
## Refleksi
 
Kegiatan pengulangan materi sebelum AFL 1 membuat saya menyadari bahwa kalkulus tidak hanya membutuhkan kemampuan melakukan perhitungan aljabar, tetapi juga pemahaman terhadap alasan di balik setiap langkah penyelesaian. Melalui soal pertama dan kedua, saya belajar untuk lebih teliti dalam memeriksa apakah hasil perhitungan sesuai dengan ketentuan matematika. Sebagai contoh, nilai dari akar kuadrat tidak mungkin negatif, sehingga pemahaman tersebut membantu saya menghindari kesalahan dalam menentukan solusi. Saya juga semakin memahami bahwa nilai yang menjadi asimtot horizontal tidak selalu termasuk dalam daerah hasil suatu fungsi.
 