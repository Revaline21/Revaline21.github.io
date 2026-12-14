---
title: "Week 5: Pengantar Turunan (Derivatives) dan Laju Perubahan"
date: 2026-10-13 09:00:00 +0800
categories: [Calculus, Journaling]
tags: [turunan, derivative, power-rule, linear-approximation]
math: true
---

## Pembuka

Setelah menyelesaikan pembahasan mengenai limit, pada minggu kelima kita mulai mempelajari materi baru yang tidak kalah penting, yaitu **Turunan (*Derivative*)**. Secara sederhana, turunan digunakan untuk mengetahui seberapa besar perubahan nilai keluaran ketika nilai masukan suatu fungsi mengalami perubahan kecil. Konsep turunan ini memiliki hubungan erat dengan limit yang telah dipelajari sebelumnya.

## 1. Turunan Lahir dari Limit

Di titik $x_0$, turunan $f$ adalah limit dari perbandingan antara perubahan hasil dan perubahan masukan:

$$f'(x_0) = \lim_{x \to x_0} \frac{f(x) - f(x_0)}{x - x_0}$$

Kalau digambar, pecahan itu tak lain adalah **kemiringan garis sekan**, yaitu garis yang menembus kurva di dua titik. Rapatkan kedua titik itu terus-menerus ($\Delta x \to 0$), maka sang sekan berubah wujud menjadi **garis singgung (*tangent line*)** di $(x_0, f(x_0))$. Bila selisihnya ditulis sebagai $\Delta x$ atau $h$, bentuk umumnya menjadi:

$$f'(x) = \lim_{h \to 0} \frac{f(x + h) - f(x)}{h}$$

Selain tanda aksen $f'(x)$, kita juga sering menjumpai notasi Leibniz $\dfrac{dy}{dx}$, yang dibaca sebagai laju perubahan $y$ terhadap $x$.

## 2. Wujud Nyatanya: Kecepatan Sesaat

Misalkan $f(t)$ mencatat posisi benda pada waktu $t$. Turunan pertamanya, $f'(t)$, memberi tahu **seberapa cepat benda itu bergerak pada detik tersebut**. Ambil contoh bola yang dilempar ke atas dengan ketinggian $f(t) = -16t^2 + 48t + 4$. Kecepatannya tepat pada detik ke-1 adalah:

$$f'(1) = \lim_{t \to 1} \frac{f(t) - f(1)}{t - 1} = 16$$

## 3. Aturan Dasar yang Perlu Dipegang

* **Fungsi Konstan:** Untuk $f(x) = c$ (dengan $c$ bilangan real tetap), $f'(x) = 0$. Grafiknya mendatar, jadi tidak ada kemiringan sama sekali.
* **Fungsi Linear:** Untuk $f(x) = mx + b$, turunannya sama dengan gradien garisnya, yakni $f'(x) = m$.
* **Linearitas:** Penjumlahan dan pengurangan boleh diturunkan suku demi suku, sedangkan konstanta pengali cukup dibawa keluar:

$$\frac{d}{dx}\big[c \cdot f(x)\big] = c \cdot f'(x) \qquad \text{dan} \qquad \frac{d}{dx}\big[f(x) \pm g(x)\big] = f'(x) \pm g'(x)$$

## 4. Membuktikan Sendiri Turunan $x^2$

Mari lihat definisi limit beraksi pada $f(x) = x^2$:

$$f'(x) = \lim_{h \to 0} \frac{(x + h)^2 - x^2}{h} = \lim_{h \to 0} \frac{x^2 + 2xh + h^2 - x^2}{h}$$

Setelah $x^2$ saling meniadakan, keluarkan faktor $h$:

$$f'(x) = \lim_{h \to 0} \frac{h(2x + h)}{h} = \lim_{h \to 0} (2x + h) = 2x$$

## 5. Jalan Pintas: Aturan Pangkat (*Power Rule*)

Dari pola yang muncul saat menurunkan bentuk pangkat, lahirlah rumus umum untuk sembarang bilangan real $n$:

$$\frac{d}{dx}\left(x^n\right) = n \cdot x^{n-1}$$

Akar dan pecahan pun bisa ditangani, asalkan lebih dulu ditulis sebagai pangkat pecahan atau pangkat negatif:

$$\frac{d}{dx}\left(\sqrt{x}\right) = \frac{d}{dx}\left(x^{1/2}\right) = \frac{1}{2}x^{-1/2} = \frac{1}{2\sqrt{x}} \qquad \text{dan} \qquad \frac{d}{dx}\left(\frac{1}{x}\right) = \frac{d}{dx}\left(x^{-1}\right) = -x^{-2} = -\frac{1}{x^2}$$

Berbekal aturan ini dan sifat linearitas, polinomial panjang seperti $f(x) = x^7 - 4x^3 + x + 2$ bisa langsung diturunkan menjadi $f'(x) = 7x^6 - 12x^2 + 1$.

## 6. Menurunkan Dua Kali

Turunan kedua, ditulis $f''(x)$ atau $\dfrac{d^2y}{dx^2}$, diperoleh dengan menurunkan turunan pertama sekali lagi. Dalam fisika urutannya begini: $f(t)$ posisi, $f'(t)$ kecepatan, dan $f''(t)$ **percepatan**. Pada bola tadi, $f'(t) = -32t + 48$ sehingga $f''(t) = -32$, artinya percepatannya tetap.

## 7. Menaksir dengan Garis Singgung (*Linear Approximation*)

Di sekitar titik $x_0$, garis singgung sangat mirip dengan kurvanya. Karena itu, ia bisa dipakai untuk memperkirakan nilai fungsi:

$$f(x) \approx f(x_0) + f'(x_0)(x - x_0)$$

**Mencoba Menaksir:** Berapa kira-kira $2{,}01^2$? Gunakan $f(x) = x^2$ dengan $x_0 = 2$, di mana $f(2) = 4$ dan $f'(2) = 4$:

$$2{,}01^2 \approx 4 + 4(2{,}01 - 2) = 4 + 0{,}04 = 4{,}04$$

Nilai sebenarnya $4{,}0401$. Selisihnya sangat tipis, bukti bahwa taksiran ini ampuh untuk jarak yang kecil.

## Latihan Terbimbing

**Contoh 1: Pangkat Tiga.** Turunkan $f(x) = x^3$ lewat definisi limit.

*Jalan keluar:* Uraikan dulu $(x + h)^3 = x^3 + 3x^2h + 3xh^2 + h^3$:

$$f'(x) = \lim_{h \to 0} \frac{(x + h)^3 - x^3}{h} = \lim_{h \to 0} \frac{h(3x^2 + 3xh + h^2)}{h} = \lim_{h \to 0} (3x^2 + 3xh + h^2) = 3x^2$$

**Contoh 2: Bentuk Akar.** Turunkan $f(x) = \sqrt{x}$ lewat definisi limit.

*Jalan keluar:* Di sini sekawan dari materi limit kembali berguna:

$$f'(x) = \lim_{h \to 0} \frac{\sqrt{x+h} - \sqrt{x}}{h} \cdot \frac{\sqrt{x+h} + \sqrt{x}}{\sqrt{x+h} + \sqrt{x}} = \lim_{h \to 0} \frac{h}{h(\sqrt{x+h} + \sqrt{x})} = \frac{1}{2\sqrt{x}}$$

**Contoh 3: Grafik yang Mendatar.** Bagaimana perilaku grafik $f(x) = 10$ di $x = 4$?

*Jalan keluar:* Fungsinya konstan, sehingga $f'(x) = 0$ di mana pun. Artinya, grafik di titik itu rata, tidak menanjak dan tidak menurun.

## Uji Pemahaman (Quiz Week 5)

**1. Manakah bentuk yang benar untuk definisi turunan pertama $f'(x)$?**
A. $\displaystyle\lim_{h \to 0} \frac{f(x+h)+f(x)}{h}$
B. $\displaystyle\lim_{h \to 0} \frac{f(x+h)-f(x)}{h}$
C. $\displaystyle\lim_{h \to 0} \frac{f(x)-f(x+h)}{h}$
D. $\displaystyle\lim_{h \to 0} \frac{f(x+h)-f(x)}{x}$

<details><summary>Lihat Pembahasan</summary>
**Jawaban: B.**<br>
Perubahan keluaran, $f(x+h) - f(x)$, dibagi dengan perubahan masukan $h$ yang dibuat mendekati nol.
</details>

**2. Jika dilihat pada grafik, $f'(x_0)$ menunjukkan . . .**
A. Gradien garis singgung kurva $y = f(x)$ di titik $x_0$
B. Luas area di bawah kurva $y = f(x)$
C. Nilai koordinat $y$ pada titik $x_0$
D. Jarak kurva ke sumbu mendatar

<details><summary>Lihat Pembahasan</summary>
**Jawaban: A.**<br>
Angka turunan di suatu titik adalah kemiringan (*slope*) garis yang menyinggung kurva di sana.
</details>

**3. Bila $f(x) = 7$ untuk semua $x \in \mathbb{R}$, berapakah $f'(x)$?**
A. $7$ B. $x$ C. $0$ D. Tidak terdefinisi

<details><summary>Lihat Pembahasan</summary>
**Jawaban: C.**<br>
Nilainya tidak pernah naik ataupun turun, jadi laju perubahannya nol.
</details>

**4. Dengan definisi limit, turunan dari $f(x) = 3x + 2$ adalah . . .**
A. $2$ B. $x$ C. $3x$ D. $3$

<details><summary>Lihat Pembahasan</summary>
**Jawaban: D.**<br>
Selisih $f(x+h)$ dan $f(x)$ sama dengan $3h$. Begitu dibagi $h$, yang tersisa hanya $3$.
</details>

**5. Bentuk $\displaystyle\lim_{h \to 0} \frac{(x+h)^2-x^2}{h}$ adalah turunan dari fungsi . . .**
A. $f(x) = x^2$ B. $f(x) = x$ C. $f(x) = 2x$ D. $f(x) = x^2+h$

<details><summary>Lihat Pembahasan</summary>
**Jawaban: A.**<br>
Bandingkan dengan pola $\frac{f(x+h) - f(x)}{h}$. Terlihat bahwa $f(x) = x^2$.
</details>

**6. Berapakah nilai dari $\displaystyle\lim_{h \to 0} \frac{(x+h)^2-x^2}{h}$?**
A. $x^2$ B. $2x$ C. $x$ D. $0$

<details><summary>Lihat Pembahasan</summary>
**Jawaban: B.**<br>
Pecahannya menyusut menjadi $2x + h$, lalu menuju $2x$ saat $h \to 0$.
</details>

**7. Jika $s(t)$ adalah posisi sebuah partikel, apa arti $s'(t)$?**
A. Kecepatan sesaat partikel pada waktu $t$
B. Percepatan partikel pada waktu $t$
C. Total lintasan yang ditempuh
D. Posisi mula-mula partikel

<details><summary>Lihat Pembahasan</summary>
**Jawaban: A.**<br>
Sekali menurunkan posisi terhadap waktu menghasilkan kecepatan. Percepatan baru muncul pada turunan kedua.
</details>

**8. Fungsi $f$ dikatakan tidak dapat diturunkan (*non-differentiable*) di $x_0$ jika . . .**
A. $f(x_0) = 0$
B. $f$ kontinu di $x_0$
C. Limit $\displaystyle\lim_{h \to 0} \frac{f(x_0+h)-f(x_0)}{h}$ tidak ada
D. $f(x_0) < 0$

<details><summary>Lihat Pembahasan</summary>
**Jawaban: C.**<br>
Turunan ada hanya kalau limit tersebut ada. Contoh kegagalannya adalah pada sudut yang lancip atau garis singgung yang tegak.
</details>

**9. Menurut definisi limit, turunan pertama $f(x) = x^2 + 3x$ yaitu . . .**
A. $x+3$ B. $2x$ C. $2x+x$ D. $2x+3$

<details><summary>Lihat Pembahasan</summary>
**Jawaban: D.**<br>
Setelah disederhanakan diperoleh $2x + h + 3$, yang mendekati $2x + 3$ ketika $h \to 0$.
</details>

**10. Kenapa kita memakai limit $h \to 0$, bukan langsung mengisi $h = 0$?**
A. Karena substitusi langsung $h = 0$ menghasilkan bentuk tak tentu $\frac{0}{0}$ yang memerlukan penyederhanaan aljabar terlebih dahulu
B. Karena $h$ dilarang bernilai nol dalam aljabar
C. Karena limit tidak pernah sama dengan substitusi
D. Karena hanya merupakan kesepakatan penulisan simbol

<details><summary>Lihat Pembahasan</summary>
**Jawaban: A.**<br>
Mengisi $h = 0$ sejak awal membuat kita membagi nol dengan nol. Faktor $h$ di penyebut harus disingkirkan dulu lewat aljabar.
</details>

## Rekam Jejak di Kelas

Foto catatan kuliah tentang definisi turunan, notasi Leibniz, dan penurunan fungsi dasar:

![Definisi turunan melalui limit dan notasi dy/dx](/assets/images/week5_1.jpeg)

![Penurunan fungsi kuadrat dan fungsi konstan di papan tulis](/assets/images/week5_2.jpeg)

![Catatan tambahan aturan dasar turunan](/assets/images/week5_3.jpeg)

## Cerita dan Renungan
Pada minggu kelima, saya mulai memahami bahwa setiap materi dalam kalkulus mempunyai keterkaitan satu sama lain. Materi faktorisasi dan perkalian dengan bentuk sekawan yang sebelumnya terasa cukup sulit ternyata sangat membantu dalam proses pembuktian rumus turunan menggunakan definisi limit.

Setelah memahami proses terbentuknya turunan, saya tidak lagi menganggap *Power Rule* ($nx^{n-1}$) sebagai rumus yang hanya perlu dihafalkan. Saya mulai mengerti alasan di balik penggunaan aturan tersebut. Selain itu, contoh penerapan turunan dalam menghitung kecepatan sesaat dan memperkirakan nilai desimal tanpa bantuan kalkulator membuat saya menyadari bahwa kalkulus juga memiliki manfaat dalam kehidupan sehari-hari.