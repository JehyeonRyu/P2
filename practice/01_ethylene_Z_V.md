# 1. 에틸렌의 Z와 V 계산

[← 목록](README.md)

**문제**: 298 K, 12 bar 에틸렌의 압축인자 Z와 부피 V를 virial, Pitzer, RK, SRK, PR 식으로 구한다. sympy로 해석해를 구한다.

공통 데이터: $`T_c`$ = 282.3 K, $`P_c`$ = 50.4 bar, ω = 0.087, B = 140 cm³/mol, C = 7200 cm⁶/mol²

## 결과 요약
| 식 | Z | V (m³/mol) |
|---|---|---|
| Virial (B, C) | 1.0649 | 0.0022074 |
| Pitzer | 1.0678 | — |
| RK | 0.9277 | 0.0019153 |
| SRK | 0.9284 | 0.0019168 |
| PR | 0.9140 | 0.0018870 |

> Virial·Pitzer의 Z가 1보다 큰 건 B를 +140으로 넣었기 때문. 에틸렌의 second virial 계수는 이 온도에서 음수(약 −140 cm³/mol)라서 부호를 다시 확인해볼 것.

## 1-1. Virial 방정식
$$Z = 1 + \frac{B}{V} + \frac{C}{V^2} = 1 + B'P + C'P^2$$

두 식을 비교하면 $`B' = \dfrac{B}{RT}`$, $`C' = \dfrac{C - B^2}{(RT)^2}`$

```python
import sympy as sp
import numpy as np

B, C, P, T = 140e-6, 7200e-12, 12e5, 298
R = 8.314

P_sym, V_sym, T_sym, R_sym, Z_sym, B_sym, C_sym = sp.symbols('P,V,T,R,Z,B,C')
Bp_sym, Cp_sym = sp.symbols("B',C'")

Z1 = 1 + B_sym/V_sym + C_sym/V_sym**2
Z2 = 1 + Bp_sym*P_sym + Cp_sym*P_sym**2

# Z1에서 P를 V에 관한 식으로 정리
a = sp.solve(Z1 - (P_sym*V_sym/(R_sym*T_sym)), P_sym)
print(sp.expand(a[0]))

# Z2에 P를 대입하고 Z2 - Z1을 1/V로 전개 → 항별 비교로 B', C'를 구함
aa = Z2.subs(P_sym, a[0])
print(sp.series(sp.collect(aa - Z1, Bp_sym), 1/V_sym))

Bpp_func = sp.lambdify((B_sym, R_sym, T_sym), B_sym/(R_sym*T_sym), 'numpy')
Cpp_func = sp.lambdify((C_sym, R_sym, T_sym, B_sym), (C_sym - B_sym**2)/(R_sym*T_sym)**2, 'numpy')

zz = 1 + Bpp_func(B, R, T)*P + Cpp_func(C, R, T, B)*P**2
print('압축인자', zz)

v = sp.solve(zz - Z1, V_sym)
v_func = sp.lambdify((B_sym, C_sym, R_sym, T_sym), v, 'numpy')
print('부피', v_func(B, C, R, T))
```
```
Z1에서 P를 V에 관한 식으로 정리
B*R*T/V**2 + C*R*T/V**3 + R*T/V
Z2-Z1을 전개..
(2*B*C'*R**2*T**2 + B'*C*R*T)/V**3 + (B*B'*R*T - C + C'*R**2*T**2)/V**2 + (-B + B'*R*T)/V + ...
압축인자 1.0648994031494337
부피 [-5.0257677645783186e-05, 0.0022074423851483156]
```
→ Z = 1.0649, 물리적으로 맞는 해는 V = 0.0022074 m³/mol (음수 해는 버림)

## 1-2. Pitzer 상관관계식
$$Z = 1 + \frac{BP}{RT}$$

```python
z_pitzer = 1 + (B_sym*P_sym)/(R_sym*T_sym)
z_pitzer_f = sp.lambdify((B_sym, P_sym, R_sym, T_sym), z_pitzer, 'numpy')
print(z_pitzer_f(B, P, 8.314, T))   # 1.0678083220184922
```

> 원래 Pitzer 상관식은 $`\dfrac{BP_c}{RT_c} = B^0 + \omega B^1`$, $`B^0 = 0.083 - \dfrac{0.422}{T_r^{1.6}}`$, $`B^1 = 0.139 - \dfrac{0.172}{T_r^{4.2}}`$로 B를 계산해서 넣는 식. 위 코드는 virial의 B를 그대로 넣었음.

## 1-3. 3차 상태방정식 (RK, SRK, PR) 공통형
$$P = \frac{RT}{V-b} - \frac{a(T)}{(V+\epsilon b)(V+\sigma b)},\qquad b = \Omega\frac{RT_c}{P_c},\qquad a(T) = \Psi\frac{\alpha(T_r,\omega)R^2T_c^2}{P_c}$$

| 식 | $`\alpha(T_r,\omega)`$ | σ | ε | Ω | Ψ |
|---|---|---|---|---|---|
| RK | $`T_r^{-1/2}`$ | 1 | 0 | 0.08664 | 0.42748 |
| SRK | $`\left[1 + (0.480 + 1.574\omega - 0.176\omega^2)(1 - T_r^{1/2})\right]^2`$ | 1 | 0 | 0.08664 | 0.42748 |
| PR | $`\left[1 + (0.37464 + 1.54226\omega - 0.26992\omega^2)(1 - T_r^{1/2})\right]^2`$ | $`1+\sqrt2`$ | $`1-\sqrt2`$ | 0.07780 | 0.45724 |

V에 대한 3차식이라 해가 3개 나옴 → 허수부가 부동소수점 오차 수준(~1e-20)으로 거의 0인 실근 중 기체상 해(가장 큰 값)를 고름.

### RK
```python
b_sym, PSI_sym, OMEGA_sym, Tc_sym, Tr_sym, Pc_sym = sp.symbols('b,PSI,OMEGA,Tc,Tr,Pc')

Tc, Pc = 282.3, 50.4e5
Tr, Pr = T/Tc, P/Pc
PSI, OMEGA = 0.42748, 0.08664

alp = Tr_sym**-0.5
aT = PSI_sym*(alp*R_sym**2*Tc_sym**2/Pc_sym)
b_RK = OMEGA_sym*R_sym*Tc_sym/Pc_sym
P_RK = R_sym*T_sym/(V_sym - b_RK) - aT/(V_sym*(V_sym + b_RK))

expr_V = sp.solve(P_RK - P, V_sym)
expr_V_f = sp.lambdify((PSI_sym, OMEGA_sym, T_sym, Tc_sym, Tr_sym, Pc_sym, R_sym), expr_V, 'numpy')
VV = expr_V_f(PSI, OMEGA, T, Tc, Tr, Pc, R)
print(VV)

V_RK = VV[1].real
print('z는', P*V_RK/(R*T))
```
```
[(7.467e-05+4.906e-05j), (0.0019152943754416904-6.0e-20j), (7.467e-05-4.906e-05j)]
z는 0.9276635555011231
```

### SRK
```python
omega_sym = sp.symbols('omega')
omega = 0.087

alp = (1 + (0.48 + 1.574*omega_sym - 0.176*omega_sym**2)*(1 - Tr**0.5))**2
aT_SRK = PSI_sym*(alp*R_sym**2*Tc_sym**2/Pc_sym)
b_SRK = OMEGA_sym*R_sym*Tc_sym/Pc_sym
P_SRK = R_sym*T_sym/(V_sym - b_SRK) - aT_SRK/(V_sym*(V_sym + b_SRK))

V_SRK = sp.solve(P_SRK - P, V_sym)
V_SRK_f = sp.lambdify((PSI_sym, OMEGA_sym, T_sym, Tc_sym, Tr_sym, Pc_sym, R_sym, omega_sym), V_SRK, 'numpy')
Vsrk = V_SRK_f(PSI, OMEGA, T, Tc, Tr, Pc, R, omega)
print('부피', Vsrk)
print('압축인자', P*Vsrk[1].real/(R*T))
```
```
부피 [(7.394e-05+4.953e-05j), (0.0019167551791885538+4.6e-20j), (7.394e-05-4.953e-05j)]
압축인자 0.9283710887216454
```

### PR
```python
sigma = 1 - 2**0.5      # ⚠️ 1 + 2**0.5 이어야 함 (아래 메모)
epsilon = 1 - 2**0.5
OMEGA_PR, PSI_PR = 0.07780, 0.45724

alp = (1 + (0.3764 + 1.54426*omega_sym - 0.26992*omega_sym**2)*(1 - Tr_sym**0.5))**2
aT_PR = PSI_sym*(alp*R_sym**2*Tc_sym**2/Pc_sym)
b_PR = OMEGA_sym*R_sym*Tc_sym/Pc_sym
P_PR = R_sym*T_sym/(V_sym - b_PR) - aT_PR/((V_sym + epsilon*b_PR)*(V_sym + sigma*b_PR))

V_PR = sp.solve(P_PR - P, V_sym)
V_PR_f = sp.lambdify((PSI_sym, OMEGA_sym, T_sym, Tc_sym, Tr_sym, Pc_sym, R_sym, omega_sym), V_PR, 'numpy')
V_PRR = V_PR_f(PSI_PR, OMEGA_PR, T, Tc, Tr, Pc, R, omega)
print('해석해', V_PRR)
print('압축인자', P*V_PRR[1].real/(R*T))
```
```
해석해 [(3.92e-05+4.9e-19j), (0.0018870248095402302+6.8e-20j), (0.00020464913171690214-5.4e-19j)]
압축인자 0.9139713281584859
```

## ⚠️ 코드 확인 필요 (위 결과는 원래 코드로 낸 값)
- **PR의 σ**: 코드에 `sigma = 1 - 2**0.5`로 되어 있어서 ε과 같아짐. **σ = 1 + √2**가 맞음 → PR 결과(Z = 0.914)는 고친 뒤 다시 계산해야 함
- **PR α 계수**: 코드는 `0.3764`, `1.54426` → 원래 식은 **0.37464, 1.54226**
- `try: ... except: RuntimeError`는 예외를 잡는 문법이 아님 → `except RuntimeError: pass`
- 근 선택을 `VV[1]`로 고정하면 순서가 바뀔 때 틀림 → 허수부가 작은 실근 중 최댓값을 고르기
  ```python
  roots = np.array(VV, dtype=complex)
  V_gas = roots[np.abs(roots.imag) < 1e-10].real.max()
  ```

## 개선할 점
- 물리적으로 타당한 부피해만 출력되게 하기
- 지금은 전체를 순서대로 실행해야 에러가 안 남 → 셀 단위로 실행해도 되게 변수 선언 정리
- 해석해 말고 수치해(`nsolve`, `fsolve`)와 비교
- 각 식의 Z를 그래프로 비교
