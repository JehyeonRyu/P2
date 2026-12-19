# P2

코딩 동아리 P2 활동 기록 — 화학공학·물리화학 문제를 Python으로 풀고 시각화한다.

## Practice

| # | 주제 | 다루는 내용 | 사용 도구 |
|:-:|---|---|---|
| 1 | [에틸렌의 Z와 V](practice/01_ethylene_Z_V.md) | 298 K, 12 bar 에틸렌의 압축인자 — Virial, Pitzer, RK, SRK, PR 비교 | SymPy |
| 2 | [Maxwell–Boltzmann 분포](practice/02_maxwell_boltzmann.md) | N₂ 분자 속력 분포의 온도 의존성, 최빈 속력 | NumPy, Matplotlib |
| 3 | [van der Waals 상태방정식](practice/03_van_der_waals.md) | 제논 등온선, 임계점 계산과 표시 | NumPy, Matplotlib |
| 4 | [제1종 Bessel 함수](practice/04_bessel.md) | $`J_n(x)`$의 진동·감쇠 특성 | SciPy |
| 5 | [수소 원자 2pz 오비탈](practice/05_hydrogen_2pz.md) | 방사 함수 × 구면 조화함수로 확률밀도 3D 시각화 | SciPy, Matplotlib 3D |
| 6 | [Quarto로 발표자료 만들기](practice/06_quarto_slides.md) | revealjs 슬라이드, 글씨 크기·글씨체 변경, PowerPoint 출력 | Quarto |

## Structure

```
P2/
├── practice/                 # 주제별 정리 (식 · 코드 · 결과 · 개선점)
│   ├── 01_ethylene_Z_V.md
│   ├── 02_maxwell_boltzmann.md
│   ├── 03_van_der_waals.md
│   ├── 04_bessel.md
│   ├── 05_hydrogen_2pz.md
│   └── 06_quarto_slides.md
└── quarto/                   # Quarto 발표자료 예제
    ├── slides.qmd            # 슬라이드 원본 (revealjs + pptx)
    ├── custom.scss           # 글씨체·글씨 크기 설정
    ├── template.pptx         # PPT 템플릿
    └── slides.pptx           # 렌더링 결과
```

## Environment

```bash
pip install numpy scipy sympy matplotlib
```

발표자료는 [Quarto](https://quarto.org/docs/get-started/) 설치 후 `quarto render quarto/slides.qmd`.

- 에틸렌 문서의 코드 블록은 위에서부터 순서대로 실행해야 한다 (앞 블록의 변수를 이어 씀).
- `sph_harm_y`는 SciPy 1.15 이상에서 사용 가능.
