# Header 컴포넌트 설계 — 고민 및 결정

Wise Wallet 프로젝트의 Header 컴포넌트는 상단 고정 UI로 다음 기능을 담당합니다:

- 로고 클릭 시 메인 이동
- 현재 월/연도 정보 표시 및 월 이동 기능
- 내역/달력/통계 탭 이동 (React Router 기반)

---

## 1. 설계 목적

Header는 전역 상태를 사용하지 않고, 지역 상태 + 커스텀 훅만으로 설계하였습니다.  
구조적 책임 분리와 유지보수성을 고려한 설계를 목표로 합니다.
추가적으로 동료들과의 대화에서 인사이트를 얻어 `날짜 상태`는 `URL 기반`으로 변경하여 관리하기로 결정했습니다.

---

## 2. 주요 설계 고민

| 질문                          | 고려한 내용                              |
|-------------------------------|------------------------------------------|
| **Header를 어떻게 나눌까?**    | 역할별(로고 / 월 변경 / 탭 이동)로 분리   |
| **날짜 상태 관리 위치는?**     | 지역 상태 대신 URL 경로 기반으로 관리     |
| **상태 모델링은?**            | URL 파라미터(`YYYY/MM`)로 명시적으로 표현 |
| **월 변경 함수 위치는?**       | React Router와 연계하여 URL을 변경하는 방식 |
| **탭 이동은 상태로 관리할까?** | React Router 기반 경로만으로 구분 가능함 |

---

## 3. Header 컴포넌트 구조

```
Header
├── LogoSection         # 메인 이동
├── MonthNavigator      # 월 표시 및 이동
└── TabNavigation       # 탭 전환
```

---

## 4. 날짜 상태 관리 (최종 설계: URL 기반)

초기 설계에서는 날짜 상태를 지역 상태와 커스텀 훅(useCurrentYearMonth)을 통해 관리하려고 했습니다. 이는 월 변경 로직을 명확히 캡슐화하고 상태 전이를 간결하게 처리하기 위한 방식이었습니다.

하지만 동료들과의 논의에서 날짜 상태가 본질적으로는 라우팅 및 데이터 fetch의 중요한 기준이므로, URL 경로에 직접 포함시켜 관리하는 방식이 더 효과적일 수 있다는 인사이트를 얻었습니다.

이에 따라 최종적으로는 날짜 상태를 React Router의 URL 파라미터로 관리하도록 변경했습니다. 이전 달과 다음 달로 이동할 때 history API를 사용하여 URL 변경을 구현해야 하므로 라우터가 필수적이며, 라우터를 통해 날짜를 파라미터로 다룬다면 별도의 상태를 추가로 관리하지 않아도 URL을 통해 자연스럽게 날짜 상태를 표현하고 동기화할 수 있어 이 방식이 가장 적합하다고 판단했습니다.

#### URL 형태

```
/2024/08
```
#### 상태 가져오기 예시

```jsx
import { useParams } from 'react-router-dom';

function MonthNavigator() {
  const { year, month } = useParams();

  const goToNextMonth = () => {
  // 다음 달의 url로 이동하는 로직
  };

  const goToPrevMonth = () => {
  // 이전 달의 url로 이동하는 로직
  };

  return (
    <div>
      <button onClick={goToPrevMonth}>이전 달</button>
      <span>{year}년 {month}월</span>
      <button onClick={goToNextMonth}>다음 달</button>
    </div>
  );
}
```

이 방식의 장점은 다음과 같습니다:

- **상태와 라우팅의 통합성**: URL에서 현재의 상태를 직관적으로 표현 가능
- **상태 복구 및 공유 용이**: 새로고침이나 링크 공유 시 상태가 유지되어 UX 향상
- **코드 간소화**: 추가적인 지역 상태나 커스텀 훅이 불필요해져 관리 로직이 간결해짐

>따라서 날짜 상태는 더 이상 별도의 지역 상태나 Context API를 사용하지 않고, 오직 URL 파라미터로만 관리하는 방식으로 설계 방향을 최종 확정했습니다.
이에 따라 스와이핑 기능도 현재날짜 상태를 useState로 관리하지 않고 URL 파리미터를 통해 이동시키는 로직으로 변경하였습니다.

---

## 5. 탭 이동 설계

- React Router 기반 URL 경로 사용
- 상태 없이 현재 탭 파악 가능

```js
import { useLocation } from 'react-router-dom';
const location = useLocation();
const isCalendarView = location.pathname.includes('calendar');
```

---

## 요약

- Header는 기능 기준으로 세 부분으로 분할
- 날짜 상태는 **Context 없이**, **지역 상태 + 커스텀 훅**으로만 처리
- 월 이동 로직 및 상태 전이가 URL 파라미터와 React Router를 통해 관리됨
- 스와이프와 탭 이동도 각각 독립적으로 설계됨


