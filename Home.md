> 이 문서를 들어가기 전에 [PMP documnent란?](https://github.com/stove-smooth/sgs-smooth/wiki/PMP-%EB%AC%B8%EC%84%9C-%EC%9E%91%EC%84%B1%EC%97%90-%EB%93%A4%EC%96%B4%EA%B0%80%EA%B8%B0-%EC%A0%84%EC%97%90) 읽어주시길 바랍니다. <br> 본 문서는 위와 같은 내용으로 작성되었습니다.

## Team Smooth 

### 목차
1. [개발 목표](#개발-목표)
2. [개발 계획]
----
<br><br>

## 개발 목표
### 1. 팀 목표
- `1년 뒤에 봐도 부끄럽지 않은 코드를 작성하자!`
> `❓` 부끄럽지 않은 코드 <br>
  >> 다른 사람들이 이 프로젝트를 잡아도 금방 개발할 수 있을 만큼 쉽게 이해할 수 있는 코드입니다. 
  >> <br> 이 코드를 작성하기 위해서는 해당 아키텍처의 전체적인 흐름을 읽을 수 있어야 합니다.

<br><br>

### 2. 개인 목표

<table>
  <tr>
    <td rowspan="2">박병찬(BE)</td>
  </tr>
  <tr>
    <td>MSA 구조를 이해하고 설계하기!</td>
  </tr>
  <tr>
    <td colspan="2">
- MSA 구조의 아키텍처를 이해하고 분산된 서비스에서 각각의 api들이 원활히 작동하도록 설계하고 싶습니다.<br>
- 성능 개선을 위한 쿼리 튜닝을 해보고 싶습니다.
     </td>
  </tr>
</table>

<table>
  <tr>
    <td rowspan="2">김희동(BE)</td>
  </tr>
  <tr>
    <td>서버 아키텍처를 이해하고 성능을 개선을 경험하기!</td>
  </tr>
  <tr>
    <td colspan="2">
- 서버 아키텍처의 전반적인 이해와 함께 대용량 서비스를 설계하고 싶습니다.
- 기능 개선을 통한 성능 향상의 경험을 겪고 싶습니다.
     </td>
  </tr>
</table>
<table>
  <tr>
    <td rowspan="2">김민지(FE)</td>
  </tr>
  <tr>
    <td>클린 코드를 작성하는 개발자가 되기!</td>
  </tr>
  <tr>
    <td colspan="2">
(현재)
- 소규모 프로젝트, 간단한 기능만 개발해봐서 코드 작성 경험이 많지 않은 상태

(도착)
- 대규모 프로젝트 속에서 클린 코드의 작성 경험이 있는 상태(프로젝트가 완료되고 1년이 지나 보아도 빠르게 이해가 되는 클린 코드를 작성하고 싶습니다.)

(도착 상태 상세)
- 파일의 목적에 맞는 깔끔한 코드
- 재사용이 이루어지는 코드들은 쉽게 재사용 할 수 있는 구조
- 직관적으로 이해되는 이름

(도착 상태를 위한 계획)
- 1주일에 한 번 자가 검진하며 코드를 더 개선할 수 있는지 고민한다.
- 2주일에 한 번 프론트 개발 경력이 있는 병찬님과 함께 코드리뷰하며 목표가 잘 지켜지고 있는지 점검한다.
     </td>
  </tr>
</table>

<table>
  <tr>
    <td rowspan="2">김두리(iOS)</td>
  </tr>
  <tr>
    <td>유지 보수하기 쉬운 코드를 작성하기!</td>
  </tr>
  <tr>
    <td colspan="2">
(현재)
- 단순하게 iOS 매커니즘을 이해하는 수준의 경험만 있다.
- 비동기 및 이벤트 프로그래밍에 대한 관심은 있으나, 반응형 프로그래밍으로 개발해보지 않았다. 
- 프로젝트의 특성을 바탕으로 효과적인 설계란 무엇일까에 대한 고민의 수준에서 멈춰있다. 

(도착)
- RxSwift를 이해하고, 상황에 맞는 비동기 코드를 작성하겠습니다.
- MVVM 아키텍처를 기반으로 프로젝트를 설계하여 ViewController와 ViewModel 간의 의존성을 낮추겠습니다.
- 프로토콜 지향 프로그래밍을 통해 다양한 상황에서 유연하게 대처할 수 있는 코드를 작성하겠습니다
- 스토리보드 사용을 지양하여, 재사용 가능한 UI 개발하겠습니다.
     </td>
  </tr>
</table>




## [프로젝트](https://github.com/stove-smooth/sgs-smooth/wiki/%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8)
- [디스코드](https://github.com/stove-smooth/sgs-smooth/wiki/What-is-Dicsord%3F)란?
- [선택 배경](https://github.com/stove-smooth/sgs-smooth/wiki/%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8#%EC%84%A0%ED%83%9D-%EB%B0%B0%EA%B2%BD)
- [업무 분담](https://github.com/stove-smooth/sgs-smooth/wiki/%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8#%EC%97%85%EB%AC%B4-%EB%B6%84%EB%8B%B4)
- [API 리스트](https://github.com/stove-smooth/sgs-smooth/wiki/API-%EB%A6%AC%EC%8A%A4%ED%8A%B8)
- [개발 일정](https://docs.google.com/spreadsheets/d/1qV8caKQZ2gukgxF7U9gEa6T9Rmed_PHqpuSNK2j3d8Y/edit?usp=sharing)

## 아키텍처
- [전체 아키텍처](https://github.com/stove-smooth/sgs-smooth/wiki/%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98#%EC%A0%84%EC%B2%B4-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98)
- [채팅 아키텍처](https://github.com/stove-smooth/sgs-smooth/wiki/%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98#%EC%B1%84%ED%8C%85-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98)
- [시그널링 아키텍처](https://github.com/stove-smooth/sgs-smooth/wiki/%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98#%EC%8B%9C%EA%B7%B8%EB%84%90%EB%A7%81-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98)

## 관리/계획

### [갈등 관리](https://github.com/stove-smooth/sgs-smooth/wiki/%EA%B0%88%EB%93%B1-%EA%B4%80%EB%A6%AC)

### [워크 플로우](https://github.com/stove-smooth/sgs-smooth/wiki/%EC%9B%8C%ED%81%AC-%ED%94%8C%EB%A1%9C%EC%9A%B0)

### [위험 요인](https://github.com/stove-smooth/sgs-smooth/wiki/%EC%9C%84%ED%97%98-%EC%9A%94%EC%9D%B8-(Risk))

