---
title: "Week 9: Fungsi Peubah Banyak dan Turunan Parsial"
date: 2026-11-10 09:00:00 +0800
categories: [Calculus, Journaling]
tags: [kalkulus-multivariabel, turunan-parsial, fungsi-peubah-banyak, machine-learning]
math: true
---


## Pendahuluan

Pada minggu kesembilan, pembelajaran mulai memasuki materi **Kalkulus Multivariabel**. Berbeda dengan materi sebelumnya yang hanya membahas fungsi dengan satu variabel masukan, yaitu $f(x)$, pada materi ini kita mempelajari fungsi yang dipengaruhi oleh **dua atau lebih variabel bebas** secara bersamaan, misalnya $z = f(x,y)$. Materi ini memiliki hubungan erat dengan pemodelan data dan bidang *Machine Learning*. Dalam penerapannya, fungsi kerugian (*loss function*) dapat dipengaruhi oleh beberapa parameter sekaligus dan proses optimasinya memanfaatkan konsep **turunan parsial**.

## 1. Pengertian Fungsi Peubah Banyak

Fungsi peubah banyak (*multivariable function*) merupakan suatu fungsi yang menerima dua atau lebih variabel bebas sebagai masukan dan menghasilkan satu nilai keluaran. Jika terdapat dua variabel bebas, fungsi tersebut dapat dituliskan dalam bentuk umum:

$$z = f(x, y)$$

- $x$ dan $y$ merupakan **variabel bebas** (*independent variables*).
- $z$ merupakan **variabel terikat** (*dependent variable*).

**Contoh Perhitungan:**

Misalkan terdapat fungsi $f(x,y) = x^2 + 2y^2$. Jika fungsi tersebut dihitung pada titik $(2,3)$, hasilnya adalah:

$$f(2,3) = 2^2 + 2(3)^2 = 4 + 18 = 22$$

Sebagai contoh lainnya dalam bidang ekonomi, terdapat fungsi produksi $P(x,y) = 20x + 30y$, dengan $x$ menyatakan jumlah tenaga kerja dan $y$ menunjukkan jam penggunaan mesin. Apabila digunakan 5 pekerja dan mesin beroperasi selama 4 jam, hasil produksinya adalah:

$$P(5,4) = 20(5) + 30(4) = 220$$

## 2. Domain dan Range pada Fungsi Dua Variabel

- **Domain ($D_f$):** Kumpulan seluruh pasangan nilai $(x,y) \in \mathbb{R}^2$ yang menyebabkan suatu fungsi dapat dihitung dan menghasilkan nilai real.

  - Untuk fungsi $f(x,y) = x^2 + y^2$, tidak terdapat batasan nilai variabel sehingga domainnya adalah $D_f = \mathbb{R}^2$.
  - Pada fungsi $f(x,y) = \sqrt{9 - x^2 - y^2}$, bagian di dalam akar harus bernilai tidak negatif. Dengan demikian:

    $$9 - x^2 - y^2 \geq 0$$

    $$D_f = \{(x,y) \mid x^2 + y^2 \leq 9\}$$

    Daerah tersebut merupakan lingkaran yang memiliki jari-jari 3.
  - Untuk fungsi $f(x,y) = \dfrac{1}{x^2 + y^2 - 4}$, penyebut tidak boleh bernilai nol. Oleh karena itu:

    $$D_f = \{(x,y) \mid x^2 + y^2 \neq 4\}$$

- **Range ($R_f$):** Himpunan seluruh nilai keluaran $z$ yang dapat dihasilkan oleh suatu fungsi.

  - Pada fungsi $f(x,y) = x^2 + y^2$, hasil penjumlahan kedua kuadrat tidak mungkin negatif. Jadi, range-nya adalah:

    $$R_f = \{z \mid z \geq 0\}$$

  - Untuk fungsi $f(x,y) = 5 - x^2 - y^2$, nilai paling besar yang dapat diperoleh adalah 5 ketika kedua variabel bernilai nol, yaitu pada titik $(0,0)$. Maka:

    $$R_f = \{z \mid z \leq 5\}$$

## 3. Pengertian Turunan Parsial

Turunan parsial merupakan konsep untuk mengetahui seberapa besar perubahan suatu fungsi terhadap **satu variabel bebas tertentu**, dengan menganggap variabel bebas lainnya tidak berubah atau bernilai konstan.

Notasi turunan parsial terhadap masing-masing variabel dapat ditulis sebagai berikut:

$$\frac{\partial f}{\partial x} \quad (\text{variabel } y \text{ dianggap konstan}) \qquad \text{dan} \qquad \frac{\partial f}{\partial y} \quad (\text{variabel } x \text{ dianggap konstan})$$

Berdasarkan definisi limit, bentuk matematis dari kedua turunan tersebut adalah:

$$\frac{\partial f}{\partial x} = \lim_{h \to 0} \frac{f(x + h, y) - f(x, y)}{h}$$

$$\frac{\partial f}{\partial y} = \lim_{h \to 0} \frac{f(x, y + h) - f(x, y)}{h}$$

**Pembuktian Menggunakan Definisi Limit:**

Misalkan diketahui fungsi $f(x,y) = x^2 + 3xy + 2y^2$. Untuk mencari turunan parsial terhadap $x$, gunakan definisi limit berikut:

$$\frac{\partial f}{\partial x} = \lim_{h \to 0} \frac{\big[(x+h)^2 + 3(x+h)y + 2y^2\big] - (x^2 + 3xy + 2y^2)}{h}$$

Setelah menguraikan dan menyederhanakan bagian pembilang, diperoleh:

$$= \lim_{h \to 0} \frac{2xh + h^2 + 3hy}{h}$$

Kemudian, sederhanakan dengan menghilangkan faktor $h$ dan masukkan nilai limitnya:

$$= 2x + 3y$$

## 4. Aturan Dasar dalam Menghitung Turunan Parsial

Aturan diferensiasi yang digunakan pada fungsi satu variabel juga dapat diterapkan dalam turunan parsial. Perbedaannya terletak pada perlakuan terhadap variabel lain yang dianggap sebagai konstanta selama proses penurunan.

| Bentuk Suku | Turunan Parsial terhadap $x$ |
|---|---|
| $x^n$ | $nx^{n-1}$ |
| $c$ (konstanta) | $0$ |
| $y^n$ (variabel lain) | $0$ |
| $xy$ | $y$ |
| $f(x,y) + g(x,y)$ | $\dfrac{\partial f}{\partial x} + \dfrac{\partial g}{\partial x}$ |

## 5. Contoh Perhitungan Turunan Parsial pada Berbagai Fungsi

Berikut beberapa bentuk fungsi yang dapat diselesaikan menggunakan aturan turunan parsial:

- **Fungsi Polinomial:**

  Diketahui $f(x,y) = 3x^2 + 2xy + 4y^2$. Hasil turunannya adalah:

  $$f_x = 6x + 2y, \qquad f_y = 2x + 8y$$

- **Fungsi Perkalian Variabel:**

  Untuk fungsi $f(x,y) = x^3y^2 + 5x^2y - 3y^3$, diperoleh:

  $$f_x = 3x^2y^2 + 10xy$$

  $$f_y = 2x^3y + 5x^2 - 9y^2$$

- **Fungsi Eksponensial:**

  Jika $f(x,y) = e^{2x+3y}$, maka turunannya adalah:

  $$f_x = 2e^{2x+3y}, \qquad f_y = 3e^{2x+3y}$$

- **Fungsi Rasional:**

  Pada fungsi $f(x,y) = \dfrac{x^2}{y} + 3xy$, hasil turunan parsialnya yaitu:

  $$f_x = \dfrac{2x}{y} + 3y$$

  $$f_y = -\dfrac{x^2}{y^2} + 3x$$

## 6. Turunan Parsial Orde Kedua dan Teorema Clairaut

Turunan parsial dapat dilanjutkan hingga menghasilkan turunan orde kedua. Dalam fungsi dua variabel, terdapat empat bentuk turunan parsial orde kedua, yaitu:

- $f_{xx} = \dfrac{\partial^2 f}{\partial x^2}$
- $f_{yy} = \dfrac{\partial^2 f}{\partial y^2}$
- $f_{xy} = \dfrac{\partial^2 f}{\partial y\,\partial x}$
- $f_{yx} = \dfrac{\partial^2 f}{\partial x\,\partial y}$

Dua turunan pertama disebut turunan parsial berulang, sedangkan dua lainnya merupakan turunan campuran. Berdasarkan Teorema Clairaut, apabila fungsi memiliki turunan kedua yang kontinu, urutan proses penurunan tidak akan mengubah hasil akhirnya. Dengan demikian:

$$f_{xy} = f_{yx}$$

**Contoh:**

Diberikan fungsi $f(x,y) = x^3y^2 + 2x^2y + 4y^3$.

- Turunan pertama terhadap $x$:

  $$f_x = 3x^2y^2 + 4xy$$

  Selanjutnya, turunkan kembali terhadap $x$ dan $y$:

  $$f_{xx} = 6xy^2 + 4y$$

  $$f_{xy} = 6x^2y + 4x$$

- Turunan pertama terhadap $y$:

  $$f_y = 2x^3y + 2x^2 + 12y^2$$

  Kemudian, hitung turunan keduanya:

  $$f_{yy} = 2x^3 + 24y$$

  $$f_{yx} = 6x^2y + 4x$$

Dari hasil tersebut dapat dilihat bahwa $f_{xy}$ memiliki hasil yang sama dengan $f_{yx}$, sehingga sifat Teorema Clairaut terbukti pada fungsi tersebut.

## 7. Makna Sensitivitas dan Hubungannya dengan Machine Learning

Turunan parsial juga dapat digunakan untuk mengukur tingkat sensitivitas suatu fungsi terhadap perubahan variabel tertentu. Sebagai contoh, terdapat fungsi produktivitas:

$$P(x,y) = 20x + 30y - 2x^2 - y^2$$

Dari fungsi tersebut, diperoleh turunan parsial:

$$P_x = 20 - 4x$$

$$P_y = 30 - 2y$$

Apabila dihitung pada titik $(3,5)$, hasilnya adalah:

$$P_x(3,5) = 8 \qquad \text{dan} \qquad P_y(3,5) = 20$$

Hasil ini menunjukkan bahwa pada titik tersebut, penambahan jam penggunaan mesin ($y$) memberikan pengaruh terhadap peningkatan output yang lebih besar dibandingkan penambahan tenaga kerja ($x$).

Dalam bidang *Machine Learning*, konsep turunan parsial dimanfaatkan untuk melakukan pembaruan nilai bobot model melalui fungsi kerugian (*loss function*). Misalnya, terdapat fungsi:

$$L(w_1, w_2) = (w_1 - 3)^2 + (w_2 - 2)^2$$

Turunan parsial terhadap masing-masing bobot menghasilkan:

$$\frac{\partial L}{\partial w_1} = 2(w_1 - 3)$$

$$\frac{\partial L}{\partial w_2} = 2(w_2 - 2)$$

Melalui hasil tersebut, algoritma **Gradient Descent** dapat menentukan arah perubahan setiap bobot agar nilai kesalahan prediksi semakin berkurang.

## Pembahasan Contoh Soal Kelas

**Contoh 1.** Carilah nilai $\dfrac{\partial f}{\partial x}$ dan $\dfrac{\partial f}{\partial y}$ dari fungsi $f(x,y) = 2xy^2 + 6x^2 + y^2 + 1$.

*Penyelesaian:*

Dengan memperlakukan variabel lain sebagai konstanta, diperoleh:

$$\frac{\partial f}{\partial x} = 2y^2 + 12x$$

$$\frac{\partial f}{\partial y} = 4xy + 2y$$

**Contoh 2.** Diketahui fungsi $z = f(x,y) = 2x^2 + 2y + 1$. Tentukan nilai fungsi tersebut ketika $(x,y) = (1,3)$.

*Penyelesaian:*

Masukkan nilai $x = 1$ dan $y = 3$ ke dalam fungsi:

$$z(1,3) = 2(1)^2 + 2(3) + 1 = 2 + 6 + 1 = 9$$

**Contoh 3.** Carilah domain dari fungsi $f(x,y) = \sqrt{9 - x^2 - y^2}$.

*Penyelesaian:*

Agar fungsi akar menghasilkan bilangan real, bagian di dalam akar harus bernilai nol atau positif:

$$9 - x^2 - y^2 \geq 0$$

Dengan demikian, domain fungsi tersebut adalah:

$$D_f = \{(x,y) \in \mathbb{R}^2 \mid x^2 + y^2 \leq 9\}$$

**Contoh 4.** Tentukan domain dari fungsi $f(x,y) = \dfrac{1}{x + y}$.

*Penyelesaian:*

Karena fungsi berbentuk pecahan, penyebutnya harus memiliki nilai selain nol. Oleh sebab itu:

$$D_f = \{(x,y) \in \mathbb{R}^2 \mid x + y \neq 0\}$$

## Latihan Mandiri

### Bagian A: Menghitung Nilai dan Domain Fungsi Peubah Banyak

**1.** Diketahui fungsi $f(x,y) = 2x^2 + 3xy + y^2$. Hitung nilai $f(2,1)$, $f(-1,2)$, dan $f(0,3)$.

<details><summary>Lihat Penyelesaian</summary>

- $f(2,1) = 2(4) + 3(2)(1) + 1 = 15$
- $f(-1,2) = 2(1) + 3(-1)(2) + 4 = 0$
- $f(0,3) = 0 + 0 + 9 = 9$

</details>

**2.** Carilah domain dari fungsi $f(x,y) = \sqrt{25 - x^2 - y^2}$.

<details><summary>Lihat Penyelesaian</summary>

Syarat agar fungsi akar terdefinisi pada bilangan real adalah:

$$25 - x^2 - y^2 \geq 0$$

Maka domainnya adalah:

$$D_f = \{(x,y) \mid x^2 + y^2 \leq 25\}$$

</details>

**3.** Tentukan range dari fungsi $f(x,y) = 3x^2 + 2y^2 + 4$.

<details><summary>Lihat Penyelesaian</summary>

Karena nilai $3x^2 + 2y^2$ selalu lebih besar atau sama dengan nol, nilai terkecil fungsi adalah 4. Jadi, range-nya:

$$R_f = \{z \mid z \geq 4\}$$

</details>

**4.** Tentukan domain fungsi $f(x,y) = \dfrac{1}{x^2 + y^2 - 4}$.

<details><summary>Lihat Penyelesaian</summary>

Penyebut tidak boleh memiliki nilai nol. Dengan demikian:

$$D_f = \{(x,y) \mid x^2 + y^2 \neq 4\}$$

</details>

### Bagian B: Menghitung Turunan Parsial

**5.** Tentukan $f_x$ dan $f_y$ dari fungsi $f(x,y) = 4x^3 + 3x^2y - 5xy^2 + 2y^3$.

<details><summary>Lihat Penyelesaian</summary>

$$f_x = 12x^2 + 6xy - 5y^2$$

$$f_y = 3x^2 - 10xy + 6y^2$$

</details>

**6.** Carilah kedua turunan parsial pertama dari fungsi $f(x,y) = x^2y^3 + 4xy - 6y^2$.

<details><summary>Lihat Penyelesaian</summary>

$$f_x = 2xy^3 + 4y$$

$$f_y = 3x^2y^2 + 4x - 12y$$

</details>

**7.** Tentukan nilai $f_x$ dan $f_y$ dari fungsi $f(x,y) = e^{3x+2y}$.

<details><summary>Lihat Penyelesaian</summary>

$$f_x = 3e^{3x+2y}$$

$$f_y = 2e^{3x+2y}$$

</details>

**8.** Tentukan turunan parsial pertama terhadap masing-masing variabel dari fungsi $f(x,y) = \dfrac{x^2}{y} + 3xy$.

<details><summary>Lihat Penyelesaian</summary>

$$f_x = \dfrac{2x}{y} + 3y$$

$$f_y = -\dfrac{x^2}{y^2} + 3x$$

</details>

**9.** Hitung nilai $f_x(2,1)$ dan $f_y(2,1)$ apabila diketahui $f(x,y) = 5x^2 + 4xy + 3y^2$.

<details><summary>Lihat Penyelesaian</summary>

Turunan parsial terhadap $x$:

$$f_x = 10x + 4y$$

$$f_x(2,1) = 10(2) + 4(1) = 24$$

Turunan parsial terhadap $y$:

$$f_y = 4x + 6y$$

$$f_y(2,1) = 4(2) + 6(1) = 14$$

</details>

**10.** Tentukan seluruh turunan parsial orde kedua dari fungsi $f(x,y) = x^3y^2 + 2x^2y + 4y^3$.

<details><summary>Lihat Penyelesaian</summary>

$$f_{xx} = 6xy^2 + 4y$$

$$f_{yy} = 2x^3 + 24y$$

$$f_{xy} = f_{yx} = 6x^2y + 4x$$

</details>

### Bagian C: Memahami Penerapan dalam Kehidupan Nyata

**11.** Diberikan fungsi produktivitas $P(x,y) = 30x + 20y - x^2 - 2y^2$. Lakukan analisis pada titik $(5,4)$.

<details><summary>Lihat Penyelesaian</summary>

Turunan parsial terhadap $x$:

$$P_x = 30 - 2x$$

$$P_x(5,4) = 30 - 2(5) = 20$$

Turunan parsial terhadap $y$:

$$P_y = 20 - 4y$$

$$P_y(5,4) = 20 - 4(4) = 4$$

Berdasarkan hasil tersebut, penambahan satu unit tenaga kerja ($x$) pada titik tersebut meningkatkan produktivitas sebesar 20 satuan. Sementara itu, penambahan satu jam penggunaan mesin ($y$) hanya memberikan peningkatan sebesar 4 satuan.

</details>

**12.** Analisis fungsi kerugian $L(a,b) = (a - 4)^2 + 2(b - 3)^2$ pada titik $(2,1)$.

<details><summary>Lihat Penyelesaian</summary>

Turunan parsial terhadap $a$ dan $b$ adalah:

$$L_a(2,1) = 2(2 - 4) = -4$$

$$L_b(2,1) = 4(1 - 3) = -8$$

Kedua hasil turunan memiliki tanda negatif. Hal ini menunjukkan bahwa nilai kerugian $L$ dapat dikurangi dengan meningkatkan parameter $a$ dan $b$ menuju titik minimum, yaitu $(4,3)$.

</details>

## Evaluasi Mandiri (Quiz Week 9)

### Bagian I — Dasar-Dasar Fungsi Peubah Banyak

**1. Banyaknya variabel bebas yang terdapat pada fungsi $f(x,y) = 3x^2 + 2xy - y^2$ adalah . . .**

A. Satu  
B. Dua  
C. Tiga  
D. Empat  
E. Lima

<details><summary>Lihat Pembahasan</summary>

**Jawaban: B.**

Fungsi tersebut mempunyai dua variabel bebas, yaitu $x$ dan $y$.

</details>

**2. Diketahui fungsi $f(x,y) = 2x^2 + 3xy - y + 4$. Berapakah nilai $f(2,1)$?**

A. 12  
B. 14  
C. 16  
D. 18  
E. 20

<details><summary>Lihat Pembahasan</summary>

**Catatan Perhitungan:**

Jika nilai $x = 2$ dan $y = 1$ dimasukkan ke dalam fungsi, diperoleh:

$$f(2,1) = 2(4) + 3(2)(1) - 1 + 4 = 17$$

Hasilnya adalah 17, tetapi angka tersebut tidak tersedia pada pilihan jawaban. Pilihan D (18) akan diperoleh apabila suku $-y$ tidak terdapat dalam fungsi awal.

</details>

**3. Hitung nilai fungsi $f(x,y,z) = x^2 + 2y^2 + 3z$ pada koordinat $(1,2,3)$.

A. 10  
B. 12  
C. 14  
D. 16  
E. 18

<details><summary>Lihat Pembahasan</summary>

**Jawaban: E.**

$$f(1,2,3) = 1 + 8 + 9 = 18$$

</details>

**4. Agar fungsi $f(x,y) = \sqrt{16 - x^2 - y^2}$ memiliki domain bilangan real, syarat yang harus dipenuhi adalah . . .**

A. $x^2+y^2<16$  
B. $x^2+y^2>16$  
C. $x^2+y^2\leq16$  
D. $x^2+y^2\geq16$  
E. $x+y\leq16$

<details><summary>Lihat Pembahasan</summary>

**Jawaban: C.**

Nilai di dalam akar harus lebih besar atau sama dengan nol:

$$16 - x^2 - y^2 \geq 0$$

Sehingga diperoleh:

$$x^2 + y^2 \leq 16$$

</details>

**5. Supaya fungsi $f(x,y) = \dfrac{1}{x + y - 5}$ dapat didefinisikan, kondisi yang harus dipenuhi adalah . . .**

A. $x+y=5$  
B. $x+y\neq5$  
C. $x+y>5$  
D. $x+y<5$  
E. $x-y\neq5$

<details><summary>Lihat Pembahasan</summary>

**Jawaban: B.**

Dalam fungsi pecahan, penyebut tidak boleh bernilai nol. Oleh karena itu:

$$x + y - 5 \neq 0 \implies x + y \neq 5$$

</details>

**6. Tentukan hasil fungsi $f(x,y,z,w) = x + 2y - z + 3w$ pada titik $(1,2,3,4)$.

A. 8  
B. 10  
C. 12  
D. 14  
E. 16

<details><summary>Lihat Pembahasan</summary>

**Jawaban: D.**

$$f(1,2,3,4) = 1 + 4 - 3 + 12 = 14$$

</details>

**7. Fungsi $f(x,y,z) = x^2 + xy + yz + z^2$ mempunyai . . .**

A. Satu variabel bebas  
B. Dua variabel bebas  
C. Tiga variabel bebas  
D. Empat variabel bebas  
E. Tidak memiliki variabel bebas

<details><summary>Lihat Pembahasan</summary>

**Jawaban: C.**

Variabel bebas yang digunakan dalam fungsi tersebut berjumlah tiga, yaitu $x$, $y$, dan $z$.

</details>

### Bagian II — Perhitungan Turunan Parsial

**8. Hasil turunan parsial $\dfrac{\partial f}{\partial x}$ dari fungsi $f(x,y) = x^2 + 3xy + 2y^2$ adalah . . .**

A. $2x+3y$  
B. $2x+3x+4y$  
C. $3x+4y$  
D. $2x+3xy$  
E. $2x+3y+4y$

<details><summary>Lihat Pembahasan</summary>

**Jawaban: A.**

Karena penurunan dilakukan terhadap $x$, variabel $y$ dianggap konstan. Hasilnya:

$$\dfrac{\partial f}{\partial x} = 2x + 3y$$

</details>

**9. Turunan parsial pertama terhadap $y$ dari fungsi $f(x,y) = 4x^2 - 2xy + 5y^2$ adalah . . .**

A. $8x-2y$  
B. $-2x+10y$  
C. $8x-2x+10y$  
D. $4x^2-2x+10y$  
E. $-2x+5y$

<details><summary>Lihat Pembahasan</summary>

**Jawaban: B.**

Dengan menganggap $x$ sebagai konstanta, diperoleh:

$$\dfrac{\partial f}{\partial y} = -2x + 10y$$

</details>

**10. Turunan parsial terhadap $x$ dari fungsi $f(x,y,z) = 2x^3y - 5xy^2 + 4yz$ adalah . . .**

A. $6x^2y-5y^2$  
B. $6x^2-10xy$  
C. $2x^3-10xy+4z$  
D. $6x^2y-10xy+4yz$  
E. $6x^2y-5xy$

<details><summary>Lihat Pembahasan</summary>

**Jawaban: A.**

Variabel $y$ dan $z$ diperlakukan sebagai konstanta ketika fungsi diturunkan terhadap $x$. Hasilnya:

$$f_x = 6x^2y - 5y^2$$

</details>

**11. Turunan parsial terhadap $z$ dari fungsi $f(x,y,z) = x^2y + 3yz^2 - 4xz$ adalah . . .**

A. $x^2+3z^2-4x$  
B. $6yz-4x$  
C. $3yz-4x$  
D. $x^2+6yz-4x$  
E. $6y-4z$

<details><summary>Lihat Pembahasan</summary>

**Jawaban: B.**

Dengan menurunkan fungsi terhadap $z$, diperoleh:

$$f_z = 6yz - 4x$$

</details>

**12. Hitung nilai $\dfrac{\partial f}{\partial y}$ dari fungsi $f(x,y,z) = 3x^2y - 2xy^2 + 5yz$ pada titik $(1,2,3)$.

A. $-3$  
B. $-1$  
C. $1$  
D. $3$  
E. $5$

<details><summary>Lihat Pembahasan</summary>

**Catatan Perhitungan:**

Turunan parsial terhadap $y$ adalah:

$$f_y = 3x^2 - 4xy + 5z$$

Setelah memasukkan titik $(1,2,3)$, hasilnya:

$$f_y(1,2,3) = 3(1) - 4(1)(2) + 5(3) = 10$$

Nilai yang diperoleh adalah 10, tetapi tidak terdapat dalam pilihan jawaban yang disediakan.

</details>

**13. Tentukan turunan parsial terhadap $w$ dari fungsi $f(x,y,z,w) = x^2y + 3yz + 2zw^2 - 5xw$.

A. $4zw-5x$  
B. $x^2+3z+4zw$  
C. $4z-5x$  
D. $2zw-5x$  
E. $x^2y+3yz+4zw-5x$

<details><summary>Lihat Pembahasan</summary>

**Jawaban: A.**

Hanya suku yang mengandung variabel $w$ yang mengalami proses penurunan. Hasilnya:

$$f_w = 4zw - 5x$$

</details>

**14. Hasil turunan parsial terhadap $z$ dari fungsi $f(x,y,z,w) = 2x^2y - 3yz + 4zw^2 + 5xw$ adalah . . .**

A. $-3y+4w^2$  
B. $-3z+4w^2$  
C. $2x^2-3y+4w^2$  
D. $-3y+8zw$  
E. $2x^2y-3y+4w^2$

<details><summary>Lihat Pembahasan</summary>

**Jawaban: A.**

Jika fungsi diturunkan terhadap $z$, hasilnya adalah:

$$f_z = -3y + 4w^2$$

</details>

**15. Tentukan nilai $\dfrac{\partial f}{\partial x}$ dari fungsi $f(x,y,z,w) = x^3y + 2xy^2 - 3xz + 4yw$ pada titik $(1,2,1,3)$.

A. 7  
B. 9  
C. 11  
D. 13  
E. 15

<details><summary>Lihat Pembahasan</summary>

**Jawaban: C.**

Turunan parsial terhadap $x$ adalah:

$$f_x = 3x^2y + 2y^2 - 3z$$

Masukkan nilai pada titik $(1,2,1,3)$:

$$f_x(1,2,1,3) = 3(1)(2) + 2(4) - 3(1)$$

$$= 6 + 8 - 3 = 11$$

</details>

## Dokumentasi Kelas

Berikut adalah beberapa dokumentasi kegiatan perkuliahan yang memperlihatkan pembahasan materi fungsi multivariabel dan penerapan turunan parsial:

![Contoh perhitungan turunan parsial di papan tulis](/assets/images/week9_1.jpeg)

![Penjelasan notasi fungsi dua variabel dan perhitungan nilai pada suatu titik](/assets/images/week9_2.jpeg)

![Pembahasan domain fungsi dan definisi limit pada turunan parsial](/assets/images/week9_3.jpeg)

## Refleksi Pembelajaran

Mempelajari fungsi peubah banyak memberikan pemahaman yang lebih luas mengenai penggunaan matematika dalam menggambarkan suatu sistem yang dipengaruhi oleh beberapa faktor sekaligus. Walaupun grafik fungsi multivariabel melibatkan ruang tiga dimensi, proses menghitung turunan parsial sebenarnya cukup mudah dipahami. Caranya adalah dengan mempertahankan variabel lain sebagai konstanta, kemudian menerapkan aturan diferensiasi yang sama seperti pada fungsi satu variabel.

Selain itu, hubungan antara materi ini dengan konsep *loss function* dan *gradient descent* dalam bidang *Machine Learning* membuat pembelajaran kalkulus multivariabel menjadi lebih dekat dengan penerapan ilmu informatika. Saya mulai memahami bahwa turunan parsial memiliki peran penting dalam menentukan perubahan parameter agar suatu model dapat menghasilkan prediksi yang lebih baik.

