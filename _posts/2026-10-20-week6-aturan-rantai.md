---
title: "Week 6: Aturan Perkalian, Pembagian, dan Aturan Rantai (Chain Rule)"
date: 2026-10-20 09:00:00 +0800
categories: [Calculus, Journaling]
tags: [turunan, derivative, chain-rule, aturan-rantai]
math: true
---

## Pembuka

Pada minggu sebelumnya, kita sudah mempelajari cara menentukan turunan dari fungsi-fungsi sederhana. Memasuki minggu keenam, materi yang dibahas menjadi lebih kompleks. Kali ini kita akan mempelajari cara mencari turunan dari perkalian dua fungsi (*Product Rule*), pembagian dua fungsi (*Quotient Rule*), serta fungsi yang tersusun secara bertingkat. Untuk kasus fungsi bertingkat, kita menggunakan konsep utama yang disebut **Aturan Rantai (*Chain Rule*)**.

## 1. Mengingat Kembali Rumus Dasar, Perkalian, dan Pembagian

| Fungsi | Turunannya |
|---|---|
| $c$ (konstanta) | $0$ |
| $x$ | $1$ |
| $x^n$ | $nx^{n-1}$ |
| $cx^n$ | $cnx^{n-1}$ |

* **Saat Dua Fungsi Dikalikan (*Product Rule*):** Jika $y = u(x) \cdot v(x)$, maka:

$$y' = u'v + uv'$$

*Contoh:* $y = (x^2 + 1)(3x + 2)$. Ambil $u = x^2 + 1$ sehingga $u' = 2x$, serta $v = 3x + 2$ sehingga $v' = 3$:

$$y' = 2x(3x + 2) + (x^2 + 1)(3) = 6x^2 + 4x + 3x^2 + 3 = 9x^2 + 4x + 3$$

* **Saat Dua Fungsi Dibagi (*Quotient Rule*):** Jika $y = \dfrac{u(x)}{v(x)}$ dan $v(x) \neq 0$, maka:

$$y' = \frac{u'v - uv'}{v^2}$$

*Contoh:* $y = \dfrac{x^2 + 3}{x + 1}$. Ambil $u = x^2 + 3$ sehingga $u' = 2x$, serta $v = x + 1$ sehingga $v' = 1$:

$$y' = \frac{2x(x + 1) - (x^2 + 3)(1)}{(x + 1)^2} = \frac{x^2 + 2x - 3}{(x + 1)^2}$$

## 2. Kapan Aturan Pangkat Saja Tidak Cukup?

Rumus $nx^{n-1}$ berlaku bila yang dipangkatkan hanyalah $x$. Lain ceritanya dengan $y = (x^2 + 1)^5$. Di sini ada "isi", yaitu $x^2 + 1$, dan ada "bungkus", yaitu pangkat $(\cdot)^5$. Fungsi berlapis seperti ini membutuhkan **Aturan Rantai**.

## 3. Rumus Aturan Rantai

Untuk $y = f(g(x))$, turunkan bungkusnya, lalu kalikan dengan turunan isinya:

$$y' = f'(g(x)) \cdot g'(x)$$

Versi Leibniz, ketika $y$ bergantung pada $u$ dan $u$ bergantung pada $x$:

$$\frac{dy}{dx} = \frac{dy}{du} \cdot \frac{du}{dx}$$

**Tiga Langkah Praktis:**
1. Kenali mana fungsi luar dan mana fungsi dalam.
2. Turunkan bagian luar tanpa mengutak-atik isinya.
3. Kalikan dengan turunan isi tersebut.

## 4. Melihat Aturan Rantai Bekerja

* **Contoh A:** $y = (x^2 + 3)^4 \implies y' = 4(x^2 + 3)^3 \cdot (2x) = 8x(x^2 + 3)^3$
* **Contoh B:** $y = (3x^2 - 5)^6 \implies y' = 6(3x^2 - 5)^5 \cdot (6x) = 36x(3x^2 - 5)^5$
* **Contoh C:** $y = (2x^3 + x)^8 \implies y' = 8(2x^3 + x)^7 \cdot (6x^2 + 1)$

## 5. Ketika Lapisannya Lebih dari Dua

Caranya sama saja, hanya lebih panjang. Ibarat mengupas bawang, $y = \big((x^2 + 1)^3 + 5\big)^2$ dikerjakan dari kulit paling luar menuju intinya:

$$y' = \underbrace{2\big((x^2 + 1)^3 + 5\big)}_{\text{lapisan luar}} \cdot \underbrace{3(x^2 + 1)^2}_{\text{lapisan tengah}} \cdot \underbrace{(2x)}_{\text{lapisan dalam}} = 12x(x^2 + 1)^2\big((x^2 + 1)^3 + 5\big)$$

## 6. Dua Kekeliruan yang Sering Terjadi

* **Isinya lupa diturunkan:** Menulis turunan $(x^2 + 1)^5$ hanya sebagai $5(x^2 + 1)^4$ itu salah, karena faktor $2x$ dari bagian dalam belum ikut dikalikan.
* **Pecahan diturunkan atas dan bawah sendiri-sendiri:** Turunan $\dfrac{u}{v}$ bukan $\dfrac{u'}{v'}$. Yang benar adalah $\dfrac{u'v - uv'}{v^2}$.

## Latihan Terbimbing di Kelas

**Contoh 1: Tiga Lapis Sekaligus.** Turunkan $f(x) = \big((x + 3)^9 - 6\big)^{20}$.

*Jalan keluar:* Beri nama tiap lapisan, $b = x + 3$ dan $a = b^9 - 6$, sehingga $f = a^{20}$. Turunan masing-masing:

$$\frac{df}{da} = 20a^{19}, \qquad \frac{da}{db} = 9b^8, \qquad \frac{db}{dx} = 1$$

Lalu satukan lewat perkalian:

$$f'(x) = 20a^{19} \cdot 9b^8 \cdot 1 = 180\big((x + 3)^9 - 6\big)^{19}(x + 3)^8$$

**Contoh 2: Selisih Dua Pangkat.** Turunkan $f(x) = (x + 3)^9 - (x + 3)^{11}$.

*Jalan keluar:* Misalkan $a = x + 3$, maka $f = a^9 - a^{11}$:

$$f'(x) = (9a^8 - 11a^{10}) \cdot \frac{d}{dx}(x + 3) = \big(9(x + 3)^8 - 11(x + 3)^{10}\big) \cdot 1 = 9(x + 3)^8 - 11(x + 3)^{10}$$

**Contoh 3: Dalam Bentuk Komposisi.** Jika $g(x) = x + 1$ dan $f(y) = y^{30}$, tentukan turunan $h(x) = (f \circ g)(x)$.

*Jalan keluar:* Karena $h(x) = (x + 1)^{30}$, diperoleh:

$$h'(x) = 30(x + 1)^{29} \cdot 1 = 30(x + 1)^{29}$$

## Asah Kemampuan (Modul)

**1.** Carilah turunan $y = 5x^6$
<details><summary>Lihat Penyelesaian</summary>
Cukup dengan aturan pangkat: $y' = 5 \cdot 6x^5 = 30x^5$.
</details>

**2.** Carilah turunan $y = 4x^5 - 7x^2 + 3$
<details><summary>Lihat Penyelesaian</summary>
Kerjakan suku demi suku: $y' = 20x^4 - 14x$.
</details>

**3.** Carilah turunan $y = (x^2 + 2)(x + 5)$
<details><summary>Lihat Penyelesaian</summary>
Pakai aturan perkalian, dengan $u = x^2 + 2$ ($u' = 2x$) dan $v = x + 5$ ($v' = 1$):

$$y' = 2x(x + 5) + (x^2 + 2)(1) = 3x^2 + 10x + 2$$
</details>

**4.** Carilah turunan $y = \dfrac{x^2 + 4}{x + 2}$
<details><summary>Lihat Penyelesaian</summary>
Pakai aturan pembagian, dengan $u = x^2 + 4$ ($u' = 2x$) dan $v = x + 2$ ($v' = 1$):

$$y' = \frac{2x(x + 2) - (x^2 + 4)(1)}{(x + 2)^2} = \frac{x^2 + 4x - 4}{(x + 2)^2}$$
</details>

**5.** Carilah turunan $y = (x^2 + 1)^5$
<details><summary>Lihat Penyelesaian</summary>
Dengan aturan rantai: $y' = 5(x^2 + 1)^4 \cdot 2x = 10x(x^2 + 1)^4$.
</details>

**6.** Carilah turunan $y = (4x^3 - 1)^4$
<details><summary>Lihat Penyelesaian</summary>
Turunan luar dikali turunan dalam: $y' = 4(4x^3 - 1)^3 \cdot 12x^2 = 48x^2(4x^3 - 1)^3$.
</details>

**7.** Carilah turunan $y = (x^4 + x)^3$
<details><summary>Lihat Penyelesaian</summary>
Hasilnya $y' = 3(x^4 + x)^2 \cdot (4x^3 + 1)$.
</details>

**8.** Carilah turunan $y = \big((x^2 + 1)^2 + 3\big)^4$
<details><summary>Lihat Penyelesaian</summary>
Kupas ketiga lapisannya:

$$y' = 4\big((x^2 + 1)^2 + 3\big)^3 \cdot 2(x^2 + 1) \cdot 2x = 16x(x^2 + 1)\big((x^2 + 1)^2 + 3\big)^3$$
</details>

**9.** Carilah turunan $y = (5x^2 - 4)^7$
<details><summary>Lihat Penyelesaian</summary>
Dengan aturan rantai: $y' = 7(5x^2 - 4)^6 \cdot 10x = 70x(5x^2 - 4)^6$.
</details>

**10.** Carilah turunan $y = \left(\dfrac{x^2 - 1}{x + 1}\right)^3$
<details><summary>Lihat Penyelesaian</summary>
Rapikan dulu isinya. Untuk $x \neq -1$, $\dfrac{(x - 1)(x + 1)}{x + 1} = x - 1$. Jadi $y = (x - 1)^3$ dan $y' = 3(x - 1)^2$.
</details>

**Soal Tantangan.** Tanpa menguraikan pangkatnya, turunkan $y = \big((2x^2 + 1)^3 + 4\big)^5$.
<details><summary>Lihat Penyelesaian</summary>
Bergerak dari lapisan luar ke dalam:

$$y' = 5\big((2x^2 + 1)^3 + 4\big)^4 \cdot 3(2x^2 + 1)^2 \cdot 4x = 60x(2x^2 + 1)^2\big((2x^2 + 1)^3 + 4\big)^4$$
</details>

## Uji Pemahaman (Quiz Week 6)

**1. Jika $f(x) = (x^2 + 3)^4$, maka $f'(x)$ adalah . . .**
A. $4x(x^2+3)^3$ B. $8x(x^2+3)^3$ C. $8(x^2+3)^4$ D. $4x(x^2+3)^4$ E. $2x(x^2+3)^3$

<details><summary>Lihat Pembahasan</summary>
**Jawaban: B.**<br>
$f'(x) = 4(x^2 + 3)^3 \cdot 2x = 8x(x^2 + 3)^3$.
</details>

**2. Berapakah $\dfrac{dy}{dx}$ untuk $y = (3x^2 - 2x + 1)^5$?**
A. $5(3x^2-2x+1)^4$ B. $(6x-2)(3x^2-2x+1)^4$ C. $5(6x-2)(3x^2-2x+1)^4$ D. $(15x-10)(3x^2-2x+1)^4$ E. $10(3x^2-2x+1)^4$

<details><summary>Lihat Pembahasan</summary>
**Jawaban: C.**<br>
Bagian luar memberi $5(3x^2 - 2x + 1)^4$, sedangkan bagian dalam memberi $(6x - 2)$. Keduanya dikalikan.
</details>

**3. Untuk $f(x) = (2x^3 + x)^6$, bentuk $f'(x)$ yang benar ialah . . .**
A. $6(2x^3+x)^5$ B. $(6x^2+1)(2x^3+x)^5$ C. $6(6x^2+1)(2x^3+x)^5$ D. $(12x^2+1)(2x^3+x)^6$ E. $36x^2(2x^3+x)^5$

<details><summary>Lihat Pembahasan</summary>
**Jawaban: C.**<br>
$f'(x) = 6(2x^3 + x)^5 \cdot (6x^2 + 1)$.
</details>

**4. Tentukan turunan $y = (x^3 - 2x^2 + 4)^4$.**
A. $4(x^3-2x^2+4)^3$ B. $(3x^2-4x)(x^3-2x^2+4)^3$ C. $4(3x^2-4x)(x^3-2x^2+4)^3$ D. $(12x^2-8x)(x^3-2x^2+4)^4$ E. $4(3x^2-2x)(x^3-2x^2+4)^3$

<details><summary>Lihat Pembahasan</summary>
**Jawaban: C.**<br>
$y' = 4(x^3 - 2x^2 + 4)^3 \cdot (3x^2 - 4x)$.
</details>

**5. Turunan pertama dari $y = (2x^2 + 3x - 1)^3$ yaitu . . .**
A. $3(2x^2+3x-1)^2$ B. $(4x+3)(2x^2+3x-1)^2$ C. $3(4x+3)(2x^2+3x-1)^2$ D. $(12x+9)(2x^2+3x-1)^3$ E. $6(2x^2+3x-1)^2$

<details><summary>Lihat Pembahasan</summary>
**Jawaban: C.**<br>
$y' = 3(2x^2 + 3x - 1)^2 \cdot (4x + 3)$.
</details>

**6. Berapakah $y'$ jika $y = \big((x^2 + 1)^2 + 3\big)^4$?**
A. $4\big((x^2+1)^2+3\big)^3$ B. $8x(x^2+1)\big((x^2+1)^2+3\big)^3$ C. $16x(x^2+1)\big((x^2+1)^2+3\big)^3$ D. $16x(x^2+1)^2\big((x^2+1)^2+3\big)^3$ E. $8x\big((x^2+1)^2+3\big)^4$

<details><summary>Lihat Pembahasan</summary>
**Jawaban: C.**<br>
Kalikan ketiga lapisan: $4\big((x^2 + 1)^2 + 3\big)^3 \cdot 2(x^2 + 1) \cdot 2x = 16x(x^2 + 1)\big((x^2 + 1)^2 + 3\big)^3$.
</details>

**7. Hasil penurunan $y = \big((2x^2 + 1)^3 - 4x\big)^5$ adalah . . .**
A. $5\big((2x^2+1)^3-4x\big)^4$ B. $\big(12x(2x^2+1)^2-4\big)\big((2x^2+1)^3-4x\big)^4$ C. $5\big(12x(2x^2+1)^2-4\big)\big((2x^2+1)^3-4x\big)^4$ D. $30x(2x^2+1)^2\big((2x^2+1)^3-4x\big)^5$ E. $5\big(6x(2x^2+1)^2-4\big)\big((2x^2+1)^3-4x\big)^4$

<details><summary>Lihat Pembahasan</summary>
**Jawaban: C.**<br>
Isi kurungnya diturunkan menjadi $12x(2x^2 + 1)^2 - 4$, kemudian dikalikan dengan $5\big((2x^2 + 1)^3 - 4x\big)^4$.
</details>

**8. Bila $y = \big((x^3 + 2x)^2 + 1\big)^4$, maka $y'$ bernilai . . .**
A. $4\big((x^3+2x)^2+1\big)^3$ B. $8(x^3+2x)\big((x^3+2x)^2+1\big)^3$ C. $8(3x^2+2)(x^3+2x)\big((x^3+2x)^2+1\big)^3$ D. $4(3x^2+2)(x^3+2x)\big((x^3+2x)^2+1\big)^3$ E. $8(3x^2+2)\big((x^3+2x)^2+1\big)^4$

<details><summary>Lihat Pembahasan</summary>
**Jawaban: C.**<br>
$y' = 4\big((x^3 + 2x)^2 + 1\big)^3 \cdot 2(x^3 + 2x) \cdot (3x^2 + 2) = 8(3x^2 + 2)(x^3 + 2x)\big((x^3 + 2x)^2 + 1\big)^3$.
</details>

**9. Manakah turunan dari $y = \big((3x^2 - 1)^4 + 2\big)^3$?**
A. $3\big((3x^2-1)^4+2\big)^2$ B. $24x(3x^2-1)^3\big((3x^2-1)^4+2\big)^2$ C. $72x(3x^2-1)^3\big((3x^2-1)^4+2\big)^2$ D. $72x(3x^2-1)^4\big((3x^2-1)^4+2\big)^3$ E. $36x(3x^2-1)^3\big((3x^2-1)^4+2\big)^2$

<details><summary>Lihat Pembahasan</summary>
**Jawaban: C.**<br>
Angka $72x$ datang dari $3 \cdot 4 \cdot 6x$, lalu diikuti $(3x^2 - 1)^3\big((3x^2 - 1)^4 + 2\big)^2$.
</details>

**10. Jika $f(x) = \big((x^2 + 1)^3 - 2x^2\big)^4$, tentukan $f'(x)$.**
A. $4\big((x^2+1)^3-2x^2\big)^3$ B. $\big(6x(x^2+1)^2-4x\big)\big((x^2+1)^3-2x^2\big)^3$ C. $4\big(6x(x^2+1)^2-4x\big)\big((x^2+1)^3-2x^2\big)^3$ D. $24x(x^2+1)^2\big((x^2+1)^3-2x^2\big)^4$ E. $4\big(3x(x^2+1)^2-2x\big)\big((x^2+1)^3-2x^2\big)^3$

<details><summary>Lihat Pembahasan</summary>
**Jawaban: C.**<br>
Bagian dalam menghasilkan $6x(x^2 + 1)^2 - 4x$, yang kemudian dikalikan dengan $4\big((x^2 + 1)^3 - 2x^2\big)^3$.
</details>

## Rekam Jejak di Kelas

Berikut adalah dokumentasi papan tulis yang berisi pembahasan mengenai aturan rantai bertingkat dan penggunaan notasi Leibniz:

![Penerapan aturan rantai bertingkat pada fungsi komposisi](/assets/images/week6_1.jpeg)

![Notasi Leibniz dan contoh soal aturan rantai](/assets/images/week6_2.jpeg)

## Cerita dan Renungan

Setelah mempelajari materi minggu keenam, saya menyadari bahwa aturan rantai sangat membantu dalam menyelesaikan turunan fungsi yang memiliki banyak lapisan. Dengan aturan ini, fungsi berpangkat tinggi dapat diturunkan tanpa perlu mengembangkan seluruh bentuk aljabarnya terlebih dahulu.

Pada awalnya, saya merasa sedikit kesulitan ketika menghadapi fungsi yang terdiri dari tiga lapisan. Namun, setelah memisahkan fungsi tersebut menjadi bagian luar, tengah, dan dalam, proses pengerjaannya menjadi lebih mudah dipahami dan lebih terstruktur.

Hal lain yang mulai saya biasakan adalah memeriksa kembali hasil perhitungan sebelum menentukan jawaban akhir. Saya perlu memastikan bahwa setiap lapisan fungsi sudah diturunkan dan seluruh hasilnya sudah dikalikan dengan benar. Selain itu, ketelitian dalam menghitung koefisien dan pangkat juga sangat diperlukan agar tidak salah memilih jawaban yang bentuknya hampir serupa.