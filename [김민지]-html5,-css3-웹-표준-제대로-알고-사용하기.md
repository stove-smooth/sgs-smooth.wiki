## 문서 소개
Doit! HTML5 + CSS3 웹 표준의 정석을 읽고 프로젝트에 적용한다

### HTML 문서 기본 구조 살펴보기

```
<!DOCTYPE html>
<html lang="ko">
  <head>
    <meta charset="utf-8" />
    <title><%= htmlWebpackPlugin.options.title %></title>
  </head>
  <body>
    <noscript>
    </noscript>
    <div id="app"></div>
    <!-- built files will be auto injected -->
  </body>
</html>
```
`<!DOCTYPE html> or <!doctype html>`

- 현재 문서가 HTML5 언어로 작성된 웹 문서임을 명시

`<html></html>`

- 웹 문서의 시작과 끝을 나타냄
- 웹 브라우저가 <html>태그를 만나면 </html>까지의 소스를 읽어 HTML 문법에 맞추어 브라우저에 표시
- lang이라는 속성을 사용해 문서에서 사용할 언어 지정 가능 (시각 장애인들을 위한 화면 낭독기에서 언어 인지/검색 엔진에서 언어 확인 가능)

`<head></head>`

- 웹 브라우저가 웹 문서를 해석하기 위해 필요한 정보
- title 태그만 브라우저 창에 표시됨
- meta 태그는 문자 인코딩 방법 및 문서의 키워드와 요약 정보 지정

`<body></body>`

- 실제로 웹 브라우저 화면에 나타날 내용
