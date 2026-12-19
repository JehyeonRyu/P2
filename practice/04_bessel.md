# 4. 제1종 Bessel 함수

[← 목록](README.md)

$$J_n(x) = \sum_{k=0}^{\infty}\frac{(-1)^k}{k!\,\Gamma(n+k+1)}\left(\frac{x}{2}\right)^{2k+n}$$

## 처음 코드
```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.special import jv

plt.style.use('bmh')
x = np.linspace(0, 20, 500)

plt.figure(figsize=(8, 5))
for m in range(5):
    plt.plot(x, jv(m, x), label=f'$J_{m}(x)$')

plt.ylim(-0.6, 1.0)
plt.axhline(0, color='black', linewidth=1)
plt.xlabel('x')
plt.ylabel('$J_m(x)$')
plt.legend()
plt.show()
```

## 개선 반영 코드
```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.special import jv

plt.style.use('bmh')
x = np.linspace(0, 30, 800)          # 범위를 늘려 감쇠가 잘 보이게
colors = plt.cm.viridis(np.linspace(0, 0.9, 5))

plt.figure(figsize=(8, 5))
for m in range(5):
    plt.plot(x, jv(m, x), color=colors[m], label=f'$J_{m}(x)$')

plt.ylim(-0.6, 1.0)
plt.axhline(0, color='black', linewidth=1)
plt.grid(True, linestyle='--', alpha=0.6)
plt.xlabel('x')
plt.ylabel('$J_n(x)$')
plt.title('Bessel Functions of the First Kind $J_n(x)$', fontsize=14, pad=15)
plt.text(0.97, 0.95,
         r'$J_n(x) = \sum_{k=0}^{\infty} \frac{(-1)^k}{k!\,\Gamma(n+k+1)} \left(\frac{x}{2}\right)^{2k+n}$',
         transform=plt.gca().transAxes, ha='right', va='top', fontsize=12,
         bbox=dict(facecolor='white', alpha=0.7, edgecolor='none'))
plt.legend(loc='lower right', frameon=False)
plt.show()
```

## 개선한 점
1. 제목과 정의식 추가 → 무슨 그래프인지 바로 알 수 있게
2. grid 추가 → 진동하며 감쇠하는 함수라 영점·극값 읽기 쉬움
3. 범례 위치 고정, `frameon=False`로 깔끔하게
4. 차수가 많아질 때를 대비해 `viridis` 컬러맵 사용
5. x 범위를 늘려 감쇠가 더 잘 보이게

## 특징
- $`J_0(0) = 1`$, n ≥ 1이면 $`J_n(0) = 0`$
- 차수가 높을수록 첫 봉우리가 오른쪽으로 감
- x가 크면 $`J_n(x) \approx \sqrt{\dfrac{2}{\pi x}}\cos\left(x - \dfrac{n\pi}{2} - \dfrac{\pi}{4}\right)`$ → 진폭이 $`1/\sqrt{x}`$로 감쇠
