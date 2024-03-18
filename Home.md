Integral terdiri dari beberapa jenis:
1.
2.




## Metode integral

Untuk menghitung integral dari \(f(x) = x\) dengan batas dari \(x = 0\) hingga \(x = 1\), kita menggunakan rumus integral tentu:

\[ \int_{0}^{1} x \, dx \]

Kita harus mengintegrasikan \(f(x)\) terhadap variabel \(x\) dari batas bawah \(x = 0\) hingga batas atas \(x = 1\).

Integral dari \(x\) terhadap \(x\) adalah:

\[ \frac{x^2}{2} \]

Jadi, integral dari \(f(x) = x\) dari \(x = 0\) hingga \(x = 1\) adalah:

\[ \left[ \frac{x^2}{2} \right]_{0}^{1} \]

\[ = \left( \frac{1^2}{2} \right) - \left( \frac{0^2}{2} \right) \]

\[ = \left( \frac{1}{2} \right) - \left( \frac{0}{2} \right) \]

\[ = \frac{1}{2} - 0 \]

\[ = \frac{1}{2} \]

Jadi, integral dari \(f(x) = x\) dari \(x = 0\) hingga \(x = 1\) adalah \( \frac{1}{2} \).


## Metode Riemann
Baik, mari kita coba menggunakan metode Riemann dengan delta x yang berbeda untuk menghitung luas area di bawah kurva \(f(x) = x\) dari \(x = 0\) hingga \(x = 1\).

Kita akan menggunakan dua nilai delta x yang berbeda: 0.1 dan 0.01.

1. Delta x = 0.1:
Dalam kasus ini, kita akan memiliki 10 subinterval, karena \( \frac{1}{0.1} = 10 \).
Luas setiap subinterval adalah \( f(x_i) \cdot \Delta x \), di mana \( f(x_i) = x_i \), sehingga luas setiap subinterval adalah \( x_i \cdot 0.1 \).
Jumlahkan luas dari semua subinterval untuk mendapatkan luas total di bawah kurva.

\[ \text{Luas} = \sum_{i=1}^{10} x_i \cdot 0.1 \]

\[ = (0 + 0.1 + 0.2 + ... + 0.9 + 1) \cdot 0.1 \]

\[ = \frac{10 \cdot 11}{2} \cdot 0.1 \]

\[ = \frac{55}{2} \cdot 0.1 \]

\[ = 2.75 \]

2. Delta x = 0.01:
Dalam kasus ini, kita akan memiliki 100 subinterval, karena \( \frac{1}{0.01} = 100 \).
Luas setiap subinterval adalah \( f(x_i) \cdot \Delta x \), di mana \( f(x_i) = x_i \), sehingga luas setiap subinterval adalah \( x_i \cdot 0.01 \).
Jumlahkan luas dari semua subinterval untuk mendapatkan luas total di bawah kurva.

\[ \text{Luas} = \sum_{i=1}^{100} x_i \cdot 0.01 \]

\[ = (0 + 0.01 + 0.02 + ... + 0.99 + 1) \cdot 0.01 \]

\[ = \frac{100 \cdot 101}{2} \cdot 0.01 \]

\[ = \frac{5050}{2} \cdot 0.01 \]

\[ = 25.25 \]

Dengan demikian, kita telah menghitung luas area di bawah kurva \(f(x) = x\) dari \(x = 0\) hingga \(x = 1\) dengan menggunakan metode Riemann dan delta x yang berbeda.


## ##Metode Riemann dengan 1.000.000 sub interval

Dalam kasus ini, kita akan memiliki 1.000.000 subinterval, karena \( \frac{1}{0.000001} = 1.000.000 \).
Luas setiap subinterval adalah \( f(x_i) \cdot \Delta x \), di mana \( f(x_i) = x_i \), sehingga luas setiap subinterval adalah \( x_i \cdot 0.000001 \).
Jumlahkan luas dari semua subinterval untuk mendapatkan luas total di bawah kurva.

\[ \text{Luas} = \sum_{i=1}^{1,000,000} x_i \cdot 0.000001 \]

\[ = (0 + 0.000001 + 0.000002 + ... + 0.999999 + 1) \cdot 0.000001 \]

\[ = \frac{1}{2} \cdot (0.999999 \cdot 0.000001 + 0.000001 \cdot 0.000001 + 1) \]

\[ = \frac{1}{2} \cdot (0.999999 \cdot 0.000001 + 1) \]

\[ = \frac{1}{2} \cdot (0.000000999999 + 1) \]

\[ = \frac{1}{2} \cdot (1.000000999999) \]

\[ \approx 0.500001 \]

Jadi, dengan menggunakan delta x yang lebih kecil, yaitu 0.000001, luas area di bawah kurva \(f(x) = x\) dari \(x = 0\) hingga \(x = 1\) adalah sekitar \(0.500001\). Hal ini lebih mendekati nilai 0.5, yang merupakan hasil yang diharapkan.
