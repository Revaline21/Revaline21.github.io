---
title: "Week 1: Fondasi Fungsi Real, Komposisi, dan Invers"
date: 2026-09-15 09:00:00 +0800
categories: [Calculus, Journaling]
tags: [fungsi, domain, range, komposisi-fungsi, invers-fungsi]
math: true
---

## Pembuka

Perjalanan Kalkulus saya semester ini berawal dari **Fungsi Real**. Sebelum berkenalan dengan limit dan turunan, fondasi inilah yang perlu dikuasai dulu. Apa saja isinya? Mulai dari arti pemetaan, cara melacak nilai apa yang boleh masuk (*domain*) dan apa yang bisa keluar (*range*), mengenali fungsi genap dan ganjil, berhitung dengan fungsi, sampai merangkai dan membalik fungsi.

## 1. Apa Itu Fungsi Real?

Bayangkan sebuah mesin. Kita memberinya bahan berupa $x$, mesin mengolahnya dengan aturan tertentu, dan keluarlah satu produk bernama $y = f(x)$. Satu bahan tidak pernah menghasilkan dua produk berbeda.

**Secara Formal:** Ambil dua himpunan berisi bilangan real, $A, B \subseteq \mathbb{R}$, yang keduanya tidak kosong. Aturan $f: A \to B$ layak disebut **fungsi** bila tiap $x \in A$ memperoleh **satu dan hanya satu** pasangan $y = f(x) \in B$.

* **Domain ($D_f$):** "Pintu masuk" fungsi, berisi semua $x$ yang diperbolehkan.
* **Kodomain:** Himpunan $B$, tempat seluruh kemungkinan hasil berada.
* **Range ($R_f$):** Bagian dari kodomain yang sungguh-sungguh terpakai, yaitu $R_f = \{f(x) \mid x \in A\}$.

Lalu bagaimana jika soal diam saja soal domain? Kita pakai **domain alami**: semua bilangan real yang tidak membuat rumusnya "rusak".

**Dua Gambaran Singkat:**
* $f(x) = 3 + \sqrt{1-2x}$ memuat akar, jadi isinya dilarang bernilai negatif. Dari $1 - 2x \geq 0$ diperoleh $x \leq \frac{1}{2}$, artinya $D_f = \left(-\infty, \tfrac{1}{2}\right]$.
* $g(x) = \dfrac{x+1}{x-2}$ berupa pecahan, sehingga bagian bawahnya haram bernilai nol. Akibatnya $x \neq 2$ dan $D_g = \mathbb{R} \setminus \{2\}$.

## 2. Mengintip Simetri: Genap atau Ganjil?

Triknya sederhana: ganti setiap $x$ dengan $-x$, kemudian amati apa yang terjadi.

* **Genap:** Hasilnya tidak berubah, $f(-x) = f(x)$ untuk semua $x \in D_f$. Kurvanya bagaikan bercermin pada sumbu-$y$, seperti $f(x) = x^2 + 3$.
* **Ganjil:** Hasilnya berbalik tanda, $f(-x) = -f(x)$ untuk semua $x \in D_f$. Kurvanya setimbang terhadap titik $(0,0)$, seperti $f(x) = 2x^3 + 4x$.

Namun, tidak semua fungsi masuk salah satu kelompok. $f(x) = x^4 + x^3 - 2x^2 + 3$ misalnya, "gado-gado" antara pangkat genap dan ganjil, sehingga bukan keduanya.

## 3. Berhitung dengan Fungsi

Layaknya bilangan, fungsi $f$ dan $g$ pun bisa ditambah, dikurang, dikali, dan dibagi:

$$(f+g)(x) = f(x) + g(x) \qquad (f-g)(x) = f(x) - g(x)$$

$$(fg)(x) = f(x) \cdot g(x) \qquad \left(\frac{f}{g}\right)(x) = \frac{f(x)}{g(x)}, \quad g(x) \neq 0$$

Nilai $x$ yang boleh dipakai hanyalah yang diterima oleh kedua fungsi sekaligus ($D_f \cap D_g$). Untuk pembagian ada tambahan aturan: singkirkan setiap $x$ yang membuat $g(x)$ menjadi nol.

## 4. Merangkai Fungsi (Komposisi)

Komposisi ibarat estafet. Fungsi pertama bekerja, lalu menyerahkan hasilnya kepada fungsi kedua. Dalam $(g \circ f)(x)$, pelari pertamanya adalah $f$ dan penerusnya $g$:

$$(g \circ f)(x) = g(f(x))$$

**Tantangan: Menebak Fungsi yang Hilang**
Kita punya $f(x) = 2x + 1$ serta $(f \circ g)(x) = 4x + 2$, tetapi $g$ belum diketahui. Caranya, bongkar komposisinya:

$$f(g(x)) = 4x + 2$$

$$2g(x) + 1 = 4x + 2 \implies 2g(x) = 4x + 1 \implies g(x) = \frac{4x + 1}{2}$$

Jangan asal menukar urutan! Komposisi **tidak komutatif**, jadi biasanya $(g \circ f)(x) \neq (f \circ g)(x)$.

## 5. Membalik Fungsi (Invers)

Kalau $f$ adalah perjalanan pergi dari $x$ ke $y$, maka $f^{-1}$ adalah perjalanan pulangnya. Pergi lalu pulang akan membawa kita ke titik semula:

$$f\left(f^{-1}(x)\right) = x \qquad \text{dan} \qquad f^{-1}\left(f(x)\right) = x$$

**Resep Mencari Invers** (dengan $f(x) = 3x - 1$):
1. Misalkan dulu $y = 3x - 1$.
2. Buat $x$ sendirian di satu ruas: $y + 1 = 3x$, maka $x = \dfrac{y + 1}{3}$.
3. Tulis kembali dengan variabel $x$: $f^{-1}(x) = \dfrac{x + 1}{3}$.

## Latihan Terbimbing

**Contoh 1: Dua Syarat Sekaligus.** Di mana $f(x) = \dfrac{\sqrt{x+2}}{x-1}$ bisa dihitung?

*Jalan keluar:* Periksa satu per satu.
* Akar di atas menuntut $x + 2 \geq 0$, yakni $x \geq -2$.
* Penyebut di bawah menuntut $x - 1 \neq 0$, yakni $x \neq 1$.

Keduanya digabung: $D_f = \{x \in \mathbb{R} \mid x \geq -2, \; x \neq 1\}$.

**Contoh 2: Jalan Pintas Invers.** Untuk $f(x) = 5x - 2$, cari $f^{-1}(18)$.

*Jalan keluar:* Tak perlu repot menyusun rumus invers. Tanyakan saja: $x$ berapa yang menghasilkan $18$?

$$5x - 2 = 18 \implies 5x = 20 \implies x = 4$$

Jawabannya, $f^{-1}(18) = 4$.

**Contoh 3: Dari Dalam ke Luar.** Jika $f(x) = x^2$ dan $g(x) = x + 2$, berapakah $(g \circ f)(3)$?

*Jalan keluar:* Selesaikan bagian terdalam lebih dulu, baru lanjut ke luar.

$$f(3) = 3^2 = 9 \implies g(f(3)) = g(9) = 9 + 2 = 11$$

**Contoh 4: Fungsi yang Tak Bisa Pulang.** Kenapa $f(x) = x^2$ pada seluruh $\mathbb{R}$ tidak punya invers?

*Jalan keluar:* Ia bukan fungsi **satu-satu (injektif)**. Angka $2$ maupun $-2$ sama-sama menghasilkan $4$. Ketika ingin kembali dari $4$, kita bingung harus menuju yang mana.

## Uji Pemahaman (Quiz Week 1)

### A. Domain dan Range

1. Agar terdefinisi, $f(x) = \dfrac{2}{x-3}$ memiliki domain alami . . .
   A. $\{x \mid x \neq 2\}$ B. $\{x \mid x \neq 3\}$ C. $\{x \mid x > 3\}$ D. $\{x \mid x < 3\}$ E. $\mathbb{R}$

   <details><summary>Lihat Pembahasan</summary>
   **Jawaban: B.**<br>
   Bagian bawah pecahan pantang bernilai nol, maka $x$ tidak boleh $3$.
   </details>

2. Nilai $x$ yang sah untuk $f(x) = \sqrt{5-x}$ ialah . . .
   A. $x \geq 5$ B. $x \leq 5$ C. $x < 5$ D. $x \neq 5$ E. $\mathbb{R}$

   <details><summary>Lihat Pembahasan</summary>
   **Jawaban: B.**<br>
   Isi akar tidak boleh minus. Dari $5 - x \geq 0$ didapat $x \leq 5$.
   </details>

3. Hasil apa saja yang dapat dicapai $f(x) = x^2 + 1$ jika $x \in \mathbb{R}$?
   A. $y \geq 0$ B. $y < 1$ C. $y \geq 1$ D. $y \leq 1$ E. $\mathbb{R}$

   <details><summary>Lihat Pembahasan</summary>
   **Jawaban: C.**<br>
   Kuadrat paling rendah bernilai $0$. Setelah ditambah $1$, hasil terkecilnya menjadi $1$.
   </details>

4. Bila $f(x) = 2x - 5$ hanya berlaku pada $-1 \leq x \leq 4$, maka range-nya . . .
   A. $-7 \leq y \leq 3$ B. $-3 \leq y \leq 8$ C. $-7 \leq y \leq 8$ D. $-5 \leq y \leq 3$ E. $3 \leq y \leq 8$

   <details><summary>Lihat Pembahasan</summary>
   **Jawaban: A.**<br>
   Grafiknya garis yang selalu menanjak, jadi cukup cek kedua ujung: $f(-1) = -7$ dan $f(4) = 3$.
   </details>

5. Tentukan daerah asal $f(x) = \dfrac{\sqrt{x+2}}{x-1}$.
   A. $x \geq -2$ B. $x < -2$ C. $x \geq -2,\ x \neq 1$ D. $x \neq 1$ E. $\mathbb{R}$

   <details><summary>Lihat Pembahasan</summary>
   **Jawaban: C.**<br>
   Akar meminta $x \geq -2$, sementara penyebut menolak $x = 1$. Dua-duanya wajib dipenuhi.
   </details>

### B. Fungsi Invers

6. Kebalikan dari $f(x) = 2x + 7$ adalah . . .
   A. $\dfrac{x+7}{2}$ B. $\dfrac{x-7}{2}$ C. $2x-7$ D. $\dfrac{7-x}{2}$ E. $2x+7$

   <details><summary>Lihat Pembahasan</summary>
   **Jawaban: B.**<br>
   Lakukan operasi sebaliknya: kurangi $7$, kemudian bagi $2$.
   </details>

7. Temukan $f^{-1}(x)$ dari $f(x) = \dfrac{x-4}{3}$.
   A. $3x-4$ B. $3x+4$ C. $\dfrac{x+4}{3}$ D. $\dfrac{x-4}{3}$ E. $4-3x$

   <details><summary>Lihat Pembahasan</summary>
   **Jawaban: B.**<br>
   Kebalikannya adalah kali $3$, lalu tambah $4$.
   </details>

8. Untuk $f(x) = 5x - 2$, berapa nilai $f^{-1}(18)$?
   A. 2 B. 3 C. 4 D. 5 E. 6

   <details><summary>Lihat Pembahasan</summary>
   **Jawaban: C.**<br>
   Angka yang menghasilkan $18$ adalah $4$, karena $5(4) - 2 = 18$.
   </details>

9. Apa yang membuat $f(x) = x^2$ gagal memiliki invers di $\mathbb{R}$? Fungsinya . . .
   A. tidak memiliki range B. tidak kontinu C. tidak satu-satu D. tidak terdefinisi E. tidak memiliki domain

   <details><summary>Lihat Pembahasan</summary>
   **Jawaban: C.**<br>
   Dua masukan, $-2$ dan $2$, berbagi hasil yang sama sehingga arah baliknya tidak pasti.
   </details>

10. Diketahui $f(x) = \dfrac{3x+1}{2}$. Carilah $f^{-1}(8)$.
    A. 3 B. 4 C. 5 D. 6 E. 7

    <details><summary>Lihat Pembahasan</summary>
    **Jawaban: C.**<br>
    Samakan dengan $8$: $3x + 1 = 16$, sehingga $x = 5$.
    </details>

### C. Fungsi Komposisi

11. Dengan $f(x) = 2x + 1$ dan $g(x) = x - 3$, bentuk $(f \circ g)(x)$ menjadi . . .
    A. $2x-5$ B. $2x+4$ C. $x-2$ D. $2x-2$ E. $x+1$

    <details><summary>Lihat Pembahasan</summary>
    **Jawaban: A.**<br>
    Tempatkan $x - 3$ di posisi $x$ milik $f$: $2(x - 3) + 1 = 2x - 5$.
    </details>

12. Berapakah $(g \circ f)(3)$ jika $f(x) = x^2$ dan $g(x) = x + 2$?
    A. 9 B. 11 C. 13 D. 25 E. 27

    <details><summary>Lihat Pembahasan</summary>
    **Jawaban: B.**<br>
    Angka $3$ dikuadratkan menjadi $9$, lalu ditambah $2$.
    </details>

13. Jika $f(x) = 3x$ dan $g(x) = x + 4$, rumus $(g \circ f)(x)$ yaitu . . .
    A. $3x$ B. $3x+4$ C. $3x+12$ D. $x+12$ E. $7x$

    <details><summary>Lihat Pembahasan</summary>
    **Jawaban: B.**<br>
    Keluaran $f$, yaitu $3x$, diteruskan ke $g$ sehingga menjadi $3x + 4$.
    </details>

14. Hitunglah $(f \circ g)(5)$ untuk $f(x) = x - 1$ dan $g(x) = 2x$.
    A. 8 B. 9 C. 10 D. 11 E. 12

    <details><summary>Lihat Pembahasan</summary>
    **Jawaban: B.**<br>
    Gandakan $5$ menjadi $10$, kemudian kurangi $1$.
    </details>

15. Bagaimana bentuk $(f \circ g)(x)$ bila $f(x) = x + 1$ dan $g(x) = x^2$?
    A. $x^2$ B. $(x+1)^2$ C. $x^2+1$ D. $2x+1$ E. $x^2+x$

    <details><summary>Lihat Pembahasan</summary>
    **Jawaban: C.**<br>
    Kuadratkan dulu, baru tambahkan $1$.
    </details>

### D. Pemahaman Konsep

16. Pilih keterangan yang benar mengenai domain: (1) berisi nilai masukan, (2) berisi nilai keluaran, (3) bergantung pada syarat agar fungsi terdefinisi, (4) pasti sama dengan range.
    A. 1 dan 2 B. 1 dan 3 C. 2 dan 4 D. 3 dan 4 E. 1, 2, 3, 4

    <details><summary>Lihat Pembahasan</summary>
    **Jawaban: B.**<br>
    Domain berbicara tentang apa yang boleh masuk. Keluaran adalah urusan range, dan keduanya tidak harus sama.
    </details>

17. Apa dasar syarat $x \geq 2$ pada $f(x) = \sqrt{x-2}$?
    A. agar hasil selalu positif B. penyebut tidak boleh nol C. nilai di dalam akar harus $\geq 0$ D. $x$ tidak boleh negatif E. agar fungsi punya invers

    <details><summary>Lihat Pembahasan</summary>
    **Jawaban: C.**<br>
    Akar kuadrat bilangan negatif tidak menghasilkan bilangan real.
    </details>

18. Invers suatu fungsi terjamin ada ketika . . .
    A. domain dan range berjumlah sama B. grafik memotong sumbu-$x$ satu kali C. setiap domain punya tepat satu pasangan D. setiap keluaran berasal dari tepat satu masukan (satu-satu) E. fungsi berbentuk garis lurus

    <details><summary>Lihat Pembahasan</summary>
    **Jawaban: D.**<br>
    Tiap hasil hanya punya satu "asal", jadi jalan pulangnya jelas.
    </details>

19. Bagaimana sebaiknya $(f \circ g)(x)$ dibaca?
    A. $f$ dihitung lebih dulu, lalu $g$ B. $g$ dihitung lebih dulu, lalu hasilnya menjadi masukan $f$ C. $f$ dan $g$ selalu bernilai sama D. hanya berlaku bagi fungsi linear E. selalu berlaku $(f \circ g)(x) = (g \circ f)(x)$

    <details><summary>Lihat Pembahasan</summary>
    **Jawaban: B.**<br>
    Bentuk itu sama dengan $f(g(x))$, sehingga $g$ yang berada di dalam mendapat giliran pertama.
    </details>

20. Dari kelima pernyataan berikut, mana yang paling tepat?
    A. Range adalah himpunan nilai masukan B. Semua fungsi pasti memiliki invers C. Komposisi fungsi selalu bersifat komutatif D. Invers diperoleh dengan membalikkan peran masukan dan keluaran pada fungsi satu-satu E. Domain ditentukan berdasarkan himpunan hasil fungsi

    <details><summary>Lihat Pembahasan</summary>
    **Jawaban: D.**<br>
    Membalik fungsi satu-satu berarti yang tadinya hasil kini menjadi masukan, begitu pula sebaliknya.
    </details>

## Dokumentasi kelas

Dua foto ini mengabadikan diskusi komposisi dan invers saat perkuliahan:

![Catatan diskusi fungsi komposisi di kelas](/assets/images/week1_1.jpeg)

![Catatan latihan fungsi invers di papan tulis](/assets/images/week1_2.jpeg)

## Refleksi 

Pada minggu pertama, saya kembali mempelajari konsep aljabar yang pernah dipelajari saat sekolah, tetapi kali ini dengan pembahasan yang lebih mendalam dan penggunaan notasi yang lebih terstruktur. Materi yang cukup menantang bagi saya adalah komposisi fungsi, terutama ketika harus menentukan fungsi awal berdasarkan hasil akhirnya. Selain itu, menentukan domain fungsi yang mengandung bentuk akar dan pecahan secara bersamaan membutuhkan ketelitian ekstra agar tidak terjadi kesalahan dalam perhitungan.