# 문서 소개
Doit! HTML5 + CSS3 웹 표준의 정석을 읽고 프로젝트에 적용한다

## HTML5 태그

### 📋 HTML 문서 기본 구조 살펴보기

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

### 📋 텍스트 관련 태그

📕 **텍스트를 묶어주는 태그**


|`<hn>제목</hn>`|`<p>텍스트 단락</p>`|`<pre>텍스트</pre>`|
|----|---|---|
|- 각 웹 콘텐츠 영역에서 제목을 표시할 때 사용하는 태그|- 입력한 내용 압뒤로 빈줄이 생기며 텍스트 단락이 만들어짐|- 소스에 표시한 공백이 그대로 표시됨.|
|- h1 > h2 > h3 > h4 > h5 > h6||- 프로그램 소스를 표시할 때 유용|

|`<br>`|`<blockquote>인용내용</blockquote>`|`<hr>`|
|---|---|---|
|- 줄을 바꿀 위치에 <br>태그 사용. 닫는 태그 없음|- 다른 텍스트보다 안으로 들여 써짐|- 수평 줄 생김|
|||- 주제가 바뀔 때 분위기 전환용으로 사용(html5)|

📕 **텍스트를 한 줄로 표시하는 태그**

|`<stong><b>`|`<em><i>`|`<mark>`|
|---|---|---|
|- 굵게 표시|- 이탤릭채로 표시|- 배경색이 노랑으로 표시됨|
|- strong은 중요한 내용이라 강조해야할 경우|- em은 중요한 내용이라 강조해야할 경우||

|`<q>`|`<span>`|`<div>`|
|---|---|---|
|- 인용 내용 표시 |- css효과를 주기 위해 글을 묶기 위해 사용|- css효과를 주기 위해 글을 묶기 위해 사용|
|- 줄바꿈 없고, 앞뒤 ""이 추가됨|- 인라인 묶기|- 단락으로 묶기|

📕 **목록을 만들어주는 태그**

|`<ul>,<li>`|`<ol>,<li>`|`<dl><dt><dd>`|
|---|---|---|
| - 순서 없는 목록 |- 순서 목록|- 설명 목록|
| - 앞에 점이 붙여짐|- 각 항목 앞에 숫자가 붙여짐|- dl안의 하나의 dt(제목) 여러개의 dd (설명)태그 존재|


* ol의 type 속성 : 숫자 변경(a는 알파벳), -start 속성 : 시작 번호 수정 - reserved : 역순으로 표시

* 여러 항목이 나열될 때 `</li>` 태그를 생략해도 다음에오는 `<li>`태그를 만나면 자동으로 그전에`</li>`태그가 있었던 것처럼 동작


### 📋 이미지와 하이퍼링크

📒  **이미지**

```
<img src="경로" alt="이미지를 설명하는 대체 텍스트">
```
- alt: 이미지를 표시할 수 없는 상황일 경우 대체 텍스트로 표기. 화면 낭독기가 읽어줌 (웹 접근성 표준)
- width, height로 이미지 크기 조정 가능 but, 이미지 파일의 용량은 그대로


|`<figure>`|`<figcaption>`|
|---|---|
|-설명글을 붙일 대상을 묶음|- 대체 텍스트를 화면 낭독기가 읽어줌, 이미지를 표시할 수 없는 상황일 경우 대체하는 텍스트|

```
<figure>
  <img src="경로" alt="이미지">
  <figcaption>이 이미지는 ~ 하는 이미지</figcaption>
<figure>
```

📒 **하이퍼링크**

```
<a href="링크할 주소"" 속성></a>
```
|`rel`|`target`|`download`|`hreflang`|`type`|
|---|---|---|---|---|
|- 현재 문서와 링크한 문서의 관계 명시|- 링크한 내용이 표시될 창 지정(기본값: _self)|- 링크한 내용을 다운로드|- 링크한 문서의 언어 지정|- 링크한 문서의 유형|

* 앵커 - 한 페이지 안에서 점프하기

```
<태그 id="앵커 이름">텍스트 또는 이미지</태그>
<a href="#앵커 이름">텍스트 또는 이미지</a>

a태그의 href 속성을 통해 원하는 위치로 이동가능
```

- usemap 속성, <map><area>태그를 통해 한 이미지에 여러 링크를 만들 수 있다.

### 📋 폼과 input태그

📗 **form**

- form 속성

|method|name|action|target|
|---|---|---|---|
|- 사용자가 입력한 내용들을 서버 쪽 프로그램으로 어떻게 넘겨줄지 지정(get/post)|- 폼의 이름 지정 (여러 폼중 구분을 위해)|-form태그안의 내용들을 처리해줄 서버 프로그램 지정 |-action에서 지정한 스크립트 파일을 별도의 위치로 지정 |

- form 과 연관되어 사용하는 태그

`<label>`

- 폼 요소에 텍스트를 붙이는 태그
- 라디오 버튼이나 체크 박스에서 텍스트 부분을 클릭해도 라디오/체크 버튼이 클릭됨
- label내부에 input을 넣어 연결시켜도되고, label에서 for로 이름을 지정해서 input의 id와 일치시켜 연결할수도있다.

|`<fielset>`|`<legend>`|
|---|---|
|- 폼 요소를 그룹으로 묶는 태그|-그룹으로 묶는 구역에 제목을 붙이는 태그|

```
<form>
  <fieldset>
    <legend>개인정보</legend>
    <ul>
      <li>
        <label for="name">이름</label>
        <input type="text" id="name">
      </li>
      <li>
        <label for="mail">메일 주소</label>
        <input type="text" id="mail">
      </li>
    </ul>
  </fieldset>
  <fieldset>
    <legend>로그인정보</legend>
    <ul>
      <li>
        <label for="id">아이디</label>
        <input type="text" id="id">
      </li>
      <li>
        <label for="pwd">비밀번호</label>
        <input type="text" id="pwd">
      </li>
    </ul>
  </fieldset>
</form>
```
📗 **input**

- type 속성

|`hidden`|`password`|`text`|
|---|---|---|
|- 화면 상의 폼에는 보이지 않음|- 비밀번호 입력란|- 한 줄짜리 텍스트 입력 필드|
|- 폼을 서버로 전송할 때 서버로 함께 전송되는 요소|- 사용자가 입력하는 내용이 *로 표시|- 주로 아이디나 이름, 주소 등 텍스트 입력|


```
- type 속성의 text 필드와 password 필드

name : 텍스트 필드를 구별할 수 있도록 이름을 붙임
size : 텍스트 필드에서 볼 수 있는 길이
value(text필드만 존재) : 텍스트 필드에 표시될 내용
maxlength : 텍스트 필드에 입력할 수 있는 최대 문자 개수
```
|`search`|`url`|`email`|`tel`|
|---|---|---|---|
|- 검색 필드|- 웹 주소 필드|- 메일 주소 입력 필드|- 전화번호 입력 필드|
|- 검색 창에 x표시가 되어 검색어 삭제가 쉬움|-http://로 시작하는 사이트 주소 입력 |- 메일 주소 형식 자동 체크|- 사용자 입력 체크 X|

```
주의) type 속성인 search는 pc용 브라우저에선 아직 완벽하게 모두 지원은 안된다. 모바일 브라우저는 가능
추가로 아직은 일부 브라우저에서만 지원하는 number, range가 존재
```

|`radio`|`checkbox`|`color`|
|---|---|---|
|- 여러 항목 중 하나만 선택 |- 여러 항목 중 둘 이상을 선택 |- 색상 표에서 색상 선택|

```
name : 라디오 버튼이나 체크박스를 구분하는 이름
value : 선택한 라디오 버튼이나 체크박스를 서버로 알려 줄 때 넘길 값 지정. 영문/숫자여야 하며 필수 속성
checked : 라디오 버튼의 항목들을 기본으로 선택한 값을 주고 싶을 때 이 속성 사용
```
|`submit`|`reset`|`image`|
|---|---|---|
|- 사용자 입력 내용을 서버로 전송 |- 사용자 입력 내용 전부 삭제 |- submit 버튼 대신 이미지 삽입|

```
예1)
<form action="register.php" method="post">
  <label>메일주소<input type="text"></label>
  <input type="submit" value="제출">
  <input type="reset" value="다시 입력">
</form>
```
```
예2)
<form >
  <label>아이디<input type="text" size="15"></label>
  <label>비밀번호<input type="password" size="15"></label>
  <input type="image" id="button" src="images/login.png" alt="login">
</form>
```
⭐ **html5 도입**

▪️ **달력을 이용한 날짜 입력**
|`date`|`month`|`week`|
|---|---|---|
|- "yyyy-mm-dd"형식의 날짜 선택 |- "yyyy-mm"형식의 날짜 선택 |- 주와 연도 선택|

```
주의 : 크롬에서만 완벽하게 지원, ms엣지는 인풋으로, 나머지는 지원X
```
```
- type이 date,datetime,datetime-local,month,week,time,range,number일 경우 사용

min,max: 해당 필드의 최솟값, 최대값
step : 허용된 범위 내의 숫자 간격
```
▪️ **시간 입력**
|`time`|`datetime-local`|
|---|---|
|- 시간 입력 (ex 오전 9시) |- 날짜+시간입력 (ex 2016-02-20 오전 9시) |

|`autofocus`|`placeholder`|
|---|---|
|- 페이지를 불러오자마자 원하는 폼 요소에 마우스 커서 표시 |- 입력란에 표시하는 힌트로, 필드를 클릭하면 사라짐 |

|`readonly`|`required`|
|---|---|
|- 내용을 보기만 하고 입력하지 못하게 함 |- 필수 필드 체크 |
|- readonly="readonly"/readonl="true"로 표시 |- required / required="required"로 표시|
|- readonly="readonly"/readonl="true"로 표시 |- 필수 필드는 브라우저에서 직접 체크하기 때문에 오류 메시지 내용은 브라우저마다 다르게 나옴|
```
예1)
<label class="req" for="name">이름</label>
<input type="text" id="name" autofocus required>

<label class="req" for="id">학번</label>
<input type="text" id="id" placeholder="하이픈없이입력">
```
```
예2)
<label class="req" for="subject">영어회화</label>
<input type="text" id="subject" value="오전 9:00~11:00" readonly>

```
![image](https://user-images.githubusercontent.com/38098157/157646815-782a407e-f7a1-404b-a00b-7ed13d317cf2.png)

📗  **여러 항목의 표현**

▪️  **select태그**

|`<select>`|`<optgroup>`|`<option>`|
- 여러 옵션 중에서 선택 - 드롭다운 목록
- 공간을 최소한으로 사용하면서 여러 옵션 표시 가능

```
<select id="class">
  <optgroup label="공과대학">
    <option value="archi">건축공학과</option>
    <option value="mechanic">기계공학과</option>
  </optgroup>
  <optgroup label="인문대학">
    <option value="history">사학과</option>
    <option value="philo">철학</option>
  </optgroup>
</select>
```
- select태그의 속성

|`size`|`multiple`|
|---|---|
|- 화면에 표시될 드롭다운 메뉴의 항목 개수 지정(크롬은 +1만큼표시됨) |- 브라우저 화면에 여러개의 옵션이 함께 표시되며 ctrl키를 누른 상태로 여러 드롭다운 항목 선택 가능 |

- option태그의 속성

|`value`|`selected`|
|---|---|
|- 옵션 선택시 서버로 넘길 값 지정 |- 기본으로 화면에 표시되는 옵션 지정 |

▪️  **datalist태그(+input)**

|`<datalist>`|`<option>`|
- 데이터 목록에 제시한 값 중에 선택하면 그 값이 자동으로 텍스트 필드에 입력됨
- 데이터 목록에 id를 이용해 이름을 붙이고 input 태그의 list 속성에 데이터 목록 id를 지정

- option태그의 속성

|`value`|`label`|
|---|---|
|- 옵션 선택시 서버로 넘길 값 지정 |- 사용자를 위해 브라우저에 표시할 레이블. |

```
<input type="text" list="데이터 목록 id">
<datalist id="데이터 목록 id">
  <option value="grammar" label="문법"></option>
  <option value="voca" label="어휘">....</option>
</datalist>
```
▪️  **textarea**

- 여러 줄의 텍스트 입력
- 게시판의 게시물 입력 창, 회원 가입 양식의 약관(readonly) 등

- textarea태그의 속성

|`name`|`cols`|`rows`|
|---|---|---|
|- 다른 폼 요소와 구분하기 위한 텍스트 영역의 이름 |- 텍스트 영역의 가로 너비를 문자 단위로 지정 |- 텍스트 영역의 세로 길이를 줄 단위로 지정 그 이상으로 많아지면 스크롤 생김 |


📗 **기타 다양한 form 요소들**

▪️ **button**

- html5 등장
- css를 이용해 꾸미기 쉽다.


|`submit`|`reset`|`button`|
|---|---|---|
|- 폼을 서버로 전송 |- 사용자 입력 내용 전부 삭제 |- 버튼 형태만 유지. 자체 기능 없음|

⭐ **html5 도입**

|`<output>`|`<progress>`|`<meter>`|
|---|---|---|
|- 계산 결과를 브라우저에 표시 |- 작업 진행 상태를 브라우저에 표시 |- 전체 크기 중에서 얼마나 차지하는가를 표현하는데 사용 |
|- 브라우저 화면에 다르게 표시되진 않으나 브라우저가 명확한 인식 가능 |- 값에는 특별한 단위가 없고 단위를 표시하지도 않음 |- ex) 하드디스크 사용량 |

```
예-output)
<form oninput="result.value=parseInt(num1.value)+parseInt(num2.value)">
  <input type="number" name="num1" value="0">
  + <input type="number" name="num2" value="0">
  = <output type="result" for="num"></output>
</form>
```
```
예-progress)
<label>10초 남음</label>
<progress value="50" max="60"></progress>

value : 작업 진행상태 나타내며 부동 소수점으로 표현. 0보다 크고 max보다 작아야하며 만약 max값이 지정되지 않았다면 이 값은 1.0보다 작아야함
max : 작업이 완료되려면 얼마나 많은 작업을 해야하는지 부동 소수점으로 표현. 0보다 커야함
```
```
예-meter)
<label>트래픽 초과</label>
<meter min="1024" max="10240" low="2048" high="8192" value="9216"></meter>

min,max : 범위의 최소값 최댓값 지정. default는 0과 1
value : 범위 내에 차지하는 값을 나타냄
low, hight: 낮고 높은 기준 지정
optimum: 적당한 기준 범위 지정. optimum임 high보다 높으면 value는 클수록 좋고. low보다 작다면 value는 작을수록 좋음
* 적당한 기준을 벗어나면 경고의 의미로 노란색으로 그래프가 나타남. 적당의 기준에있다면 초록색
```