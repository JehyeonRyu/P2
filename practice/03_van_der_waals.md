# 3. van der Waals 상태방정식 (제논)

[← 목록](README.md)

$$\left(P + \frac{an^2}{V^2}\right)(V - nb) = nRT$$

제논: a = 4.19 L²·bar/mol², b = 0.0511 L/mol. 임계 온도 289.7 K를 포함한 여러 온도에서 등온선 그리기.

임계점 (변곡점, $`\partial P/\partial V = \partial^2P/\partial V^2 = 0`$):

$$T_c = \frac{8a}{27Rb}\approx 289.7\ \text{K},\qquad P_c = \frac{a}{27b^2}\approx 58.4\ \text{bar},\qquad V_c = 3b\approx 0.153\ \text{L/mol}$$

최종 코드 (범례에 Tc 표시 + 임계점 강조):
```python
import numpy as np
import matplotlib.pyplot as plt

a, b, R = 4.19, 0.0511, 0.08314   # 1 mol 기준

Tc = 8*a/(27*R*b)
Pc = a/(27*b**2)
Vc = 3*b

V = np.linspace(0.06, 0.6, 500)
for T in [200, 250, 289.7, 350]:
    P = R*T/(V - b) - a/V**2
    label = f'T = {T}K'
    if T == 289.7:
        label += ' (Tc, Critical Temp)'
    plt.plot(V, P, label=label)

plt.plot(Vc, Pc, 'ro', markersize=10, label='Critical Point')
plt.axvline(x=Vc, color='gray', linestyle='--', alpha=0.5)
plt.axhline(y=Pc, color='gray', linestyle='--', alpha=0.5)

plt.ylim(-100, 300)
plt.xlim(0.05, 0.6)
plt.title('Critical Point on vdW Isotherms (Xe)')
plt.xlabel('Molar Volume (V, L/mol)')
plt.ylabel('Pressure (P, bar)')
plt.axhline(0, color='black', linewidth=0.5)
plt.grid(True, linestyle=':', alpha=0.6)
plt.legend(loc='upper right')
plt.show()
```

## 개선한 점
1. 범례에 임계 온도 표시 (`if T == 289.7` 조건문)
2. 임계점을 빨간 점 + 회색 점선으로 강조

## 해석
- T < Tc: 등온선이 위아래로 꺾임 (vdW loop, 기–액 공존 구간). 압력이 음수까지 내려가기도 함 → 실제로는 Maxwell 등면적 규칙으로 수평선 처리
- T = Tc: 꺾임이 사라지고 임계점에서 변곡점만 남음
- T > Tc: 단조감소, 이상기체에 가까워짐
