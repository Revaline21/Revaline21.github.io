---
title: "Week 2: Konsep Limit Fungsi dan Teknik Penyelesaian Bentuk Tak Tentu"
date: 2026-09-22 09:00:00 +0800
categories: [Calculus, Journaling]
tags: [limit, limit-kiri-kanan, faktorisasi, merasionalkan]
math: true
---

### Pembuka
 
Pada pertemuan minggu kedua, mata kuliah Kalkulus mulai membahas **Limit Fungsi**. Konsep ini menjadi salah satu dasar penting dalam kalkulus karena membantu kita memahami nilai yang didekati oleh \(f(x)\) ketika \(x\) semakin dekat ke suatu bilangan \(a\), meskipun fungsi tersebut belum tentu terdefinisi tepat pada titik tersebut.

Notasi limit dituliskan sebagai berikut:

\[
\lim_{x \to a} f(x) = L
\]
 
## 1. Empat Cara Menghampiri Sebuah Limit
 
Ada empat cara yang dipakai untuk mengerjakan soal-soal minggu ini:
 
1. **Substitusi Langsung:** Cocok bila fungsinya tidak terputus di titik yang dituju.
2. **Limit Kiri ($x \to a^-$):** Menghampiri $a$ lewat angka-angka yang lebih kecil ($x < a$).
3. **Limit Kanan ($x \to a^+$):** Menghampiri $a$ lewat angka-angka yang lebih besar ($x > a$).
4. **Olah Aljabar (Faktorisasi & Rasionalisasi):** Menyingkirkan biang keladi nol saat substitusi berujung pada $\frac{0}{0}$.
 
## 2. Jalur Tercepat: Substitusi Langsung
 
Polinomial, begitu pula fungsi pecahan yang penyebutnya aman (bukan nol) di $x = a$, bisa diselesaikan hanya dengan mengganti $x$ dengan $a$.
 
**Contoh:** Carilah $\lim\limits_{x \to 2} (3x^2 - 5x + 1)$
 
$$\lim_{x \to 2} (3x^2 - 5x + 1) = 3(2)^2 - 5(2) + 1 = 12 - 10 + 1 = 3$$
 
## 3. Mengintip dari Dua Arah
 
Cara ini tidak boleh dilewatkan pada **fungsi bersyarat (*piecewise function*)**, sebab rumus di sisi kiri titik batas berbeda dengan rumus di sisi kanannya.
 
**Contoh:** Perhatikan $f(x) = \begin{cases} x + 2, & x < 1 \\ 3x - 1, & x \geq 1 \end{cases}$
 
* **Dari kiri ($x < 1$):** $\lim\limits_{x \to 1^-} f(x) = 1 + 2 = 3$
* **Dari kanan ($x \geq 1$):** $\lim\limits_{x \to 1^+} f(x) = 3(1) - 1 = 2$
 
Kedua arah berakhir di angka yang berbeda ($3 \neq 2$), sehingga $\lim\limits_{x \to 1} f(x)$ **tidak ada**. Limit dua arah baru diakui keberadaannya jika $\lim\limits_{x \to a^-} f(x) = \lim\limits_{x \to a^+} f(x)$.
 
## 4. Mengatasi $\frac{0}{0}$ lewat Pemfaktoran
 
Bila pecahan polinomial menghasilkan $\frac{0}{0}$, uraikan pembilang dan penyebutnya menjadi faktor-faktor, lalu coret faktor yang sama.
 
**Bekal Aljabar yang Kerap Berguna:**
 
$$a^2 - b^2 = (a - b)(a + b) \qquad \text{dan} \qquad a^3 - b^3 = (a - b)(a^2 + ab + b^2)$$
 
**Contoh:** Tentukan $\lim\limits_{x \to 3} \dfrac{x^2 - 9}{x - 3}$
 
$$\lim_{x \to 3} \frac{(x - 3)(x + 3)}{x - 3} = \lim_{x \to 3} (x + 3) = 3 + 3 = 6$$
 
## 5. Mengatasi $\frac{0}{0}$ lewat Kawan Sekawan
 
Jika yang menghasilkan $\frac{0}{0}$ adalah bentuk berakar, pembilang dan penyebut dikalikan dengan **sekawannya**. Kuncinya ada pada sifat $(\sqrt{A} - \sqrt{B})(\sqrt{A} + \sqrt{B}) = A - B$, yang membuat tanda akar lenyap.
 
**Contoh:** Tentukan $\lim\limits_{x \to 4} \dfrac{\sqrt{x} - 2}{x - 4}$
 
$$\lim_{x \to 4} \frac{\sqrt{x} - 2}{x - 4} \cdot \frac{\sqrt{x} + 2}{\sqrt{x} + 2} = \lim_{x \to 4} \frac{x - 4}{(x - 4)(\sqrt{x} + 2)} = \lim_{x \to 4} \frac{1}{\sqrt{x} + 2} = \frac{1}{\sqrt{4} + 2} = \frac{1}{4}$$
 
## 6. Jurus Mana yang Dipakai?
 
Panduan singkat sebelum mulai menghitung:
* **Polinomial atau fungsi kontinu** $\rightarrow$ Langsung masukkan nilainya.
* **Fungsi bersyarat (*piecewise*)** $\rightarrow$ Periksa sisi kiri dan kanan satu per satu, kemudian cocokkan.
* **Pecahan polinomial berbentuk $\frac{0}{0}$** $\rightarrow$ Faktorkan, lalu coret yang sama.
* **Pecahan berakar berbentuk $\frac{0}{0}$** $\rightarrow$ Gandengkan dengan sekawannya, di atas dan di bawah.
 
## 7. Awas, Jebakan!
 
* **Mengira $\frac{0}{0}$ sama dengan nol:** Bentuk itu belum merupakan jawaban, melainkan tanda bahwa soalnya masih harus disederhanakan.
* **Salah memilih cabang fungsi:** Cermati tanda pertidaksamaan ($<$ milik sisi kiri, $>$ milik sisi kanan) sebelum memasukkan angka.
* **Lupa bahwa sekawan itu sepasang:** Kalikan pada pembilang **sekaligus** penyebut, supaya nilai pecahannya tidak berubah.
 
## Latihan Terbimbing
 
**Contoh 1: Apakah Limitnya Ada?** Diketahui $f(x) = \begin{cases} 2x, & x < 3 \\ x + 3, & x \geq 3 \end{cases}$. Periksa keberadaan $\lim\limits_{x \to 3} f(x)$.
 
*Jalan keluar:* Hampiri dari dua sisi.
 
$$\lim_{x \to 3^-} f(x) = 2(3) = 6 \qquad \text{dan} \qquad \lim_{x \to 3^+} f(x) = 3 + 3 = 6$$
 
Keduanya bertemu di angka yang sama, jadi limitnya ada, yaitu $\lim\limits_{x \to 3} f(x) = 6$.
 
**Contoh 2: Memfaktorkan.** Hitunglah $\lim\limits_{x \to 2} \dfrac{x^2 - 4}{x - 2}$.
 
*Jalan keluar:* Memasukkan $x = 2$ secara langsung hanya memberi $\frac{0}{0}$. Karena itu, pembilangnya diuraikan:
 
$$\lim_{x \to 2} \frac{(x - 2)(x + 2)}{x - 2} = \lim_{x \to 2} (x + 2) = 2 + 2 = 4$$
 
**Contoh 3: Merasionalkan.** Hitunglah $\lim\limits_{x \to 1} \dfrac{\sqrt{x+3} - 2}{x - 1}$.
 
*Jalan keluar:* Gunakan $(\sqrt{x+3} + 2)$ sebagai pengali:
 
$$\lim_{x \to 1} \frac{(\sqrt{x+3} - 2)(\sqrt{x+3} + 2)}{(x - 1)(\sqrt{x+3} + 2)} = \lim_{x \to 1} \frac{(x + 3) - 4}{(x - 1)(\sqrt{x+3} + 2)} = \lim_{x \to 1} \frac{1}{\sqrt{x+3} + 2} = \frac{1}{\sqrt{4} + 2} = \frac{1}{4}$$
 
## Uji Pemahaman (Quiz Week 2)
 
### A. Limit Substitusi Langsung
 
1. Berapakah $\lim\limits_{x \to 2} (3x^2 - 5x + 1)$?
   A. 1 B. 2 C. 3 D. 5 E. 7
 
   <details><summary>Lihat Pembahasan</summary>
   **Jawaban: C.**<br>
   Ganti $x$ dengan $2$: $3(2)^2 - 5(2) + 1 = 12 - 10 + 1 = 3$.
   </details>
 
2. Hasil dari $\lim\limits_{x \to -1} (2x^3 + x^2 - 4)$ ialah . . .
   A. $-3$ B. $-5$ C. $-6$ D. $-7$ E. 5
 
   <details><summary>Lihat Pembahasan</summary>
   **Jawaban: B.**<br>
   Dengan $x = -1$ diperoleh $2(-1)^3 + (-1)^2 - 4 = -2 + 1 - 4 = -5$.
   </details>
 
3. Tentukan $\lim\limits_{x \to 3} (x^3 - 2x^2 + x - 6)$.
   A. 8 B. 10 C. 11 D. 12 E. 15
 
   <details><summary>Lihat Pembahasan</summary>
   **Catatan Koreksi Soal:**<br>
   Hitungan dari soal sebagaimana tertulis adalah $27 - 18 + 3 - 6 = 6$, padahal angka $6$ tidak ada di pilihan. Seandainya suku $-6$ tidak ada, hasilnya menjadi $12$ (Opsi D). Jadi, naskah soal aslinya kemungkinan salah ketik.
   </details>
 
### B. Limit Kiri dan Limit Kanan
 
4. Untuk $f(x) = \begin{cases} x + 2, & x < 1 \\ 3x - 1, & x \geq 1 \end{cases}$, nilai $\lim\limits_{x \to 1^-} f(x)$ adalah . . .
   A. 1 B. 2 C. 3 D. 4 E. 5
 
   <details><summary>Lihat Pembahasan</summary>
   **Jawaban: C.**<br>
   Sisi kiri memakai rumus $x + 2$, sehingga hasilnya $3$.
   </details>
 
5. Masih dengan fungsi pada nomor 4, berapakah $\lim\limits_{x \to 1^+} f(x)$?
   A. 1 B. 2 C. 3 D. 4 E. 5
 
   <details><summary>Lihat Pembahasan</summary>
   **Jawaban: B.**<br>
   Sisi kanan memakai rumus $3x - 1$, sehingga hasilnya $2$.
   </details>
 
6. Jika $g(x) = \begin{cases} x^2, & x < 2 \\ x + 2, & x \geq 2 \end{cases}$, maka limit kiri dan limit kanan saat $x \to 2$ berturut-turut adalah . . .
   A. (2, 4) B. (4, 2) C. (4, 4) D. (6, 4) E. (4, 6)
 
   <details><summary>Lihat Pembahasan</summary>
   **Jawaban: C.**<br>
   Dari kiri: $2^2 = 4$. Dari kanan: $2 + 2 = 4$.
   </details>
 
7. Diketahui $p(x) = \begin{cases} x^2 - 1, & x < 2 \\ 5 - x, & x \geq 2 \end{cases}$. Pernyataan mana yang benar mengenai limitnya saat $x \to 2$?
   A. Limit kiri = 3, limit kanan = 3, limit ada B. Limit kiri = 3, limit kanan = 4, limit tidak ada C. Limit kiri = 4, limit kanan = 3, limit tidak ada D. Limit kiri = 4, limit kanan = 4, limit ada E. Limit kiri = 5, limit kanan = 3, limit tidak ada
 
   <details><summary>Lihat Pembahasan</summary>
   **Jawaban: A.**<br>
   Sisi kiri menghasilkan $2^2 - 1 = 3$ dan sisi kanan menghasilkan $5 - 2 = 3$. Karena cocok, limitnya ada.
   </details>
 
### C. Limit Faktorisasi
 
8. Nilai yang tepat untuk $\lim\limits_{x \to 3} \dfrac{x^2 - 9}{x - 3}$ adalah . . .
   A. 3 B. 5 C. 6 D. 8 E. 9
 
   <details><summary>Lihat Pembahasan</summary>
   **Jawaban: C.**<br>
   Setelah $(x - 3)$ dicoret, tersisa $x + 3$, yang bernilai $6$.
   </details>
 
9. Hitunglah $\lim\limits_{x \to 2} \dfrac{x^2 - 4}{x - 2}$.
   A. 2 B. 3 C. 4 D. 5 E. 6
 
   <details><summary>Lihat Pembahasan</summary>
   **Jawaban: C.**<br>
   Pecahan menyusut menjadi $x + 2$, sehingga hasilnya $4$.
   </details>
 
10. Berapa nilai $\lim\limits_{x \to 1} \dfrac{x^3 - 1}{x - 1}$?
    A. 1 B. 2 C. 3 D. 4 E. 5
 
    <details><summary>Lihat Pembahasan</summary>
    **Jawaban: C.**<br>
    Pakai rumus selisih pangkat tiga. Yang tersisa adalah $x^2 + x + 1$, bernilai $3$ saat $x = 1$.
    </details>
 
11. Tentukan $\lim\limits_{x \to -2} \dfrac{x^2 + x - 2}{x + 2}$.
    A. $-5$ B. $-4$ C. $-3$ D. $-2$ E. $-1$
 
    <details><summary>Lihat Pembahasan</summary>
    **Jawaban: C.**<br>
    Pembilang terurai menjadi $(x + 2)(x - 1)$. Setelah dicoret, $x - 1$ bernilai $-3$.
    </details>
 
12. Hasil $\lim\limits_{x \to 4} \dfrac{x^2 - 5x + 4}{x - 4}$ yaitu . . .
    A. 1 B. 2 C. 3 D. 4 E. 5
 
    <details><summary>Lihat Pembahasan</summary>
    **Jawaban: C.**<br>
    Pembilang terurai menjadi $(x - 1)(x - 4)$. Setelah dicoret, $x - 1$ bernilai $3$.
    </details>
 
### D. Limit Rasionalisasi
 
13. Berapakah $\lim\limits_{x \to 4} \dfrac{\sqrt{x} - 2}{x - 4}$?
    A. $\frac{1}{8}$ B. $\frac{1}{6}$ C. $\frac{1}{4}$ D. $\frac{1}{2}$ E. 1
 
    <details><summary>Lihat Pembahasan</summary>
    **Jawaban: C.**<br>
    Perkalian sekawan menyederhanakannya menjadi $\dfrac{1}{\sqrt{x} + 2}$, yang bernilai $\dfrac{1}{4}$ saat $x = 4$.
    </details>
 
14. Tentukan $\lim\limits_{x \to 9} \dfrac{3 - \sqrt{x}}{9 - x}$.
    A. $\frac{1}{3}$ B. $\frac{1}{6}$ C. $\frac{1}{9}$ D. $\frac{1}{12}$ E. $\frac{1}{18}$
 
    <details><summary>Lihat Pembahasan</summary>
    **Jawaban: B.**<br>
    Gunakan pengali $(3 + \sqrt{x})$. Setelah $(9 - x)$ dicoret, tersisa $\dfrac{1}{3 + \sqrt{x}} = \dfrac{1}{6}$.
    </details>
 
15. Hitung $\lim\limits_{x \to 1} \dfrac{\sqrt{2x+7} - 3}{x - 1}$.
    A. $\frac{1}{6}$ B. $\frac{1}{3}$ C. $\frac{1}{2}$ D. $\frac{2}{3}$ E. $\frac{1}{4}$
 
    <details><summary>Lihat Pembahasan</summary>
    **Jawaban: B.**<br>
    Setelah dikali $(\sqrt{2x+7} + 3)$, pembilangnya menjadi $2(x - 1)$. Coret $(x - 1)$ sehingga diperoleh $\dfrac{2}{\sqrt{2x+7} + 3} = \dfrac{1}{3}$.
    </details>
 
## Rekam Jejak di Kelas
 
Dua foto berikut merekam pembahasan limit kiri dan kanan pada fungsi bersyarat:
 
![Contoh limit fungsi bersyarat di papan tulis](/assets/images/week2_1.jpeg)
 
![Langkah penyelesaian limit kiri dan kanan](/assets/images/week2_2.jpeg)
 
## Refleksi
 
Jika dibandingkan dengan materi fungsi pada minggu sebelumnya, pembahasan limit terasa memiliki tahapan penyelesaian yang lebih terarah. Saya dapat memulai dengan mencoba substitusi langsung. Apabila hasilnya berupa \(\frac{0}{0}\), langkah selanjutnya adalah menentukan metode penyederhanaan yang sesuai, baik melalui faktorisasi maupun perkalian dengan bentuk sekawan.

Materi yang paling membuat saya perlu lebih berhati-hati adalah **fungsi bersyarat (*piecewise*)**. Saya harus memastikan rumus yang digunakan sesuai dengan arah pendekatan, apakah dari kiri (\(x\to a^-\)) atau dari kanan (\(x\to a^+\)). Selain itu, saya menemukan satu soal latihan yang pilihan jawabannya tidak sesuai dengan hasil perhitungan. Pengalaman tersebut mengingatkan saya untuk selalu memeriksa kembali proses pengerjaan secara teliti.
 