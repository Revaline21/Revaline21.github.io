---
title: "Week 13: Vektor Gradien dan Algoritma Gradient Descent"
date: 2026-12-08 09:00:00 +0800
categories: [Calculus, Journaling]
tags: [kalkulus-multivariabel, gradient, gradient-descent, machine-learning]
math: true
---

## Pendahuluan

Pertemuan ketigabelas merupakan **akhir dari seluruh pembahasan Kalkulus Multivariabel**. Materi yang telah dipelajari sejak minggu kesembilan, seperti turunan parsial, titik kritis, dan Matriks Hessian, kini dihubungkan dengan konsep **Vektor Gradien ($\nabla f$)** serta metode optimasi numerik yang dikenal sebagai **Gradient Descent**. Metode ini memiliki peran penting dalam proses pembelajaran kecerdasan buatan dan *Machine Learning*, khususnya untuk mencari nilai minimum dari suatu fungsi kesalahan (*loss function*).

Dalam rangkuman ini, fungsi $f(x,y) = x^2 + 2y^2 - 4x - 8y + 20$ digunakan sebagai contoh utama untuk memahami keterkaitan antara arah gradien secara geometris dan proses perhitungan iterasi secara numerik.

## Bagian I — Memahami Konsep Vektor Gradien ($\nabla f$)

### 1. Arah Perubahan Fungsi dan Turunan Parsial

Pada fungsi dengan satu variabel, yaitu $y = f(x)$, tanda turunan pertama dapat digunakan untuk mengetahui arah yang perlu ditempuh agar mencapai nilai minimum. Ketika $f'(x) > 0$, nilai $x$ perlu dikurangi atau digeser ke kiri. Sementara itu, apabila $f'(x) < 0$, nilai $x$ perlu ditambah atau digeser ke kanan. Dengan kata lain, untuk mencapai titik minimum, pergerakan dilakukan dengan mengambil arah yang **berlawanan dari tanda turunannya**.

Dalam fungsi yang memiliki lebih dari satu variabel, seluruh turunan parsial pertama digabungkan menjadi sebuah susunan vektor yang disebut **vektor gradien**. Bentuk matematisnya adalah:

$$
\nabla f(x,y) =
\begin{bmatrix}
\dfrac{\partial f}{\partial x} \\[8pt]
\dfrac{\partial f}{\partial y}
\end{bmatrix}
\qquad
\text{dan secara umum}
\qquad
\nabla f(\mathbf{x}) =
\begin{bmatrix}
\dfrac{\partial f}{\partial x_1} &
\dfrac{\partial f}{\partial x_2} &
\cdots &
\dfrac{\partial f}{\partial x_n}
\end{bmatrix}^T
$$

**Contoh Menghitung Nilai Gradien:**

Diberikan fungsi $f(x,y) = x^2 + 2y^2 - 4x - 8y + 20$.

Turunan parsial terhadap masing-masing variabel menghasilkan:

$$
\nabla f(x,y) =
\begin{bmatrix}
2x - 4 \\
4y - 8
\end{bmatrix}
$$

Apabila dievaluasi pada koordinat $(0,0)$, diperoleh:

$$
\nabla f(0,0) =
\begin{bmatrix}
-4 \\
-8
\end{bmatrix}
$$

Selanjutnya, panjang atau norma vektor gradien pada titik tersebut dapat dihitung menggunakan:

$$
\|\nabla f(0,0)\|
= \sqrt{(-4)^2 + (-8)^2}
= \sqrt{80}
= 4\sqrt{5}
$$

### 2. Karakteristik Geometris dan Turunan Berarah

Perubahan nilai suatu fungsi ketika bergerak mengikuti arah vektor satuan $\mathbf{u}$ dapat dihitung menggunakan konsep **turunan berarah (*directional derivative*)**. Persamaannya adalah:

$$
D_{\mathbf{u}} f
= \nabla f \cdot \mathbf{u}
= \|\nabla f\| \cos\theta
$$

Berdasarkan persamaan perkalian titik tersebut, terdapat beberapa sifat penting dari vektor gradien:

* **Vektor $\nabla f$** menunjukkan arah kenaikan fungsi yang paling cepat. Kondisi ini terjadi ketika sudut $\theta = 0^\circ$, sehingga nilai turunan berarah mencapai $+\|\nabla f\|$.
* **Vektor $-\nabla f$** menunjukkan arah penurunan fungsi paling cepat. Keadaan ini terjadi ketika sudut $\theta = 180^\circ$, sehingga nilai turunan berarah menjadi $-\|\nabla f\|$.
* **Vektor gradien $\nabla f$ selalu tegak lurus** terhadap garis kontur (*level curve*) fungsi pada titik yang bersangkutan.

**Menentukan Arah Penurunan Tercepat pada Titik $(0,0)$:**

Untuk mengetahui arah penurunan tercepat, digunakan vektor negatif gradien yang telah dinormalisasi:

$$
\mathbf{u}
= \frac{-\nabla f(0,0)}{\|\nabla f(0,0)\|}
$$

$$
= \frac{1}{4\sqrt{5}}
\begin{bmatrix}
4 \\
8
\end{bmatrix}
= \frac{1}{\sqrt{5}}
\begin{bmatrix}
1 \\
2
\end{bmatrix}
$$

### 3. Memastikan Titik Minimum Melalui Perhitungan Analitik

Dengan menggunakan persamaan $\nabla f(x,y) = \mathbf{0}$, dapat ditemukan titik kritis pada koordinat $(2,2)$. Nilai fungsi pada titik tersebut adalah $f(2,2) = 8$.

Selanjutnya, dilakukan pengujian menggunakan Matriks Hessian. Hasil turunan parsial keduanya adalah $f_{xx} = 2$, $f_{yy} = 4$, dan $f_{xy} = 0$. Dari hasil tersebut diperoleh nilai diskriminan $D = 8 > 0$ serta $f_{xx} > 0$.

Berdasarkan hasil pengujian tersebut, titik $(2,2)$ terbukti sebagai **titik minimum global** dari fungsi yang digunakan.

## Bagian II — Metode Gradient Descent

### 4. Persamaan Pembaruan pada Setiap Iterasi

Apabila persamaan $\nabla f(\mathbf{x}) = \mathbf{0}$ sulit diselesaikan secara langsung menggunakan metode analitik, kita dapat menggunakan pendekatan numerik bernama **Gradient Descent**.

Metode ini bekerja dengan memperbarui posisi titik secara berulang ke arah gradien negatif ($-\nabla f$) hingga mendekati nilai minimum fungsi.

Persamaan pembaruan yang digunakan adalah:

$$
\mathbf{x}_{k+1}
= \mathbf{x}_k - \alpha \, \nabla f(\mathbf{x}_k)
$$

Keterangan:

* $\mathbf{x}_k$: posisi atau koordinat pada iterasi ke-$k$.
* $\alpha > 0$: disebut **learning rate**, yaitu parameter yang menentukan seberapa besar langkah perpindahan pada setiap iterasi.
* **Pengaruh nilai $\alpha$:** Jika nilainya terlalu kecil, proses menuju titik minimum akan membutuhkan waktu lebih lama. Sebaliknya, jika terlalu besar, perpindahan dapat melewati titik minimum secara berulang sehingga menyebabkan osilasi atau bahkan divergensi.

### 5. Contoh Perhitungan Gradient Descent pada Satu Variabel

Misalkan terdapat fungsi $f(x) = x^2 - 6x + 13$ dengan posisi awal $x_0 = 0$ dan nilai $\alpha = 0{,}1$.

Turunan pertama dari fungsi tersebut adalah:

$$
f'(x) = 2x - 6
$$

Dengan memasukkan nilai learning rate, persamaan iterasinya menjadi:

$$
x_{k+1} = x_k - 0{,}1(2x_k - 6)
$$

Berikut hasil perhitungan untuk beberapa iterasi pertama:

| Iterasi ($k$) | $x_k$ | $f'(x_k)$ | $f(x_k)$ |
|---|---|---|---|
| 0 | $0{,}0000$ | $-6{,}0000$ | $13{,}0000$ |
| 1 | $0{,}6000$ | $-4{,}8000$ | $9{,}7600$ |
| 2 | $1{,}0800$ | $-3{,}8400$ | $7{,}6864$ |
| 3 | $1{,}4640$ | $-3{,}0720$ | $6{,}3593$ |
| 4 | $1{,}7712$ | $-2{,}4576$ | $5{,}5099$ |
| 5 | $2{,}0170$ | $-1{,}9661$ | $4{,}9664$ |

Dari hasil tersebut terlihat bahwa nilai $x_k$ secara bertahap mendekati titik minimum sebenarnya, yaitu $x = 3$. Pada saat yang sama, nilai fungsi $f(x_k)$ terus mengalami penurunan hingga mendekati nilai minimum sebesar $4$.

### 6. Simulasi Gradient Descent dengan Dua Variabel

Selanjutnya, metode yang sama diterapkan pada fungsi dua variabel:

$$
f(x,y) = x^2 + 2y^2 - 4x - 8y + 20
$$

Diketahui posisi awal $(x_0,y_0) = (0,0)$ dengan learning rate $\alpha = 0{,}1$.

Hasil perhitungan iterasinya dapat dilihat pada tabel berikut:

| Iterasi ($k$) | $x_k$ | $y_k$ | $f(x_k, y_k)$ |
|---|---|---|---|
| 0 | $0{,}0000$ | $0{,}0000$ | $20{,}0000$ |
| 1 | $0{,}4000$ | $0{,}8000$ | $13{,}4400$ |
| 2 | $0{,}7200$ | $1{,}2800$ | $10{,}6752$ |
| 3 | $0{,}9760$ | $1{,}5680$ | $9{,}4218$ |

Dari tabel tersebut, dapat diamati bahwa variabel $y$ mengalami perkembangan lebih cepat dalam mendekati nilai $2$ dibandingkan variabel $x$. Hal ini disebabkan oleh bentuk kelengkungan fungsi pada arah $y$ yang lebih curam, karena $f_{yy} = 4$ lebih besar daripada $f_{xx} = 2$.

### 7. Simulasi Gradient Descent dengan Tiga Variabel

Konsep Gradient Descent juga dapat digunakan pada fungsi yang memiliki tiga variabel, seperti fungsi berikut:

$$
f(x,y,z) = x^2 + 2y^2 + 3z^2 - 4x - 8y - 12z + 30
$$

Perhitungan dimulai dari titik $(0,0,0)$ dengan menggunakan $\alpha = 0{,}1$.

Hasil iterasi yang diperoleh adalah:

| Iterasi ($k$) | $x_k$ | $y_k$ | $z_k$ | $f(x_k, y_k, z_k)$ |
|---|---|---|---|---|
| 0 | $0{,}0000$ | $0{,}0000$ | $0{,}0000$ | $30{,}0000$ |
| 1 | $0{,}4000$ | $0{,}8000$ | $1{,}2000$ | $13{,}3600$ |
| 2 | $0{,}7200$ | $1{,}2800$ | $1{,}6800$ | $8{,}9824$ |
| 3 | $0{,}9760$ | $1{,}5680$ | $1{,}8720$ | $7{,}4710$ |

Melalui contoh ini, dapat dipahami bahwa Gradient Descent tidak terbatas pada fungsi satu atau dua variabel saja, tetapi juga dapat diterapkan pada fungsi dengan lebih banyak variabel.

### 8. Kondisi untuk Mengakhiri Iterasi (*Stopping Criteria*)

Proses perhitungan Gradient Descent tidak harus dilakukan tanpa batas. Iterasi dapat dihentikan apabila salah satu kondisi toleransi $\varepsilon > 0$ telah terpenuhi. Sebagai contoh, nilai toleransi yang digunakan adalah $\varepsilon = 10^{-4}$.

Beberapa kondisi yang dapat dijadikan acuan untuk menghentikan proses iterasi adalah:

1. Besarnya norma gradien sudah sangat kecil dan mendekati nol:

   $$
   \|\nabla f(\mathbf{x}_k)\| < \varepsilon
   $$

2. Perubahan posisi antara iterasi sebelumnya dan berikutnya sudah sangat kecil:

   $$
   \|\mathbf{x}_{k+1} - \mathbf{x}_k\| < \varepsilon
   $$

3. Selisih nilai fungsi dari dua iterasi berturut-turut sudah tidak mengalami perubahan yang berarti:

   $$
   |f(\mathbf{x}_{k+1}) - f(\mathbf{x}_k)| < \varepsilon
   $$

4. Jumlah iterasi telah mencapai batas maksimal yang ditentukan, yaitu $k_{\max}$. Ketentuan ini digunakan untuk menghindari proses perulangan yang berlangsung terus-menerus.

## Pembahasan Contoh Soal di Kelas: Gradient Ascent

Selain Gradient Descent yang digunakan untuk mencari nilai minimum, terdapat metode kebalikannya yang disebut **Gradient Ascent**. Metode ini bertujuan menemukan nilai maksimum dengan bergerak mengikuti arah gradien positif.

Pada pembahasan di kelas, metode ini diterapkan pada fungsi kuadrat yang terbuka ke bawah:

$$
f(x) = -x^2 - 3x + 6
$$

Diketahui titik awal $x_0 = -3$ dan learning rate $\alpha = 0{,}1$.

Karena tujuan perhitungannya adalah menuju titik maksimum atau puncak fungsi, tanda pada persamaan pembaruan diubah menjadi positif sehingga pergerakan dilakukan searah dengan gradien ($\nabla f$).

$$
x_{k+1} = x_k + \alpha \cdot f'(x_k)
$$

**Langkah Penyelesaian:**

Diketahui turunan pertama fungsi:

$$
f'(x) = -2x - 3
$$

* **Iterasi 1:**

  $$
  f'(-3) = -2(-3) - 3 = 3
  $$

  $$
  x_1 = -3 + 0{,}1(3) = -2{,}7
  $$

* **Iterasi 2:**

  $$
  f'(-2{,}7) = -2(-2{,}7) - 3 = 2{,}4
  $$

  $$
  x_2 = -2{,}7 + 0{,}1(2{,}4) = -2{,}46
  $$

* **Iterasi 3:**

  $$
  f'(-2{,}46) = -2(-2{,}46) - 3 = 1{,}92
  $$

  $$
  x_3 = -2{,}46 + 0{,}1(1{,}92) = -2{,}268
  $$

Dari proses tersebut, diperoleh urutan perubahan nilai $-3 \to -2{,}7 \to -2{,}46 \to -2{,}268$. Pergerakan ini menunjukkan bahwa nilai $x$ semakin mendekati titik maksimum analitik pada $x = -1{,}5$, dengan nilai fungsi tertinggi sebesar $f(-1{,}5) = 8{,}25$.

## Dokumentasi Kelas

Dokumentasi kegiatan pembelajaran yang memperlihatkan perhitungan Gradient Ascent satu variabel dan Gradient Descent pada fungsi multivariabel di papan tulis:

![Contoh perhitungan Gradient Ascent pada fungsi kuadrat di papan tulis](/assets/images/week13_1.jpeg)

![Proses perhitungan iterasi Gradient Descent untuk tiga variabel](/assets/images/week13_2.jpeg)

## Refleksi Pembelajaran

Pertemuan ketigabelas menjadi bagian akhir yang menggabungkan berbagai materi Kalkulus Multivariabel ke dalam satu pemahaman yang saling berkaitan. Melalui pembuktian geometris turunan berarah, yaitu $D_{\mathbf{u}}f = \|\nabla f\|\cos\theta$, saya dapat memahami alasan matematis mengapa arah $-\nabla f$ merupakan arah dengan penurunan nilai fungsi paling cepat. Pemahaman tersebut membuat cara kerja algoritma Gradient Descent menjadi lebih mudah dipahami dan masuk akal.

Selain itu, melakukan perhitungan iterasi secara manual memberikan gambaran yang lebih jelas mengenai pengaruh *learning rate* ($\alpha$) terhadap proses optimasi. Saya juga memahami perbedaan penggunaan tanda pada kedua metode, yaitu Gradient Descent yang bergerak menuju nilai minimum dan Gradient Ascent yang bergerak menuju nilai maksimum.