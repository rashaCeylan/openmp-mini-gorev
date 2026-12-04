# OpenMP Mini Görev


## Ortam
- İşlemci: 11th Gen Intel Core i5-11300H @ 3,10 GHz (4 çekirdek / 8 mantıksal işlemci)
- GCC: 13.3.0 (Ubuntu 24.04, WSL)

## Mini görev
Dizinin ortalamasını ve en büyük elemanını hesaplayan döngü şu yönergeyle paralelleştirildi:

    #pragma omp parallel for reduction(+:toplam) reduction(max:enb)

Derleme: `gcc -O2 -fopenmp 10_mini_gorev.c -o mini_gorev`

## Sonuçlar

| Thread | Süre (s) | Hızlanma | Ortalama | En büyük |
|---|---|---|---|---|
| 1 | 0,0648 | 1,00 | 49,950000 | 99,9 |
| 2 | 0,0298 | 2,17 | 49,950000 | 99,9 |
| 4 | 0,0178 | 3,64 | 49,950000 | 99,9 |
| 8 | 0,0304 | 2,13 | 49,950000 | 99,9 |

Sonuçlar tüm thread sayılarında seri sürümle aynıdır.
