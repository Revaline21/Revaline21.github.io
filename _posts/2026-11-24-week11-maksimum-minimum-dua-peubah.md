---
title: "Week 11: Optimasi Nilai Maksimum dan Minimum Fungsi Dua Peubah"
date: 2026-11-24 09:00:00 +0800
categories: [Calculus, Journaling]
tags: [kalkulus-multivariabel, turunan-parsial, optimasi, hessian-matrix]
math: true
---

## Pendahuluan

Sebagai kelanjutan dari pembahasan Matriks Hessian pada pertemuan sebelumnya, materi minggu kesebelas berfokus pada **optimasi fungsi dua variabel**. Pembahasan ini bertujuan untuk menentukan pasangan nilai masukan $(x,y)$ yang dapat menghasilkan nilai maksimum atau minimum dari suatu fungsi $z = f(x,y)$. Penerapan konsep ini banyak ditemukan dalam kehidupan sehari-hari, khususnya dalam pengambilan keputusan, seperti menentukan jumlah produksi dua jenis barang agar keuntungan meningkat atau mengurangi biaya operasional perusahaan.

## 1. Menentukan Titik Kritis

Tahap pertama dalam proses mencari nilai ekstremum pada fungsi dua variabel adalah menentukan **titik kritis** (*critical points*). Titik kritis merupakan posisi $(x,y)$ ketika bidang singgung fungsi berada dalam keadaan mendatar, yang ditandai dengan nilai gradien sama dengan nol pada kedua arah.

$$f_x(x, y) = 0 \qquad \text{dan} \qquad f_y(x, y) = 0$$

Pasangan nilai $(x,y)$ yang memenuhi kedua persamaan tersebut disebut sebagai kandidat titik ekstremum. Namun, titik tersebut belum tentu merupakan maksimum atau minimum sehingga perlu dilakukan pengujian lanjutan untuk mengetahui sifatnya.

**Contoh Menentukan Titik Kritis:** Diketahui fungsi $f(x,y) = x^2 + y^2 - 4x - 6y + 13$.

* Tentukan turunan parsial pertama, yaitu $f_x = 2x - 4$ dan $f_y = 2y - 6$.
* Kemudian, cari nilai ketika kedua turunan sama dengan nol:
  $f_x = 0 \implies x = 2$ dan $f_y = 0 \implies y = 3$.
* Dengan demikian, diperoleh satu titik kritis, yaitu $(2,3)$.

## 2. Turunan Parsial Kedua dan Pengujian Diskriminan ($D$)

Setelah menemukan titik kritis $(x_0, y_0)$, langkah berikutnya adalah menentukan jenis titik tersebut. Proses ini dilakukan dengan menghitung determinan Matriks Hessian yang juga dikenal sebagai **diskriminan ($D$)**. Perhitungan menggunakan turunan parsial orde kedua, yaitu $f_{xx}$, $f_{yy}$, dan $f_{xy}$.

$$D = f_{xx}(x_0, y_0) \cdot f_{yy}(x_0, y_0) - \big[f_{xy}(x_0, y_0)\big]^2$$

Hasil perhitungan diskriminan digunakan untuk mengelompokkan titik kritis berdasarkan ketentuan berikut:

| Nilai Diskriminan ($D$) | Tanda Turunan Kedua ($f_{xx}$) | Jenis Titik Kritis |
|---|---|---|
| $D > 0$ | $f_{xx} > 0$ | **Minimum Lokal** (permukaan melengkung ke atas) |
| $D > 0$ | $f_{xx} < 0$ | **Maksimum Lokal** (permukaan melengkung ke bawah) |
| $D < 0$ | Tidak menentukan | **Titik Pelana (*Saddle Point*)** |
| $D = 0$ | Tidak menentukan | **Pengujian belum menghasilkan kesimpulan** (membutuhkan analisis tambahan) |

## Pembahasan Contoh Soal Klasifikasi

**Contoh 1 (Menentukan Minimum Lokal).** Perhatikan kembali fungsi $f(x,y) = x^2 + y^2 - 4x - 6y + 13$ yang memiliki titik kritis $(2,3)$.

* Turunan parsial keduanya adalah $f_{xx} = 2$, $f_{yy} = 2$, dan $f_{xy} = 0$.
* Hitung nilai diskriminan:
  $D = (2)(2) - 0^2 = 4 > 0$.
* Karena nilai $D$ positif dan $f_{xx} = 2 > 0$, maka titik $(2,3)$ termasuk **minimum lokal**. Nilai minimumnya adalah:

  $f(2,3) = 4 + 9 - 8 - 18 + 13 = 0$.

**Contoh 2 (Menentukan Maksimum Lokal).** Carilah nilai ekstremum lokal dari fungsi $f(x,y) = -x^2 - 2y^2 + 4x + 8y + 5$.

* Tentukan titik kritis dengan menghitung turunan parsial pertama:
  $f_x = -2x + 4 = 0 \implies x = 2$ dan $f_y = -4y + 8 = 0 \implies y = 2$.
  Jadi, titik kritisnya adalah $(2,2)$.
* Selanjutnya, hitung turunan parsial kedua:
  $f_{xx} = -2$, $f_{yy} = -4$, dan $f_{xy} = 0$.
  Nilai diskriminannya adalah:
  $D = (-2)(-4) - 0^2 = 8 > 0$.
* Karena $D$ bernilai positif dan $f_{xx} = -2 < 0$, titik $(2,2)$ merupakan **maksimum lokal**. Nilai maksimumnya diperoleh dari:

  $f(2,2) = -4 - 8 + 8 + 16 + 5 = 17$.

**Contoh 3 (Menentukan Titik Pelana).** Analisis titik kritis dari fungsi $f(x,y) = x^2 - y^2 + 2x - 4y$.

* Cari titik kritis menggunakan turunan parsial pertama:
  $f_x = 2x + 2 = 0 \implies x = -1$ dan $f_y = -2y - 4 = 0 \implies y = -2$.
  Dengan demikian, diperoleh titik kritis $(-1,-2)$.
* Hitung turunan parsial keduanya:
  $f_{xx} = 2$, $f_{yy} = -2$, dan $f_{xy} = 0$.
  Nilai diskriminannya adalah:
  $D = (2)(-2) - 0^2 = -4 < 0$.
* Karena nilai $D$ negatif, titik $(-1,-2)$ dikategorikan sebagai **titik pelana (*saddle point*)**. Pada titik ini, fungsi menunjukkan sifat minimum jika dilihat sepanjang arah sumbu-$x$, tetapi menunjukkan sifat maksimum sepanjang arah sumbu-$y$.

## Studi Kasus dalam Kehidupan Nyata

### Kasus 1: Memaksimalkan Keuntungan dari Dua Jenis Produk

Sebuah perusahaan menghasilkan dua macam produk, yaitu barang A ($x$) dan barang B ($y$). Total keuntungan perusahaan dinyatakan melalui fungsi berikut:

$$P(x,y) = 100x + 80y - 2x^2 - y^2 - xy$$

1. **Menentukan Titik Kritis:**

   * Turunan parsial terhadap $x$:
     $P_x = 100 - 4x - y = 0 \implies y = 100 - 4x$.
   * Turunan parsial terhadap $y$:
     $P_y = 80 - 2y - x = 0$.
   * Masukkan persamaan $y = 100 - 4x$ ke persamaan kedua:

     $x + 2(100 - 4x) = 80 \implies -7x = -120 \implies x = \dfrac{120}{7} \approx 17{,}14$.

   * Setelah mendapatkan nilai $x$, substitusikan kembali untuk mencari $y$:

     $y = 100 - 4\left(\dfrac{120}{7}\right) = \dfrac{220}{7} \approx 31{,}43$.

2. **Memastikan Bahwa Titik Tersebut Merupakan Maksimum:**

   * Turunan parsial kedua yang diperoleh adalah $P_{xx} = -4$, $P_{yy} = -2$, dan $P_{xy} = -1$.
   * Hitung diskriminan:

     $D = (-4)(-2) - (-1)^2 = 7 > 0$.

   * Karena $D > 0$ dan $P_{xx} = -4 < 0$, maka titik tersebut merupakan **maksimum lokal**. Titik ini juga menjadi maksimum global karena fungsi kuadratik tersebut memiliki bentuk cekung ke bawah.

3. **Menghitung Keuntungan Maksimum:**

   * Masukkan nilai $x$ dan $y$ ke dalam fungsi keuntungan:

     $P\left(\dfrac{120}{7}, \dfrac{220}{7}\right) = \dfrac{20800}{7} \approx 2971{,}43$ satuan uang.

   * **Hal yang Perlu Diperhatikan:** Dalam kegiatan produksi sebenarnya, jumlah barang yang dihasilkan harus berupa bilangan bulat. Oleh sebab itu, hasil perhitungan matematis $(17{,}14;\; 31{,}43)$ perlu disesuaikan dengan mengevaluasi beberapa kombinasi bilangan bulat terdekat, misalnya $(17,31)$ atau $(17,32)$.

### Kasus 2: Meminimalkan Pengeluaran Operasional

Diberikan sebuah fungsi biaya operasional $C(x,y) = x^2 + 2y^2 - 4x - 8y + 30$. Tentukan kombinasi nilai input $(x,y)$ yang dapat menghasilkan biaya paling rendah.

* **Mencari Titik Kritis:**
  $C_x = 2x - 4 = 0 \implies x = 2$ dan $C_y = 4y - 8 = 0 \implies y = 2$.
* **Melakukan Pengujian Diskriminan:**
  Diketahui $C_{xx} = 2$, $C_{yy} = 4$, dan $C_{xy} = 0$.
  Maka:
  $D = (2)(4) - 0 = 8 > 0$.
  Karena $D$ positif dan $C_{xx} > 0$, titik tersebut termasuk **minimum lokal**.
* **Menentukan Biaya Minimum:**
  Substitusikan $(2,2)$ ke dalam fungsi biaya:

  $C(2,2) = 4 + 8 - 8 - 16 + 30 = 18$ satuan uang.

## Latihan Mandiri

**1.** Carilah titik kritis beserta klasifikasinya dari fungsi $f(x,y) = x^2 + 2y^2 - 6x - 8y + 20$.

<details><summary>Lihat Penyelesaian</summary>
Turunan parsial pertama adalah $f_x = 2x - 6 = 0 \implies x = 3$ dan $f_y = 4y - 8 = 0 \implies y = 2$.

Diketahui $f_{xx} = 2$, $f_{yy} = 4$, dan $f_{xy} = 0$. Dengan demikian, nilai diskriminannya:

$D = (2)(4) - 0^2 = 8 > 0$.

Karena $D > 0$ dan $f_{xx} > 0$, maka titik $(3,2)$ merupakan **minimum lokal** dengan nilai fungsi $f(3,2) = 3$.
</details>

**2.** Tentukan nilai ekstremum lokal dari fungsi $f(x,y) = -2x^2 - y^2 + 8x + 6y + 10$.

<details><summary>Lihat Penyelesaian</summary>
Dari turunan parsial pertama diperoleh:

$f_x = -4x + 8 = 0 \implies x = 2$ dan $f_y = -2y + 6 = 0 \implies y = 3$.

Turunan parsial keduanya adalah $f_{xx} = -4$, $f_{yy} = -2$, dan $f_{xy} = 0$. Hasil diskriminan:

$D = (-4)(-2) - 0^2 = 8 > 0$.

Karena $D$ positif dan $f_{xx}$ negatif, maka titik $(2,3)$ merupakan **maksimum lokal** dengan nilai fungsi $f(2,3) = 27$.
</details>

**3.** Identifikasikan jenis titik kritis dari fungsi $f(x,y) = x^2 - 4y^2 + 2x + 8y$.

<details><summary>Lihat Penyelesaian</summary>
Hitung turunan parsial pertama:

$f_x = 2x + 2 = 0 \implies x = -1$ dan $f_y = -8y + 8 = 0 \implies y = 1$.

Diperoleh $f_{xx} = 2$, $f_{yy} = -8$, dan $f_{xy} = 0$. Sehingga:

$D = (2)(-8) - 0^2 = -16 < 0$.

Karena diskriminan bernilai negatif, titik $(-1,1)$ termasuk **titik pelana (*saddle point*)**.
</details>

**4.** Diketahui fungsi keuntungan $P(x,y) = 60x + 50y - x^2 - y^2 - xy$. Hitunglah nilai keuntungan maksimum yang dapat diperoleh.

<details><summary>Lihat Penyelesaian</summary>
Berdasarkan turunan parsial pertama, diperoleh sistem persamaan $2x + y = 60$ dan $x + 2y = 50$.

Dari kedua persamaan tersebut didapatkan:

$x = \dfrac{70}{3}$ dan $y = \dfrac{40}{3}$.

Pengujian diskriminan menghasilkan:

$D = (-2)(-2) - (-1)^2 = 3 > 0$.

Karena $P_{xx} = -2 < 0$, titik tersebut merupakan maksimum. Nilai keuntungan maksimum adalah:

$P = \dfrac{3100}{3} \approx 1033{,}33$.
</details>

**5.** Diketahui fungsi biaya $C(x,y) = 2x^2 + y^2 - 8x - 6y + 30$. Tentukan pasangan input yang paling optimal beserta biaya minimumnya.

<details><summary>Lihat Penyelesaian</summary>
Turunan parsial pertama menghasilkan:

$C_x = 4x - 8 = 0 \implies x = 2$ dan $C_y = 2y - 6 = 0 \implies y = 3$.

Nilai diskriminan diperoleh dari:

$D = (4)(2) - 0 = 8 > 0$.

Karena $D$ positif dan $C_{xx} = 4 > 0$, maka titik $(2,3)$ merupakan minimum. Biaya minimum yang dihasilkan adalah sebesar $13$.
</details>

## Refleksi Pembelajaran

Materi pada minggu kesebelas mengembangkan pengenalan Matriks Hessian dari pertemuan sebelumnya menjadi sebuah metode optimasi fungsi dua variabel. Tahapan penyelesaiannya dilakukan secara berurutan, dimulai dengan mencari titik kritis melalui penyelesaian persamaan $f_x = 0$ dan $f_y = 0$. Setelah itu, nilai diskriminan $D$ digunakan untuk menentukan apakah titik tersebut termasuk maksimum, minimum, atau titik pelana.

Salah satu hal menarik yang saya pelajari adalah contoh optimasi keuntungan produksi yang menghasilkan nilai variabel berbentuk pecahan, yaitu $x = 120/7$. Dari contoh tersebut, saya memahami bahwa hasil perhitungan secara matematis tidak selalu dapat langsung diterapkan dalam kondisi nyata. Terkadang, hasil tersebut harus disesuaikan dengan batasan yang berlaku di lapangan, seperti jumlah barang produksi yang hanya dapat dinyatakan dalam bilangan bulat.

