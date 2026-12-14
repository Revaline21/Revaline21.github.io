---
title: "Week 10: Aturan Rantai (Chain Rule) pada Fungsi Multivariabel"
date: 2026-11-17 09:00:00 +0800
categories: [Calculus, Journaling]
tags: [kalkulus-multivariabel, chain-rule, turunan-parsial]
math: true
---

## Pendahuluan

Setelah mempelajari turunan parsial pada pertemuan sebelumnya, materi minggu kesepuluh berlanjut pada pembahasan **Aturan Rantai (Chain Rule) dalam Fungsi Multivariabel**. Aturan ini diterapkan ketika variabel masukan dari suatu fungsi utama masih dipengaruhi oleh variabel atau parameter lainnya. Pada bagian akhir perkuliahan, mahasiswa juga diperkenalkan dengan **Matriks Hessian**, yaitu metode yang digunakan untuk mengidentifikasi karakteristik titik kritis pada fungsi dua variabel.

## 1. Diagram Hubungan Antarvariabel

Misalkan terdapat fungsi utama \(z = f(x,y)\), sementara variabel \(x\) dan \(y\) masing-masing bergantung pada parameter \(t\), yaitu \(x = g(t)\) dan \(y = h(t)\). Hubungan tersebut dapat dituliskan melalui alur berikut:

\[
t \longrightarrow (x, y) \longrightarrow z
\]

Perubahan nilai \(t\) akan memengaruhi nilai \(z\) melalui dua jalur, yaitu melalui variabel \(x\) dan variabel \(y\). Oleh karena itu, perubahan total terhadap \(z\) diperoleh dengan menjumlahkan pengaruh dari kedua jalur tersebut.

## 2. Kasus 1: Dua Variabel Perantara dengan Satu Variabel Bebas

Apabila fungsi \(z = f(x,y)\) memiliki variabel perantara \(x = x(t)\) dan \(y = y(t)\), rumus aturan rantainya adalah:

\[
\frac{dz}{dt} = \frac{\partial z}{\partial x}\frac{dx}{dt} + \frac{\partial z}{\partial y}\frac{dy}{dt}
\]

**Contoh 1:** Diketahui \(z = x^2 + 3xy + y^2\), dengan \(x = 2t + 1\) dan \(y = t^2 - 1\). Hitunglah nilai \(\dfrac{dz}{dt}\).

- Turunan parsial fungsi utama: \(z_x = 2x + 3y\) dan \(z_y = 3x + 2y\).
- Turunan dari variabel perantara: \(\dfrac{dx}{dt} = 2\) dan \(\dfrac{dy}{dt} = 2t\).
- Masukkan hasil turunan ke dalam rumus aturan rantai, kemudian substitusikan nilai \(x\) dan \(y\):

\[
\frac{dz}{dt} = (2x + 3y)(2) + (3x + 2y)(2t)
\]

\[
= (3t^2 + 4t - 1)(2) + (2t^2 + 6t + 1)(2t)
\]

\[
= 4t^3 + 18t^2 + 6t - 2
\]

## 3. Kasus 2: Dua Variabel Perantara dengan Dua Variabel Bebas

Jika fungsi utama berbentuk \(z = f(x,y)\), sedangkan variabel perantaranya dinyatakan sebagai \(x = x(u,v)\) dan \(y = y(u,v)\), maka turunan parsial terhadap \(u\) dan \(v\) dapat dihitung menggunakan persamaan berikut:

\[
\frac{\partial z}{\partial u} =
\frac{\partial z}{\partial x}\frac{\partial x}{\partial u}
+
\frac{\partial z}{\partial y}\frac{\partial y}{\partial u}
\]

\[
\frac{\partial z}{\partial v} =
\frac{\partial z}{\partial x}\frac{\partial x}{\partial v}
+
\frac{\partial z}{\partial y}\frac{\partial y}{\partial v}
\]

**Contoh 2:** Diketahui \(z = x^2 + xy + 2y^2\), dengan \(x = u^2 + v\) dan \(y = u - v^2\).

- Turunan fungsi utama adalah \(z_x = 2x + y\) dan \(z_y = x + 4y\).
- Turunan variabel perantara: \(x_u = 2u\), \(x_v = 1\), \(y_u = 1\), dan \(y_v = -2v\).

**Turunan terhadap \(u\):**

\[
\frac{\partial z}{\partial u} = (2x + y)(2u) + (x + 4y)(1)
\]

\[
= 4u^3 + 3u^2 + 4uv + 5u + v - 2uv^2 - 4v^2
\]

**Turunan terhadap \(v\):**

\[
\frac{\partial z}{\partial v} = (2x + y)(1) + (x + 4y)(-2v)
\]

\[
= 2u^2 + u + 2v - 3v^2 - 2u^2v - 8uv + 8v^3
\]

## 4. Kasus 3 dan 4: Pengembangan Aturan Rantai untuk Tiga Variabel

Aturan rantai juga dapat diterapkan pada fungsi yang memiliki tiga variabel perantara, yaitu \(w = f(x,y,z)\).

- **Satu Variabel Bebas (\(t\)):**

\[
\frac{dw}{dt} =
\frac{\partial w}{\partial x}\frac{dx}{dt}
+
\frac{\partial w}{\partial y}\frac{dy}{dt}
+
\frac{\partial w}{\partial z}\frac{dz}{dt}
\]

- **Dua Variabel Bebas (\(u,v\)):**

\[
\frac{\partial w}{\partial u} = w_x x_u + w_y y_u + w_z z_u
\]

\[
\frac{\partial w}{\partial v} = w_x x_v + w_y y_v + w_z z_v
\]

## 5. Ringkasan Rumus Chain Rule Multivariabel

| Bentuk Fungsi | Rumus Turunan |
|---|---|
| \(z = f(x,y)\), \(x,y = g(t)\) | \(\dfrac{dz}{dt} = z_x x'(t) + z_y y'(t)\) |
| \(z = f(x,y)\), \(x,y = g(u,v)\) | \(z_u = z_x x_u + z_y y_u\), \(z_v = z_x x_v + z_y y_v\) |
| \(w = f(x,y,z)\), \(x,y,z = g(t)\) | \(\dfrac{dw}{dt} = w_x x'(t) + w_y y'(t) + w_z z'(t)\) |
| \(w = f(x,y,z)\), \(x,y,z = g(u,v)\) | \(w_u = w_x x_u + w_y y_u + w_z z_u\), \(w_v = w_x x_v + w_y y_v + w_z z_v\) |

## 6. Cara Mengurangi Kesalahan dalam Perhitungan

1. **Kerjakan Diferensiasi Sebelum Substitusi:** Selesaikan terlebih dahulu seluruh turunan parsial dari fungsi utama dan fungsi perantara. Setelah itu, barulah masukkan bentuk variabel yang diketahui.
2. **Pastikan Semua Jalur Sudah Dihitung:** Perhatikan jumlah variabel perantara yang terlibat. Setiap variabel harus memiliki kontribusi turunan dalam penjumlahan rumus.
3. **Perhatikan Penggunaan Notasi:** Simbol \(\partial\) digunakan untuk turunan parsial pada fungsi dengan beberapa variabel bebas, sedangkan simbol \(d\) digunakan untuk turunan fungsi satu variabel bebas.

## Latihan Mandiri

**1.** Diketahui \(z = x^2 + 2xy + 3y^2\), dengan \(x = 2t\) dan \(y = t^2 + 1\). Hitunglah \(\dfrac{dz}{dt}\).

<details><summary>Lihat Penyelesaian</summary>

\[
\frac{dz}{dt} = (2x + 2y)(2) + (2x + 6y)(2t)
\]

\[
= (2t^2 + 4t + 2)(2) + (6t^2 + 4t + 6)(2t)
\]

\[
= 12t^3 + 12t^2 + 20t + 4
\]

</details>

**2.** Diketahui \(z = 3x^2 + xy + y^2\), dengan \(x = u + v^2\) dan \(y = u^2 + 2v\). Tentukan bentuk \(\dfrac{\partial z}{\partial u}\) dan \(\dfrac{\partial z}{\partial v}\).

<details><summary>Lihat Penyelesaian</summary>

- Turunan terhadap \(u\):

\[
\frac{\partial z}{\partial u} = (6x + y)(1) + (x + 2y)(2u)
\]

\[
= 6(u+v^2) + (u^2+2v) + 2u\big[(u+v^2) + 2(u^2+2v)\big]
\]

- Turunan terhadap \(v\):

\[
\frac{\partial z}{\partial v} = (6x + y)(2v) + (x + 2y)(2)
\]

\[
= 2v\big[6(u+v^2) + (u^2+2v)\big] + 2\big[(u+v^2) + 2(u^2+2v)\big]
\]

</details>

**3.** Diberikan \(w = x^2y + 2yz + 3xz\), dengan \(x = t^2\), \(y = t + 1\), dan \(z = 2t\). Tentukan turunan \(\dfrac{dw}{dt}\).

<details><summary>Lihat Penyelesaian</summary>

\[
\frac{dw}{dt} = (2xy + 3z)(2t) + (x^2 + 2z)(1) + (2y + 3x)(2)
\]

\[
= 5t^4 + 4t^3 + 18t^2 + 8t + 4
\]

</details>

**4.** Diketahui \(w = x^2 + 2y^2 + 3z^2\), dengan \(x = u + v\), \(y = u - v\), dan \(z = uv\). Hitunglah \(w_u\) dan \(w_v\).

<details><summary>Lihat Penyelesaian</summary>

- Turunan terhadap \(u\):

\[
w_u = 2x(1) + 4y(1) + 6z(v) = 6u - 2v + 6uv^2
\]

- Turunan terhadap \(v\):

\[
w_v = 2x(1) + 4y(-1) + 6z(u) = -2u + 6v + 6u^2v
\]

</details>

## Evaluasi Mandiri (Quiz Week 10)

**1. Diketahui \(z = x^2 + 3xy + 2y^2\), dengan \(x = u + v\) dan \(y = u - v\). Berapakah nilai \(\dfrac{\partial z}{\partial u}\)?**

A. \(10u+2v\)  
B. \(10u+10v\)  
C. \(10u-2v\)  
D. \(8u+2v\)  
E. \(10u-10v\)

<details><summary>Lihat Pembahasan</summary>

**Catatan Perbaikan Soal:**

Hasil perhitungan yang tepat adalah:

\[
z_u = (2x + 3y)(1) + (3x + 4y)(1)
\]

\[
= 5x + 7y
\]

\[
= 5(u + v) + 7(u - v)
\]

\[
= 12u - 2v
\]

Hasil \(12u - 2v\) tidak ditemukan secara tepat dalam pilihan jawaban yang tersedia. Opsi C merupakan pilihan yang bentuknya paling mendekati.

</details>

**2. Diketahui \(z = 2x^2 + xy + y^2\), dengan \(x = u^2 + v\) dan \(y = u + v^2\). Manakah bentuk yang benar untuk \(\dfrac{\partial z}{\partial v}\)?**

A. \(4(u^2+v)+(u+v^2)+4v[u^2+v+2(u+v^2)]\)  
B. \(4(u^2+v)+(u+v^2)+2v[u^2+v+2(u+v^2)]\)  
C. \(4(u^2+v)+(u+v^2)+4v[2(u^2+v)+(u+v^2)]\)  
D. \(4(u^2+v)+(u+v^2)+2v[2(u^2+v)+(u+v^2)]\)  
E. \(2(u^2+v)+(u+v^2)+4v[2(u^2+v)+(u+v^2)]\)

<details><summary>Lihat Pembahasan</summary>

**Jawaban: B.**

\[
z_v = (4x + y)(1) + (x + 2y)(2v)
\]

\[
= 4(u^2 + v) + (u + v^2) + 2v\big[(u^2 + v) + 2(u + v^2)\big]
\]

</details>

**3. Diketahui \(w = x^2y + 2yz + 3xz\), dengan \(x = u + v\), \(y = u^2 - v\), dan \(z = uv\). Tentukan bentuk \(\dfrac{\partial w}{\partial u}\).**

A. \((2xy+3z)+(x^2+2z)(2u)+(2y+3x)v\)  
B. \((2xy+3z)+(x^2+2z)(2u)+(2y+3x)u\)  
C. \((2xy+3z)(1)+(x^2+2z)(2u)+(2y+3x)v\)  
D. \((2xy+3z)+(x^2+2z)(u)+(2y+3x)v\)  
E. \((2xy+3z)+(x^2+2z)(2u)+(2y+3x)(2v)\)

<details><summary>Lihat Pembahasan</summary>

**Jawaban: C.**

Berdasarkan aturan rantai, perhitungannya adalah:

\[
w_x x_u + w_y y_u + w_z z_u
\]

\[
= (2xy + 3z)(1) + (x^2 + 2z)(2u) + (2y + 3x)(v)
\]

</details>

**4. Diberikan \(w = x^2 + y^2 + z^2\), dengan \(x = u^2 + v\), \(y = u - v^2\), dan \(z = uv\). Berapakah nilai \(\dfrac{\partial w}{\partial v}\)?**

A. \(2(u^2+v)-4v(u-v^2)+2u^2v\)  
B. \(2(u^2+v)+2v(u-v^2)+2u^2v\)  
C. \(4(u^2+v)-4v(u-v^2)+2u^2v\)  
D. \(2(u^2+v)-2v(u-v^2)+2u^2v\)  
E. \(2(u^2+v)-4v(u-v^2)+4u^2v\)

<details><summary>Lihat Pembahasan</summary>

**Jawaban: A.**

\[
w_v = 2x(1) + 2y(-2v) + 2z(u)
\]

\[
= 2(u^2 + v) - 4v(u - v^2) + 2u^2v
\]

</details>

**5. Diketahui \(w = x^2y + 2xy^2 + z^2\), dengan \(x = u^2 + v\), \(y = u - v\), dan \(z = uv\). Hitung nilai \(\dfrac{\partial w}{\partial u}\) pada titik \((u,v) = (1,0)\).**

A. 6  
B. 8  
C. 10  
D. 12  
E. 14

<details><summary>Lihat Pembahasan</summary>

**Catatan Perbaikan Soal:**

Ketika \(u=1\) dan \(v=0\), diperoleh:

\[
x = 1,\quad y = 1,\quad z = 0
\]

\[
x_u = 2,\quad y_u = 1,\quad z_u = 0
\]

Dengan demikian:

\[
w_u = 4(2) + 5(1) + 0(0) = 13
\]

Hasil perhitungan adalah 13, tetapi nilai tersebut tidak tersedia dalam pilihan jawaban soal.

</details>

## Pengantar Materi Berikutnya: Matriks Hessian

Pada bagian penutup perkuliahan, dosen mulai mengenalkan cara menentukan titik ekstremum pada fungsi dua variabel dengan memanfaatkan **Matriks Hessian**. Matriks ini dibentuk dari turunan parsial orde kedua dan dapat digunakan untuk mengidentifikasi jenis titik kritis.

\[
H = \begin{pmatrix}
f_{xx} & f_{xy} \\
f_{yx} & f_{yy}
\end{pmatrix}
\]

Determinan dari matriks tersebut dirumuskan sebagai:

\[
\det(H) = f_{xx}f_{yy} - (f_{xy})^2
\]

Sebagai contoh, diberikan sistem persamaan:

\[
f_x = 2x - 4 = 0
\]

\[
f_y = 2y - 6 = 0
\]

Dari kedua persamaan tersebut diperoleh titik kritis \((2,3)\). Selanjutnya, diketahui bahwa \(f_{xx} = 2\), \(f_{yy} = 2\), dan \(f_{xy} = 0\).

Maka determinan Hessian adalah:

\[
\det(H) = (2)(2) - (0)^2 = 4 > 0
\]

Karena determinannya bernilai positif dan \(f_{xx} > 0\), titik \((2,3)\) termasuk ke dalam kategori **titik minimum lokal**.

## Dokumentasi Kelas

Dokumentasi materi yang dibahas selama perkuliahan mengenai titik kritis dan penerapan Matriks Hessian:

![Pembahasan mengenai titik kritis dan Matriks Hessian](/assets/images/week10_1.jpeg)

![Materi pengujian menggunakan turunan parsial orde kedua](/assets/images/week10_2.jpeg)

## Refleksi Pembelajaran

Materi aturan rantai multivariabel menjadi lebih mudah dimengerti setelah memahami hubungan dan alur ketergantungan antarvariabel. Dasar dari metode ini adalah menelusuri setiap jalur yang menghubungkan variabel bebas dengan fungsi utama, mengalikan turunan pada masing-masing jalur, kemudian menjumlahkan seluruh hasilnya.

Saya juga memahami bahwa memisahkan proses mencari turunan parsial dan melakukan substitusi merupakan langkah yang penting. Cara tersebut membantu menjaga keteraturan perhitungan serta mengurangi kemungkinan terjadinya kesalahan aljabar ketika menyelesaikan fungsi dengan banyak variabel.
