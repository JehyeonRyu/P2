# 5. 수소 원자 2pz 오비탈

[← 목록](README.md)

참고: 공학수학 2, 14.7절 Elliptic PDE — hydrogen atom 부분 (슈뢰딩거 방정식 해 풀이)

## 개념과 식
- 주양자수 n = 2, 방위양자수 l = 1, 자기양자수 m = 0 → **2p<sub>z</sub>**
- 확률밀도 = 파동함수의 제곱:

$$|\psi_{nlm}(r,\theta,\phi)|^2 = |R_{nl}(r)|^2\,|Y_{lm}(\theta,\phi)|^2$$

- **방사 부분** (핵으로부터 거리 r에 따른 분포, 보어 반지름 $`a_0`$ = 1로 둬도 됨):

$$R_{nl}(r) = \sqrt{\left(\frac{2}{na_0}\right)^3\frac{(n-l-1)!}{2n\,(n+l)!}}\;e^{-r/na_0}\left(\frac{2r}{na_0}\right)^l L_{n-l-1}^{2l+1}\!\left(\frac{2r}{na_0}\right)$$

  L: 연관 Laguerre 다항식 → `scipy.special.genlaguerre`
- **각도 부분** (구면 조화함수):

$$Y_{lm}(\theta,\phi) = (-1)^m\sqrt{\frac{2l+1}{4\pi}\frac{(l-m)!}{(l+m)!}}\,P_l^m(\cos\theta)\,e^{im\phi}$$

  P: 연관 Legendre 다항식 (공수 1 기말 범위) → `scipy.special.sph_harm_y`

## 코드
```python
import math
import numpy as np
import matplotlib.pyplot as plt
from scipy.special import sph_harm_y, genlaguerre

n, l, m = 2, 1, 0          # 주/방위/자기 양자수
grid_size, range_lim = 50, 10

x = np.linspace(-range_lim, range_lim, grid_size)
X, Y, Z = np.meshgrid(x, x, x)

# 구면좌표로 변환 (3D 격자 X, Y, Z 사용)
r = np.sqrt(X**2 + Y**2 + Z**2)
r[r == 0] = 1e-10
polar = np.arccos(Z / r)        # 극각 θ
azimuth = np.arctan2(Y, X)      # 방위각 φ

rho = 2*r/n
radial = np.sqrt((2/n)**3 * math.factorial(n-l-1) / (2*n*math.factorial(n+l))) \
         * np.exp(-rho/2) * rho**l * genlaguerre(n-l-1, 2*l+1)(rho)
angular = sph_harm_y(l, m, polar, azimuth)

density = np.abs(radial*angular)**2

xf, yf, zf, df = X.ravel(), Y.ravel(), Z.ravel(), density.ravel()
mask = df > df.max()*0.01
print(f"그려질 점의 개수: {mask.sum()}개")

fig = plt.figure(figsize=(12, 10))
ax = fig.add_subplot(111, projection='3d')
img = ax.scatter(xf[mask], yf[mask], zf[mask],
                 s=df[mask]/df.max()*50,   # 밀도에 비례한 점 크기
                 c=df[mask], cmap='magma',  # 밀도에 따라 색
                 alpha=0.3, edgecolors='none')
ax.set_title(f'Hydrogen Orbital Density (n={n}, l={l}, m={m})')
for set_lim in (ax.set_xlim, ax.set_ylim, ax.set_zlim):
    set_lim(-range_lim, range_lim)
fig.colorbar(img, ax=ax, label='Probability Density', pad=0.1)
plt.show()
```

> 원래 코드에서 고친 부분: 극각·방위각을 1차원 `x, y, z`로 계산하고 `r`도 1차원으로 다시 덮어써서 3D 격자와 모양이 안 맞았음 → 모두 `X, Y, Z`로 계산. 빈 figure를 한 번 더 만들던 부분도 정리.

## 해석
- z축 위아래로 **아령 두 개** → p<sub>z</sub> 모양
- z = 0인 xy평면에는 점이 거의 없음 → 2p<sub>z</sub>의 **각 마디면(nodal plane)**. 2p는 n − l − 1 = 0이라 방사 마디는 없음
- 색이 밝은 점이 밀집된 곳 → 확률밀도가 가장 큰 영역

## 더 해볼 것
- n = 1, l = 0, m = 0 (1s): 가장 기본인 구형 → 처음 확인용으로 좋음
- n = 3, l = 2, m = 0 (3d<sub>z²</sub>) 등 더 복잡한 모양 구현
