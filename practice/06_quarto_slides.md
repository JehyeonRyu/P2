# 6. Quarto로 발표자료 만들기

[← 목록](README.md)

이날 한 것: Quarto로 슬라이드 만들기 → 글씨 크기 조절 → 글씨체 변경 → PowerPoint(.pptx)로 뽑기

예제 파일은 [`quarto/`](../quarto) 폴더에 있다. 이 문서의 내용을 전부 실제로 적용해본 슬라이드다.

| 파일 | 역할 |
|---|---|
| [`slides.qmd`](../quarto/slides.qmd) | 슬라이드 원본 (revealjs + pptx 동시 출력) |
| [`custom.scss`](../quarto/custom.scss) | revealjs용 글씨체·글씨 크기·색 설정 |
| [`template.pptx`](../quarto/template.pptx) | PPT 출력용 템플릿 (글씨체·색은 여기서) |
| [`slides.pptx`](../quarto/slides.pptx) | 렌더링 결과 PPT |

---

## 1. 기본: 슬라이드 만들기

### 설치와 실행
- Quarto 설치: https://quarto.org/docs/get-started/
- VS Code를 쓰면 Quarto 확장을 설치하면 편함

```bash
quarto preview slides.qmd                 # 고칠 때마다 브라우저에서 바로 갱신
quarto render slides.qmd                  # YAML에 적힌 형식 전부 출력
quarto render slides.qmd --to pptx        # PPT만
```

### YAML 헤더
```yaml
---
title: "발표 제목"
subtitle: "부제"
author: "이름"
date: today
format:
  revealjs:
    theme: [default, custom.scss]
    slide-number: true      # 오른쪽 아래 쪽번호
    transition: slide       # 넘김 효과 (none, fade, slide, convex, concave, zoom)
    footer: "아래 고정 문구"
---
```

### 슬라이드 나누기
| 문법 | 결과 |
|---|---|
| `# 제목` | 섹션(구분) 슬라이드 |
| `## 제목` | 일반 슬라이드 |
| `---` | 제목 없는 새 슬라이드 |

### 자주 쓰는 문법
````markdown
## 순서대로 나타나는 목록
::: {.incremental}
- 첫 번째
- 두 번째
:::

## 잠깐 멈추기
첫 문장
. . .
클릭하면 나오는 문장

## 두 단 나누기
:::: {.columns}
::: {.column width="50%"}
왼쪽
:::
::: {.column width="50%"}
오른쪽
:::
::::

## 발표자 노트
::: {.notes}
발표 중 키보드 S → 발표자 화면에서만 보임
:::

## 배경색 {background-color="#0f4c5c"}
````

- 수식은 마크다운처럼 `$PV=nRT$`, `$$ ... $$` 그대로 쓰면 됨
- 코드 블록도 그대로 들어가고 문법 색이 자동으로 입혀짐

---

## 2. 글씨 크기 조절

### ① 슬라이드 전체 — `custom.scss`
```scss
/*-- scss:defaults --*/
$presentation-font-size-root: 32px;   // 본문 기준 크기 (기본 40px)
$presentation-h1-font-size: 2.2em;    // # 제목 (기본 2.5em)
$presentation-h2-font-size: 1.4em;    // ## 제목 (기본 1.6em)
$presentation-line-height: 1.4;       // 줄 간격 (기본 1.3)
```
YAML에서 `theme: [default, custom.scss]` 로 연결. 기준 크기 하나만 바꿔도 전체가 같이 커지고 작아진다.

### ② 슬라이드 하나만 — `.smaller`, `.scrollable`
```markdown
## 내용 많은 슬라이드 {.smaller}
## 넘치면 스크롤 {.scrollable}
```
- `.smaller`: 그 슬라이드 글씨를 줄임 (기본 0.7배, `$presentation-font-smaller` 로 조절)
- 모든 슬라이드에 적용하려면 YAML에 `smaller: true`

### ③ 글자 일부만
```markdown
[작은 글씨]{style="font-size: 60%"}
[큰 글씨]{style="font-size: 150%"}

::: {style="font-size: 0.7em"}
이 블록 전체를 0.7배로
:::
```

### ④ 화면에 꽉 차게
```markdown
::: {.r-fit-text}
BIG TEXT
:::
```

---

## 3. 글씨체 변경

`custom.scss` 의 `scss:defaults` 부분에서 바꾼다.

```scss
/*-- scss:defaults --*/
@import url('https://fonts.googleapis.com/css2?family=Noto+Sans+KR:wght@400;700&display=swap');

$font-family-sans-serif: "Noto Sans KR", sans-serif;   // 본문
$presentation-heading-font: "Noto Sans KR", sans-serif; // 제목
$font-family-monospace: "JetBrains Mono", monospace;    // 코드
```

1. [Google Fonts](https://fonts.google.com/)에서 폰트 고르고 **Get embed code** → `@import` 주소 복사
2. 변수에 폰트 이름 넣기
3. 한글 폰트 추천: Noto Sans KR, Nanum Gothic, Gowun Dodum (Google Fonts에 있음)

특정 부분만 따로 꾸미려면 `scss:rules` 에 클래스를 만든다:
```scss
/*-- scss:rules --*/
.reveal .slide .highlight { color: #0f766e; font-weight: 700; }
```
```markdown
[강조할 문장]{.highlight}
```

> 내장 테마도 있음: `theme: dark`, `simple`, `serif`, `solarized`, `moon`, `night` 등. `theme: [simple, custom.scss]` 처럼 섞어 쓸 수 있다.

---

## 4. PowerPoint(.pptx)로 만들기

### 같은 파일로 PPT 출력
```yaml
format:
  revealjs:
    theme: [default, custom.scss]
  pptx:
    reference-doc: template.pptx
```
`quarto render slides.qmd` 한 번에 `slides.html` 과 `slides.pptx` 둘 다 나온다.

### PPT 글씨체·색 바꾸기
`custom.scss` 는 revealjs(HTML)에만 적용된다. PPT는 **템플릿 파일**이 디자인을 정한다.

1. 기본 템플릿 뽑기
   ```bash
   quarto pandoc -o template.pptx --print-default-data-file reference.pptx
   ```
2. PowerPoint에서 `template.pptx` 열기 → **보기 → 슬라이드 마스터** → 글씨체·크기·색·배경 수정 → 저장
3. YAML에 `reference-doc: template.pptx` → 다시 렌더링

학교 PPT 양식이 있으면 그 파일을 템플릿으로 써도 된다. 단, 레이아웃 이름이 아래와 같아야 한다.

### 슬라이드가 어떤 레이아웃으로 들어가나
| 마크다운 | PPT 레이아웃 |
|---|---|
| YAML의 title / author / date | Title Slide |
| `#` 제목 | Section Header |
| `:::: {.columns}` (2단) | Two Content |
| 글 + 그림 | Content with Caption |
| 그 외 | Title and Content |

### PPT에서 되는 것 / 안 되는 것
- 됨: `.incremental`, `.columns`, `.notes`(발표자 노트), `{background-image="..."}`
- 안 됨 (revealjs 전용): `. . .`, `.smaller`, `.scrollable`, `.r-fit-text`, `[..]{style=...}`
- 그래서 PPT로 낼 발표는 레이아웃을 단순하게 쓰고, 꾸미기는 템플릿에서 하는 게 편하다.

---

## 참고
- Quarto revealjs: https://quarto.org/docs/presentations/revealjs/
- 테마·글씨 변수: https://quarto.org/docs/presentations/revealjs/themes.html
- PowerPoint: https://quarto.org/docs/presentations/powerpoint.html
