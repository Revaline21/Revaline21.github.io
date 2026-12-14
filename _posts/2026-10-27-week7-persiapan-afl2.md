---
title: "Week 7: Pemantapan Teknik Turunan & Aplikasi (Kisi-Kisi AFL 2)"
date: 2026-10-27 09:00:00 +0800
categories: [Calculus, Journaling]
tags: [turunan, derivative, chain-rule, optimasi, afl]
math: true
---

## Pendahuluan

Pada pertemuan minggu ketujuh, kegiatan pembelajaran berfokus pada pembahasan kisi-kisi **Assessment for Learning 2 (AFL 2)** yang mencakup materi **Teknik-Teknik Turunan dan Penerapannya**. Melalui pengerjaan latihan Paket A di kelas, berbagai konsep yang telah dipelajari pada minggu kelima dan keenam kembali digunakan secara terpadu. Materi tersebut meliputi pembuktian turunan menggunakan definisi limit, pengubahan bentuk pangkat pecahan dan negatif, penerapan aturan rantai tiga lapisan, serta penyelesaian persoalan optimasi luas dan perhitungan kinematika suatu benda.

## Struktur Kisi-Kisi AFL 2

| Nomor | Materi yang Diujikan | Kompetensi yang Diharapkan |
|---|---|---|
| 1 | Turunan dengan Definisi Limit | Menentukan hasil turunan menggunakan bentuk aljabar dari $f'(x) = \lim\limits_{h \to 0} \dfrac{f(x+h)-f(x)}{h}$ |
| 2 | Turunan Fungsi Aljabar | Mengubah bentuk akar maupun pecahan menjadi bentuk pangkat rasional $x^n$ |
| 3 | Aturan Rantai Tiga Tingkat | Mengidentifikasi dan menguraikan fungsi bagian dalam, fungsi perantara, serta fungsi luar secara bertahap |
| 4 | Penerapan Optimasi | Menghitung ukuran dimensi yang menghasilkan luas terbesar berdasarkan batasan keliling |
| 5 | Penerapan Kinematika (Turunan Pertama dan Kedua) | Menentukan kecepatan $v(t)$, percepatan $a(t)$, serta menjelaskan arti fisis dari hasil perhitungannya |

## Pembahasan Lengkap Kisi-Kisi (Paket A)

### Soal 1: Menentukan Turunan dengan Definisi Limit

Carilah turunan pertama dari fungsi $g(x) = \dfrac{1}{x^2}$ dengan menerapkan definisi limit turunan.

*Penyelesaian:*

Gunakan rumus dasar definisi turunan untuk memasukkan fungsi yang diketahui:

$$g'(x) = \lim_{h \to 0} \frac{g(x + h) - g(x)}{h} = \lim_{h \to 0} \frac{\dfrac{1}{(x + h)^2} - \dfrac{1}{x^2}}{h}$$

Langkah berikutnya adalah menyamakan penyebut pada bagian pembilang agar pecahan dapat disederhanakan:

$$g'(x) = \lim_{h \to 0} \frac{x^2 - (x + h)^2}{x^2(x + h)^2 \cdot h}$$

Kemudian, uraikan bentuk kuadrat $(x + h)^2$ menjadi $x^2 + 2xh + h^2$:

$$g'(x) = \lim_{h \to 0} \frac{x^2 - x^2 - 2xh - h^2}{x^2(x + h)^2 \cdot h} = \lim_{h \to 0} \frac{-h(2x + h)}{x^2(x + h)^2 \cdot h}$$

Setelah itu, hilangkan faktor $h$ yang terdapat pada pembilang dan penyebut. Selanjutnya, masukkan nilai $h = 0$ ke dalam bentuk yang tersisa:

$$g'(x) = \lim_{h \to 0} \frac{-(2x + h)}{x^2(x + h)^2} = \frac{-2x}{x^4} = -\frac{2}{x^3}$$

**Kesimpulan:** Hasil turunan pertama dari fungsi tersebut adalah $g'(x) = -\dfrac{2}{x^3}$.

### Soal 2: Penerapan Teknik Turunan Fungsi Aljabar

Tentukan turunan pertama dari fungsi $f(x) = 4\sqrt{x} + \dfrac{3}{x} - \dfrac{2}{\sqrt{x}} + 5$.

*Penyelesaian:*

Sebelum melakukan proses penurunan, ubah terlebih dahulu setiap suku ke dalam bentuk eksponen $x^n$:

$$f(x) = 4x^{1/2} + 3x^{-1} - 2x^{-1/2} + 5$$

Selanjutnya, gunakan aturan pangkat untuk memperoleh turunan dari masing-masing suku:

$$f'(x) = 4\left(\frac{1}{2}x^{-1/2}\right) + 3(-1)x^{-2} - 2\left(-\frac{1}{2}x^{-3/2}\right) + 0$$

Setelah menyederhanakan setiap suku, hasilnya menjadi:

$$f'(x) = 2x^{-1/2} - 3x^{-2} + x^{-3/2}$$

**Kesimpulan:** Apabila dituliskan kembali menggunakan bentuk akar dan pecahan dengan pangkat positif, hasil turunannya adalah:

$$f'(x) = \dfrac{2}{\sqrt{x}} - \dfrac{3}{x^2} + \dfrac{1}{x\sqrt{x}}$$

### Soal 3: Penerapan Aturan Rantai Tiga Tingkat

Diketahui sebuah fungsi $y = \big(2 + (x^2 + 1)^5\big)^5$. Tentukan nilai $\dfrac{dy}{dx}$ dengan memisahkan fungsi tersebut menjadi tiga tingkatan.

*Penyelesaian:*

Langkah awal dilakukan dengan memberikan variabel perantara untuk setiap lapisan fungsi, dimulai dari bagian paling dalam hingga bagian terluar:

- **Fungsi dalam:** $b = x^2 + 1 \implies \dfrac{db}{dx} = 2x$
- **Fungsi antara:** $a = 2 + b^5 \implies \dfrac{da}{db} = 5b^4$
- **Fungsi luar:** $y = a^5 \implies \dfrac{dy}{da} = 5a^4$

Setelah ketiga bagian fungsi berhasil dipisahkan, kalikan hasil turunannya menggunakan prinsip aturan rantai:

$$\frac{dy}{dx} = \frac{dy}{da} \cdot \frac{da}{db} \cdot \frac{db}{dx} = 5a^4 \cdot 5b^4 \cdot 2x = 50x \, a^4 b^4$$

**Kesimpulan:** Dengan mengganti kembali variabel perantara menggunakan bentuk fungsi awal, diperoleh hasil akhir:

$$\dfrac{dy}{dx} = 50x\big(2 + (x^2 + 1)^5\big)^4(x^2 + 1)^4$$

### Soal 4: Penerapan Optimasi untuk Mendapatkan Nilai Maksimum

Seorang petani mempunyai pagar dengan panjang keseluruhan 40 meter yang akan digunakan untuk mengelilingi lahan berbentuk persegi panjang. Jika panjangnya dinyatakan dengan $x$ dan lebarnya $y$, tentukan luas terbesar yang dapat dibentuk menggunakan pagar tersebut.

*Penyelesaian:*

Pertama, buat persamaan kendala berdasarkan jumlah seluruh sisi persegi panjang yang sama dengan panjang pagar:

$$2x + 2y = 40 \implies x + y = 20 \implies y = 20 - x$$

Berikutnya, masukkan nilai $y$ ke dalam rumus luas persegi panjang sehingga fungsi luas hanya bergantung pada satu variabel:

$$A(x) = x(20 - x) = 20x - x^2$$

Untuk mendapatkan titik stasioner, cari turunan pertama dari fungsi luas, kemudian samakan hasilnya dengan nol:

$$A'(x) = 20 - 2x = 0 \implies x = 10$$

Selanjutnya, lakukan pemeriksaan menggunakan turunan kedua. Karena $A''(x) = -2 < 0$, dapat dipastikan bahwa titik $x = 10$ merupakan **nilai maksimum**. Dengan demikian, lebar lahan dapat dihitung sebagai berikut:

$$y = 20 - x = 20 - 10 = 10$$

**Kesimpulan:** Luas paling besar yang dapat diperoleh adalah:

$$A(10) = 10 \times 10 = 100\text{ m}^2$$

Luas maksimum tersebut dicapai ketika lahan berbentuk persegi dengan ukuran panjang 10 meter dan lebar 10 meter.

### Soal 5: Penerapan Kinematika (Kecepatan dan Percepatan)

Sebuah robot bergerak pada lintasan lurus dengan fungsi posisi yang dinyatakan sebagai $s(t) = t^3 - 6t^2 + 9t + 2$. Posisi tersebut diukur dalam meter dengan waktu $t \geq 0$ dalam satuan sekon. Tentukan fungsi kecepatan $v(t)$ dan percepatan $a(t)$, hitung nilainya ketika $t = 2$, cari waktu ketika robot berhenti sesaat, serta jelaskan makna fisis dari tanda $v(2)$ dan $a(2)$.

*Penyelesaian:*

1. **Menentukan Fungsi Kecepatan dan Percepatan**

   Kecepatan diperoleh dengan menurunkan fungsi posisi terhadap waktu. Sementara itu, percepatan didapatkan dengan menurunkan fungsi kecepatan:

   $$v(t) = s'(t) = 3t^2 - 12t + 9 \qquad \text{dan} \qquad a(t) = v'(t) = 6t - 12$$

2. **Menghitung Kecepatan dan Percepatan ketika $t = 2$ Sekon**

   Masukkan nilai $t = 2$ ke dalam persamaan kecepatan:

   $$v(2) = 3(2)^2 - 12(2) + 9 = 12 - 24 + 9 = -3\text{ m/s}$$

   Kemudian, masukkan nilai yang sama ke dalam persamaan percepatan:

   $$a(2) = 6(2) - 12 = 0\text{ m/s}^2$$

3. **Menentukan Waktu ketika Robot Berhenti Sesaat**

   Kondisi robot berhenti sesaat terjadi ketika kecepatan bernilai nol. Oleh sebab itu, gunakan persamaan $v(t) = 0$:

   $$3t^2 - 12t + 9 = 0 \implies t^2 - 4t + 3 = 0 \implies (t - 1)(t - 3) = 0 \implies t = 1\text{ s atau }t = 3\text{ s}$$

4. **Menjelaskan Makna Fisis pada $t = 2$ Sekon**

   Hasil perhitungan menunjukkan bahwa $v(2) = -3\text{ m/s}$. Tanda negatif pada kecepatan tersebut menandakan bahwa robot sedang bergerak ke arah belakang atau berlawanan dengan arah positif yang telah ditentukan, dengan kelajuan sebesar $3\text{ m/s}$.

   Di sisi lain, nilai $a(2) = 0\text{ m/s}^2$ memperlihatkan bahwa perubahan kecepatan pada saat tersebut bernilai nol. Kondisi ini terjadi ketika robot berada tepat pada titik balik kecepatan minimum di antara dua waktu berhenti, yaitu $t = 1$ dan $t = 3$.

## Dokumentasi Kelas

Berikut merupakan dokumentasi kegiatan pembelajaran yang berisi catatan penjelasan dan penyelesaian kisi-kisi AFL 2 secara bertahap di papan tulis:

![Pembahasan turunan 1/x^2 menggunakan definisi limit](/assets/images/week7_1.jpeg)

_Penjelasan proses penggunaan definisi limit untuk memperoleh turunan fungsi g(x) = 1/x², yaitu -2/x³._

![Mengubah bentuk akar dan pecahan menjadi eksponen](/aassets/images//week7_2.jpeg)

_Proses mengonversi bentuk akar dan pecahan ke dalam bentuk pangkat xⁿ sebelum menerapkan aturan turunan._

![Memisahkan fungsi dalam, antara, dan luar](/assets/images//week7_3.jpeg)

_Pengidentifikasian tiga lapisan fungsi pada persamaan y = (2 + (x² + 1)⁵)⁵ sebelum menggunakan aturan rantai._

![Hasil akhir penerapan aturan rantai](/assets/images//week7_4.jpeg)

_Langkah memasukkan kembali variabel perantara ke dalam persamaan sehingga diperoleh bentuk akhir turunan._

## Refleksi Pe

Melalui latihan terpadu sebagai persiapan menghadapi AFL 2, saya memahami bahwa setiap konsep turunan yang telah dipelajari mempunyai keterkaitan dan dapat digunakan bersama untuk menyelesaikan berbagai permasalahan. Dalam pengerjaan soal aljabar, saya menyadari pentingnya mengubah bentuk akar dan pecahan menjadi bentuk eksponen negatif maupun pecahan terlebih dahulu sebelum melakukan proses penurunan. Cara tersebut membantu membuat perhitungan lebih terstruktur dan mengurangi kemungkinan terjadinya kesalahan dibandingkan langsung menurunkan bentuk awalnya.

Selain itu, pembahasan mengenai optimasi luas dan kinematika robot memberikan pemahaman bahwa hasil perhitungan kalkulus tidak cukup hanya dilihat dari angka yang diperoleh. Hasil tersebut juga perlu dihubungkan dengan kondisi nyata. Sebagai contoh, tanda negatif pada kecepatan dapat menunjukkan arah pergerakan benda, sedangkan nilai nol pada percepatan menggambarkan kondisi perubahan kecepatan pada suatu waktu tertentu.