# 2. Maxwell–Boltzmann 분포

[← 목록](README.md)

$$f(v) = 4\pi\left(\frac{m}{2\pi kT}\right)^{3/2}v^2\exp\left(-\frac{mv^2}{2kT}\right)$$

N₂ (m = 4.65×10⁻²⁶ kg), 300 K vs 600 K 비교. 개선사항(식 위치 고정, peak 표시)까지 반영한 최종 코드:

```python
import numpy as np
import matplotlib.pyplot as plt

v = np.linspace(0, 2000, 500)   # 속도 범위
m = 4.65e-26                    # N2 분자 질량 (kg)
k = 1.38e-23                    # 볼츠만 상수

def f(v, T):
    return 4*np.pi*(m/(2*np.pi*k*T))**1.5 * v**2 * np.exp(-m*v**2/(2*k*T))

T1, T2 = 300, 600
f1, f2 = f(v, T1), f(v, T2)

plt.plot(v, f1, label="300 K", color='blue')
plt.plot(v, f2, label="600 K", color='red')

# peak(최빈 속도) 위치 표시
plt.axvline(v[np.argmax(f1)], color='blue', linestyle='--')
plt.axvline(v[np.argmax(f2)], color='red', linestyle='--')

plt.xlabel("Speed (v)")
plt.ylabel("f(v)")
plt.title("Maxwell–Boltzmann Distribution")

# 축 기준 좌표로 식을 항상 오른쪽 위에 고정 (r = raw string)
plt.text(0.95, 0.95,
         r"$f(v)=4\pi \left(\frac{m}{2\pi kT}\right)^{3/2} v^2 e^{-\frac{mv^2}{2kT}}$",
         transform=plt.gca().transAxes, ha='right', va='top', fontsize=10)

plt.legend()
plt.show()
```

## 개선한 점
- 처음엔 식 위치를 `plt.text(1000, 0.00175, ...)`처럼 데이터 좌표로 정함 → 온도가 바뀌면 그래프 밖으로 나갈 수 있음 → `transform=transAxes`로 고정
- 최빈 속도 $`v_p = \sqrt{2kT/m}`$를 점선으로 표시 → 온도가 올라가면 peak가 오른쪽으로 가고 낮아지는 게 바로 보임
