# 🧱 Header 컴포넌트 설계 — 고민 및 결정 (Context 없이)

Wise Wallet 프로젝트의 Header 컴포넌트는 상단 고정 UI로 다음 기능을 담당합니다:

- 로고 클릭 시 메인 이동
- 현재 월/연도 정보 표시 및 월 이동 기능
- 내역/달력/통계 탭 이동 (React Router 기반)

---

## ✅ 1. 설계 목적

Header는 전역 상태를 사용하지 않고, 지역 상태 + 커스텀 훅만으로 설계하였습니다.  
구조적 책임 분리와 유지보수성을 고려한 설계를 목표로 합니다.

---

## 🤔 2. 주요 설계 고민

| 질문 | 고려한 내용 |
|------|--------------|
| **Header를 어떻게 나눌까?** | 역할별(로고 / 월 변경 / 탭 이동)로 분리 |
| **날짜 상태 관리 위치는?** | 지역 상태로 충분, Context는 과함 |
| **상태 모델링은?** | 문자열 'YYYY-MM'로 단일화하여 포맷 가공 및 비교를 쉽게 함 |
| **월 변경 함수 위치는?** | 로직을 캡슐화한 커스텀 훅으로 분리 (예: useCurrentYearMonth) |
| **탭 이동은 상태로 관리할까?** | React Router 기반 경로만으로 구분 가능함 |

---

## 🧩 3. Header 컴포넌트 구조

```
Header
├── LogoSection         # 메인 이동
├── MonthNavigator      # 월 표시 및 이동
└── TabNavigation       # 탭 전환
```

---

## 🧠 4. 날짜 상태 관리 (Context 없이)

### ✅ useCurrentYearMonth 훅

```js
export function useCurrentYearMonth(initialYm = '2024-08') {
  const [currentYm, setCurrentYm] = useState(initialYm);

  const goToNextMonth = () => {
    const [year, month] = currentYm.split('-').map(Number);
    const nextMonth = month === 12 ? 1 : month + 1;
    const nextYear = month === 12 ? year + 1 : year;
    setCurrentYm(`${nextYear}-${String(nextMonth).padStart(2, '0')}`);
  };

  const goToPrevMonth = () => {
    const [year, month] = currentYm.split('-').map(Number);
    const prevMonth = month === 1 ? 12 : month - 1;
    const prevYear = month === 1 ? year - 1 : year;
    setCurrentYm(`${prevYear}-${String(prevMonth).padStart(2, '0')}`);
  };

  return { currentYm, goToNextMonth, goToPrevMonth };
}
```

- 전역 상태 불필요
- 상태 전이와 포맷 변경은 모두 훅 내부에서 처리

---

## 📱 5. 스와이핑 기능 설계

- `MonthNavigator` 내부에서만 작동
- `useSwipe` 훅 사용, 액션을 직접 props로 전달

```js
function MonthNavigator() {
  const { currentYm, goToNextMonth, goToPrevMonth } = useCurrentYearMonth();
  const { swipeHandlers } = useSwipe({
    onSwipeLeft: goToNextMonth,
    onSwipeRight: goToPrevMonth,
  });

  return <div {...swipeHandlers}>...</div>;
}
```

---

## 🔀 6. 탭 이동 설계

- React Router 기반 URL 경로 사용
- 상태 없이 현재 탭 파악 가능

```js
import { useLocation } from 'react-router-dom';
const location = useLocation();
const isCalendarView = location.pathname.includes('calendar');
```

---

## ✅ 요약

- Header는 기능 기준으로 세 부분으로 분할
- 날짜 상태는 **Context 없이**, **지역 상태 + 커스텀 훅**으로만 처리
- 월 이동 로직은 커스텀 훅 내부에서 처리되어 응집도 높음
- 스와이프와 탭 이동도 각각 독립적으로 설계됨
