Welcome to the Integral wiki!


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
