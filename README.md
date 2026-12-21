# HyunJune-Na.github.io

## 문서 CV (CV.pdf)

`cv.tex`가 문서 CV의 원본이고 `CV.pdf`는 여기서 빌드한 결과물이다.

```sh
xelatex cv.tex && mv cv.pdf CV.pdf
```

한글은 `\kr{...}`로 감싼다. 맥에서는 Arial / Apple SD Gothic Neo, 그 외에는 Liberation Sans / Noto Sans CJK KR을 쓴다.
